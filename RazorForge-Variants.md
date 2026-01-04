# Variants in RazorForge

## Overview

A `variant` is a **random box** - you open it immediately to see what's inside, extract the contents, and move on.
Simple.

It represents a value that can be one of several different forms, each carrying different data. You create it, pattern
match it, extract what you need, and that's it.

## The "Random Box" Metaphor

A `variant` is like receiving a random box at your door:

- You don't know what's inside until you open it
- You open it right away - obviously you don't store unopened boxes
- You take out the contents - the actual thing you care about
- The box itself? Gone. You just needed what was inside.

This is just how variants work - they're temporary containers for unpacking multi-shaped data.

## How Variants Work (Both RazorForge and Suflae)

Variants are **local-only unpacking tools**:

### 1. **Create Locally**

```razorforge
routine process() {
    let box = get_random_box()  # ✅ Local variable
    # Open it right away...
}
```

### 2. **Open Immediately**

```razorforge
let box = get_random_box()

# Open it right away
when box {
    is OPTION1 data => use(data)
    is OPTION2 value => process(value)
}
# Box is gone, you have the real data now
```

### 3. **Return to Consumer (Producer-Consumer)**

```razorforge
# ✅ Natural producer-consumer flow
routine parse(input: Text) -> ParseResult {
    # ... logic ...
    return ParseResult.SUCCESS(data)  # Return variant
}

routine process() {
    let result = parse("data")  # Receive variant locally

    # MUST unpack immediately
    when result {
        is SUCCESS data => use(data)
        is ERROR msg => log(msg)
    }
}
```

### 4. **Don't Store, Pass as Parameter, Copy, or Reassign**

```razorforge
# These don't make sense - why would you?

# ❌ Store unopened boxes? No.
entity Container {
    var box: RandomBox  # Compile error
}

# ❌ Pass as parameter? No, return it instead.
routine forward(box: RandomBox) {  # Compile error
    # ...
}

# ❌ Copy unopened boxes? No.
let box2 = box1  # Compile error

# ❌ Replace unopened boxes? No, open them.
box = another_box()  # Compile error
```

### The Point

Variants exist for one thing: **unpacking multi-shaped data on the spot**.

Need to store data? Use an entity or record.
Need to pass data between functions? Return it, then unpack.
Need to share data? Use handles (`Shared<T>`, `Shared<T, Policy>`).

Variants aren't containers. They're **unpacking tools**.

## The "Why" of Variants

Use a `variant` ONLY when:

- You need to immediately unpack data that can be one of several forms
- The unpacking happens at the variant's creation site
- You won't store, pass, or reuse the variant itself

## Core Semantics

### Tagged Union of Storable Types

Each case can hold any **storable type**:

- **Records** (value types)
- **Residents** (fixed-size reference types)
- **Entities** (owned dynamic reference types)
- **Handles** (`Shared<T>`, `Shared<T, Policy>`, `Tracked<T>`, `Tracked<T, P>`, `Snatched<T>`)
- **Nothing**

**Restrictions:**

- **Cannot hold variants** - Nesting variants would create confusing syntax
- **Cannot hold tokens** - `Hijacked<T>`, `Viewed<T>`, `Seized<T>`, `Inspected<T>` are temporary access only

```razorforge
# ✅ Valid - records, residents, entities, handles, no data
variant Message {
    TEXT: Text                             # Entity - OK
    IMAGE: ImageData                       # Resident - OK
    LOCATION: Point                        # Record - OK
    SHARED_BUFFER: Shared<Buffer>          # Handle (RC) - OK
    THREAD_SAFE: Shared<Data, Mutex>       # Handle (ARC) - OK
    WEAK_REF: Tracked<Node>                # Handle (Single thread Weak) - OK
    THREAD_WEAK_REF: Tracked<Node, Mutex>  # Handle (Multi thread Weak) - OK
    EMPTY                                  # No data - OK
}

# ❌ Invalid - cannot hold variants (no nesting)
variant Nested {
    OPTION: Maybe<S32>        # ERROR: Cannot hold variant
    RESULT: Result<Text>      # ERROR: Cannot hold variant
}

# ❌ Invalid - cannot hold tokens (temporary access only)
variant BadState {
    PROCESSING: Hijacked<List> # ERROR: Cannot hold token
    READING: Viewed<Buffer>    # ERROR: Cannot hold token
    LOCKED: Seized<Data>       # ERROR: Cannot hold token
}
```

## Usage Pattern: Immediate Dismantling

The ONLY valid pattern for variants is immediate pattern matching:

