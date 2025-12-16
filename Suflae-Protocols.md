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
    routine draw() -> None
    routine bounds() -> Rectangle

# Implement the protocol
record Circle follows Drawable:
    center: Point
    radius: Decimal

    routine draw() -> None:
        # Drawing implementation
        pass

    routine bounds() -> Rectangle:
        # Calculate bounding box
        pass
```

## Key Rules

* A `protocol` defines method signatures without implementation
* Types implement protocols using the `follows` keyword
* A type can follow multiple protocols: `record Foo follows A, B, C:`
* Protocols can require both instance methods and common methods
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

record Person follows Describable:
    name: Text
    age: Integer

    routine describe() -> Text:
        return f"{me.name} is {me.age} years old"
```

### Common Methods

Static methods associated with the type:

```suflae
protocol Parseable:
    # Common method - no 'me', acts like static method
    common routine parse(input: Text) -> Result<me>

record Point follows Parseable:
    x: Decimal
    y: Decimal

common routine Point.__create__!(input: Text) -> Point:
    # Parse "x,y" format
    let parts = input.split(",")
    unless parts.length() == 2:
        throw ParseError(message: "Invalid format")

    return Point(
        x: parts[0].Decimal()?,
        y: parts[1].Decimal()?
    )
```

## Multiple Protocols

Types can implement multiple protocols:

```suflae
protocol Drawable:
    routine draw() -> None

protocol Collidable:
    routine collides_with(other: me) -> bool
    routine bounds() -> Rectangle

protocol Updateable:
    routine update(delta_time: Decimal) -> None

entity Sprite follows Drawable, Collidable, Updateable:
    var position: Point
    var texture: Texture
    var size: Point

    routine draw() -> None:
        # Render sprite
        pass

    routine collides_with(other: Sprite) -> bool:
        # Collision detection
        pass

    routine bounds() -> Rectangle:
        return Rectangle(me.position, me.size)

    routine update(delta_time: Decimal) -> None:
        # Update logic
        pass
```

## Generic Constraints

Protocols are commonly used to constrain generic type parameters:

```suflae
protocol Comparable:
    routine compare_to(other: me) -> Integer

# Generic function constrained by protocol
routine find_max<T follows Comparable>(items: List<T>) -> T?:
    unless items.length() > 0:
        absent

    var max = items[0]
    for item in items:
        if item.compare_to(max) > 0:
            max = item

    return max

# Usage
record Score follows Comparable:
    value: Integer

    routine compare_to(other: Score) -> Integer:
        return me.value - other.value

let scores = List<Score>()
scores.append(Score(value: 100))
scores.append(Score(value: 200))
let highest = find_max(scores)  # Returns Score(value: 200)
```

## Built-in Protocols

Suflae provides several built-in protocols:

### Hashable

For types that can be hashed (used as dictionary keys):

```suflae
protocol Hashable:
    routine hash() -> Integer

# Records automatically implement Hashable if all fields are hashable
record Point:
    x: Integer
    y: Integer
# Point is automatically Hashable (Integer is hashable)

# Manual implementation
record CustomKey follows Hashable:
    id: Text

    routine hash() -> Integer:
        return me.id.hash()
```

### Comparable

For types that can be ordered:

```suflae
protocol Comparable:
    routine compare_to(other: me) -> Integer
    # Returns: negative if less, 0 if equal, positive if greater

record Version follows Comparable:
    major: Integer
    minor: Integer
    patch: Integer

    routine compare_to(other: Version) -> Integer:
        if me.major != other.major:
            return me.major - other.major
        if me.minor != other.minor:
            return me.minor - other.minor
        return me.patch - other.patch
```

### Crashable

For custom error types (see [Suflae Error Handling](Suflae-Error-Handling.md)):

```suflae
# From stdlib/errors/Crashable.rf
protocol Crashable:
    # Required fields (compiler enforces these exist)
    message_handle: MessageHandle
    stack_trace: StackTrace
    file_id: u32
    routine_id: u32
    line_no: u32
    column_no: u32
    error_code: u32

    # Required routine
    routine crash_message() -> Text

record ValidationError follows Crashable:
    field_name: Text
    reason: Text

    routine crash_message() -> Text:
        return f"Validation failed for {me.field_name}: {me.reason}"

routine validate_email!(email: Text) -> Text:
    unless email.contains("@"):
        throw ValidationError(
            field_name: "email",
            reason: "Missing @ symbol"
        )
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
record User follows Displayable:
    id: Integer
    name: Text
    email: Text

    routine to_text() -> Text:
        return f"{me.name} ({me.email})"

    routine to_debug() -> Text:
        return f"User(id: {me.id}, name: \"{me.name}\", email: \"{me.email}\")"
```

#### Default Field Visibility in to_text() and to_debug()

When types don't provide custom implementations, the compiler generates default `to_text()` and `to_debug()` implementations with **different field visibility**:

| Method | Includes Fields | Purpose |
|--------|-----------------|---------|
| `to_text()` | `public`, `internal`, `family` | User-facing display |
| `to_debug()` | `public`, `internal`, `family`, `private` | Debugging/diagnostics |

**Output Format:** Both use constructor syntax: `TypeName(field: value, ...)`

```suflae
entity Account:
    public var balance: Decimal
    internal var transaction_count: Integer
    family var audit_log_id: Integer
    private var encryption_key: Text

# Default to_text() output:
# Account(balance: 100.50, transaction_count: 42, audit_log_id: 7890)
# (Excludes 'encryption_key' which is private)

# Default to_debug() output:
# Account(balance: 100.50, transaction_count: 42, audit_log_id: 7890, encryption_key: "****")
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

record Article follows DetailedPrintable:
    title: Text
    content: Text

    routine to_text() -> Text:
        return me.title

    routine to_debug() -> Text:
        return f"Article(title: \"{me.title}\", content_length: {me.content.length()})"

    routine to_json() -> Text:
        return f"{{\"title\": \"{me.title}\", \"content\": \"{me.content}\"}}"
```

## Protocols with Error Handling

Protocols integrate seamlessly with `Result<T>` for error handling:

```suflae
protocol Serializable:
    common routine check_deserialize(data: Text) -> Result<me>
    routine check_serialize() -> Result<Text>

record Config follows Serializable:
    host: Text
    port: Integer

common routine Text.deserialize!() -> Config:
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

record Point follows Transformable:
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

routine save():
    write_file(me.path, me.content)

routine load():
    let content = check_read_file(me.path)?
    me.content = content
```

### Protocols on Shared Entities (Actor Model)

```suflae
protocol MessageProcessor:
    routine process_message(msg: Text) -> None

shared entity MessageHandler follows MessageProcessor:
    message_count: Integer

public routine MessageHandler.__create__():
    me.message_count = 0

public routine MessageHandler.process_message(msg: Text) -> None:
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
    routine enqueue(task: Task) -> None
    routine dequeue() -> Task?
    routine size() -> Integer

shared entity WorkQueue follows TaskQueue:
    private tasks: List<Task>

public routine WorkQueue.__create__():
    me.tasks = List<Task>()

public routine WorkQueue.enqueue(task: Task) -> None:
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
