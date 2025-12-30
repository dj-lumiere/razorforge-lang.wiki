# Attributes in Suflae

## Overview

Attributes in Suflae provide metadata and modify behavior of declarations. They are prefixed with `@` and can be applied
to routines, types, fields, and other declarations.

---

## Attribute Syntax

### Simple Attributes

```suflae
@attribute_name
routine example():
    pass
```

### Attributes with Parameters

```suflae
@config(target_os: "windows")
routine windows_only():
    pass

@config(feature: "debug")
routine debug_only():
    pass
```

### Allowed Attribute Values

Attribute arguments must be **compile-time constants**:

| Value Type      | Example          | Description             |
|-----------------|------------------|-------------------------|
| String literal  | `"windows"`      | Text or bytes literal   |
| Number literal  | `42`, `3.14`     | Any numeric literal     |
| Boolean literal | `true`, `false`  | Boolean constants       |
| Identifier      | `SomeEnum.Value` | Preset or choice member |

```suflae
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

```suflae
@[readonly, crash_only]
routine foo!() -> Integer:
    return 42
```

---

## Routine Attributes

### `@crash_only`

Prevents the compiler from generating safe variants (`try_`, `check_`, `lookup_`) for failable routines:

```suflae
# Without @crash_only, compiler generates:
# - try_divide(a, b) -> Maybe<Integer>
# - check_divide(a, b) -> Result<Integer>
routine divide!(a: Integer, b: Integer) -> Integer:
    if b == 0:
        throw DivisionByZeroError()
    return a // b

# With @crash_only, no variants are generated
@crash_only
routine internal_divide!(a: Integer, b: Integer) -> Integer:
    if b == 0:
        throw DivisionByZeroError()
    return a // b
```

Use `@crash_only` for internal operations where you don't want to expose safe variants to callers.

### `@readonly`

Marks a routine as read-only. The compiler rejects any mutation of `me` inside the routine body (field writes, or calls
that require mutable access).

```suflae
@readonly
public routine Account.balance() -> Decimal:
    return Decimal(me.balance_cents) / 100
```

### `@writable`

Marks a routine as mutating. Use this to make intent explicit when a routine writes to `me`.

```suflae
@writable
public routine Account.deposit(amount: Integer):
    me.balance_cents = me.balance_cents + amount
```

### `@prelude`

Marks a routine or type as part of the prelude - automatically available everywhere **without import and without
namespace qualification**.

```suflae
# In stdlib/Console.sf
namespace Console

@prelude
routine Console.show(value: Text):
    ...

@prelude
routine Console.get_line() -> Text:
    ...

@prelude
routine Console.get_word() -> Text:
    ...

# Not in prelude - requires import
routine Console.set_color(color: Color):
    ...
```

```suflae
# In user code - @prelude routines work without import or qualification
routine start():
    show("Hello!")              # ✅ @prelude - no import, no Console. prefix
    let name = get_line()       # ✅ @prelude - just call directly
    let word = get_word()       # ✅ @prelude - just call directly

    # set_color(Red)            # ❌ ERROR - not @prelude, needs import
```

**Even if you import the namespace, @prelude items are used WITHOUT the namespace prefix:**

```suflae
import Console  # For non-@prelude items

routine start():
    show("Hello!")           # @prelude - still no Console. prefix
    Console.set_color(Red)   # Non-@prelude - needs import, should use prefix

    # Or call without prefix after import (unqualified):
    set_color(Red)           # Also works after import
```

Use `@prelude` for fundamental operations that should be universally accessible, like I/O primitives.

### Reflection in Suflae

**Note:** Unlike RazorForge, Suflae does NOT require `@reflectable` - all types are automatically reflectable because
Suflae uses garbage collection and all objects inherit from a common base.

```suflae
entity User:
    name: Text
    age: Integer

