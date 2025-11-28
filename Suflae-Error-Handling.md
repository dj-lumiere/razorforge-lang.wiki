# Maybe, Result, and Lookup in Suflae

## Overview

Suflae provides **four complementary error handling mechanisms**:

1. **`Maybe<T>` (T?)** - For optional values (might not exist)
2. **`Result<T>`** - For expected failures (explicit error handling)
3. **`Lookup<T>`** - For three-way results (error, absent, or value)
4. **`try-catch-finally`** - For unexpected errors (exceptions)

**Key principle: No wrapper functions** - The type signature determines the behavior.

## Maybe<T> - Optional Values

### The "Why" of Maybe

Use `Maybe<T>` (or shorthand `T?`) when:

- A value might not exist (lookups, searches)
- Operations might produce no result (not an error, just absence)
- You need to represent "nothing" cleanly

### Syntax

```suflae
# Shorthand syntax (preferred)
let value: Integer? = try_find(id)

# Explicit syntax
let value: Maybe<Integer> = try_find(id)
```

### Creating Maybe Values

**No wrapper functions** - Just return the value or `None`:

```suflae
# Return None or value directly
routine try_find(id: Integer) -> User?:
    unless database.has(id):
        return None
    return database.get(id)  # Direct return, wrapped by type signature

# Direct value return (automatically wrapped by Maybe<T> signature)
routine try_parse(text: Text) -> Integer?:
    if text.is_numeric():
        return text.Integer()  # Type signature makes this Maybe<Integer>
    return None

# Assignment - type signature determines wrapping
let some_value: Integer? = 42    # Becomes Maybe<Integer> due to type
let no_value: Integer? = None    # Explicit None
let regular: Integer = 42        # Regular Integer, not Maybe
```

### Unwrapping with Control Flow

Suflae provides **auto-unwrapping** after null checks:

```suflae
let result: Integer? = try_divide(10, 2)

# unless pattern - early return on None
unless result:
    show("Division failed")
    return

# result is AUTO-UNWRAPPED here to Integer
show(f"Result: {result}")  # result is Integer, not Integer?
```

### Pattern Matching

```suflae
let value: User? = try_find(42)

when value:
    is None => show("User not found"),
    user => show(f"Found: {user.name}")  # Auto-unwrapped

# Alternative with is None
when value:
    is None => show("Not found"),
    else user => show(f"Found: {user.name}")
```

### Chaining Operations

```suflae
# The ? operator for early return on None
routine process_user(id: Integer) -> Text?:
    let user = try_find_user(id)?          # Returns None if not found
    let profile = try_get_profile(user)?   # Returns None if missing
    let bio = try_get_bio(profile)?        # Returns None if empty
    return bio.format()
```

### Function Naming Convention

Use the `try_` prefix for functions returning `Maybe<T>`:

```suflae
routine try_find(id: Integer) -> User?
routine try_parse(text: Text) -> Integer?
routine try_connect(host: Text) -> Socket?
```

### Built-in Methods

```suflae
let value: Integer? = try_get()

# Check if has value
if value.is_valid():
    show("Has value")

if value.is_none():
    show("No value")

# Get with default
let num = value.or(42)

# Transform value if present
let doubled: Integer? = value.select((x) => x * 2)

# Chain operations
let result: Text? = value
    .select((x) => x * 2)
    .select((x) => x.to_text())
```

## Result<T> - Expected Failures

### The "Why" of Result

Use `Result<T>` when:

- Operations can fail with **expected, recoverable errors**
- You need rich error information
- Errors should be handled explicitly by the caller
- The failure is part of normal program flow

### Key Design: User writes `!` function, Compiler generates `check_`

**Critical:** Users NEVER manually write `-> Result<T>` return types. Instead:

1. User writes a `!` function with `fail`
2. Compiler automatically generates the `check_` variant returning `Result<T>`

