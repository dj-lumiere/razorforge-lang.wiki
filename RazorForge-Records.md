# Records in RazorForge

## Overview

A `record` in RazorForge is a **value type** for simple values where the content *is* the identity. Used for
coordinates, math vectors, or small data packets that are inexpensive to copy.

## The "Why" of Records

Use a `record` when you need:

- Simple values like coordinates, colors, or configuration data
- Data that should be copied rather than shared
- Fixed-size data structures
- Stack-allocated data for performance

## The Brick Analogy

Think of a `record` as a **brick**:

- It's a simple, self-contained unit
- When you need another one, you make a copy
- Changing one brick doesn't affect any other brick
- Each brick is independent and complete

## Core Semantics

### Value Semantics (Always Copied)

In RazorForge, `record`s have **value semantics**. Assignment copies the entire value. Records are **immutable** - use the `with` statement to create modified copies.

```razorforge
record Point {
    x: f32
    y: f32
}

let p1 = Point(x: 1.0, y: 2.0)
let p2 = p1  # p2 is a complete copy

# Use 'with' to create modified copies
let p3 = p1 with (x: 99.0)  # Creates Point(x: 99.0, y: 2.0)
show(p1.x)  # Output: 1.0 (original unchanged)
show(p3.x)  # Output: 99.0 (new copy)
```

### Record Field Declaration Syntax

Records declare fields **without** `var` or `let` keywords:

```razorforge
# ✅ Correct
record Point {
    x: f32
    y: f32
}

# ❌ Incorrect - Don't use var/let in records
record Point {
    var x: f32  # ERROR: Records don't use var/let
    var y: f32
}
```

**Why no `var`/`let`?** Records are immutable value types. All fields are implicitly immutable.

**Only entities and residents use `var`/`let`** to specify field mutability.

## Key Rules

* Has **value semantics**. Assignment copies the entire value.
* **Immutable** - Use the `with` statement (lens syntax) to create modified copies.
* Fields declared **without** `var`/`let` keywords (entities/residents use `var`/`let` for field mutability).
* Mostly lives in the **`temporary`** memory space (the stack), but `record` inside `entity` lives in `dynamic` and `record` inside `resident` lives in `persistent`.
* Must have a **fixed size** known at compile time.
* Can **only** contain:
  - Numeric types (u8-u128, s8-s128, f16-f128, d32-d128)
  - Bool type
  - Other `record`s
  - Fixed-size value types like `ValueText<Letter, Size>`
* **Cannot** contain:
  - Entity types (`Text`, `Integer`, etc.)
  - Handles (`Retained<T>`, `Shared<T>`, `Tracked<T>`, `Snatched<T>`)
  - Tokens (`Viewed<T>`, `Hijacked<T>`, `Inspected<T>`, `Seized<T>`)
  - Any reference types

## Available Methods and Operators

| Method / Operator | Type            | Description                                                                                                         |
|-------------------|-----------------|---------------------------------------------------------------------------------------------------------------------|
| `to_text()`       | Instance Method | Returns a string representation of the record's content. Essential for showing the record.                          |
| `to_debug()`      | Instance Method | Returns a detailed debug string showing the record's internal structure and values.                                 |
| `memory_size()`   | Instance Method | Returns the size of the record in bytes. Useful for memory-conscious systems programming.                           |
| `hash()`          | Instance Method | Returns a content-based hash value. Essential for using records as dictionary keys since they are immutable values. |
| `==`, `!=`        | Operator        | Value equality - compares records by their content. Returns `true` if all fields are equal.                         |
| `is`, `isnot`     | Operator        | Type check - verifies if a value is of a specific record type.                                                      |

## The `with` Statement (Lens Syntax)

The `with` statement creates a modified copy of a record using **lens syntax**, similar to C#'s record `with` expressions. This is the idiomatic way to create variations of records:

```razorforge
record Point {
    x: f32
    y: f32
}

let p1 = Point(x: 1.0, y: 2.0)

# Create a new record with modified fields
let p2 = p1 with (x: 5.0)  # Creates Point(x: 5.0, y: 2.0)
let p3 = p1 with (x: 10.0, y: 20.0)  # Creates Point(x: 10.0, y: 20.0)

show(p1.to_text())  # Output: "Point(x: 1.0, y: 2.0)" (unchanged)
show(p2.to_text())  # Output: "Point(x: 5.0, y: 2.0)"
show(p3.to_text())  # Output: "Point(x: 10.0, y: 20.0)"
```

This is particularly useful for creating variations while maintaining immutability:

```razorforge
record PlayerState {
    health: f32,
    position: Point,
    inventory_size: u32
}

let player = PlayerState(
    health: 100.0,
    position: Point(x: 0.0, y: 0.0),
    inventory_size: 10
)

# Create modified states
let damaged_player = player with (health: 75.0)
let moved_player = player with (position: Point(x: 5.0, y: 3.0))
let upgraded_player = player with (
    health: 150.0,
    inventory_size: 20
)
```

