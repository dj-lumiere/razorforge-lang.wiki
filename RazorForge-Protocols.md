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
    routine draw() -> None

    @readonly
    routine bounds() -> Rectangle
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
    routine get!(me, index: uaddr) -> T

    routine push(me, value: T)
}

# Complex default - outside to save indentation
@readonly
routine Container<T>.is_empty(me) -> bool {
    return me.count == 0
}

@readonly
routine Container<T>.is_full(me) -> bool {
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
protocol Clonable {
    # Me refers to the implementing type
    @readonly
    routine clone(me) -> Me
}

protocol Comparable {
    # Me in parameter means "same type as me"
    @readonly
    routine compare_to(me, other: Me) -> s32
}

record Point follows Clonable, Comparable {
    x: f32,
    y: f32
}

# Me becomes Point when implemented
@readonly
routine Point.clone() -> Point {
    return Point(x: me.x, y: me.y)
}

@readonly
routine Point.compare_to(other: Point) -> s32 {
    let my_dist = me.x * me.x + me.y * me.y
    let other_dist = other.x * other.x + other.y * other.y
    return s32(my_dist - other_dist)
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
    # Read-only - can be called on any token
    @readonly
    routine count(me) -> uaddr

    @readonly
    routine get!(me, index: uaddr) -> T

    # Writable - requires Hijacked<T> token
    @writable
    routine swap(me, i: uaddr, j: uaddr)

    # Structural (default) - requires ownership
    routine push(me, value: T)   # No annotation = structural
    routine pop!(me) -> T        # No annotation = structural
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
    # Instance method - has 'me'
    @readonly
    routine describe(me) -> Text
}

record Person follows Describable {
    name: Text,
    age: s32
}

@readonly
routine Person.describe() -> Text {
    return "#{me.name} is #{me.age} years old"
}
```

### Type-Level Methods

Type-level methods (like static methods) use `Me` as the receiver:

```razorforge
protocol Parseable {
    # Type-level method - Me as receiver
    routine Me.parse(input: Text) -> Maybe<Me>

    # Type-level with default
    routine Me.__create__() -> Me
}

record Point follows Parseable {
    x: f32,
    y: f32
}

# Implementation uses concrete type
routine Point.parse(input: Text) -> Maybe<Point> {
    let parts = input.split(",")
    if parts.count() != 2 {
        return None
    }
    return Point(
        x: parts[0].to_f32()?,
        y: parts[1].to_f32()?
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
    private var _cache: Dict<Text, T>?
    private var _cache_hits: uaddr
    private var _cache_misses: uaddr

    # Abstract - must implement
    @readonly
    routine compute_value(me, key: Text) -> T
}

# Default implementation outside (uses protocol fields)
@readonly
routine Cached<T>.get_cached(me, key: Text) -> T {
    when me._cache {
        is None => {
            me._cache = Dict()
            let value = me.compute_value(key)
            me._cache.insert(key, value)
            me._cache_misses += 1
            return value
        }
        else cache => {
            when cache.get(key) {
                is None => {
                    let value = me.compute_value(key)
                    cache.insert(key, value)
                    me._cache_misses += 1
                    return value
                }
                else hit => {
                    me._cache_hits += 1
                    return hit
                }
            }
        }
    }
}

@readonly
routine Cached<T>.cache_stats(me) -> (uaddr, uaddr) {
    return (me._cache_hits, me._cache_misses)
}

# Using the protocol
entity ExpensiveCalculator follows Cached<f64> {
    # Calculator's own fields
    var precision: s32

    # Inherits from Cached<f64>:
    # - private var _cache: Dict<Text, f64>?
    # - private var _cache_hits: uaddr
    # - private var _cache_misses: uaddr
}

# Only need to implement compute_value
@readonly
routine ExpensiveCalculator.compute_value(key: Text) -> f64 {
    # Expensive computation here
}

# Automatically inherits get_cached() and cache_stats()!
```

---

## Default Implementations

Default implementations provide reusable behavior. They go **outside** the protocol block to save indentation:

```razorforge
protocol Container<T> {
    private var _count: uaddr

    # Abstract - must implement
    @readonly
    routine get!(me, index: uaddr) -> T

    routine push(me, value: T)
}

# Default implementations outside (saves 4 spaces of indentation!)
@readonly
routine Container<T>.count(me) -> uaddr {
    return me._count
}

@readonly
routine Container<T>.is_empty(me) -> bool {
    return me._count == 0
}

@readonly
routine Container<T>.first(me) -> Maybe<T> {
    if me._count > 0 {
        return me.get!(0)
    }
    return None
}

@readonly
routine Container<T>.last(me) -> Maybe<T> {
    if me._count > 0 {
        return me.get!(me._count - 1)
    }
    return None
}
```

**Implementations can override defaults:**

```razorforge
entity List<T> follows Container<T> {
    private var _buffer: DynamicSlice
    # Inherits: private var _count: uaddr
}

# Must implement abstract methods
@readonly
routine List<T>.get!(index: uaddr) -> T {
    return me._buffer.read_as<T>(offset: index)
}

routine List<T>.push(value: T) {
    # Implementation
}

# Inherits count(), is_empty(), first(), last()
# Can optionally override for efficiency:
@readonly
routine List<T>.is_empty() -> bool {
    return me._count == 0  # Same as default, but explicit
}
```

---

## Multiple Protocols

Types can implement multiple protocols:

```razorforge
protocol Drawable {
    @readonly
    routine draw(me) -> None
}

protocol Collidable {
    @readonly
    routine collides_with(me, other: Me) -> bool

    @readonly
    routine bounds(me) -> Rectangle
}

protocol Updateable {
    @writable
    routine update(me, delta_time: f32) -> None
}

entity Sprite follows Drawable, Collidable, Updateable {
    position: Point,
    texture: Texture,
    size: Point
}

@readonly
routine Sprite.draw() -> None {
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
routine Sprite.update(delta_time: f32) -> None {
    # Update logic
}
```

---

## Generic Constraints

Protocols are commonly used to constrain generic type parameters:

```razorforge
protocol Comparable {
    @readonly
    routine compare_to(me, other: Me) -> s32
}

# Generic function constrained by protocol
routine find_max<T follows Comparable>(items: List<T>) -> Maybe<T> {
    if items.count() == 0 {
        return None
    }

    var max = items.get!(0)
    for item in items.view() {
        if item.compare_to(max) > 0 {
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
routine Score.compare_to(other: Score) -> s32 {
    return me.value - other.value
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
    routine hash(me) -> u64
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
    routine compare_to(me, other: Me) -> s32
    # Returns: negative if less, 0 if equal, positive if greater
}

record Version follows Comparable {
    major: s32,
    minor: s32,
    patch: s32
}

@readonly
routine Version.compare_to(other: Version) -> s32 {
    if me.major != other.major {
        return me.major - other.major
    }
    if me.minor != other.minor {
        return me.minor - other.minor
    }
    return me.patch - other.patch
}
```

### Crashable

For custom error types (see [RazorForge Error Handling](RazorForge-Error-Handling.md)):

```razorforge
protocol Crashable {
    @readonly
    routine crash_message(me) -> Text
}

record ValidationError follows Crashable {
    field_name: Text,
    reason: Text
}

@readonly
routine ValidationError.crash_message() -> Text {
    return "Validation failed for #{me.field_name}: #{me.reason}"
}

routine validate_email(email: Text) -> Outcome<Text> {
    if not email.contains("@") {
        return Failure(ValidationError(
            field_name: "email",
            reason: "Missing @ symbol"
        ))
    }
    return Success(email)
}
```

### Displayable

For types that can be converted to text:

```razorforge
protocol Displayable {
    @readonly
    routine to_text(me) -> Text

    @readonly
    routine to_debug(me) -> Text
}

# Most types automatically implement Displayable
# Custom implementation:
record User follows Displayable {
    id: u64,
    name: Text,
    email: Text
}

@readonly
routine User.to_text() -> Text {
    return "#{me.name} (#{me.email})"
}

@readonly
routine User.to_debug() -> Text {
    return "User { id: #{me.id}, name: \"#{me.name}\", " +
           "email: \"#{me.email}\" }"
}
```

---

## Protocol Inheritance

Protocols can extend other protocols:

```razorforge
protocol Printable {
    @readonly
    routine to_text(me) -> Text
}

protocol DetailedPrintable follows Printable {
    @readonly
    routine to_debug(me) -> Text

    @readonly
    routine to_json(me) -> Text
    # Also requires to_text() from Printable
}

record Article follows DetailedPrintable {
    title: Text,
    content: Text
}

@readonly
routine Article.to_text() -> Text {
    return me.title
}

@readonly
routine Article.to_debug() -> Text {
    return "Article { title: \"#{me.title}\", " +
           "content_length: #{me.content.length()} }"
}

@readonly
routine Article.to_json() -> Text {
    return "{\"title\": \"#{me.title}\", " +
           "\"content\": \"#{me.content}\"}"
}
```

---

## Protocols with Error Handling

Protocols integrate seamlessly with `Outcome<T>` for error handling:

```razorforge
protocol Serializable {
    routine Me.try_deserialize(data: Text) -> Outcome<Me>

    @readonly
    routine try_serialize(me) -> Outcome<Text>
}

record Config follows Serializable {
    host: Text,
    port: s32
}

routine Config.try_deserialize(data: Text) -> Outcome<Config> {
    let parts = data.split(",")
    if parts.count() != 2 {
        return Failure("Invalid config format")
    }

    let host = parts[0]
    when parts[1].to_s32() {
        is None => return Failure("Invalid port number")
        else port => return Success(Config(host: host, port: port))
    }
}

@readonly
routine Config.try_serialize() -> Outcome<Text> {
    return Success("#{me.host},#{me.port}")
}

# Usage with error propagation
routine load_config(path: Text) -> Outcome<Config> {
    let data = try_read_file(path)?
    let config = Config.try_deserialize(data)?
    return Success(config)
}
```

---

## Protocols with All Type Categories

Protocols work with all RazorForge types:

### Protocols on Records

```razorforge
protocol Transformable {
    @readonly
    routine scale(me, factor: f32) -> Me
}

record Point follows Transformable {
    x: f32,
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
    routine try_save(me) -> Outcome<None>
    routine try_load(me) -> Outcome<None>
}

entity Document follows Saveable {
    path: Text,
    content: Text
}

routine Document.try_save() -> Outcome<None> {
    try_write_file(me.path, me.content)?
    return Success(None)
}

routine Document.try_load() -> Outcome<None> {
    let content = try_read_file(me.path)?
    me.content = content
    return Success(None)
}
```

### Protocols on Residents

```razorforge
protocol Logger {
    @writable
    routine log(me, message: Text) -> None

    routine flush(me) -> None
}

resident SystemLogger follows Logger {
    buffer: FixedTextBuffer<letter8, 4096>,
    write_pos: u32
}

@writable
routine SystemLogger.log(message: Text) -> None {
    # Append to buffer
}

routine SystemLogger.flush() -> None {
    # Flush to output
}
```

---

## Advanced: Protocol Composition

Combine multiple protocols for rich interfaces:

```razorforge
protocol Identifiable {
    @readonly
    routine id(me) -> u64
}

protocol Timestamped {
    @readonly
    routine created_at(me) -> DateTime

    @readonly
    routine updated_at(me) -> DateTime
}

protocol Taggable {
    @readonly
    routine tags(me) -> List<Text>
}

# Compose multiple protocols
entity BlogPost follows Identifiable, Timestamped, Taggable {
    post_id: u64,
    title: Text,
    content: Text,
    created: DateTime,
    updated: DateTime,
    tag_list: List<Text>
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
routine BlogPost.tags() -> List<Text> {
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