```suflae
record DivisionError follows Crashable:
    message: Text

    routine crash_message() -> Text:
        return me.message

# ✅ CORRECT - User writes ! function with throw
routine divide!(a: Integer, b: Integer) -> Integer:
    if b == 0:
        throw DivisionError(message: "Division by zero")  # Crashes on error
    return a // b
# Compiler generates: check_divide(a: Integer, b: Integer) -> Result<Integer>
#                     try_divide(a: Integer, b: Integer) -> Integer?

# ❌ WRONG - Never manually write Result<T> return type
routine check_divide(a: Integer, b: Integer) -> Result<Integer>:
    # COMPILE ERROR: check_ functions are compiler-generated only
```

### The Crashable Protocol

All error types must implement the `Crashable` protocol:

```suflae
protocol Crashable:
    routine crash_message() -> Text

# Custom error type
record FileError follows Crashable:
    path: Text
    reason: Text

    routine crash_message() -> Text:
        return f"File error at '{me.path}': {me.reason}"

# User writes ! function with throw
routine open_file!(path: Text) -> File:
    unless File.exists(path):
        throw FileError(path: path, reason: "Not found")
    return File.open(path)
# Compiler generates: check_open_file(path: Text) -> Result<File>
#                     try_open_file(path: Text) -> File?
```

### Custom Error Types

```suflae
record ValidationError follows Crashable:
    field_name: Text
    reason: Text
    code: Integer

    routine crash_message() -> Text:
        return f"Validation failed for {me.field_name}: {me.reason} (code: {me.code})"

# User writes ! function with throw
routine validate_email!(email: Text) -> Text:
    unless email.contains("@"):
        throw ValidationError(
            field_name: "email",
            reason: "Missing @ symbol",
            code: 1001
        )

    unless email.length() > 3:
        throw ValidationError(
            field_name: "email",
            reason: "Too short",
            code: 1002
        )

    return email
# Compiler generates: check_validate_email(email: Text) -> Result<Text>
#                     try_validate_email(email: Text) -> Text?
```

### Pattern Matching on Result

```suflae
# Constructor does the parsing - use check_ prefix since it can fail
let result = check_Integer("42")

# Pattern match - check for Crashable types
when result:
    is Crashable e => show(f"Error: {e.crash_message()}")
    else value => show(f"Parsed: {value}")  # Auto-unwrapped

# Match specific error types
when result:
    is ValidationError e => show(f"Validation: {e.crash_message()}")
    is ParseError e => show(f"Parse error: {e.crash_message()}")
    else n => show(f"Number: {n}")
```

### Error Propagation with ?

The `?` operator propagates errors when calling compiler-generated `check_` functions:

```suflae
# User writes ! function that calls other ! functions
routine process_file!(path: Text) -> Data:
    let content = read_file!(path)         # Crashes if fails
    let parsed = JsonValue!(content)       # Constructor parses, can crash
    let validated = validate!(parsed)      # Crashes if fails
    return validated
# Compiler generates: check_process_file(path: Text) -> Result<Data>
#                     try_process_file(path: Text) -> Data?

# Using the compiler-generated check_ functions with ? operator:
let result = check_process_file("data.json")
when result:
    is Crashable e => show(f"Error: {e.crash_message()}")
    else data => process(data)
```

### Function Naming Convention

**User writes `!` functions, compiler generates prefixed variants:**

```suflae
# User writes:
routine divide!(a: Integer, b: Integer) -> Integer      # with throw
routine connect!(url: Text) -> Connection               # with throw
routine write_file!(path: Text, data: Text)             # with throw

# Compiler generates:
# check_divide(a: Integer, b: Integer) -> Result<Integer>
# check_connect(url: Text) -> Result<Connection>
# check_write_file(path: Text, data: Text) -> Result<None>
# try_divide(a: Integer, b: Integer) -> Integer?
# try_connect(url: Text) -> Connection?
# try_write_file(path: Text, data: Text) -> None?

# Type constructors follow the same pattern:
# User writes: Integer.__create__!(text: Text) -> Integer   # with throw
# Compiler generates: check_Integer(text) -> Result<Integer>
#                     try_Integer(text) -> Integer?

# Usage:
let number = Integer!("42")            # Crashes on invalid input (user-written)
let number = check_Integer("42")       # Returns Result<Integer> (compiler-generated)
let number = try_Integer("42")         # Returns Integer? (compiler-generated)

# Plain constructor only exists if it CANNOT fail
let point = Point(x: 1.0, y: 2.0)      # Always succeeds
# Integer("42") DOES NOT EXIST - parsing can fail
```

