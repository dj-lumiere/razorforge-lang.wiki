# Pattern Matching

## Overview

RazorForge and Suflae use `when` expressions for pattern matching. The `is` keyword performs **type comparison** and
optionally binds a variable with automatic type conversion.

## The `is` Keyword

The `is` keyword checks if a value is of a specific type. When combined with a variable name, it **converts** the value
to that type for use in the branch:

```razorforge
when value {
    is Type varname => {
        # varname is now of Type, automatically converted
        varname.use_method()
    }
    else => handle_other()
}
```

**Key Points:**

- `is Type` - Just checks the type, no binding
- `is Type varname` - Checks type AND binds `varname` with automatic type conversion
- The variable is only available in that branch and is guaranteed to be of the specified type

## Reserved Function Prefixes

The following prefixes are **compiler-reserved** and cannot be used for user-defined routines:

| Prefix   | Returns     | Description                           |
|----------|-------------|---------------------------------------|
| `try_`   | `Maybe<T>`  | Operation that might not find value   |
| `check_` | `Result<T>` | Operation that might fail with error  |
| `find_`  | `Lookup<T>` | Operation that might fail OR not find |

```razorforge
# ALL of these are COMPILE ERRORS:
routine try_something() { }    # Reserved
routine check_validate() { }   # Reserved
routine find_user() { }        # Reserved

# These are OK:
routine attempt_something() { }
routine validate_input() { }
routine locate_user() { }
```

## The `!` Suffix for Crashable Routines

The `!` suffix on a routine name indicates it has the **potential to crash**. This opens up the `throw` and `absent`
keywords:

```razorforge
# ! suffix allows throw and absent
routine divide!(a: s32, b: s32) -> s32 {
    if b == 0 {
        throw DivisionByZeroError()  # Only allowed in ! routines
    }
    return a // b
}

routine get_user!(id: u64) -> User {
    unless database.has(id) {
        absent  # Only allowed in ! routines - indicates "not found"
    }
    return database.get(id)
}
```

**Compiler Generation Rules:**

| Contains             | Generated Variants                |
|----------------------|-----------------------------------|
| `throw` only         | `try_` (Maybe), `check_` (Result) |
| `absent` only        | `try_` (Maybe)                    |
| `throw` AND `absent` | `try_` (Maybe), `find_` (Lookup)  |

---

## `Maybe<T>` Pattern Matching

`Maybe<T>` (shorthand: `T?`) represents an optional value - either a value or `None`.

### Basic Pattern

```razorforge
let value: User? = try_get_user(42)

when value {
    is None => show("User not found")
    else user => show(f"Found: {user.name}")  # user is type User
}
```

### With Type Binding

```razorforge
when maybe_value {
    is None => handle_empty()
    is User u => process_user(u)      # u is type User
    is Admin a => process_admin(a)    # a is type Admin
    else other => process_other(other)
}
```

### Early Return Pattern

```razorforge
routine process(data: Data?) {
    unless data {
        show("No data")
        return
    }
    # data is auto-unwrapped to Data here
    data.process()
}
```

---

## `Result<T>` Pattern Matching

`Result<T>` represents either a success value or an error (any type implementing `Crashable`).

### Basic Pattern

```razorforge
let result = check_parse("42")

when result {
    is Crashable err => show(f"Error: {err.crash_message()}")
    else value => show(f"Parsed: {value}")  # value is the success type
}
```

### Matching Specific Error Types

```razorforge
when check_open_file(path) {
    is FileNotFoundError e => show(f"Not found: {e.path}")
    is PermissionError e => show(f"Access denied: {e.path}")
    is Crashable e => show(f"Unknown error: {e.crash_message()}")
    else file => file.read()
}
```

### With Guards

```razorforge
when check_http_request(url) {
    is NetworkError e where e.code == 404 => show("Not found")
    is NetworkError e where e.code == 500 => show("Server error")
    is Crashable e => show(f"Error: {e.crash_message()}")
    else response => process(response)
}
```

---

## `Lookup<T>` Pattern Matching

`Lookup<T>` is a **three-way result** type that distinguishes between:

1. **Error** - Something went wrong (Crashable)
2. **None** - Value not found (but no error)
3. **Value** - Success with a value

This is generated when a `!` routine contains **both** `throw` AND `absent`.

### Basic Pattern

```razorforge
# User writes:
routine get_user!(id: u64) -> User {
    unless database.connected() {
        throw DatabaseError("Not connected")  # Error case
    }
    unless database.has(id) {
        absent  # Not found case (not an error)
    }
    return database.get(id)
}
# Compiler generates: find_get_user(id) -> Lookup<User>

# Three-way pattern matching:
when find_get_user(42) {
    is Crashable e => show(f"Error: {e.crash_message()}")  # Database error
    is None => show("User not found")                       # absent was hit
    else user => show(f"Found: {user.name}")               # Success
}
```

