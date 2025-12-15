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

### Tagged Union of Concrete Types

A `variant` is a tagged union where the compiler enforces that you handle all possible forms. Each case can hold:
- **Records** (value types)
- **Residents** (fixed-size reference types)
- **Entities** (dynamic reference types)
- **None** (no data)

**Restrictions:**
- **Cannot hold variants** - Nesting variants would create confusing syntax
- **Cannot hold tokens** - Hijacked, Viewed, Seized, Inspected are temporary and unsuitable for storage

```razorforge
# ✅ Valid - records, residents, entities, None
variant Message {
    Text(content: Text)              # Entity - OK
    Image(data: ImageData)           # Resident - OK
    Location(coords: Point)          # Record - OK
    Empty(None)                      # No data - OK
}

# ❌ Invalid - cannot hold variants
variant Nested {
    Option(value: Maybe<s32>)        # ERROR: Cannot hold variant
    Result(value: Result<Text>)      # ERROR: Cannot hold variant
}

# ❌ Invalid - cannot hold tokens
variant BadState {
    Processing(data: Hijacked<List>) # ERROR: Cannot hold token
    Reading(view: Viewed<Buffer>)    # ERROR: Cannot hold token
}
```

## Key Rules

* A tagged union - can be one of several different forms
* Each case can hold records, residents, entities, or None
* **Cannot hold variants** - no nested variants (for syntax clarity)
* **Cannot hold tokens** - no Hijacked/Viewed/Seized/Inspected tokens
* The compiler enforces exhaustive pattern matching
* Fixed size (tag + max size of any case)
* Cases with entity/resident types store references (pointer-sized)

## Available Methods and Operators

| Method / Operator  | Type            | Description                                                                                                                                                                              |
|--------------------|-----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `==`, `!=`         | Operator        | Checks if two variants are the same case and their data payloads are equal by value.                                                                                                     |
| `is`, `isnot`      | Operator        | Type check - verifies if a value is of a specific variant type.                                                                                                                          |
| `to_text()`        | Instance Method | Returns a string showing both the case and its payload data (e.g., `"DATA_RECEIVED(payload: [...])"`).                                                                                   |
| `to_debug()`       | Instance Method | Returns a debug string showing both the case and its payload data (e.g., `"DATA_RECEIVED(payload: [...])"`).                                                                             |
| `hash()`           | Instance Method | Provides a hash value if all contained records are hashable, making the variant usable as a dictionary key.                                                                              |
| `is_<case>()`      | Instance Method | A boolean convenience method for each case. For a `NetworkEvent` with a `CONNECT` case, you would get `my_event.is_connect()`.                                                           |
| `try_get_<case>()` | Instance Method | A safe way to get the payload. For a `DATA_RECEIVED(payload)` case, `my_event.try_get_data_received()` would return the payload record if the case matches, otherwise it returns `None`. |

## Example Usage

```razorforge
variant NetworkEvent {
    CONNECT(None)
    DISCONNECT(None)
    DATA_RECEIVED(payload: ValueText<letter8, 1024>)
}

let event = NetworkEvent.DATA_RECEIVED(some_payload)

# Using instance methods
show(event.to_text())   # Output: "NetworkEvent.DATA_RECEIVED(payload: [...])"
show(event.to_debug())  # Output: "NetworkEvent.DATA_RECEIVED(payload: [...])"
show(event.hash())      # Output: (some hash value)

# Using convenience methods
show(event.is_connect())        # Output: false
show(event.is_data_received())  # Output: true

# Safe payload extraction
let maybe_payload = event.try_get_data_received()
when maybe_payload {
    is None => show("Not a DATA_RECEIVED event")
    else payload => process_data(payload)
}

# Equality checks
let event2 = NetworkEvent.DATA_RECEIVED(some_payload)
show(event == event2)  # Output: true (same case and equal payload)

let event3 = NetworkEvent.CONNECT(None)
show(event == event3)  # Output: false (different cases)
```

## Complete Example: State Machine

```razorforge
record Position {
    x: s32
    y: s32
}

record PlayerStats {
    health: s32
    score: s32
}

variant GameState {
    MENU(None)
    PLAYING(stats: PlayerStats, position: Position)
    PAUSED(stats: PlayerStats, position: Position)
    GAME_OVER(final_score: s32)
}

routine update_game(state: GameState) -> GameState {
    when state {
        is MENU => {
            # Start new game
            return PLAYING(
                stats: PlayerStats(health: 100, score: 0),
                position: Position(x: 0, y: 0)
            )
        },
        is PLAYING (stats, pos) => {
            # Update game logic
            var new_stats = stats
            new_stats.score += 10
            return PLAYING(stats: new_stats, position: pos)
        },
        is PAUSED (stats, pos) => {
            # Resume game
            return PLAYING(stats: stats, position: pos)
        },
        is GAME_OVER => {
            # Return to menu
            return MENU
        }
    }
}

routine start() {
    var game = GameState.MENU(None)

    # Start game
    game = update_game(game)
    show(game.to_debug())
    # Output: "PLAYING(stats: PlayerStats(health: 100, score: 0), position: Position(x: 0, y: 0))"

    # Update game (increment score)
    game = update_game(game)

    # Check state
    if game.is_playing() {
        let maybe_data = game.try_get_playing()
        when maybe_data {
            is None => pass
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
    SUCCESS(data: FileData)
    NOT_FOUND(None)
    PERMISSION_DENIED(None)
    ERROR(details: ErrorDetails)
}

routine handle_file_result(result: FileResult) {
    when result {
        is SUCCESS data => show(f"Content: {data.content}")
        is NOT_FOUND => show("File not found")
        is PERMISSION_DENIED => show("Permission denied")
        is ERROR details => show(f"Error: {details.reason}")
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
    SMALL(small: Small)      # 1 byte
    LARGE(large: Large)      # 1024 bytes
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