## Exceptions - Unexpected Failures

### The "Why" of Exceptions

Use exceptions (try-catch-finally) when:

- Errors are **unexpected and exceptional**
- The error should propagate up automatically (not manually with `?`)
- You need cleanup code that runs regardless of errors (finally)
- Working with APIs that can fail with exceptions

### Basic Syntax

```suflae
try:
    let file = File.open("data.txt")
    let content = file.read_all()
    process(content)
catch FileNotFoundError e:
    show(f"File not found: {e.message}")
catch PermissionError e:
    show(f"Permission denied: {e.message}")
catch Crashable e:
    show(f"Unknown error: {e.crash_message()}")
finally:
    show("Cleanup always runs")
```

### Using `throw` for Exceptions

Use `throw` with error types (no wrapper):

```suflae
# ! suffix means this can fail with exceptions
routine divide!(a: Integer, b: Integer) -> Integer:
    if b == 0:
        throw DivisionByZeroError(message: "Cannot divide by zero")  # No wrapper
    return a / b

# Raise custom exception
record InvalidConfigError follows Crashable:
    key: Text
    reason: Text

    routine crash_message() -> Text:
        return f"Invalid config for '{me.key}': {me.reason}"

routine load_config!(path: Text) -> Config:
    unless File.exists(path):
        throw FileNotFoundError(path: path, reason: "Config not found")

    let content = File.read!(path)
    let config = parse_config(content)

    unless config.is_valid():
        throw InvalidConfigError(
            key: config.invalid_key,
            reason: "Missing required value"
        )

    return config
```

### Function Naming Convention

Use the `!` suffix for functions that can fail with exceptions:

```suflae
routine divide!(a: Integer, b: Integer) -> Integer
routine open_file!(path: Text) -> File
routine parse_json!(text: Text) -> JsonValue
routine connect!(url: Text) -> Connection
```

### Difference: `return` vs `throw`

```suflae
record MyError follows Crashable:
    message: Text

    routine crash_message() -> Text:
        return me.message

# Return error - caller handles it
routine check_operation() -> Result<Integer>:
    return MyError(message: "Failed")  # Returns error, doesn't fail

# Raise error - exception propagates
routine crash_operation!() -> Integer:
    throw MyError(message: "Failed")  # Raises exception

# Usage
let result1 = check_operation()  # Gets Result<Integer>, can handle error
when result1:
    is MyError e => show("Handled error"),
    else value => show(f"Value: {value}")

try:
    let result2 = crash_operation!()  # Exception propagates
catch MyError e:
    show("Caught exception")
```

### Multiple Catch Blocks

```suflae
try:
    let result = risky_operation()
    process(result)
catch NetworkError e:
    show("Network problem")
    retry_connection()
catch ParseError e:
    show("Parse failed")
    use_default_data()
catch TimeoutError e:
    show("Operation timed out")
    cancel_operation()
catch Crashable e:
    show(f"Unexpected error: {e.crash_message()}")
    log_error(e)
```

### Finally Block

The `finally` block **always executes**, even if there's a return or exception:

```suflae
routine process_file(path: Text) -> Data?:
    let file = None

    try:
        file = File.open!(path)
        let data = file.read_all!()
        return process(data)
    catch FileError e:
        show(f"File error: {e.message}")
        absent
    finally:
        # Always runs, even if we returned above
        unless file is None:
            file.close()
        show("Cleanup complete")
```

### Re-failing Exceptions

```suflae
try:
    dangerous_operation()
catch Crashable e:
    log_error(e)
    throw e  # Re-fail the same exception
```

### Exception Hierarchy

Built-in exceptions follow a hierarchy:

```
Crashable (protocol)
├── ValueError
├── TypeError
├── NetworkError
│   ├── ConnectionError
│   ├── TimeoutError
│   └── HostNotFoundError
├── FileError
│   ├── FileNotFoundError
│   ├── PermissionError
│   └── DiskFullError
├── ParseError
│   ├── JsonParseError
│   └── XmlParseError
└── RuntimeError
    ├── DivisionByZeroError
    ├── IndexOutOfBoundsError
    └── NullReferenceError
```

