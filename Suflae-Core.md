# Suflae Core

## Philosophy

Suflae is an application programming language designed for developer happiness and productivity. It provides:

- **Automatic memory management**: Reference counting with cycle detection
- **Arbitrary-precision by default**: No integer overflow surprises
- **Full concurrency support**: Built-in async/await and threading
- **Type safety**: Static types with inference
- **Native performance**: AOT compilation to machine code

## Overview

The `core` namespace in Suflae is the **always-loaded prelude** that provides high-level types for application
programming. It is automatically available in every Suflae file without requiring an import statement.

**Design Philosophy:** High-level abstractions, ease of use, safety, and developer productivity.

---

## Core Features

### Automatic Memory Management

Entities use reference counting automatically. No manual token management required:

```suflae
entity Document:
    var title: Text
    var content: Text

let doc = Document("Title", "Content")
let copy = doc  # Automatic reference counting
```

For thread-safe sharing, use the `share` routine:

```suflae
let cache = Dict<Text, Data>().share()
spawn_task(worker, cache)  # Safe to share across tasks
```

See [Suflae Concurrency Model](Suflae-Concurrency-Model) for details.

### Numeric Types

Default to arbitrary-precision for safety:

```suflae
let big = 999999999999999999999999  # Integer (arbitrary precision)
let precise = 0.1 + 0.2             # Decimal (exact 0.3)
```

Fixed-width types available via import when needed:

```suflae
import std/numerics/{S32, F64}

routine calculate() -> S32:
    let x: S32 = 42
    let y: F64 = 3.14
    return x
```

### Concurrency

Built-in async/await and threading:

```suflae
suspended routine fetch_user!(id: Integer) -> User:
    let response = waitfor http.get(f"/users/{id}")
    unless response:
        throw NetworkError(message: "Network error")
    return parse_user(response)

# Spawn concurrent tasks
spawn_task(worker, data)
```

See [Suflae Concurrency Model](Suflae-Concurrency-Model) for full details.

### Collections and Text

Rich standard library:

```suflae
let items = List<Integer>()
let lookup = Dict<Text, User>()
let unique = Set<Text>()

let message = "Hello, world!"
```

---

## Core Contents

All types in the `core` namespace are available without imports:

### Arbitrary Precision Numeric Types

- `Integer` - Arbitrary precision integer (no overflow!)
- `Decimal` - Arbitrary precision decimal (exact decimal arithmetic)
- `Fraction` - Rational number (exact fractions)

**Why in core:**

- Default choice for application programming
- No overflow/underflow worries
- Exact arithmetic for financial calculations
- Intuitive behavior: `Integer` grows as needed

**Example:**

```suflae
routine calculate_factorial(n: Integer) -> Integer
    if n <= 1
        return 1
    return n * calculate_factorial(n - 1)

routine start()
    # No overflow even with huge numbers!
    let result = calculate_factorial(100)
    show(result)  # @prelude - no Console. prefix
```

### Text Processing

- `Text` - High-level string type (Unicode-aware)

**Why in core:**

- Text is fundamental to applications
- Most programs process strings
- Unicode handling built-in
- No need to specify encoding in most cases

**Example:**

```suflae
routine greet(name: Text) -> Text
    return "Hello, {name}!"

routine start()
    let message = greet("Alice")
    show(message)  # @prelude - no Console. prefix
```

### Console I/O

- `show()` - Print output (@prelude - no import or qualification needed)
- `show()` - Print with newline (@prelude)
- `get_*()` - Get user input (@prelude - e.g., `get_line()`, `get_word()`)
- `alert()` - Print to stderr (@prelude)

**Why in core:**

- Every application needs I/O
- Most common operations should be available
- No ceremony for "Hello, World!"

**Example:**

```suflae
routine start()
    show("What's your name? ")  # @prelude
    let name = get_line()  # @prelude
    show("Hello, {name}!")  # @prelude
```

### Collections (Entity-Based)

- `List<T>` - Dynamic array/list
- `Dict<K, V>` - Hash map/dictionary
- `Set<T>` - Hash set

**Why in core:**

- Collections are essential for applications
- Most programs need lists/dictionaries
- Entity-based (reference semantics)
- Automatic memory management

**Example:**

