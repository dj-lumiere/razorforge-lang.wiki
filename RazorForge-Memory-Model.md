# RazorForge Memory Model

## Core Concept

RazorForge uses explicit memory operations with wrapper types to make memory semantics clear and ownership transfers
visible.

## Memory Operations

### Basic Operations

```razorforge
# Ownership
x.steal!()     # Take ownership, invalidates source

# Reference
x.hijack!()    # Take exclusive rewritable reference  
x.refer!()     # Create temporary read-only reference

# Counted Reference
x.share!()     # Create shared reference (RC)
x.watch!()     # Create weak reference

# Revealing
x.reveal!()    # Access underlying data from wrapper (optional for known revealable types)

# Optional Copy
x.copy!()      # Explicit copy (only for Copyable classes)
```

### Wrapper Types

**All class instances must be wrapped**—raw classes cannot be used as function parameters or stored in variables to
remove ambiguity about memory semantics. The following types are all **structs**.

```razorforge
Hijacked<T>   # "I have hijacked this"    - exclusive rewritable reference
Referred<T>   # "I have referred to this" - read-only reference

Shared<T>     # "I have shared this"      - reference counted
Watched<T>    # "I have watched this"     - weak read-only reference
```

Note: `steal!()` transfers ownership directly without wrapper types - it's compiled to LLVM move semantics.

### Automatic Reveal

The compiler automatically calls `reveal!()` for known revealable wrapper types:

- `Hijacked<T>` - exclusive rewritable access
- `Referred<T>` - read-only access
- `Shared<T>`   - reference counted access
- `Watched<T>`  - weak reference access

```razorforge
let shared = data.share!()
shared.field = 42        # Compiler: shared.reveal!().field = 42
shared.method()          # Compiler: shared.reveal!().method()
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
}
```

## Memory Rules

### steal! — Ownership Transfer

```razorforge
func transfer_ownership() {
    let data = Node()           # Implicitly Stolen<Node>
    let taken = data.steal!()   # Explicit transfer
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

# let s = data.share!()         # ERROR: Can't share while hijacked
# let r = data.refer!()         # ERROR: Can't refer while hijacked
# let h2 = data.hijack!()       # ERROR: Can't hijack again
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
# let h = data.hijack!()        # ERROR: Can't hijack while referred
# let st = data.steal!()        # ERROR: Can't steal while referred
# let s = data.share!()         # ERROR: Can't share while referred
```

### share! — Reference Counted Sharing

```razorforge
let data = Node()
let shared1 = data.share!()     # Wraps in RC, count = 1
let shared2 = shared1           # RC incremented, count = 2
# let s = data.share!()         # ERROR: Can't share original while shared

# Shared allows mutation
shared1.value = 42              # OK: can modify
shared2.value = 100             # OK: both can modify

# Shared blocks stealing
# let stolen = data.steal!()    # ERROR: can't steal while shared
# let h = data.hijack!()        # ERROR: Can't hijack while shared
# let h = data.refer!()        # ERROR: Can't refer while shared
```

### watch! — Weak Reference

```razorforge
let shared = Node().share!()
let watched = shared.watch!()      # Weak reference, doesn't prevent deletion

# Must share to access
if watched.try_share() is Shared<Node> s {
    s.value = 42                # Access through shared reference
}

# let h = data.hijack!()        # ERROR: Can't hijack while watched
# let h = data.refer!()         # ERROR: Can't refer while watched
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

## reveal! — Accessing Wrapped Data

The `reveal!()` method accesses the underlying data from memory wrappers:

```razorforge
let shared: Shared<Node> = node.share!()

# Automatic reveal for property access
shared.value = 42               # Compiler inserts: shared.reveal!().value

# Manual reveal when needed
let node_ref: Node = shared.reveal!()
let value = node_ref.value

# Check if reference is alive before revealing
if shared.reveal!() is Node node {
    process!(node)
} else {
    # Handle dead reference
}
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

func modify(doc: Hijacked<Document>) {  # Explicitly wrap hijacked 
    doc.title = "Modified"      # OK: can modify
}

let doc = Document("Title", "Content")
process(doc)                    # Automatic refer!
modify(doc.hijack!())           # Explicit hijack!
```

### Automatic Stolen for Returns

```razorforge
func create_data() -> List<i32> {  # Returns Stolen<List<i32>>
    let data = List<i32>()
    data.push(1)
    return data                 # Automatic steal!
}

