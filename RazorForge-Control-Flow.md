# Control Flow in RazorForge

## Overview

RazorForge provides a comprehensive set of control flow constructs for conditional execution, looping, and pattern
matching. The language emphasizes **explicitness** and **safety**, with features like exhaustive pattern matching and
clear scoping rules.

---

## Conditional Statements

### `if` / `elseif` / `else`

The basic conditional construct:

```razorforge
if condition {
    # executed if condition is true
}

if condition {
    # true branch
} else {
    # false branch
}

if condition1 {
    # first condition
} elseif condition2 {
    # second condition
} else {
    # fallback
}
```

**Note:** Braces `{}` are always required, even for single statements. Use `elseif` (one word) for chained conditions.

### `unless`

Inverted conditional - executes when condition is false:

```razorforge
unless value.is_valid() {
    return ValidationError(message: "Invalid value")
}

# Equivalent to:
if not value.is_valid() {
    return ValidationError(message: "Invalid value")
}
```

`unless` is particularly useful for guard clauses and early returns.

### `if` as Expression (Inline Conditional)

For simple conditional expressions, RazorForge provides an inline ternary-like syntax:

```razorforge
# Inline conditional expression
let result = if condition then value1 else value2

# Practical examples
routine min(a: S32, b: S32) -> S32 {
    return if a < b then a else b
}

routine max(a: S32, b: S32) -> S32 {
    return if a > b then a else b
}

let sign = if x >= 0 then 1 else -1
let description = if count == 0 then "empty" else "has items"
```

**Syntax:** `if CONDITION then TRUE_EXPR else FALSE_EXPR`

**Rules:**

- Both branches must return the same type
- The `else` branch is **required** (no dangling conditionals)
- Best for simple, single-expression conditionals
- For complex multi-line logic, use statement-based `if { } else { }`

**Note:** The `if-then-else` expression is **inline only** - it does not support blocks. For multi-line conditional
logic, use regular if statements:

```razorforge
# For complex logic, use statement-based if
let status = {
    if count > 100 {
        process_large_batch()
        return "large"
    } elseif count > 0 {
        process_small_batch()
        return "small"
    } else {
        return "empty"
    }
}
```

---

## Pattern Matching with `when`

`when` provides exhaustive pattern matching using the `is` keyword for type comparison:

```razorforge
when value {
    is Type varname => {
        # varname is converted to Type
        varname.use_method()
    }
    literal_value => handle_literal()
    else => default_handler()
}
```

### The `is` Keyword

`is` performs type comparison and optional binding with automatic type conversion:

```razorforge
when value {
    is S32 n => show(f"Integer: {n}")      # n is S32
    is Text t => show(f"Text: {t}")        # t is Text
    is Point p => show(f"Point: {p.x}")    # p is Point
    else => show("Unknown type")
}
```

### Matching Choices and Variants

```razorforge
# Choice matching
when status {
    is Status.PENDING => "Waiting..."
    is Status.ACTIVE => "In progress"
    is Status.COMPLETED => "Done!"
    is Status.CANCELLED => "Cancelled"
}

# Variant destructuring
when message {
    is Message.TEXT content => process(content)
    is Message.NUMBER n => compute(n)
    is Message.QUIT => exit()
}
```

### Guard Clauses with `if`

```razorforge
when value {
    is S32 n if n > 0 => show("Positive")
    is S32 n if n < 0 => show("Negative")
    is S32 n => show("Zero")
    else => show("Not an integer")
}
```

### Expression vs Statement

```razorforge
# As expression (returns value)
let description = when status {
    is Status.ACTIVE => "Running"
    else => "Not running"
}

# As statement
when event {
    is Event.CLICK(pos) => handle_click(pos)
    is Event.KEY(key) => handle_key(key)
    else => {}
}
```

For detailed pattern matching with `Maybe<T>`, `Result<T>`, and `Lookup<T>`,
see [Pattern Matching](Pattern-Matching.md).

---

## Loops

### `loop` - Infinite Loop

```razorforge
loop {
    # Runs forever until break
    if should_stop() {
        break
    }
}
```

### `while` - Conditional Loop

```razorforge
while condition {
    # Runs while condition is true
}

var count = 0
while count < 10 {
    show(count)
    count += 1
}
```

### `for` - Iteration

**Range-based iteration:**

```razorforge
# Exclusive upper bound (0, 1, 2, ..., 9)
for i in 0 to 10 {
    show(i)
}

# With step
for i in 0 to 100 by 5 {
    show(i)  # 0, 5, 10, 15, ..., 95
}

# Reverse iteration
for i in 10 downto 0 {
    show(i)  # 10, 9, 8, ..., 1
}
```

**Collection iteration:**

```razorforge
let items = [1, 2, 3, 4, 5]

for item in items {
    show(item)
}

# With index
for (index, item) in items.enumerate() {
    show(f"{index}: {item}")
}
```

**Iterator-based iteration:**

```razorforge
for line in file.read_lines() {
    process(line)
}

for (key, value) in dict.entries() {
    show(f"{key} = {value}")
}
```

### `break` and `continue`

```razorforge
for i in 0 to 100 {
    if i == 50 {
        break  # Exit loop entirely
    }
    if i % 2 == 0 {
        continue  # Skip to next iteration
    }
    show(i)  # Only odd numbers < 50
}
```