## Lookup<T> - Three-Way Results

### The "Why" of Lookup

Use `Lookup<T>` when:

- Operations can fail with errors (like `Result<T>`)
- OR the item might not be found (like `Maybe<T>`)
- You need to distinguish between "error occurred" and "not found"
- Database queries, cache lookups, search operations

### Key Design: The `absent` Keyword

`Lookup<T>` is triggered when a function contains the `absent` keyword:

```suflae
# This generates find_ prefix (Lookup<T>)
routine get_user(id: Integer) -> User:
    let db = connect_database()
    unless db.is_connected():
        throw DatabaseError(message: "Cannot connect to database")

    unless db.has_user(id):
        absent  # Keyword: indicates "value not found"

    return db.get_user(id)

# Compiler generates these variants:
# - find_get_user(id) -> Lookup<User>  (main variant - three-way result)
# - try_get_user(id) -> User?          (ignores errors, returns None on error or absent)
# - get_user!(id) -> User              (raises exception on error or absent)

# Note: Base get_user(id) raises AbsentValueError if absent is hit
```

### Compiler Generation Rules

The presence of `throw` and `absent` determines which variants are generated:

| `throw` | `absent` | Generated variants                                         |
|---------|----------|------------------------------------------------------------|
| no      | no       | Compile Error - `!` functions must have `fail` or `absent` |
| no      | yes      | `try_` only                                                |
| yes     | no       | `try_`, `check_`                                           |
| yes     | yes      | `try_`, `find_`                                            |

```suflae
# Rule 1: No throw, no absent
# → Compile Error (! functions must have throw or absent)
routine calculate!(a: Integer, b: Integer) -> Integer:
    return a + b  # ERROR: No throw or absent in ! function

# Rule 2: Has absent but NO throw
# → Generates: try_ only
routine get_item!(id: Integer) -> Item:
    unless storage.has(id):
        absent  # Only absent, no throw
    return storage.get(id)

# Generated: try_get_item() -> Item?
# User wrote: get_item!() -> Item (crashes on absent with AbsentValueError)

# Rule 3: Has throw but NO absent
# → Generates: try_, check_
routine process_data!(input: Text) -> Data:
    if input.is_empty():
        throw ValidationError(message: "Empty input")
    return Data(input)

# Generated: try_process_data() -> Data?
#            check_process_data() -> Result<Data>
# User wrote: process_data!() -> Data (crashes on fail)

# Rule 4: Has BOTH throw AND absent
# → Generates: try_, find_
routine get_user!(id: Integer) -> User:
    if id == 0:
        throw ValidationError(message: "Invalid ID")

    unless database.has(id):
        absent  # Has both throw and absent → generates find_

    return database.get(id)

# Generated: try_get_user() -> User?
#            find_get_user() -> Lookup<User>
# User wrote: get_user!() -> User (crashes on fail or absent with AbsentValueError)
```

### Pattern Matching on Lookup

Three-way pattern matching distinguishes errors, absence, and values using `is None` for the absent case:

```suflae
let result = find_get_user(42)

# Three-way pattern match
when result:
    is Crashable e => show(f"Error: {e.crash_message()}"),   # From throw keyword
    is None => show("User not found"),                       # From absent keyword
    else user => show(f"Found: {user.name}")                 # From return - auto-unwrapped

# Match specific error types
when result:
    is DatabaseError e => show(f"DB error: {e.crash_message()}"),
    is ValidationError e => show(f"Validation: {e.crash_message()}"),
    is None => show("Not found"),  # Pattern matches the absent case
    else user => show(f"User: {user.name}")
```

### Function Naming Convention

**User writes `!` functions with `throw` AND `absent`, compiler generates `find_` variants:**

