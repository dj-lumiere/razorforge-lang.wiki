# RazorForge Memory Model

## Core Concept

RazorForge uses explicit memory operations with wrapper types to make memory semantics clear and ownership transfers
visible. The `!` suffix indicates operations that can crash/panic on invalid use.

## Memory Operations

### Basic Operations

```razorforge
# Ownership
x.steal!()     # Take ownership, invalidates source (crashes if already stolen)

# Reference - Group 1 (single-threaded, mutually exclusive)
x.hijack!()    # Take exclusive rewritable reference  
x.refer!()     # Create temporary read-only reference

# Counted Reference - Group 2 (single-threaded)
x.share!()     # Create shared reference (RC+RefCell equivalent)
x.watch!()     # Create weak reference

# Counted Reference - Group 3 (multi-threaded)
x.sync_share!() # Create thread-safe shared reference (Arc+Mutex equivalent)
x.sync_watch!() # Create thread-safe weak reference

# Optional Copy
x.copy!()      # Explicit copy (only for Copyable classes)
```

**Important**: Reference groups are mutually exclusive. Once an object is in one group, it cannot be used with
operations from other groups.

### Wrapper Types

**All class instances must be wrapped**—raw classes cannot be used as function parameters or stored in variables to
remove ambiguity about memory semantics. The following types are all **structs**.

```razorforge
# Group 1 - Traditional Borrowing
Hijacked<T>    # "I have hijacked this"     - exclusive rewritable reference
Referred<T>    # "I have referred to this"  - read-only reference

# Group 2 - Single-threaded Reference Counting
Shared<T>      # "I have shared this"       - RC with interior mutability (Rc<RefCell<T>>)
Watched<T>     # "I have watched this"      - weak reference

# Group 3 - Multi-threaded Reference Counting  
SyncShared<T>  # "I have sync-shared this"  - atomic RC with mutex (Arc<Mutex<T>>)
SyncWatched<T> # "I have sync-watched this" - weak reference to atomic RC
```

Note: `steal!()` transfers ownership directly without wrapper types - it's compiled to LLVM move semantics.

### Automatic Reveal

The compiler automatically calls `reveal!()` for known revealable wrapper types:

- `Hijacked<T>` - exclusive rewritable access
- `Referred<T>` - read-only access
- `Shared<T>`   - reference counted access with interior mutability
- `Watched<T>`  - weak reference access (can fail if dead)
- `SyncShared<T>` - thread-safe access (locks mutex automatically)
- `SyncWatched<T>` - thread-safe weak access (can fail if dead)

```razorforge
let shared = data.share!()
shared.field = 42        # Compiler: shared.reveal!().field = 42

let sync = data.sync_share!()
sync.field = 100         # Compiler: locks mutex, modifies, unlocks
```

### Mandatory Wrapper Example

```razorforge
class MyClass {
    value: i32
}

# ERROR: Raw class not allowed
# func process(obj: MyClass) { }

# CORRECT: Must use wrapper
func process_shared(obj: Shared<MyClass>) {
    obj.value = 42  # reveal!() omitted - compiler knows Shared<T> is revealable
}

func process_exclusive(obj: Hijacked<MyClass>) {
    obj.value = 100  # reveal!() omitted - compiler knows Hijacked<T> is revealable
}

func process_readonly(obj: Referred<MyClass>) {
    let val = obj.value  # reveal!() omitted - compiler knows Referred<T> is revealable
    # obj.value = 42     # ERROR: cannot modify through Referred
}

func process_concurrent(obj: SyncShared<MyClass>) {
    obj.value = 50  # Automatic lock/unlock for thread safety
}
```

## Memory Rules

### Mutual Exclusivity

**Reference Types Are Mutually Exclusive:**

- **Group 1**: `hijack!` / `refer!` (single-threaded, mutually exclusive - cannot transition between them)
- **Group 2**: `share!` / `watch!` (single-threaded RC, can coexist and create multiple)
- **Group 3**: `sync_share!` / `sync_watch!` (multi-threaded RC, can coexist and create multiple)

Once an object is in one group, it cannot be used with operations from other groups. Within Group 1, `hijack!` and
`refer!` are also mutually exclusive.

### steal! — Ownership Transfer

```razorforge
func transfer_ownership() {
    let data = Node()           # Owned by data
    let taken = data.steal!()   # Explicit transfer (crashes if not owned)
    # data is now deadref (0xDEADBEEF in debug mode)
    
    return taken  # Transfer ownership to caller
}

# steal! is implicit ONLY when claiming function results
let result = create_data()  # Automatically steals the return value
```

