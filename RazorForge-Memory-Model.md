# RazorForge Memory Model

## The Story of Memory

RazorForge memory management follows a simple narrative:

1. **Functions create floating objects** - thrown into the air, owned by no one
2. **First person catches them** - implicit ownership transfer
3. **Others get colored access tokens** - 6 different types of access
4. **Out of scope = everything dies** - tokens invalidated, objects destroyed, no questions asked

The `!` suffix marks operations that can crash/panic on invalid use - these are the "dangerous" actions in our story.

## The 6 Access Tokens

Once you catch a floating object, you can hand out access tokens in three mutually exclusive groups:

### Group 1 - Traditional Borrowing (Single-threaded)

- 🔴 **`hijack!`** - Exclusive write access (only one person can hijack)
- 🟡 **`refer!`** - Read-only access (multiple readers allowed)

### Group 2 - Reference Counting (Single-threaded)

- 🟢 **`share!`** - Shared ownership with interior mutability (RC+RefCell)
- 🟤 **`watch!`** - Weak observer (doesn't prevent destruction)

### Group 3 - Thread-Safe Reference Counting

- 🔵 **`sync_share!`** - Thread-safe shared ownership (Arc+Mutex)
- 🟣 **`sync_watch!`** - Thread-safe weak observer

**Critical Rule**: Once you choose a group, you cannot mix with other groups. Pick your color scheme and commit!

## Core Operations

```razorforge
# Creating floating objects
func create() -> Node {
    return Node(42)  # Throws object into the air
}

# Catching floating objects  
let mine = create()  # Implicit catch - it's mine now!

# Handing out tokens (pick ONE group)
# Group 1
let exclusive = mine.hijack!()  # 🔴 Take exclusive control
let readonly = mine.refer!()    # 🟡 Just looking

# Group 2  
let shared = mine.share!()      # 🟢 Everyone gets a copy of the key
let weak = shared.watch!()      # 🟤 Watch from afar

# Group 3
let sync = mine.sync_share!()   # 🔵 Thread-safe shared key
let sync_weak = sync.sync_watch!() # 🟣 Thread-safe observer

# Taking back ownership
let stolen = shared.steal!()    # Take it back (only if you're alone!)
```

## Wrapper Types

**All class instances must be wrapped** - no naked objects allowed!

```razorforge
# Group 1 - Traditional Borrowing
Hijacked<T>    # "I have hijacked this"     - exclusive rewritable reference
Referred<T>    # "I have referred to this"  - read-only reference

# Group 2 - Single-threaded Reference Counting
Shared<T>      # "I have shared this"       - RC with interior mutability 
Watched<T>     # "I have watched this"      - weak reference

# Group 3 - Multi-threaded Reference Counting  
SyncShared<T>  # "I have sync-shared this"  - atomic RC with mutex
SyncWatched<T> # "I have sync-watched this" - weak reference to atomic RC
```

Note: `steal!()` transfers ownership directly without wrapper types.

## The Floating Object Rule

**Functions can only return floating (owned) objects**, never references:

```razorforge
# ✅ ALLOWED - Returns floating object
func create_node() -> Node {
    return Node(42)  # Floats out to caller
}

# ❌ FORBIDDEN - Cannot return references
# func get_reference() -> Referred<Node> {
#     let node = Node()
#     return node.refer!()  # COMPILER ERROR: Can't return token!
# }
```

This rule completely eliminates lifetime problems - you can't create dangling references if you can't return references!

## Automatic Operations

### Catching Is Implicit

```razorforge
let data = create_data()  # Automatically catches the floating return value
```

### Auto-Refer for Arguments

```razorforge
func process(doc: Document) {   # Automatically Referred<Document>
    write(doc.title)            # Can read
    # doc.title = "New"         # ERROR: cannot modify
}
```

### Auto-Reveal for Access

```razorforge
let shared = data.share!()
shared.field = 42  # Compiler inserts: shared.reveal!().field = 42

let sync = data.sync_share!()  
sync.field = 100   # Compiler: lock mutex, access, unlock
```

## Detailed Token Behaviors

### 🔴 hijack! - Exclusive Rewritable Access

```razorforge
let data = List<i32>()
let exclusive = data.hijack!()  # Take control
exclusive.push(42)              # Can modify
# data.push(1)                  # ERROR: original inaccessible

# Mutually exclusive with everything
# let r = data.refer!()         # ERROR: Can't refer while hijacked
# let s = data.share!()         # ERROR: Can't share while hijacked
```

### 🟡 refer! - Read-Only Access

```razorforge
let data = List<i32>()
let readonly = data.refer!()    
let first = readonly[0]         # Can read
# readonly.push(3)              # ERROR: cannot modify

# Multiple refers allowed
let ref1 = data.refer!()
let ref2 = data.refer!()        # OK: multiple readers

# But exclusive with hijack
# let h = data.hijack!()        # ERROR: Can't hijack while referred
```

### 🟢 share! - Single-Thread Shared Ownership

```razorforge
let data = Node()
let shared1 = data.share!()     # RC = 1
let shared2 = shared1           # RC = 2

# Interior mutability (like Rc<RefCell<T>>)
shared1.value = 42              # OK: can modify
shared2.value = 100             # OK: both can modify

# Create weak references
let weak = shared1.watch!()     # Weak observer
```

### 🟤 watch! - Single-Thread Weak Observer

```razorforge
let shared = Node().share!()
let watched = shared.watch!()   

# Must check if alive
if watched.try_share!() is Shared<Node> s {
    s.value = 42                
} else {
    # Reference is dead
}
```

### 🔵 sync_share! - Thread-Safe Shared Ownership

```razorforge
let data = Node()
let sync1 = data.sync_share!()  # Arc = 1, with mutex
let sync2 = sync1                # Arc = 2

# Thread-safe mutation (automatic locking)
sync1.value = 42                 # Lock, modify, unlock
sync2.value = 100                # Lock, modify, unlock

# Send across threads
spawn_thread!(move || {
    sync2.value += 1             # Safe across threads
})
```

### 🟣 sync_watch! - Thread-Safe Weak Observer

```razorforge
let sync = Node().sync_share!()
let watched = sync.sync_watch!()   

# Check if alive before access
if watched.try_sync_share!() is SyncShared<Node> s {
    s.value = 42                   
}
```

### steal! - Reclaim Ownership

```razorforge
let shared = data.share!()
# ... use shared ...
# When RC = 1 (you're alone)
let mine_again = shared.steal!()  # Take back ownership!
```

## danger! Zone - Breaking All Rules

In `danger!` blocks, you can violate all safety rules:

### seize! - Force Ownership (Unsafe)

```razorforge
danger! {
    let shared = node.share!()      # RC = 2
    let owned = shared.seize!()     # Force ownership, ignore RC!
    # WARNING: Other references now dangling!
}
```

### Mix Incompatible Groups

```razorforge
danger! {
    let data = Node()
    let shared = data.share!()      # Group 2
    let hijacked = data.hijack!()   # Group 1 - normally ERROR
    # Living dangerously!
}
```

## Memory Operation Matrix

| From ↓ To →        | steal! | hijack! 🔴    | refer! 🟡   | share! 🟢     | watch! 🟤  | sync_share! 🔵 | sync_watch! 🟣 |
|--------------------|--------|---------------|-------------|---------------|------------|----------------|----------------|
| **Owned**          | ✅      | ✅ Start G1    | ✅ Start G1  | ✅ Start G2    | ❌          | ✅ Start G3     | ❌              |
| **Hijacked 🔴**    | ❌      | ❌ Exclusive   | ❌ Exclusive | ❌ Wrong group | ❌          | ❌ Wrong group  | ❌              |
| **Referred 🟡**    | ❌      | ❌ Exclusive   | ✅ Multiple  | ❌ Wrong group | ❌          | ❌ Wrong group  | ❌              |
| **Shared 🟢**      | ✅*     | ❌ Wrong group | ❌           | ✅ Inc RC      | ✅ Create   | ❌ Wrong group  | ❌              |
| **Watched 🟤**     | ❌      | ❌ Wrong group | ❌           | ✅ Via try_    | ✅ Multiple | ❌ Wrong group  | ❌              |
| **SyncShared 🔵**  | ✅*     | ❌ Wrong group | ❌           | ❌ Wrong group | ❌          | ✅ Inc Arc      | ✅ Create       |
| **SyncWatched 🟣** | ❌      | ❌ Wrong group | ❌           | ❌ Wrong group | ❌          | ✅ Via try_     | ✅ Multiple     |

*Only when RC/Arc = 1

## Common Patterns

### Building Shared Structures

```razorforge
class Node {
    value: i32,
    next: Shared<Node>?,
    prev: Watched<Node>?  # Weak to prevent cycles
}
```

### Thread-Safe Structures

```razorforge
class ThreadSafeNode {
    value: i32,
    next: SyncShared<ThreadSafeNode>?,
    prev: SyncWatched<ThreadSafeNode>?  # Weak to prevent cycles
}

func build_concurrent_list() -> SyncShared<ThreadSafeNode> {
    let node = ThreadSafeNode(1, none, none).sync_share!()
    
    # Safe to use across threads
    spawn_thread!(node => node.value += 10)
    
    return node
}
```

## Philosophy: Why This Works

### No Lifetime Annotations Needed

By forbidding reference returns from functions, we eliminate the entire category of lifetime problems:

- Can't return reference to local variable ✓
- Can't create dangling references ✓
- Can't have complex lifetime relationships ✓

### Theatrical Memory Management

Every operation is dramatic and visible:

- **steal!** — Taking what's yours
- **hijack!** — Forceful temporary control
- **seize!** — Violent taking (danger only)
- **share!** — Giving everyone keys
- **watch!** — Observing from distance

### Clear Mental Model

1. Objects float until caught
2. Choose your token color (group)
3. Use tokens according to rules
4. Everything dies at scope end

This is simpler than:

- **Rust**: Complex lifetime annotations and borrow checker rules
- **C++**: Implicit copies, moves, and undefined behavior
- **GC languages**: Hidden allocation and collection pauses

## Comparison with Other Languages

| Feature                  | RazorForge             | Rust             | C++                   | Swift                 | Go                 |
|--------------------------|------------------------|------------------|-----------------------|-----------------------|--------------------|
| **Ownership Transfer**   | `steal!()` explicit    | Move (implicit)  | Move (often implicit) | Value/Reference types | GC (no ownership)  |
| **Mutable Borrow**       | `hijack!()` 🔴         | `&mut T`         | `T&` or `T*`          | `inout`               | Everything mutable |
| **Immutable Borrow**     | `refer!()` 🟡          | `&T`             | `const T&`            | `let` binding         | N/A                |
| **Reference Counting**   | `share!()` 🟢          | `Rc<RefCell<T>>` | `shared_ptr`          | `class` (ARC)         | GC                 |
| **Thread-Safe RC**       | `sync_share!()` 🔵     | `Arc<Mutex<T>>`  | `shared_ptr` + mutex  | Actors                | Channels           |
| **Weak References**      | `watch!()` 🟤          | `Weak<T>`        | `weak_ptr`            | `weak`                | N/A                |
| **Lifetime Annotations** | ❌ Not needed!          | ✅ Required       | ❌ None                | ❌ None                | ❌ None             |
| **Memory Safety**        | Compile-time + runtime | Compile-time     | Manual                | Runtime (ARC)         | GC                 |
| **Unsafe Escape**        | `danger!` blocks       | `unsafe` blocks  | Everything            | `unsafe`              | `unsafe`           |

## Innovation Summary

RazorForge introduces several novel concepts:

1. **Floating Objects** — Functions return unowned objects that must be caught
2. **Colored Token System** — Six explicit access types in three exclusive groups
3. **Theatrical Operations** — Memory operations as dramatic actions (steal!, hijack!, seize!)
4. **No Lifetime Annotations** — Prevented by design, not checked
5. **Explicit Crashability** — `!` suffix warns of panic potential

This creates a memory model that is:

- **Teachable** — Visual metaphors everyone understands
- **Safe** — Compile-time guarantees with runtime checks where needed
- **Explicit** — Every dangerous operation is visible
- **Complete** — Covers single-thread, multi-thread, and unsafe scenarios

The model proves you can have memory safety without lifetime annotations by simply preventing the operations that would
require them. Instead of complex analysis, just don't allow returning references from functions. Simple, elegant,
complete.