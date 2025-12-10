# Control Flow in Suflae

## Overview

Suflae provides intuitive control flow constructs designed for **simplicity** and **safety**. The language features
exception-based error handling with `try`/`catch`/`finally`, automatic memory management, and Python-inspired syntax.

For comparison with RazorForge control flow, see [RazorForge Control Flow](Control-Flow.md).

---

## Conditional Statements

### `if` / `elseif` / `else`

The basic conditional construct uses colons and indentation:

```suflae
if condition:
    # executed if condition is true

if condition:
    # true branch
else:
    # false branch

if condition1:
    # first condition
elseif condition2:
    # second condition
else:
    # fallback
```

**Note:** Use `elseif` (one word) for chained conditions.

### `unless`

Inverted conditional - executes when condition is false:

```suflae
unless value.is_valid():
    return Error("Invalid value")

# Equivalent to:
if not value.is_valid():
    return Error("Invalid value")
```

**`unless` with `else`** is allowed:

```suflae
unless condition:
    # executed when condition is false
else:
    # executed when condition is true
```

You can also skip directly to `else`:

```suflae
unless condition else:
    # executed when condition is true
```

### `if` as Expression

Conditional expressions return values:

```suflae
let result = if condition then value1 else value2

let status = if count > 0:
    "has items"
elseif count == 0:
    "empty"
else:
    "invalid"
```

---

## Pattern Matching with `when`

`when` provides exhaustive pattern matching using the `is` keyword for type comparison:

```suflae
when value:
    is Type varname => varname.use_method()
    literal_value => handle_literal()
    else => default_handler()
```

### The `is` Keyword

`is` performs type comparison and optional binding with automatic type conversion:

```suflae
when value:
    is Integer n => show(f"Integer: {n}")    # n is Integer
    is Text t => show(f"Text: {t}")          # t is Text
    is Point p => show(f"Point: {p.x}")      # p is Point
    else => show("Unknown type")
```

### Matching Choices and Variants

```suflae
# Choice matching
when status:
    is Status.PENDING => "Waiting..."
    is Status.ACTIVE => "In progress"
    is Status.COMPLETED => "Done!"
    is Status.CANCELLED => "Cancelled"

# Variant destructuring
when message:
    is Message.Text(content) => process(content)
    is Message.Number(n) => compute(n)
    is Message.Quit => exit()
```

### Guard Clauses with `where`

```suflae
when value:
    is Integer n where n > 0 => show("Positive")
    is Integer n where n < 0 => show("Negative")
    is Integer n => show("Zero")
    else => show("Not an integer")
```

### Multi-line Arms

For complex logic, the last expression is the arm's value:

```suflae
let result = when value:
    is A =>
        let x = compute()
        transform(x)  # Last expression is the return value
    else => default()
```

For detailed pattern matching with `Maybe<T>`, `Result<T>`, and `Lookup<T>`,
see [Pattern Matching](Pattern-Matching.md).

---

## Loops

### `loop` - Infinite Loop

```suflae
loop:
    # Runs forever until break
    if should_stop():
        break
```

### `while` - Conditional Loop

```suflae
while condition:
    # Runs while condition is true

var count = 0
while count < 10:
    show(count)
    count += 1
```

### `for` - Iteration

**Range-based iteration:**

```suflae
# Exclusive range (0, 1, 2, ..., 9)
for i in 0 to 10:
    show(i)

# Inclusive range (0, 1, 2, ..., 10)
for i in 0 through 10:
    show(i)

# With by
for i in 0 to 100 by 5:
    show(i)  # 0, 5, 10, 15, ...

# Reverse iteration
for i in 10 downto 0:
    show(i)  # 10, 9, 8, ..., 0
```

**Collection iteration:**

```suflae
let items = [1, 2, 3, 4, 5]

for item in items:
    show(item)

# With index
for (index, item) in items.enumerate():
    show(f"{index}: {item}")
```

**Iterator-based iteration:**

```suflae
for line in file.lines():
    process(line)

for (key, value) in dict.entries():
    show(f"{key} = {value}")
```

### `break` and `continue`

```suflae
for i in 0 to 100:
    if i == 50:
        break  # Exit loop entirely
    if i % 2 == 0:
        continue  # Skip to next iteration
    show(i)  # Only odd numbers < 50
```

### Loop `else` Clause

Loops can have an `else` clause that executes if the loop completes **without** a `break`:

```suflae
for item in items:
    if item.is_match():
        show("Found a match!")
        break
else:
    show("No match found")  # Only runs if no break occurred

while condition:
    if found_it():
        break
else:
    show("Loop completed without finding it")
```

---

## Early Exit

### `return`

Exit from the current routine:

```suflae
routine find_index(items: List<Integer>, target: Integer) -> Integer?:
    for (index, item) in items.enumerate():
        if item == target:
            return index
    return None
```

### `absent`

The `absent` keyword has two uses:

**1. Return with no meaningful value** (for `-> None` routines):

```suflae
routine log_message(msg: Text) -> None:
    if msg.is_empty():
        absent  # Early exit, returns None
    show_line(msg)
    absent  # Explicit return
```

**2. Indicate "value not found"** (in `!` functions):

```suflae
# User writes ! function with absent
routine get_user!(id: Integer) -> User:
    unless database.has(id):
        absent  # Value not found (not an error)
    return database.get(id)

# Compiler generates:
# - try_get_user(id) -> User?        (absent becomes None)
# - If also has throw: find_get_user(id) -> Lookup<User>
```

When `absent` is used in a `!` function, it triggers compiler generation of `try_` (and `find_` if `throw` is also
present). See [Suflae Error Handling](Suflae-Error-Handling.md) for details.

### `crash!`

Terminate execution with an error:

```suflae
routine divide(a: Integer, b: Integer) -> Integer:
    if b == 0:
        crash!("Division by zero")
    return a // b
```

---

## Exception Handling

Suflae provides **exception-based error handling** with `try`/`catch`/`finally`. This is Suflae-only - RazorForge uses
Result-based error handling instead.

### Basic `try`/`catch`

```suflae
try:
    let data = read_file("data.txt")
    process(data)
catch FileNotFoundError as e:
    show(f"File not found: {e.path}")
catch IOError as e:
    show(f"IO error: {e.message}")
```

### `finally` Clause

The `finally` block always executes, whether an exception occurred or not:

```suflae
try:
    let file = open("data.txt")
    process(file)
catch IOError as e:
    show(f"Error: {e.message}")
finally:
    file.close()  # Always executed
```

### Catching Multiple Exception Types

```suflae
try:
    risky_operation()
catch (ValueError, TypeError) as e:
    show(f"Value or type error: {e.message}")
catch Exception as e:
    show(f"Unexpected error: {e.message}")
```

### Re-raising Exceptions

```suflae
try:
    process()
catch ValidationError as e:
    log_error(e)
    raise  # Re-raise the same exception
```

### Raising Exceptions

```suflae
routine validate(value: Integer) -> Integer:
    if value < 0:
        raise ValueError("Value must be non-negative")
    return value
```

### Exception Hierarchy

```suflae
# Base exception type
entity Exception:
    message: Text

# Standard exception types
entity ValueError follows Exception
entity TypeError follows Exception
entity IOError follows Exception
entity FileNotFoundError follows IOError
entity PermissionError follows IOError
entity NetworkError follows Exception
entity TimeoutError follows NetworkError
```

### `try` as Expression

```suflae
let result = try parse(input) catch ValueError => default_value

let data = try:
    read_file(path)
catch FileNotFoundError:
    create_default_file(path)
    read_file(path)
```

---

## Reserved Prefixes

The following prefixes are **reserved** and cannot be used for user-defined routine names:

| Prefix   | Purpose                             | Generated By |
|----------|-------------------------------------|--------------|
| `try_`   | Fallible operation returning Maybe  | Compiler     |
| `check_` | Fallible operation returning Result | Compiler     |
| `find_`  | Fallible operation returning Lookup | Compiler     |
| `catch_` | Exception catching helpers          | Compiler     |

```suflae
# These are ALL COMPILE ERRORS:
routine try_something():     # Reserved prefix
    pass

routine check_validate():    # Reserved prefix
    pass

routine find_user():         # Reserved prefix
    pass

routine catch_error():       # Reserved prefix
    pass

# These are OK:
routine attempt_something():
    pass

routine locate_user():
    pass

routine validate_input():
    pass
```

**Note:** Users write `!` functions with `throw` and/or `absent`. The compiler generates the prefixed variants
automatically. See [Suflae Error Handling](Suflae-Error-Handling.md) for details.

---

## Async/Await

Suflae supports async operations with `suspended` routines and `waitfor`:

### Suspended Routines

```suflae
suspended routine fetch_data(url: Text) -> Text:
    let response = waitfor http.get(url)
    return response.body

suspended routine start():
    let data = waitfor fetch_data("https://api.example.com")
    show(data)
```

### Concurrent Execution

```suflae
suspended routine fetch_all():
    # Start multiple async operations
    let task1 = spawn_task(fetch_data, "https://api1.com")
    let task2 = spawn_task(fetch_data, "https://api2.com")
    let task3 = spawn_task(fetch_data, "https://api3.com")

    # Wait for all
    let results = waitfor join_all([task1, task2, task3])

    for result in results:
        show(result)
```

### Async with Exception Handling

```suflae
suspended routine safe_fetch(url: Text) -> Text?:
    try:
        return waitfor fetch_data(url)
    catch NetworkError as e:
        show(f"Network error: {e.message}")
        return None
    catch TimeoutError:
        show("Request timed out")
        return None
```

---

## Resource Management with `using`

`using` is the **only** way to handle automatic resource cleanup in Suflae:

```suflae
using open("file.txt") as file:
    let content = file.read_all()
    process(content)
# file automatically closed

# Multiple resources
using open("input.txt") as input, open("output.txt", mode: Write) as output:
    let data = input.read_all()
    output.write(transform(data))
# Both files closed in reverse order

# Nested using for complex resource management
using acquire_lock() as lock:
    using open_connection() as conn:
        process(conn)
    # connection closed
# lock released
```

**Note:** There is no `defer` keyword. Use `using` for all resource management needs.

### `using` with Async

```suflae
suspended routine process_file(path: Text):
    using waitfor async_open(path) as file:
        let content = waitfor file.read_all()
        process(content)
    # file automatically closed
```

---

## Summary

| Construct            | Purpose                 | Notes                               |
|----------------------|-------------------------|-------------------------------------|
| `if`/`elseif`/`else` | Conditional execution   | Uses colons and indentation         |
| `unless`             | Inverted conditional    | Supports `else`                     |
| `when`               | Pattern matching        | Exhaustive by default               |
| `loop`               | Infinite loop           | Use `break` to exit                 |
| `while`              | Conditional loop        | Checks before each iter             |
| `for`                | Iteration               | `to` exclusive, `through` inclusive |
| `break`/`continue`   | Loop control            | No labeled loops                    |
| `else` on loops      | Runs if no break        | Python-style                        |
| `return`             | Exit routine with value |                                     |
| `absent`             | Exit routine with None  | Value not found                     |
| `stop!`              | Terminate with error    | Unrecoverable crash                 |
| `verify!`            | Assert condition        | Crashes if false                    |
| `breach!`            | Mark unreachable code   | Crashes if reached                  |
| `try`/`catch`        | Exception handling      | Suflae-only                         |
| `finally`            | Cleanup after try       | Always runs                         |
| `raise`              | Throw exception         | Suflae-only                         |
| `using`              | Resource management     | Only cleanup mechanism              |
| `suspended`          | Async routine           | Use with `waitfor`                  |
| `waitfor`            | Await async operation   | Blocks until complete               |

## Comparison with RazorForge

| Feature           | Suflae                   | RazorForge                       |
|-------------------|--------------------------|----------------------------------|
| Error handling    | `try`/`catch`/`finally`  | `Result<T>` + `?` operator       |
| Memory management | Automatic (GC-assisted)  | Explicit (Theatrical Model)      |
| Syntax style      | Python-like (colons)     | C-like (braces)                  |
| Else-if keyword   | `elseif`                 | `elseif`                         |
| Async             | `suspended` + `waitfor`  | Threads + `seizing`/`inspecting` |
| Concurrency       | Green threads + channels | OS threads + explicit locks      |
| Labeled loops     | No                       | No                               |
| Resource cleanup  | `using` only             | `using` only                     |

## See Also

- [Pattern Matching](Pattern-Matching.md) - `when`/`is` patterns, Maybe/Result/Lookup matching
- [RazorForge Control Flow](RazorForge-Control-Flow.md) - RazorForge-specific control flow
- [Suflae Error Handling](Suflae-Error-Handling.md) - Exception handling patterns
- [Suflae Concurrency Model](Suflae-Concurrency-Model.md) - Async and green threads
- [Suflae Memory Model](Suflae-Memory-Model.md) - Automatic memory management