---

## Early Exit

### `return`

Exit from the current routine:

```razorforge
routine get_index!(items: List<S32>, target: S32) -> S32 {
    for (index, item) in items.enumerate() {
        if item == target {
            return index
        }
    }
    absent
}
```

### `absent`

Return with none:

```razorforge
routine log_message!(msg: Text) {
    if msg.is_empty() {
        absent  # Early exit, returns none
    }
    show(msg)
    return  # Explicit return, returns Blank (which is normal return.)
}
```

### `stop!`

Terminate execution with an error message:

```razorforge
routine divide!(a: S32, b: S32) -> S32 {
    if b == 0 {
        stop!("Division by zero")
    }
    return a // b
}
```

Note: This is for prototyping, and it is ALWAYS recommended to generate PROPER error record and use that in the code.

### `verify!`

Assert a condition - crashes if the condition is false:

```razorforge
routine process_data(data: List<S32>) {
    verify!(data.length() > 0, "Data cannot be empty")
    verify!(data[0] >= 0)  # Message is optional

    # Process data...
}
```

### `breach!`

Mark unreachable code - crashes if execution reaches this point:

```razorforge
routine get_sign(n: S32) -> Text {
    when {
        n > 0 => return "positive"
        n < 0 => return "negative"
        n == 0 => return "zero"
        else => breach!("Impossible: number is not positive, negative, or zero")
    }
}

# Also useful in exhaustive when without else
routine handle_status(status: Status) {
    when status {
        is Status.ACTIVE => process_active()
        is Status.INACTIVE => process_inactive()
        is Status.PENDING => process_pending()
        # If a new Status case is added, breach! will crash at runtime
        # until the new case is handled
    }
    breach!()  # Should never reach here if all cases handled
}
```

---

## Scoped Access Blocks

### `viewing` / `hijacking` (Single-threaded)

```razorforge
let data = SomeEntity()

viewing data as v {
    # Read-only access
    show(v.value)
}

hijacking data as h {
    # Exclusive mutable access
    h.value = 42
}
```

### `inspecting` / `seizing` (Multi-threaded)

```razorforge
let shared = data.share<MultiReadLock>()

inspecting shared as r {
    # Shared read access (multiple readers allowed)
    show(r.value)
}

seizing shared as w {
    # Exclusive write access
    w.value = 42
}
```

### `using` (Resource Management)

`using` is the **only** way to handle automatic resource cleanup in RazorForge:

```razorforge
using open!("file.txt", mode: FileIO.Read) as file {
    let content = file.read_all()
    process(content)
}  # file automatically closed

# Multiple resources
using open!("input.txt") as input, open!("output.txt", mode: FileIO.Write) as output {
    let data = input.read_all()
    output.write(transform(data))
}  # Both files closed in reverse order

# Nested using for complex resource management
using acquire_lock!() as lock {
    using open_connection!() as conn {
        process(conn)
    }  # connection closed
}  # lock released
```

**Note:** There is no `defer` keyword. Use `using` for all resource management needs.

---

## Conditional Compilation

### `@config(...)`

Compile code conditionally based on target or features:

```razorforge
@config(target_os: "windows")
routine get_config_path() -> Text {
    return "C:\\Program Files\\MyApp\\config.toml"
}

@config(target_os: "linux")
routine get_config_path() -> Text {
    return "/etc/myapp/config.toml"
}

@config(feature: "debug")
routine debug_log(msg: Text) {
    show(f"[DEBUG] {msg}")
}
```

---

## Summary

| Construct                     | Purpose                         | Notes                        |
|-------------------------------|---------------------------------|------------------------------|
| `if`/`elseif`/`else`          | Conditional execution           | Braces required              |
| `if COND then EXPR else EXPR` | Inline conditional expression   | No blocks, both types match  |
| `unless`                      | Inverted conditional            | Good for guards              |
| `when`                        | Pattern matching                | Exhaustive by default        |
| `loop`                        | Infinite loop                   | Use `break` to exit          |
| `while`                       | Conditional loop                | Checks before each iteration |
| `for`                         | Iteration                       | Ranges and collections       |
| `break`/`continue`            | Loop control                    | No labeled loops             |
| `return`                      | Exit routine with value         |                              |
| `absent`                      | Value not found                 | Only in `!` routines         |
| `throw`                       | Throw error                     | Only in `!` routines         |
| `stop!`                       | Terminate with message          | Unrecoverable crash          |
| `verify!`                     | Assert condition                | Crashes if false             |
| `breach!`                     | Mark unreachable code           | Crashes if reached           |
| `viewing`/`hijacking`         | Scoped access (single-threaded) | Memory model                 |
| `inspecting`/`seizing`        | Scoped access (multi-threaded)  | Thread-safe                  |
| `using`                       | Resource management             | Only cleanup mechanism       |

## See Also

- [Pattern Matching](Pattern-Matching.md) – `when`/`is` patterns, Maybe/Result/Lookup matching
- [RazorForge Error Handling](RazorForge-Error-Handling.md) – Maybe, Result, Lookup types
- [RazorForge Memory Model](RazorForge-Memory-Model.md) – Scoped access patterns
- [RazorForge Concurrency Model](RazorForge-Concurrency-Model.md) – Multi-threaded access
