# Choices in Suflae

## Overview

A `choice` in Suflae represents a value that can be one of a small, fixed set of **states** or options.

## The "Why" of Choices

Use a `choice` when a value can be one of a small, fixed set of:

- Application status values (loading, running, paused, error)
- User roles (admin, editor, viewer)
- Event types (connect, disconnect, message)
- Any discrete set of named options

## The Switch Analogy

Think of a `choice` as a **light switch**:

- It can only be in one of a few defined positions (`On`, `Off`, `Dimmed`)
- The position is always clear and unambiguous
- You can't have invalid states

## Core Semantics

### Simple Value Type for States

A `choice` is a simple value type used for clarity and type safety. It prevents you from accidentally using an invalid
state.

```suflae
choice AppStatus:
    LOADING
    RUNNING
    PAUSED
    ERROR

var current_status = AppStatus.LOADING

# ... later ...
current_status = AppStatus.RUNNING

# 'when' expressions are perfect for handling choices
when current_status:
    is AppStatus.LOADING => show("Please wait...")
    is AppStatus.RUNNING => show("Welcome!")
    else => alert("An error occurred.")
```

### Explicit Value Assignment

Choices can have explicit integer values assigned to each variant. This is useful when you need specific numeric codes (
like HTTP status codes, error codes, etc.):

```suflae
choice HttpStatus:
    OK(200)
    CREATED(201)
    BAD_REQUEST(400)
    NOT_FOUND(404)
    SERVER_ERROR(500)

let status = HttpStatus.OK
show(status.to_integer())  # Output: 200
```

**Rules for explicit values:**

- Values must be integer literals in parentheses: `VARIANT_NAME(value)`
- If no value is specified, the choice uses zero-based auto-increment (0, 1, 2, ...)
- You can mix explicit and implicit values (implicit values increment from the last explicit value)
- Explicit values are accessible via the `to_integer()` method

**Mixed explicit and implicit example:**

```suflae
choice ErrorCode:
    SUCCESS(0)
    WARNING        # Implicitly 1
    ERROR(100)
    FATAL          # Implicitly 101

show(ErrorCode.WARNING.to_integer())  # Output: 1
show(ErrorCode.FATAL.to_integer())    # Output: 101
```

## Key Rules

* Represents a selection from a finite set of named states.
* Makes your code self-documenting and safe.

## User-Defined Methods on Choices

**Choices CAN have methods!** You can add custom behavior to choice types using extension methods:

```suflae
choice Direction:
    NORTH
    SOUTH
    EAST
    WEST

# Add user-defined methods
routine Direction.opposite(me: Direction) -> Direction:
    return when me:
        is NORTH => SOUTH
        is SOUTH => NORTH
        is EAST => WEST
        is WEST => EAST

routine Direction.turn_right(me: Direction) -> Direction:
    return when me:
        is NORTH => EAST
        is EAST => SOUTH
        is SOUTH => WEST
        is WEST => NORTH

# Usage:
let dir = Direction.NORTH
let opposite = dir.opposite()      # SOUTH
let right = dir.turn_right()       # EAST
```

**Why this works:**

- ✅ Choices have a **stable structure** (fixed set of cases, no payloads)
- ✅ Methods can safely switch on `me` to provide functionality
- ✅ Like Java enums - very useful pattern

**Why variants CANNOT have methods:**

- ❌ Variants are **local-only boxes** for immediate unpacking
- ❌ Variant structure is **unstable** (different payloads per case)
- ❌ The **payload** has the methods you need, not the variant
- ✅ Variants force pattern matching (good practice!)

## Compiler-Generated Methods and Operators

All choices automatically get these built-in methods:

| Method Signature                                   | Type     | Description                                                                                      |
|----------------------------------------------------|----------|--------------------------------------------------------------------------------------------------|
| `ChoiceType.__eq__(you: Me)`                       | Operator | Equality operator `==` - compares two choice values                                              |
| `ChoiceType.__ne__(you: Me)`                       | Operator | Inequality operator `!=` - checks if two choice values differ                                    |
| `is`, `isnot`                                      | Operator | Type check - verifies if a value is of a specific choice type                                    |
| `to_text(me: ChoiceType) -> Text`                  | Instance | Returns the name of the case as a string (e.g., `"LOADING"`)                                     |
| `hash(me: ChoiceType) -> Integer`                  | Instance | Provides a hash value, making choice usable as a dictionary key                                  |
| `to_integer(me: ChoiceType) -> Integer`            | Instance | Returns the zero-based integer value (e.g., `LOADING -> 0`, `RUNNING -> 1`)                      |
| `all_cases() -> List<ChoiceType>`                  | Common   | Returns a list of all possible cases, allowing iteration                                         |
| `ChoiceType.__create__!(from: Text) -> ChoiceType` | Common   | Parses a string into a choice case (e.g., `"LOADING" -> AppStatus.LOADING`). Crashes if invalid. |

**Note:**

- Operator overloads use `__eq__`, `__ne__` syntax
- All instance methods receive `me` as the first parameter
- Common methods are called on the type itself (e.g., `AppStatus.from_text("LOADING")` or `AppStatus.all_cases()`)

## Example Usage

```suflae
choice AppStatus:
    LOADING
    RUNNING
    PAUSED
    ERROR

let status = AppStatus.RUNNING

# Using instance methods
show(status.to_text())      # Output: "RUNNING"
show(status.to_integer())   # Output: 1
show(status.hash())         # Output: (some hash value)

# Using common methods
let parsed = try_AppStatus("PAUSED")
show(parsed)  # Output: AppStatus.PAUSED

# Iterating all cases
for case in AppStatus.all_cases():
    show(case.to_text())
# Output: "LOADING", "RUNNING", "PAUSED", "ERROR"

# Equality checks
show(status == RUNNING)  # Output: true
show(status != ERROR)    # Output: true
```

