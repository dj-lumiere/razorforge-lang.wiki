# Maybe and Result in RazorForge

## Overview

`Maybe<T>` and `Result<T>` are **compiler-provided language features** for handling optional values and errors. They use
special syntax and integrate deeply with control flow, pattern matching, and the protocol system.

**Key principle: No wrapper functions** - The type signature determines the behavior.

## Maybe<T> - Optional Values

### The "Why" of Maybe

Use `Maybe<T>` (or the shorthand `T?`) when:

- A value might not exist
- Operations might fail to produce a result (without being an error)
- You need to represent "absence" or "nothing"

### Syntax

RazorForge provides two equivalent syntaxes:

```razorforge
# Shorthand syntax (preferred)
let value: s32? = try_find(id)

# Explicit syntax (for clarity)
let value: Maybe<s32> = try_find(id)
```

### Creating Maybe Values

**No wrapper functions** - Just return the value or `None`:

```razorforge
# Return None or value directly
routine try_find(id: s32) -> User? {
    unless database.has(id) {
        return None
    }
    return database.get(id)  # Direct return, automatically wrapped by type signature
}

# Direct value return (automatically wrapped by Maybe<T> signature)
routine try_parse(text: Text) -> s32? {
    if text.is_numeric() {
        return text.to_s32()  # Type signature makes this Maybe<s32>
    }
    return None
}

# Assignment - type signature determines wrapping
let some_value: s32? = 42      # Becomes Maybe<s32> due to s32? type
let no_value: s32? = None      # Explicit None
let regular: s32 = 42          # Regular s32, not Maybe
```

### Unwrapping with Control Flow

RazorForge provides **auto-unwrapping** after null checks:

```razorforge
let result: s32? = try_divide(10, 2)

# unless pattern - early return on None
unless result {
    show("Division failed")
    return
}
# result is AUTO-UNWRAPPED here to s32
show(f"Result: {result}")  # result is s32, not s32?
```

### Pattern Matching

```razorforge
let value: User? = try_find(42)

when value {
    is None => show("Not found")
    else user => show(f"Found: {user.name}")
}
```

### Chaining Operations

```razorforge
# The ? operator for early return on None
routine process_user(id: s32) -> Text? {
    let user = try_find_user(id)?         # Returns None if user not found
    let profile = try_get_profile(user)?  # Returns None if profile missing
    let bio = try_get_bio(profile)?       # Returns None if bio empty
    return bio.format()
}

# Equivalent to:
routine process_user_verbose!(id: s32) -> Text {
    let user = try_find_user(id)
    unless user {
        absent
    }

    let profile = try_get_profile(user)
    unless profile {
        absent
    }

    let bio = try_get_bio(profile)
    unless bio {
        absent
    }

    return bio.format()
}
```

### Function Naming Convention

Compiler uses `try_` prefix for functions returning `Maybe<T>`:

```razorforge
routine try_find(id: s32) -> User?           # Returns User or None
routine try_s32(text: Text) -> s32?        # Returns s32 or None
routine try_connect(host: Text) -> Socket?   # Returns Socket or None
```

### Built-in Methods

```razorforge
let value: s32? = try_get()

# Check if has value
if value.is_valid() {
    show("Has value")
}

if value.is_none() {
    show("No value")
}

# Get with default
let num = value.or(42)  # Returns the value or 42

# Transform value if present
let doubled: s32? = value.select((x) => x * 2)

# Chain operations
let result: Text? = value
    .select((x) => x * 2)
    .select((x) => x.to_text())
```

### Working with All Type Categories

`Maybe<T>` works uniformly across all types except for `Maybe<T>`:

```razorforge
# Maybe with records
let point: Point? = try_get_position()

# Maybe with entities
let user: User? = try_find_user(id)

# Maybe with residents
routine try_get_logger() -> SystemLogger? {
    # ...
}
```

## Result<T> - Error Handling

### The "Why" of Result

Use `Result<T>` when:

- Operations can fail with meaningful error information
- You need to propagate errors up the call stack
- Errors are expected and should be handled explicitly

### Key Design: User writes `!` function, Compiler generates `check_`

**Critical:** Users NEVER manually write `-> Result<T>` return types. Instead:

1. User writes a `!` function with `throw`
2. Compiler automatically generates the `check_` variant returning `Result<T>`

