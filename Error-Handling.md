# Error Handling

## Custom Errors with Crashable Feature

Both languages support custom error types by implementing the `Crashable` feature:

### RazorForge Custom Errors

```razorforge
struct MyError follows Crashable {
    message: Text
    code: i32
    
    func crash_message() -> Text {
        return f''Error {code}: {message}''
    }
}

# Throwing errors
func risky_operation() -> i32 {
    if something_wrong {
        crash!(MyError { message: ''Operation failed'', code: 500 })
    }
    return 42
}
```

### Cake Custom Errors

```cake
class MyError follows Crashable:
    message: Text
    code: Integer
    
    recipe crash_message() -> Text:
        return f''Error {code}: {message}''

# Throwing errors  
recipe risky_operation() -> Integer:
    if something_wrong:
        crash!(MyError(message: ''Operation failed'', code: 500))
    return 42
```

### Error Information

When `crash!` is invoked, the runtime captures:

- **Stack trace**: Full call stack with function names
- **Location**: File name and line number
- **Context**: Class/module name where error occurred

## Cake Error Handling

### unless-First Pattern

Cake encourages checking error conditions first:

```cake
recipe read_config(path: Text) -> Config:
    let file = File.open(path)
    unless file:
        write(''Cannot open file: {path}'')
        return Config.default()
    
    let content = file.read_all()
    unless content:
        write(''Cannot read file'')
        return Config.default()
    
    let config = Config.parse(content)
    unless config:
        write(''Invalid config format'')
        return Config.default()
    
    return config
```

### Nullable Types (? suffix)

```cake
recipe find_user(id: Integer) -> User?:
    let user = database.try_get_user(id)
    unless user:
        return None
    
    return user

# Usage
let user = try_find_user(42)
unless user:
    write(''User not found'')
    return
# user is auto-unwrapped here
write(f''Found user: {user.name}'')
```

## RazorForge Error Handling

### Nullable Types (? suffix)

```razorforge
# RazorForge also uses ? suffix for nullable
func try_divide(a: i32, b: i32) -> i32? {
    unless b != 0:
        return None
    return a / b
}

# Usage with auto-unwrap
let result: i32? = try_divide(10, 2)
unless result:
    write(''Division failed'')
    return
# result is auto-unwrapped here
write(f''Result: {result}'')
```

### Result Type (check_ prefix) - No Wrappers

```razorforge
func check_parse_number(text: Text) -> Result<i32> {
    # Returns direct value or Error
}

# Usage - check Error first (unhappy-first)
match check_parse_number(''42'') {
    is Error e => write(f''Error: {e}''),
    n => write(f''Number: {n}'')  # Direct value
}
```

### Function Naming Conventions

```razorforge
# try_ prefix for nullable (T?)
func try_find(id: i32) -> User? {
    # Returns User or None
}

# check_ prefix for Result<T> (can error)
func check_divide(a: i32, b: i32) -> Result<i32> {
    if b == 0 {
        return Error(''Division by zero'')
    }
    return a / b  # Direct value, no Ok()
}

# ! suffix for operations that can crash
func divide!(a: i32, b: i32) -> i32 {
    if b == 0 {
        crash!(''Division by zero'')
    }
    return a / b
}
```

### Error Propagation

```razorforge
func check_process() -> Result<Data> {
    let input = check_read_file(''input.txt'')?  # ? propagates Error
    let parsed = check_parse_data(input)?
    let result = check_transform(parsed)?
    return result  # Direct value return
}
```