## Complete Example

```suflae
choice UserRole:
    ADMIN
    EDITOR
    VIEWER
    GUEST

choice Permission:
    READ
    WRITE
    DELETE
    MANAGE_USERS

entity User:
    public var name: Text
    public var role: UserRole

public routine User.has_permission(perm: Permission) -> Bool:
    when me.role:
        is ADMIN => return true  # Admins can do anything
        is EDITOR => return perm != MANAGE_USERS
        is VIEWER => return perm == READ
        is GUEST => return false

# Using choices
let alice = User("Alice", ADMIN)
let bob = User("Bob", EDITOR)

show(alice.has_permission(DELETE))       # Output: true
show(bob.has_permission(MANAGE_USERS))   # Output: false

# Choices as dictionary keys
let role_colors: Dict<UserRole, Text> = {}
role_colors[ADMIN] = "red"
role_colors[EDITOR] = "blue"
role_colors[VIEWER] = "green"
role_colors[GUEST] = "gray"

# Logging all roles
for role in UserRole.all_cases:
    show(f"{role}: {role_colors[role]}")
```

## Pattern Matching with Choices

Choices work seamlessly with `when` expressions:

```suflae
choice HttpStatus:
    OK
    NOT_FOUND
    SERVER_ERROR
    UNAUTHORIZED

routine handle_response(status: HttpStatus):
    when status:
        is OK => show("Success!")
        is NOT_FOUND => show("Page not found")
        is SERVER_ERROR => show("Server error occurred")
        is UNAUTHORIZED => show("Please log in")
```

## Additional Examples

### Choice Methods for State Management

```suflae
choice LogLevel:
    DEBUG
    INFO
    WARN
    ERROR

# User-defined methods
routine LogLevel.should_log(me: LogLevel, threshold: LogLevel) -> Bool:
    return me.to_integer() >= threshold.to_integer()

routine LogLevel.color_code(me: LogLevel) -> Text:
    return when me:
        is DEBUG => "gray"
        is INFO => "blue"
        is WARN => "yellow"
        is ERROR => "red"

# Usage
let current_level = LogLevel.WARN
let threshold = LogLevel.INFO

if current_level.should_log(threshold):
    show(f"[{current_level.to_text()}] Message")  # Colored based on level
```

### Choice Operators

```suflae
choice HttpStatus:
    OK
    NOT_FOUND
    SERVER_ERROR

# User-defined comparison methods
routine HttpStatus.is_success(me: HttpStatus) -> Bool:
    return me == OK

routine HttpStatus.is_error(me: HttpStatus) -> Bool:
    return me != OK

routine HttpStatus.to_code(me: HttpStatus) -> Integer:
    return when me:
        is OK => 200
        is NOT_FOUND => 404
        is SERVER_ERROR => 500

# Usage
let status = HttpStatus.NOT_FOUND
if status.is_error():
    show(f"HTTP {status.to_code()}: {status.to_text()}")
```

### Parsing from Strings

```suflae
choice AppMode:
    DEVELOPMENT
    STAGING
    PRODUCTION

routine get_mode_from_env(env_var: Text) -> AppMode:
    let parsed = AppMode.from_text(env_var)
    when parsed:
        is None => return AppMode.DEVELOPMENT  # Default
        else mode => return mode

# Usage
let mode = get_mode_from_env("PRODUCTION")  # AppMode.PRODUCTION
let invalid = get_mode_from_env("INVALID")  # AppMode.DEVELOPMENT (default)
```

## Limitations

### No Arithmetic Operations

Choice values do **not** support arithmetic operations. You cannot add, subtract, multiply, or perform any math on
choice values:

```suflae
choice HttpStatus:
    OK: 200
    NOT_FOUND: 404

let status = HttpStatus.OK

# ❌ These are INVALID:
# let x = status + 1
# let y = status * 2
# let z = OK + NOT_FOUND

# ✅ Valid operations:
let code = status.to_integer()  # Get the underlying integer value
let equal = status == OK        # Equality comparison
let different = status != OK    # Inequality comparison
```

**Why no arithmetic?**

- Choices are **semantic identifiers**, not numbers
- Adding `OK + NOT_FOUND` has no meaningful interpretation
- If you need arithmetic, extract the `.to_integer()` value first
- This prevents accidental misuse and maintains type safety

### No Custom Operator Overloading

Choices only support the compiler-generated operators (`==`, `!=`, `is`, `isnot`). You **cannot** define custom operator
overloads on choice types:

```suflae
# ❌ INVALID - Cannot overload operators on choices
routine HttpStatus.__add__(you: Me) -> HttpStatus:
    ...

routine HttpStatus.__lt__(you: Me) -> Bool:
    ...

# ✅ Valid - Use regular methods instead
routine HttpStatus.is_error(me: HttpStatus) -> Bool:
    return me.to_integer() >= 400
```

**Why no operator overloading?**

- Choices are simple enumerated values, not algebraic types
- The built-in `==`/`!=` operators are sufficient for all comparison needs
- Custom operators would confuse the purpose of choices
- Use methods for any additional behavior

## See Also

- [Suflae Variants](Suflae-Variants.md)—Tagged unions with data payloads (NO methods allowed!)
- [Suflae Records](Suflae-Records.md)—Value types with custom data
- [Suflae Entities](Suflae-Entities.md)—Reference types with identity
- [Suflae Data Types](Suflae-Data-Types.md)—Overview of the type system
