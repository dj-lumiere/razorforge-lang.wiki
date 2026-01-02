# Pattern Matching in Suflae

## Overview

Suflae uses `when` expressions for pattern matching. The `is` keyword performs **type comparison** and optionally binds
a variable with automatic type conversion.

## The `is` Keyword

The `is` keyword checks if a value is of a specific type:

```suflae
when value:
    is Type varname =>
        # varname is now of Type, automatically converted
        varname.use_method()
    else => handle_other()
```

**Key Points:**

- `is Type` - Just checks the type, no binding
- `is Type varname` - Checks type AND binds `varname` with automatic type conversion
- The variable is only available in that branch

## Reserved Function Prefixes

The following prefixes are **compiler-reserved**:

| Prefix    | Returns     | Description                           |
|-----------|-------------|---------------------------------------|
| `try_`    | `Maybe<T>`  | Operation that might not find value   |
| `check_`  | `Result<T>` | Operation that might fail with error  |
| `lookup_` | `Lookup<T>` | Operation that might fail OR not find |

## The `!` Suffix for Crashable Routines

The `!` suffix indicates a routine can crash, enabling `throw` and `absent`:

```suflae
routine divide!(a: Integer, b: Integer) -> Integer:
    if b == 0:
        throw DivisionByZeroError()
    return a // b

routine get_user!(id: Integer) -> User:
    unless database.has(id):
        absent  # Indicates "not found"
    return database.get(id)
```

---

## `Maybe<T>` Pattern Matching

`Maybe<T>` (shorthand: `T?`) represents an optional value.

```suflae
let value: User? = try_get_user(42)

when value:
    is none => show("User not found")
    else user => show(f"Found: {user.name}")
```

### Early Return Pattern

```suflae
routine process(data: Data?):
    unless data:
        show("No data")
        return
    # data is auto-unwrapped to Data here
    data.process()
```

---

## `Result<T>` Pattern Matching

`Result<T>` represents either a success value or an error.

```suflae
let result = check_parse("42")

when result:
    is Crashable err => show(f"Error: {err.crash_message()}")
    else value => show(f"Parsed: {value}")
```

### Matching Specific Error Types

```suflae
when check_open_file(path):
    is FileNotFoundError e => show(f"Not found: {e.path}")
    is PermissionError e => show(f"Access denied: {e.path}")
    is Crashable e => show(f"Unknown error: {e.crash_message()}")
    else file => file.read()
```

---

## `Lookup<T>` Pattern Matching

`Lookup<T>` is a **three-way result** type:

1. **Error** - Something went wrong (Crashable)
2. **`none`** - Value not found (but no error)
3. **Value** - Success with a value

```suflae
when lookup_get_user(42):
    is Crashable e => show(f"Error: {e.crash_message()}")
    is none => show("User not found")
    else user => show(f"Found: {user.name}")
```

---

## Variant/Choice Pattern Matching

### Variant Destructuring

```suflae
variant Message:
    TEXT: Text
    NUMBER: Integer
    QUIT

let msg: Message = get_message()

when msg:
    is TEXT content => process_text(content)
    is NUMBER value => process_number(value)
    is QUIT => exit()
```

### Choice Matching

```suflae
choice Status:
    PENDING
    ACTIVE
    COMPLETED
    CANCELLED

when status:
    is Status.PENDING => show("Waiting...")
    is Status.ACTIVE => show("In progress")
    is Status.COMPLETED => show("Done!")
    is Status.CANCELLED => show("Cancelled")
```

### Nested Destructuring

```suflae
record Point:
    x: Decimal
    y: Decimal

record Circle:
    center: Point
    radius: Decimal

variant Shape:
    CIRCLE: Circle
    RECTANGLE: Rectangle

when shape:
    is CIRCLE (center, radius) =>
        show(f"Circle at ({center.x}, {center.y}) with radius {radius}")
    is RECTANGLE (top_left, size) =>
        show(f"Rectangle at ({top_left.x}, {top_left.y})")
```

---

## Guard Clauses

```suflae
when number:
    is Integer n if n < 0 => show("Negative")
    is Integer n if n == 0 => show("Zero")
    is Integer n if n > 0 => show("Positive")
    else => show("Not an integer")
```

---

## Wildcard Pattern

```suflae
when result:
    is Crashable => absent  # Don't care about error details
    else value => value

when shape:
    is CIRCLE (_, radius) =>
        show(f"Radius: {radius}")
    else => show("Not a circle")
```

---

## Pattern Order Rules

Check error/`none` patterns **FIRST**. The `else` must come last:

```suflae
# ✅ CORRECT - Errors first, then none, then else
when lookup_user(id):
    is DatabaseError e => handle_db_error(e)
    is Crashable e => handle_other_error(e)
    is none => handle_not_found()
    else user => process(user)
```

---

## Exhaustiveness Checking

The compiler enforces all cases are handled:

```suflae
# ✅ Exhaustive
when status:
    is PENDING => ...
    is ACTIVE => ...
    is COMPLETED => ...
    is CANCELLED => ...

# ✅ Use else to catch remaining
when status:
    is ACTIVE => process()
    else => wait()
```

## See Also

- [Suflae Error Handling](Suflae-Error-Handling.md) - Maybe, Result, and Lookup types
- [Suflae Control Flow](Suflae-Control-Flow.md) - `when` statement/expression
- [Suflae Variants](Suflae-Variants.md) - Variant type definitions
- [RazorForge Pattern Matching](RazorForge-Pattern-Matching.md) - RazorForge version
