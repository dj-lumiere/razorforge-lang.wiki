# Choices in RazorForge

## Overview

A `choice` in RazorForge represents a value that can be one of a small, fixed set of simple, stateless **options**.

## The "Why" of Choices

Use a `choice` when you need:

- A value that can be one of a few discrete states
- Type-safe enumeration of options
- Compile-time validation of valid states
- Clear, self-documenting code

## The Switch Analogy

Think of a `choice` as a **light switch**:

- It can only be in one of a few defined positions
- The position is always clear and unambiguous
- You can't have invalid states
- Simple and predictable

## Core Semantics

### Simple Enumeration

A `choice` is a simple enumeration of named states:

```razorforge
choice FileAccess {
    READ
    WRITE
    READ_WRITE
}

let mode = FileAccess.READ
```

### Explicit Value Assignment

Choices can have explicit integer values assigned to each case. This is useful when you need specific numeric codes (
like HTTP status codes, error codes, etc.):

```razorforge
choice HttpStatus {
    OK: 200
    CREATED: 201
    BAD_REQUEST: 400
    NOT_FOUND: 404
    SERVER_ERROR: 500
}

let status = HttpStatus.OK
show(status.to_integer())  # Output: 200
```

**Rules for explicit values (all-or-nothing):**

- Values use colon syntax: `CASE_NAME: value`
- If no values are specified, the choice uses zero-based auto-increment (0, 1, 2, ...)
- **All-or-nothing:** Either ALL cases have explicit values, or NONE do (no mixing)
- Explicit values are accessible via the `.S32()` method

```razorforge
# ✅ Valid: No explicit values (auto-increment: 0, 1, 2, 3)
choice FileAccess {
    READ
    WRITE
    EXECUTE
    READ_WRITE
}

# ✅ Valid: All explicit values
choice HttpStatus {
    OK: 200
    CREATED: 201
    NOT_FOUND: 404
    SERVER_ERROR: 500
}

# ❌ Invalid: Mixed explicit and implicit values
choice ErrorCode {
    SUCCESS: 0
    WARNING         # ERROR: Must provide value for all cases
    ERROR: 100
}
```

## Key Rules

* A simple enumeration of named states.
* Compile-time type safety.
* Perfect for pattern matching with `when` expressions.

## User-Defined Methods on Choices

**Choices CAN have methods!** You can add custom behavior to choice types using extension methods:

```razorforge
choice Direction {
    NORTH
    SOUTH
    EAST
    WEST
}

# Add user-defined methods
routine Direction.opposite(me: Direction) -> Direction {
    return when me {
        is NORTH => SOUTH
        is SOUTH => NORTH
        is EAST => WEST
        is WEST => EAST
    }
}

routine Direction.turn_right(me: Direction) -> Direction {
    return when me {
        is NORTH => EAST
        is EAST => SOUTH
        is SOUTH => WEST
        is WEST => NORTH
    }
}

# Usage:
let dir = Direction.NORTH
let opposite = dir.opposite()      # SOUTH
let right = dir.turn_right()       # EAST
```

**Why this works:**

- ✅ Choices have a **stable structure** (fixed set of cases, no payloads)
- ✅ Methods can safely switch on `me` to provide functionality
- ✅ Like Java enums - very useful pattern

**Why variants CANNOT have methods:**

- ❌ Variants are **local-only boxes** for immediate unpacking
- ❌ Variant structure is **unstable** (different payloads per case)
- ❌ The **payload** has the methods you need, not the variant
- ✅ Variants force pattern matching (good practice!)

## Compiler-Generated Methods and Operators

All choices automatically get these built-in methods:

| Method Signature                                   | Type     | Description                                                                                 |
|----------------------------------------------------|----------|---------------------------------------------------------------------------------------------|
| `ChoiceType.__eq__(you: Me)`                       | Operator | Equality operator `==` - compares two choice values                                         |
| `ChoiceType.__ne__(you: Me)`                       | Operator | Inequality operator `!=` - checks if two choice values differ                               |
| `is`, `isnot`                                      | Operator | Type check - verifies if a value is of a specific choice type                               |
| `to_text(me: ChoiceType) -> Text`                  | Instance | Returns the name of the case as a string (e.g., `"READ"`)                                   |
| `ChoiceType.hash() -> S64`                         | Instance | Provides a hash value, making choice usable as a dictionary key                             |
| `ChoiceType.S32() -> S32`                          | Instance | Returns the integer value (explicit or auto-increment)                                      |
| `ChoiceType.__create__!(from: Text) -> ChoiceType` | Instance | Parses a string into a choice case (e.g., `"READ" -> FileAccess.READ`). Crashes if invalid. |
| `all_cases() -> List<ChoiceType>`                  | Common   | Returns a list of all possible cases, allowing iteration                                    |

**Note:**

- Operator overloads use `__eq__`, `__ne__` syntax
- `__create__` replaces the older `from_text()` pattern
- All instance methods receive `me` as the first parameter
- Common methods are called on the type itself (e.g., `FileAccess.__create__("READ")` or `FileAccess.all_cases()`)

## Example Usage

```razorforge
choice FileAccess {
    READ
    WRITE
    READ_WRITE
}

let mode = FileAccess.WRITE

# Using instance methods
show(mode.to_text())      # Output: "WRITE"
show(mode.S32())          # Output: 1
show(mode.hash())         # Output: (some hash value)

# Using common methods
let parsed = try_FileAccess("READ")
when parsed {
    is None => show("Invalid")
    else access => show(access)  # Output: FileAccess.READ
}

# Iterating all cases
for access_mode in FileAccess.all_cases() {
    show(access_mode.to_text())
}
# Output: "READ", "WRITE", "READ_WRITE"

# Equality checks
show(mode == WRITE)      # Output: true
show(mode != READ)       # Output: true
```

## Complete Example: File System Operations

```razorforge
choice FileAccess {
    READ
    WRITE
    READ_WRITE
}

choice FileStatus {
    OPEN
    CLOSED
    ERROR
}

entity File {
    var path: Text
    var access: FileAccess
    var status: FileStatus
}

routine File.can_read() -> Bool {
    when me.access {
        is READ => return me.status == OPEN
        is READ_WRITE => return me.status == OPEN
        is WRITE => return false
    }
}

routine File.can_write() -> Bool {
    when me.access {
        is WRITE => return me.status == OPEN
        is READ_WRITE => return me.status == OPEN
        is READ => return false
    }
}

routine start() {
    let file = File(
        path: "/tmp/data.txt",
        access: READ_WRITE,
        status: OPEN
    )

    show(file.can_read())   # Output: true
    show(file.can_write())  # Output: true

    # Choices as dictionary keys
    let access_descriptions: Dict<FileAccess, ValueText<64>> = {}
    access_descriptions[READ] = "Read only"
    access_descriptions[WRITE] = "Write only"
    access_descriptions[READ_WRITE] = "Read and write"

    show(access_descriptions[file.access])  # Output: "Read and write"
}
```

## Pattern Matching with Choices

Choices work seamlessly with `when` expressions for exhaustive pattern matching:

```razorforge
choice NetworkState {
    CONNECTING
    CONNECTED
    DISCONNECTED
    ERROR
}

routine NetworkState.handle_network_state() {
    when me {
        is CONNECTING => show("Connecting...")
        is CONNECTED => show("Connected!")
        is DISCONNECTED => show("Disconnected")
        is ERROR => show("Network error occurred")
    }
    # Compiler ensures all cases are handled
}
```

## Parsing from Strings

The `__create__` common method allows parsing strings into choices:

```razorforge
choice LogLevel {
    DEBUG
    INFO
    WARNING
    ERROR
}

routine parse_log_level(input: Text) -> LogLevel {
    let maybe_level = try_LogLevel(input)
    when maybe_level {
        is None => return INFO  # Default
        else level => return level
    }
}

routine start() {
    show(parse_log_level("ERROR"))    # Output: LogLevel.ERROR
    show(parse_log_level("INVALID"))  # Output: LogLevel.INFO (default)
}
```

