# Protocols in Suflae

## Overview

A `protocol` in Suflae defines a **contract** that types can implement. Protocols are similar to interfaces in Java/C#
or traits in Rust, providing compile-time polymorphism and type constraints.

## The "Why" of Protocols

Use a `protocol` when you need:

- A shared interface across different types (entities, records, etc.)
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

```suflae
# Define a protocol
protocol Drawable:
    routine draw()
    routine bounds() -> Rectangle

# Implement the protocol
entity Circle follows Drawable:
    center: Point
    radius: Decimal

# Extension methods implementing protocol
routine Circle.draw():
    # Drawing implementation
    pass

routine Circle.bounds() -> Rectangle:
    # Calculate bounding box
    pass
```

## Key Rules

* A `protocol` defines method signatures without implementation
* Protocols **cannot have fields** - they only define method contracts
* Types implement protocols using the `follows` keyword
* A type can follow multiple protocols: `record Foo follows A, B, C:`
* Protocols can require both instance methods and type-level methods
* The compiler verifies all protocol methods are implemented
* Protocols work with **user-defined types**: `record`, `entity`
* **`choice` does NOT implement protocols** - it has compiler-provided built-in methods instead

## Protocol Methods

### Instance Methods

Methods that operate on an instance of the type:

```suflae
protocol Describable:
    # Instance method - requires 'me'
    routine describe() -> Text

entity Person follows Describable:
    name: Text
    age: Integer

# Extension method
routine Person.describe() -> Text:
    return f"{me.name} is {me.age} years old"
```

### Type-Level Methods

Methods associated with the type itself (not instances):

```suflae
protocol Parseable:
    # Type-level method - uses 'Me' as receiver
    routine Me.__create__!(input: Text) -> Me

entity Point follows Parseable:
    x: Decimal
    y: Decimal

# Extension method (type-level)
routine Point.__create__!(input: Text) -> Point:
    # Parse "x,y" format
    let parts = input.split(",")
    unless parts.length() == 2:
        throw ParseError(message: "Invalid format")

    unless parts[0].try_Decimal!() is Decimal dec0:
        throw ParseError(message: "Invalid format")

    unless parts[1].try_Decimal!() is Decimal dec1:
        throw ParseError(message: "Invalid format")

    return Point(x: dec0, y: dec1)
```

## Multiple Protocols

Types can implement multiple protocols:

```suflae
protocol Drawable:
    routine Me.draw()

protocol Collidable:
    routine Me.collides_with(you: Me) -> Bool
    routine Me.bounds() -> Rectangle

protocol Updateable:
    routine Me.update(delta_time: Decimal)

entity Sprite follows Drawable, Collidable, Updateable:
    var position: Point
    var texture: Texture
    var size: Point

# Extension methods
routine Sprite.draw():
    # Render sprite
    pass

routine Sprite.collides_with(you: Sprite) -> Bool:
    # Collision detection
    pass

routine Sprite.bounds() -> Rectangle:
    return Rectangle(me.position, me.size)

routine Sprite.update(delta_time: Decimal):
    # Update logic
    pass
```

## Generic Constraints

Protocols are commonly used to constrain generic type parameters:

```suflae
protocol Comparable:
    @readonly
    routine Me.__cmp__(you: Me) -> ComparisonSign

choice ComparisonSign:
    LEFT_SMALL   # me < you
    EQUAL        # me == you
    RIGHT_SMALL  # me > you

# Generic function constrained by protocol
routine get_max!<T follows Comparable>(items: List<T>) -> T:
    unless items.length() > 0:
        absent

    var max = items[0]
    for item in items:
        if item > max:  # Uses compiler-generated __gt__ from __cmp__
            max = item

    return max

# Usage
entity Score follows Comparable:
    value: Integer

@readonly
routine Score.__cmp__(you: Score) -> ComparisonSign:
    if me.value < you.value:
        return LEFT_SMALL
    if me.value > you.value:
        return RIGHT_SMALL
    return EQUAL

let scores = List<Score>()
scores.append(Score(value: 100))
scores.append(Score(value: 200))
let highest = find_max(scores)  # Returns Score(value: 200)
```

## Protocol as Parameter Type

When a routine parameter uses a protocol name directly as its type, it acts as shorthand for an implicit generic
with a `follows` constraint. This provides a concise way to accept any type that implements the protocol:

```suflae
# Protocol-as-type syntax (shorthand)
routine print_info(item: Displayable):
    show(item.to_text())

# Equivalent to explicit generic (expanded form)
routine print_info<T>(item: T) requires T follows Displayable:
    show(item.to_text())
```

### When to Use Each Form

| Form             | Syntax                          | Use Case                                             |
|------------------|---------------------------------|------------------------------------------------------|
| Protocol-as-type | `foo(x: Protocol)`              | Simple cases, single parameter                       |
| Explicit generic | `foo<T follows Protocol>(x: T)` | Multiple parameters of same type, return type uses T |

