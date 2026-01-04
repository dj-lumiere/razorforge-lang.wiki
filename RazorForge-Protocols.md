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
    # Abstract method - must be implemented
    @readonly
    routine Me.draw()

    @readonly
    routine Me.bounds() -> Rectangle
}

# Implement the protocol
record Circle follows Drawable {
    center: Point
    radius: F32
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

* A `protocol` defines method signatures without implementation
* Protocols **cannot have fields** - they only define method contracts
* Abstract methods have no body (must be implemented)
* Default methods have a body (can be overridden)
* Types implement protocols using the `follows` keyword
* A type can follow multiple protocols: `record Foo follows A, B, C { }`
* The compiler verifies all abstract protocol methods are implemented
* Protocols work with **user-defined types**: `record`, `entity`, `resident`
* **`variant` does NOT implement protocols** – they have compiler-provided built-in methods instead

## Structure: Signatures Inside, Implementations Outside

To respect RazorForge's 80-character line limit, protocols follow this pattern:

**Inside the protocol block:**

- Abstract method signatures (no body)

**Outside the protocol block:**

- Default implementations (saves indentation)

```razorforge
protocol Serializable {
    # Abstract methods - no body, must implement
    @readonly
    routine Me.to_bytes() -> List<U8>

    routine Me.__create__!(data: List<U8>) -> Me
}

# Default implementation - outside to save indentation
@readonly
routine Serializable.to_hex() -> Text {
    let bytes = me.to_bytes()
    return bytes.select(b => b.to_hex())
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
    # Abstract - implement three-way comparison
    # Returns ME_SMALL if me < you, EQUAL if me == you, ME_LARGE if me > you
    @readonly
    routine Me.__cmp__(you: Me) -> ComparisonSign
}

# ComparisonSign choice type
choice ComparisonSign {
    ME_SMALL   # me < you
    EQUAL        # me == you
    ME_LARGE  # me > you
}

# Compiler automatically generates these from __cmp__:
# - Me.__lt__(you: Me) -> Bool  (checks ME_SMALL)
# - Me.__le__(you: Me) -> Bool  (checks ME_SMALL or EQUAL)
# - Me.__gt__(you: Me) -> Bool  (checks ME_LARGE)
# - Me.__ge__(you: Me) -> Bool  (checks ME_LARGE or EQUAL)

# Example: Point implements __cmp__, gets all ordering operators
record Point follows Comparable {
    x: F32
    y: F32
}

# Implement __cmp__ - compare by distance from origin
@readonly
routine Point.__cmp__(you: Point) -> ComparisonSign {
    let my_dist = me.x * me.x + me.y * me.y
    let you_dist = you.x * you.x + you.y * you.y

    if my_dist < you_dist {
        return ME_SMALL
    }
    if my_dist > you_dist {
        return ME_LARGE
    }
    return EQUAL
}

# That's it! Compiler generates __lt__, __le__, __gt__, __ge__ from __cmp__
let p1 = Point(x: 3.0, y: 4.0)  # distance = 5.0
let p2 = Point(x: 5.0, y: 12.0)  # distance = 13.0

p1 < p2   # true - uses compiler-generated Point.__lt__(Point) (from __cmp__)
p1 <= p2  # true - uses compiler-generated Point.__le__(Point) (from __cmp__)
p2 > p1   # true - uses compiler-generated Point.__gt__(Point) (from __cmp__)
p2 >= p1  # true - uses compiler-generated Point.__ge__(Point) (from __cmp__)
```

**Important:** Use `Me` in protocol signatures where the implementing type should appear. The compiler substitutes
the actual type when a concrete type implements the protocol.

---

## Mutation Annotations

Protocol methods must declare their **mutation category** using annotations. This is part of the contract.

### The Three Categories

| Annotation                      | Meaning                                    | Token Requirement      |
|---------------------------------|--------------------------------------------|------------------------|
| `@readonly`                     | Read-only access, doesn't mutate `me`      | Works with `Viewed<T>` |
| `@writable`                     | Mutates in-place within existing memory    | Requires `Hijacked<T>` |
| (no annotation) / `@migratable` | **Migrating** - modifies memory allocation | Requires ownership     |

**Default:** Methods without an annotation default to **migratable** (most restrictive, safest).

```razorforge
protocol Stack<T> {
    # Read-only - can be called on any token
    @readonly
    routine Me.is_empty() -> Bool

    @readonly
    routine Me.peek!() -> T

    # Migratable (default) - requires ownership
    routine Me.add_last(value: T)   # No annotation = migratable
    routine Me.remove_last!() -> T      # No annotation = migratable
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
    routine Me.describe() -> Text
}

record Person follows Describable {
    name: ValueText<256>
    age: S32
}

@readonly
routine Person.describe() -> Text {
    return f"{me.name} is {me.age} years old"
}
```

### Type-Level Methods

Type-level methods (like static methods) use `Me` as the receiver:

```razorforge
protocol Parseable {
    # Type-level method - Me as receiver
    routine Me.__create__!(input: Text) -> Me
}

record Point follows Parseable {
    x: F32
    y: F32
}

# Implementation uses concrete type
routine Point.__create__!(input: Text) -> Point {
    let parts = input.split(",")
    unless parts.count() == 2 {
        throw ParseError(message: "Expected 2 parts")
    }
    return Point(
        x: F32!(parts[0]),
        y: F32!(parts[1])
    )
}

routine Point.__create__() -> Point {
    return Point(x: 0.0, y: 0.0)
}
```

**Note:** Type-level methods have no `me` instance, so mutation annotations don't apply.

---

## Default Implementations

Default implementations provide reusable behavior. They go **outside** the protocol block to save indentation:

```razorforge
protocol Sequence<T> {
    # Abstract - must implement
    @readonly
    routine Me.count() -> UAddr

    @readonly
    routine Me.__getitem__!(index: Integral) -> T

    @readonly
    routine Me.__getitem__!(index: BackIndex) -> T
}

# Default implementations outside (saves 4 spaces of indentation!)
@readonly
routine Sequence<T>.is_empty() -> Bool {
    return me.count == 0  # Access field, not method call
}

@readonly
routine Sequence<T>.first!() -> T {
    if me.count > 0 {
        return me[0]
    }
    absent
}

@readonly
routine Sequence<T>.last!() -> T {
    if me.count > 0 {
        return me[^1]
    }
    absent
}
```

**Implementations can override defaults:**

```razorforge
entity List<T> follows Container<T> {
    # Internal heap buffer managed by compiler
    # Inherits: private var count: UAddr
}

# Must implement abstract methods
@readonly
routine List<T>.__getitem__(index: Integral) -> T {
    danger! {
        return me.buffer.read_as<T>(offset: UAddr!(index))
    }
}

routine List<T>.add_last(value: T) {
    # Implementation
}

# Inherits count(), is_empty(), first(), last()
# Can optionally override for efficiency:
@readonly
routine List<T>.is_empty() -> Bool {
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
    routine Me.collides_with(you: Me) -> Bool

    @readonly
    routine Me.bounds() -> Rectangle
}

protocol Updateable {
    @writable
    routine Me.update(delta_time: F32)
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
routine Sprite.collides_with(you: Sprite) -> Bool {
    # Collision detection
}

@readonly
routine Sprite.bounds() -> Rectangle {
    return Rectangle(me.position, me.size)
}

@writable
routine Sprite.update(delta_time: Duration) {
    # Update logic
}
```

---

## Generic Constraints

Protocols are commonly used to constrain generic type parameters:

```razorforge
protocol Comparable {
    @readonly
    routine Me.__cmp__(you: Me) -> ComparisonSign
}

choice ComparisonSign {
    ME_SMALL   # me < you
    EQUAL        # me == you
    ME_LARGE  # me > you
}

# Generic function constrained by protocol
routine List<T>.get_max!<T>() -> T
requires T follows Comparable {
    if me.count == 0 {
        absent
    }

    var max = me[0]
    for item in me.view() {
        if item > max {  # Uses compiler-generated __gt__ from __cmp__
            max = item
        }
    }
    return max
}

# Usage
record Score follows Comparable {
    value: S32
}

@readonly
routine Score.__cmp__(you: Score) -> ComparisonSign {
    if me.value < you.value {
        return ME_SMALL
    }
    if me.value > you.value {
        return ME_LARGE
    }
    return EQUAL
}

let scores = List<Score>()
scores.add_last(Score(value: 100))
scores.add_last(Score(value: 200))
let highest = find_max(scores)  # Returns Score(value: 200)
```

---

## Protocol as Parameter Type

When a routine parameter uses a protocol name directly as its type, it acts as shorthand for an implicit generic
with a `follows` constraint. This provides a concise way to accept any type that implements the protocol:

```razorforge
# Protocol-as-type syntax (shorthand)
routine print_info(item: Displayable) {
    show(item.to_text())
}

# Equivalent to explicit generic (expanded form)
routine print_info<T>(item: T)
requires T follows Displayable {
    show(item.to_text())
}
```

### When to Use Each Form

| Form             | Syntax                          | Use Case                                             |
|------------------|---------------------------------|------------------------------------------------------|
| Protocol-as-type | `foo(x: Protocol)`              | Simple cases, single parameter                       |
| Explicit generic | `foo<T follows Protocol>(x: T)` | Multiple parameters of same type, return type uses T |

```razorforge
# Protocol-as-type: simple, concise
routine describe(item: Displayable) -> Text {
    return item.to_text()
}

# Explicit generic: needed when return type must match parameter type
routine duplicate<T>(item: T) -> T
requires T follows Cloneable {
    return item.clone()
}

# Explicit generic: needed when multiple parameters must be same type
routine compare<T>(a: T, b: T) -> ComparisonSign
requires T follows Comparable {
    return a.__cmp__(b)
}
```

### Multiple Protocol Requirements

For parameters requiring multiple protocols, use explicit generics with multiple constraints:

```razorforge
# Cannot use protocol-as-type for multiple constraints
routine process<T>(item: T)
requires T follows Displayable, Serializable {
    show(item.to_text())
    save_to_file(item.serialize())
}
```

---

## Type Erasure with `Erased<T>`

When you need a **polymorphic collection** — a container holding different concrete types that all follow the same
protocol — use `Erased<T>`.

### The Problem

Without inheritance, different types that follow the same protocol are unrelated:

```razorforge
protocol Widget {
    @readonly
    routine Me.render()
}

entity Button follows Widget { var label: ValueText<64> }
entity Label follows Widget { var text: ValueText<256> }
entity Slider follows Widget { var value: F32 }

# This doesn't work - Button and Label are unrelated types
let widgets: List<Widget> = List()  # CE: Widget is a protocol, not a concrete type
```

### The Solution: `Erased<T>`

`Erased<T>` is a **compiler primitive** that wraps any concrete type following protocol `T`:

```razorforge
# Create a polymorphic collection
let widgets: List<Erased<Widget>> = List()

# Add different concrete types
let button = Button(label: "OK")
let label = Label(text: "Hello")
let slider = Slider(value: 0.5)

widgets.add_last(button.erase())   # Erased<Widget>
widgets.add_last(label.erase())    # Erased<Widget>
widgets.add_last(slider.erase())   # Erased<Widget>

# Call protocol methods through dynamic dispatch
for widget in widgets {
    widget.render()  # Dispatches to Button.render(), Label.render(), etc.
}
```

### Constraint: Protocols Only

`Erased<T>` only accepts **protocols** as the type parameter:

```razorforge
# ✅ Valid - Widget is a protocol
let widgets: List<Erased<Widget>> = List()

# ❌ CE: S32 is not a protocol
let nums: List<Erased<S32>> = List()

# ❌ CE: Button is an entity, not a protocol
let buttons: List<Erased<Button>> = List()
```

### How It Works

`Erased<T>` is a **fat pointer** containing two pointers:

```
┌─────────────────┐
│  Erased<Widget> │
├─────────────────┤
│ data: ──────────┼──► [Button instance on heap]
│ vtable: ────────┼──► [Widget vtable for Button]
└─────────────────┘
```

- **Data pointer**: Points to the heap-allocated concrete instance
- **VTable pointer**: Points to the method table for the protocol

The compiler generates:

- **Allocation**: When calling `.erase()` on a concrete type
- **VTables**: One per (ConcreteType, Protocol) pair
- **Dynamic dispatch**: Method calls go through the vtable
- **Cleanup**: Destructor called when `Erased<T>` is dropped

### The `.erase()` Method

Any type that follows a protocol gets an `.erase()` method:

```razorforge
protocol Drawable {
    @readonly
    routine Me.draw()
}

record Circle follows Drawable {
    center: Point
    radius: F32
}

@readonly
routine Circle.draw() {
    # Draw circle
}

let circle = Circle(center: Point(0, 0), radius: 10.0)
let erased: Erased<Drawable> = circle.erase()  # Type-erased

erased.draw()  # Calls Circle.draw() via dynamic dispatch
```

### Multiple Protocols

For types following multiple protocols, erase to each protocol separately:

```razorforge
protocol Drawable { @readonly routine Me.draw() }
protocol Clickable { @readonly routine Me.on_click() }

entity Button follows Drawable, Clickable {
    var label: ValueText<64>
}

let button = Button(label: "OK")

# Erase to different protocols
let drawable: Erased<Drawable> = button.erase()
let clickable: Erased<Clickable> = button.erase()

# Each has access only to that protocol's methods
drawable.draw()        # ✅ OK
drawable.on_click()    # ❌ CE: Erased<Drawable> has no on_click()
clickable.on_click()   # ✅ OK
```

### Performance Considerations

| Operation   | Cost                                           |
|-------------|------------------------------------------------|
| `.erase()`  | Heap allocation + vtable lookup                |
| Method call | Indirect call through vtable (~2-5ns overhead) |
| Drop        | Virtual destructor call                        |

Use `Erased<T>` when you need runtime polymorphism. For compile-time polymorphism (generics), prefer
`T follows Protocol` constraints — they have zero overhead.

### Comparison with Suflae

| Language   | Erasure Behavior                                             |
|------------|--------------------------------------------------------------|
| RazorForge | **Explicit** — must call `.erase()` and use `Erased<T>` type |
| Suflae     | **Automatic** — protocol types are automatically erased      |

```suflae
# Suflae: automatic erasure
let widgets: List<Widget> = List()  # Widget is automatically erased
widgets.add_last(Button(label: "OK"))  # No .erase() needed
```

---

## Built-in Protocols

RazorForge provides several built-in protocols:

### Hashable

For types that can be hashed (used as dictionary keys):

```razorforge
protocol Hashable {
    @readonly
    routine Me.hash() -> U64
}

# Records automatically implement Hashable if all fields are hashable
record Point {
    x: S32
    y: S32
}
# Point is automatically Hashable (S32 is hashable)

# Manual implementation
record CustomKey follows Hashable {
    id: ValueText<128>
}

@readonly
routine CustomKey.hash() -> U64 {
    return me.id.hash()
}
```

### Comparable

For types that can be ordered using three-way comparison:

```razorforge
protocol Comparable {
    @readonly
    routine Me.__cmp__(you: Me) -> ComparisonSign
    # Returns: ME_SMALL if me < you, EQUAL if equal, ME_LARGE if me > you
}

choice ComparisonSign {
    ME_SMALL
    EQUAL
    ME_LARGE
}

record Version follows Comparable {
    major: S32
    minor: S32
    patch: S32
}

@readonly
routine Version.__cmp__(you: Version) -> ComparisonSign {
    if me.major != you.major {
        return if me.major < you.major then ME_SMALL else ME_LARGE
    }
    if me.minor != you.minor {
        return if me.minor < you.minor then ME_SMALL else ME_LARGE
    }
    if me.patch < you.patch {
        return ME_SMALL
    }
    if me.patch > you.patch {
        return ME_LARGE
    }
    return EQUAL
}
```

### Crashable

For custom error types (see [RazorForge Error Handling](RazorForge-Error-Handling.md)):

```razorforge
# From stdlib/errors/Crashable.rf
protocol Crashable {
    @readonly
    routine Me.crash_message() -> Text
}

# Custom error type
entity ValidationError follows Crashable {
    field_name: Text
    reason: Text
}

# Extension method implementing protocol (compile-time specification)
@readonly
routine ValidationError.crash_message() -> Text {
    return f"Validation failed for {me.field_name}: {me.reason}"
}

routine validate_email!(email: Text) -> Text {
    unless email.contains("@") {
        throw ValidationError(
            field_name: "email",
            reason: "Missing @ symbol"
        )
        # Compiler at 'throw' automatically generates stack trace + debug info
    }
    return email
}
```

### Displayable

For types that can be converted to text:

```razorforge
protocol Displayable {
    @readonly
    routine Me.to_text() -> Text

    @readonly
    routine Me.to_debug() -> Text
}

# Most types automatically implement Displayable
# Custom implementation:
record User follows Displayable {
    id: U64
    name: ValueText<128>
    email: ValueText<128>
}

@readonly
routine User.to_text() -> Text {
    return f"{me.name} ({me.email})"
}

@readonly
routine User.to_debug() -> Text {
    return f"User(id: {me.id}, name: \"{me.name}\", email: \"{me.email}\")"
}
```

#### Default Field Visibility in to_text() and to_debug()

When types don't provide custom implementations, the compiler generates default `to_text()` and `to_debug()`
implementations with **different field visibility**:

| Method       | Includes Fields                 | Purpose               |
|--------------|---------------------------------|-----------------------|
| `to_text()`  | `public`, `internal`            | User-facing display   |
| `to_debug()` | `public`, `internal`, `private` | Debugging/diagnostics |

**Output Format:** Both use constructor syntax: `TypeName(field: value, ...)`

```razorforge
entity Account {
    public var balance: Decimal
    internal var transaction_count: U32
    private var encryption_key: ValueText<64>
}

# Default to_text() output:
# Account(balance: 100.50, transaction_count: 42)
# (Excludes 'encryption_key' which is private)

# Default to_debug() output:
# Account(balance: 100.50, transaction_count: 42, encryption_key: "****")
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
routine Account.to_text() -> Text {
    return f"Account: {me.balance}"  # Custom format, any fields
}
```

---

## Protocol Inheritance

Protocols can follow other protocols:

```razorforge
protocol Printable {
    @readonly
    routine Me.to_text() -> Text
}

protocol DetailedPrintable follows Printable {
    @readonly
    routine Me.to_debug() -> Text

    @readonly
    routine Me.to_json() -> Text
    # Also requires to_text() from Printable
}

record Article follows DetailedPrintable {
    title: ValueText<128>
    content: ValueText<128>
}

@readonly
routine Article.to_text() -> Text {
    return me.title
}

@readonly
routine Article.to_debug() -> Text {
    return f"Article(title: \"{me.title}\", " +
           f"content_length: {me.content.count()})"
}

@readonly
routine Article.to_json() -> Text {
    return f"\{\"title\": \"{me.title}\", \"content\": \"{me.content}\"\}"
}
```

---

## Protocols with Error Handling

Protocols integrate seamlessly with `!` functions for error handling:

```razorforge
protocol Serializable {
    routine Me.deserialize!(data: Text) -> Me

    @readonly
    routine Me.serialize!() -> Text
}

record Config follows Serializable {
    host: ValueText<128>
    port: S32
}

routine Config.deserialize!(data: Text) -> Config {
    let parts = data.split(",")
    unless parts.count() == 2 {
        throw SerializationError(message: "Invalid config format")
    }

    let host = parts[0]
    let port = S32!(parts[1])
    return Config(host: host, port: port)
}

@readonly
routine Config.serialize!() -> Text {
    return f"{me.host},{me.port}"
}

# Usage with error propagation
routine load_config!(path: Text) -> Config {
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
    routine Me.scale(factor: F32) -> Me
}

record Point follows Transformable {
    x: F32
    y: F32
}

@readonly
routine Point.scale(factor: F32) -> Point {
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
    var content: Text  # Dynamic text for file contents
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
    routine Me.log(message: Text)

    routine Me.flush()
}

resident SystemLogger follows Logger {
    buffer: FixedBytesBuffer<4096>,
    write_pos: U32
}

@writable
routine SystemLogger.log(message: Text) {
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
    routine Me.id() -> U64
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
    var post_id: U64
    var title: ValueText<256>
    var content: Text  # Dynamic text for blog content
    var created: DateTime
    var updated: DateTime
    var tag_list: List<ValueText<64>>
}

@readonly
routine BlogPost.id() -> U64 {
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
- ✅ Type constraints for generics
- ✅ Mutation safety annotations (`@readonly`, `@writable`, structural)
- ✅ Code reuse through default implementations

**Pattern:**

- Abstract method signatures inside protocol block
- Default implementations outside protocol block (saves indentation)
- Types implement protocol methods and can override defaults

**See Also:**

- [RazorForge Memory Model](RazorForge-Memory-Model.md) - Token system and mutation categories
- [RazorForge Generics](RazorForge-Generics.md) - Generic types and constraints
- [RazorForge Error Handling](RazorForge-Error-Handling.md) - `Crashable` protocol and `Outcome<T>`
- [RazorForge Data Types](RazorForge-Data-Types.md) - Overview of the type system
- [RazorForge Records](RazorForge-Records.md) - Value types
- [RazorForge Entities](RazorForge-Entities.md) - Reference types
- [RazorForge Residents](RazorForge-Residents.md) - Fixed-size reference types