routine inspect_user(user: User):
    let type_name = Reflection.get_type_name(user)
    let fields = Reflection.get_serializable_fields(user)
    show(f"Type: {type_name}, Fields: {fields.count()}")
```

#### Implicit `@crash_only` Behavior

Routines that contain calls to unrecoverable intrinsics are implicitly treated as `@crash_only`:

| Intrinsic                      | Purpose                         | Error Type                |
|--------------------------------|---------------------------------|---------------------------|
| `stop!(message?)`              | User-initiated termination      | `UserTerminationError`    |
| `breach!(message?)`            | Logic breach (unreachable code) | `LogicBreachedError`      |
| `verify!(condition, message?)` | Assertion/verification failure  | `VerificationFailedError` |

These intrinsics represent unrecoverable errors that cannot be safely wrapped in `try_`/`check_`/`lookup_` variants:

```suflae
# No need for @crash_only - implicitly applied due to breach!()
routine unreachable_code!(value: Integer) -> Integer:
    when value:
        0 => return 0
        1 => return 1
        else => breach!("unexpected value")

# No need for @crash_only - implicitly applied due to verify!()
routine must_be_positive!(value: Integer) -> Integer:
    verify!(value > 0, "value must be positive")
    return value
```

---

## Conditional Compilation

### `@config(...)`

Compile code conditionally based on target platform or features:

```suflae
@config(target_os: "windows")
routine get_config_path() -> Text:
    return "C:\\Program Files\\MyApp\\config.toml"

@config(target_os: "linux")
routine get_config_path() -> Text:
    return "/etc/myapp/config.toml"

@config(target_os: "macos")
routine get_config_path() -> Text:
    return "~/Library/Application Support/MyApp/config.toml"
```

#### Available Configuration Options

| Option        | Values                            | Description             |
|---------------|-----------------------------------|-------------------------|
| `target_os`   | `"windows"`, `"linux"`, `"macos"` | Target operating system |
| `target_arch` | `"x86_64"`, `"aarch64"`, `"x86"`  | Target architecture     |
| `feature`     | User-defined feature names        | Feature flags           |

#### Feature Flags

```suflae
@config(feature: "debug")
routine debug_log(msg: Text):
    show(f"[DEBUG] {msg}")

@config(feature: "metrics")
routine record_metric(name: Text, value: Decimal):
    metrics_system.record(name, value)
```

---

## Documentation Attributes

### `@params`

Document parameter values:

```suflae
### Calculates the area of a rectangle.
### @params width The width of the rectangle
### @params height The height of the rectangle
### @return The area (width * height)
routine calculate_area(width: Integer, height: Integer) -> Integer:
    return width * height
```

### `@return`

Document return value:

```suflae
### @return Exit code (0 for success)
routine open_file!(file_dir: Text) -> Integer:
    return 0
```

---

## Summary

| Attribute      | Purpose                               | Applies To      |
|----------------|---------------------------------------|-----------------|
| `@prelude`     | Make item available without namespace | Routines, Types |
| `@crash_only`  | Suppress safe variant generation      | `!` routines    |
| `@readonly`    | Enforce read-only routine body        | Routines        |
| `@writable`    | Mark routine as mutating              | Routines        |
| `@config(...)` | Conditional compilation               | Any declaration |
| `@[...]`       | Compound modifiers                    | Fields          |
| `@params`      | Document parameter value              | Routines        |
| `@return`      | Document return value                 | Routines        |

**Note:** Suflae does not have `@intrinsic.*`, `@native.*`, or `@reflectable` attributes. Intrinsics and native calls
are RazorForge-only features, and all Suflae types are automatically reflectable.

## See Also

- [Suflae Routines](Suflae-Routines.md) - `@crash_only` attribute usage
- [Suflae Control Flow](Suflae-Control-Flow.md) - `@config` examples
- [RazorForge Attributes](RazorForge-Attributes.md) - RazorForge version (includes `@intrinsic`, `@native`,
  `@reflectable`)
