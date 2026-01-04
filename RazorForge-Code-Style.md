# RazorForge Code Style Guide

## Table of Contents

- [Comments](#comments)
- [Naming Conventions](#naming-conventions)
    - [Variables and Routines](#variables-and-routines)
    - [Types and Records](#types-and-records)
    - [Constants](#constants)
    - [Global Variables](#global-variables)
    - [Function Suffixes](#function-suffixes)
- [Type Conversions](#type-conversions)
- [Code Organization](#code-organization)
    - [Entry Point](#entry-point)
    - [Module Structure](#module-structure)
    - [Type and Method Declaration](#type-and-method-declaration)
    - [Initialization](#initialization)
    - [Destruction](#destruction)
    - [No Single-Line Branches](#no-single-line-branches)
    - [Method Chaining for Conversions](#method-chaining-for-conversions)
    - [Method Chain Indentation](#method-chain-indentation)
    - [When to Break Chains](#when-to-break-chains)
- [Routine Documentation](#routine-documentation)
- [Indentation](#indentation)
    - [Standard: 4 Spaces](#standard-4-spaces)
    - [Why 4 Spaces?](#why-4-spaces)
    - [Consistency Rules](#consistency-rules)
    - [Line Length Limit](#line-length-limit)
- [Pattern Matching](#pattern-matching)
- [Inline Conditionals](#inline-conditionals)
    - [No Nesting Allowed](#no-nesting-allowed)
    - [No Block Syntax](#no-block-syntax)
- [Scoped Access Patterns](#scoped-access-patterns)
- [Danger Zone](#danger-zone)
- [Lambda Expressions](#lambda-expressions)
- [Named Arguments](#named-arguments)
- [Error Handling Style](#error-handling-style)
- [Scoped Access Style](#scoped-access-style)
- [Text Formatting](#text-formatting)
    - [Masking Specifiers](#masking-specifiers)
    - [Debug vs Display Formatting](#debug-vs-display-formatting)
- [Attribute Placement](#attribute-placement)
- [Empty Blocks](#empty-blocks)
- [Design Rationale](#design-rationale)

---

## Comments

Use `#` for single-line comments and `###` for documentation comments:

```razorforge
# Single-line comment
let x = 42  # Inline comment

### Documentation comment for routines, types, fields
### Supports multiple lines
routine example() {
    pass
}
```

## Naming Conventions

### Variables and Routines

Use snake_case:

```razorforge
let user_name = "Alice"
let total_count = 42

routine calculate_total(items: List<Item>) -> S32 {
    # Calculate sum
    return items.sum(by: x => x.value)
}
```

#### Routine Naming Rules (Compiler Enforced)

These rules are **enforced by the compiler** and will result in compile errors if violated.

| Rule                          | Description                                         | Error |
|-------------------------------|-----------------------------------------------------|-------|
| Crashing routines require `!` | Routines with `throw`/`absent` must have `!` suffix | CE    |
| Reserved prefixes             | `try_`, `check_`, `lookup_` prefixes are reserved   | CE    |
| Reserved dunder               | `__xxx__` names are reserved                        | CE    |

```razorforge
# ✅ Valid
routine divide!(a: S32, b: S32) -> S32 {
    if b == 0 {
        throw DivisionByZeroError()
    }
    return a // b
}

# ❌ CE: Missing ! suffix
routine divide(a: S32, b: S32) -> S32 {
    if b == 0 {
        throw DivisionByZeroError()
    }  # Error!
    return a // b
}

# ❌ CE: Reserved prefix
routine try_parse(text: Text) -> Maybe<S32> { ... }     # Error!
routine check_bounds(i: S32) -> Result<S32> { ... }     # Error!
routine lookup_item(list: List<T>) -> Lookup<T> { ... } # Error!

# ❌ CE: Reserved dunder
routine __custom__() { ... }  # Error!
```

### Types and Records

Use PascalCase:

```razorforge
record UserAccount {
    user_id: S64
    created_at: DateTime
}

entity DocumentManager {
    # Entity implementation
}
```

### Constants

Use SCREAMING_SNAKE_CASE for `preset` (compile-time constants):

```razorforge
preset MAX_CONNECTIONS = 100
preset DEFAULT_TIMEOUT = 30s  # Duration literal
preset PI = 3.14159265359     # May be precalculated at compile time
```

**`preset` vs `let`:**

- `preset` - Compile-time constant (may be precalculated), immutable
- `let` - Runtime/compile-time binding, prevents rebinding

### Global Variables

Use SCREAMING_SNAKE_CASE for globals:

```razorforge
global var SYSTEM_LOGGER = SystemLogger(log_count: 0)
global var HARDWARE_CONFIG = HardwareConfig()
```

### Function Suffixes

Use `!` for operations that can crash:

```razorforge
list.get!(index)          # Can crash if out of bounds
file.read!()              # Can crash on I/O error
divide!(dividend: a, divisor: b)  # Can crash on divide by zero
```

## Type Conversions

### Use Constructor Form, Not `as`

Always use constructor form for type conversions. Never use Rust-style `as` casting:

```razorforge
# Wrong - Rust style
let value = me.byte_value as U32

# Right - Constructor form
let value = U32(me.byte_value)

# If the constructor can crash, just add ! to the routine name.
let value2 = U32!(123u64)
```

### Record and Entity Constructors

Use function-call syntax with named arguments, not Rust-style struct literals:

```razorforge
# Wrong - Rust style
let point = Point { x: 10, y: 20 }

# Right - Constructor form
let point = Point(x: 10, y: 20)
```

All-args constructors are automatically generated by the compiler for both records and entities, and can initialize any
field (including private fields):

```razorforge
record Letter {
    private value: U32
}

# Constructor form works with private fields
preset LETTER_A: Letter = Letter(value: 0x41)

entity Counter {
    private var count: S32
}

# Same for entities
let counter = Counter(count: 0)
```

## Code Organization

### Entry Point

The `start` routine must return `Blank` (nothing) - no return type or return statement needed:

```razorforge
# ✅ GOOD - No return type, no return value
routine start() {
    show("Hello, RazorForge!")
}

# ❌ BAD - Entry point should not return meaningful values
routine start() {
    return 0  # Don't return exit codes
}

# ❌ BAD - Entry point should not return values
routine start() {
    return "Done"
}
```

**Rationale:** Entry points represent application lifecycle, not computation. Exit codes and error handling should use
exceptions or logging, not return values.

**Note:** The `start` routine is always crash-capable by default. You don't need the `!` suffix or any attributes:

```razorforge
routine start() {
    throw FatalError("Initialization failed")
}
```

### File Structure

Files should follow this order with **one blank line between sections**:

```razorforge
namespace MyNamespace

import Collections.[List, Dict]
import Text.Text

# ... declarations ...
```

**Rules:**

1. **Namespace first** (optional) - Must be the first declaration if present
2. **One blank line** - Between namespace and imports
3. **Imports next** - All imports grouped together
4. **One blank line** - Between imports and code
5. **Declarations** - Types, routines, constants, etc.

```razorforge
# ✅ GOOD - Proper spacing
namespace MyApp

import Collections.List
import Text.Text

public record Config {
    # ...
}

# ❌ BAD - No blank lines
namespace MyApp
import Collections.List
import Text.Text
public record Config {
    # ...
}

# ❌ BAD - Extra blank lines
namespace MyApp


import Collections.List


public record Config {
    # ...
}
```

### Module Imports

Use `.` to access types within a namespace:

```razorforge
import Collections.[List, Dict]
import Text.Text
import ErrorHandling.Result
```

### Type and Method Declaration

**Methods MUST be declared outside type scope.** In-scope methods are not supported:

```razorforge
# ✅ GOOD - Type shows structure, methods declared separately
public entity List<T> {
    private var buffer: Snatched<T>
    private var count: UAddr
    public var capacity: UAddr
}

routine List<T>.add_last(value: T) {
    # Implementation
}

routine List<T>.remove_last!() -> T {
    # Implementation
}

# ❌ BAD - In-scope methods not allowed
public entity List<T> {
    private var buffer: Snatched<T>
}
routine List.add_last(value: T) {  # ❌ Compile Error
        # ...
    }
```

**Benefits:**

1. **Consistency** - Internal methods and extension methods use identical syntax
2. **Multi-file organization** - Methods can be naturally split across files
3. **Cleaner types** - Type definitions focus on data structure
4. **No indentation nesting** - Methods at top level, easier to read
5. **Access control clarity** - Access modifiers on methods are unambiguous

**Multi-file example:**

```razorforge
# File: stdlib/Collections/List.rf
public entity List<T> {
    private var buffer: Snatched<T>
    internal var count: UAddr
}

routine List<T>.add_last(value: T) {
    # Core method
}

# File: stdlib/Collections/List.Algorithms.rf
namespace Collections  # Same namespace

routine List<T>.sort() requires T follows Comparable {
    # Algorithm method in separate file
}
```

### Initialization

Use `__create__` for constructors (declared outside type scope):

```razorforge
entity Person {
    var name: Text
    var age: S32
}

routine Person.__create__(name: Text, age: S32) {
    me.name = name
    me.age = age
}

let person = Person(name: "Alice", age: 30)
```

### Destruction

Use `__destroy__` for destructors (declared outside type scope):

```razorforge
entity FileHandle {
    var fd: CInt
}

routine FileHandle.__create__(path: Text) {
    me.fd = open(path.as_cstr())
}

private routine FileHandle.__destroy__() {
    close(me.fd)
}

# Usage
let file = FileHandle("data.txt")  # Calls FileHandle.__create__
# ... use file ...
# file goes out of scope → __destroy__() called
```

### No Single-Line Branches

Always use braces with proper block syntax:

```razorforge
# ❌ WRONG - No braces (not allowed, unlike C/C++/Rust)
if condition
    do_something()

# ❌ WRONG - Single line
if condition { do_something() }

# ✅ RIGHT - Braces with block
if condition {
    do_something()
}
```

### Method Chaining for Conversions

Single-argument constructors can be called using method-chain syntax:

```razorforge
let data = List<S32>()
let shared = data.share()  # Convert to Shared<List<S32>>
let text = "42"
let num = text.S32!()         # Parse to S32 (method-chain style)
let num2 = S32!("42")         # Traditional style (equivalent)
```

**Exceptions (NOT chainable):**

- Multi-argument constructors - use traditional call syntax
- `common` routines - no receiver (`me`), must use `Type.method()` syntax

```razorforge
# Single-argument constructors chain naturally
let num = "42".S32!()  # ✅ Works

# Multi-argument constructors use traditional syntax
let hex = S32!(from: "FF", base: 16)  # ✅ Traditional call

# Or with intermediate variable in a chain
let trimmed = input.trim()
let hex = S32!(from: trimmed, base: 16)
```

### Fluent conversion chains (single-argument only):

```razorforge
# Chain with multiple elements - each on its own line
let result = "42"
    .S32!()
    .F64!()
```

### Method Chain Indentation

For longer chains, break after the initial expression and indent subsequent chain elements by one level. Field access (
`.field`) counts as part of the chain:

```razorforge
# ✅ GOOD - Each chain element on its own line, one indent deeper
me.tree_max_level = me
    .member_count
    .F64()
    .log2!()
    .ceil()
    .U64()

# ✅ GOOD - Starting from a variable
let normalized = raw_input
    .trim()
    .to_lower()
    .replace(old: " ", new: "_")

# ✅ GOOD - Field access is part of the chain
let score = player
    .stats
    .current_level
    .experience_points
    .F64()
    .sqrt()

# ❌ BAD - No indentation
let result = value
.method1()
.method2()

# ❌ BAD - Inconsistent indentation
let result = value
    .method1()
        .method2()
    .method3()

# ❌ BAD - Too deep indentation
let result = value
        .method1()
        .method2()
```

### When to Break Chains

If a chain has more than one element, put each element on its own line:

```razorforge
# ✅ GOOD - Chain length > 1, each on its own line
let doubled = value
    .abs()
    .F64()

# ✅ GOOD - Single element, no need to break
let absolute = value.abs()

# ❌ BAD - Multiple chain elements on one line
let doubled = value.abs().F64()

# ✅ GOOD - Longer chains
let processed = data
    .filter(x => x > 0)
    .select(x => x * 2)
    .take(count: 10)
    .List()
```

See [RazorForge Routines - Method-Chain Style Constructors](RazorForge-Routines.md#method-chain-style-constructors) for
more details.

## routine Documentation

Use `###` for documentation:

```razorforge
### Calculate the factorial of a number
###
### Args:
###   n: The number to calculate factorial for
###
### Returns:
###   The factorial of n
###
### Example:
###   factorial(5)  # Returns 120
routine factorial(n: S32) -> S32 {
    if n <= 0 {
        # n <= 0 is true, the value is always 1
        return 1
    }
    return n * factorial(n - 1)
}
```

## Indentation

### Standard: 4 Spaces

```razorforge
routine process() {
    for item in items {        # 4 spaces
        if item.valid {        # 8 spaces
            process(item)      # 12 spaces
        }
    }
}
```

### Why 4 Spaces?

- **Readability**: Clear visual hierarchy
- **IDE support**: Well-supported by all editors
- **Balance**: Not too shallow (2), not too deep (8)
- **Consistency with Suflae**: Same indentation rules

### Consistency Rules

```razorforge
# If first indented line uses spaces, entire file must use spaces
# If first indented line uses tabs, entire file must use tabs

# Mixing is an ERROR
routine bad_example() {
    line_one()     # 4 spaces
	line_two()     # Tab - ERROR!
}
```

### Line Length Limit

**Lines should not exceed 80 characters** where practical:

```razorforge
# ✅ GOOD - Under 80 characters
let result = calculate_total(items: order_items, tax_rate: 0.08)

# ❌ BAD - Exceeds 80 characters (should break into multiple lines)
let result = calculate_total_with_discounts_and_tax(items: order_items, base_discount: 0.10, seasonal_discount: 0.05, tax_rate: 0.08)

# ✅ GOOD - Break long lines
let result = calculate_total_with_discounts_and_tax(
    items: order_items,
    base_discount: 0.10,
    seasonal_discount: 0.05,
    tax_rate: 0.08
)
```

**When to break lines:**

- Function calls with many arguments
- Long expressions
- Chained method calls (see [Method Chain Indentation](#method-chain-indentation))
- Generic constraints (see Generics documentation)
- Long string literals (use backslash continuation - see below)

**String Literal Line Continuation:**

For long strings, use backslash (`\`) at the end of a line to continue on the next line:

```razorforge
# ✅ GOOD - Backslash continuation, no leading whitespace
let error = "Error: The connection to the database failed \
because the credentials provided were invalid or the \
server is offline."
# Result: "Error: The connection to the database failed because the credentials provided were invalid or the server is offline."

# ✅ GOOD - Error messages
stop!("The system has detected a critical failure in the \
primary cooling loop. Initiating shutdown \
sequence immediately.")

# ❌ BAD - Leading whitespace creates extra spaces
let bad = "Error: The connection to the database failed \
          because the credentials were invalid."
# Result: "Error: The connection to the database failed           because the credentials were invalid."
# (Extra spaces from indentation!)

# ❌ BAD - Exceeds 80 characters
let error = "Error: The connection to the database failed because the credentials provided were invalid or the server is offline."
```

**String Literal Types:**

| Type        | Newlines          | Escape Sequences    | Use Case                                      |
|-------------|-------------------|---------------------|-----------------------------------------------|
| `"..."`     | Preserved as `\n` | Interpreted         | Normal strings, formatted text                |
| `"...\..."` | Removed at `\`    | Interpreted         | Long single-line strings (80-char workaround) |
| `r"..."`    | Preserved as `\n` | **NOT** interpreted | Regex, file paths, LaTeX                      |

**Examples:**

```razorforge
# Regular multi-line - newlines become \n, escapes work
let help = "Usage: program [options]
Options:
  --help\t\tShow this help"
# Result: "Usage: program [options]\nOptions:\n  --help\t\tShow this help"

# Backslash continuation - no newlines, escapes work
let error = "Error: Failed to connect to database.\t\
Check your connection settings and retry."
# Result: "Error: Failed to connect to database.\tCheck your connection settings and retry."

# Raw string - newlines become \n, backslashes are literal
let path = r"C:\Users\Alice\Documents\file.txt"
# Result: "C:\Users\Alice\Documents\file.txt"
# Note: Backslashes are literal (not interpreted as escape sequences)

# Raw string - regex patterns (no escape hell)
let pattern = r"\d+\.\d+"
# Result: "\d+\.\d+" (backslashes are literal)
```

**Escape Sequences in RazorForge:**

- `\n` - newline
- `\t` - tab
- `\\` - backslash
- `\"` - double quote
- `\xXX` - Byte value (Bytes literals only)
- `\uXXXXXXXX` - Unicode code point (up to 8 hex digits, Text)

**Recommendation:**

- Use **backslash continuation** for long error messages, SQL queries, etc.
- Use **raw strings** for Windows paths, regex patterns, LaTeX, etc.
- Use **regular strings** for normal multi-line output (help text, formatted output)
- **Do not indent continuation lines** - place text immediately after `\` to avoid extra spaces

**Other Exceptions:**

- URLs or file paths in comments
- Import statements (but prefer multiple imports over one long line)

## Pattern Matching

Pattern matching is the ONLY place where single-line syntax is allowed, using `=>`:

### Single-Line Pattern Matching with `=>`

```razorforge
# Allowed for pattern matching ONLY
when value {
    is none => show("Nothing")
    is S32 i => show("Number: {i}")
    is Text t => show("Text: {t}")
    else => show("Unknown")
}

# Or with result handling
when result {
    is Crashable e => handle_error(e)
    else s => process(s)
}
```

### Multi-Line Pattern Matching

```razorforge
# Use normal block syntax for complex patterns
when data {
    is ComplexType(a, b, c) => {
        let processed = transform(a, b)
        let combined = merge(processed, c)
        return combined
    }
    is SimpleType s => return s * 2  # Can mix styles
}
```

## Inline Conditionals

### No Nesting Allowed

The `if-then-else` expression form must NOT be nested:

```razorforge
# ✅ GOOD - Single level
let status = if count > 0 then "active" else "empty"
let max = if a > b then a else b

# ❌ BAD - Nested inline conditionals
let result = if x > 0 then
    (if y > 0 then "both positive" else "x positive")
else
    "x not positive"

# ❌ BAD - Direct nesting without parentheses
let x = if a > 0 then if a < 0 then -1 else 0 else 1

# ❌ BAD - Nesting even with parentheses (still hard to read)
let x = if a > 0 then (if a < 0 then -1 else 0) else 1

# ✅ GOOD - Use statement form for complex logic
let result = if x > 0 {
    if y > 0 {
        "both positive"
    } else {
        "x positive"
    }
} else {
    "x not positive"
}

# ✅ GOOD - Use when statement for multiple conditions
let result = when {
    x > 0 and y > 0 => "both positive"
    x > 0 => "x positive"
    else => "x not positive"
}

# ✅ GOOD - Use statement form
let x = {
    if a > 0 {
        if a < 0 {
            -1
        } else {
            0
        }
    } else {
        1
    }
}
```

**Rationale:** Nested inline conditionals are hard to read and maintain. Use statement-form `if` or `when` expressions
for complex conditional logic.

**Key Point:** Even with parentheses, nested inline conditionals reduce readability and should be avoided. The compiler
should reject these patterns.

### No Block Syntax

`if-then-else` expressions can only contain single expressions, NOT blocks:

```razorforge
# ❌ BAD - Cannot use blocks in inline conditional
let y = if condition then {
    let temp = compute()
    temp * 2
} else {
    default_value
}

# ✅ GOOD - Use statement form for blocks
let y = if condition {
    let temp = compute()
    temp * 2
} else {
    default_value
}
```

---

## Scoped Access Patterns

### Variable Naming

Use **short, clear names** for scoped variables:

```razorforge
# Good - short and clear
viewing node as n {
    show(n.value)
}

hijacking buffer as buf {
    buf.write(data)
}

seizing shared as s {
    s.value = 100
}

inspecting shared as o {
    show(o.value)
}

# Avoid - too verbose
viewing node as viewed_node {
    show(viewed_node.value)
}
```

### Syntactic Sugar for Multiple Scopes

You can combine multiple scoped access patterns on one line:

```razorforge
# Syntactic sugar - all on one line
viewing a as av, hijacking b as bh, viewing c as cv {
    # do something!
}

# Equivalent to nested scopes
viewing a as av {
    hijacking b as bh {
        viewing c as cv {
            # do something!
        }
    }
}
```

### When to Use Each Pattern

- **`viewing`** - Read-only access, token can be copied/aliased
- **`hijacking`** - Exclusive write access, unique token (cannot be copied)
- **`inspecting`** - Multi-threaded read-only (requires `Shared<T, MultiReadLock>`)
- **`seizing`** - Multi-threaded exclusive write (requires `Shared<T, Policy>`)

### Nesting Scopes

Limit nesting depth for readability:

```razorforge
# Avoid deep nesting
viewing a as av {
    hijacking b as bh {
        viewing c as cv {  # Getting too deep
            seizing d as ds {  # Too deep!
                # ...
            }
        }
    }
}

# Prefer extracting to helper routines
routine process_inner(c: Viewed<C>, d: Shared<D, Mutex>) {
    viewing c as cv, seizing d as ds {
        # Logic here
    }
}

# Even better, you can line them up!
viewing a as av, hijacking b as bh {
    process_inner(c, d)  # Better
}
```

## Danger Zone

For unsafe operations, always document WHY the code is safe.

See [RazorForge Danger Blocks](RazorForge-Danger-Blocks.md) for full documentation.

### Always Comment Safety Invariants

```razorforge
# Good - explains safety
danger! {
    # SAFETY: Pointer is guaranteed valid by hardware memory map
    let ptr = buffer.snatch()
    write_to_hardware(ptr.reveal_as<U8>())
}

# Bad - no explanation
danger! {
    let ptr = buffer.snatch()
    write_to_hardware(ptr.reveal_as<U8>())
}
```

## Lambda Expressions

### Single-Expression Only

Lambdas must be **single-expression only**. Multiline lambdas are not supported:

```razorforge
# ✅ RIGHT - Single expression lambda
let double = x => x * 2               # Parentheses optional for single param
let sum = (a, b) => a + b             # Parentheses required for multiple params
items.select(x => x + 1)
items.where(x => x > 0)

# ❌ WRONG - Multiline lambda (NOT SUPPORTED)
let process = x => {
    let temp = x * 2
    return temp + 1
}
```

### Why No Multiline Lambdas?

1. **Trailing brace problem** – Creates ugly, hard-to-read code
2. **Named arguments** – RazorForge strongly recommends named arguments for multi-parameter routines, which makes inline
   multiline lambdas even more hideous
3. **Readability** – Complex logic deserves a named function with proper documentation

### Use Named Functions Instead

```razorforge
# ❌ BAD - Complex inline lambda (if it were allowed)
# Together with named argument enforcement, it looks really ugly!
process_data(
    source: get_data(),
    transformer: (item) => {
        let cleaned = item.trim()
        return cleaned.to_upper()
    },
    error_handler: (err) => {
        show(err)
    }
)

# ✅ GOOD - Named functions
routine transform(item: Text) -> Text {
    let cleaned = item.trim()
    return cleaned.to_upper()
}

routine handle_error(err: Error) {
    show(err)
}

process_data(source: get_data(), transformer: transform, error_handler: handle_error)
```

## Named Arguments

### REQUIRED for 2+ Parameters (Compile Error)

For routines with 2 or more parameters, named arguments are **REQUIRED** - positional arguments are a **compile error**:

```razorforge
# ❌ COMPILE ERROR - Positional arguments for 2+ parameters
create_user("Alice", 30, true, "admin")  # CE: Named arguments required

# ✅ CORRECT - Named arguments required for 2+ parameters
create_user(name: "Alice", age: 30, active: true, role: "admin")

# ✅ OK - Single parameter doesn't require naming
show("Hello")
items.select((x) => x * 2)

# ✅ OK - Varargs are positional, other parameters must be named
format_list(1, 2, 3, separator: ", ")
```

### Exceptions (No Naming Required)

1. **Single-parameter routines** - Naming optional
2. **Varargs parameters** - Always positional (but other params after must be named)
3. **Lambdas** - Parameters passed to higher-order functions

### Why Named Arguments Are Enforced?

1. **Self-documenting** – Clear what each argument means at call site
2. **Refactoring-safe** – Parameter order changes don't break call sites
3. **Prevents bugs** – Can't accidentally swap arguments of same type
4. **Consistency** – One clear way to call multi-parameter routines

### Examples

```razorforge
# ✅ Constructor with multiple fields
let point = Point(x: 10.0, y: 20.0)

# ❌ CE - positional not allowed
# let bad_point = Point(10.0, 20.0)  # COMPILE ERROR

# ✅ Method calls with multiple parameters
rect.resize(width: 100, height: 50)

# ❌ CE - positional not allowed
# rect.resize(100, 50)  # COMPILE ERROR

# ✅ Optional parameters can be omitted (but still named when provided)
create_window(title: "App", width: 800, height: 600)
create_window(title: "App")  # Uses default width and height
```

## Error Handling Style

### Use Prefixed Functions

The compiler automatically generates `try_`, `check_`, and `lookup_` versions of `!` routines. Never manually create
these:

```razorforge
# ❌ WRONG - Don't manually create prefixed versions
routine divide!(a: S32, b: S32) -> S32 { ... }
routine try_divide(a: S32, b: S32) -> Maybe<S32> { ... }  # DON'T DO THIS

# ✅ RIGHT - Just define the ! routine, compiler generates the rest
routine divide!(a: S32, b: S32) -> S32 {
    if b == 0 {
        throw DivisionByZero()
    }
    return a // b
}

# Compiler automatically generates:
# - try_divide(a: S32, b: S32) -> Maybe<S32>
# - check_divide(a: S32, b: S32) -> Result<S32> (if only throw keyword is present)
# - lookup_divide(a: S32, b: S32) -> Lookup<S32> (if both throw and absent keywords are present)
```

### Pattern Match Unhappy Path First (Enforced)

The compiler enforces unhappy-path-first ordering for `Result<T>` and `Lookup<T>`. The required order is:

**Specific Errors → Crashable → `none` → Value**

#### Result<T> Ordering

```razorforge
# ✅ Correct - specific errors, then Crashable, then value
when check_parse(input) {
    is ParseError e => handle_parse(e)
    is ValidationError e => handle_validation(e)
    is Crashable e => handle_any(e)    # Catch-all error must be last error branch
    else v => process(v)               # Value must be last
}

# ✅ Correct - simple case
when check_parse(input) {
    is Crashable e => return handle_error(e)
    else value => process(value)
}

# ❌ Compile Error - value before error
when check_parse(input) {
    is S32 value => process(value)
    is Crashable e => handle_error(e)  # Error: errors must come before value
}

# ❌ Compile Error - Crashable before specific error (unreachable code)
when check_parse(input) {
    is Crashable e => handle_any(e)    # Error: Crashable must be last error branch
    is ParseError e => handle_parse(e) # This would be unreachable!
    else v => process(v)
}
```

#### Lookup<T> Ordering

```razorforge
# ✅ Correct - errors, then none, then value
when lookup_user(id) {
    is DatabaseError e => handle_db_error(e)
    is Crashable e => handle_error(e)  # Catch-all error
    is none => handle_not_found()      # Absent case
    else u => process(u)               # Value must be last
}

# ❌ Compile Error - none after value
when lookup_user(id) {
    is Crashable e => handle_error(e)
    else u => process(u)
    is none => handle_not_found()      # Error: none must come before value
}

# ❌ Compile Error - value before none
when lookup_user(id) {
    is Crashable e => handle_error(e)
    is User u => process(u)            # Error: value must come after none
    is none => handle_not_found()
}
```

#### Maybe<T> - No Enforcement

`Maybe<T>` has only two branches (`none | T`), so ordering is not enforced:

```razorforge
# Both are acceptable for Maybe<T>
when try_get(key) {
    is none => handle_missing()
    else v => process(v)
}
```

### Name `!` Routines Clearly

The `!` suffix should describe what can go wrong:

```razorforge
# ✅ GOOD - Clear what can crash
routine get_item!(index: S32) -> Item { ... }      # Out of bounds
routine parse!(text: Text) -> S32 { ... }          # Invalid format
routine open!(path: Text) -> File { ... }          # File not found

# ❌ BAD - Unclear failure mode
routine do_thing!() -> Result { ... }              # What fails?
```

## Scoped Access Style

### Avoid Scoped Access for Inlinable Operations

Don't use `viewing`/`hijacking` for simple, one-line operations:

```razorforge
# ❌ WRONG - Overkill for simple read
viewing data as d {
    return d.count
}

# ✅ RIGHT - Just access directly if inlinable
return data.count

# ❌ WRONG - Overkill for simple write
hijacking buffer as b {
    b.clear()
}

# ✅ RIGHT - Direct call
buffer.clear()
```

### Use Scoped Access for Multi-Step Operations

```razorforge
# ✅ RIGHT - Multiple operations need scoped access
hijacking buffer as b {
    b.clear()
    b.append(header)
    b.append(body)
    b.finalize()
}
```

## Design Rationale

### Why Explicit Memory Management?

RazorForge targets **high-performance applications** and **hardware-constrained environments** where:

- Every allocation matters
- GC pauses are unacceptable
- Memory layout must be explicit
- Developers need full control

### Why Scoped Access Patterns?

Scoped access (`viewing`/`hijacking`/`inspecting`/`seizing`) exists to:

- **Remove lifetime annotations** – No need for Rust-style `'a` lifetimes
- **Prevent token leaks** – Tokens are scope-bound and cannot escape
- **Make access explicit** – Clear where data is being accessed
- **Automatic cleanup** – Locks released, access ends at scope exit

### Why Three Memory Spaces?

The three memory spaces (`temporary`, `persistent`, `dynamic`) reflect **hardware reality**:

- **Temporary (Stack)**: Fast, automatic, for local variables
- **Persistent (Global)**: Fixed location, for global state, battery-backed RAM
- **Dynamic (Heap)**: Flexible allocation, for runtime-sized data

This matches actual hardware memory mapping and allows:

- Bare-metal programming (KB of RAM)
- OS-symbiotic mode (GB of RAM)
- Everything in between

### Why Tokens Invalidate Sources?

When creating handles (`.share()`, `.track()`), the source is invalidated to:

- **Prevent aliasing bugs** – Can't accidentally use both source and token
- **Clear ownership** – Explicit transfer of responsibility
- **Compile-time safety** – Compiler enforces single owner

Exception: Scoped access doesn't invalidate because tokens are temporary and can't escape.

## Text Formatting

### Masking Specifiers

Built-in masking support for sensitive data in format strings:

| Specifier | Meaning               | Example          | Output                           |
|-----------|-----------------------|------------------|----------------------------------|
| `*`       | Mask with same length | `f"{secret:*}"`  | `"*****"` (if secret is 5 chars) |
| `*n`      | Mask with n asterisks | `f"{secret:*6}"` | `"******"`                       |

#### Examples

```razorforge
let password = "hunter2"
let ssn = "123-45-6789"
let pin = 9876

f"{password:*}"         # "*******" (7 chars)
f"{ssn:*}"              # "***********" (11 chars)
f"{pin:*}"              # "****" (4 digits)

f"{password:*3}"        # "***"
f"{ssn:*8}"             # "********"
```

#### Combining with Other Specifiers

```razorforge
# Mask + variable name
f"{password:*|=}"       # "password=*******"
f"{pin:*4|=}"           # "pin=****"

# Mask + alignment
f"{secret:*| >10}"      # "     *****" (if secret is 5 chars)
```

#### Use Cases

```razorforge
# Logging sensitive data
log(f"User login: {username:=} {password:*|=}")
# "User login: username=alice password=*******"

# Debug with partial masking
routine to_debug() -> Text {
    return f"User(name: {me.name}, password: {me.password:*})"
}
# "User(name: Alice, password: ********)"

# Fixed-width masking for consistent output
f"SSN: {ssn:*4}"        # "SSN: ****"
f"PIN: {pin:*4}"        # "PIN: ****"
```

#### Complete Specifier Table

| Category       | Specifier | Meaning               | Example        | Output                  |
|----------------|-----------|-----------------------|----------------|-------------------------|
| **Decimal**    | `Dn`      | n digits after point  | `f"{pi:D2}"`   | `"3.14"`                |
| **Scientific** | `En`      | Scientific, n digits  | `f"{big:E3}"`  | `"1.234e+10"`           |
|                | `EX`      | Exact scientific      | `f"{val:EX}"`  | `"1.23456789e+05"`      |
| **Hex Power**  | `HP`      | Hex power (fN/dN)     | `f"{val:HP}"`  | `"0x1.921fb54p+1"`      |
| **Base**       | `b`       | Binary                | `f"{255:b}"`   | `"11111111"`            |
|                | `o`       | Octal                 | `f"{255:o}"`   | `"377"`                 |
|                | `h`       | Hex lowercase         | `f"{255:h}"`   | `"ff"`                  |
|                | `H`       | Hex uppercase         | `f"{255:H}"`   | `"FF"`                  |
| **Align**      | `c>n`     | Right justify         | `f"{42: >5}"`  | `"   42"`               |
|                | `c<n`     | Left justify          | `f"{42: <5}"`  | `"42   "`               |
|                | `c^n`     | Center                | `f"{42: ^5}"`  | `" 42  "`               |
| **Sign**       | `+`       | Always show sign      | `f"{42:+}"`    | `"+42"`                 |
| **Mask**       | `*`       | Mask with same length | `f"{pwd:*}"`   | `"*****"`               |
|                | `*n`      | Mask with n asterisks | `f"{pwd:*6}"`  | `"******"`              |
| **Debug**      | `!d`      | Debug print           | `f"{obj:!d}"`  | `"Point(x: 10, y: 20)"` |
| **Name**       | `=`       | Variable name + value | `f"{count:=}"` | `"count=42"`            |

### Debug vs Display Formatting

Debug format uses constructor-style syntax, consistent with RazorForge's constructor conventions:

```razorforge
# Debug format uses constructor syntax
Point(x: 10, y: 20)

# NOT Rust-style struct literals
# Point { x: 10, y: 20 }  # Wrong
```

#### Default `to_text` vs `to_debug`

| Method     | Default Visibility        | Shows           |
|------------|---------------------------|-----------------|
| `to_text`  | public, internal          | "Public" fields |
| `to_debug` | public, internal, private | All fields      |

```razorforge
entity User {
    public var name: Text
    internal var age: S32
    private var password_hash: Text
}

let user = User(name: "Alice", age: 30, password_hash: "abc123")

f"{user}"       # to_text: "User(name: Alice, age: 30)"
f"{user:!d}"    # to_debug: "User(name: Alice, age: 30, password_hash: abc123)"
```

#### Custom Override

```razorforge
entity User {
    public var name: Text
    private var password_hash: Text

    # Custom to_text - show only what you want
    routine to_text() -> Text {
        return f"User({me.name})"
    }

    # Custom to_debug - maybe mask sensitive data
    routine to_debug() -> Text {
        return f"User(name: {me.name}, password_hash: [REDACTED])"
    }
}

let user = User(name: "Alice", password_hash: "abc123")

f"{user}"       # "User(Alice)"
f"{user:!d}"    # "User(name: Alice, password_hash: [REDACTED])"
```

#### Summary

| Aspect         | `to_text`                     | `to_debug`                    |
|----------------|-------------------------------|-------------------------------|
| Used by        | `f"{value}"`                  | `f"{value:!d}"`               |
| Default fields | public, internal              | All including private         |
| Format         | `Typename(field: value, ...)` | `Typename(field: value, ...)` |
| Customizable   | Yes                           | Yes                           |

## Attribute Placement

Attributes should be on their own line, above the element they modify. This is a **style recommendation**, not enforced
by the compiler.

| Element   | Recommended Style                            |
|-----------|----------------------------------------------|
| Routine   | Attribute on line above                      |
| Parameter | Multiline, attribute on line above parameter |
| Field     | Attribute on line above field                |

### Routines

```razorforge
# ✅ Recommended
@crash_only
routine internal_op!(value: S32) -> S32 {
    ...
}

# ⚠️ Valid but not recommended
@crash_only routine internal_op!(value: S32) -> S32 { ... }
```

### Parameters

```razorforge
# ✅ Recommended
routine process(
    @erased
    handler: Callable,
    config: Config
) {
    ...
}

# ✅ Multiple attributed parameters
routine dispatch(
    @erased
    source: Handler,
    @erased
    target: Handler,
    options: Options
) {
    ...
}

# ⚠️ Valid but not recommended
routine process(@erased handler: Callable, config: Config) { ... }
```

### Fields

```razorforge
# ✅ Recommended
record Config {
    @deprecated("Use 'timeout_ms' instead")
    timeout: S32
    timeout_ms: S64
}

# ⚠️ Valid but not recommended
record Config {
    @deprecated("Use 'timeout_ms' instead") timeout: S32
    timeout_ms: S64
}
```

## Empty Blocks

Empty blocks are **compile errors** in RazorForge. Use `pass` for intentionally empty blocks.

| Code                     | Result          |
|--------------------------|-----------------|
| `routine foo() { }`      | CE: Empty block |
| `routine foo() { pass }` | Valid           |
| `if cond { }`            | CE: Empty block |
| `if cond { pass }`       | Valid           |
| `while cond { }`         | CE: Empty block |
| `while cond { pass }`    | Valid           |
| `else value => {}`       | CE: Empty block |
| `else value => pass`     | Valid           |

### Examples

```razorforge
# ❌ CE: Empty block
routine placeholder() { }
if condition { }
while waiting { }
else value => {}

# ✅ Use pass
routine placeholder() {
    pass
}
if condition {
    pass
}
while waiting {
    pass
}
else value => pass
```

This forces intentionality — no accidental empty blocks, no "TODO" code that silently does nothing.

### Style Summary

| Situation                               | Recommendation                   | Enforced? |
|-----------------------------------------|----------------------------------|-----------|
| Routine has attribute                   | Attribute on line above          | Style     |
| Parameter has attribute                 | Multiline, attribute above param | Style     |
| Parameters > 3                          | One per line                     | Style     |
| Empty block                             | Use `pass`                       | **CE**    |
| `else` not last in pattern              | Bad order                        | **CE**    |
| Missing `is Crashable` in Result/Lookup | Incomplete match                 | **CE**    |