```suflae
# User writes ! function with both throw and absent:
routine get_user!(id: Integer) -> User      # with throw AND absent
routine get_cache_entry!(key: Text) -> Value    # with throw AND absent
routine get_config!(name: Text) -> Config       # with throw AND absent

# Compiler generates:
# find_get_user(id: Integer) -> Lookup<User>
# find_get_cache_entry(key: Text) -> Lookup<Value>
# find_get_config(name: Text) -> Lookup<Config>
# try_get_user(id: Integer) -> User?
# try_get_cache_entry(key: Text) -> Value?
# try_get_config(name: Text) -> Config?
```

### Built-in Methods

```suflae
let result: Lookup<User> = find_get_user(42)

# Check status
if result.is_valid():
    show("Has value")

if result.is_none():
    show("Not found")

if result.is_error():
    show("Error occurred")

# Get with default (on error or None)
let user = result.or(User.guest())

# Transform value if present
let name: Lookup<Text> = result.select((u) => u.name)

# Convert to Maybe (treats errors as None)
let maybe: User? = result.to_maybe()

# Convert to Result (treats None as error)
let as_result: Result<User> = result.to_result(NotFoundError(message: "User not found"))
```

### Combining find_ with try_

When you have `absent`, the compiler generates `try_` and `find_` but NOT `check_`:

```suflae
# The base function with absent keyword
routine get_from_cache(key: Text) -> Value:
    unless cache.is_connected():
        throw CacheError(message: "Cache unavailable")

    unless cache.has(key):
        absent  # Triggers Lookup<T> generation

    return cache.get(key)

# Compiler generates:

# 1. try_ variant - Maybe (treats errors and absent the same)
let maybe: Value? = try_get_from_cache("key")
when maybe:
    is None => show("Either error or not found")
    value => show(f"Found: {value}")

# 2. find_ variant - Lookup (distinguishes errors from absent)
let lookup: Lookup<Value> = find_get_from_cache("key")
when lookup:
    is Crashable e => show(f"Error: {e.crash_message()}")
    is None => show("Not found")  # Pattern matches absent
    else value => show(f"Found: {value}")

# 3. ! variant - User writes explicitly
routine get_from_cache!(key: Text) -> Value:
    # Same implementation - fails with exception on error or absent

# 4. Base variant - Also raises on error or absent
let value: Value = get_from_cache("key")
# Fails with AbsentValueError if absent is hit
```

### Working with All Type Categories

`Lookup<T>` works uniformly across all types:

```suflae
# Lookup with records
routine get_point(id: Integer) -> Point:
    unless database.connected():
        throw DatabaseError(message: "Not connected")
    unless database.has_point(id):
        absent  # Triggers find_get_point()
    return database.get_point(id)

# Generated: find_get_point() -> Lookup<Point>

# Lookup with entities
routine get_session(token: Text) -> Session:
    unless validate_token(token):
        throw InvalidTokenError(token: token)
    unless session_exists(token):
        absent  # Triggers find_get_session()
    return fetch_session(token)

# Generated: find_get_session() -> Lookup<Session>
```

### Complete Example: Cache with Lookup

```suflae
record CacheError follows Crashable:
    message: Text

    routine crash_message() -> Text:
        return f"Cache error: {me.message}"

record Cache:
    items: dict<Text, Value>
    connected: Boolean

    # Base function with absent keyword
    routine get(key: Text) -> Value:
        unless me.connected:
            throw CacheError(message: "Cache disconnected")

        unless me.items.has(key):
            absent  # Triggers Lookup<T> generation

        return me.items.get(key)

# Compiler generates:
# - try_get(key) -> Value?
# - find_get(key) -> Lookup<Value>
# Note: Base get(key) raises AbsentValueError if absent is hit

# User can write ! variant explicitly:
    routine get!(key: Text) -> Value:
        # Same implementation - raises on error or absent

# Usage
let cache = Cache(items: dict<Text, Value>(), connected: true)

# Use find_ for three-way handling
let result = cache.find_get("user_42")
when result:
    is CacheError e:
        show("Cache error, try database")
        fallback_to_database()
    is None:  # Pattern matches absent keyword
        show("Not in cache, fetch from database")
        fetch_and_cache("user_42")
    else value:
        show(f"Cache hit: {value}")
        use(value)

# Use try_ for simple presence check
let maybe = cache.try_get("user_42")
unless maybe:
    show("Not available (error or not found)")
    return
show(f"Got: {maybe}")

# Use ! for must-exist scenarios (if defined)
let value = cache.get!("user_42")  # Raises exception on error or absent
show(f"Value: {value}")
```

