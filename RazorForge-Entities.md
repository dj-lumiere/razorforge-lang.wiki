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

## Available Methods and Operators

| Method / Operator | Type            | Description                                                                                                                                 |
|-------------------|-----------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| `to_text()`       | Instance Method | Returns a string representation of the entity's state, typically showing the type and unique ID. Essential for displaying objects.          |
| `to_debug()`      | Instance Method | Returns a detailed debug string showing the entity's internal state and identity.                                                           |
| `memory_size()`   | Instance Method | Returns the current size of the entity in bytes. Can be dynamic since entities can contain collections.                                     |
| `id()`            | Instance Method | Returns the entity's unique identity. Essential since entities are defined by their unique identity.                                        |
| `copy()`          | Instance Method | Creates a deep copy of the entity, providing an independent duplicate. Essential for when you need a separate object with the same content. |
| `==`, `!=`        | Operator        | Value equality: compares entities by their content. More intuitive default for equality checks.                                             |
| `is`, `isnot`     | Operator        | Type check - verifies if a value is of a specific entity type.                                                                              |
| `===`, `!==`      | Operator        | Reference equality - checks if two variables point to the exact same object instance. Essential for explicit identity checks.               |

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