### hijack! — Exclusive Rewritable Reference

```razorforge
let data = List<i32>()
let exclusive = data.hijack!()  # Exclusive rewritable access
exclusive.push(42)              # OK: can modify
# data.push(1)                  # ERROR: data inaccessible while hijacked

# Mutually exclusive with refer!
# let r = data.refer!()         # ERROR: Can't refer while hijacked
# let h2 = data.hijack!()       # ERROR: Already hijacked

# Group exclusivity - cannot mix with share/watch or sync operations
# let s = data.share!()         # ERROR: Can't share while in Group 1
# let w = data.watch!()         # ERROR: Can't watch while in Group 1
# let sync = data.sync_share!() # ERROR: Can't sync_share while in Group 1
```

### refer! — Read-Only Reference

```razorforge
let data = List<i32>()
data.push(1)
data.push(2)

let readonly = data.refer!()    # Read-only access
let first = readonly[0]         # OK: reading
# readonly.push(3)              # ERROR: cannot modify through Referred

# Multiple refers are allowed
let ref1 = data.refer!()
let ref2 = data.refer!()        # OK: multiple readers

# Mutually exclusive with hijack!
# let h = data.hijack!()        # ERROR: Can't hijack while referred

# Group exclusivity - cannot mix with share/watch or sync operations
# let s = data.share!()         # ERROR: Can't share while in Group 1
# let w = data.watch!()         # ERROR: Can't watch while in Group 1
# let sync = data.sync_share!() # ERROR: Can't sync_share while in Group 1
```

### share! — Reference Counted with Interior Mutability

```razorforge
let data = Node()
let shared1 = data.share!()     # Wraps in RC+RefCell, count = 1
let shared2 = shared1           # RC incremented, count = 2

# Shared allows mutation (like Rc<RefCell<T>>)
shared1.value = 42              # OK: interior mutability
shared2.value = 100             # OK: both can modify

# Runtime borrow checking (RefCell semantics)
# If one shared reference is being modified, others will panic if accessed simultaneously

# Group exclusivity
# let h = data.hijack!()        # ERROR: Can't hijack while in Group 2
# let r = data.refer!()         # ERROR: Can't refer while in Group 2
# let sync = data.sync_share!() # ERROR: Can't sync_share while in Group 2

# Can create more shares and watches from existing shared
let shared3 = shared1.share!()  # OK: increment RC
let weak = shared1.watch!()     # OK: create weak reference
```

### watch! — Weak Reference

```razorforge
let shared = Node().share!()
let watched = shared.watch!()      # Weak reference, doesn't prevent deletion

# Must check if alive before access
if watched.try_share!() is Shared<Node> s {
    s.value = 42                # Access through shared reference
} else {
    # Reference is dead
}

# Alternative: direct access (crashes if dead)
watched.value                   # Calls reveal!() which crashes if dead
```

### sync_share! — Thread-Safe Reference Counting

```razorforge
let data = Node()
let sync1 = data.sync_share!()  # Wraps in Arc+Mutex, count = 1
let sync2 = sync1                # Arc incremented, count = 2

# Thread-safe mutation (automatic locking)
sync1.value = 42                 # Locks mutex, modifies, unlocks
sync2.value = 100                # Locks mutex, modifies, unlocks

# Can send across threads
spawn_thread!(move || {
    sync2.value += 1             # Safe across threads
})

# Group exclusivity - cannot mix with other groups
# let h = data.hijack!()        # ERROR: Can't hijack while in Group 3
# let r = data.refer!()         # ERROR: Can't refer while in Group 3
# let s = data.share!()         # ERROR: Can't share (non-sync) while in Group 3

# Can create more sync shares and watches
let sync3 = sync1.sync_share!() # OK: increment atomic RC
let weak = sync1.sync_watch!()  # OK: create weak reference
```

### sync_watch! — Thread-Safe Weak Reference

```razorforge
let sync = Node().sync_share!()
let watched = sync.sync_watch!()   # Weak reference, doesn't prevent deletion

# Must check if alive before access
if watched.try_sync_share!() is SyncShared<Node> s {
    s.value = 42                   # Access through sync shared reference
} else {
    # Reference is dead
}

# Alternative: direct access (crashes if dead)
watched.value                      # Calls reveal!() which crashes if dead
```

