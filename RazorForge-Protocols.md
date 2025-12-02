# Protocols in RazorForge

## Overview

A `protocol` in RazorForge defines a **contract** that types can implement. Protocols are similar to interfaces in
Java/C# or traits in Rust, providing compile-time polymorphism and type constraints.

## The "Why" of Protocols

Use a `protocol` when you need:

- A shared interface across different types (`record`, `entity`, `resident`)
- Generic constraints (e.g., `T follows Hashable`)
- Polymorphic behavior without inheritance
- Compile-time type safety with duck typing benefits

## The Contract Analogy

Think of a `protocol` as a **contract**:

- It defines what methods a type must provide
- Types sign the contract by using `follows`
- The compiler enforces the contract
- Multiple types can fulfill the same contract

## Basic Syntax

```razorforge
# Define a protocol
protocol Drawable {
    routine draw() -> None
    routine bounds() -> Rectangle
}

# Implement the protocol
record Circle follows Drawable {
    center: Point,
    radius: f32

    routine draw() -> None {
        # Drawing implementation
    }

    routine bounds() -> Rectangle {
        # Calculate bounding box
    }
}
```

## Key Rules

* A `protocol` defines method signatures without implementation
* Types implement protocols using the `follows` keyword
* A type can follow multiple protocols: `record Foo follows A, B, C { }`
* Protocols can require both instance methods and common methods
* The compiler verifies all protocol methods are implemented
* Protocols work with **user-defined types**: `record`, `entity`, `resident`
* **`choice` and `variant` do NOT implement protocols** - they have compiler-provided built-in methods instead

## `me` vs `MyType`

RazorForge distinguishes between the instance and its type:

| Keyword  | Meaning                                      | Usage                        |
|----------|----------------------------------------------|------------------------------|
| `me`     | The current instance (like `this`/`self`)    | Accessing fields: `me.name`  |
| `MyType` | The type of `me` (like `Self` in Rust/Swift) | Type signatures: `-> MyType` |

```razorforge
protocol Clonable {
    # MyType refers to the implementing type
    routine clone() -> MyType
}

protocol Comparable {
    # MyType in parameter means "same type as me"
    routine compare_to(other: MyType) -> s32
}

record Point follows Clonable, Comparable {
    x: f32, y: f32

    # MyType becomes Point when implemented
    routine clone() -> Point {
        return Point(x: me.x, y: me.y)
    }

    routine compare_to(other: Point) -> s32 {
        # Compare by distance from origin
        let my_dist = me.x * me.x + me.y * me.y
        let other_dist = other.x * other.x + other.y * other.y
        return s32(my_dist - other_dist)
    }
}
```

**Important:** Use `MyType` in protocol signatures where the implementing type should appear. The compiler substitutes
the actual type when a concrete type implements the protocol.

## Protocol Methods

### Instance Methods

Methods that operate on an instance of the type:

```razorforge
protocol Describable {
    # Instance method - requires 'me'
    routine describe() -> Text
}

record Person follows Describable {
    name: Text,
    age: s32

    routine describe() -> Text {
        return f"{me.name} is {me.age} years old"
    }
}
```

### Common Methods

Static methods associated with the type:

```razorforge
protocol Parseable {
    # Common method - no 'me', acts like static method
    common routine parse(input: Text) -> Result<me>
}

record Point follows Parseable {
    x: f32,
    y: f32

    common routine parse(input: Text) -> Result<Point> {
        # Parse "x,y" format
        let parts = input.split(",")
        unless parts.length() == 2 {
            return Error("Invalid format")
        }
        return Point(
            x: parts[0].f32()?,
            y: parts[1].f32()?
        )
    }
}
```

## Multiple Protocols

Types can implement multiple protocols:

```razorforge
protocol Drawable {
    routine draw() -> None
}

protocol Collidable {
    routine collides_with(other: me) -> bool
    routine bounds() -> Rectangle
}

protocol Updateable {
    routine update(delta_time: f32) -> None
}

entity Sprite follows Drawable, Collidable, Updateable {
    position: Point,
    texture: Texture,
    size: Point

    routine draw() -> None {
        # Render sprite
    }

    routine collides_with(other: Sprite) -> bool {
        # Collision detection
    }

    routine bounds() -> Rectangle {
        return Rectangle(me.position, me.size)
    }

    routine update(delta_time: f32) -> None {
        # Update logic
    }
}
```

## Generic Constraints

Protocols are commonly used to constrain generic type parameters:

```razorforge
protocol Comparable {
    routine compare_to(other: me) -> s32
}

# Generic function constrained by protocol
routine find_max<T follows Comparable>(items: List<T>) -> T? {
    unless items.length() > 0 {
        absent
    }

    var max = items[0]
    for item in items {
        if item.compare_to(max) > 0 {
            max = item
        }
    }
    return max
}

# Usage
record Score follows Comparable {
    value: s32

    routine compare_to(other: Score) -> s32 {
        return me.value - other.value
    }
}

let scores = List<Score>()
scores.append(Score(value: 100))
scores.append(Score(value: 200))
let highest = find_max(scores)  # Returns Score(value: 200)
```

## Built-in Protocols

RazorForge provides several built-in protocols:

### Hashable

For types that can be hashed (used as dictionary keys):

```razorforge
protocol Hashable {
    routine hash() -> u64
}

# Records automatically implement Hashable if all fields are hashable
record Point {
    x: s32,
    y: s32
}
# Point is automatically Hashable (s32 is hashable)

# Manual implementation
record CustomKey follows Hashable {
    id: Text

    routine hash() -> u64 {
        return me.id.hash()
    }
}
```

### Comparable

For types that can be ordered:

```razorforge
protocol Comparable {
    routine compare_to(other: me) -> s32
    # Returns: negative if less, 0 if equal, positive if greater
}

record Version follows Comparable {
    major: s32,
    minor: s32,
    patch: s32

    routine compare_to(other: Version) -> s32 {
        if me.major != other.major {
            return me.major - other.major
        }
        if me.minor != other.minor {
            return me.minor - other.minor
        }
        return me.patch - other.patch
    }
}
```

### Crashable

For custom error types (see [RazorForge Error Handling](RazorForge-Error-Handling.md)):

```razorforge
protocol Crashable {
    routine crash_message() -> Text
}

record ValidationError follows Crashable {
    field_name: Text,
    reason: Text

    routine crash_message() -> Text {
        return f"Validation failed for {me.field_name}: {me.reason}"
    }
}

routine validate_email(email: Text) -> Result<Text> {
    unless email.contains("@") {
        return Error(ValidationError(
            field_name: "email",
            reason: "Missing @ symbol"
        ))
    }
    return email
}
```

### Displayable

For types that can be converted to text:

```razorforge
protocol Displayable {
    routine to_text() -> Text
    routine to_debug() -> Text
}

# Most types automatically implement Displayable
# Custom implementation:
record User follows Displayable {
    id: u64,
    name: Text,
    email: Text

    routine to_text() -> Text {
        return f"{me.name} ({me.email})"
    }

    routine to_debug() -> Text {
        return f"User {{ id: {me.id}, name: \"{me.name}\", email: \"{me.email}\" }}"
    }
}
```

## Protocol Inheritance

Protocols can extend other protocols:

```razorforge
protocol Printable {
    routine to_text() -> Text
}

protocol DetailedPrintable follows Printable {
    routine to_debug() -> Text
    routine to_json() -> Text
    # Also requires to_text() from Printable
}

record Article follows DetailedPrintable {
    title: Text,
    content: Text

    routine to_text() -> Text {
        return me.title
    }

    routine to_debug() -> Text {
        return f"Article {{ title: \"{me.title}\", content_length: {me.content.length()} }}"
    }

    routine to_json() -> Text {
        return f"{{\"title\": \"{me.title}\", \"content\": \"{me.content}\"}}"
    }
}
```

## Protocols with Error Handling

Protocols integrate seamlessly with `Result<T>` for error handling:

```razorforge
protocol Serializable {
    common routine check_deserialize(data: Text) -> Result<me>
    routine check_serialize() -> Result<Text>
}

record Config follows Serializable {
    host: Text,
    port: s32

    common routine check_deserialize(data: Text) -> Result<Config> {
        # Parse JSON-like format
        let parts = data.split(",")
        unless parts.length() == 2 {
            return Error("Invalid config format")
        }

        let host = parts[0]
        let port = parts[1].s32()?

        return Config(host: host, port: port)
    }

    routine check_serialize() -> Result<Text> {
        return f"{me.host},{me.port}"
    }
}

# Usage with error propagation
routine load_config(path: Text) -> Result<Config> {
    let data = check_read_file(path)?
    let config = Config.check_deserialize(data)?
    return config
}
```

## Protocols with All Type Categories

Protocols work with all RazorForge types:

### Protocols on Records

```razorforge
protocol Transformable {
    routine scale(factor: f32) -> me
}

record Point follows Transformable {
    x: f32,
    y: f32

    routine scale(factor: f32) -> Point {
        return Point(x: me.x * factor, y: me.y * factor)
    }
}
```

### Protocols on Entities

```razorforge
protocol Saveable {
    routine check_save() -> Result<None>
    routine check_load() -> Result<None>
}

entity Document follows Saveable {
    path: Text,
    content: Text

    routine check_save() -> Result<None> {
        check_write_file(me.path, me.content)?
        absent
    }

    routine check_load() -> Result<None> {
        let content = check_read_file(me.path)?
        me.content = content
        absent
    }
}
```

### Protocols on Residents

```razorforge
protocol Logger {
    routine log(message: Text) -> None
    routine flush() -> None
}

resident SystemLogger follows Logger {
    buffer: FixedTextBuffer<letter8, 4096>,
    write_pos: u32

    routine log(message: Text) -> None {
        # Append to buffer
    }

    routine flush() -> None {
        # Flush to output
    }
}
```

## Advanced: Protocol Composition

Combine multiple protocols for rich interfaces:

```razorforge
protocol Identifiable {
    routine id() -> u64
}

protocol Timestamped {
    routine created_at() -> DateTime
    routine updated_at() -> DateTime
}

protocol Taggable {
    routine tags() -> List<Text>
}

# Compose multiple protocols
entity BlogPost follows Identifiable, Timestamped, Taggable, Serializable {
    post_id: u64,
    title: Text,
    content: Text,
    created: DateTime,
    updated: DateTime,
    tag_list: List<Text>

    routine id() -> u64 {
        return me.post_id
    }

    routine created_at() -> DateTime {
        return me.created
    }

    routine updated_at() -> DateTime {
        return me.updated
    }

    routine tags() -> List<Text> {
        return me.tag_list
    }

    # ... Serializable implementation
}
```

## See Also

- [RazorForge Generics](Generics.md) - Generic types and constraints
- [RazorForge Error Handling](RazorForge-Error-Handling.md) - `Crashable` protocol and `Result<T>`
- [RazorForge Data Types](RazorForge-Data-Types.md) - Overview of the type system
- [RazorForge Records](RazorForge-Records.md) - Value types
- [RazorForge Entities](RazorForge-Entities.md) - Reference types
- [RazorForge Residents](RazorForge-Residents.md) - Fixed-size reference types