```razorforge
variant NetworkEvent {
    CONNECT
    DISCONNECT
    DATA_RECEIVED: ValueBytes<1024>
}

routine handle_network() {
    # Create variant
    let event = NetworkEvent.DATA_RECEIVED(some_payload)

    # IMMEDIATELY dismantle with pattern matching
    when event {
        is CONNECT => {
            show("Connected")
        }
        is DISCONNECT => {
            show("Disconnected")
        }
        is DATA_RECEIVED payload => {
            # Extract the data and work with it
            process_data(payload)  # payload is ValueText, not a variant
        }
    }

    # event is gone - variant has been dismantled
}
```

## Invalid Patterns

All of these are compile errors:

```razorforge
variant Box {
    OPTION1: Text
    OPTION2: S32
}

# ❌ Cannot store in entity field
entity Container {
    var box: Box  # COMPILE ERROR
}

# ❌ Cannot pass as parameter
routine process(box: Box) {  # COMPILE ERROR
    # ...
}

# ❌ Cannot reassign
routine test() {
    let box = Box.OPTION1("first")
    box = Box.OPTION2(42)  # COMPILE ERROR
}

# ❌ Cannot copy
routine test() {
    let box1 = Box.OPTION1("data")
    let box2 = box1  # COMPILE ERROR
}

# ❌ Cannot store for later use
routine test() {
    let box = Box.OPTION1("data")
    # Do some other work...
    # Try to use box later...
    when box {  # Already too late - should dismantle immediately
        # ...
    }
}
```

## Producer-Consumer Pattern

Variants support natural producer-consumer flow by allowing returns:

```razorforge
variant ParseResult {
    SUCCESS: S32
    ERROR: Text
}

# ✅ Producer: Return variant
routine parse_number(input: Text) -> ParseResult {
    if input.is_empty() {
        return ERROR("Empty input")
    }
    let num = try_parse(input)
    return SUCCESS(num)
}

# ✅ Consumer: Receive and immediately unpack
routine process() {
    let result = parse_number("123")  # Receive variant

    # MUST dismantle immediately
    when result {
        is SUCCESS value => show(f"Got: {value}")
        is ERROR msg => show(f"Error: {msg}")
    }
}
```

**Or extract and return the data instead:**

```razorforge
routine parse!(input: Text) -> S32 {
    let result = parse_number(input)  # Get variant

    # Dismantle and return extracted data
    when result {
        is SUCCESS value => return value
        is ERROR msg => {
            log(msg)
            absent
        }
    }
}
```

## Memory Layout

Variants have **fixed size** determined by the largest branch:

```razorforge
record Small {
    value: U8
}

record Large {
    data: ValueList<U8, 1024>
}

variant Data {
    SMALL: Small           # 1 Byte
    LARGE: Large           # 1024 bytes
    SHARED: Shared<Large>  # Pointer size (8 bytes on 64-bit)
}

let data = Data.LARGE(Large(data: ...))

# All variants use the same size (1024 bytes + tag)
show(data.memory_size())  # Output: 1025 (tag + largest variant)
```

## Pattern Matching

Variants exist solely for exhaustive pattern matching:

```razorforge
record FileData {
    content: ValueText<1024>
}

record ErrorDetails {
    reason: ValueText<256>
}

variant FileResult {
    SUCCESS: FileData
    NOT_FOUND
    PERMISSION_DENIED
    ERROR: ErrorDetails
}

routine handle_file() {
    let result = read_file_internal("data.txt")

    # IMMEDIATELY dismantle with exhaustive matching
    when result {
        is SUCCESS data => {
            show(f"Content: {data.content}")
            store_data(data)  # Store extracted FileData, not variant
        }
        is NOT_FOUND => show("File not found")
        is PERMISSION_DENIED => show("Permission denied")
        is ERROR details => show(f"Error: {details.reason}")
    }
    # Compiler ensures all cases are handled
}
```

## When NOT to Use Variants

**Don't use variants for:**

1. **Data that needs to live beyond immediate scope**
    - Use entity or record instead

2. **Data passed between functions**
    - Extract the payload and pass that instead

3. **Data stored in fields**
    - Use entity or record with optional fields

4. **State machines that evolve over time**
    - Use entity with regular fields that change

5. **Return values from functions**
    - Return the extracted data (entity/record/handle), not the variant

## Alternative: Use Entities for Persistent State

```razorforge
# ❌ Bad: Trying to use variant for persistent state
variant GameState {
    MENU
    PLAYING: S32
    PAUSED: S32
}

# Cannot store, pass, or reuse this!

# ✅ Good: Use entity with state fields
entity GameState {
    var current_mode: GameMode  # choice type
    var score: S32
    var world: Shared<GameWorld>
}

choice GameMode {
    MENU
    PLAYING
    PAUSED
    GAME_OVER
}

routine update_game(state: Shared<GameState>) {
    when s.current_mode {
        is MENU => {
            s.current_mode = PLAYING
            s.score = 0
        }
        is PLAYING => s.score += 10
        else => pass
    }
}
```