```suflae
routine process_data()
    let numbers: List<Integer> = [1, 2, 3, 4, 5]
    let doubled = numbers.select(x => x * 2)

    let scores: Dict<Text, Integer> = {
        "Alice": 95,
        "Bob": 87
    }

    show(doubled)  # @prelude
```

### Error Handling Types

**Optional types:**

- `Maybe<T>` - Optional value (value or `None`)
- `Result<T>` - Result with error (value or error)
- `Lookup<T>` - Lookup result (value, error, or `None`)

**Error protocol:**

- `Crashable` - Protocol for error types (entity-based in Suflae)

```suflae
protocol Crashable:
    @readonly
    routine Me.crash_message() -> Text
```

**How `crash_message()` works:**

The `crash_message()` method is a **compile-time specification**, not a runtime allocation:

1. **Compiler extracts** the format string from the method body → stores in `.rodata`
2. **At `throw` site**, the runtime:
    - Formats the message using stored format string + field values
    - Writes directly to stderr (no intermediate allocation)
    - Releases resources and performs cleanup
    - Terminates or unwinds the program

```suflae
entity FileNotFoundError follows Crashable:
    path: Text

@readonly
routine FileNotFoundError.crash_message() -> Text:
    return f"File not found: {me.path}"  # Compiler extracts this pattern

# When throw happens:
throw FileNotFoundError(path: some_path)
# → Runtime formats and writes to stderr: "File not found: /actual/path"
# → No Text allocation occurs
```

**Why `Text` return type:**

- The return type is **conceptual** - describes what the message looks like
- Actual formatting happens at `throw` site, writing directly to stderr
- No heap allocation for error messages
- Format strings are deduplicated in static memory

**Why in core:**

- Essential for safe error handling
- Every function can return `Maybe<T>`, `Result<T>`, or `Lookup<T>`
- Core to Suflae's safety guarantees
- Error types are entities - fits Suflae's high-level design

**Example:**

```suflae
routine divide(a: Integer, b: Integer) -> Maybe<Decimal>:
    if b == 0:
        return None
    return a // b

routine start():
    let result = divide(10, 2)
    when result:
        is None => show("Cannot divide by zero")  # @prelude
        else value => show(f"Result: {value}")  # @prelude
```

---

## NOT in Core (Would Need Import if Implemented)

These low-level types are **not** in Suflae core:

### Fixed-Width Integer Types ❌

```suflae
# These would require import (if available)
import core/primitives/S64
import core/primitives/U64

routine use_fixed_width()
    let x: S64 = 42  # Explicit opt-in for fixed-width
```

**Why not in core:**

- Suflae prefers `Integer` (no overflow)
- Fixed-width integers are for specialized use
- Application code rarely needs specific widths
- Can cause overflow bugs if misused

### Memory Wrappers ❌

```suflae
# Would require import
import memory/DynamicSlice

routine manual_memory()
    let slice: DynamicSlice = ...  # Manual memory management
```

**Why not in core:**

- Suflae has automatic memory management
- Collections handle memory automatically
- Low-level memory control not needed for applications
- DynamicSlice is implementation detail

### FFI Types ❌

```suflae
# Would require import
import ffi/CStr

routine call_c_function()
    let c_string: CStr = ...  # C interop
```

**Why not in core:**

- Most Suflae code doesn't call C libraries
- FFI is for specialized integration
- High-level wrappers preferred over raw C types
- Platform-specific concerns

---

## Usage

No imports needed for core types:

```suflae
routine calculate_total(prices: List<Decimal>) -> Decimal
    # All types available without import!
    let total: Decimal = 0.0
    for price in prices
        total = total + price
    return total

routine start()
    let items: List<Decimal> = [10.50, 25.99, 5.75]
    let total = calculate_total(items)

    show("Total: ${total}")  # @prelude

    # Text processing
    let message: Text = "Hello, World!"
    show(message)  # @prelude

    # Collections
    let numbers: List<Integer> = [1, 2, 3, 4, 5]
    let doubled = numbers.select(x => x * 2)
```

---

## When to Use Suflae

Use Suflae for:

- Web applications and APIs
- CLI tools and scripts
- Data processing
- Business logic
- Rapid prototyping

Use RazorForge when you need:

- Manual memory control
- Systems programming
- Performance-critical hot paths
- Device drivers or embedded systems

See [Choosing Language](Choosing-Language) for detailed comparison.

---

## RazorForge Interop

Call RazorForge libraries when you need systems-level control:

```suflae
import razorforge_subsystem
import my_razorforge_lib

routine process():
    let result = my_razorforge_lib.low_level_operation(data)
```

Suflae handles the memory management boundary automatically.

---

## Directory Structure

```
stdlib/
├── core/                        # Always-loaded (namespace: core)
│   ├── numeric/
│   │   ├── Integer.rf          (namespace Core)
│   │   ├── Decimal.rf          (namespace Core)
│   │   └── Fraction.rf         (namespace Core)
│   ├── text/
│   │   └── Text.rf             (namespace Core)
│   ├── console/
│   │   └── Console.rf          (namespace Core)
│   ├── collections/
│   │   ├── List.rf             (namespace Core)
│   │   ├── Dict.rf             (namespace Core)
│   │   └── Set.rf              (namespace Core)
│   ├── errors/
│   │   ├── Maybe.rf            (namespace Core)
│   │   ├── Result.rf           (namespace Core)
│   │   ├── Lookup.rf           (namespace Core)
│   │   ├── Crashable.rf        (namespace Core)
│   │   └── Error.rf            (namespace Core)
│   └── ... (other core types)
└── ... (non-core modules)
```

---

## Design Rationale

### Why High-Level Abstractions in Core?

Suflae is designed for **application programming** where:

1. **Productivity matters** - No need to think about integer sizes
2. **Safety is paramount** - `Integer` never overflows
3. **Text is common** - Most applications process strings
4. **I/O is essential** - Console operations always needed
5. **Collections are fundamental** - Lists/dicts used everywhere

### Suflae vs Systems Languages

Unlike systems languages with manual memory control, Suflae:

- **Hides hardware details** - `Integer` not `S64`
- **Manages memory automatically** - Collections grow as needed
- **Provides high-level I/O** - `show()` available via @prelude
- **Favors safety over control** - No overflow, no manual memory

### Comparison: RazorForge vs Suflae Core

| Type           | RazorForge Core | Suflae Core | Why Different?                                     |
|----------------|-----------------|-------------|----------------------------------------------------|
| `S64`          | ✅ Yes           | ❌ No        | RazorForge: systems, Suflae: applications          |
| `Integer`      | ❌ No            | ✅ Yes       | Suflae default, RazorForge opt-in                  |
| `DynamicSlice` | ✅ Yes           | ❌ No        | RazorForge: manual memory, Suflae: automatic       |
| `Text`         | ❌ No            | ✅ Yes       | Suflae: always needed, RazorForge: specialized     |
| `Maybe<T>`     | ✅ Yes           | ✅ Yes       | Both: essential for safety                         |
| `Console`      | ❌ No            | ✅ Yes       | Suflae: I/O common, RazorForge: systems don't use  |
| `CStr`         | ✅ Yes           | ❌ No        | RazorForge: C interop, Suflae: high-level wrappers |
| `List<T>`      | ❌ No            | ✅ Yes       | Suflae: always needed, RazorForge: build your own  |

### The "Zero Import Hello World" Test

**Suflae** (0 imports):

```suflae
routine start()
    show("Hello, World!")  # @prelude - no import needed
```

**RazorForge** (0 imports):

```razorforge
routine start() {
    show("Hello, World!")  # @prelude - no import needed
}
```

This illustrates the @prelude philosophy: **common operations should require zero ceremony** in both languages.

---

## Philosophy: Batteries Included

Suflae follows a "batteries included" approach:

1. **Text processing** - Built-in Unicode support
2. **Arbitrary precision** - No overflow worries
3. **Collections** - Lists, dicts, sets ready to use
4. **Console I/O** - Print/input without imports
5. **Error handling** - Maybe/Result always available

The goal: **Start coding immediately without boilerplate.**

---

## Actor Model Integration

Suflae's core also supports the **actor model** for concurrency:

- Entities are actors (reference semantics)
- Message passing for communication
- Isolation guarantees
- No shared mutable state

See [Suflae Code Style](Suflae-Code-Style) for actor model best practices.

---

## See Also

- [RazorForge Core](RazorForge-Core) - RazorForge's low-level core prelude
- [Suflae Collections](Suflae-Collections) - Collection types and APIs
- [Suflae Text](Suflae-Text) - Text handling in Suflae
- [Modules and Imports](Suflae-Modules-and-Imports) - Module system documentation
- [Suflae Code Style](Suflae-Code-Style) - Code style guide
