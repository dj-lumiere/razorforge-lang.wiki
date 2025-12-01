# Variants in RazorForge

## Overview

A `variant` in RazorForge represents a value that can take one of several different **structures** or **forms**, where
each form can carry a different data payload.

## The "Why" of Variants

Use a `variant` when you need:

- A type that can be one of several different forms
- Each form carries different data
- Type-safe tagged unions
- Exhaustive pattern matching on structure

## The Shape-Shifter Analogy

Think of a `variant` as a **shape-shifter**:

- It can take different forms
- Each form has its own structure and data
- The compiler ensures you handle all possible forms
- Type-safe and memory-efficient

## Core Semantics

### Tagged Union of Records

A `variant` is a tagged union where the compiler enforces that you handle all possible forms. **All branches must
contain `record`s only** - entities are not allowed.

```razorforge
variant NetworkEvent {
    CONNECT(None),
    DISCONNECT(None),
    DATA_RECEIVED(payload: ValueText<letter8, 1024>)
}

let event = NetworkEvent.DATA_RECEIVED(...)
```

## Key Rules

* A tagged union - can be one of several different structures.
* **All variant members must be `record`s** - otherwise compile error.
* The compiler enforces exhaustive pattern matching.
* Fixed size (determined by the largest variant branch).

## Available Methods and Operators

| Method / Operator  | Type              | Description                                                                                                                                                                              |
|--------------------|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `==`, `!=`         | Operator          | Checks if two variants are the same case and their data payloads are equal by value.                                                                                                     |
| `is`, `isnot`      | Operator          | Type check - verifies if a value is of a specific variant type.                                                                                                                          |
| `to_debug()`       | Instance Method   | Returns a debug string showing both the case and its payload data (e.g., `"DATA_RECEIVED(payload: [...])"`).                                                                             |
| `hash()`           | Instance Method   | Provides a hash value if all contained records are hashable, making the variant usable as a dictionary key.                                                                              |
| `is_<case>()`      | Instance Method   | A boolean convenience method for each case. For a `NetworkEvent` with a `CONNECT` case, you would get `my_event.is_connect()`.                                                           |
| `try_get_<case>()` | Instance Method   | A safe way to get the payload. For a `DATA_RECEIVED(payload)` case, `my_event.try_get_data_received()` would return the payload record if the case matches, otherwise it returns `None`. |

## Example Usage

```razorforge
variant NetworkEvent {
    CONNECT(None),
    DISCONNECT(None),
    DATA_RECEIVED(payload: ValueText<letter8, 1024>)
}

let event = NetworkEvent.DATA_RECEIVED(some_payload)

# Using instance methods
show(event.to_debug())  # Output: "DATA_RECEIVED(payload: [...])"
show(event.hash())      # Output: (some hash value)

# Using convenience methods
show(event.is_connect())        # Output: false
show(event.is_data_received())  # Output: true

# Safe payload extraction
let maybe_payload = event.try_get_data_received()
when maybe_payload {
    None => show("Not a DATA_RECEIVED event")
    payload => process_data(payload)
}

# Equality checks
let event2 = NetworkEvent.DATA_RECEIVED(some_payload)
show(event == event2)  # Output: true (same case and equal payload)

let event3 = NetworkEvent.CONNECT(None)
show(event == event3)  # Output: false (different cases)
```

## Complete Example: Result Type

```razorforge
record ErrorInfo {
    code: s32,
    message: Text
}

variant Result<T> {
    OK(value: T),
    ERROR(error: ErrorInfo)
}

routine divide(a: f32, b: f32) -> Result<f32> {
    if b == 0.0 {
        return Result.ERROR(ErrorInfo(
            code: 1,
            message: "Division by zero"
        ))
    }
    return Result.OK(a / b)
}

routine main() {
    let result1 = check_divide(10.0, 2.0)
    let result2 = check_divide(10.0, 0.0)

    # Pattern matching with when
    when result1 {
        is Crashable err => show(f"Error {err.code}: {err.message}")
        else value => show(f"Result: {value}")
    }
    # Output: "Result: 5.0"

    when result2 {
        is Crashable err => show(f"Error {err.code}: {err.message}")
        else value => show(f"Result: {value}"),
    }
    # Output: "Error 1: Division by zero"

    # Using convenience methods
    if result1 is s32 value {
        show(f"Success: {value}")
    }
}
```

## Complete Example: State Machine

```razorforge
record Position {
    x: s32,
    y: s32
}

record PlayerStats {
    health: s32,
    score: s32
}

variant GameState {
    MENU(None),
    PLAYING(stats: PlayerStats, position: Position),
    PAUSED(stats: PlayerStats, position: Position),
    GAME_OVER(final_score: s32)
}

routine update_game(state: GameState) -> GameState {
    when state {
        is GameState.MENU(_) => {
            # Start new game
            return GameState.PLAYING(
                stats: PlayerStats(health: 100, score: 0),
                position: Position(x: 0, y: 0)
            )
        },
        is GameState.PLAYING(stats, pos) => {
            # Update game logic
            var new_stats = stats
            new_stats.score += 10
            return GameState.PLAYING(stats: new_stats, position: pos)
        },
        is GameState.PAUSED(stats, pos) => {
            # Resume game
            return GameState.PLAYING(stats: stats, position: pos)
        },
        is GameState.GAME_OVER(_) => {
            # Return to menu
            return GameState.MENU(None)
        }
    }
}

routine main() {
    var game = GameState.MENU(None)

    # Start game
    game = update_game(game)
    show(game.to_debug())
    # Output: "PLAYING(stats: PlayerStats { health: 100, score: 0 }, position: Position { x: 0, y: 0 })"

    # Update game (increment score)
    game = update_game(game)

    # Check state
    if game.is_playing() {
        let maybe_data = game.try_get_playing()
        when maybe_data {
            is None => {}
            else data => show(f"Score: {data.stats.score}")
        }
    }
    # Output: "Score: 10"
}
```

## Pattern Matching

Variants are designed for exhaustive pattern matching:

```razorforge
record FileData {
    content: Text
}

record ErrorDetails {
    reason: Text
}

variant FileResult {
    SUCCESS(data: FileData),
    NOT_FOUND(None),
    PERMISSION_DENIED(None),
    ERROR(details: ErrorDetails)
}

routine handle_file_result(result: FileResult) {
    when result {
        is FileResult.SUCCESS(data) => show(f"Content: {data.content}")
        is FileResult.NOT_FOUND(_) => show("File not found")
        is FileResult.PERMISSION_DENIED(_) => show("Permission denied")
        is FileResult.ERROR(details) => show(f"Error: {details.reason}")
    }
    # Compiler ensures all cases are handled
}
```

## Memory Layout

Variants have **fixed size** determined by the largest branch:

```razorforge
record Small {
    value: u8
}

record Large {
    data: ValueList<u8, 1024>
}

variant Data {
    SMALL(small: Small),      # 1 byte
    LARGE(large: Large)       # 1024 bytes
}

let small = Data.SMALL(Small(value: 42))
let large = Data.LARGE(Large(data: ...))

# Both allocations use the same size (1024 bytes + tag)
show(small.memory_size())  # Output: 1025 (tag + largest variant)
show(large.memory_size())  # Output: 1025 (tag + largest variant)
```

## See Also

- [RazorForge Choices](RazorForge-Choices.md) - Simple enumerations without data
- [RazorForge Records](RazorForge-Records.md) - Value types (used in variant branches)
- [RazorForge Data Types](RazorForge-Data-Types.md) - Overview of the type system