```razorforge
record DivisionError follows Crashable {
    message: Text

    routine crash_message() -> Text {
        return me.message
    }
}

# ✅ CORRECT - User writes ! function with throw
routine divide!(a: s32, b: s32) -> s32 {
    if b == 0 {
        throw DivisionError(message: "Division by zero")  # Crashes on error
    }
    return a / b
}
# Compiler generates: check_divide(a: s32, b: s32) -> Result<s32>
#                     try_divide(a: s32, b: s32) -> s32?

# ❌ WRONG - Never manually write Result<T> return type
routine check_divide(a: s32, b: s32) -> Result<s32> {
    # COMPILE ERROR: check_ functions are compiler-generated only
}
```

### The Crashable Protocol

All error types must implement the `Crashable` protocol:

```razorforge
protocol Crashable {
    routine crash_message() -> Text
}

# Custom error type
record FileError follows Crashable {
    path: ValueText<letter32, 256>
    reason: ValueText<letter32, 256>

    routine crash_message() -> Text {
        return f"File error at '{me.path}': {me.reason}"
    }
}

# User writes ! function with throw
routine open_file!(path: Text) -> File {
    unless File.exists(path) {
        throw FileError(path: path, reason: "Not found")
    }
    return File.open(path)
}
# Compiler generates: check_open_file(path: Text) -> Result<File>
#                     try_open_file(path: Text) -> File?
```

### Custom Error Types

```razorforge
record ValidationError follows Crashable {
    field_name: ValueText<letter32, 256>,
    reason: ValueText<letter32, 256>,
    code: s32

    routine crash_message() -> Text {
        return f"Validation failed for {me.field_name}: {me.reason} (code: {me.code})"
    }
}

# User writes ! function with throw
routine validate_email!(email: Text) -> Text {
    unless email.contains("@") {
        throw ValidationError(
            field_name: "email",
            reason: "Missing @ symbol",
            code: 1001
        )
    }

    unless email.length() > 3 {
        throw ValidationError(
            field_name: "email",
            reason: "Too short",
            code: 1002
        )
    }

    return email
}
# Compiler generates: check_validate_email(email: Text) -> Result<Text>
#                     try_validate_email(email: Text) -> Text?
```

### Pattern Matching on Result

```razorforge
# Constructor does the parsing - use check_ prefix since it can fail
let result = check_s32("42")

# Pattern match - check for Crashable types
when result {
    is Crashable e => show(f"Error: {e.crash_message()}")
    else value => show(f"Parsed: {value}")  # Auto-unwrapped
}

# Match specific error types
when result {
    is ValidationError e => show(f"Validation: {e.crash_message()}")
    is ParseError e => show(f"Parse error: {e.crash_message()}")
    else n => show(f"Number: {n}")
}
```

### Error Propagation with ?

The `?` operator propagates errors up the call stack when calling compiler-generated `check_` functions:

```razorforge
# User writes ! function that calls other ! functions
routine process_file!(path: Text) -> Data {
    let content = read_file!(path)         # Crashes if fails
    let parsed = JsonValue!(content)       # Constructor parses, can crash
    let validated = validate!(parsed)      # Crashes if fails
    return validated
}
# Compiler generates: check_process_file(path: Text) -> Result<Data>
#                     try_process_file(path: Text) -> Data?

# Using the compiler-generated check_ functions with ? operator:
let result = check_process_file("data.json")
when result {
    is Crashable e => show(f"Error: {e.crash_message()}")
    else data => process(data)
}
```

### Function Naming Convention

**User writes `!` functions, compiler generates prefixed variants:**

```razorforge
# User writes:
routine divide!(a: s32, b: s32) -> s32          # with fail
routine connect!(url: Text) -> Connection        # with fail
routine write_file!(path: Text, data: Text)      # with fail

# Compiler generates:
# check_divide(a: s32, b: s32) -> Result<s32>
# check_connect(url: Text) -> Result<Connection>
# check_write_file(path: Text, data: Text) -> Result<None>
# try_divide(a: s32, b: s32) -> s32?
# try_connect(url: Text) -> Connection?
# try_write_file(path: Text, data: Text) -> None?

# Type constructors follow the same pattern:
# User writes: s32.__create__!(text: Text) -> s32   # with fail
# Compiler generates: check_s32(text) -> Result<s32>
#                     try_s32(text) -> s32?

# Usage:
let number = s32!("42")            # Crashes on invalid input (user-written)
let number = check_s32("42")       # Returns Result<s32> (compiler-generated)
let number = try_s32("42")         # Returns s32? (compiler-generated)

# Plain constructor only exists if it CANNOT fail
let point = Point(x: 1.0, y: 2.0)  # Always succeeds
```

