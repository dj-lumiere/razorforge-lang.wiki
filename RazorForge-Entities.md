# Entities in RazorForge

## Overview

An `entity` in RazorForge represents **complex objects with a dynamic lifetime and size**. This is your primary tool for
building the stateful, runtime-managed parts of your program.

## The "Why" of Entities

Use an `entity` when you need:

- Complex objects with unique identity
- Objects with **dynamic size** (containing `List`, `Dict`, etc.)
- Runtime-managed stateful objects
- Objects that can be shared across the application

### The Dynamic Space and Allocation Strategy Requirement

The `entity` keyword is **only available when the dynamic memory space is configured** in your freestanding mode
configuration (`target/declare.toml`), along with an allocation strategy. If you're using OS-symbiotic mode, the dynamic
space is always available.

```toml
# target/declare.toml (freestanding mode)
[memory.spaces]
dynamic = { region = "heap", size = "256kib", start = "0x20010000" }

[memory.allocation]
strategy = "bump"  # or "buddy", "slab", etc.
```

Without a dynamic space and allocation strategy defined, attempting to use `entity` will result in a compile error.

**[See Memory Model documentation →](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Memory-Model)** for
detailed information on memory spaces and allocation strategies.

---

## The Steel Beam Analogy

Think of an `entity` as a **steel beam** in a building:

- It's a unique, structural component with a specific identity
- Different parts of the building can connect to the same beam
- If the beam is modified, everyone sees the change
- The beam persists as long as it's structurally needed

## Core Semantics

### Reference Semantics with Explicit Sharing

In RazorForge, entities follow the **Theatrical Memory Model**: all sharing and ownership transfers must be explicit.
Simple assignment is a compile error.

```razorforge
entity Document {
    var title: Text<letter32>
}

let doc1 = Document(title: "My Doc")
# let doc2 = doc1  # COMPILE ERROR! Must be explicit.
let doc2 = doc1.share()  # OK: Creates an explicit shared reference
```

**[See Memory Model documentation →](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Memory-Model)** for
complete details on the Theatrical Memory Model and access patterns.

### Dynamic Size

Unlike `record` and `resident`, entities can have **dynamic size**:

```razorforge
entity Database {
    var records: List<Text>  # Dynamic size
}

routine Database.add_record(record: Text) {
    me.records.append(record)
}
```

### Temporary Access with `.view()` and `.hijack()`

Entities support **inline access methods** for safe, temporary access. These tokens are **inline-only** and cannot be
stored in variables.

**`.view()`** - Inline read-only access

```razorforge
# Inline use only - cannot be stored
show(doc.view().title)
show(doc.view().id())
compare(doc.view(), doc.view())  # OK: Multiple inline views allowed
```

**`.hijack()`** - Inline exclusive access

```razorforge
# Inline use only - cannot be stored
doc.hijack().title = "Updated"
doc.hijack().version += 1
```

**Scoped access** – For multiple operations

```razorforge
hijacking doc as h {
    h.title = "Updated"
    h.version += 1
    process(h)
}

viewing doc as v {
    show(v.title)
    show(v.version)
}
```

**`.consume()`** - Ownership transfer (explicit)

```razorforge
let node = Node(42)
list.push(node.consume())  # Explicit: node becomes deadref
```

**[Complete access rules →](RazorForge-Memory-Access-Rules)**

## Key Rules

* Has **reference semantics**.
* Its size can be **dynamic** (it can contain a `List`, `Dict`, etc.).
* Lives in the **`dynamic`** memory space (the heap).
* Follows the **Theatrical Memory Model**: all sharing and ownership transfers must be explicit. Simple assignment is a
  compile error.

## Compiler-Generated Methods (Overridable)

All entities automatically get these methods with default implementations. You can override any of them:

| Method Signature                         | Type     | Default Behavior                                               | When to Override                    |
|------------------------------------------|----------|----------------------------------------------------------------|-------------------------------------|
| `EntityType.to_text() -> Text`           | Instance | Type name with public/internal/family fields only              | Custom display format               |
| `EntityType.to_debug() -> Text`          | Instance | All fields including private, with ID                          | Deep inspection format              |
| `EntityType.memory_size() -> MemorySize` | Instance | Shallow size (structural data only, not actual allocated data) | Deep memory accounting              |
| `EntityType.hash() -> s64`               | Instance | **NOT AVAILABLE** (entities not hashable except `Text<T>`)     | N/A                                 |
| `EntityType.id() -> u64`                 | Instance | Unique object identity (memory address-based)                  | Never override                      |
| `EntityType.copy!() -> EntityType`       | Instance | Deep copy of all fields                                        | Custom copy logic                   |
| `EntityType.__eq__(you: Me) -> bool`     | Operator | Field-by-field value comparison                                | Custom equality logic               |
| `EntityType.__ne__(you: Me) -> bool`     | Operator | `not (me == you)`                                              | Never override (Compiler Generated) |
| `===`, `!==`                             | Operator | Reference equality/inequality check                            | Special compiler operator           |
| `is`, `isnot`                            | Operator | Type check                                                     | Built-in, cannot override           |

**Important Notes:**

- **Entities are NOT hashable** and cannot be used as `Dict` keys or in `Set` collections
- **Exception:** `Text<T>` is the only hashable entity (immutable, extremely common use case)
- Use `===` and `!==` for reference equality (same object instance)
- Use `==` and `!=` for value equality (same content)

### Default Implementations

```razorforge
entity Document {
    let id: u64
    var title: Text
    var content: Text
    private var internal_state: s32
}

# Compiler generates (you can override any of these):

# 1. to_text() - User-facing display (public/internal/family fields only)
routine Document.to_text() -> Text {
    return f"Document(id: {me.id}, title: {me.title})"
    # Note: internal_state is private, not shown
}

# 2. to_debug() - Debug display (ALL fields including private)
routine Document.to_debug() -> Text {
    return f"Document@{me.id()}(id: {me.id}, title: {me.title}, content: {me.content}, internal_state: {me.internal_state})"
}

# 3. memory_size() - Shallow size (struct only, not heap allocations)
routine Document.memory_size() -> MemorySize {
    return MemorySize(32)  # Size of Document struct itself (not Text heap data)
}

# 4. id() - Unique identity (NEVER override this)
routine Document.id() -> u64 {
    return internal_object_id(me)  # Based on memory address
}

# 5. copy!() - Deep copy
routine Document.copy!() -> Document {
    return Document(
        id: me.id,
        title: me.title.copy!(),
        content: me.content.copy!(),
        internal_state: me.internal_state
    )
}

# 6. __eq__() - Value equality (field comparison)
routine Document.__eq__(you: Document) -> bool {
    return me.id == you.id and
           me.title == you.title and
           me.content == you.content and
           me.internal_state == you.internal_state
}

# 7. __ne__() - Not equal
routine Document.__ne__(you: Document) -> bool {
    return not (me == you)
}

# Note: ===, !==, is, isnot are special compiler operators and cannot be overridden
```

### Overriding Methods

Override when the default behavior isn't suitable:

```razorforge
entity User {
    let user_id: u64
    var name: Text
    var email: Text
    private var password_hash: Text
}

# Override to_text() for security (hide sensitive data)
routine User.to_text() -> Text {
    return f"User(id: {me.user_id}, name: {me.name})"
    # Don't show email or password_hash
}

# Override to_debug() to show more context
routine User.to_debug() -> Text {
    return f"User@{me.id()}(user_id: {me.user_id}, name: {me.name}, email: {me.email}, has_password: {me.password_hash.length() > 0})"
    # Show whether password exists, but not the hash itself
}

# Override memory_size() for deep accounting
entity DocumentTree {
    var root: Document
    var children: List<Document>
}

routine DocumentTree.memory_size() -> MemorySize {
    var total = MemorySize(16)  # Struct overhead
    total += me.root.memory_size()
    for child in me.children {
        total += child.memory_size()
    }
    return total
}

# Override __eq__() for custom equality (e.g., by ID only)
entity Product {
    let product_id: u64
    var name: Text
    var price: f64
}

routine Product.__eq__(you: Product) -> bool {
    # Consider products equal if they have the same ID
    # (ignore name/price changes)
    return me.product_id == you.product_id
}

# Override copy!() for custom copy logic
entity Connection {
    var socket: SocketHandle
    var buffer: List<u8>
}

routine Connection.copy!() -> Connection {
    # Don't copy the socket - create a new one
    return Connection(
        socket: create_new_socket(),
        buffer: me.buffer.copy!()
    )
}
```

