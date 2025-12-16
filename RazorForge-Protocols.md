# Protocols in RazorForge

## Overview

A `protocol` in RazorForge defines a **contract** that types can implement. Protocols are similar to interfaces in
Java/C# or traits in Rust, but with an important distinction: **protocols can provide both state (fields) and behavior
(methods)**, making them more like mixins.

## The "Why" of Protocols

Use a `protocol` when you need:

- A shared interface across different types (`record`, `entity`, `resident`)
- Reusable state and behavior (mixin pattern)
- Generic constraints (e.g., `T follows Hashable`)
- Polymorphic behavior without inheritance
- Compile-time type safety with duck typing benefits

## The Contract + Mixin Analogy

Think of a `protocol` as both a **contract** and a **mixin**:

- **Contract:** Defines what methods a type must provide (abstract methods)
- **Mixin:** Provides reusable state (fields) and default behavior (default implementations)
- Types sign the contract by using `follows`
- The compiler enforces the contract
- Multiple types can fulfill the same contract and inherit the same behavior

## Basic Syntax

```razorforge
# Define a protocol
protocol Drawable {
    # Abstract method - must be implemented
    @readonly
    routine Me.draw()

    @readonly
    routine Me.bounds() -> Rectangle
}

# Implement the protocol
record Circle follows Drawable {
    center: Point
    radius: f32
}

# Methods implemented outside (standard RazorForge pattern)
@readonly
routine Circle.draw() {
    # Drawing implementation
}

@readonly
routine Circle.bounds() -> Rectangle {
    # Calculate bounding box
}
```

## Key Rules

* A `protocol` defines fields and method signatures
* Abstract methods have no body (must be implemented)
* Default methods have a body (can be overridden)
* Types implement protocols using the `follows` keyword
* A type can follow multiple protocols: `record Foo follows A, B, C { }`
* The compiler verifies all abstract protocol methods are implemented
* Protocols work with **user-defined types**: `record`, `entity`, `resident`
* **`variant` does NOT implement protocols** – they have compiler-provided built-in methods instead

## Structure: Fields Inside, Implementations Outside

To respect RazorForge's 80-character line limit, protocols follow this pattern:

**Inside the protocol block:**

- Field declarations (short)
- Abstract method signatures (no body)

**Outside the protocol block:**

- Complex default implementations (saves indentation)

```razorforge
protocol Container<T> {
    # Fields - provide state
    public private(set) var count: uaddr
    public private(set) var capacity: uaddr

    # Abstract - no body, must implement
    @readonly
    routine Me.__getitem__!<I: Integral>(index: I) -> T

    @readonly
    routine Me.__getitem__!(index: BackIndex) -> T

    routine Me.push(value: T)
}

# Complex default - outside to save indentation
@readonly
routine Container<T>.is_empty() -> bool {
    return me.count == 0
}

@readonly
routine Container<T>.is_full() -> bool {
    return me.count >= me.capacity
}
```

---

## `me` vs `Me`

RazorForge uses lowercase `me` for instances and capitalized `Me` for type references:

| Keyword | Meaning                                   | Usage                       |
|---------|-------------------------------------------|-----------------------------|
| `me`    | The current instance (like `this`/`self`) | Accessing fields: `me.name` |
| `Me`    | The implementing type (like `Self`)       | Type signatures: `-> Me`    |

```razorforge
protocol Comparable {
    # Me as receiver means "instance of the implementing type"
    @readonly
    routine Me.__lt__(other: Me) -> bool

    @readonly
    routine Me.__le__(other: Me) -> bool

    @readonly
    routine Me.__gt__(other: Me) -> bool

    @readonly
    routine Me.__ge__(other: Me) -> bool
}

record Point follows Comparable {
    x: f32
    y: f32
}

# Me becomes Point when implemented
@readonly
routine Point.__lt__(other: Point) -> bool {
    let my_dist = me.x * me.x + me.y * me.y
    let other_dist = other.x * other.x + other.y * other.y
    return my_dist < other_dist
}

@readonly
routine Point.__le__(other: Point) -> bool {
    let my_dist = me.x * me.x + me.y * me.y
    let other_dist = other.x * other.x + other.y * other.y
    return my_dist <= other_dist
}

@readonly
routine Point.__gt__(other: Point) -> bool {
    let my_dist = me.x * me.x + me.y * me.y
    let other_dist = other.x * other.x + other.y * other.y
    return my_dist > other_dist
}

@readonly
routine Point.__ge__(other: Point) -> bool {
    let my_dist = me.x * me.x + me.y * me.y
    let other_dist = other.x * other.x + other.y * other.y
    return my_dist >= other_dist
}
```

