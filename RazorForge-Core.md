# RazorForge Core Prelude

## Overview

The `core` namespace in RazorForge is the **always-loaded prelude** that provides fundamental types for systems
programming. It is automatically available in every RazorForge file without requiring an import statement.

**Design Philosophy:** Low-level control, explicit types, performance, and memory safety.

---

## Core Contents

All types in the `core` namespace are available without imports:

### Primitive Integer Types

**Signed integers:**

- `s8`, `s16`, `s32`, `s64`, `s128` - Fixed-width signed integers
- `saddr` - Platform-dependent signed address-sized integer

**Unsigned integers:**

- `u8`, `u16`, `u32`, `u64`, `u128` - Fixed-width unsigned integers
- `uaddr` - Platform-dependent unsigned address-sized integer

**Operations available:**

- Arithmetic: `+%`, `-%`, `*%`, `//%`, `%%` (wrapping)
- Arithmetic: `+?`, `-?`, `*?`, `//?`, `%?` (checked - returns `Maybe<T>`)
- Bitwise: `&`, `|`, `^`, `~`
- Shifts: `<<<`, `>>>` (logical left/right)
- Comparisons: `<`, `<=`, `>`, `>=`, `==`, `!=`

**Why in core:**

- Essential for systems programming
- Explicit control over integer width and overflow behavior
- Direct mapping to hardware primitives
- Performance-critical code requires specific integer sizes

### Floating Point Types

**Binary floating point:**

- `f16`, `f32`, `f64`, `f128` - IEEE 754 binary floating point

**Decimal floating point:**

- `d32`, `d64`, `d128` - IEEE 754 decimal floating point

**Why in core:**

- Hardware-level numerical computation
- Scientific computing requires specific precision
- Low-level graphics and physics calculations

### Boolean Type

- `bool` - Boolean values (`true`, `false`)

**Why in core:**

- Fundamental to all control flow
- Used in every conditional expression

### Unit Type

- `Blank` - Unit type (like `void` or `()` in other languages)

**Why in core:**

- Represents "no value" in a type-safe way
- Used for procedures that don't return values
- Function type signatures: `routine do_something() -> Blank`

### Character Types

- `letter` - Unicode codepoint (32-bit, UTF-32)
- `byte` - UTF-8 code unit (8-bit)

**Why in core:**

- Building blocks for text processing
- `Text` uses `letter`, `Bytes` uses `byte`
- Low-level string manipulation

### Error Handling Types

**Optional types:**

- `Maybe<T>` - Optional value (value or `None`)
- `Result<T>` - Result with error (value or error implementing `Crashable`)
- `Lookup<T>` - Three-way result (value, `None` for absent, or error implementing `Crashable`)

**Error protocol:**

- `Crashable` - Protocol for error types (record-based in RazorForge)

```razorforge
protocol Crashable {
    @readonly
    routine Me.message() -> ValueText<128>
}
```

**Why `ValueText<128>`:**

- Errors are **records** in RazorForge (stack-allocated, no heap)
- `ValueText<128>` is also a record - keeps error handling entirely on the stack
- 128 letters (512 bytes) is sufficient for most error messages
- Supports f-string formatting: `f"index {idx} out of bounds"`
- No circular dependency with `Text` (which requires import)

**Why in core:**

- Essential for safe error handling
- Every function can return `Maybe<T>`, `Result<T>`, or `Lookup<T>`
- Core to RazorForge's safety guarantees
- Error types are records - simple value types that can live in core

### Memory Management

- `DynamicSlice` - Heap-allocated dynamic array/slice
- `MemorySize` - Memory size utilities (for `1kb`, `1mb` literals)

**Why in core:**

- Manual memory management primitives
- Building blocks for collections
- Systems programming requires explicit memory control

**Note:** `TemporarySlice` (stack-allocated) is NOT in core as it doesn't work reliably.

### Foreign Function Interface (FFI)

- `cstr` - C-style null-terminated string pointer
- `cint` - C-compatible integer types
- Other C interop types

**Why in core:**

- Systems programming requires C interop
- Platform API calls use C types
- Essential for low-level operations

### Indexing and Ranges

- `BackIndex<I>` - Backward indexing (`^1`, `^2`, etc.)
- `Range<T>` - Range types (`a to b`, `a downto b`)

**Why in core:**

- Fundamental for array/slice indexing
- Used in slice operations: `array[0 to 5]`, `array[^1]`
- Generic over index type

### Time Types

- `Duration` - Time duration (for `5s`, `3m`, `2h` literals)

**Why in core:**

- Essential for timing operations
- Time literals (`5s`, `100ms`) need built-in support

### Protocols

