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

Cake uses Python-style indentation:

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

## Pattern Matching Exception

Pattern matching is the ONLY place where single-line syntax is allowed, using `=>`:

### Single-Line Pattern Matching with `=>`

```cake
# Allowed for pattern matching ONLY
when value:
    is None => write(''Nothing''),
    is Integer i => write(f''Number: {i}''),
    is Text t => write(f''String: {t}''),
    else => write(''Unknown'')

# Or with match
match result:
    is Error e => handle_error(e),
    is Success s => process(s)
```

### Multi-Line Pattern Matching with :

```cake
# Use : and indentation for complex patterns
when data:
    is ComplexType(a, b, c):
        let processed = transform(a, b)
        let combined = merge(processed, c)
        return combined
    
    is SimpleType s => return s * 2  # Can mix styles
```

### Method Chaining for Conversions

Single-argument methods can be chained:

```razorforge
let data = List<Integer>()
let shared = data.push(123)
let text = ''42''
let num = text.Integer()        # Parse to Integer
```

Multi-argument methods with `forward` parameter:

```razorforge
recipe Integer(forward a: Text, base: Integer) -> Integer:
    # Parse with base
''42''.Integer(base: 16) # ''42'' goes first due to 'forward'
```

## Indentation Amount

### Standard: 4 Spaces

```cake
recipe process():
    for item in items:        # 4 spaces
        if item.valid:         # 8 spaces
            process(item)      # 12 spaces
```

### Why 4 Spaces?

- **Python compatibility**: Most Python code uses 4 spaces
- **Readability**: Clear visual hierarchy
- **IDE support**: Well-supported by all editors
- **Balance**: Not too shallow (2), not too deep (8)

## Consistency Rules

### Within a File

```cake
# If first indented line uses spaces, entire file must use spaces
# If first indented line uses tabs, entire file must use tabs

# Mixing is an ERROR
recipe bad_example():
    line_one()     # 4 spaces
	line_two()     # Tab - ERROR!
```

## Design Rationale

1. **No top-level statements**: Unless there are no function/struct/class/enum/variant declaration, you should 
   provide a entry point called main.
2. **No single-liners**: "Readability counts"—prevents common bugs
3. **Pattern matching exception**: Justified because patterns are often simple expressions
4. **Flexible tabs/spaces**: Respects team preferences while enforcing consistency