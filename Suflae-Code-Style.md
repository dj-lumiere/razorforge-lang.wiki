# Suflae Code Style Guide

## Comments

Use `#` for comments:

```suflae
# This is a comment
let x = 42  # Inline comment
```

## Naming Conventions

### Variables and Functions (routines)

Use snake_case:

```suflae
let user_name = "Alice"
let total_count = 42

routine calculate_total(items: List<Item>) -> Integer:
    # Calculate sum
```

#### Routine name rules
1. **NEVER USE "`try_`", "`check_`", "`find_`" prefix for your routines name, as they will be used for error handling
   functions.**

### Types and Entities

Use PascalCase:

```suflae
entity UserAccount:
    user_id: Integer
    created_at: DateTime
    
    public routine __create__(id: Integer):
        me.user_id = id
        me.created_at = DateTime.now()

record Point:
    x: Decimal
    y: Decimal
```

### Entry Point

The `main` routine returns `Blank` (nothing) - no return type or return statement needed:

```suflae
routine main():
    Console.show_line("Hello, Suflae!")
```

### Initialization

Use `__create__` routine for constructors:

```suflae
entity Person:
    name: Text
    age: Integer
    
    public routine __create__(name: Text, age: Integer):
        me.name = name
        me.age = age

let person = Person("Alice", 30)
```

## routine Documentation

Use `###` for documentation:

```suflae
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
routine factorial(n: Integer) -> Integer:
    unless n > 0:
        return 1
    
    return n * factorial(n - 1)
```

## Indentation-Based Blocks

Suflae uses Python-style indentation:

```suflae
routine example():
    if condition:
        do_something()
        if nested:
            do_nested()
    
    for item in items:
        process(item)
```

### No Single-Line Branches

Always use proper indentation:

```suflae
# Wrong
if condition: do_something()

# Right
if condition:
    do_something()
```

## Pattern Matching Exception

Pattern matching is the ONLY place where single-line syntax is allowed, using `=>`:

### Single-Line Pattern Matching with `=>`

```suflae
# Allowed for pattern matching ONLY
when value:
    is None => show("Nothing"),
    is Integer i => show(f"Number: {i}"),
    is Text t => show(f"Text: {t}"),
    else => show("Unknown")

# Or with match
when result:
    is Error e => handle_error(e),
    else s => process(s)
```

### Line Length Limit: 79 Characters

Single-line pattern matching is **disallowed** if it exceeds 79 characters per line:

```suflae
# ❌ WRONG - Line too long (exceeds 79 chars)
when value:
    is VeryLongTypeName x => process_with_very_long_function_name(x, additional_parameter),
    else => show("Unknown")

# ✅ RIGHT - Use multi-line syntax for long expressions
when value:
    is VeryLongTypeName x:
        process_with_very_long_function_name(x, additional_parameter)
    else:
        show("Unknown")

# ✅ ALSO RIGHT - Break into helper function
when value:
    is VeryLongTypeName x => process_value(x),
    else => show("Unknown")
```

**Rule**: If a single-line pattern exceeds 79 characters, use block syntax (`:` with indentation).

### Multi-Line Pattern Matching with :

```suflae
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

```suflae
let data = List<Integer>()
let shared = data.push(123)
let text = "42"
let num = text.Integer()        # Parse to Integer
```

Multi-argument methods with `forward` parameter:

```suflae
routine Integer(forward a: Text, base: Integer) -> Integer:
    # Parse with base
"42".Integer(base: 16) # "42" goes first due to 'forward'
```

## Method Chaining

### One Method Per Line

Method chaining should have **no more than one method call per line**:

```suflae
# ❌ WRONG - Multiple methods on one line
result = data.filter(predicate).map(transform).reduce(combine)

# ✅ RIGHT - One method per line with leading dot
result = data
    .filter(predicate)
    .map(transform)
    .reduce(combine)

# ✅ ALSO RIGHT - Short chains (2 methods) can stay on one line if under 79 chars
result = data.filter(is_valid)
```

**Rules:**

- No more than one method call per line for chains of 3+ methods
- Leading dot (`.`) on continuation lines
- Short chains (2 methods) OK on one line if under 79 characters

### Multi-Line Lambda in Method Chains

Use block syntax for complex lambdas:

```suflae
# ❌ WRONG - Lambda too complex for single line
result = data
    .map(lambda x: transform(x) if x.is_valid() else default_value(x))

# ✅ RIGHT - Use block lambda
result = data
    .map(lambda x:
        if x.is_valid():
            return transform(x)
        else:
            return default_value(x)
    )
```

## Indentation Amount

### Standard: 4 Spaces

```suflae
routine process():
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

```suflae
# If first indented line uses spaces, entire file must use spaces
# If first indented line uses tabs, entire file must use tabs

# Mixing is an ERROR
routine bad_example():
    line_one()     # 4 spaces
	line_two()     # Tab - ERROR!
```

## Actor Model Best Practices

Suflae uses automatic message passing for `shared` entities (actor model). Follow these patterns:

### Prefer Message Passing Over Shared State

```suflae
# ✅ GOOD - Message passing (actor model)
shared entity Counter:
    count: Integer

    routine increment():
        me.count += 1

    routine get_count() -> Integer:
        return me.count

# Automatic message passing
counter.increment()  # Sends message
value = counter.get_count()  # Sends message, waits for response
```

### Avoid Blocking Operations in Actors

```suflae
# ❌ BAD - Blocking in actor
shared entity Worker:
    routine do_work():
        # This blocks the actor's message queue!
        let result = expensive_blocking_call()
        process(result)

# ✅ GOOD - Delegate blocking work
shared entity Worker:
    routine do_work():
        # Spawn separate task for blocking work
        spawn_task(lambda:
            let result = expensive_blocking_call()
            me.process_result(result)  # Send result back as message
        )

    routine process_result(result: Data):
        process(result)
```

### Keep Actor State Private

```suflae
# ❌ BAD - Public mutable state
shared entity BadActor:
    public count: Integer  # Breaks actor encapsulation!

# ✅ GOOD - Private state, public accessors
shared entity GoodActor:
    private count: Integer

    public routine get_count() -> Integer:
        return me.count

    public routine increment():
        me.count += 1
```

## Design Rationale

1. **Entry point returns `Blank`**: The `main` routine has no return type and needs no return statement.
2. **No single-liners**: "Readability counts"—prevents common bugs
3. **Pattern matching exception**: Justified because patterns are often simple expressions
4. **79 character limit**: Enforces readable, concise code; encourages refactoring long expressions
5. **One method per line chaining**: Improves readability and git diffs
6. **Actor model patterns**: Automatic message passing requires specific patterns for best performance
7. **Flexible tabs/spaces**: Respects team preferences while enforcing consistency