## Key Rules Summary

**What variants are:**

* Random boxes - you open them immediately
* Tagged unions - can be one of several forms
* Local variables only
* Unpacking tools, not containers

**What goes inside:**

* Records (value types)
* Residents (fixed-size ref types)
* Entities (owned ref types)
* Handles (`Shared<T>`, `Shared<T, Policy>`, `Tracked<T>`, `Tracked<T, Policy>`, `Snatched<T>`)
* Nothing

**What can't go inside:**

* Other variants (no nesting)
* Tokens (`Hijacked<T>`, `Viewed<T>`, `Seized<T>`, `Inspected<T>`)

**Pattern matching:**

* Exhaustive - compiler ensures all cases handled
* Immediate - dismantle right away

**Memory:**

* Fixed size - tag + max size of any case

## Available Methods and Operators

**Variants have ABSOLUTELY NO methods, only pattern matching operators:**

- ❌ No `==`, `!=` operators
- ❌ No `to_text()`, `to_debug()` methods
- ❌ No `hash()` method
- ❌ No comparison operators
- ❌ No arithmetic operators
- ✅ `is`, `isnot` - Type checking and pattern matching (built-in operators)
- ✅ **Pattern matching with `when` and `if is`**

```razorforge
variant Message {
    TEXT: Text
    NUMBER: S32
}

let msg = Message.TEXT("hello")

# ❌ COMPILE ERROR - No value comparison operators or methods
# if msg == another_msg { }      # ERROR: No == operator
# show(msg.to_text())             # ERROR: No to_text() method
# let h = msg.hash()              # ERROR: No hash() method

# ✅ CORRECT - Use pattern matching with `is` operator
when msg {
    is TEXT content => show(content)
    is NUMBER value => show(f"{value}")
}

# ✅ CORRECT - Type checking with `is`
if msg is TEXT content {
    show(f"Text message: {content}")
}

# ✅ CORRECT - Type checking with `isnot`
if msg isnot NUMBER {
    show("Not a number")
}
```

**Why no methods? And can I add my own methods?**

❌ **NO! Variants CANNOT have user-defined methods OR extension routines** (unlike `choice`).

Variants are **unpacking tools**, not data objects. You're supposed to immediately extract the payload and work with
that. The payload has all the methods you need.

**Choice vs Variant:**

| Type      | Can Have Methods? | Why?                                                             |
|-----------|-------------------|------------------------------------------------------------------|
| `choice`  | ✅ YES             | Stable structure (fixed set of cases, no payloads)               |
| `variant` | ❌ NO              | Unstable structure (different payloads per case, local-only box) |

```razorforge
# ✅ Choice CAN have user-defined methods
choice Direction { NORTH, SOUTH, EAST, WEST }

routine Direction.opposite(me: Direction) -> Direction {
    return when me {
        is NORTH => SOUTH
        is SOUTH => NORTH
        is EAST => WEST
        is WEST => EAST
    }
}
let dir = Direction.NORTH
show(dir.opposite())  # SOUTH - works!

# ❌ Variant CANNOT have user-defined methods
variant Result {
    SUCCESS: Text
    ERROR: Text
}

# This would be a COMPILE ERROR:
# routine Result.is_success(me: Result) -> Bool { ... }  # ERROR!

let result = Result.SUCCESS("done")

# ❌ Wrong approach - trying to use variant as object
# show(result.to_text())  # ERROR: No to_text()

# ✅ Correct approach - extract and use the payload
when result {
    is SUCCESS data => show(data.to_text())  # Text has to_text()
    is ERROR msg => show(msg.to_text())      # Text has to_text()
}
```

## Philosophy

Variants are **unpacking tools**, not data containers.

Other languages let you pass enums/variants around, store them, and reuse them. That's fine for their design, but it
leads to "mystery types" floating through codebases - values that could be one of several things, and you don't know
which until you check.

We keep it simple: variants are random boxes. You open them immediately, extract what's inside, and work with the real
data.

If you need to store something → entity or record
If you need to pass something → entity or record
If you need state that changes → entity with proper fields

Variants? Just for unpacking on the spot.

## See Also

- [RazorForge Mutants](RazorForge-Mutants.md) - Untagged unions for FFI and low-level memory
- [RazorForge Choices](RazorForge-Choices.md) - Simple enumerations without data (can be stored, passed, copied)
- [RazorForge Records](RazorForge-Records.md) - Value types for persistent data
- [RazorForge Entities](RazorForge-Entities.md) - Reference types for persistent state
- [RazorForge Handles vs Tokens](RazorForge-Handles-vs-Tokens.md) - Handle/token distinction
- [RazorForge Memory Model](RazorForge-Memory-Model.md) - Memory management and handles
- [RazorForge Data Types](RazorForge-Data-Types.md) - Overview of the type system