### Using `throw` for Crashing

Use `throw` for returning and the `!` suffix for function name when you want to **crash the program** on error:

```razorforge
# ! suffix means this can crash
routine divide!(a: s32, b: s32) -> s32 {
    if b == 0 {
        throw DivisionError(message: "Division by zero")  # Crashes program
    }
    return a // b
}

# Calling code
let result = divide!(10, 0)  # Program crashes with DivisionError
```

### Difference: `return` vs `throw`

```razorforge
record MyError follows Crashable {
    message: ValueText<letter32, 256>

    routine crash_message() -> Text<letter32> {
        return me.message.to_text()
    }
}

# Return error - caller handles it
routine check_operation() -> Result<s32> {
    return MyError(message: "Failed")  # Returns error, doesn't crash
} # Compiler generated

# Fail - program crashes
routine crash_operation!() -> s32 {
    throw MyError(message: "Failed")  # Crashes immediately
}

# Usage
let result1 = check_operation()  # Gets Result<s32>, can handle error
when result1 {
    is MyError e => show("Handled error")
    else value => show(f"Value: {value}")
}

let result2 = crash_operation!()  # Program terminates if error occurs
```

### Multiple Error Types via Crashable

Because all errors implement `Crashable`, you can return different error types:

```razorforge
record NetworkError follows Crashable {
    code: s32
    message: ValueText<letter32, 256>

    routine crash_message() -> Text {
        return f"Network error {me.code}: {me.message}"
    }
}

record ParseError follows Crashable {
    line: s32
    column: s32
    reason: ValueText<letter32, 256>

    routine crash_message() -> Text {
        return f"Parse error at {me.line}:{me.column} - {me.reason}"
    }
}

routine check_fetch_and_parse(url: Text) -> Result<Data> {
    let response = check_http_get(url)
    when response {
        is Crashable e => {
            # Can wrap or transform errors
            return NetworkError(
                code: 500,
                message: e.crash_message()
            )
        },
        else data => {
            let parsed = check_Data(data)  # Constructor parses
            when parsed {
                is Crashable e => return e,  # Propagate parse error directly
                else result => return result
            }
        }
    }
}
```

### Built-in Methods

```razorforge
let result: Result<s32> = check_s32("42")

# Check if successful
if result.is_valid() {
    show("Success")
}

# Check if error
when result {
    is Crashable => show("Is error")
    else => show("Is value")
}

# Unwrap with default
let value = result.or(0)

# Transform value if Ok
let doubled: Result<s32> = result.select((x) => x * 2)

# Transform error
let mapped_error: Result<s32> = result.select((e) => {
    return CustomError(message: e.crash_message())
})
```

### Combining Maybe and Result

It is not possible.

## Lookup<T> - Three-Way Results

### The "Why" of Lookup

Use `Lookup<T>` when:

- Operations can fail with errors (like `Result<T>`)
- OR the item might not be found (like `Maybe<T>`)
- You need to distinguish between "error occurred" and "not found"
- Database queries, cache lookups, search operations

### Key Design: The `absent` Keyword

`Lookup<T>` is triggered when a function with `!` suffix contains the `absent` keyword:

```razorforge
# User writes the ! function with absent keyword
routine get_user!(id: u64) -> User {
    let db = connect_database()
    unless db.is_connected() {
        throw DatabaseError(message: "Cannot connect to database")
    }

    unless db.has_user(id) {
        absent  # Keyword: indicates "value not found"
    }

    return db.get_user(id)
}

# Compiler automatically generates these safe variants:
# - find_get_user(id) -> Lookup<User>  (three-way result: error/absent/value)
# - try_get_user(id) -> User?          (ignores errors, returns None on error or absent)

# User wrote:
# - get_user!(id) -> User              (crashes on error or absent with AbsentValueError)
```

### Compiler Generation Rules

**Users write the `!` suffix function, and the compiler generates the safe variants:**

| `throw` | `absent` | Generated variants                                          |
|---------|----------|-------------------------------------------------------------|
| no      | no       | Compile Error - `!` functions must have `throw` or `absent` |
| no      | yes      | `try_` only                                                 |
| yes     | no       | `try_`, `check_`                                            |
| yes     | yes      | `try_`, `find_`                                             |