### Nested Record Updates

For nested records, use lens dot-notation:

```razorforge
record Address {
    street: ValueText<letter32, 64>,
    city: ValueText<letter32, 32>,
    zip: u32
}

record Person {
    name: ValueText<letter32, 32>,
    age: u32,
    address: Address
}

let person = Person(
    name: "Alice",
    age: 30,
    address: Address(
        street: "123 Main St",
        city: "Springfield",
        zip: 12345
    )
)

# Update nested field - use lens dot-notation
let moved_person = person with (address.city: "Shelbyville")

show(person.address.city.to_text())        # Output: "Springfield" (unchanged)
show(moved_person.address.city.to_text())  # Output: "Shelbyville"

# Update multiple nested fields
let updated_person = person with (
    age: 31,
    address.street: "456 Oak Ave",
    address.city: "Capital City"
)
```

## Example Usage

```razorforge
record Point {
    x: f32
    y: f32
}

let p1 = Point(x: 1.0, y: 2.0)
let p2 = Point(x: 5.0, y: 15.0)

# Using instance methods
show(p1.to_text())       # Output: "Point(x: 1.0, y: 2.0)"
show(p1.to_debug())      # Output: (detailed debug representation)
show(p1.memory_size())   # Output: 8 (two f32s = 8 bytes)
show(p1.hash())          # Output: (hash value based on content)

# Creating modified copies with 'with'
let p3 = p1 with (x: 99.0)  # Point(x: 99.0, y: 2.0)
show(p1.to_text())  # Output: "Point(x: 1.0, y: 2.0)" (original unchanged)

# Value equality - compares by content
let p4 = Point(1.0, 2.0)
show(p1 == p4)  # Output: true (same content)
show(p1 == p2)  # Output: false (different content)

# Type checking
show(p1 is Point)  # Output: true

# Records are perfect as dictionary keys
let positions: Dict<Point, ValueText<64>> = {}
positions[p1] = ValueText("Player 1")
positions[Point(5.0, 15.0)] = ValueText("Player 2")
```

## Complete Example: 3D Vector Math

```razorforge
record Vec3 {
    x: f32
    y: f32
    z: f32
}

routine add_vec3(a: Vec3, b: Vec3) -> Vec3 {
    return Vec3(
        x: a.x + b.x,
        y: a.y + b.y,
        z: a.z + b.z
    )
}

routine dot_product(a: Vec3, b: Vec3) -> f32 {
    return a.x * b.x + a.y * b.y + a.z * b.z
}

routine start() {
    let v1 = Vec3(x: 1.0, y: 0.0, z: 0.0)
    let v2 = Vec3(x: 0.0, y: 1.0, z: 0.0)
    let v3 = add_vec3(v1, v2)

    show(v3.to_text())  # Output: "Vec3(x: 1.0, y: 1.0, z: 0.0)"
    show(dot_product(v1, v2))  # Output: 0.0

    # Records are stack-allocated and fast
    show(v1.memory_size())  # Output: 12 (three f32s = 12 bytes)
}
```

## Memory Layout

Records have **fixed size** and predictable memory layout:

```razorforge
record Color {
    r: u8,
    g: u8,
    b: u8,
    a: u8
}

let c = Color(r: 255, g: 128, b: 64, a: 255)
show(c.memory_size())  # Output: 4B (four u8s = 4 bytes)

# Padding example
record Padded {
    a: u8   # 1 byte
    b: u32  # 4 bytes
    c: u8   # 1 byte
    # 2 bytes padding
}

let p = Padded(a: 1, b: 100, c: 2)
show(p.memory_size())  # Output: 8B (with padding for alignment)
```

## When to Use Record vs Entity vs Resident

| Aspect        | `record`          | `resident`                   | `entity`                |
|---------------|-------------------|------------------------------|-------------------------|
| **Semantics** | Value (Copied)    | Reference (Fixed, Permanent) | Reference (Dynamic)     |
| **Size**      | Fixed             | Fixed                        | Dynamic                 |
| **Memory**    | Stack (temporary) | Persistent or Dynamic        | Heap (dynamic)          |
| **Use case**  | Simple values     | Global state                 | Complex runtime objects |
| **Analogy**   | Brick             | Foundational Pillar          | Steel Beam              |

## See Also

- [RazorForge Residents](RazorForge-Residents.md) - Fixed-size reference types
- [RazorForge Entities](RazorForge-Entities.md) - Dynamic reference types
- [RazorForge Choices](RazorForge-Choices.md) - Enumeration types
- [RazorForge Data Types](RazorForge-Data-Types.md) - Overview of the type system