### copy! — Explicit Copy

```razorforge
# Only for classes implementing Copyable feature
class Point has Copyable {
    x: f64, y: f64
}

let p1 = Point(1.0, 2.0)
let p2 = p1.copy!()            # Explicit deep copy
p2.x = 3.0                     # p1 unchanged
```

## danger! Zone Operations

In `danger!` blocks, all safety checks are disabled. Additional memory operations become available:

### seize! — Force Ownership (Unsafe)

```razorforge
let shared = node.share!()      # RC = 2
let shared2 = shared            # RC still 2

danger! {
    let owned = shared.seize!() # Forces ownership, ignores RC
    # WARNING: shared and shared2 are now dangling!
    # Any access to them will cause undefined behavior
}
```

Unlike `steal!()` which safely checks reference counts, `seize!()` forcibly takes ownership regardless of other
references. This is extremely dangerous and should only be used when you absolutely know what you're doing.

### Type Punning Operations

```razorforge
danger! {
    # Get address as different pointer type
    let float: f32 = 3.14
    let ptr = obtain_as<u32>(float)     # (u32*)&float
    
    # Dereference pointer as different type
    let bits = reveal_as<u32>(ptr)      # *(u32*)ptr
    
    # Direct memory manipulation
    write_as<i32>(0xDEADBEEF, 42)       # Write to arbitrary address
}
```

See the [danger! blocks documentation](RazorForge-Danger-Blocks.md) for complete unsafe operation reference.

## Concurrency Support

RazorForge provides thread-safe reference counting through `sync_share!` and `sync_watch!` operations:

- **`SyncShared<T>`** - Like `Arc<Mutex<T>>` in Rust, provides thread-safe shared ownership with automatic locking
- **`SyncWatched<T>`** - Thread-safe weak references

The sync operations are in a separate group (Group 3) and cannot be mixed with single-threaded operations. The mutex is
automatically locked and unlocked during property access, maintaining the same simple syntax as `Shared<T>`.

```razorforge
# Automatic locking on access
let sync = data.sync_share!()
sync.value = 42  # Automatically: lock, modify, unlock

# Safe to share across threads
spawn_thread!(move || {
    sync.value += 1
})
```

## Automatic Memory Operations

### Automatic Referred for Class Arguments

```razorforge
class Document {
    title: Text
    content: Text
}

func process(doc: Document) {   # Automatically Referred<Document>
    write(doc.title)            # Can read
    # doc.title = "New"         # ERROR: cannot modify Referred
}

func modify(doc: Hijacked<Document>) {  # Explicitly request hijacked 
    doc.title = "Modified"      # OK: can modify
}

let doc = Document("Title", "Content")
process(doc)                    # Automatic refer!()
modify(doc.hijack!())           # Explicit hijack!()
```

### Automatic Stolen for Returns

```razorforge
func create_data() -> List<i32> {  # Returns ownership
    let data = List<i32>()
    data.push(1)
    return data                 # Automatic steal!()
}

let my_data = create_data()    # Receives ownership
```

### Automatic Inference for Container Operations

```razorforge
# When types are clear, share!/watch!/refer! can be inferred for container elements
func process_shared(items: Shared<List<Shared<Node>>>) {
    items.push(Node(42))        # Automatically shares the new Node
}

func process_concurrent(items: SyncShared<List<SyncShared<Node>>>) {
    items.push(Node(42))        # Automatically sync_shares the new Node
}

let node = Node()
let list = List<Shared<Node>>()
list.push(node)                 # Auto-shares node for the list
```

### Automatic Revealing

```razorforge
let shared: Shared<Node> = node.share!()

# Automatic reveal!() for property access
shared.value = 42               # Compiler inserts: shared.reveal!().value = 42

# Thread-safe version
let sync: SyncShared<Node> = node.sync_share!()
sync.value = 100                # Compiler: lock, access, unlock

# Manual check if reference is alive (for Watched/SyncWatched)
if watched.try_share!() is Shared<Node> node {
    process(node)
} else {
    # Handle dead reference
}

if sync_watched.try_sync_share!() is SyncShared<Node> node {
    process_concurrent(node)
} else {
    # Handle dead reference
}
```

## Memory Allocation with using

### Heap Allocation

```razorforge
using get_heap!(100b) as ptr {
    # Use allocated memory
    write_as<i32>!(ptr, 42)
    let value = read_as<i32>!(ptr)
}  # Automatically freed

# With memory size literals
using get_heap!(8kib) as buffer {
    # 8 KiB allocated
}
```

