# Cake Code Style Guide

## Comments
Use `#` for comments:
```cake
# This is a comment
let x = 42  # Inline comment
```

## Naming Conventions

### Variables and Functions (Recipes)
Use snake_case:
```cake
let user_name = ''Alice''
let total_count = 42

recipe calculate_total(items: List<Item>) -> Integer:
    # Calculate sum
```

### Types and Classes
Use PascalCase:
```cake
class UserAccount:
    user_id: Integer
    created_at: DateTime
    
    recipe __init__(id: Integer):
        me.user_id = id
        me.created_at = DateTime.now()

value Point:
    x: Decimal
    y: Decimal
```

### Initialization
Use `__init__` recipe for constructors:
```cake
class Person:
    name: Text
    age: Integer
    
    recipe __init__(name: Text, age: Integer):
        me.name = name
        me.age = age

let person = Person(''Alice'', 30)
```

## Recipe Documentation
Use `###` for documentation:
```cake
### Calculate the factorial of a number
### 
### Args:
###   n: The number to calculate factorial for
###
### Returns:
###   The factorial of n
###
### Example:
###   factorial(5)  # Returns 120
recipe factorial(n: Integer) -> Integer:
    unless n > 0:
        return 1
    
    return n * factorial(n - 1)
```

## Indentation-Based Blocks

Cake uses Python-style indentation (no `end` keyword):
```cake
recipe example():
    if condition:
        do_something()
        if nested:
            do_nested()
    
    for item in items:
        process(item)
```

### No Single-Line Branches
Always use proper indentation:
```cake
# Wrong
if condition: do_something()

# Right
if condition:
    do_something()
```