## Hashing and Collections

**Entities are not hashable** and cannot be used as `Dict` keys or in `Set` collections, with **one exception**:
`Text<T>`.

**Exception: `Text<T>` is hashable** since it is immutable and using text as dictionary keys is an extremely common
pattern for configuration maps, caches, and lookups.

```razorforge
# ✓ Text can be used as Dict key (the only hashable entity)
let config: Dict<Text<letter32>, s32> = {}
config.insert("max_connections", 100)
config.insert("timeout", 5000)

# ✗ Other entities cannot be used as keys or in sets
entity Document { title: Text<letter32> }
# let docs: Set<Document> = {}  # COMPILE ERROR: Document is not hashable
# let map: Dict<Document, s32> = {}  # COMPILE ERROR: Document is not hashable

# ✓ Use records for hashable keys instead
record DocumentId {
    id: u64
}
let map: Dict<DocumentId, Document> = {}
```

If you need to use entities as keys, extract an immutable record key based on `id()` or other stable fields.

## Field Mutability

Entity fields **MUST** declare `var` or `let` for mutability:

- **`var`** - Mutable field (can be modified after construction)
- **`let`** - Immutable field (set once at construction, cannot be modified)

```razorforge
entity Document {
    let id: u64              # Immutable - set once at construction
    var title: Text          # Mutable - can be changed
    var version: s32         # Mutable
}

let doc = Document(id: 1, title: "Draft", version: 1)

# ✅ Allowed - modifying var fields
hijacking doc as d {
    d.title = "Final Version"
    d.version = 2
}

# ❌ Compile Error - cannot modify let field
hijacking doc as d {
    d.id = 2  # ERROR: Cannot mutate immutable field 'id'
}
```

### Hijacking Scope Example

```razorforge
entity User {
    let user_id: u64         # Immutable
    var name: Text           # Mutable
    var email: Text          # Mutable
}

let user = User(user_id: 42, name: "Alice", email: "alice@example.com")

hijacking user as u {
    # ✅ Modify mutable fields
    u.name = "Alice Smith"
    u.email = "alice.smith@example.com"

    # ❌ ERROR: Cannot modify immutable field
    # u.user_id = 100  # Compile error
}
```

## Example Usage

```razorforge
entity Document {
    let id: u64              # Immutable field
    var title: Text          # Mutable field
}

let doc1 = Document(id: 1, title: "My Doc")
# let doc2 = doc1  # COMPILE ERROR! Must be explicit in RazorForge
let doc2 = doc1.share()  # OK: Creates an explicit shared reference
let doc3 = Document(id: 2, title: "My Doc")
let doc4 = doc1.copy!()  # Deep copy

# Using instance methods
show(doc1.to_text())       # Output: "Document(title: My Doc)"
show(doc1.to_debug())      # Output: (detailed debug representation)
show(doc1.memory_size())   # Output: (size in bytes, varies with Text length)
show(doc1.id())            # Output: 98765 (unique identifier)

# Value equality - compares by content
show(doc1 == doc3)  # Output: true (same content, different objects)
show(doc1 == doc2)  # Output: true (same object, same content)

# Reference equality - checks if same instance
show(doc1 === doc2)  # Output: true (same object instance)
show(doc1 === doc3)  # Output: false (different objects, same content)
show(doc1 === doc4)  # Output: false (copy is a different object)

# Type checking
show(doc1 is Document)  # Output: true

# Deep copying with copy()
let doc5 = doc1.copy!()
doc5.title = "New Title"
show(doc1.title)  # Output: "My Doc" (copy is independent)
show(doc5.title)  # Output: "New Title"
```

## Complete Example: Task Manager

```razorforge
entity Task {
    var title: Text,
    var completed: bool
}

routine Task.mark_complete() {
    me.completed = true
}

entity TaskManager {
    var tasks: List<Task>
}

routine TaskManager.add_task(title: Text) {
    let task = Task(title: title, completed: false)
    me.tasks.append(task)
}

routine TaskManager.complete_task(index: s32) {
    if index < me.tasks.length() {
        me.tasks[index].mark_complete()
    }
}

routine TaskManager.count_completed() -> s32 {
    var count = 0
    for task in me.tasks {
        if task.completed {
            count += 1
        }
    }
    return count
}

routine start() {
    let manager = TaskManager(tasks: List<Task>())

    manager.add_task("Write documentation")
    manager.add_task("Review code")
    manager.add_task("Deploy application")

    manager.complete_task(0)
    manager.complete_task(1)

    show(manager.count_completed())  # Output: 2

    # Share the manager
    let shared_mgr = manager.share()
    shared_mgr.complete_task(2)

    show(manager.count_completed())  # Output: 3 (shared reference!)
}
```

