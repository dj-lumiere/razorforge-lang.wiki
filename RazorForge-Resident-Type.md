# RazorForge Resident Type

## Table of Contents

- [The Resident Type](#the-resident-type)
- [When to Use Resident](#when-to-use-resident)
- [Fixed Collections](#fixed-collections)
- [Performance Characteristics](#performance-characteristics)
- [Memory Space Behavior](#memory-space-behavior)

---

## The Resident Type

**RazorForge Only** - The `resident` keyword is not available in Cake.

### What is Resident?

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

### Resident vs Entity vs Record

```razorforge
# Record: Value semantics, fixed size
record Point {
    x: f32
    y: f32
}
let p1 = Point(1.0, 2.0)
let p2 = p1  # Copies the entire value
p1.x = 5.0   # ERROR: p1 is immutable (let binding)

# Entity: Reference semantics, dynamic size, heap-allocated
entity Document { content: Text, tags: List<Text> }
let doc1 = Document("Hello", ["tag1"])
# let doc2 = doc1  # ERROR: Must be explicit (.share!(), .hijack!(), etc.)

# Resident: Reference semantics, fixed size, persistent space
resident SystemLogger {
    buffer: FixedText8<4096>  # Fixed size buffer
    write_pos: sysuint
}
global var logger = SystemLogger(FixedText8<4096>, 0)
let ref1 = logger.refer!()  # Creates reference
let ref2 = ref1             # Both point to same logger
ref1.write_pos = 10         # Modifies the shared logger
```

---

## When to Use Resident

### Use Cases for Resident

1. **Global System Resources** - Hardware drivers, loggers, configuration stores
2. **Freestanding/Embedded Systems** - When you need reference types but can't use heap allocation
3. **Fixed-Size Shared State** - When multiple parts of code need to access the same fixed-size state
4. **Persistent Storage** - Data that must survive across program phases (with battery-backed RAM)

### Constraints

- Must have **fixed size** at compile time
- Can only contain `record`s, primitives, or other `resident`s (no `entity` fields)
- Requires the `persistent` memory space to be enabled
- Cannot be used in containers that expect dynamic types

### Memory Location Rules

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

---

## Fixed Collections

For detailed information about fixed collections (`FixedList`, `FixedBitList`, `FixedDict`, `FixedSet`, `FixedDeque`), see the [Collections](https://github.com/dj-lumiere/razorforge-lang/wiki/Collections#fixed-collections-overview) documentation.

All fixed collections are `resident` types with bounded capacity, designed for embedded systems, real-time systems, and cache-friendly code.

---

## Performance Characteristics

Resident types and fixed collections are optimized for predictable performance. See [Collections](https://github.com/dj-lumiere/razorforge-lang/wiki/Collections) for detailed performance characteristics of individual collection types.

---

## Memory Space Behavior

### Global Residents (Persistent Space)

```razorforge
# These live in the persistent space
global var logger: SystemLogger = SystemLogger()
global var gpio: GPIOManager = GPIOManager(FixedBitList(), FixedBitList())

# Survives across routine calls, no heap allocation needed
```

### Local Residents (Dynamic Space)

```razorforge
routine create_local_resident() {
    # This resident is allocated in the dynamic space (heap)!
    let local = SomeResident()

    # It will be deallocated when it goes out of scope
}
```

### Residents in Entities (Dynamic Space)

```razorforge
entity Container {
    # This resident is allocated as part of the entity in dynamic space
    fixed_cache: FixedDict<s32, Text, 16>
}

let container = Container(FixedDict())  # All in dynamic space
```

### Summary Table

| Context            | Memory Space      | Allocation Time       | Lifetime          |
|:-------------------|:------------------|:----------------------|:------------------|
| Global resident    | Persistent        | Compile-time          | Program lifetime  |
| Local resident     | Dynamic           | Runtime               | Scope lifetime    |
| Resident in entity | Dynamic           | Runtime (with entity) | Entity lifetime   |
| Record with Chunk  | Temporary (stack) | Stack frame           | Function lifetime |

---

## Conclusion

RazorForge's `resident` type provides a powerful hybrid between stack-allocated `record`s and heap-allocated `entity`s. It is essential for:

- **Freestanding/embedded programming** - Global state without heap allocation
- **Real-time systems** - Predictable performance and fixed memory usage
- **High-performance code** - Reference semantics with compile-time size guarantees
- **Global shared state** - Persistent memory space for system resources

For information about fixed collections (`FixedList`, `FixedDict`, etc.) and best practices, see the [Collections](https://github.com/dj-lumiere/razorforge-lang/wiki/Collections) documentation.