### Stack Allocation

```razorforge
using get_stack!(256b) as ptr {
    # Stack memory for temporary use
    # Much faster than heap
}  # Automatically cleaned
```

## Memory Operation Rules

### Group Exclusivity Rules

1. **Group 1 - Traditional Borrowing (single-threaded)**:
    - `hijack!` and `refer!` are mutually exclusive
    - Cannot have both at the same time
    - Cannot transition from one to the other
    - Multiple `refer!` allowed, but only one `hijack!`

2. **Group 2 - Reference Counting (single-threaded)**:
    - `share!` and `watch!` can coexist
    - Can create multiple shares and watches
    - Watches created from shares
    - Runtime borrow checking via RefCell

3. **Group 3 - Thread-Safe Reference Counting**:
    - `sync_share!` and `sync_watch!` can coexist
    - Can create multiple sync shares and watches
    - Automatic mutex locking on access
    - Safe to send across threads

4. **Between Groups**: Cannot mix operations from different groups

5. **steal!**: Only works on owned objects or when sole reference holder, invalidates all references

## Memory Operation Matrix

| From ↓ To → | steal!      | hijack!              | refer!               | share!             | watch!              | sync_share!             | sync_watch!             |
|-------------|-------------|----------------------|----------------------|--------------------|---------------------|-------------------------|-------------------------|
| Owned       | ✅ Transfer  | ✅ Start G1           | ✅ Start G1           | ✅ Start G2         | ❌ Need Shared first | ✅ Start G3              | ❌ Need SyncShared first |
| Hijacked    | ❌ In use    | ❌ Already exclusive  | ❌ Mutually exclusive | ❌ Wrong group      | ❌ Wrong group       | ❌ Wrong group           | ❌ Wrong group           |
| Referred    | ❌ In use    | ❌ Mutually exclusive | ✅ Multiple allowed   | ❌ Wrong group      | ❌ Wrong group       | ❌ Wrong group           | ❌ Wrong group           |
| Shared      | ❌ Has RC    | ❌ Wrong group        | ❌ Wrong group        | ✅ Inc RC           | ✅ Create weak       | ❌ Wrong group           | ❌ Wrong group           |
| Watched     | ❌ Weak only | ❌ Wrong group        | ❌ Wrong group        | ✅ Via try_share!() | ✅ Multiple weak     | ❌ Wrong group           | ❌ Wrong group           |
| SyncShared  | ❌ Has Arc   | ❌ Wrong group        | ❌ Wrong group        | ❌ Wrong group      | ❌ Wrong group       | ✅ Inc atomic RC         | ✅ Create weak           |
| SyncWatched | ❌ Weak only | ❌ Wrong group        | ❌ Wrong group        | ❌ Wrong group      | ❌ Wrong group       | ✅ Via try_sync_share!() | ✅ Multiple weak         |

## Common Patterns

### Building Shared Data Structures

```razorforge
class Node {
    value: i32,
    next: Shared<Node>?,
    prev: Watched<Node>?  # Weak to prevent cycles
}

func build_list() -> Shared<Node> {
    let node1 = Node(1, none, none).share!()
    let node2 = Node(2, none, none).share!()
    
    node1.next = node2
    node2.prev = node1.watch!()  # Weak reference prevents cycle
    
    return node1
}
```

### Building Thread-Safe Data Structures

```razorforge
class ThreadSafeNode {
    value: i32,
    next: SyncShared<ThreadSafeNode>?,
    prev: SyncWatched<ThreadSafeNode>?  # Weak to prevent cycles
}

func build_concurrent_list() -> SyncShared<ThreadSafeNode> {
    let node1 = ThreadSafeNode(1, none, none).sync_share!()
    let node2 = ThreadSafeNode(2, none, none).sync_share!()
    
    node1.next = node2
    node2.prev = node1.sync_watch!()  # Weak reference prevents cycle
    
    # Safe to pass to multiple threads
    spawn_thread!(move || {
        node1.value += 10
    })
    
    return node1
}
```

### Temporary Modification

```razorforge
func modify_temporarily(data: Hijacked<List<i32>>) {
    data.push(42)
    data.sort!()
    # hijacked reference released at scope end
}
```

### Safe Dead Reference Handling

