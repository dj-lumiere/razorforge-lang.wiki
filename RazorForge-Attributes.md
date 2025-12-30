# Attributes in RazorForge

## Overview

Attributes in RazorForge provide metadata and modify behavior of declarations. They are prefixed with `@` and can be
applied to routines, types, fields, and other declarations.

---

## Attribute Syntax

### Simple Attributes

```razorforge
@attribute_name
routine example() { }
```

### Attributes with Parameters

```razorforge
@config(target_os: "windows")
routine windows_only() { }

@config(feature: "debug")
routine debug_only() { }
```

### Allowed Attribute Values

Attribute arguments must be **compile-time constants**:

| Value Type      | Example          | Description             |
|-----------------|------------------|-------------------------|
| String literal  | `"windows"`      | Text or bytes literal   |
| Number literal  | `42`, `3.14`     | Any numeric literal     |
| Boolean literal | `true`, `false`  | Boolean constants       |
| Identifier      | `SomeEnum.Value` | Preset or choice member |

```razorforge
# Valid attribute values
@config(target_os: "linux")           # String
@buffer_size(1024)                    # Number
@enabled(true)                        # Boolean
@level(LogLevel.Debug)                # Identifier (choice member)

# NOT valid - expressions not allowed
# @buffer_size(1024 * 4)              # Arithmetic
# @name(get_name())                   # Function call
```

### Compound Attributes

Multiple modifiers in a single attribute using `@[...]`:

```razorforge
@[readonly, crash_only]
routine foo!() -> S32 {
    return 42
}
```

---

## Routine Attributes

### `@crash_only`

Prevents the compiler from generating safe variants (`try_`, `check_`, `lookup_`) for failable routines:

```razorforge
# Without @crash_only, compiler generates:
# - try_divide(a, b) -> Maybe<S32>
# - check_divide(a, b) -> Result<S32>
routine divide!(a: S32, b: S32) -> S32 {
    if b == 0 {
        throw DivisionByZeroError()
    }
    return a // b
}

# With @crash_only, no variants are generated
@crash_only
routine internal_divide!(a: S32, b: S32) -> S32 {
    if b == 0 {
        throw DivisionByZeroError()
    }
    return a // b
}
```

Use `@crash_only` for internal operations where you don't want to expose safe variants to callers.

### `@readonly`

Marks a routine as read-only. The compiler rejects any mutation of `me` inside the routine body (field writes, or calls
that require mutable access).

```razorforge
@readonly
public routine Account.balance() -> Decimal {
    return Decimal(me.balance_cents) / 100
}
```

### `@writable`

Marks a routine as mutating. Use this to make intent explicit when a routine writes to `me`.

```razorforge
@writable
public routine Account.deposit(amount: S64) {
    me.balance_cents = me.balance_cents + amount
}
```

### `@prelude`

Marks a routine or type as part of the prelude - automatically available everywhere **without import and without
namespace qualification**.

```razorforge
# In stdlib/Console.rf
namespace Console

@prelude
routine Console.show(value: Text) { ... }

@prelude
routine Console.get_line() -> Text { ... }

@prelude
routine Console.get_word() -> Text { ... }

# Not in prelude - requires import
routine Console.set_color(color: Color) { ... }
```

```razorforge
# In user code - @prelude routines work without import or qualification
routine start() {
    show("Hello!")              # ✅ @prelude - no import, no Console. prefix
    let name = get_line()       # ✅ @prelude - just call directly
    let word = get_word()       # ✅ @prelude - just call directly

    # set_color(Red)            # ❌ ERROR - not @prelude, needs import
}
```

**Even if you import the namespace, @prelude items are used WITHOUT the namespace prefix:**

```razorforge
import Console  # For non-@prelude items

routine start() {
    show("Hello!")           # @prelude - still no Console. prefix
    Console.set_color(Red)   # Non-@prelude - needs import, should use prefix

    # Or call without prefix after import (unqualified):
    set_color(Red)           # Also works after import
}
```

Use `@prelude` for fundamental operations that should be universally accessible, like I/O primitives.

### `@reflectable`

Marks a type for runtime reflection support. In RazorForge, reflection is opt-in - you must mark types with
`@reflectable` to enable runtime introspection.

```razorforge
import Runtime/Reflection

@reflectable
entity User {
    name: Text
    age: S32
}

routine inspect_user(user: User) {
    let type_name = Reflection.get_type_name(user)
    let fields = Reflection.get_serializable_fields(user)
    show(f"Type: {type_name}, Fields: {fields.count()}")
}
```

**Without @reflectable:**

```razorforge
entity Person {  # No @reflectable
    name: Text
}

let p = Person(name: "Alice")
# Reflection.get_type_name(p)  # Throws ReflectionNotSupportedError
```

**Cost:**

- Small memory overhead: Adds type metadata pointer to each instance
- No performance cost unless reflection is actually used
- Generated metadata includes: type name, field names/types, method signatures

**When to use:**

- Serialization/deserialization (JSON, binary formats)
- ORM and database mapping
- Generic debugging tools
- Plugin systems that inspect types at runtime

#### Implicit `@crash_only` Behavior

Routines that contain calls to unrecoverable intrinsics are implicitly treated as `@crash_only`:

| Intrinsic                      | Purpose                         | Error Type                |
|--------------------------------|---------------------------------|---------------------------|
| `stop!(message?)`              | User-initiated termination      | `UserTerminationError`    |
| `breach!(message?)`            | Logic breach (unreachable code) | `LogicBreachedError`      |
| `verify!(condition, message?)` | Assertion/verification failure  | `VerificationFailedError` |