**Important:** Use `Me` in protocol signatures where the implementing type should appear. The compiler substitutes
the actual type when a concrete type implements the protocol.

---

## Mutation Annotations

Protocol methods must declare their **mutation category** using annotations. This is part of the contract.

### The Three Categories

| Annotation      | Meaning                                     | Token Requirement      |
|-----------------|---------------------------------------------|------------------------|
| `@readonly`     | Read-only access, doesn't mutate `me`       | Works with `Viewed<T>` |
| `@writable`     | Mutates in-place within existing memory     | Requires `Hijacked<T>` |
| (no annotation) | **Structural** - modifies memory allocation | Requires ownership     |

**Default:** Methods without an annotation default to **structural** (most restrictive, safest).

```razorforge
protocol Container<T> {
    # Fields
    public private(set) var count: uaddr

    # Read-only - can be called on any token
    @readonly
    routine Me.__getitem__!<I: Integral>(index: I) -> T

    @readonly
    routine Me.__getitem__!(index: BackIndex) -> T

    # Structural (default) - requires ownership
    routine Me.push(value: T)   # No annotation = structural
    routine Me.pop!() -> T      # No annotation = structural
}
```

**Why default to structural:**

- **Safe by default** - most restrictive unless explicitly relaxed
- **Minimal annotation** - most container methods are structural
- **Forces consideration** - must explicitly mark as `@readonly` or `@writable`

See [RazorForge Memory Model](RazorForge-Memory-Model.md) for details on the token system.

---

## Protocol Methods

### Instance Methods

Methods that operate on an instance of the type (have `me` parameter):

```razorforge
protocol Describable {
    # Instance method
    @readonly
    routine Me.describe() -> Text<letter32>
}

record Person follows Describable {
    name: ValueText
    age: s32
}

@readonly
routine Person.describe() -> Text<letter32> {
    return f"{me.name} is {me.age} years old"
}
```

### Type-Level Methods

Type-level methods (like static methods) use `Me` as the receiver:

```razorforge
protocol Parseable {
    # Type-level method - Me as receiver
    routine Me.__create__!(input: Text<letter32>) -> Me

    # Type-level with default (zero-argument constructor)
    routine Me.__create__() -> Me
}

record Point follows Parseable {
    var x: f32
    var y: f32
}

# Implementation uses concrete type
routine Point.__create__!(input: Text<letter32>) -> Point {
    let parts = input.split(",")
    unless parts.count() == 2 {
        throw ParseError(message: "Expected 2 parts")
    }
    return Point(
        x: f32!(parts[0]),
        y: f32!(parts[1])
    )
}

routine Point.__create__() -> Point {
    return Point(x: 0.0, y: 0.0)
}
```

**Note:** Type-level methods have no `me` instance, so mutation annotations don't apply.

---

## Protocol Fields (Mixins)

Protocols can provide **state** through fields. Types implementing the protocol inherit these fields:

```razorforge
protocol Cached<T> {
    # Protocol provides cache state
    private var cache: Dict<Text<letter32>, T>?
    private var cache_hits: uaddr
    private var cache_misses: uaddr

    # Abstract - must implement
    @readonly
    routine Me.compute_value(key: Text<letter32>) -> T
}

# Default implementation outside (uses protocol fields)
@readonly
routine Cached<T>.get_cached(key: Text<letter32>) -> T {
    when me.cache {
        is None => {
            me.cache = Dict()
            let value = me.compute_value(key)
            me.cache.insert(key, value)
            me.cache_misses += 1
            return value
        }
        else cache => {
            when cache.try_get(key) {
                is None => {
                    let value = me.compute_value(key)
                    cache.insert(key, value)
                    me.cache_misses += 1
                    return value
                }
                else hit => {
                    me.cache_hits += 1
                    return hit
                }
            }
        }
    }
}

@readonly
routine Cached<T>.cache_stats() -> (uaddr, uaddr) {
    return (me.cache_hits, me.cache_misses)
}

# Using the protocol
entity ExpensiveCalculator follows Cached<f64> {
    # Calculator's own fields
    var precision: s32

    # Inherits from Cached<f64>:
    # - private var cache: Dict<Text<letter32>, f64>?
    # - private var cache_hits: uaddr
    # - private var cache_misses: uaddr
}

# Only need to implement compute_value
@readonly
routine ExpensiveCalculator.compute_value(key: Text<letter32>) -> f64 {
    # Expensive computation here
}

# Automatically inherits get_cached() and cache_stats()!
```