```razorforge
# Rule 1: No throw, no absent
# → Compile Error (! functions must have throw or absent)
routine calculate!(a: s32, b: s32) -> s32 {
    return a + b  # ERROR: No throw or absent in ! function
}

# Rule 2: User writes ! function with absent but NO throw
# → Compiler generates: try_ only
routine get_item!(id: u64) -> Item {
    unless storage.has(id) {
        absent  # Only absent, no throw
    }
    return storage.get(id)
}
# Compiler generates:
#   try_get_item() -> Item?
# User wrote:
#   get_item!() -> Item (crashes on absent with AbsentValueError)

# Rule 3: User writes ! function with fail but NO absent
# → Compiler generates: try_, check_
routine process_data!(input: Text) -> Data {
    if input.is_empty() {
        throw ValidationError(message: "Empty input")
    }
    return Data(input)
}
# Compiler generates:
#   try_process_data() -> Data?
#   check_process_data() -> Result<Data>
# User wrote:
#   process_data!() -> Data (crashes on fail)

# Rule 4: User writes ! function with BOTH throw AND absent
# → Compiler generates: try_, find_
routine get_user!(id: u64) -> User {
    if id == 0 {
        throw ValidationError(message: "Invalid ID")
    }

    unless database.has(id) {
        absent  # Has both fail and absent → generates find_
    }

    return database.get(id)
}
# Compiler generates:
#   try_get_user() -> User?
#   find_get_user() -> Lookup<User>
# User wrote:
#   get_user!() -> User (crashes on fail or absent with AbsentValueError)
```

### Pattern Matching on Lookup

Three-way pattern matching distinguishes errors, absence, and values using `is None` for the absent case:

```razorforge
let result = find_get_user(42)

# Three-way pattern match
when result {
    is Crashable e => show(f"Error: {e.crash_message()}")  # From fail
    is None => show("User not found")                      # From absent keyword
    else user => show(f"Found: {user.name}")               # From return - auto-unwrapped
}

# Match specific error types
when result {
    is DatabaseError e => show(f"DB error: {e.crash_message()}")
    is ValidationError e => show(f"Validation: {e.crash_message()}")
    is Crashable e => unreachable!()
    is None => show("Not found")  # Pattern matches the absent case
    else user => show(f"User: {user.name}")
}
```

### Function Naming Convention

Use the `find_` prefix for functions returning `Lookup<T>`:

```razorforge
routine find_user(id: u64) -> Lookup<User>
routine find_cache_entry(key: Text) -> Lookup<Value>
routine find_config(name: Text) -> Lookup<Config>
```

### Built-in Methods

```razorforge
let result: Lookup<User> = find_user(42)

# Check status
if result.is_valid() {
    show("Has value")
}

if result.is_none() {
    show("Not found")
}

if result.is_error() {
    show("Error occurred")
}

# Get with default (on error or None)
let user = result.or(User.guest())

# Transform value if present
let name: Lookup<Text> = result.select((u) => u.name)

# Convert to Maybe (treats errors as None)
let maybe: User? = result.to_maybe()

# Convert to Result (treats None as error)
let as_result: Result<User> = result.to_result(UserNotFoundError(message: "User not found"))
```

### How Compiler Generation Works

When you write a `!` function with `absent`, the compiler generates safe variants:

```razorforge
# User writes the ! function
routine get_from_cache!(key: Text) -> Value {
    unless cache.is_connected() {
        throw CacheError(message: "Cache unavailable")
    }

    unless cache.has(key) {
        absent  # Triggers Lookup<T> generation
    }

    return cache.get(key)
}

# Compiler automatically generates:

# 1. try_ variant - Maybe (treats errors and absent the same)
# Generated automatically from get_from_cache!
let maybe: Value? = try_get_from_cache("key")
when maybe {
    is None => show("Either error or not found")
    else value => show(f"Found: {value}")
}

# 2. find_ variant - Lookup (distinguishes errors from absent)
# Generated automatically from get_from_cache!
let lookup: Lookup<Value> = find_get_from_cache("key")
when lookup {
    is Crashable e => show(f"Error: {e.crash_message()}")
    is None => show("Not found")  # Pattern matches absent
    else value => show(f"Found: {value}")
}

# 3. ! variant - User-written crashable version
let value: Value = get_from_cache!("key")
# Crashes with AbsentValueError if absent is hit
```

### Working with All Type Categories

`Lookup<T>` works uniformly across all types:

```razorforge
# Lookup with records - User writes ! function
routine get_point!(id: u64) -> Point {
    unless database.connected() {
        throw DatabaseError(message: "Not connected")
    }
    unless database.has_point(id) {
        absent  # Triggers Lookup<T> generation
    }
    return database.get_point(id)
}
# Compiler generates: try_get_point() -> Point?
#                     find_get_point() -> Lookup<Point>

# Lookup with entities - User writes ! function
routine get_session!(token: Text) -> Session {
    unless validate_token(token) {
        throw InvalidTokenError(token: token)
    }
    unless session_exists(token) {
        absent  # Triggers Lookup<T> generation
    }
    return fetch_session(token)
}
# Compiler generates: try_get_session() -> Session?
#                     find_get_session() -> Lookup<Session>

# Lookup with residents - User writes ! function
routine get_logger!(name: Text) -> SystemLogger {
    unless logging_enabled() {
        throw LoggingDisabledError()
    }
    unless has_logger(name) {
        absent  # Triggers Lookup<T> generation
    }
    return fetch_logger(name)
}
# Compiler generates: try_get_logger() -> SystemLogger?
#                     find_get_logger() -> Lookup<SystemLogger>
```

### Complete Example: Cache with Lookup

```razorforge
record CacheError follows Crashable {
    message: ValueText<letter32, 256>

    routine crash_message() -> Text {
        return f"Cache error: {me.message}"
    }
}

record Cache {
    items: Dict<ValueText<letter32, 256>, Value>,
    connected: bool

    # User writes the ! function with absent keyword
    routine get!(key: ValueText<letter32, 256>) -> Value {
        unless me.connected {
            throw CacheError(message: "Cache disconnected")
        }
    
        unless me.items.has(key) {
            absent  # Triggers Lookup<T> generation
        }
    
        return me.items.get(key)
    }
}

# Compiler automatically generates:
# - try_get(key) -> Value?
# - find_get(key) -> Lookup<Value>

# Usage
let cache = Cache(items: Dict<ValueText<letter32, 256>, Value>(), connected: true)

# Use find_ for three-way handling (compiler-generated)
let result = cache.find_get("user_42")
when result {
    is CacheError e => {
        show("Cache error, try database")
        fallback_to_database()
    }
    is Crashable e => unreachable!()
    is None => {  # Pattern matches absent keyword
        show("Not in cache, fetch from database")
        fetch_and_cache("user_42")
    }
    else value => {
        show(f"Cache hit: {value}")
        use(value)
    }
}

# Use try_ for simple presence check (compiler-generated)
let maybe = cache.try_get("user_42")
unless maybe {
    show("Not available (error or not found)")
    return
}
show(f"Got: {maybe}")

# Use ! for must-exist scenarios (user-written)
let value = cache.get!("user_42")  # Crashes if error or absent
show(f"Value: {value}")
```

## Comparison: Maybe vs Result vs Lookup vs fail

| Aspect                 | `Maybe<T>` (T?)                                              | `Result<T>`                             | `Lookup<T>`                                | `throw` (with `!`)              |
|------------------------|--------------------------------------------------------------|-----------------------------------------|--------------------------------------------|---------------------------------|
| **Purpose**            | Represent absence of value                                   | Represent success or error              | Represent error, absence, or value         | Crash program immediately       |
| **Return values**      | Value or `None`                                              | Value or error type                     | Value, error type, or `None`               | Never returns (crashes)         |
| **Naming**             | `try_` prefix                                                | `check_` prefix                         | `find_` prefix                             | `!` suffix                      |
| **User writes**        | `T?` in fields/variables/`routine foo!()` with `absent` only | `routine foo!()` with <br/>`throw` only | `routine foo!()` with `throw` AND `absent` | `routine foo!()` (crashable)    |
| **Compiler generates** | `try_` only (if only `absent`)                               | `try_foo()`, `check_foo()`              | `try_foo()`, `find_foo()`                  | Nothing (user provides `!`)     |
| **Trigger**            | `absent` only in `!` function                                | `throw` only in `!` function            | `throw` AND `absent` in `!` function       | `throw` or `absent` in function |
| **Error info**         | No error information                                         | Rich error via `Crashable` protocol     | Rich error via `Crashable` protocol        | Crash with error info           |
| **Pattern match**      | `None` or value                                              | `is Crashable e` or `else value`        | `is Crashable e` / `is None` / `else v`    | N/A (program terminates)        |
| **Use case**           | Optional data, simple lookups                                | Expected failures                       | Queries, caches, complex lookups           | Unrecoverable errors            |
| **Propagation**        | `?` returns None                                             | `?` propagates error                    | `?` propagates error or None               | Propagates up stack, crashes    |
| **Auto-unwrap**        | After `unless` check                                         | In `else` branch                        | In `else` branch                           | N/A                             |
| **Multiple errors**    | N/A                                                          | Via different `Crashable` types         | Via different `Crashable` types            | Any `Crashable` type            |