- `Integral` - Protocol for all integer types

**Why in core:**

- Defines common operations across all integer types
- Generic constraints: `routine sum<T: Integral>(values: List<T>)`

---

## Usage

No imports needed for core types:

```razorforge
routine calculate!(input: s64) -> u64 {
    # All types available without import!
    let x: s64 = 42
    let y: uaddr = 1024
    let result: u64? = 100
    let slice: DynamicSlice = ...

    if input < 0 {
        absent
    }

    return u64(input)
}
```

---

## Non-Core Types (Require Import)

These high-level types are **not** in core and require explicit imports:

### Console I/O

```razorforge
routine start() {
    show("Hello, World!")  # @prelude - no import needed
}
```

### Text Processing

```razorforge
import Text/Text

routine process_text() {
    let text: Bytes = Bytes("hello")
}
```

### Collections

```razorforge
import Collections/List

routine use_collections() {
    let list: List<s64> = List<s64>()
}
```

### Arbitrary Precision Types

```razorforge
import Integer    # Arbitrary precision integer
import Decimal    # Arbitrary precision decimal
import Fraction   # Fraction type
```

**Why not in core:**

- Higher-level abstractions
- Not always needed in systems code
- Heavier-weight implementations
- Application-level concerns

---

## Directory Structure

```
stdlib/
├── core/                        # Always-loaded (namespace: core)
│   ├── primitives/
│   │   ├── s8.rf - s128.rf     (namespace core)
│   │   ├── u8.rf - u128.rf     (namespace core)
│   │   ├── f16.rf - f128.rf    (namespace core)
│   │   ├── d32.rf - d128.rf    (namespace core)
│   │   ├── saddr.rf            (namespace core)
│   │   ├── uaddr.rf            (namespace core)
│   │   └── bool.rf             (namespace core)
│   ├── text/
│   │   ├── letter.rf           (namespace core)
│   │   └── byte.rf             (namespace core)
│   ├── errors/
│   │   ├── Maybe.rf            (namespace core)
│   │   ├── Result.rf           (namespace core)
│   │   ├── Lookup.rf           (namespace core)
│   │   ├── Crashable.rf        (namespace core)
│   │   └── Error.rf            (namespace core)
│   ├── ffi/
│   │   ├── cstr.rf             (namespace core)
│   │   └── cint.rf             (namespace core)
│   ├── memory/
│   │   ├── DynamicSlice.rf     (namespace core)
│   │   └── MemorySize.rf       (namespace core)
│   ├── types/
│   │   ├── Blank.rf            (namespace core)
│   │   └── Duration.rf         (namespace core)
│   ├── BackIndex.rf            (namespace core)
│   ├── Range.rf                (namespace core)
│   └── Integral.rf             (namespace core)
└── ... (non-core modules)
```

---

## Design Rationale

### Why Low-Level Primitives in Core?

RazorForge is designed for **systems programming** where:

1. **Performance matters** - Fixed-width integers map directly to hardware
2. **Memory control is essential** - DynamicSlice provides manual memory management
3. **Platform interop is common** - FFI types enable C library integration
4. **Explicit types prevent bugs** - `s64` vs `u64` makes signedness clear
5. **Overflow control is critical** - Wrapping (`+%`) vs checked (`+?`) operations

### RazorForge vs High-Level Languages

Unlike languages with auto-growing integers or garbage collection, RazorForge:

- **Exposes hardware types** - `s64` not "just a number"
- **Makes memory explicit** - Manual allocation with `DynamicSlice`
- **Requires explicit overflow handling** - No silent wraparound
- **Provides C interop types** - Essential for OS/driver development

### Comparison: What's NOT in Core

| Type           | In RazorForge Core? | Why?                                      |
|----------------|---------------------|-------------------------------------------|
| `s64`          | ✅ Yes               | Hardware primitive, always needed         |
| `Integer`      | ❌ No                | Arbitrary precision, high-level           |
| `DynamicSlice` | ✅ Yes               | Manual memory control, systems primitive  |
| `Text<T>`      | ❌ No                | High-level string type, not always needed |
| `Maybe<T>`     | ✅ Yes               | Error handling, used everywhere           |
| `Console`      | ❌ No                | I/O operations, application-level         |
| `cstr`         | ✅ Yes               | C interop, essential for FFI              |
| `List<T>`      | ❌ No                | Collection, built on DynamicSlice         |

---

## See Also

- [Suflae-Core.md](Suflae-Core.md) - Suflae's high-level core prelude
- [Modules-and-Imports.md](Modules-and-Imports.md) - Module system documentation
- [RazorForge-Code-Style.md](RazorForge-Code-Style.md) - Code style guide
