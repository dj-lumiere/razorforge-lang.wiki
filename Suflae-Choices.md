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
    LOADING,
    RUNNING,
    PAUSED,
    ERROR

var current_status = AppStatus.LOADING

# ... later ...
current_status = AppStatus.RUNNING

# 'when' expressions are perfect for handling choices
when current_status:
    is AppStatus.LOADING => show("Please wait..."),
    is AppStatus.RUNNING => show("Welcome!"),
    else => alert("An error occurred.")
```

## Key Rules

* Represents a selection from a finite set of named states.
* Makes your code self-documenting and safe.

## Available Methods and Operators

| Method / Operator | Type            | Description                                                                                                                     |
|-------------------|-----------------|---------------------------------------------------------------------------------------------------------------------------------|
| `==`, `!=`        | Operator        | Checks for equality between two cases.                                                                                          |
| `is`, `isnot`     | Operator        | Type check - verifies if a value is of a specific choice type.                                                                  |
| `to_text()`       | Instance Method | Returns the name of the case as a string (e.g., `"LOADING"`).                                                                   |
| `hash()`          | Instance Method | Provides a hash value, making choice usable as a dictionary key.                                                                |
| `to_integer()`    | Instance Method | Returns the zero-based integer value of the case (e.g., `LOADING -> 0`).                                                        |
| `all_cases()`     | Common Method   | Returns a list of all possible cases of the choice, allowing for iteration.                                                     |
| `from_text(Text)` | Common Method   | Parses a string into a choice case (e.g., `"LOADING" -> AppStatus.LOADING`). Returns `None` if the string doesn't match a case. |

## Example Usage

```suflae
choice AppStatus:
    LOADING,
    RUNNING,
    PAUSED,
    ERROR

let status = AppStatus.RUNNING

# Using instance methods
show(status.to_text())      # Output: "RUNNING"
show(status.to_integer())   # Output: 1
show(status.hash())         # Output: (some hash value)

# Using common methods
let parsed = AppStatus.from_text("PAUSED")
show(parsed)  # Output: AppStatus.PAUSED

# Iterating all cases
for case in AppStatus.all_cases:
    show(case.to_text())
# Output: "LOADING", "RUNNING", "PAUSED", "ERROR"

# Equality checks
show(status == AppStatus.RUNNING)  # Output: true
show(status != AppStatus.ERROR)    # Output: true
```

## Complete Example

```suflae
choice UserRole:
    ADMIN,
    EDITOR,
    VIEWER,
    GUEST

choice Permission:
    READ,
    WRITE,
    DELETE,
    MANAGE_USERS

entity User:
    public var name: Text
    public var role: UserRole

    public routine has_permission(perm: Permission) -> Boolean:
        when me.role:
            is UserRole.ADMIN => return true,  # Admins can do anything
            is UserRole.EDITOR => return perm != Permission.MANAGE_USERS,
            is UserRole.VIEWER => return perm == Permission.READ,
            is UserRole.GUEST => return false

# Using choices
let alice = User("Alice", UserRole.ADMIN)
let bob = User("Bob", UserRole.EDITOR)

show(alice.has_permission(Permission.DELETE))       # Output: true
show(bob.has_permission(Permission.MANAGE_USERS))   # Output: false

# Choices as dictionary keys
let role_colors: Dict<UserRole, Text> = {}
role_colors[UserRole.ADMIN] = "red"
role_colors[UserRole.EDITOR] = "blue"
role_colors[UserRole.VIEWER] = "green"
role_colors[UserRole.GUEST] = "gray"

# Logging all roles
for role in UserRole.all_cases:
    show(f"{role}: {role_colors[role]}")
```

## Pattern Matching with Choices

Choices work seamlessly with `when` expressions:

```suflae
choice HttpStatus:
    OK,
    NOT_FOUND,
    SERVER_ERROR,
    UNAUTHORIZED

routine handle_response(status: HttpStatus):
    when status:
        is HttpStatus.OK => show("Success!"),
        is HttpStatus.NOT_FOUND => show("Page not found"),
        is HttpStatus.SERVER_ERROR => show("Server error occurred"),
        is HttpStatus.UNAUTHORIZED => show("Please log in")
```

## See Also

- [Suflae Records](Suflae-Records.md)—Value types with custom data
- [Suflae Entities](Suflae-Entities.md)—Reference types with identity
- [Suflae Data Types](Suflae-Data-Types.md)—Overview of the type system