These intrinsics represent unrecoverable errors that cannot be safely wrapped in `try_`/`check_`/`lookup_` variants:

```razorforge
# No need for @crash_only - implicitly applied due to breach!()
routine unreachable_code!(value: S32) -> S32 {
    when value {
        0 => return 0
        1 => return 1
        else => breach!("unexpected value")
    }
}

# No need for @crash_only - implicitly applied due to verify!()
routine must_be_positive!(value: S32) -> S32 {
    verify!(value > 0, "value must be positive")
    return value
}
```

---

## Conditional Compilation

### `@config(...)`

Compile code conditionally based on target platform or features:

```razorforge
@config(target_os: "windows")
routine get_config_path() -> Text {
    return "C:\\Program Files\\MyApp\\config.toml"
}

@config(target_os: "linux")
routine get_config_path() -> Text {
    return "/etc/myapp/config.toml"
}

@config(target_os: "macos")
routine get_config_path() -> Text {
    return "~/Library/Application Support/MyApp/config.toml"
}
```

#### Available Configuration Options

| Option        | Values                            | Description             |
|---------------|-----------------------------------|-------------------------|
| `target_os`   | `"windows"`, `"linux"`, `"macos"` | Target operating system |
| `target_arch` | `"x86_64"`, `"aarch64"`, `"x86"`  | Target architecture     |
| `feature`     | User-defined feature names        | Feature flags           |

#### Feature Flags

```razorforge
@config(feature: "debug")
routine debug_log(msg: Text) {
    show(f"[DEBUG] {msg}")
}

@config(feature: "metrics")
routine record_metric(name: Text, value: F64) {
    metrics_system.record(name, value)
}
```

---

## Intrinsic Calls

### `@intrinsic.*`

Low-level compiler intrinsics for direct LLVM operations (requires `danger!` block):

```razorforge
danger! {
    # Arithmetic
    let sum = @intrinsic.add<i32>(a, b)
    let diff = @intrinsic.sub<i32>(a, b)
    let product = @intrinsic.mul<i32>(a, b)

    # Wrapping arithmetic
    let wrapped = @intrinsic.add.wrapping<i32>(a, b)

    # Saturating arithmetic
    let saturated = @intrinsic.add.saturating<i32>(a, b)

    # Overflow detection
    let (result, overflow) = @intrinsic.add.overflow<i32>(a, b)

    # Comparisons
    let is_equal = @intrinsic.icmp.eq<i32>(a, b)
    let is_less = @intrinsic.icmp.slt<i32>(a, b)

    # Bitwise
    let anded = @intrinsic.and<i32>(a, b)
    let ored = @intrinsic.or<i32>(a, b)
    let shifted = @intrinsic.shl<i32>(a, 2_u32)

    # Type conversions
    let extended = @intrinsic.sext<i32, i64>(value)
    let truncated = @intrinsic.trunc<i64, i32>(value)
    let float_val = @intrinsic.sitofp<i32, double>(int_val)
    let int_val = @intrinsic.fptosi<double, i32>(float_val)

    # Bit manipulation
    let bits = @intrinsic.ctpop<i32>(value)      # Count ones
    let lz = @intrinsic.ctlz<i32>(value)         # Leading zeros
    let tz = @intrinsic.cttz<i32>(value)         # Trailing zeros
    let reversed = @intrinsic.bitreverse<i32>(value)
    let swapped = @intrinsic.bswap<i32>(value)

    # Math
    let sqrt_val = @intrinsic.sqrt<double>(x)
    let abs_val = @intrinsic.fabs<double>(x)
    let sin_val = @intrinsic.sin<double>(x)
    let cos_val = @intrinsic.cos<double>(x)

    # Bitcast (reinterpret bits)
    let bits = @intrinsic.bitcast<float, i32>(float_val)
}
```

### `@native.*`

Native library function calls (requires `danger!` block):

```razorforge
danger! {
    let handle = @native.rf_bigdec_new()
    @native.rf_bigdec_set_i64(handle, 42)
    @native.rf_bigdec_free(handle)
}
```

---

## Documentation Attributes

### `@params`

Document parameter values:

```razorforge
### Calculates the area of a rectangle.
### @params width The width of the rectangle
### @params height The height of the rectangle
### @return The area (width * height)
routine calculate_area(width: S32, height: S32) -> S32 {
    return width * height
}
```

### `@return`

Document return value:

```razorforge
### @return Exit code (0 for success)
routine open_file!(file_dir: Text) -> S32 {
    return 0
}
```

---

## Summary

| Attribute      | Purpose                               | Applies To        |
|----------------|---------------------------------------|-------------------|
| `@prelude`     | Make item available without namespace | Routines, Types   |
| `@reflectable` | Enable runtime type introspection     | Entities, Records |
| `@crash_only`  | Suppress safe variant generation      | `!` routines      |
| `@readonly`    | Enforce read-only routine body        | Routines          |
| `@writable`    | Mark routine as mutating              | Routines          |
| `@config(...)` | Conditional compilation               | Any declaration   |
| `@[...]`       | Compound modifiers                    | Fields            |
| `@intrinsic.*` | Low-level LLVM operations             | Within `danger!`  |
| `@native.*`    | Native library calls                  | Within `danger!`  |
| `@params`      | Document parameter value              | Routines          |
| `@return`      | Document return value                 | Routines          |

## See Also

- [RazorForge Routines](RazorForge-Routines.md) - `@crash_only` attribute usage
- [RazorForge Danger Blocks](RazorForge-Danger-Blocks.md) - Intrinsic usage
- [RazorForge Control Flow](RazorForge-Control-Flow.md) - `@config` examples
- [Suflae Attributes](Suflae-Attributes.md) - Suflae version