---

## Default Implementations

Default implementations provide reusable behavior. They go **outside** the protocol block to save indentation:

```razorforge
protocol Container<T> {
    public private(set) var count: uaddr

    # Abstract - must implement
    @readonly
    routine Me.__getitem__!<I: Integral>(index: I) -> T

    @readonly
    routine Me.__getitem__!(index: BackIndex) -> T

    routine Me.push(value: T)
}

# Default implementations outside (saves 4 spaces of indentation!)
@readonly
routine Container<T>.is_empty() -> bool {
    return me.count == 0
}

@readonly
routine Container<T>.first!() -> T {
    if me.count > 0 {
        return me[0]
    }
    absent
}

@readonly
routine Container<T>.last!() -> T {
    if me.count > 0 {
        return me[^1]
    }
    absent
}
```

**Implementations can override defaults:**

```razorforge
entity List<T> follows Container<T> {
    private var buffer: DynamicSlice
    # Inherits: private var count: uaddr
}

# Must implement abstract methods
@readonly
routine List<T>.get(index: uaddr) -> T {
    danger! {
        return me.buffer.read_as<T>(offset: index)
    }
}

routine List<T>.push(value: T) {
    # Implementation
}

# Inherits count(), is_empty(), first(), last()
# Can optionally override for efficiency:
@readonly
routine List<T>.is_empty() -> bool {
    return me.count == 0  # Same as default, but explicit
}
```

---

## Multiple Protocols

Types can implement multiple protocols:

```razorforge
protocol Drawable {
    @readonly
    routine Me.draw()
}

protocol Collidable {
    @readonly
    routine Me.collides_with(other: Me) -> bool

    @readonly
    routine Me.bounds() -> Rectangle
}

protocol Updateable {
    @writable
    routine Me.update(delta_time: f32)
}

entity Sprite follows Drawable, Collidable, Updateable {
    var position: Point
    var texture: Texture
    var size: Point
}

@readonly
routine Sprite.draw() {
    # Render sprite
}

@readonly
routine Sprite.collides_with(other: Sprite) -> bool {
    # Collision detection
}

@readonly
routine Sprite.bounds() -> Rectangle {
    return Rectangle(me.position, me.size)
}

@writable
routine Sprite.update(delta_time: f32) {
    # Update logic
}
```

---

## Generic Constraints

Protocols are commonly used to constrain generic type parameters:

```razorforge
protocol Comparable {
    @readonly
    routine Me.__lt__(other: Me) -> bool

    @readonly
    routine Me.__le__(other: Me) -> bool

    @readonly
    routine Me.__gt__(other: Me) -> bool

    @readonly
    routine Me.__ge__(other: Me) -> bool
}

# Generic function constrained by protocol
routine get_max!<T follows Comparable>(items: List<T>) -> T {
    if items.count() == 0 {
        absent
    }

    var max = items.get!(0)
    for item in items.view() {
        if item > max {
            max = item
        }
    }
    return max
}

# Usage
record Score follows Comparable {
    value: s32
}

@readonly
routine Score.__lt__(other: Score) -> bool {
    return me.value < other.value
}

@readonly
routine Score.__le__(other: Score) -> bool {
    return me.value <= other.value
}

@readonly
routine Score.__gt__(other: Score) -> bool {
    return me.value > other.value
}

@readonly
routine Score.__ge__(other: Score) -> bool {
    return me.value >= other.value
}

let scores = List<Score>()
scores.push(Score(value: 100))
scores.push(Score(value: 200))
let highest = find_max(scores)  # Returns Score(value: 200)
```

---

## Built-in Protocols

RazorForge provides several built-in protocols:

### Hashable

For types that can be hashed (used as dictionary keys):

```razorforge
protocol Hashable {
    @readonly
    routine Me.hash() -> u64
}

# Records automatically implement Hashable if all fields are hashable
record Point {
    x: s32
    y: s32
}
# Point is automatically Hashable (s32 is hashable)

# Manual implementation
record CustomKey follows Hashable {
    id: ValueText<128>
}

@readonly
routine CustomKey.hash() -> u64 {
    return me.id.hash()
}
```

### Comparable

For types that can be ordered:

```razorforge
protocol Comparable {
    @readonly
    routine Me.__lt__(other: Me) -> bool

    @readonly
    routine Me.__le__(other: Me) -> bool

    @readonly
    routine Me.__gt__(other: Me) -> bool

    @readonly
    routine Me.__ge__(other: Me) -> bool
}

record Version follows Comparable {
    major: s32
    minor: s32
    patch: s32
}

@readonly
routine Version.__lt__(other: Version) -> bool {
    if me.major != other.major {
        return me.major < other.major
    }
    if me.minor != other.minor {
        return me.minor < other.minor
    }
    return me.patch < other.patch
}

@readonly
routine Version.__le__(other: Version) -> bool {
    return me < other or me == other
}

@readonly
routine Version.__gt__(other: Version) -> bool {
    if me.major != other.major {
        return me.major > other.major
    }
    if me.minor != other.minor {
        return me.minor > other.minor
    }
    return me.patch > other.patch
}

@readonly
routine Version.__ge__(other: Version) -> bool {
    return me > other or me == other
}
```

### Crashable

For custom error types (see [RazorForge Error Handling](RazorForge-Error-Handling.md)):

```razorforge
# From stdlib/errors/Crashable.rf
protocol Crashable {
    # Required fields (compiler enforces these exist)
    message_handle: MessageHandle
    stack_trace: StackTrace
    file_id: u32
    routine_id: u32
    line_no: u32
    column_no: u32
    error_code: u32

    # Required routine
    routine crash_message() -> Text<letter32>
}

record ValidationError follows Crashable {
    field_name: ValueText<128>
    reason: ValueText<128>
}

@readonly
routine ValidationError.crash_message() -> Text<letter32> {
    return f"Validation failed for {me.field_name}: {me.reason}"
}

routine validate_email!(email: Text<Letter>) -> Text<letter32> {
    unless email.contains("@") {
        throw ValidationError(
            field_name: "email",
            reason: "Missing @ symbol"
        )
    }
    return email
}
```

### Displayable

For types that can be converted to text:

```razorforge
protocol Displayable {
    @readonly
    routine Me.to_text() -> Text<letter32>

    @readonly
    routine Me.to_debug() -> Text<letter32>
}

# Most types automatically implement Displayable
# Custom implementation:
record User follows Displayable {
    id: u64
    name: ValueText<128>
    email: ValueText<128>
}

@readonly
routine User.to_text() -> Text<letter32> {
    return f"{me.name} ({me.email})"
}

@readonly
routine User.to_debug() -> Text<letter32> {
    return f"User(id: {me.id}, name: \"{me.name}\", email: \"{me.email}\")"
}
```

#### Default Field Visibility in to_text() and to_debug()

When types don't provide custom implementations, the compiler generates default `to_text()` and `to_debug()`
implementations with **different field visibility**:

| Method       | Includes Fields                           | Purpose               |
|--------------|-------------------------------------------|-----------------------|
| `to_text()`  | `public`, `internal`, `family`            | User-facing display   |
| `to_debug()` | `public`, `internal`, `family`, `private` | Debugging/diagnostics |

**Output Format:** Both use constructor syntax: `TypeName(field: value, ...)`

```razorforge
entity Account {
    public var balance: Decimal
    internal var transaction_count: u32
    family var audit_log_id: u64
    private var encryption_key: ValueText<64>
}

# Default to_text() output:
# Account(balance: 100.50, transaction_count: 42, audit_log_id: 7890)
# (Excludes 'encryption_key' which is private)

# Default to_debug() output:
# Account(balance: 100.50, transaction_count: 42, audit_log_id: 7890, encryption_key: "****")
# (Includes all fields, even private ones)
```

**String Interpolation:**

```razorforge
let account = Account(...)

# Uses to_text() by default
show(f"{account}")        # Account(balance: 100.50, ...)

# Uses to_debug() with :!d format
show(f"{account:!d}")     # Account(balance: 100.50, ..., encryption_key: "****")
```

**Custom implementations override this behavior:**

```razorforge
@readonly
routine Account.to_text() -> Text<letter32> {
    return f"Account: {me.balance}"  # Custom format, any fields
}
```

---

## Protocol Inheritance

Protocols can extend other protocols:

```razorforge
protocol Printable {
    @readonly
    routine Me.to_text() -> Text<letter32>
}

protocol DetailedPrintable follows Printable {
    @readonly
    routine Me.to_debug() -> Text<letter32>

    @readonly
    routine Me.to_json() -> Text<letter32>
    # Also requires to_text() from Printable
}

record Article follows DetailedPrintable {
    title: ValueText<128>
    content: ValueText<128>
}

@readonly
routine Article.to_text() -> Text<letter32> {
    return me.title
}

@readonly
routine Article.to_debug() -> Text<letter32> {
    return f"Article(title: \"{me.title}\", " +
           f"content_length: {me.content.length()})"
}

@readonly
routine Article.to_json() -> Text<letter32> {
    return f"{{\"title\": \"{me.title}\", " +
           f"\"content\": \"{me.content}\"}}"
}
```

