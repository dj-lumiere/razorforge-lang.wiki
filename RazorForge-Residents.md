# Residents in RazorForge

**RazorForge Only** - The `resident` keyword is not available in Suflae.

## Table of Contents

- [Overview](#overview)
- [What is a Resident?](#what-is-a-resident)
- [When to Use Residents](#when-to-use-residents)
- [Core Semantics](#core-semantics)
- [Access Patterns](#access-patterns)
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

### Direct Access for Global Residents

Global residents use **direct access** in single-threaded code - no tokens or methods required:

```razorforge
global var logger = SystemLogger(log_count: 0)

routine example() {
    # Direct access - no .view()/.hijack() needed
    logger.log_count += 1
    logger.log("Event occurred")
    show(logger.log_count)
}
```

**For multi-threaded access**, wrap in `Shared<T, Policy>` and use `inspecting`/`seizing` scoped syntax.

**[See Memory Model documentation →](RazorForge-Memory-Model)** for complete details.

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
}

routine SystemLogger.log(message: Text<letter32>) {
    me.log_count += 1
    # Logging logic here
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
    var title: Text<letter32>,
    var tags: List<Text<letter32>>
}
let doc1 = Document(title: "Hello", tags: List())
# let doc2 = doc1  # ERROR: Must be explicit (.retain(), .share(), hijacking, etc.)

# Resident: Reference semantics, fixed size, persistent space
resident SystemLogger {
    var buffer: FixedTextBuffer<letter8, 4096>,  # Fixed size buffer
    var write_pos: u32
}
global var logger = SystemLogger(
    buffer: FixedTextBuffer(),
    write_pos: 0
)
```

---

## Access Patterns

Global residents use **direct access** in single-threaded code:

### Direct Access (Single-Threaded)

Global residents allow direct field access and method calls - no `.view()` or `.hijack()` required:

```razorforge
global var logger = SystemLogger(log_count: 0)

routine do_work() {
    # Direct access - just use the global
    logger.log("System event occurred.")
    logger.log_count += 1
    show(logger.log_count)
}
```

This is simple and efficient - global residents are "foundational pillars" that are always accessible.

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

inspecting mt_logger as o {  # Only if using MultiReadLock policy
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
# ✅ Access: Direct access (no tokens needed)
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
# Access: Direct access (no tokens needed)

# Option B: Multi-threaded (wrapped at initialization)
global var mt_logger = SystemLogger(log_count: 0).share(policy: Mutex)
# Type: Shared<SystemLogger, Mutex>
# Access: seizing/inspecting
```

**Summary of access patterns:**

- **Direct access**: Global residents allow direct field access and method calls (single-threaded)
- **Scoped multi-threaded (`inspecting`/`seizing`)**: Only for `Shared<Resident, Policy>`, requires dynamic space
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
    var fixed_data: SomeResident  # Allocated inline with the entity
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
* **Direct access** for global residents - no `.view()`/`.hijack()` needed (single-threaded)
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
| `==`, `!=`        | Operator        | Value equality - compares residents by their content. Two residents are equal if all their fields are equal.                    |
| `is`, `isnot`     | Operator        | Type check - verifies if a value is of a specific resident type.                                                                |
| `===`, `!==`      | Operator        | Reference equality - checks if two variables point to the exact same resident instance. Essential for explicit identity checks. |

---

## Complete Examples

### Example 1: Basic Usage

```razorforge
resident SystemLogger {
    var log_count: s32
}

routine SystemLogger.log(message: Text<letter32>) {
    me.log_count += 1
    # Logging logic here
}

global var logger = SystemLogger(log_count: 0)

routine do_work() {
    # Direct access to global residents - no tokens needed
    logger.log("System event occurred.")

    # Using instance methods directly
    show(logger.to_text())       # Output: "SystemLogger(id: 54321)"
    show(logger.to_debug())      # Output: (detailed debug representation)
    show(logger.memory_size())   # Output: 4 (size of s32)
    show(logger.id())            # Output: 54321 (unique identifier)
}

routine compare_residents() {
    # Value equality - compares by content
    show(logger == logger)   # Output: true (same instance)

    # Reference equality - checks if same instance
    show(logger === logger)  # Output: true (same instance)

    # Type checking
    show(logger is SystemLogger)  # Output: true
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

routine start() {
    # Direct access to global resident
    let current = config_mgr.get_config()
    show(current.max_connections)  # Output: 100

    # Update configuration directly
    config_mgr.update_config(AppConfig(
        max_connections: 200,
        timeout_ms: 10000,
        debug_mode: true
    ))

    show(config_mgr.load_count)  # Output: 1
    show(config_mgr.get_config().debug_mode)  # Output: true
}
```

---

## Memory Guarantees

Residents provide **stable memory addresses**:

```razorforge
resident HardwareBuffer {
    var data: ValueList<u8, 1024>  # Fixed-size array of 1024 bytes

    routine get_ptr() -> uaddr {
        return me.data[0].get_address()
    }
}

global var buffer = HardwareBuffer(data: ValueList<u8, 1024>())

routine hardware_operation() {
    let ptr = buffer.get_ptr()
    # This pointer remains valid because resident has stable address
    # Safe to pass to FFI or hardware operations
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

- [RazorForge Memory Model](RazorForge-Memory-Model)—Theatrical Memory Model, memory spaces, and access methods
- [RazorForge Memory Access Rules](RazorForge-Memory-Access-Rules)—Complete `.view()`/`.hijack()` documentation
- [RazorForge Records](RazorForge-Records)—Value types
- [RazorForge Entities](RazorForge-Entities)—Dynamic reference types
- [RazorForge Data Types](RazorForge-Data-Types)—Overview of the type system
- [Collections](RazorForge-Collections)—Fixed collections and performance characteristics
