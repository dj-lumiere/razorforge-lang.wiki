# Attributes

## Overview

Attributes in RazorForge and Suflae provide metadata and modify behavior of declarations. They are prefixed with `@` and
can be applied to routines, types, fields, and other declarations.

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

### Compound Attributes

Multiple modifiers in a single attribute using `@[...]`:

```razorforge
@[public get, private set]
var name: Text
```

---

## Routine Attributes

### `@crash_only`

Prevents the compiler from generating safe variants (`try_`, `check_`, `find_`) for crashable routines:

```razorforge
# Without @crash_only, compiler generates:
# - try_divide(a, b) -> Maybe<s32>
# - check_divide(a, b) -> Result<s32>
routine divide!(a: s32, b: s32) -> s32 {
    if b == 0 {
        throw DivisionByZeroError()
    }
    return a // b
}

# With @crash_only, no variants are generated
@crash_only
routine internal_divide!(a: s32, b: s32) -> s32 {
    if b == 0 {
        throw DivisionByZeroError()
    }
    return a // b
}
```

Use `@crash_only` for internal operations where you don't want to expose safe variants to callers.

### `@prelude`

Marks a routine or type as part of the prelude - automatically available everywhere without import or qualification.

```razorforge
# In stdlib/Console.rf
@prelude
routine Console.show(value: Text) { ... }

@prelude
routine Console.get_line() -> Text { ... }

@prelude
routine Console.get_word() -> Text { ... }

# Not in prelude - requires qualification or import
routine Console.set_color(color: Color) { ... }
```

```razorforge
# In user code - @prelude routines are always available
routine start() {
    show("Hello!")              # Works - @prelude
    let name = get_line()       # Works - @prelude
    let word = get_word()       # Works - @prelude

    Console.set_color(Red)      # Requires qualification or import
}
```

Use `@prelude` for fundamental operations that should be universally accessible, like I/O primitives.

#### Implicit `@crash_only` Behavior

Routines that contain calls to unrecoverable intrinsics are implicitly treated as `@crash_only`:

| Intrinsic                      | Purpose                         | Error Type                |
|--------------------------------|---------------------------------|---------------------------|
| `stop!(message?)`              | User-initiated termination      | `UserTerminationError`    |
| `breach!(message?)`            | Logic breach (unreachable code) | `LogicBreachedError`      |
| `verify!(condition, message?)` | Assertion/verification failure  | `VerificationFailedError` |

These intrinsics represent unrecoverable errors that cannot be safely wrapped in `try_`/`check_`/`find_` variants:

```razorforge
# No need for @crash_only - implicitly applied due to breach!()
routine unreachable_code!(value: s32) -> s32 {
    when value {
        0 => return 0
        1 => return 1
        _ => breach!("unexpected value")
    }
}

# No need for @crash_only - implicitly applied due to verify!()
routine must_be_positive!(value: s32) -> s32 {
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
    show_line(f"[DEBUG] {msg}")
}

@config(feature: "metrics")
routine record_metric(name: Text, value: f64) {
    metrics_system.record(name, value)
}
```

---

## Visibility Attributes

### Field Visibility

```razorforge
record Person {
    public name: Text           # Accessible everywhere
    private ssn: Text           # Only within this type
    public(family) age: s32     # Accessible to subtypes
}
```

### Compound Visibility for Fields

```razorforge
entity Account {
    # Public getter, private setter
    @[public get, private set]
    var balance: Decimal

    # Family getter, private setter
    @[public(family) get, private set]
    var internal_state: s32
}
```

### Routine Visibility (Suflae)

In Suflae, visibility modifiers appear before the routine:

```suflae
entity Counter:
    var count: s32

    public routine increment():
        me.count += 1

    private routine reset():
        me.count = 0

    public(family) routine adjust(delta: s32):
        me.count += delta
```

---

## Intrinsic Calls

### `@intrinsic.*`

Low-level compiler intrinsics for direct LLVM operations:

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

Native library function calls:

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
routine calculate_area(width: s32, height: s32) -> s32 {
    return width * height
}
```

### `@return`

Document return value:

```razorforge
### @return Exit code (0 for success)
routine open_file!(file_dir: Text<letter32>) -> s32 {
    return 0
}
```

---

## Suflae Syntax

Attributes work the same in Suflae with Python-style syntax:

```suflae
@crash_only
routine internal_op!(value: s32) -> s32:
    if value < 0:
        throw ValueError("negative")
    return value

@config(target_os: "linux")
routine linux_specific():
    # Linux-only code
    pass
```

---

## Summary

| Attribute        | Purpose                          | Applies To       |
|------------------|----------------------------------|------------------|
| `@crash_only`    | Suppress safe variant generation | `!` routines     |
| `@config(...)`   | Conditional compilation          | Any declaration  |
| `public`         | Public visibility                | Fields, routines |
| `private`        | Private visibility               | Fields, routines |
| `public(family)` | Family visibility (subtypes)     | Fields, routines |
| `@[...]`         | Compound modifiers               | Fields           |
| `@intrinsic.*`   | Low-level LLVM operations        | Within `danger!` |
| `@native.*`      | Native library calls             | Within `danger!` |
| `@params`        | Document parameter value         | Routines         |
| `@return`        | Document return value            | Routines         |

## See Also

- [RazorForge Routines](RazorForge-Routines.md) - `@crash_only` attribute usage
- [RazorForge Danger Blocks](RazorForge-Danger-Blocks.md) - Intrinsic usage
- [RazorForge Control Flow](RazorForge-Control-Flow.md) - `@config` examples
