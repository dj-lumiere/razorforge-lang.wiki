# Residents in RazorForge

**RazorForge Only** - The `resident` keyword is not available in Suflae.

## Table of Contents

- [Overview](#overview)
- [What is a Resident?](#what-is-a-resident)
- [When to Use Residents](#when-to-use-residents)
- [Core Semantics](#core-semantics)
- [Scoped Access Patterns](#scoped-access-patterns)
- [Memory Space Behavior](#memory-space-behavior)
- [Key Rules](#key-rules)
- [Available Methods and Operators](#available-methods-and-operators)
- [Complete Examples](#complete-examples)
- [Memory Guarantees](#memory-guarantees)
- [Comparison Table](#comparison-table)

---

## Overview

A `resident` in RazorForge represents **permanent, foundational objects** that serve as a stable cornerstone for your
application's architecture. Think global logger, hardware driver interface, or fixed-size collections.

### The Foundational Pillar Analogy

Think of a `resident` as a **foundational pillar**:

- It's permanent and doesn't move
- It has a fixed, stable address
- Multiple parts of the system can reference it
- It's built to last for the application's lifetime

---

## What is a Resident?

`resident` is a **hybrid data type** that combines characteristics of both `record` and `entity`:

| Property                | Inherited From      | Behavior                                                   |
|:------------------------|:--------------------|:-----------------------------------------------------------|
| **Fixed size**          | `record`            | Size must be known at compile time                         |
| **Reference semantics** | `entity`            | Assignment creates references, not copies                  |
| **Internal mutability** | `entity`            | Fields can be modified even with `let` binding             |
| **Memory location**     | *Context-dependent* | Prefers `persistent` space, but follows allocation context |

### The Persistent Space Requirement

The `resident` keyword is **only available when the persistent memory space is enabled** in your freestanding mode
configuration (`target/declare.toml`). If you're using OS-symbiotic mode, the persistent space is always available.

```toml
# target/declare.toml (freestanding mode)
[memory.spaces]
persistent = { region = "sram", size = "48kib", start = "0x20004000" }
```

Without a persistent space defined, attempting to use `resident` will result in a compile error.

**[See Memory Model documentation →](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Memory-Model)** for
detailed information on memory spaces and configuration.

### The Theatrical Memory Model Requirement

Residents require **scoped access patterns** (`viewing`/`hijacking`) for safe access to global state. This is part of
RazorForge's Theatrical Memory Model, which enforces explicit, scope-bound access to shared resources.

```razorforge
global var logger = SystemLogger()

routine example() {
    # Must use scoped access patterns
    hijacking logger as h {
        h.log("Event occurred")
    }

    viewing logger as v {
        show(v.log_count)
    }
}
```

Direct access to global residents without scoped access patterns is a compile error.

**[See Memory Model documentation →](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Memory-Model)** for
complete details on the Theatrical Memory Model, scoped access patterns, and token-based access methods.

---

## When to Use Residents

Use a `resident` when you need:

- **Permanent, foundational objects** with stable addresses
- Global state that persists throughout the application
- Fixed-size reference types with known memory layout
- Objects that need guaranteed memory location (no moving GC)
- **Freestanding/Embedded Systems** - Reference types without heap allocation
- **Fixed-Size Shared State** - Multiple parts of code accessing the same fixed-size state
- **Persistent Storage** - Data that must survive across program phases (with battery-backed RAM)

### Constraints

- Must have **fixed size** at compile time
- Can only contain `record`s, primitives, or other `resident`s (no `entity` fields)
- Requires the `persistent` memory space to be enabled
- Cannot be used in containers that expect dynamic types

---

## Core Semantics

### Reference Semantics with Fixed Size

A `resident` has **reference semantics** (a stable identity and memory address) but must have a **fixed size** known at
compile time.

```razorforge
resident SystemLogger {
    var log_count: s32

    routine log(message: Text<letter>) {
        me.log_count += 1
        # Logging logic here
    }
}

global var logger = SystemLogger(log_count: 0)
```

### Resident vs Entity vs Record

```razorforge
# Record: Value semantics, fixed size
record Point {
    x: f32,
    y: f32
}
let p1 = Point(x: 1.0, y: 2.0)
let p2 = p1  # Copies the entire value
# p1.x = 5.0   # ERROR: p1 is immutable (let binding)

# Entity: Reference semantics, dynamic size, heap-allocated
entity Document {
    title: Text<letter>,
    tags: List<Text<letter>>
}
let doc1 = Document(title: "Hello", tags: List())
# let doc2 = doc1  # ERROR: Must be explicit (.retain(), .share(), hijacking, etc.)

# Resident: Reference semantics, fixed size, persistent space
resident SystemLogger {
    buffer: FixedTextBuffer<letter8, 4096>,  # Fixed size buffer
    write_pos: u32
}
global var logger = SystemLogger(
    buffer: FixedTextBuffer(),
    write_pos: 0
)
```

---

## Scoped Access Patterns

RazorForge provides **two types of access** for residents:

### Scoped Access (Temporary, Scope-Bound)

**`hijacking`** - Exclusive write access (unique, cannot be copied)

```razorforge
routine do_work() {
    hijacking logger as h {
        h.log("System event occurred.")
    } # Exclusive access automatically released
}
```

**`viewing`** - Read-only access (shared, can be copied)

```razorforge
routine inspect_state() {
    viewing logger as v {
        show(v.to_text())
        show(v.log_count)
    } # Read access automatically released
}
```

**Key difference:**

- `hijacked` handles are **unique** - cannot pass the same token twice (e.g., `f(h, h)` is an error)
- `viewed` handles are **copyable** - can pass multiple times (e.g., `f(v, v)` is allowed)

### Token Creation is Blocked for Residents

Unlike entities, **residents cannot create reference-counted tokens** (`.retain()`, `.share()`, `.track()`) after
initialization. This is because:

1. **Residents are foundational pillars** - They're designed to be permanent, stationary objects accessed via scoping
2. **Token controllers require entities** - `Retained<T>` and `Shared<T, Policy>` are implemented using entity wrappers
3. **Freestanding compatibility** - In environments without dynamic space, entities are disabled

**Blocked operations:**

```razorforge
resident SystemLogger { log_count: u32 }

global var logger = SystemLogger(log_count: 0)

routine example() {
    # ❌ ALL BLOCKED - Cannot create tokens from residents
    let retained = logger.retain()           # ERROR: Cannot create Retained from resident
    let shared = logger.share(policy: Mutex) # ERROR: Cannot create Shared from resident
    let tracked = logger.track()             # ERROR: Tracking requires a token first
}
```

**Exception: Multi-threaded initialization (when dynamic space is available)**

You CAN wrap a resident in `Shared<T, Policy>` at **global initialization time** if the dynamic memory space is enabled:

```razorforge
# ✅ ALLOWED - Wrapping at initialization (requires dynamic space)
global var mt_logger = SystemLogger(log_count: 0).share(policy: Mutex)
# Type: Shared<SystemLogger, Mutex>

# Access using multi-threaded scoped syntax
seizing mt_logger as s {
    s.log_count += 1
}

observing mt_logger as o {  # Only if using MultiReadLock policy
    show(o.log_count)
}
```

**Why this works:**

- The `.share()` call happens at initialization, creating a `Shared<T, Policy>` wrapper
- The global variable stores the `Shared<T, Policy>`, not the raw resident
- This requires the `dynamic` memory space to be defined (for entity allocation)
- `Shared<T, Policy>` also requires OS threading primitives (Mutex/RwLock), typically only available when you have
  dynamic space

**Environment-dependent behavior:**

```razorforge
# WITHOUT dynamic space (bare metal, KBs of RAM):
# - Entity keyword is DISABLED
# - Shared<T, Policy> cannot exist
# - Global residents are SINGLE-THREADED ONLY

[memory.spaces]
temporary = { size = "2kib" }
persistent = { size = "2kib" }
# No dynamic space!

global var logger = SystemLogger(log_count: 0)
# Type: SystemLogger (raw resident)
# ✅ Access: viewing/hijacking only
# ❌ .share() is unavailable (Shared<T> requires entities)

# WITH dynamic space (OS-symbiotic or runtime with heap):
# - Entity keyword is ENABLED
# - Shared<T, Policy> is available
# - Can optionally wrap residents in Shared at initialization

[memory.spaces]
temporary = { size = "16kib" }
persistent = { size = "48kib" }
dynamic = { size = "64kib" }

# Option A: Single-threaded
global var logger = SystemLogger(log_count: 0)
# Type: SystemLogger
# Access: viewing/hijacking

# Option B: Multi-threaded (wrapped at initialization)
global var mt_logger = SystemLogger(log_count: 0).share(policy: Mutex)
# Type: Shared<SystemLogger, Mutex>
# Access: seizing/observing
```

**Summary of access patterns:**

- **Scoped access (`viewing`/`hijacking`)**: Always available for raw residents, single-threaded
- **Scoped multi-threaded (`observing`/`seizing`)**: Only for `Shared<Resident, Policy>`, requires dynamic space
- **Token creation (`.retain()`, `.share()`)**: Always blocked after initialization
- **Initialization wrapping (`.share()`)**: Allowed at global initialization if dynamic space exists

**[Full access rules documentation →](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Memory-Access-Rules)
**

---

## Memory Space Behavior

`resident` types follow **context-dependent allocation**:

| Context                | Memory Space | Reason                                                               |
|:-----------------------|:-------------|:---------------------------------------------------------------------|
| Global `resident`      | `persistent` | Global variables always live in persistent space                     |
| Local `resident`       | `dynamic`    | Local allocations require heap (can't use stack for reference types) |
| `resident` in `entity` | `dynamic`    | Embedded in heap-allocated entity                                    |

**Note**: `record`s cannot contain `resident` fields since records have value semantics and must be copyable, while
residents have reference semantics.

```razorforge
# 1. Global resident → persistent space
global var config = SystemConfig()  # Lives in .bss or .data section

# 2. Local resident → dynamic space (requires heap)
routine create_local() {
    let local_resident = SomeResident()  # Heap allocated, cleaned up on scope exit
}

# 3. Resident in entity → dynamic space
entity Container {
    fixed_data: SomeResident  # Allocated inline with the entity
}
```

**Key Design Principle**: `resident` is designed for **global persistent state** in freestanding systems, but the type
system allows it to be embedded in other contexts where it follows the container's allocation strategy.

### Memory Space Summary

| Context               | Memory Space      | Allocation Time       | Lifetime          |
|:----------------------|:------------------|:----------------------|:------------------|
| Global resident       | Persistent        | Compile-time          | Program lifetime  |
| Local resident        | Dynamic           | Runtime               | Scope lifetime    |
| Resident in entity    | Dynamic           | Runtime (with entity) | Entity lifetime   |
| Record with ValueList | Temporary (stack) | Stack frame           | Function lifetime |

---

## Key Rules

* Has **reference semantics**
* Must have **fixed size** known at compile time
* Can only contain `record`s, primitives, or other `resident`s (no `entity` fields)
* Only reference type that can be `global`, living in the **`persistent`** memory space
* Safe access requires **scoped access patterns** (`viewing`/`hijacking`)
* **Token creation is blocked** – Cannot call `.retain()`, `.share()`, or `.track()` after initialization
* **Multi-threaded access** – Can wrap in `Shared<T, Policy>` at global initialization (requires dynamic space)
* **Memory location is context-dependent**:
    * Global `resident` → `persistent` space (intended primary use case)
    * Local `resident` → `dynamic` space (heap-allocated)
    * `resident` in `entity` → `dynamic` space (inline with entity)
* Requires `persistent` memory space to be enabled in configuration
* **Multi-threading requires dynamic space** – `Shared<T, Policy>` needs entities and OS primitives

---

## Available Methods and Operators

| Method / Operator | Type            | Description                                                                                                                     |
|-------------------|-----------------|---------------------------------------------------------------------------------------------------------------------------------|
| `to_text()`       | Instance Method | Returns a string representation of the resident's state. Essential for displaying the object.                                   |
| `to_debug()`      | Instance Method | Returns a detailed debug string showing the resident's internal state and identity.                                             |
| `memory_size()`   | Instance Method | Returns the size of the resident in bytes. Must be fixed at compile time.                                                       |
| `id()`            | Instance Method | Returns the resident's unique identity. Essential since residents have stable addresses and identities.                         |
| `==`              | Operator        | Value equality - compares residents by their content. Two residents are equal if all their fields are equal.                    |
| `is`              | Operator        | Type check - verifies if a value is of a specific resident type.                                                                |
| `===`             | Operator        | Reference equality - checks if two variables point to the exact same resident instance. Essential for explicit identity checks. |

---

## Complete Examples

### Example 1: Basic Usage

```razorforge
resident SystemLogger {
    var log_count: s32

    routine log(message: Text<letter>) {
        me.log_count += 1
        # Logging logic here
    }
}

global var logger = SystemLogger(log_count: 0)

routine do_work() {
    # To safely interact with a global resident, you must acquire a
    # temporary, exclusive handle using scoped access
    hijacking logger as handle {
        handle.log("System event occurred.")

        # Using instance methods
        show(handle.to_text())       # Output: "SystemLogger(id: 54321)"
        show(handle.to_debug())      # Output: (detailed debug representation)
        show(handle.memory_size())   # Output: 4 (size of s32)
        show(handle.id())            # Output: 54321 (unique identifier)
    } # The exclusive access is automatically released here
}

routine compare_residents() {
    let logger1 = SystemLogger(log_count: 0)
    let logger2 = SystemLogger(log_count: 0)

    # Value equality - compares by content
    show(logger1 == logger2)   # Output: true (same field values)

    # Reference equality - checks if same instance
    show(logger1 === logger2)  # Output: false (different instances)
    show(logger1 === logger1)  # Output: true (same instance)

    hijacking logger as h1 {
        hijacking logger as h2 {
            # Both handles point to the same resident
            show(h1 === h2)  # Output: true (same instance)
            show(h1 == h2)   # Output: true (same content)

            # Type checking
            show(h1 is SystemLogger)  # Output: true
        }
    }
}
```

### Example 2: Configuration Manager

```razorforge
record AppConfig {
    max_connections: s32,
    timeout_ms: s32,
    debug_mode: bool
}

resident ConfigManager {
    var config: AppConfig,
    var load_count: s32

    routine get_config() -> AppConfig {
        return me.config
    }

    routine update_config(new_config: AppConfig) {
        me.config = new_config
        me.load_count += 1
    }
}

global var config_mgr = ConfigManager(
    config: AppConfig(max_connections: 100, timeout_ms: 5000, debug_mode: false),
    load_count: 0
)

routine main() {
    # Access configuration with scoped access
    hijacking config_mgr as cfg {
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

    # Multiple accesses are safe with scoped patterns
    hijacking config_mgr as cfg {
        show(cfg.get_config().debug_mode)  # Output: true
    }
}
```

---

## Memory Guarantees

Residents provide **stable memory addresses**:

```razorforge
resident HardwareBuffer {
    data: ValueList<u8, 1024>  # Fixed-size array of 1024 bytes

    routine get_ptr() -> sysuint {
        return me.data[0].get_address()
    }
}

global var buffer = HardwareBuffer(data: ValueList<u8, 1024>())

routine hardware_operation() {
    hijacking buffer as buf {
        let ptr = buf.get_ptr()
        # This pointer remains valid because resident has stable address
        # Safe to pass to FFI or hardware operations
    }
}
```

---

## Fixed Collections

Residents are commonly used with **fixed collections** - bounded-capacity collection types:

- `FixedList<T, N>` - Fixed-capacity list
- `FixedDict<K, V, N>` - Fixed-capacity dictionary
- `FixedSet<T, N>` - Fixed-capacity set
- `FixedDeque<T, N>` - Fixed-capacity deque
- `FixedBitList<N>` - Fixed-capacity bit array
- `FixedText<T, N>` / `FixedTextBuffer<T, N>` - Fixed-capacity text

All fixed collections are `resident` types designed for:

- Embedded systems and real-time applications
- Predictable memory usage (no heap allocation for globals)
- Cache-friendly code with known memory layout

*

*[See Collections documentation →](https://github.com/dj-lumiere/razorforge-lang/wiki/Collections#fixed-collections-overview)
**

---

## Comparison Table

| Aspect        | `resident`                   | `entity`                | `record`       |
|---------------|------------------------------|-------------------------|----------------|
| **Semantics** | Reference (Fixed, Permanent) | Reference (Dynamic)     | Value (Copied) |
| **Size**      | Fixed                        | Dynamic                 | Fixed          |
| **Memory**    | Persistent or Dynamic        | Heap (dynamic)          | Stack          |
| **Global?**   | Yes ✓                        | No ✗                    | No ✗           |
| **Contains**  | Records, Residents           | Anything                | Records only   |
| **Use case**  | Global state                 | Complex runtime objects | Simple values  |
| **Analogy**   | Foundational Pillar          | Steel Beam              | Brick          |

---

## Conclusion

RazorForge's `resident` type provides a powerful hybrid between stack-allocated `record`s and heap-allocated `entity`s.
It is essential for:

- **Freestanding/embedded programming**—Global state without heap allocation
- **Real-time systems**—Predictable performance and fixed memory usage
- **High-performance code**—Reference semantics with compile-time size guarantees
- **Global shared state**—Persistent memory space for system resources

---

## See Also

- [RazorForge Memory Model](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Memory-Model)—Theatrical
  Memory
  Model, memory spaces, and scoped access patterns
- [RazorForge Memory Access Rules](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Memory-Access-Rules)—
  Complete `viewing`/`hijacking` documentation
- [RazorForge Records](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Records)—Value types
- [RazorForge Entities](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Entities)—Dynamic reference types
- [RazorForge Data Types](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Data-Types)—Overview of the type
  system
- [Collections](https://github.com/dj-lumiere/razorforge-lang/wiki/Collections)—Fixed collections and performance
  characteristics