## When to Use Each Mechanism

| Situation                                  | Use         | Example                                 |
|--------------------------------------------|-------------|-----------------------------------------|
| Value might not exist                      | `Maybe<T>`  | Simple lookups, dictionary access       |
| Expected failure with error info           | `Result<T>` | Validation, parsing user input          |
| Query that can error OR not be found       | `Lookup<T>` | Database queries, cache lookups         |
| Unexpected/exceptional failures            | Exceptions  | File I/O, network errors, system errors |
| Need automatic error propagation           | Exceptions  | Deep call stacks                        |
| Need explicit error handling at each level | `Result<T>` | Business logic, API boundaries          |
| Need cleanup code regardless of errors     | try-finally | Resource management                     |

## Combining All Three

```suflae
record ValidationError follows Crashable:
    field_name: Text
    reason: Text

    routine crash_message() -> Text:
        return f"Validation error in {me.field_name}: {me.reason}"

# Maybe: Optional environment variable
routine try_get_config_path() -> Text?:
    let env_path = Environment.try_get("CONFIG_PATH")
    unless env_path:
        return None
    return env_path

# Result: User writes ! function with throw, compiler generates check_
routine validate_config!(config: Config) -> Config:
    unless config.has_required_fields():
        throw ValidationError(
            field_name: "required_fields",
            reason: "Missing required fields"
        )

    unless config.port > 0:
        throw ValidationError(
            field_name: "port",
            reason: "Invalid port number"
        )

    return config
# Compiler generates: check_validate_config(config: Config) -> Result<Config>
#                     try_validate_config(config: Config) -> Config?

# Exception: Unexpected file I/O errors
routine load_and_validate_config!() -> Config:
    try:
        # Maybe: Try to get custom path
        let path = try_get_config_path().or("./config.json")

        # Exception: File operations can fail unexpectedly
        let content = File.read!(path)
        let config = JsonValue!(content)  # Constructor parses

        # Result: Validate with expected errors
        let validated = check_validate_config(config)
        when validated:
            is Crashable e:
                show(f"Validation failed: {e.crash_message()}")
                absent
            else cfg:
                return cfg

    catch FileNotFoundError e:
        show("Config file not found, using defaults")
        return Config.default()

    catch JsonParseError e:
        show(f"Invalid JSON: {e.message}")
        absent

    catch Crashable e:
        show(f"Unexpected error: {e.crash_message()}")
        absent

    finally:
        show("Config loading complete")
```

## Exception Safety in Actors

In Suflae's actor model (shared entities), exceptions are **isolated to the actor**:

```suflae
shared entity Worker:
    task_count: Integer

    public routine __create__():
        me.task_count = 0

    public routine process_task!(data: Text) -> Result:
        try:
            me.task_count += 1
            let parsed = parse!(data)
            let result = compute!(parsed)
            return result

        catch ParseError e:
            # Exception caught within actor
            show(f"Parse failed: {e.message}")
            me.task_count -= 1  # Rollback
            throw e  # Re-fail to caller

        catch Crashable e:
            # Unexpected error
            show(f"Task failed: {e.crash_message()}")
            me.task_count -= 1
            throw e

# Usage
let worker = Worker()

try:
    let result = worker.process_task!("invalid data")
catch ParseError e:
    show("Worker reported parse error")
catch Crashable e:
    show("Worker crashed")
```

## Comparison: Maybe vs Result vs Lookup vs Exceptions