let my_data = create_data()    # Receives ownership
```

### Automatic Inference for Non-Destructive Operations

```razorforge
# When types are clear, share!/watch!/refer! can be inferred
func process_shared(items: Shared<List<Shared<Node>>>) {
    items.push(Node(42))        # Automatically shares the new Node
}

func weak_reference(node: Watched<Node>) {
    # Passed node is automatically watched
}

let node = Node()
process_shared([node])          # Auto-shares node for the list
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

### Invalidation Rules

1. **steal! invalidates hijacked and referred**: Hijacked and Referred become invalid

### Blocking Rules

1. **share! blocks steal!**: Cannot steal while RC references exist
2. **watch! blocks steal!**: Weak references prevent stealing
3. **hijack! ↔ refer!**: Mutually exclusive (compile-time check)

## Memory Operation Matrix

| From ↓ To → | steal!      | hijack!                | refer!               | share!      | watch!              |
|-------------|-------------|------------------------|----------------------|-------------|---------------------|
| Owned       | ✅ Transfer  | ✅ Exclusive rewritable | ✅ Read-only          | ✅ Create RC | ❌ Need Shared first |
| Hijacked    | ❌ In use    | ❌ Already exclusive    | ❌ Mutually exclusive | ❌ In use    | ❌ In use            |
| Referred    | ❌ Don't own | ❌ Mutually exclusive   | ✅ Multiple allowed   | ❌ Don't own | ❌ Don't own         |
| Shared      | ❌ Has RC    | ❌ Multiple owners      | ✅ Read access        | ✅ Inc RC    | ✅ Create weak       |
| Watched     | ❌ Weak only | ❌ Weak only            | ❌ Might be dead      | ❌ Weak only | ✅ Multiple weak     |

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

### Temporary Modification

```razorforge
func modify_temporarily(data: Hijacked<List<i32>>) {
    data.push(42)
    data.sort!()
    # hijacked automatically returned to owner at scope end
}
```

### Safe Dead Reference Handling

```razorforge
func safe_access(watched: Watched<Node>) {
    # Check if still alive
    if watched.reveal!() is Node node {
        process!(node)
    } else {
        write!("Reference is dead")
    }
}
```

## Debug vs Release Behavior

- **Debug Mode**: Dead references marked as `0xDEAD_BEEF` for educational purposes, runtime checks active
- **Release Mode**: No runtime checks for performance
- **danger! Blocks**: No safety checks in any mode

Note: Use-after-free is prevented at compile time. The runtime deadref marking is for learning/debugging only.

## Comparison with Other Languages

| Feature                  | RazorForge                                   | Rust                          | C++                             |
|--------------------------|----------------------------------------------|-------------------------------|---------------------------------|
| **Ownership Transfer**   | `steal!()` explicit                          | Move (implicit)               | Move semantics (often implicit) |
| **Mutable Reference**    | `Hijacked<T>` via `hijack!()`                | `&mut T`                      | Raw pointer or reference        |
| **Immutable Reference**  | `Referred<T>` via `refer!()`                 | `&T`                          | `const T*` or `const T&`        |
| **Reference Counting**   | `Shared<T>` via `share!()`                   | `Rc<RefCell<T>>`              | `std::shared_ptr<T>`            |
| **Weak References**      | `Watched<T>` via `watch!()`                  | `Weak<T>`                     | `std::weak_ptr<T>`              |
| **Lifetime Annotations** | ❌ None needed                                | ✅ Required `'a`, `'b`, etc.   | ❌ None                          |
| **Wrapper Requirement**  | ✅ Mandatory for classes                      | ❌ Optional                    | ❌ Optional (smart ptrs)         |
| **Explicit Operations**  | ✅ Mandatory mostly†                          | ❌ Implicit moves              | ❌ Often implicit                |
| **Data Races**           | Prevented by `hijack!` rules                 | Prevented by borrow checker   | ⚠️ Possible                     |
| **Use After Free**       | ❌ Compile error                              | ❌ Compile error               | ⚠️ Undefined behavior           |
| **Automatic Deref**      | ✅ `reveal!()` auto-inserted                  | ❌ Explicit `*` or `.`         | ✅ Operator overloading          |
| **Memory Safety**        | Compile-time only                            | Compile-time only             | Manual responsibility           |
| **Raw Pointers**         | `Obtained<T>` via `obtain()` in danger! zone | `*const T`/`*mut T` in unsafe | ✅ Everywhere                    |
| **Learning Curve**       | Moderate (explicit ops)                      | Steep (lifetime complexity)   | Moderate (but error-prone)      |

† `steal!()` for assignment and `reveal!()` before property access is implicit