```suflae
# Protocol-as-type: simple, concise
routine describe(item: Displayable) -> Text:
    return item.to_text()

# Explicit generic: needed when return type must match parameter type
routine duplicate<T>(item: T) -> T
requires T follows Cloneable:
    return item.clone()

# Explicit generic: needed when multiple parameters must be same type
routine compare<T>(a: T, b: T) -> ComparisonSign
requires T follows Comparable:
    return a.__cmp__(b)
```

### Multiple Protocol Requirements

For parameters requiring multiple protocols, use explicit generics with multiple constraints:

```suflae
# Cannot use protocol-as-type for multiple constraints
routine process<T>(item: T)
requires T follows Displayable, Serializable:
    show(item.to_text())
    save_to_file(item.serialize())
```

---

## Built-in Protocols

Suflae provides several built-in protocols:

### Hashable

For types that can be hashed (used as dictionary keys):

```suflae
protocol Hashable:
    routine hash() -> Integer

# Entities automatically implement Hashable if all fields are hashable
entity Point:
    x: Integer
    y: Integer
# Point is automatically Hashable (Integer is hashable)

# Manual implementation
entity CustomKey follows Hashable:
    id: Text

# Extension method
routine CustomKey.hash() -> Integer:
    return me.id.hash()
```

### Comparable

For types that can be ordered using three-way comparison:

```suflae
protocol Comparable:
    @readonly
    routine Me.__cmp__(you: Me) -> ComparisonSign
    # Returns: LEFT_SMALL if me < you, EQUAL if equal, RIGHT_SMALL if me > you

choice ComparisonSign:
    LEFT_SMALL
    EQUAL
    RIGHT_SMALL

entity Version follows Comparable:
    major: Integer
    minor: Integer
    patch: Integer

@readonly
routine Version.__cmp__(you: Version) -> ComparisonSign:
    if me.major != you.major:
        return if me.major < you.major then LEFT_SMALL else RIGHT_SMALL
    if me.minor != you.minor:
        return if me.minor < you.minor then LEFT_SMALL else RIGHT_SMALL
    if me.patch < you.patch:
        return LEFT_SMALL
    if me.patch > you.patch:
        return RIGHT_SMALL
    return EQUAL
```

### Crashable

For custom error types (see [Suflae Error Handling](Suflae-Error-Handling.md)):

```suflae
# From stdlib/errors/Crashable.rf
protocol Crashable:
    @readonly
    routine Me.crash_message() -> Text

# Custom error type
entity ValidationError follows Crashable:
    field_name: Text
    reason: Text

# Extension method implementing protocol (compile-time specification)
@readonly
routine ValidationError.crash_message() -> Text:
    return f"Validation failed for {me.field_name}: {me.reason}"

routine validate_email!(email: Text) -> Text:
    unless email.contains("@"):
        throw ValidationError(
            field_name: "email",
            reason: "Missing @ symbol"
        )
        # Compiler at 'throw' generates stack trace + debug info
    return email
```

### Displayable

For types that can be converted to text:

```suflae
protocol Displayable:
    routine to_text() -> Text
    routine to_debug() -> Text

# Most types automatically implement Displayable
# Custom implementation:
entity User follows Displayable:
    id: Integer
    name: Text
    email: Text

# Extension methods implementing protocol
routine User.to_text() -> Text:
    return f"{me.name} ({me.email})"

routine User.to_debug() -> Text:
    return f"User(id: {me.id}, name: \"{me.name}\", email: \"{me.email}\")"
```

#### Default Field Visibility in to_text() and to_debug()

When types don't provide custom implementations, the compiler generates default `to_text()` and `to_debug()`
implementations with **different field visibility**:

| Method       | Includes Fields                 | Purpose               |
|--------------|---------------------------------|-----------------------|
| `to_text()`  | `public`, `internal`            | User-facing display   |
| `to_debug()` | `public`, `internal`, `private` | Debugging/diagnostics |

**Output Format:** Both use constructor syntax: `TypeName(field: value, ...)`

```suflae
entity Account:
    public var balance: Decimal
    internal var transaction_count: Integer
    private var encryption_key: Text

# Default to_text() output:
# Account(balance: 100.50, transaction_count: 42)
# (Excludes 'encryption_key' which is private)

# Default to_debug() output:
# Account(balance: 100.50, transaction_count: 42, encryption_key: "****")
# (Includes all fields, even private ones)
```

**String Interpolation:**

```suflae
let account = Account(...)

# Uses to_text() by default
show(f"{account}")        # Account(balance: 100.50, ...)

# Uses to_debug() with :!d format
show(f"{account:!d}")     # Account(balance: 100.50, ..., encryption_key: "****")
```

**Custom implementations override this behavior:**

```suflae
routine Account.to_text() -> Text:
    return f"Account: {me.balance}"  # Custom format, any fields
```

## Protocol Inheritance

Protocols can extend other protocols:

```suflae
protocol Printable:
    routine to_text() -> Text

protocol DetailedPrintable follows Printable:
    routine to_debug() -> Text
    routine to_json() -> Text
    # Also requires to_text() from Printable

entity Article follows DetailedPrintable:
    title: Text
    content: Text

# Extension methods implementing protocol
routine Article.to_text() -> Text:
    return me.title

routine Article.to_debug() -> Text:
    return f"Article(title: \"{me.title}\", content_length: {me.content.length()})"

routine Article.to_json() -> Text:
    return f"{{\"title\": \"{me.title}\", \"content\": \"{me.content}\"}}"
```

## Protocols with Error Handling

Protocols integrate seamlessly with `Result<T>` for error handling:

```suflae
protocol Serializable:
    routine Text.deserialize!() -> Me
    routine Me.serialize() -> Text

entity Config follows Serializable:
    host: Text
    port: Integer

routine Text.deserialize!() -> Config:
    # Parse JSON-like format
    let parts = me.split(",")
    unless parts.length() == 2:
        throw SerializationError(message: "Invalid config format")

    let host = parts[0]
    let port = parts[1].Integer()?

    return Config(host: host, port: port)

routine Config.serialize() -> Text:
    return f"{me.host},{me.port}"

# Usage with error propagation
routine load_config!(path: Text) -> Config:
    let data = read_file!(path)
    let config = data.deserialize!()
    return config
```

## Protocols with All Type Categories

Protocols work with all Suflae types:

### Protocols on Records

```suflae
protocol Transformable:
    routine scale(factor: Decimal) -> me

entity Point follows Transformable:
    x: Decimal
    y: Decimal

routine Point.scale(factor: Decimal) -> Point:
    return Point(x: me.x * factor, y: me.y * factor)
```

### Protocols on Entities

```suflae
protocol Saveable:
    routine save()
    routine load()

entity Document follows Saveable:
    var path: Text
    var content: Text

# Extension methods implementing protocol
routine Document.save():
    write_file(me.path, me.content)

routine Document.load():
    let content = check_read_file(me.path)?
    me.content = content
```

### Protocols on Shared Entities (Actor Model)

```suflae
protocol MessageProcessor:
    routine process_message(msg: Text)

shared entity MessageHandler follows MessageProcessor:
    message_count: Integer

public routine MessageHandler.__create__():
    me.message_count = 0

public routine MessageHandler.process_message(msg: Text):
    me.message_count += 1
    show(f"Processing message {me.message_count}: {msg}")

# Automatic message passing via actor model
let handler = MessageHandler()
handler.process_message("Hello")  # Sends message to actor
handler.process_message("World")  # Queued message
```

## Advanced: Protocol Composition

Combine multiple protocols for rich interfaces:

```suflae
protocol Identifiable:
    routine id() -> Integer

protocol Timestamped:
    routine created_at() -> DateTime
    routine updated_at() -> DateTime

protocol Taggable:
    routine tags() -> List<Text>

# Compose multiple protocols
entity BlogPost follows Identifiable, Timestamped, Taggable, Serializable:
    var post_id: Integer
    var title: Text
    var content: Text
    var created: DateTime
    var updated: DateTime
    var tag_list: List<Text>

routine BlogPost.id() -> Integer:
    return me.post_id

routine BlogPost.created_at() -> DateTime:
    return me.created

routine BlogPost.updated_at() -> DateTime:
    return me.updated

routine BlogPost.tags() -> List<Text>:
    return me.tag_list

# ... Serializable implementation
```

## Actor Model Integration

Protocols work seamlessly with Suflae's automatic message passing:

```suflae
protocol TaskQueue:
    routine enqueue(task: Task)
    routine dequeue() -> Task?
    routine size() -> Integer

shared entity WorkQueue follows TaskQueue:
    private tasks: List<Task>

public routine WorkQueue.__create__():
    me.tasks = List<Task>()

public routine WorkQueue.enqueue(task: Task):
    me.tasks.append(task)

public routine WorkQueue.dequeue() -> Task?:
    unless me.tasks.length() > 0:
        absent
    return me.tasks.pop(0)

public routine WorkQueue.size() -> Integer:
    return me.tasks.length()

# Usage - automatic message passing
let queue = WorkQueue()
queue.enqueue(task1)  # Message sent
queue.enqueue(task2)  # Message sent
let next_task = queue.dequeue()  # Blocking call, waits for response
```

## See Also

- [Suflae Generics](Generics.md) - Generic types and constraints
- [Suflae Error Handling](Suflae-Error-Handling.md) - `Crashable` protocol and `Result<T>`
- [Suflae Concurrency Model](Suflae-Concurrency-Model.md) - Actor model and message passing
- [Suflae Data Types](Suflae-Data-Types.md) - Overview of the type system
- [Suflae Records](Suflae-Records.md) - Value types
- [Suflae Entities](Suflae-Entities.md) - Reference types
