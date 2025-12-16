# Records in Suflae

## Overview

A `record` in Suflae is a **value type** designed for simple, disposable values where the content *is* the identity.

## The "Why" of Records

Use a `record` when you need to represent:

- Simple values like coordinates, colors, or configuration settings
- Data that should be copied rather than shared
- Immutable data structures
- Small data packets that are inexpensive to copy

## The Brick Analogy

Think of a `record` as a **brick**:

- It's a simple, self-contained unit
- When you need another one, you make a copy
- Changing one brick doesn't affect any other brick
- Each brick is independent and complete

## Core Semantics

### Value Semantics (Copied by Default)

In Suflae, `record`s have **value semantics** - they are automatically copied on assignment. Records are **immutable** - use the `with` statement to create modified copies.

```suflae
record Point:
    x: f32
    y: f32

let p1 = Point(x: 10f32, y: 20f32)
let p2 = p1  # p2 is a complete, new COPY of p1

# Use 'with' to create modified copies
let p3 = p1 with (x: 99f32)  # Creates Point(x: 99f32, y: 20f32)
show(p1.x)  # Output: 10 (original unchanged)
show(p3.x)  # Output: 99
```

### Record Field Declaration Syntax

Records declare fields **without** `var` or `let` keywords:

```suflae
# ✅ Correct
record Point:
    x: f32
    y: f32

# ❌ Incorrect - Don't use var/let in records
record Point:
    var x: f32  # ERROR: Records don't use var/let
    var y: f32
```

**Why no `var`/`let`?** Records are immutable value types. All fields are implicitly immutable.

**Only entities use `var`/`let`** to specify field mutability.

## Key Rules

* Has **value semantics** (always copied).
* **Immutable** - Use the `with` statement (lens syntax) to create modified copies.
* Fields declared **without** `var`/`let` keywords (entities use `var`/`let` for field mutability).
* Must have a **fixed size** known at compile time.
* Can **only** contain:
  - Numeric types (s32, s64, s128, u32, u64, u128, f32, f64, d128)
  - Bool type
  - Other `record`s
* **Cannot** contain:
  - Entity types (`Text`, `Integer`, etc.)
  - Handles (`Shared<T>` from `.share()`)
  - Tokens or any reference types

## Available Methods and Operators

| Method / Operator | Type            | Description                                                                                                         |
|-------------------|-----------------|---------------------------------------------------------------------------------------------------------------------|
| `to_text()`       | Instance Method | Returns a string representation of the record's content. Essential for displaying the record.                       |
| `to_debug()`      | Instance Method | Returns a detailed debug string showing the record's internal structure and values.                                 |
| `memory_size()`   | Instance Method | Returns the size of the record in bytes. Useful for memory-conscious systems programming.                           |
| `hash()`          | Instance Method | Returns a content-based hash value. Essential for using records as dictionary keys since they are immutable values. |
| `==`, `!=`        | Operator        | Value equality: compares records by their content. Returns `true` if all fields are equal.                          |
| `is`, `isnot`     | Operator        | Type check - verifies if a value is of a specific record type.                                                      |

## The `with` Statement (Lens Syntax)

The `with` statement creates a modified copy of a record using **lens syntax**, similar to C#'s record `with` expressions. This is the idiomatic way to create variations of records:

```suflae
record Point:
    x: f32
    y: f32

let p1 = Point(x: 1.0, y: 2.0)

# Create a new record with modified fields
let p2 = p1 with (x: 5.0)  # Creates Point(x: 5.0, y: 2.0)
let p3 = p1 with (x: 10.0, y: 20.0)  # Creates Point(x: 10.0, y: 20.0)

show(p1.to_text())  # Output: "Point(x: 1.0, y: 2.0)" (unchanged)
show(p2.to_text())  # Output: "Point(x: 5.0, y: 2.0)"
show(p3.to_text())  # Output: "Point(x: 10.0, y: 20.0)"
```

This is particularly useful for creating variations while maintaining immutability:

```suflae
record PlayerState:
    health: f32
    position: Point
    inventory_size: u32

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

```suflae
record Date:
    year: u32
    month: u32
    day: u32

record TimeStamp:
    date: Date
    hour: u32
    minute: u32
    second: u32

let event = TimeStamp(
    date: Date(year: 2024, month: 12, day: 25),
    hour: 14,
    minute: 30,
    second: 0
)

# Update nested field - use lens dot-notation
let next_day = event with (date.day: 26)

show(event.date.day)      # Output: 25 (unchanged)
show(next_day.date.day)   # Output: 26

# Update multiple nested fields
let updated_event = event with (
    date.month: 1,
    date.day: 1,
    hour: 0,
    minute: 0
)
```

## Example Usage

```suflae
record Point:
    x: f32
    y: f32

let p1 = Point(10.0, 20.0)
let p2 = Point(10.0, 20.0)
let p3 = Point(5.0, 15.0)

# Using instance methods
show(p1.to_text())   # Output: "Point(x: 10.0, y: 20.0)"
show(p1.to_debug())  # Output: (detailed debug representation)
show(p1.hash())      # Output: (hash value based on content)

# Value equality - compares by content
show(p1 == p2)  # Output: true (same content)
show(p1 == p3)  # Output: false (different content)

# Records are perfect as dictionary keys
let positions: Dict<Point, Text> = {}
positions[p1] = "Player 1"
positions[Point(5.0, 15.0)] = "Player 2"
```

## Complete Example

```suflae
record Color:
    r: f32
    g: f32
    b: f32
    a: f32

public routine Color.with_alpha(alpha: f32) -> Color:
    return Color(me.r, me.g, me.b, alpha)

# Creating and copying records
let red = Color(r: 1.0, g: 0.0, b: 0.0, a: 1.0)
let semi_transparent = red.with_alpha(0.5)

show(red.a)  # Output: 1.0 (original unchanged)
show(semi_transparent.a)  # Output: 0.5

# Records in collections
let palette: List<Color> = []
palette.append(red)
palette.append(Color(r: 0.0, g: 1.0, b: 0.0, a: 1.0))  # green
palette.append(Color(r: 0.0, g: 0.0, b: 1.0, a: 1.0))  # blue
```

## When to Use Record vs Entity

| Aspect        | `record`                | `entity`                      |
|---------------|-------------------------|-------------------------------|
| **Semantics** | Value (Copied)          | Reference (Shared)            |
| **Size**      | Fixed                   | Dynamic                       |
| **Memory**    | Stack (temporary space) | Heap (dynamic space)          |
| **Use case**  | Simple values           | Complex objects with identity |
| **Analogy**   | Brick                   | Steel Beam                    |

## See Also

- [Suflae Entities](https://github.com/dj-lumiere/razorforge-lang/wiki/Suflae-Entities)—Reference types with shared
  semantics
- [Suflae Choices](https://github.com/dj-lumiere/razorforge-lang/wiki/Suflae-Choices)—Enumeration types
- [Suflae Data Types](https://github.com/dj-lumiere/razorforge-lang/wiki/Suflae-Data-Types)—Overview of the type system