---

## Protocols with Error Handling

Protocols integrate seamlessly with `!` functions for error handling:

```razorforge
protocol Serializable {
    routine Me.deserialize!(data: Text<letter32>) -> Me

    @readonly
    routine Me.serialize!() -> Text<letter32>
}

record Config follows Serializable {
    host: ValueText<128>
    port: s32
}

routine Config.deserialize!(data: Text<letter32>) -> Config {
    let parts = data.split(",")
    unless parts.count() == 2 {
        throw SerializationError(message: "Invalid config format")
    }

    let host = parts[0]
    let port = s32!(parts[1])
    return Config(host: host, port: port)
}

@readonly
routine Config.serialize!() -> Text<letter32> {
    return f"{me.host},{me.port}"
}

# Usage with error propagation
routine load_config!(path: Text<letter32>) -> Config {
    let data = read_file!(path)
    let config = Config.deserialize!(data)
    return config
}
```

---

## Protocols with All Type Categories

Protocols work with all RazorForge types:

### Protocols on Records

```razorforge
protocol Transformable {
    @readonly
    routine Me.scale(factor: f32) -> Me
}

record Point follows Transformable {
    x: f32
    y: f32
}

@readonly
routine Point.scale(factor: f32) -> Point {
    return Point(x: me.x * factor, y: me.y * factor)
}
```

### Protocols on Entities

```razorforge
protocol Saveable {
    routine Me.save!()
    routine Me.load!()
}

entity Document follows Saveable {
    var path: ValueText<256>
    var content: Text<letter32>  # Dynamic text for file contents
}

routine Document.save!() {
    write_file!(me.path, me.content)
}

routine Document.load!() {
    let content = read_file!(me.path)
    me.content = content
}
```

### Protocols on Residents

```razorforge
protocol Logger {
    @writable
    routine Me.log(message: Text<letter32>)

    routine Me.flush()
}

resident SystemLogger follows Logger {
    buffer: FixedTextBuffer<letter8, 4096>,
    write_pos: u32
}

@writable
routine SystemLogger.log(message: Text<letter32>) {
    # Append to buffer
}

routine SystemLogger.flush() {
    # Flush to output
}
```

---

## Advanced: Protocol Composition

Combine multiple protocols for rich interfaces:

```razorforge
protocol Identifiable {
    @readonly
    routine Me.id() -> u64
}

protocol Timestamped {
    @readonly
    routine Me.created_at() -> DateTime

    @readonly
    routine Me.updated_at() -> DateTime
}

protocol Taggable {
    @readonly
    routine Me.tags() -> List<ValueText<64>>
}

# Compose multiple protocols
entity BlogPost follows Identifiable, Timestamped, Taggable {
    var post_id: u64
    var title: ValueText<256>
    var content: Text<letter32>  # Dynamic text for blog content
    var created: DateTime
    var updated: DateTime
    var tag_list: List<ValueText<64>>
}

@readonly
routine BlogPost.id() -> u64 {
    return me.post_id
}

@readonly
routine BlogPost.created_at() -> DateTime {
    return me.created
}

@readonly
routine BlogPost.updated_at() -> DateTime {
    return me.updated
}

@readonly
routine BlogPost.tags() -> List<ValueText<64>> {
    return me.tag_list
}
```

---

## Summary

**Protocols provide:**

- ✅ Interface contracts (abstract methods)
- ✅ Mixin behavior (fields + default implementations)
- ✅ Type constraints for generics
- ✅ Mutation safety annotations (`@readonly`, `@writable`, structural)
- ✅ Code reuse through default implementations

**Pattern:**

- Fields + abstract signatures inside protocol block
- Default implementations outside protocol block (saves indentation)
- Implementations inherit fields and can override defaults

**See Also:**

- [RazorForge Memory Model](RazorForge-Memory-Model.md) - Token system and mutation categories
- [RazorForge Generics](Generics.md) - Generic types and constraints
- [RazorForge Error Handling](RazorForge-Error-Handling.md) - `Crashable` protocol and `Outcome<T>`
- [RazorForge Data Types](RazorForge-Data-Types.md) - Overview of the type system
- [RazorForge Records](RazorForge-Records.md) - Value types
- [RazorForge Entities](RazorForge-Entities.md) - Reference types
- [RazorForge Residents](RazorForge-Residents.md) - Fixed-size reference types