```razorforge
func safe_access(watched: Watched<Node>) {
    # Check if still alive
    if watched.try_share!() is Shared<Node> node {
        process(node)
    } else {
        write!("Reference is dead")
    }
}

func safe_concurrent_access(watched: SyncWatched<Node>) {
    # Check if still alive
    if watched.try_sync_share!() is SyncShared<Node> node {
        process_concurrent(node)
    } else {
        write!("Reference is dead")
    }
}
```

### Interior Mutability Pattern

```razorforge
# Shared<T> provides interior mutability like Rc<RefCell<T>>
class Counter {
    count: i32
}

func increment_shared(counter: Shared<Counter>) {
    counter.count += 1  # OK: interior mutability
}

let c = Counter(0).share!()
let c2 = c.share!()  # Another reference

increment_shared(c)   # count = 1
increment_shared(c2)  # count = 2

# Thread-safe version
func increment_sync(counter: SyncShared<Counter>) {
    counter.count += 1  # OK: locks mutex automatically
}

let sync_c = Counter(0).sync_share!()
spawn_thread!(move || {
    increment_sync(sync_c)  # Thread-safe increment
})
```

## Debug vs Release Behavior

- **Debug Mode**: Dead references marked as `0xDEAD_BEEF`, runtime checks active, panics on invalid operations
- **Release Mode**: No runtime checks for performance (except RefCell-style runtime borrow checking in Shared and mutex
  locking in SyncShared)
- **danger! Blocks**: No safety checks in any mode. Enables `seize!()` for forced ownership and type punning operations

Note: Use-after-free is prevented at compile time in safe code. The runtime deadref marking is for learning/debugging
only.

## Comparison with Other Languages

| Feature                  | RazorForge                                      | Rust                          | C++                             |
|--------------------------|-------------------------------------------------|-------------------------------|---------------------------------|
| **Ownership Transfer**   | `steal!()` explicit (safe)                      | Move (implicit)               | Move semantics (often implicit) |
| **Force Ownership**      | `seize!()` in danger! blocks                    | Not possible                  | Can cast away const (UB)        |
| **Mutable Reference**    | `Hijacked<T>` via `hijack!()`                   | `&mut T`                      | Raw pointer or reference        |
| **Immutable Reference**  | `Referred<T>` via `refer!()`                    | `&T`                          | `const T*` or `const T&`        |
| **Reference Counting**   | `Shared<T>` via `share!()` (Rc+RefCell)         | `Rc<RefCell<T>>`              | `std::shared_ptr<T>`            |
| **Thread-Safe RC**       | `SyncShared<T>` via `sync_share!()` (Arc+Mutex) | `Arc<Mutex<T>>`               | `std::shared_ptr<T>` + mutex    |
| **Weak References**      | `Watched<T>` / `SyncWatched<T>`                 | `Weak<T>` / `Arc::Weak`       | `std::weak_ptr<T>`              |
| **Lifetime Annotations** | ❌ None needed                                   | ✅ Required `'a`, `'b`, etc.   | ❌ None                          |
| **Wrapper Requirement**  | ✅ Mandatory for classes                         | ❌ Optional                    | ❌ Optional (smart ptrs)         |
| **Explicit Operations**  | ✅ All operations explicit with `!`              | ❌ Implicit moves              | ❌ Often implicit                |
| **Data Races**           | Prevented by mutex in SyncShared                | Prevented by borrow checker   | ⚠️ Possible                     |
| **Use After Free**       | ❌ Compile error (safe), ⚠️ Possible in danger!  | ❌ Compile error               | ⚠️ Undefined behavior           |
| **Automatic Deref**      | ✅ `reveal!()` auto-inserted                     | ❌ Explicit `*` or `.`         | ✅ Operator overloading          |
| **Memory Safety**        | Compile-time + runtime checks                   | Compile + runtime (RefCell)   | Manual responsibility           |
| **Raw Pointers**         | `obtain_as<T>()` in danger! blocks              | `*const T`/`*mut T` in unsafe | ✅ Everywhere                    |
| **Interior Mutability**  | Built into `Shared<T>` and `SyncShared<T>`      | Explicit `RefCell`/`Cell`     | Mutable through const ptr       |
| **Concurrency**          | ✅ `sync_share!`/`sync_watch!` for threads       | ✅ Send/Sync, Arc, Mutex       | ✅ Various primitives            |
| **Learning Curve**       | Moderate (explicit ops, clear groups)           | Steep (lifetime complexity)   | Moderate (but error-prone)      |

† The `!` suffix indicates operations that can crash/panic on misuse