### Distinguishing Error from Not Found

The key advantage of `Lookup<T>` over `Result<T>` is distinguishing "not found" from actual errors:

```razorforge
when find_cache_get("key") {
    is CacheError e => {
        # Actual error - cache is broken
        show("Cache error, falling back to database")
        return fetch_from_database("key")
    }
    is None => {
        # Not in cache - this is normal, not an error
        show("Cache miss")
        let value = fetch_from_database("key")
        cache_set("key", value)
        return value
    }
    else value => {
        # Cache hit
        show("Cache hit")
        return value
    }
}
```

### Matching Specific Errors with None

```razorforge
when find_get_config(name) {
    is ValidationError e => stop!(f"Invalid config name: {e.message}")
    is IOError e => show(f"IO error: {e.message}")
    is Crashable e => breach!()  # Should have handled all error types
    is None => use_default_config()
    else config => apply(config)
}
```

---

## Variant/Choice Pattern Matching

### Variant Destructuring

When the variant type is known from context (e.g., from the variable's type), you can **omit the type prefix**:

```razorforge
variant Message {
    TEXT: Text
    NUMBER: s32
    QUIT
}

let msg: Message = get_message()

# ✅ Type prefix can be omitted when variant type is known
when msg {
    is TEXT content => process_text(content)      # No Message. prefix needed
    is NUMBER value => process_number(value)      # No Message. prefix needed
    is Quit => exit()                             # No Message. prefix needed
}

# ✅ Type prefix can still be included for clarity
when msg {
    is Message.TEXT content => process_text(content)
    is Message.NUMBER value => process_number(value)
    is Message.Quit => exit()
}
```

### Choice Matching

```razorforge
choice Status {
    PENDING
    ACTIVE
    COMPLETED
    CANCELLED
}

when status {
    is Status.PENDING => show("Waiting...")
    is Status.ACTIVE => show("In progress")
    is Status.COMPLETED => show("Done!")
    is Status.CANCELLED => show("Cancelled")
}
# Compiler ensures all cases are handled
```

### Nested Destructuring

Destructuring is only allowed when **ALL fields of the type are public**. Types with any private or protected fields
cannot be destructured in pattern matching.

```razorforge
record Circle {
    center: Point
    radius: f64
}

record Rectangle {
    top_left: Point
    size: Size
}

record Point {
    x: f64
    y: f64
}

record Size {
    width: f64
    height: f64
}

variant Shape {
    CIRCLE: Circle
    RECTANGLE: Rectangle
}

let shape: Shape = get_shape()

# If the field name is same with variable name, then you can use it
# Type prefix omitted when Shape type is known
when shape {
    is CIRCLE (center, radius) => {
        show(f"Circle at ({center.x}, {center.y}) with radius {radius}")
    }
    is RECTANGLE (top_left, size) => {
        show(f"Rectangle at ({top_left.x}, {top_left.y}), {size.width}x{size.height}")
    }
}

# If you want to make an alias, then you can use this.
when shape {
    is CIRCLE (center: center, radius: r) => {
        show(f"Circle at ({center.x}, {center.y}) with radius {r}")
    }
    is RECTANGLE (top_left: corner, size: size) => {
        show(f"Rectangle at ({corner.x}, {corner.y}), {size.width}x{size.height}")
    }
}

when shape {
    is CIRCLE ((x, y), radius) => {
        show(f"Circle at ({x}, {y}) with radius {r}")
    }
    is RECTANGLE ((x, y), (width, height)) => {
        show(f"Rectangle at ({x}, {y}), {width}x{height}")
    }
}

# With explicit prefix (also valid)
when shape {
    is Shape.CIRCLE (center: center, radius: r) => {
        show(f"Circle at ({center.x}, {center.y}) with radius {r}")
    }
    is Shape.RECTANGLE (top_left: corner, size: size) => {
        show(f"Rectangle at ({corner.x}, {corner.y}), {size.width}x{size.height}")
    }
}
```

**Types with private fields cannot be destructured:**

```razorforge
record SecureData {
    public_field: s32
    hidden private_field: Text  # Private field
}

variant Container {
    DATA: SecureData
}

when container {
    # ❌ COMPILE ERROR - SecureData has private fields
    is DATA (pub, priv) => { }

    # ✅ Must extract the whole object instead
    is DATA data => {
        show(data.public_field)  # Access public field normally
    }
}
```

### Destructuring in `let` Bindings

The same destructuring syntax works for regular `let` bindings, not just pattern matching:

```razorforge
record Circle {
    center: Point
    radius: f64
}

record Point {
    x: f64
    y: f64
}

# Field-name matching
let (center, radius) = Circle(Point(5, 6), 7)
show(center.x)  # 5
show(radius)    # 7

# Aliased destructuring
let (center: c, radius: r) = Circle(Point(5, 6), 7)
show(c.x)  # 5
show(r)    # 7

# Nested destructuring
let ((x, y), radius) = Circle(Point(5, 6), 7)
show(x)       # 5
show(y)       # 6
show(radius)  # 7
```

---

## Type Matching

Use `is` to match on the actual runtime type:

```razorforge
when value {
    is s32 n => show(f"Integer: {n}")
    is f64 f => show(f"Float: {f}")
    is Text t => show(f"Text: {t}")
    is Point p => show(f"Point: ({p.x}, {p.y})")
    else => show("Unknown type")
}
```

---

## Literal and Guard Patterns

### Literal Matching

```razorforge
when value {
    0 => show("Zero")
    1 => show("One")
    2 => show("Two")
    else => show("Other")
}
```

### Guard Clauses with `where`

```razorforge
when number {
    is s32 n where n < 0 => show("Negative")
    is s32 n where n == 0 => show("Zero")
    is s32 n where n > 0 => show("Positive")
    else => show("Not an integer")
}
```

### Combined Type and Guard

```razorforge
when data {
    is NetworkError e where e.code == 404 => show("Not found")
    is NetworkError e where e.code >= 500 => show("Server error")
    is Crashable e => show(f"Error: {e.crash_message()}")
    else value => process(value)
}
```

---

## Wildcard Pattern

The underscore `_` matches anything and discards the value:

```razorforge
when result {
    is Crashable => absent  # Don't care about error details
    else value => value
}

# In variant destructuring
when shape {
    is CIRCLE (_, radius) => {
        # Don't care about center, only radius
        show(f"Radius: {radius}")
    }
    else => show("Not a circle")
}
```

---

## Pattern Order Rules

**Important**: Check error/none patterns **FIRST** (unhappy-first pattern). The `else` must come last.

```razorforge
# ✅ CORRECT - Errors first, then None, then else
when find_user(id) {
    is DatabaseError e => handle_db_error(e)
    is Crashable e => handle_other_error(e)
    is None => handle_not_found()
    else user => process(user)
}

# ❌ COMPILE ERROR - else before is None
when find_user(id) {
    else user => process(user)      # ERROR: else must come last
    is None => handle_not_found()
}
```

---

## Exhaustiveness Checking

The compiler enforces that all cases are handled:

```razorforge
# ✅ Exhaustive - all choice cases handled
when status {
    is PENDING => ...
    is ACTIVE => ...
    is COMPLETED => ...
    is CANCELLED => ...
}

# ❌ COMPILE ERROR - missing Status.CANCELLED
when status {
    is PENDING => ...
    is ACTIVE => ...
    is COMPLETED => ...
    # ERROR: Non-exhaustive pattern
}

# ✅ Use else to catch remaining cases
when status {
    is ACTIVE => process()
    else => wait()  # Handles PENDING, COMPLETED, CANCELLED
}
```

---

## Suflae Pattern Matching

Suflae uses Python-style indentation with the same `when`/`is` semantics:

```suflae
when value:
    is None => show("Nothing")
    is Integer i where i > 0 => show(f"Positive: {i}")
    is Integer i where i < 0 => show(f"Negative: {i}")
    is Text t => show(f"Text: {t}")
    else => show("Unknown")
```

### Lookup<T> in Suflae

```suflae
when find_user(42):
    is DatabaseError e => show(f"DB Error: {e.message}")
    is Crashable e => show(f"Error: {e.crash_message()}")
    is None => show("User not found")
    else user => show(f"Found: {user.name}")
```

---

## Summary

| Pattern        | Syntax                 | Use Case                              |
|----------------|------------------------|---------------------------------------|
| Type check     | `is Type`              | Check if value is Type                |
| Type bind      | `is Type varname`      | Check AND bind with conversion        |
| None check     | `is None`              | Check for absent value (Maybe/Lookup) |
| Error check    | `is Crashable e`       | Check for any error (Result/Lookup)   |
| Specific error | `is ErrorType e`       | Check for specific error type         |
| Guard          | `is Type t where cond` | Type check with condition             |
| Variant        | `is Variant.Case(...)` | Destructure variant                   |
| Literal        | `42`, `"text"`         | Exact value match                     |
| Wildcard       | `_`                    | Match and discard                     |
| Catch-all      | `else varname`         | Match remaining cases (must be last)  |

## See Also

- [RazorForge Error Handling](RazorForge-Error-Handling.md) - Maybe, Result, and Lookup types
- [RazorForge Control Flow](RazorForge-Control-Flow.md) - `when` statement/expression
- [RazorForge Variants](RazorForge-Variants.md) - Variant type definitions
- [RazorForge Choices](RazorForge-Choices.md) - Choice (enum) type definitions
