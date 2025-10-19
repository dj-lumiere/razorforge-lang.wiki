# Cake Data Types

Welcome to Cake's type system—simple, safe, and productive. Three core types let you model any application with clarity
and confidence.

---

## Overview

| Type         | Purpose                       | Semantics         | Memory     | Analogy        |
|:-------------|:------------------------------|:------------------|:-----------|:---------------|
| **`record`** | Simple, disposable values     | Copy (value)      | Stack      | **Brick**      |
| **`entity`** | Complex objects with identity | Share (reference) | Heap (ARC) | **Steel Beam** |
| **`choice`** | One of several named states   | Enumeration       | Stack      | **Switch**     |

---

## The Three Types

### 1. `record` — The Brick

**For simple values.** Coordinates, colors, settings.

```cake
record Point:
    x: f32
    y: f32

let p1 = Point(10.0, 20.0)
let p2 = p1  # Copied
p2.x = 99.0
show(p1.x)  # 10.0 (unchanged)

# Use 'with' to create modified copies
let p3 = p1 with { y: 5.0 }  # Point(x: 10.0, y: 5.0)

# Value equality
show(Point(10.0, 20.0) == Point(10.0, 20.0))  # true
```

**[Full documentation →](https://github.com/dj-lumiere/razorforge-lang/wiki/Cake-Records)**

---

### 2. `entity` — The Steel Beam

**For complex objects with identity.** Users, documents, connections.

```cake
entity User:
    name: Text

let u1 = User("Alice")
let u2 = u1  # Shared reference
u2.name = "Alice Smith"
show(u1.name)  # "Alice Smith" (same object!)

# Equality operators
let u3 = User("Alice Smith")
show(u1 == u3)   # Value equality (compares content) - true
show(u1 === u3)  # Reference equality (checks if same instance) - false
show(u1 === u2)  # true (same instance)
```

**Automatic memory management:** Reference counting + garbage collection.

**[Full documentation →](https://github.com/dj-lumiere/razorforge-lang/wiki/Cake-Entities)**

---

### 3. `choice` — The Switch

**For one of several states.** Status values, roles, modes.

```cake
choice AppStatus:
    LOADING,
    RUNNING,
    PAUSED,
    ERROR

when status:
    is AppStatus.LOADING => show("Please wait..."),
    is AppStatus.RUNNING => show("Welcome!"),
    else => alert("Error occurred")
```

**[Full documentation →](https://github.com/dj-lumiere/razorforge-lang/wiki/Cake-Choices)**

---

## Type System Principles

### Universal Root: `CakeObject`

All types inherit from `CakeObject`:

```
CakeObject
├── Integer, Decimal, Fraction
├── Boolean, Text
├── List<T>, Dict<K,V>, Set<T>
└── User-defined entities
```

### Automatic Numeric Conversions

Numeric types interoperate automatically:

**Hierarchy:** `Decimal` > `Fraction` > `Integer`

```cake
let a: Integer = 42
let b: Decimal = 3.14
let c = a + b  # Decimal (auto-promoted)
```

### Nullable Types

Use `?` for optional values:

```cake
let maybe: Integer? = try_get_value()
unless maybe:
    return
# Auto-unwrapped here
```

---

## Quick Decision Guide

| I need...                        | Use         | Because                         |
|:---------------------------------|:------------|:--------------------------------|
| Coordinates, colors              | `record`    | Cheap to copy, value semantics  |
| User, Document, Connection       | `entity`    | Shared state, unique identity   |
| Status, role, enum               | `choice`    | Type-safe states                |
| Dynamic collections (List, Dict) | in `entity` | Only entities hold dynamic data |

---

## Documentation

### Core Types

- **[Records](https://github.com/dj-lumiere/razorforge-lang/wiki/Cake-Records)** — Value types
- **[Entities](https://github.com/dj-lumiere/razorforge-lang/wiki/Cake-Entities)** — Reference types
- **[Choices](https://github.com/dj-lumiere/razorforge-lang/wiki/Cake-Choices)** — Enumerations

### Related

- **[Entity Access Modifiers](https://github.com/dj-lumiere/razorforge-lang/wiki/Entity-Access-Modifiers)** — Access
  control
- **[Memory Model](https://github.com/dj-lumiere/razorforge-lang/wiki/Cake-Memory-Model)** — ARC and GC
- **[Concurrency](https://github.com/dj-lumiere/razorforge-lang/wiki/Cake-Concurrency-Model)** — Thread safety

---

*Three simple types. Infinite possibilities.*