## Complete Example: File Processing

```razorforge
record FileError follows Crashable {
    path: ValueText<letter32, 256>
    reason: ValueText<letter32, 256>

    routine crash_message() -> Text {
        return f"File error at '{me.path}': {me.reason}"
    }
}

record ParseError follows Crashable {
    line: s32
    message: ValueText<letter32, 256>

    routine crash_message() -> Text {
        return f"Parse error at line {me.line}: {me.message}"
    }
}

# Maybe: Optional configuration
routine try_get_config_path() -> Text? {
    let env_path = Environment.try_get("CONFIG_PATH")
    unless env_path {
        return None
    }
    return env_path
}

# Result: File operations that can fail
routine check_read_file(path: Text) -> Result<Text> {
    unless File.exists(path) {
        return FileError(path: path, reason: "File not found")  # No Error() wrapper
    }

    let content = File.read(path)
    unless content.is_valid() {
        return FileError(path: path, reason: "Failed to read file")
    }

    return content
}

routine check_parse_config(content: Text) -> Result<Config> {
    let lines = content.split("\n")

    for line, index in lines.enumerate() {
        unless line.is_valid_config_line() {
            return ParseError(
                line: index + 1,
                message: "Invalid config syntax"
            )
        }
    }

    # If Config constructor can fail, use check_Config
    # If it cannot fail with validated lines, use Config()
    return Config(lines)  # Assuming cannot fail with validated lines
}

# Combine Maybe and Result
routine check_load_config() -> Result<Config> {
    # Try to get path, use default if not found
    let path = try_get_config_path().or("./config.txt")

    # Read file (can fail)
    let content = check_read_file(path)?

    # Parse config (can fail)
    let config = check_parse_config(content)?

    return config
}

# raise version - crashes on error
routine load_config!() -> Config {
    let path = try_get_config_path().or("./config.txt")

    unless File.exists(path) {
        raise FileError(path: path, reason: "Not found")  # Crashes
    }

    let content = File.read!(path)  # Crashes on I/O error
    return Config!(content)  # Crashes if parse fails
}

# Usage
routine main() {
    let result = check_load_config()

    when result {
        is FileError fe => show(f"File problem: {fe.path} - {fe.reason}"),
        is ParseError pe => show(f"Parse problem at line {pe.line}"),
        is Crashable e => show(f"Unknown error: {e.crash_message()}"),
        else config => {
            show("Config loaded successfully!")
            config.apply()
        }
    }
}
```

## Compiler Magic

Both `Maybe<T>` and `Result<T>` are **compiler-provided** features with special behaviors:

### Auto-wrapping Based on Type Signature

```razorforge
routine try_get() -> s32? {
    return 42  # Compiler wraps in Maybe<s32> due to return type
}

routine check_compute() -> Result<s32> {
    return 100  # Compiler knows this is success value
}

routine check_with_error() -> Result<s32> {
    return MyError(message: "Failed")  # Compiler knows this is error (implements Crashable)
}
```

### Auto-unwrapping

```razorforge
let value: s32? = try_get()
unless value {
    return
}
# value is now s32, not s32?

let result = check_compute()
when result {
    is Crashable e => handle(e),
    else n => {
        # n is s32, not Result<s32>
    }
}
```

### Type narrowing

The compiler tracks whether a value has been checked:

```razorforge
let x: s32? = try_get()

# Before check: x is s32?
# show(x + 1)  # ERROR: Cannot use s32? in arithmetic

unless x {
    return
}

# After check: x is s32
show(x + 1)  # OK: x is narrowed to s32
```

## See Also

- [Suflae Error Handling](Suflae-Error-Handling.md) - Error handling in Suflae
- [RazorForge Protocols](RazorForge-Protocols.md) - The `Crashable` protocol
- [Pattern Matching](Pattern-Matching.md) - Using `when` with Maybe/Result
- [RazorForge Data Types](RazorForge-Data-Types.md) - Type system overview
