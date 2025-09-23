# Error Handling

## Custom Errors with Crashable Feature

Both languages support custom error types by implementing the `Crashable` feature:

### RazorForge Custom Errors

```razorforge
record MyError follows Crashable {
    message: Text
    code: s32
    
    recipe crash_message() -> Text {
        return f"Error {code}: {message}"
    }
}

# Throwing errors
recipe risky_operation() -> s32 {
    if something_wrong {
        crash!(MyError { message: "Operation failed", code: 500 })
    }
    return 42
}
```

### Cake Custom Errors

```cake
entity MyError follows Crashable:
    message: Text
    code: Integer
    
    recipe crash_message() -> Text:
        return f"Error {code}: {message}"

# Throwing errors  
recipe risky_operation() -> Integer:
    if something_wrong:
        crash!(MyError(message: "Operation failed", code: 500))
    return 42
```

### Error Information

When `crash!` is invoked, the runtime captures:

- **Stack trace**: Full call stack with recipe names
- **Location**: File name and line number
- **Context**: Entity/module name where error occurred

## Cake Error Handling

### unless-First Pattern

Cake encourages checking error conditions first:

```cake
recipe read_config(path: Text) -> Config:
    let file = File.open(path)
    unless file:
        display("Cannot open file: {path}")
        return Config.default()
    
    let content = file.read_all()
    unless content:
        display("Cannot read file")
        return Config.default()
    
    let config = Config.parse(content)
    unless config:
        display("Invalid config format")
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
    display("User not found")
    return
# user is auto-unwrapped here
display(f"Found user: {user.name}")
```

## RazorForge Error Handling

### Maybe Types (? suffix/`Maybe<T>`)

```razorforge
# RazorForge also uses ? suffix for maybe types
recipe try_divide(a: s32, b: s32) -> s32? {
    unless b != 0 {
        return None
    }
    return a / b
}

# Usage with auto-unwrap
let result: s32? = try_divide(10, 2)
unless result {
    display("Division failed")
    return
}
# result is auto-unwrapped here
display(f"Result: {result}")
```

### Result Type (check_ prefix on method)—No Wrappers

```razorforge
recipe check_parse_number(text: Text) -> Result<s32> {
    # Returns direct value or Error
}

# Usage - check Error first (unhappy-first)
whem check_parse_number("42") {
    is Error e => display(f"Error: {e}"),
    n => display(f"Number: {n}")  # Direct value
}
```

### Function Naming Conventions

```razorforge
# try_ prefix for nullable (T?)
recipe try_find(id: s32) -> User? {
    # Returns User or None
}

# check_ prefix for Result<T> (can error)
recipe check_divide(a: s32, b: s32) -> Result<s32> {
    if b == 0 {
        return Error("Division by zero")
    }
    return a / b  # Direct value, no Ok()
}

# ! suffix for operations that can crash
recipe divide!(a: s32, b: s32) -> s32 {
    if b == 0 {
        crash!("Division by zero")
    }
    return a / b
}
```

### Error Propagation

```razorforge
recipe check_process() -> Result<Data> {
    let input = check_read_file("input.txt")?  # ? propagates Error
    let parsed = check_parse_data(input)?
    let result = check_transform(parsed)?
    return result  # Direct value return
}
```