## The Theatrical Memory Model

RazorForge requires **explicit memory operations** for entities:

```razorforge
entity Data {
    var value: s32
}

let data = Data(value: 42)

# Explicit operations required:
let retained = data.retain()              # Single-threaded RC
let shared = data.share(policy: Mutex)    # Multi-threaded Arc + Mutex

# With thread-safe sharing, you need scoped access
seizing shared as s {
    s.value = 100
}  # Lock automatically released
```

This explicitness provides:

- **Clear ownership**—Always know who owns what
- **No surprises**—Memory behavior is predictable
- **Performance control**—Choose the right sharing strategy
- **Thread safety**—Opt-in when needed

## When to Use Entity vs Resident vs Record

| Aspect        | `entity`                | `resident`                   | `record`       |
|---------------|-------------------------|------------------------------|----------------|
| **Semantics** | Reference (Dynamic)     | Reference (Fixed, Permanent) | Value (Copied) |
| **Size**      | Dynamic ✓               | Fixed                        | Fixed          |
| **Memory**    | Heap (dynamic)          | Persistent or Dynamic        | Stack          |
| **Global?**   | No ✗                    | Yes ✓                        | No ✗           |
| **Contains**  | Anything                | Records, Residents           | Records only   |
| **Explicit**  | Yes (share/copy!)       | Yes (hijack)                 | N/A            |
| **Use case**  | Complex runtime objects | Global state                 | Simple values  |
| **Analogy**   | Steel Beam              | Foundational Pillar          | Brick          |

## Inheritance and Extension

### Entities are Open by Default

Entities can be inherited (subclassed) without any special modifier. Use `sealed` keyword to prevent inheritance.

```razorforge
# Base entity - can be inherited
entity Animal {
    var name: Text
}

routine Animal.speak() {
    show("...")
}

# Derived entity
entity Dog from Animal {
    var breed: Text
}

override routine Dog.speak() {
    show("Woof!")
}

# Sealed entity - cannot be inherited
sealed entity FinalClass {
    var value: s32
}

# ❌ CE: Cannot inherit from sealed entity
# entity Derived from FinalClass { }

let dog = Dog(name: "Buddy", breed: "Labrador")
dog.speak()  # Output: "Woof!"
```

### Routines are Final by Default

Routines (methods) cannot be overridden unless marked with `open` keyword in the parent. Use `override` keyword to
explicitly override.

```razorforge
entity Vehicle {
}

open routine Vehicle.start() {
    show("Starting vehicle")
}

routine Vehicle.stop() {  # Final - cannot be overridden
    show("Stopping vehicle")
}

entity Car from Vehicle {
}

override routine Car.start() {
    show("Starting car engine")
}

# ❌ CE: Cannot override final routine
# override routine Car.stop() { }
```

### Inheritance Keywords

| Keyword    | Target  | Effect                                        |
|------------|---------|-----------------------------------------------|
| `sealed`   | Entity  | Prevents inheritance (makes entity final)     |
| `open`     | Routine | Allows routine to be overridden in subclasses |
| `override` | Routine | Explicitly marks routine as overriding parent |

### Summary

| Aspect             | Default  | Modifier                                |
|--------------------|----------|-----------------------------------------|
| Entity inheritance | Open     | `sealed` to prevent                     |
| Routine override   | Final    | `open` to allow, `override` to override |
| Extension methods  | Anywhere | Can extend any type from any file       |

## See Also

- [RazorForge Memory Model](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Memory-Model)—Theatrical
  Memory
  Model, memory spaces, and allocation strategies
- [RazorForge Records](RazorForge-Records.md)—Value types
- [RazorForge Residents](RazorForge-Residents.md)—Fixed-size reference types for permanent objects
- [Entity Access Modifiers](Entity-Access-Modifiers.md)—Access control for entities and residents
- [RazorForge Data Types](RazorForge-Data-Types.md)—Overview of the type system
