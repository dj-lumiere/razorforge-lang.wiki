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
    title: Text<letter>
}

let doc1 = Document(title: "My Doc")
# let doc2 = doc1  # COMPILE ERROR! Must be explicit.
let doc2 = doc1.share!()  # OK: Creates an explicit shared reference
```

**[See Memory Model documentation →](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Memory-Model)** for
complete details on the Theatrical Memory Model and access patterns.

### Dynamic Size

Unlike `record` and `resident`, entities can have **dynamic size**:

```razorforge
entity Database {
    records: List<Text>  # Dynamic size

    recipe add_record(record: Text) {
        me.records.append(record)
    }
}
```

### Scoped Access with `viewing` and `hijacking`

Entities support **scoped access patterns** for safe, temporary access:

**`viewing`** - Read-only scoped access (copyable)

```razorforge
viewing doc as v {
    show(v.title)
    show(v.id())
    compare(v, v)  # OK: Can pass same viewed token multiple times
}
```

**`hijacking`** - Exclusive scoped access (unique)

```razorforge
hijacking doc as h {
    h.title = "Updated"
    h.version += 1
    # process(h, h)  # ERROR: Cannot pass same hijacked token twice
}
```

**[Complete scoped access rules →](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Memory-Access-Rules)**

## Key Rules

* Has **reference semantics**.
* Its size can be **dynamic** (it can contain a `List`, `Dict`, etc.).
* Lives in the **`dynamic`** memory space (the heap).
* Follows the **Theatrical Memory Model**: all sharing and ownership transfers must be explicit. Simple assignment is a
  compile error.

## Available Methods and Operators

| Method / Operator | Type            | Description                                                                                                                                              |
|-------------------|-----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| `to_text()`       | Instance Method | Returns a string representation of the entity's state, typically showing the type and unique ID. Essential for showing objects.                          |
| `to_debug()`      | Instance Method | Returns a detailed debug string showing the entity's internal state and identity.                                                                        |
| `memory_size()`   | Instance Method | Returns the current size of the entity in bytes. Can be dynamic since entities can contain collections.                                                  |
| `id()`            | Instance Method | Returns the entity's unique identity. Essential since entities are defined by their unique identity.                                                     |
| `hash()`          | Instance Method | (Optional) Returns a hash value based on the entity's stable `id()`. <br>Allows entities to be safely used in `Set` or as `Dict` keys by identity. <br/> |
| `copy()`          | Instance Method | Creates a deep copy of the entity, providing an independent duplicate. Essential for when you need a separate object with the same content.              |
| `==`              | Operator        | Value equality - compares entities by their content. `Document("Title") == Document("Title")` returns `true`. More intuitive default.                    |
| `is`              | Operator        | Type check - verifies if a value is of a specific entity type.                                                                                           |
| `===`             | Operator        | Reference equality - checks if two variables point to the exact same object instance. Essential for explicit identity checks.                            |

## Example Usage

```razorforge
entity Document {
    title: Text
}

let doc1 = Document(title: "My Doc")
# let doc2 = doc1  # COMPILE ERROR! Must be explicit in RazorForge
let doc2 = doc1.share!()  # OK: Creates an explicit shared reference
let doc3 = Document(title: "My Doc")
let doc4 = doc1.clone!()  # Deep copy

# Using instance methods
show(doc1.to_text())       # Output: "Document(id: 98765, title: My Doc)"
show(doc1.to_debug())      # Output: (detailed debug representation)
show(doc1.memory_size())   # Output: (size in bytes, varies with Text length)
show(doc1.id())            # Output: 98765 (unique identifier)
show(doc1.hash())          # Output: (hash based on id)

# Value equality - compares by content
show(doc1 == doc3)  # Output: true (same content, different objects)
show(doc1 == doc2)  # Output: true (same object, same content)

# Reference equality - checks if same instance
show(doc1 === doc2)  # Output: true (same object instance)
show(doc1 === doc3)  # Output: false (different objects, same content)
show(doc1 === doc4)  # Output: false (clone is a different object)

# Type checking
show(doc1 is Document)  # Output: true

# Entities can be used in collections by identity
let documents: Set<Document> = {}
documents.add(doc1)
documents.add(doc2)  # Won't add duplicate (same identity as doc1)
documents.add(doc3)  # Will add (different identity)
show(documents.size())  # Output: 2

# Deep copying with clone()
doc4.title = "New Title"
show(doc1.title)  # Output: "My Doc" (clone is independent)
show(doc4.title)  # Output: "New Title"
```

## Complete Example: Task Manager

```razorforge
entity Task {
    title: Text,
    completed: bool

    recipe mark_complete() {
        me.completed = true
    }
}

entity TaskManager {
    tasks: List<Task>

    recipe add_task(title: Text) {
        let task = Task(title: title, completed: false)
        me.tasks.append(task)
    }

    recipe complete_task(index: s32) {
        if index < me.tasks.length() {
            me.tasks[index].mark_complete()
        }
    }

    recipe count_completed() -> s32 {
        var count = 0
        for task in me.tasks {
            if task.completed {
                count += 1
            }
        }
        return count
    }
}

recipe main() {
    let manager = TaskManager(tasks: List<Task>())

    manager.add_task("Write documentation")
    manager.add_task("Review code")
    manager.add_task("Deploy application")

    manager.complete_task(0)
    manager.complete_task(1)

    show(manager.count_completed())  # Output: 2

    # Share the manager
    let shared_mgr = manager.share!()
    shared_mgr.complete_task(2)

    show(manager.count_completed())  # Output: 3 (shared reference!)
}
```

## The Theatrical Memory Model

RazorForge requires **explicit memory operations** for entities:

```razorforge
entity Data {
    value: s32
}

let data = Data(value: 42)

# Explicit operations required:
let shared = data.share!()           # Single-threaded RC
let thread_safe = data.thread_share!()    # Multi-threaded Arc + Mutex

# With thread-safe sharing, you need locks
let guard = thread_safe.lock!()
guard.value = 100
drop(guard)  # Release lock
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
| **Explicit**  | Yes (share!/clone!)     | Yes (hijack)                 | N/A            |
| **Use case**  | Complex runtime objects | Global state                 | Simple values  |
| **Analogy**   | Steel Beam              | Foundational Pillar          | Brick          |

## See Also

- [RazorForge Memory Model](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Memory-Model)—Theatrical
  Memory
  Model, memory spaces, and allocation strategies
- [RazorForge Records](RazorForge-Records.md)—Value types
- [RazorForge Residents](RazorForge-Residents.md)—Fixed-size reference types for permanent objects
- [Entity Access Modifiers](Entity-Access-Modifiers.md)—Access control for entities and residents
- [RazorForge Data Types](RazorForge-Data-Types.md)—Overview of the type system
