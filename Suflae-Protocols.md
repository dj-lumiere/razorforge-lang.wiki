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

    common routine parse(input: Text) -> Result<Point>:
        # Parse "x,y" format
        let parts = input.split(",")
        unless parts.length() == 2:
            return Error("Invalid format")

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
    routine collides_with(other: me) -> Boolean
    routine bounds() -> Rectangle

protocol Updateable:
    routine update(delta_time: Decimal) -> None

entity Sprite follows Drawable, Collidable, Updateable:
    position: Point
    texture: Texture
    size: Point

    routine draw() -> None:
        # Render sprite
        pass

    routine collides_with(other: Sprite) -> Boolean:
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
protocol Crashable:
    routine crash_message() -> Text

record ValidationError follows Crashable:
    field_name: Text
    reason: Text

    routine crash_message() -> Text:
        return f"Validation failed for {me.field_name}: {me.reason}"

routine validate_email(email: Text) -> Result<Text>:
    unless email.contains("@"):
        return Error(ValidationError(
            field_name: "email",
            reason: "Missing @ symbol"
        ))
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
        return f"User {{ id: {me.id}, name: \"{me.name}\", email: \"{me.email}\" }}"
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
        return f"Article {{ title: \"{me.title}\", content_length: {me.content.length()} }}"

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

    common routine check_deserialize(data: Text) -> Result<Config>:
        # Parse JSON-like format
        let parts = data.split(",")
        unless parts.length() == 2:
            return Error("Invalid config format")

        let host = parts[0]
        let port = parts[1].Integer()?

        return Config(host: host, port: port)

    routine check_serialize() -> Result<Text>:
        return f"{me.host},{me.port}"

# Usage with error propagation
routine load_config(path: Text) -> Result<Config>:
    let data = check_read_file(path)?
    let config = Config.check_deserialize(data)?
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

    routine scale(factor: Decimal) -> Point:
        return Point(x: me.x * factor, y: me.y * factor)
```

### Protocols on Entities

```suflae
protocol Saveable:
    routine check_save() -> Result<None>
    routine check_load() -> Result<None>

entity Document follows Saveable:
    path: Text
    content: Text

    routine check_save() -> Result<None>:
        check_write_file(me.path, me.content)?
        absent

    routine check_load() -> Result<None>:
        let content = check_read_file(me.path)?
        me.content = content
        absent
```

### Protocols on Shared Entities (Actor Model)

```suflae
protocol MessageProcessor:
    routine process_message(msg: Text) -> None

shared entity MessageHandler follows MessageProcessor:
    message_count: Integer

    public routine __create__():
        me.message_count = 0

    public routine process_message(msg: Text) -> None:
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
    post_id: Integer
    title: Text
    content: Text
    created: DateTime
    updated: DateTime
    tag_list: List<Text>

    routine id() -> Integer:
        return me.post_id

    routine created_at() -> DateTime:
        return me.created

    routine updated_at() -> DateTime:
        return me.updated

    routine tags() -> List<Text>:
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

    public routine __create__():
        me.tasks = List<Task>()

    public routine enqueue(task: Task) -> None:
        me.tasks.append(task)

    public routine dequeue() -> Task?:
        unless me.tasks.length() > 0:
            absent
        return me.tasks.pop(0)

    public routine size() -> Integer:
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
