# Residents in RazorForge

## Overview

A `resident` in RazorForge represents **permanent, foundational objects** that serve as a stable cornerstone for your application's architecture. Think global logger, hardware driver interface, or fixed-size collections.

## The "Why" of Residents

Use a `resident` when you need:
- **Permanent, foundational objects** with stable addresses
- Global state that persists throughout the application
- Fixed-size reference types with known memory layout
- Objects that need guaranteed memory location (no moving GC)

## The Foundational Pillar Analogy

Think of a `resident` as a **foundational pillar**:
- It's permanent and doesn't move
- It has a fixed, stable address
- Multiple parts of the system can reference it
- It's built to last for the application's lifetime

## Core Semantics

### Reference Semantics with Fixed Size

A `resident` has **reference semantics** (a stable identity and memory address) but must have a **fixed size** known at compile time.

```razorforge
resident SystemLogger {
    var log_count: s32

    recipe log(message: Text) {
        me.log_count += 1
        # Logging logic here
    }
}

global var logger = SystemLogger(log_count: 0)
```

### Safe Access with SBRM

To safely interact with a global resident, you must acquire a temporary, exclusive handle using **Scope-Bound Resource Management (SBRM)** with the `hijack` block:

```razorforge
recipe do_work() {
    hijack logger as handle {
        handle.log("System event occurred.")
    } # The "lock" is automatically released here
}
```

## Key Rules

* Has **reference semantics**.
* Must have a **fixed size** known at compile time.
* Can only contain `record`s, or other `resident`s. It **cannot** contain `entity`s.
* It is the only reference type that can be a `global`, living in the **`persistent`** memory space.
* Safe access requires a **Scope-Bound Resource Management (SBRM)** block (`hijack`).
* **Memory location is context-dependent**:
    * Global `resident` → `persistent` space (intended primary use case)
    * Local `resident` → `dynamic` space (heap-allocated)
    * `resident` in `entity` → `dynamic` space (inline with entity)

## Available Methods and Operators

| Method / Operator | Type            | Description                                                                                                                            |
|-------------------|-----------------|----------------------------------------------------------------------------------------------------------------------------------------|
| `to_text()`       | Instance Method | Returns a string representation of the resident's state. Essential for displaying the object.                                          |
| `to_debug()`      | Instance Method | Returns a detailed debug string showing the resident's internal state and identity.                                                    |
| `memory_size()`   | Instance Method | Returns the size of the resident in bytes. Must be fixed at compile time.                                                              |
| `id()`            | Instance Method | Returns the resident's unique identity. Essential since residents have stable addresses and identities.                                |
| `==`              | Operator        | Identity equality - compares residents by their identity, not content. Two residents are equal only if they're the same object.        |
| `is`              | Operator        | Type check - verifies if a value is of a specific resident type.                                                                       |
| `===`             | Operator        | Reference equality - checks if two variables point to the exact same resident instance. Functionally equivalent to `==` for residents. |

## Example Usage

```razorforge
resident SystemLogger {
    var log_count: s32

    recipe log(message: Text) {
        me.log_count += 1
        # Logging logic here
    }
}

global var logger = SystemLogger(log_count: 0)

recipe do_work() {
    # To safely interact with a global resident, you must acquire a
    # temporary, exclusive handle. This is a compile-time enforced lock.
    hijack logger as handle {
        handle.log("System event occurred.")

        # Using instance methods
        show(handle.to_text())       # Output: "SystemLogger(id: 54321)"
        show(handle.to_debug())      # Output: (detailed debug representation)
        show(handle.memory_size())   # Output: 4 (size of s32)
        show(handle.id())            # Output: 54321 (unique identifier)
    } # The "lock" is automatically released here.
}

recipe compare_residents() {
    hijack logger as h1 {
        hijack logger as h2 {
            # Both handles point to the same resident
            show(h1 == h2)   # Output: true (same identity)
            show(h1 === h2)  # Output: true (same instance)

            # Type checking
            show(h1 is SystemLogger)  # Output: true
        }
    }
}
```

## Complete Example: Configuration Manager

```razorforge
record AppConfig {
    max_connections: s32,
    timeout_ms: s32,
    debug_mode: bool
}

resident ConfigManager {
    var config: AppConfig,
    var load_count: s32

    recipe get_config() -> AppConfig {
        return me.config
    }

    recipe update_config(new_config: AppConfig) {
        me.config = new_config
        me.load_count += 1
    }
}

global var config_mgr = ConfigManager(
    config: AppConfig(max_connections: 100, timeout_ms: 5000, debug_mode: false),
    load_count: 0
)

recipe main() {
    # Access configuration
    hijack config_mgr as cfg {
        let current = cfg.get_config()
        show(current.max_connections)  # Output: 100

        # Update configuration
        cfg.update_config(AppConfig(
            max_connections: 200,
            timeout_ms: 10000,
            debug_mode: true
        ))

        show(cfg.load_count)  # Output: 1
    }

    # Multiple accesses are safe with SBRM
    hijack config_mgr as cfg {
        show(cfg.get_config().debug_mode)  # Output: true
    }
}
```

## Memory Guarantees

Residents provide **stable memory addresses**:

```razorforge
resident HardwareBuffer {
    data: Chunk<u8, 1024>  # Fixed-size array of 1024 bytes

    recipe get_ptr() -> *u8 {
        return &me.data[0]
    }
}

global var buffer = HardwareBuffer(data: Chunk<u8, 1024>())

recipe hardware_operation() {
    hijack buffer as buf {
        let ptr = buf.get_ptr()
        # This pointer remains valid because resident has stable address
        # Safe to pass to FFI or hardware operations
    }
}
```

## When to Use Resident vs Entity vs Record

| Aspect       | `resident`                   | `entity`                 | `record`        |
|--------------|------------------------------|--------------------------|-----------------|
| **Semantics**| Reference (Fixed, Permanent) | Reference (Dynamic)      | Value (Copied)  |
| **Size**     | Fixed                        | Dynamic                  | Fixed           |
| **Memory**   | Persistent or Dynamic        | Heap (dynamic)           | Stack           |
| **Global?**  | Yes ✓                        | No ✗                     | No ✗            |
| **Contains** | Records, Residents           | Anything                 | Records only    |
| **Use case** | Global state                 | Complex runtime objects  | Simple values   |
| **Analogy**  | Foundational Pillar          | Steel Beam               | Brick           |

## See Also

- [RazorForge Resident (Full Documentation)](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Resident) - Detailed guide on `resident` types
- [RazorForge Records](RazorForge-Records.md) - Value types
- [RazorForge Entities](RazorForge-Entities.md) - Dynamic reference types
- [RazorForge Data Types](RazorForge-Data-Types.md) - Overview of the type system
