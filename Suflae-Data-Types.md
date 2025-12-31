# Suflae Data Types

Welcome to Suflae's type system—simple, safe, and productive. Four core types let you model any application with
clarity
and confidence.

---

## Overview

| Type          | Purpose                       | Semantics             | Analogy        |
|:--------------|:------------------------------|:----------------------|:---------------|
| **`record`**  | Simple, disposable values     | Copy (value)          | **Brick**      |
| **`entity`**  | Complex objects with identity | Share (reference)     | **Steel Beam** |
| **`choice`**  | One of several named states   | Enumeration           | **Switch**     |
| **`variant`** | Unpacking multi-shaped data   | Local-only random box | **Random Box** |

---

## The Four Types

### 1. `record` — The Brick

**For simple values.** Coordinates, colors, settings.

```suflae
record Point:
    var x: F32
    var y: F32

let p1 = Point(10.0, 20.0)
let p2 = p1  # Copied
p2.x = 99.0
show(p1.x)  # 10.0 (unchanged)

# Use 'with' to create modified copies
let p3 = p1 with { y: 5.0 }  # Point(x: 10.0, y: 5.0)

# Value equality
show(Point(10.0, 20.0) == Point(10.0, 20.0))  # true
```

**[Full documentation →](https://github.com/dj-lumiere/razorforge-lang/wiki/Suflae-Records)**

---

### 2. `entity` — The Steel Beam

**For complex objects with identity.** Users, documents, connections.

```suflae
entity User:
    var name: Text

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

**Automatic memory management:** Reference counting and garbage collection.

**[Full documentation →](https://github.com/dj-lumiere/razorforge-lang/wiki/Suflae-Entities)**

---

### 3. `choice` — The Switch

**For one of several states.** Status values, roles, modes.

```suflae
choice AppStatus:
    LOADING
    RUNNING
    PAUSED
    ERROR

when status:
    is LOADING => show("Please wait...")
    is RUNNING => show("Welcome!")
    else => alert("Error occurred")
```

**[Full documentation →](https://github.com/dj-lumiere/razorforge-lang/wiki/Suflae-Choices)**

---

### 4. `variant` — The Random Box

**For unpacking multi-shaped data immediately.** Can't store, pass, or reuse—open it right away.

```suflae
variant NetworkEvent:
    CONNECT
    DISCONNECT
    DATA_RECEIVED: Text

routine handle_network():
    let event = get_event()  # Create locally

    # Open immediately
    when event:
        is CONNECT:
            show("Connected!")
        is DATA_RECEIVED payload:
            process(payload)  # Extract the data
        is DISCONNECT:
            show("Disconnected")
    # event is gone - box dismantled
```

**Key rules:** Local variables only. Can return from functions (producer-consumer). Can't store in fields, pass as
parameters, copy, or reassign.

**[Full documentation →](https://github.com/dj-lumiere/razorforge-lang/wiki/Suflae-Variants)**

---

## Type System Principles

### No Top Type

Suflae has **no universal `Any` type**. Instead, use **protocols** when you need to work with different types:

```suflae
# Use protocols for polymorphism
protocol Representable:
    routine to_text() -> Text

routine display<T>(item: T)
requires T follows Representable:
    Console.show(item.to_text())

# Works with any type that follows Representable
display(42)
display("hello")
display(my_user)
```

For collections with mixed types, use a common protocol:

```suflae
let items: List<Representable> = [user1, document, message]
for item in items:
    Console.show(item.to_text())
```

### Bottom Type: `Blank`

`Blank` represents computations that never return:

```suflae
routine exit(code: Integer) -> Blank:
    # Never returns
    pass

routine infinite_loop() -> Blank:
    loop:
        pass
```

### Automatic Numeric Conversions

Numeric types interoperate automatically:

**Hierarchy:** `Decimal` > `Fraction` > `Integer`

```suflae
let a: Integer = 42
let b: Decimal = 3.14
let c = a + b  # Decimal (auto-promoted)
```

### Nullable Types

Use `?` for optional values:

```suflae
let maybe: Integer? = try_get_value()
unless maybe:
    return
# Auto-unwrapped here
```

---

### Extension Methods

You can add methods to any type from anywhere using extension syntax. This allows extending types you don't own.

```suflae
# Extend Integer with a new method
routine Integer.is_even() -> Bool:
    return me % 2 == 0

routine Integer.squared() -> Integer:
    return me * me

# Use the extension methods
let x = 42
show(x.is_even())   # Output: true
show(x.squared())   # Output: 1764

# Extend an entity
routine List<T>.second!() -> T:
    if me.length() < 2:
        absent
    return me[1]
```

---

## Quick Decision Guide

| I need...                        | Use         | Because                           |
|:---------------------------------|:------------|:----------------------------------|
| Coordinates, colors              | `record`    | Cheap to copy, value semantics    |
| User, Document, Connection       | `entity`    | Shared state, unique identity     |
| Status, role, enum               | `choice`    | Type-safe states                  |
| Unpack multi-shaped data locally | `variant`   | Random box, immediate dismantling |
| Dynamic collections (List, Dict) | in `entity` | Only entities hold dynamic data   |

---

## Documentation

### Core Types

- **[Records](https://github.com/dj-lumiere/razorforge-lang/wiki/Suflae-Records)** — Value types
- **[Entities](https://github.com/dj-lumiere/razorforge-lang/wiki/Suflae-Entities)** — Reference types
- **[Choices](https://github.com/dj-lumiere/razorforge-lang/wiki/Suflae-Choices)** — Enumerations
- **[Variants](https://github.com/dj-lumiere/razorforge-lang/wiki/Suflae-Variants)** — Random boxes for unpacking

### Related

- **[Entity Access Modifiers](https://github.com/dj-lumiere/razorforge-lang/wiki/Entity-Access-Modifiers)** — Access
  control
- **[Memory Model](https://github.com/dj-lumiere/razorforge-lang/wiki/Suflae-Memory-Model)** — ARC and GC
- **[Concurrency](https://github.com/dj-lumiere/razorforge-lang/wiki/Suflae-Concurrency-Model)** — Thread safety

---

*Four simple types. Infinite possibilities.*
