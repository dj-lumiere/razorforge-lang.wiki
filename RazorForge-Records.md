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

In RazorForge, `record`s have **value semantics**. Assignment copies the entire value. Records are **immutable** - use
the `with` statement to create modified copies.

```razorforge
record Point {
    x: F32
    y: F32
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
    x: F32
    y: F32
}

# ❌ Incorrect - Don't use var/let in records
record Point {
    var x: F32  # ERROR: Records don't use var/let
    var y: F32
}
```

**Why no `var`/`let`?** Records are immutable value types. All fields are implicitly immutable.

**Only entities and residents use `var`/`let`** to specify field mutability.

## Key Rules

* Has **value semantics**. Assignment copies the entire value.
* **Immutable** - Use the `with` statement (lens syntax) to create modified copies.
* Fields declared **without** `var`/`let` keywords (entities/residents use `var`/`let` for field mutability).
* Mostly lives in the **`temporary`** memory space (the stack), but `record` inside `entity` lives in `dynamic` and
  `record` inside `resident` lives in `persistent`.
* Must have a **fixed size** known at compile time.
* Can **only** contain:
    - Numeric types (U8-U128, S8-S128, F16-F128, D32-D128)
    - Bool type
    - Other `record`s
    - Fixed-size value types like `ValueText<Letter, Size>`
    - `Snatched<T>` pointers (for FFI/hardware—operations require `danger!`)
* **Cannot** contain:
    - Entity types (`Text`, `Integer`, etc.)
    - Handles (`Shared<T>`, `Tracked<T>`, `Shared<T, P>`, `Tracked<T, P>`) - have reference counting semantics
    - Tokens (`Viewed<T>`, `Hijacked<T>`, `Inspected<T>`, `Seized<T>`) - scope-bound borrowing
    - Any reference types

## Compiler-Generated Methods (Overridable)

All records automatically get these methods with default implementations. You can override any of them:

| Method Signature                         | Type     | Default Behavior                         | When to Override                    |
|------------------------------------------|----------|------------------------------------------|-------------------------------------|
| `RecordType.to_text() -> Text`           | Instance | Constructor syntax with all fields       | Custom display format               |
| `RecordType.to_debug() -> Text`          | Instance | Same as `to_text()` (all fields visible) | Custom debug info                   |
| `RecordType.memory_size() -> MemorySize` | Instance | `sizeof(RecordType)` - fixed size        | Rarely needed                       |
| `RecordType.hash() -> S64`               | Instance | Hash of all fields combined              | Custom hash strategy                |
| `RecordType.__eq__(you: Me) -> Bool`     | Operator | Field-by-field value comparison          | Custom equality logic               |
| `RecordType.__ne__(you: Me) -> Bool`     | Operator | `not (me == you)`                        | Never override (Compiler Generated) |
| `is`, `isnot`                            | Operator | Type check                               | Built-in, cannot override           |

### Default Implementations

```razorforge
record Point {
    x: F32
    y: F32
}

# Compiler generates (you can override any of these):

# 1. to_text() - User-facing display
routine Point.to_text() -> Text {
    return f"Point(x: {me.x}, y: {me.y})"  # Constructor syntax
}

# 2. to_debug() - Debug display (same as to_text for records)
routine Point.to_debug() -> Text {
    return f"Point(x: {me.x}, y: {me.y})"
}

# 3. memory_size() - Fixed size
routine Point.memory_size() -> MemorySize {
    return MemorySize(8)  # sizeof(Point) = 2 * sizeof(F32) = 8 bytes
}

# 4. hash() - Content hash
routine Point.hash() -> S64 {
    # Combines hash of all fields
    let h1 = me.x.hash()
    let h2 = me.y.hash()
    return combine_hash(h1, h2)
}

# 5. __eq__() - Value equality
routine Point.__eq__(you: Point) -> Bool {
    return me.x == you.x and me.y == you.y
}

# 6. __ne__() - Not equal
routine Point.__ne__(you: Point) -> Bool {
    return not (me == you)
}
```

### Overriding Methods

Override when the default behavior isn't suitable:

```razorforge
record Temperature {
    celsius: F32
}

# Override to_text() for custom format
routine Temperature.to_text() -> Text {
    let fahrenheit = me.celsius * 9.0 / 5.0 + 32.0
    return f"{me.celsius}°C ({fahrenheit}°F)"
}
# Default would be: "Temperature(celsius: 25.0)"
# Custom: "25.0°C (77.0°F)"

record FloatPair {
    a: F32
    b: F32
}

# Override __eq__ for approximate equality
routine FloatPair.__eq__(you: FloatPair) -> Bool {
    let epsilon = 0.0001
    return abs(me.a - you.a) < epsilon and abs(me.b - you.b) < epsilon
}
# Default would be exact comparison
# Custom allows small floating-point differences
```

## The `with` Statement (Lens Syntax)

The `with` statement creates a modified copy of a record using **lens syntax**, similar to C#'s record `with`
expressions. This is the idiomatic way to create variations of records:

```razorforge
record Point {
    x: F32
    y: F32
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
    health: F32,
    position: Point,
    inventory_size: U32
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
    street: ValueText<64>,
    city: ValueText<32>,
    zip: U32
}

record Person {
    name: ValueText<32>,
    age: U32,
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
    x: F32
    y: F32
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
    x: F32
    y: F32
    z: F32
}

routine add_vec3(a: Vec3, b: Vec3) -> Vec3 {
    return Vec3(
        x: a.x + b.x,
        y: a.y + b.y,
        z: a.z + b.z
    )
}

routine dot_product(a: Vec3, b: Vec3) -> F32 {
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

## Records with Memory Wrappers

Memory wrappers (`Shared<T>`, `Tracked<T>`, `Snatched<T>`, etc.) are themselves records with compiler magic. However,
records can only contain `Snatched<T>` - not handles or tokens.

### Why Handles Cannot Be Stored

Handles (`Shared<T>`, `Tracked<T>`) manage reference counting. Storing them in records would:

- Give records hidden reference semantics (copying increments ref count)
- Break the "brick" analogy - records should be self-contained values
- Mix value and reference semantics in confusing ways

```razorforge
record BadCache<T> {
    data: Shared<T>           # ❌ COMPILE ERROR - handle not storable
    weak_ref: Tracked<T>      # ❌ COMPILE ERROR - handle not storable
}

record BadWrapper<T> {
    view: Viewed<T>           # ❌ COMPILE ERROR - token not storable
    hijack: Hijacked<T>       # ❌ COMPILE ERROR - token not storable
}
```

**Use entities instead** if you need to store handles.

### Snatched<T> in Records

Records can contain `Snatched<T>` pointers for low-level programming, FFI, and hardware access. **Storing pointers is
safe—using them requires `danger!`**:

```razorforge
# FFI structure for DMA controller
record DMADescriptor {
    source: Snatched<Byte>
    dest: Snatched<Byte>
    length: U32
    flags: U32
}

# Linked list node for custom allocator
record AllocBlock {
    size: UAddr
    next: Snatched<AllocBlock>
}

# Creating records with pointers requires danger! (for snatch)
danger! {
    let desc = DMADescriptor(
        source: buffer.snatch(),
        dest: Snatched<Byte>(address: 0x4000_0000_uaddr),
        length: 1024,
        flags: 0
    )
}

# Copying the record is safe (just copying address values)
let desc2 = desc  # ✅ OK

# Using the pointers requires danger!
danger! {
    let Byte = desc.source.read()
    desc.dest.write(Byte)
}
```

**Safety model:** `Snatched<T>` is itself a record (just wraps `UAddr`), so it can be stored in other records. The
pointer is just an address—harmless until you dereference it. See [danger! Blocks](RazorForge-Danger-Blocks.md) for
details.

---

## Memory Layout

Records have **fixed size** and predictable memory layout:

```razorforge
record Color {
    r: U8
    g: U8
    b: U8
    a: U8
}

let c = Color(r: 255, g: 128, b: 64, a: 255)
show(c.memory_size())  # Output: 4B (four u8s = 4 bytes)

# Padding example
record Padded {
    a: U8   # 1 Byte
    b: U32  # 4 bytes
    c: U8   # 1 Byte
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
