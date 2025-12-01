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

In Suflae, `record`s are automatically copied on assignment. This makes your code predictable and prevents "spooky
action
at a distance."

```suflae
record Point:
    x: f32
    y: f32

let p1 = Point(10f32, 20f32)
let p2 = p1  # p2 is a complete, new COPY of p1

# Mutating p2 does not affect p1
p2.x = 99f32

show(p1.x)  # Output: 10
```

## Key Rules

* Has **value semantics** (always copied).
* Its size is fixed.
* Can only contain other `record`s or primitive types.

## Available Methods and Operators

| Method / Operator | Type            | Description                                                                                                         |
|-------------------|-----------------|---------------------------------------------------------------------------------------------------------------------|
| `to_text()`       | Instance Method | Returns a string representation of the record's content. Essential for displaying the record.                       |
| `to_debug()`      | Instance Method | Returns a detailed debug string showing the record's internal structure and values.                                 |
| `memory_size()`   | Instance Method | Returns the size of the record in bytes. Useful for memory-conscious systems programming.                           |
| `hash()`          | Instance Method | Returns a content-based hash value. Essential for using records as dictionary keys since they are immutable values. |
| `==`, `!=`        | Operator        | Value equality: compares records by their content. Returns `true` if all fields are equal.                          |
| `is`, `isnot`     | Operator        | Type check - verifies if a value is of a specific record type.                                                      |

## The `with` Statement

The `with` statement creates a modified copy of a record, similar to C#'s record `with` expressions. This is the
idiomatic way to create variations of records:

```suflae
record Point:
    x: f32
    y: f32

let p1 = Point(x: 1.0, y: 2.0)

# Create a new record with modified fields
let p2 = p1 with { x: 5.0 }  # Creates Point(x: 5.0, y: 2.0)
let p3 = p1 with { x: 10.0, y: 20.0 }  # Creates Point(x: 10.0, y: 20.0)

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
let damaged_player = player with { health: 75.0 }
let moved_player = player with { position: Point(x: 5.0, y: 3.0) }
let upgraded_player = player with {
    health: 150.0,
    inventory_size: 20
}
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

    public routine with_alpha(alpha: f32) -> Color:
        return Color(me.r, me.g, me.b, alpha)

# Creating and copying records
let red = Color(1.0, 0.0, 0.0, 1.0)
let semi_transparent = red.with_alpha(0.5)

show(red.a)  # Output: 1.0 (original unchanged)
show(semi_transparent.a)  # Output: 0.5

# Records in collections
let palette: List<Color> = []
palette.append(red)
palette.append(Color(0.0, 1.0, 0.0, 1.0))  # green
palette.append(Color(0.0, 0.0, 1.0, 1.0))  # blue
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
