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
    READ,
    WRITE,
    READ_WRITE
}

let mode = FileAccess.READ
```

## Key Rules

* A simple enumeration of named states.
* Compile-time type safety.
* Perfect for pattern matching with `when` expressions.

## Available Methods and Operators

| Method / Operator | Type            | Description                                                                                                                |
|-------------------|-----------------|----------------------------------------------------------------------------------------------------------------------------|
| `==`, `!=`        | Operator        | Checks for equality between two cases.                                                                                     |
| `is`, `isnot`     | Operator        | Type check - verifies if a value is of a specific choice type.                                                             |
| `to_text()`       | Instance Method | Returns the name of the case as a string (e.g., `"READ"`).                                                                 |
| `hash()`          | Instance Method | Provides a hash value, making choice usable as a dictionary key.                                                           |
| `to_integer()`    | Instance Method | Returns the zero-based integer value of the case (e.g., `READ -> 0`).                                                      |
| `all_cases()`     | Common Method   | Returns a list of all possible cases of the choice, allowing for iteration.                                                |
| `from_text(Text)` | Common Method   | Parses a string into a choice case (e.g., `"READ" -> FileAccess.READ`). Returns `None` if the string doesn't match a case. |

## Example Usage

```razorforge
choice FileAccess {
    READ,
    WRITE,
    READ_WRITE
}

let mode = FileAccess.WRITE

# Using instance methods
show(mode.to_text())      # Output: "WRITE"
show(mode.to_integer())   # Output: 1
show(mode.hash())         # Output: (some hash value)

# Using common methods
let parsed = FileAccess.from_text("READ")
show(parsed)  # Output: FileAccess.READ

# Iterating all cases
for access_mode in FileAccess.all_cases {
    show(access_mode.to_text())
}
# Output: "READ", "WRITE", "READ_WRITE"

# Equality checks
show(mode == FileAccess.WRITE)      # Output: true
show(mode != FileAccess.READ)       # Output: true
```

## Complete Example: File System Operations

```razorforge
choice FileAccess {
    READ,
    WRITE,
    READ_WRITE
}

choice FileStatus {
    OPEN,
    CLOSED,
    ERROR
}

entity File {
    path: Text,
    access: FileAccess,
    status: FileStatus

    routine can_read() -> bool {
        when me.access {
            is FileAccess.READ => return me.status == FileStatus.OPEN,
            is FileAccess.READ_WRITE => return me.status == FileStatus.OPEN,
            is FileAccess.WRITE => return false
        }
    }

    routine can_write() -> bool {
        when me.access {
            is FileAccess.WRITE => return me.status == FileStatus.OPEN,
            is FileAccess.READ_WRITE => return me.status == FileStatus.OPEN,
            is FileAccess.READ => return false
        }
    }
}

routine start() {
    let file = File(
        path: "/tmp/data.txt",
        access: FileAccess.READ_WRITE,
        status: FileStatus.OPEN
    )

    show(file.can_read())   # Output: true
    show(file.can_write())  # Output: true

    # Choices as dictionary keys
    let access_descriptions: Dict<FileAccess, ValueText<letter32, 64>> = {}
    access_descriptions[FileAccess.READ] = ValueText("Read only")
    access_descriptions[FileAccess.WRITE] = ValueText("Write only")
    access_descriptions[FileAccess.READ_WRITE] = ValueText("Read and write")

    show(access_descriptions[file.access])  # Output: "Read and write"
}
```

## Pattern Matching with Choices

Choices work seamlessly with `when` expressions for exhaustive pattern matching:

```razorforge
choice NetworkState {
    CONNECTING,
    CONNECTED,
    DISCONNECTED,
    ERROR
}

routine handle_network_state(state: NetworkState) {
    when state {
        is NetworkState.CONNECTING => show("Connecting..."),
        is NetworkState.CONNECTED => show("Connected!"),
        is NetworkState.DISCONNECTED => show("Disconnected"),
        is NetworkState.ERROR => show("Network error occurred")
    }
    # Compiler ensures all cases are handled
}
```

## Parsing from Strings

The `from_text()` method allows parsing strings into choices:

```razorforge
choice LogLevel {
    DEBUG,
    INFO,
    WARNING,
    ERROR
}

routine parse_log_level(input: Text) -> LogLevel {
    let maybe_level = LogLevel.from_text(input)
    when maybe_level {
        None => return LogLevel.INFO,  # Default
        level => return level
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
    LOW,
    MEDIUM,
    HIGH,
    CRITICAL
}

routine print_all_priorities() {
    show("Available priorities:")
    for priority in Priority.all_cases {
        show(f"  {priority.to_integer()}: {priority.to_text()}")
    }
}

# Output:
#   Available priorities:
#   0: LOW
#   1: MEDIUM
#   2: HIGH
#   3: CRITICAL
```

## See Also

- [RazorForge Variants](RazorForge-Variants.md)—Tagged unions with data payloads
- [RazorForge Records](RazorForge-Records.md)—Value types with custom data
- [RazorForge Data Types](RazorForge-Data-Types.md)—Overview of the type system
