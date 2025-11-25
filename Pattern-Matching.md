# Pattern Matching

## Pattern Order Rule

**Important**: Always check for `None` or `Error` patterns FIRST in pattern matching (unhappy-first pattern). The `else`
pattern must come after all error/none checks.

## Core Philosophy

RazorForge forbids `if let` style constructs for clarity. Pattern matching is **always explicit** using the `when`
statement.

```razorforge
# ❌ BANNED - if let is not allowed
if let Some(value) = maybe_value {
    use(value)
}

# ✅ CORRECT - Use when with explicit patterns
when maybe_value {
    is None => handle_empty(),
    else value => use(value)
}
```

## RazorForge Pattern Matching

### `when` Expression with `is` and `else`

RazorForge uses `Maybe<T>` as a unified nullable/optional type (implemented as a record with a boolean flag and value).
The `is`/`else` syntax provides type-safe pattern matching with automatic type narrowing.

#### `Maybe<T>` Pattern Matching

**Note:** `Maybe<T>` is a special compiler-recognized type that performs some compiler magic for type narrowing and
pattern matching.

```razorforge
when maybe_value {
    is None => {
        show("No value available")
    },
    else value => {
        # value is automatically unwrapped to type T
        show(f"Got value: {value}")
        use(value)
    }
}

# With early return
when try_get_data() {
    is None => return,
    else data => process(data)
}

# Multiple error checks before else
when try_get_config() {
    is None => use_defaults(),
    else config => apply_config(config)
}
```

**Key Points:**

- `is None` checks if the value is of type `None` (not a valid value)
- `else varname` binds to the unwrapped value (type `T`)
- Type narrowing is automatic — the compiler knows `else` means "valid value"
- `else` must come **after** all `is None` checks

#### `Result<T>` Pattern Matching

**Note:** `Result<T>` is a special compiler-recognized type that performs some compiler magic for type narrowing and
error handling.

```razorforge
# Result<T> pattern matching
when check_s32("42") {
    is Error err => {
        show(f"Parse failed: {err}")
        return None
    },
    else value => {
        # value is type s32 (the success value)
        return value * 2
    }
}

# Multiple error cases with guards
when check_risky_operation() {
    is Error err and err.is_critical() => {
        panic(f"Critical error: {err}")
    },
    is Error err => {
        log_warning(err)
        return fallback_value()
    },
    else result => {
        # result is type T
        return result
    }
}

# Binding error for inspection
when check_file(path) {
    is Error err => show(f"Error: {err.message}"),
    else file => file.read()
}
```

**Key Points:**

- `is Error varname` checks if the value is of type `Error` and binds the error
- `else varname` binds to the success value (type `T`)
- Multiple `is Error` patterns can exist with guards
- `else` must come **last**

### Pattern Matching with Scoped Access

RazorForge's scoped access constructs (`viewing`, `hijacking`, `locking`) integrate seamlessly with pattern matching:

```razorforge
# Pattern matching with weak reference recovery
let weak: Tracked<Retained<Counter>> = ...

when weak.try_recover() {
    is None => {
        show("Counter was deallocated")
    },
    else strong => {
        # strong is type Retained<Counter>
        strong.increment()
    }
}

# Pattern matching with thread-safe operations
when check_thread_safe_get() {
    is Error err => log_error(err),
    else data => {
        locking data as mut_data {
            mut_data.process()
        }
    }
}
```

### Variant Matching

For variant/choice types, use explicit variant patterns:

```razorforge
variant Message {
    Text(ValueText<letter, 256>),
    Number(s32),
    Quit
}

when msg {
    Message.Text(t) => process_text(t),
    Message.Number(n) => process_number(n),
    Message.Quit => exit!(0)
}

# With destructuring
variant Shape {
    Circle(center: Point, radius: f64),
    Rectangle(top_left: Point, width: f64, height: f64)
}

when shape {
    Shape.Circle(center, radius) => {
        show(f"Circle at ({center.x}, {center.y}), r={radius}")
    },
    Shape.Rectangle(corner, w, h) => {
        show(f"Rectangle {w}x{h}")
    }
}
```

### Literal and Guard Patterns

```razorforge
# Literal matching
when value {
    0 => show("Zero"),
    1 => show("One"),
    2 => show("Two"),
    _ => show("Other")
}

# Range patterns (using guards)
when number {
    n if n < 0 => show("Negative"),
    0 => show("Zero"),
    n if n > 0 and n <= 10 => show("Small positive"),
    _ => show("Large positive")
}

# Type patterns with guards
when data {
    is Error e if e.code == 404 => show("Not found"),
    is Error e if e.code == 500 => show("Server error"),
    is Error e => show(f"Error: {e}"),
    else value => process(value)
}
```

### Wildcard Pattern

The underscore `_` matches anything and discards the value:

```razorforge
when check_operation() {
    is Error _ => return None,  # Don't care about error details
    else value => value
}

# Underscore in variant destructuring
when shape {
    Shape.Circle(_, radius) => {
        # Don't care about center, only radius
        show(radius)
    },
    _ => show("Not a circle")
}
```

## Pattern Types

RazorForge supports:

- **`is None` pattern**: Checks if the value is of type `None` (empty case for `Maybe<T>`)
- **`is Error varname` pattern**: Checks if the value is of type `Error` (error case for `Result<T>`) and binds the
  error
- **`else varname` pattern**: Catch-all that binds the success/valid value (must come last)
- **Variant patterns**: `Variant.Constructor(bindings)`
- **Literal patterns**: Exact value matching (`0`, `"hello"`, `true`)
- **Guard patterns**: Pattern with `if` condition
- **Wildcard pattern**: `_` matches and discards
- **Tuple destructuring**: `(x, y, z)`
- **Binding patterns**: Capture values with variable names