## Iterating All Cases

Use `all_cases` to iterate through all possible values:

```razorforge
choice Priority {
    LOW
    MEDIUM
    HIGH
    CRITICAL
}

routine print_all_priorities() {
    show("Available priorities:")
    for priority in Priority.all_cases {
        show(f"  {priority.S32()}: {priority.to_text()}")
    }
}

# Output:
# Available priorities:
#   0: LOW
#   1: MEDIUM
#   2: HIGH
#   3: CRITICAL
```

## Additional Examples

### Choice Methods for State Management

```razorforge
choice LogLevel {
    DEBUG
    INFO
    WARN
    ERROR
}

# User-defined methods
routine LogLevel.should_log(me: LogLevel, threshold: LogLevel) -> Bool {
    return me.S32() >= threshold.S32()
}

routine LogLevel.color_code(me: LogLevel) -> Text {
    return when me {
        is DEBUG => "gray"
        is INFO => "blue"
        is WARN => "yellow"
        is ERROR => "red"
    }
}

# Usage
let current_level = LogLevel.WARN
let threshold = LogLevel.INFO

if current_level.should_log(threshold) {
    show(f"[{current_level.to_text()}] Message")  # Colored based on level
}
```

### Choice Operators

```razorforge
choice HttpStatus {
    OK
    NOT_FOUND
    SERVER_ERROR
}

# User-defined comparison methods
routine HttpStatus.is_success(me: HttpStatus) -> Bool {
    return me == OK
}

routine HttpStatus.is_error(me: HttpStatus) -> Bool {
    return me != OK
}

routine HttpStatus.to_code(me: HttpStatus) -> S32 {
    return when me {
        is OK => 200
        is NOT_FOUND => 404
        is SERVER_ERROR => 500
    }
}

# Usage
let status = HttpStatus.NOT_FOUND
if status.is_error() {
    show(f"HTTP {status.to_code()}: {status.to_text()}")
}
```

## Limitations

### No Arithmetic Operations

Choice values do **not** support arithmetic operations. You cannot add, subtract, multiply, or perform any math on
choice values:

```razorforge
choice HttpStatus {
    OK: 200
    NOT_FOUND: 404
}

let status = HttpStatus.OK

# ❌ These are INVALID:
# let x = status + 1
# let y = status * 2
# let z = OK + NOT_FOUND

# ✅ Valid operations:
let code = status.S32()      # Get the underlying integer value
let equal = status == OK     # Equality comparison
let different = status != OK # Inequality comparison
```

**Why no arithmetic?**

- Choices are **semantic identifiers**, not numbers
- Adding `OK + NOT_FOUND` has no meaningful interpretation
- If you need arithmetic, extract the `.S32()` value first
- This prevents accidental misuse and maintains type safety

### No Custom Operator Overloading

Choices only support the compiler-generated operators (`==`, `!=`, `is`, `isnot`). You **cannot** define custom operator
overloads on choice types:

```razorforge
# ❌ INVALID - Cannot overload operators on choices
routine HttpStatus.__add__(you: Me) -> HttpStatus { ... }
routine HttpStatus.__lt__(you: Me) -> Bool { ... }
routine HttpStatus.__cmp__(you: Me) -> ComparisonSign { ... }

# ✅ Valid - Use regular methods instead
routine HttpStatus.is_error(me: HttpStatus) -> Bool {
    return me.S32() >= 400
}
```

**Why no operator overloading?**

- Choices are simple enumerated values, not algebraic types
- The built-in `==`/`!=` operators are sufficient for all comparison needs
- Custom operators would confuse the purpose of choices
- Use methods for any additional behavior

## See Also

- [RazorForge Variants](RazorForge-Variants.md)—Tagged unions with data payloads (NO methods allowed!)
- [RazorForge Records](RazorForge-Records.md)—Value types with custom data
- [RazorForge Data Types](RazorForge-Data-Types.md)—Overview of the type system
- [RazorForge Operator Overloading](RazorForge-Operator-Overloading.md)—How `__eq__`, `__ne__` work