| Aspect                 | `Maybe<T>` (T?)               | `Result<T>`                         | `Lookup<T>`                             | Exceptions (try-catch)              |
|------------------------|-------------------------------|-------------------------------------|-----------------------------------------|-------------------------------------|
| **Purpose**            | Represent absence of value    | Represent success or error          | Represent error, absence, or value      | Handle unexpected errors            |
| **Return values**      | Value or `None`               | Value or error type                 | Value, error type, or `None`            | Raises to caller                    |
| **Naming**             | `try_` prefix                 | `check_` prefix                     | `find_` prefix                          | `!` suffix (user-written)           |
| **Trigger**            | `absent` only in `!` function | `throw` only in `!` function        | `throw` AND `absent` in `!` function    | Function uses `throw`               |
| **Error info**         | No error information          | Rich error via `Crashable` protocol | Rich error via `Crashable` protocol     | Rich error via `Crashable` protocol |
| **Pattern match**      | `None` or value               | `is Crashable e` or `else value`    | `is Crashable e` / `is None` / `else v` | `catch ErrorType e`                 |
| **Use case**           | Optional data, simple lookups | Expected failures                   | Queries, caches, complex lookups        | Unexpected failures                 |
| **Propagation**        | `?` returns None              | `?` propagates error                | `?` propagates error or None            | Automatic (raises up stack)         |
| **Auto-unwrap**        | After `unless` check          | In `else` branch                    | In `else` branch                        | N/A                                 |
| **Multiple errors**    | N/A                           | Via different `Crashable` types     | Via different `Crashable` types         | Multiple catch blocks               |
| **User writes**        | `foo!()` with `absent` only   | `foo!()` with `throw` only          | `foo!()` with `throw` AND `absent`      | `!` suffix for crashable version    |
| **Compiler generates** | `try_` only                   | `try_`, `check_`                    | `try_`, `find_`                         | Nothing (user writes `!`)           |
| **Base raises?**       | Yes (with `AbsentValueError`) | Yes (on `throw`)                    | Yes (with `AbsentValueError` or error)  | Yes (user-defined `!` functions)    |
| **Cleanup**            | N/A                           | Manual                              | Manual                                  | `finally` block                     |

## Best Practices

### Use Maybe for Optional Data

```suflae
# ✅ Good - Clear that user might not exist
routine try_find_user(id: Integer) -> User?:
    return database.try_get(id)

# ❌ Avoid - Exception for normal "not found" case
routine find_user!(id: Integer) -> User:
    let user = database.try_get(id)
    unless user:
        throw UserNotFoundError()  # Too heavy for expected case
    return user
```

### Use Result for Expected Failures

```suflae
# ✅ Good - Validation failures are expected
routine check_validate(data: Text) -> Result<Data>:
    if data.is_empty():
        return ValidationError(field_name: "data", reason: "Cannot be empty")
    return parse(data)

# ❌ Avoid - Exception for expected validation failure
routine validate!(data: Text) -> Data:
    if data.is_empty():
        throw ValidationError()  # Should use Result instead
    return parse(data)
```

### Use Exceptions for Unexpected Errors

```suflae
# ✅ Good - File I/O is unpredictable
routine load_file!(path: Text) -> Text:
    return File.read!(path)  # Can fail with FileNotFoundError, etc.

# ❌ Avoid - Too verbose for I/O operations and manually trying to add Result<Text>
routine load_file(path: Text) -> Result<Text>:
    # Wrapping every I/O operation is tedious
    try:
        return File.read!(path)
    catch FileError e:
        return e
```

### Always Use Finally for Cleanup

```suflae
# ✅ Good - Guaranteed cleanup
routine with_resource!() -> Data:
    let resource = None
    try:
        resource = acquire_resource!()
        return resource.use()
    catch Crashable e:
        show(f"Error: {e.crash_message()}")
        absent
    finally:
        unless resource is None:
            resource.release()

# ❌ Avoid - Resource might leak on exception
routine with_resource_bad() -> Data?:
    let resource = acquire_resource!()
    let result = resource.use()
    resource.release()  # Never called if use() raises!
    return result
```

## See Also

- [RazorForge Error Handling](RazorForge-Error-Handling.md) - Error handling in RazorForge
- [Suflae Protocols](Suflae-Protocols.md) - The `Crashable` protocol
- [Pattern Matching](Pattern-Matching.md) - Using `when` with Maybe/Result
- [Suflae Concurrency Model](Suflae-Concurrency-Model.md) - Exception safety in actors
- [Suflae Data Types](Suflae-Data-Types.md) - Type system overview