## Compile-Time Guarantees

The compiler enforces:

1. **`else` must come after `is None`/`is Error`** - Unreachable patterns are compile errors:
   ```razorforge
   # ❌ COMPILE ERROR - else comes first, is None is unreachable
   when maybe {
       else value => use(value),
       is None => handle_empty()  # ERROR: Unreachable pattern
   }
   ```

2. **Type narrowing is enforced** - The type of `else varname` is guaranteed correct:
   ```razorforge
   when maybe_number {  # maybe_number: Maybe<s32>
       is None => return,
       else num => {
           # num is type s32, not Maybe<s32>
           let doubled = num * 2  # ✅ Works directly
       }
   }
   ```

3. **Exhaustiveness checking** - All cases must be handled:
   ```razorforge
   # ❌ COMPILE ERROR - Missing is None case
   when maybe {
       else value => use(value)  # ERROR: What if it's None?
   }
   ```

## Suflae Pattern Matching

Suflae uses Python-style syntax with automatic reference counting:

### `when` Expression with `=>`

```suflae
when value:
    is None => show("Nothing"),
    is Integer i and i > 0 => show(f"Positive: {i}"),
    is Integer i and i < 0 => show(f"Negative: {i}"),
    is Text t => show(f"Text: {t}"),
    else => show("Unknown")
```

### `unless` Pattern (Negative-First)

```suflae
recipe process(data: Data?):
    unless data:
        show("No data")
        return

    # data is auto-unwrapped to Data here
    show(f"Processing {data.name}")

recipe divide(a: Integer, b: Integer) -> Fraction?:
    unless b != 0:
        show("Cannot divide by zero")
        return None

    return a / b
```

## Memory Model Integration

Pattern matching integrates with RazorForge's strict memory model:

### Borrowing in Pattern Matching

Since RazorForge forbids direct aliasing, borrowing must be explicit using scoped constructs:

```razorforge
# Function that takes a borrow
recipe print_data(d: Viewed<Data>) {
    show(d.value)
}

let data = Data(value: 42)

# ❌ FORBIDDEN - No auto-borrow or & operator
print_data(&data)       # ERROR: No such syntax
print_data(borrow(data)) # ERROR: No such function

# ✅ CORRECT - Use viewing scope
viewing data as borrowed {
    print_data(borrowed)  # borrowed is Viewed<Data>
}
```

### Pattern Matching with Borrowed Data

```razorforge
when check_process() {
    is Error err => log(err),
    else data => {
        # data is owned, can create scoped borrow
        viewing data as view {
            inspect(view)  # view is Viewed<Data>
        }

        hijacking data as mut_data {
            modify(mut_data)  # mut_data is Hijacked<Data>
        }
    }
}
```

### Thread-Safe Pattern Matching

```razorforge
# ThreadShared requires locking for mutation
let shared: ThreadShared<Counter, Mutex> = ...

when shared.check_increment() {
    is Error err => log(err),
    else new_value => show(new_value)
}

# Access ThreadShared through locking
locking shared as locked {
    when locked.check_process() {
        is Error err => locked.reset(),
        else result => locked.set(result)
    }
}
```

## Common Patterns

### Early Return on Error

```razorforge
recipe process_file(path: Text) -> Maybe<Data> {
    when check_read_file(path) {
        is Error err => {
            log_error(err)
            return None
        },
        else contents => {
            return parse(contents)
        }
    }
}
```

### Chaining Operations

```razorforge
when check_step1() {
    is Error err => return Error(err),
    else result1 => {
        when check_step2(result1) {
            is Error err => return Error(err),
            else result2 => result2
        }
    }
}
```

### Option Unwrapping with Default

```razorforge
when try_get_config() {
    is None => use_default_config(),
    else config => apply(config)
}
```

### Multiple Error Handling

```razorforge
when check_risky_call() {
    is Error err if err.is_recoverable() => {
        log_warning(err)
        retry()
    },
    is Error err => {
        log_error(err)
        panic(err)
    },
    else value => process(value)
}
```

## Comparison with Other Languages

| Feature                      | RazorForge                            | Rust                                | Swift          | Kotlin      |
|------------------------------|---------------------------------------|-------------------------------------|----------------|-------------|
| **Pattern matching keyword** | `when`                                | `match`                             | `switch`       | `when`      |
| **Optional/nullable**        | `is None` / `else value`              | `Some(v)` / `None`                  | `case let v?`  | `is Type`   |
| **Result type**              | `Result<T>` (`is Error e` / `else v`) | `Result<T, E>` (`Ok(v)` / `Err(e)`) | `Result<T, E>` | `Result<T>` |
| **if let style**             | ❌ Forbidden                           | ✅ Allowed                           | ✅ Allowed      | ✅ Allowed   |
| **Exhaustiveness**           | ✅ Enforced                            | ✅ Enforced                          | ⚠️ Optional    | ✅ Enforced  |
| **Type narrowing**           | ✅ Automatic                           | ✅ Automatic                         | ✅ Automatic    | ✅ Automatic |

## Why `is`/`else` Syntax?

The `is`/`else` pattern matching syntax aligns with RazorForge's philosophy:

1. **Explicit over implicit**: `is None` is clearer than just `None`
2. **Type-based matching**: `None` and `Error` are actual types, so `is` performs type checking
3. **Type narrowing is visible**: `else` clearly indicates "all other valid cases"
4. **Enforces best practices**: Errors/None must be checked before using values
5. **Simpler than destructuring**: No need for `Some(value)` or `Ok(value)` wrapping
6. **Natural reading**: "When result is Error, handle it, else use the value"

This design makes error handling and nullable checks explicit, readable, and type-safe.
