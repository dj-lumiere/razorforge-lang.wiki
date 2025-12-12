# Routines in Suflae

## Overview

Routines are the primary unit of computation in Suflae. They follow Python-like syntax with colons and indentation
instead of braces. This document covers Suflae-specific syntax; the semantics are largely shared with RazorForge.

For RazorForge routine syntax, see [RazorForge Routines](RazorForge-Routines.md).

---

## Basic Routine Syntax

```suflae
routine name(param1: Type1, param2: Type2) -> ReturnType:
    # body
    return value
```

### No Return Value

Omit the return type or use `-> Blank`:

```suflae
routine log_message(msg: Text) -> Blank:
    show_line(msg)

# Or omit return type (defaults to Blank)
routine log_message(msg: Text):
    show_line(msg)
```

---

## Methods

Methods are routines associated with a type. **Methods MUST be declared outside the type scope** using `Type.method_name` syntax:

```suflae
record Point:
    x: s32
    y: s32

# ✅ Correct: Methods declared outside type scope
routine Point.distance_to(other: Point) -> f64:
    let dx = f64(me.x - other.x)
    let dy = f64(me.y - other.y)
    return (dx * dx + dy * dy).sqrt()

routine Point.move_by(dx: s32, dy: s32):
    me.x = me.x + dx
    me.y = me.y + dy
```

**❌ In-scope methods are BANNED:**

```suflae
# ❌ Compile Error: Methods cannot be declared inside type scope
record Point:
    x: s32
    y: s32

    routine distance_to(other: Point) -> f64:  # ❌ NOT ALLOWED
        # ...
```

**Rationale:**

1. **Consistency** - One syntax for all methods (internal and extensions)
2. **Multi-file organization** - Methods can be split across files naturally
3. **No distinction** - Extension methods and "internal" methods declared identically
4. **Cleaner** - Type definitions show data structure clearly, methods are separate
5. **Simpler** - One way to declare methods, no confusion

### The `me` Keyword

Inside a method, `me` refers to the instance the method is called on:

```suflae
routine Point.is_origin() -> bool:
    return me.x == 0 and me.y == 0

# Usage
let p = Point(x: 0, y: 0)
p.is_origin()  # true
```

### Extension Methods

In Suflae, most types (entity, resident, record) are **open by default**, meaning you can add methods to any type from
anywhere using the same `Type.method_name` syntax:

```suflae
# In your own module, extend a type from another module
import Collections/List

# Add a new method to List<T> - no special keyword needed
routine List.second!<T>() -> T:
    return me[1]

# Now you can use it
let items = List<Integer>()
items.push(10)
items.push(20)
let val = items.second!()  # Returns 20
```

This works because there's no distinction between "internal" and "extension" methods - all methods are declared the same
way with `Type.method_name()`.

#### Extension Methods in Separate Files

You can organize extension methods in separate files while keeping them in the same namespace as the type. This enables clean separation of concerns:

```suflae
# File: stdlib/Collections/List.sf
namespace Collections

public entity List<T>:
    # Core implementation...
```

```suflae
# File: stdlib/Collections/List.Algorithms.sf (separate file!)
namespace Collections  # SAME namespace - this is key!

# Extension methods for List<T>
public routine List.sort<T>()
where T follows Comparable:
    # Sorting algorithm

public routine List.reverse<T>():
    # Reversal algorithm
```

```suflae
# File: stdlib/Collections/List.Conversions.sf (another separate file!)
namespace Collections  # SAME namespace

# More extension methods
public routine List.to_set<T>() -> Set<T>
where T follows Hashable:
    return Set(me)
```

**Key Rules for Extension Methods in Separate Files:**

1. **Same namespace required** - Extension methods MUST use the same namespace as the type they extend
2. **No import needed** - When you `import Collections/List`, all methods in the `Collections` namespace are available
3. **Access restrictions** - Extension methods in separate files cannot access private fields of the type
4. **Organization** - Organize by functionality: core vs algorithms vs conversions vs utilities

**Benefits:**
- **Separation of concerns** - Core implementation separate from algorithms/utilities
- **Maintainability** - Easier to find and modify specific functionality
- **Compilation units** - Can compile extension methods separately
- **Team workflow** - Different developers can work on different aspects
- **Reduce file size** - Keep individual files manageable

**Example Usage:**

```suflae
# User code - just import the type
import Collections/List

routine process():
    let items = List<Integer>()
    items.push(3)
    items.push(1)
    items.push(2)

    # All these methods work, regardless of which file they're defined in
    items.sort()            # From List.Algorithms.sf
    items.reverse()         # From List.Algorithms.sf
    let s = items.to_set()  # From List.Conversions.sf
```

**Privacy Rules**: Extension methods follow the standard access modifier rules (see [Access Modifiers](Access-Modifiers.md)):
- ✅ **Same file** - Can access `private`, `public(family)`, `public(module)`, and `public` members
- ✅ **Same module, different file** - Can access `public(module)` and `public` members
- ❌ **Different module** - Can only access `public` members

---

## Routine Variants

### Regular Routine

Standard routine declaration:

```suflae
routine calculate(a: s32, b: s32) -> s32:
    return a + b
```

### Common Routine (Entity-level Static)

`common routine` defines a routine at the entity level (like static methods):

```suflae
entity Counter:
    var count: s32 = 0

common routine Counter.create() -> Counter:
    return Counter(count: 0)

common routine Counter.from_value(initial: s32) -> Counter:
    return Counter(count: initial)

# Usage
let c = Counter.create()  # Called on type, not instance
```

### Suspended Routine (Async)

`suspended routine` marks an asynchronous routine:

```suflae
suspended routine fetch_data(url: Text) -> Text:
    let response = waitfor http.get(url)
    return response.body

suspended routine start():
    let data = waitfor fetch_data("https://api.example.com")
    show(data)
```

---

## Crashable Routines (`!` Suffix)

The `!` suffix indicates a routine that has the potential to crash. This opens the `throw` and `absent` keywords:

```suflae
routine divide!(a: s32, b: s32) -> s32:
    if b == 0:
        throw DivisionByZeroError()
    return a // b

routine get_user!(id: u64) -> User:
    unless database.has(id):
        absent  # Value not found
    return database.get(id)
```

### Compiler-Generated Variants

Based on what keywords a `!` routine uses, the compiler generates safe variants:

| Contains             | Generated Variants                |
|----------------------|-----------------------------------|
| `throw` only         | `try_` (Maybe), `check_` (Result) |
| `absent` only        | `try_` (Maybe)                    |
| `throw` AND `absent` | `try_` (Maybe), `find_` (Lookup)  |

```suflae
# User writes:
routine divide!(a: s32, b: s32) -> s32:
    if b == 0:
        throw DivisionByZeroError()
    return a // b

# Compiler generates:
# - try_divide(a, b) -> Maybe<s32>
# - check_divide(a, b) -> Result<s32>
```

### `@crash_only` Attribute

Use `@crash_only` to prevent the compiler from generating safe variants:

```suflae
@crash_only
routine internal_divide!(a: s32, b: s32) -> s32:
    if b == 0:
        throw DivisionByZeroError()
    return a // b
# No try_/check_/find_ variants generated
```

---

## Parameters

### Required Parameters

```suflae
routine greet(name: Text, age: s32):
    show(f"Hello {name}, you are {age}")
```

### Default Parameters

```suflae
routine greet(name: Text, greeting: Text = "Hello"):
    show(f"{greeting}, {name}!")

# Usage
greet("Alice")                    # "Hello, Alice!"
greet("Bob", greeting: "Hi")      # "Hi, Bob!"
```

### Named Arguments

Use `name: value` syntax to pass arguments by name:

```suflae
routine create_rect(width: s32, height: s32, x: s32 = 0, y: s32 = 0) -> Rect:
    return Rect { width, height, x, y }

# Usage with named arguments
let r = create_rect(width: 100, height: 50, y: 10)
```

---

## Generic Routines

### Basic Generics

```suflae
routine identity<T>(value: T) -> T:
    return value

routine swap<T>(a: T, b: T) -> (T, T):
    return (b, a)

# Usage
let x = identity<s32>(42)
let (a, b) = swap<Text>("first", "second")
```

### Generic Constraints

Use `where` clause to constrain generic types:

```suflae
routine max<T>(a: T, b: T) -> T where T follows Comparable:
    return if a > b then a else b

routine process<T>(data: T) where T: record:
    # T must be a record type

routine convert<T, U>(value: T) -> U where T from U:
    # T must inherit from U
```

### Constraint Types

| Constraint       | Syntax                    | Meaning              |
|------------------|---------------------------|----------------------|
| Protocol/Feature | `T follows Feature`       | T implements Feature |
| Kind             | `T: record` / `T: entity` | T is a specific kind |
| Inheritance      | `T from Base`             | T inherits from Base |

---

## Lambda Expressions

### Arrow Syntax

```suflae
# Single parameter (parentheses optional)
let double = x => x * 2
let square = (x) => x * x  # Can use parentheses if preferred

# Multiple parameters (parentheses required)
let add = (a, b) => a + b

# No parameters (parentheses required)
let get_value = () => 42
```

### Lambda with Type Annotations

```suflae
let typed_add = (a: s32, b: s32) -> s32 => a + b
```

### Restriction: Single Expression Only

**Important**: Lambdas in Suflae are restricted to **single expressions only**. Multiline lambdas are not allowed.

```suflae
# ✅ OK: Single expression
let double = x => x * 2
let add = (a, b) => a + b

# ❌ BANNED: Multiline lambda
let process = data =>:
    let result = transform(data)
    validate(result)
    result

# ✅ OK: Use a named routine instead
routine process(data: Data) -> Result:
    let result = transform(data)
    validate(result)
    return result
```

**Rationale**: Multiline lambdas add complexity without clear benefits over named functions.

### Lambdas as Parameters

```suflae
routine Iterator<T>.select<T, U>(transform: Routine<(T), U>) -> Iterator<U>:
    # implementation

# Usage
let numbers = [1, 2, 3, 4, 5]
let doubled = numbers.select(x => x * 2)
```

---

**Note**: Suflae does not support C-FFI or external routines. For foreign function interfaces and C interop, use [RazorForge](RazorForge-Routines.md) with the [C-Subsystem](RazorForge-C-Subsystem.md).

---

## Special Routines

### Constructor (`__create__`)

Custom constructors for types:

```suflae
routine Point.__create__(x: s32, y: s32) -> Point:
    return Point(x, y)

public routine Animal.__create__(name: Text, species: Text) -> Animal:
    me.name = name
    me.species = species
    return me
```

### Destructor (`__destroy__`)

Cleanup when entity is destroyed:

```suflae
routine Buffer.__destroy__():
    danger!:
        @free(me.data)
```

### Copy (`__copy__`)

Custom copy behavior:

```suflae
routine Buffer.__copy__(other: Buffer) -> Buffer:
    let new_buffer = Buffer.__create__(other.size)
    # Copy data...
    return new_buffer
```

### Operator Overloads

```suflae
routine Point.__add__(other: Point) -> Point:
    return Point(x: me.x + other.x, y: me.y + other.y)

routine Point.__eq__(other: Point) -> bool:
    return me.x == other.x and me.y == other.y

routine Point.__neg__() -> Point:
    return Point(x: -me.x, y: -me.y)
```

---

## Method-Chain Style Constructors

Constructors can be called using method-chain syntax when they have a single argument or use the `forward` keyword for
the first parameter. This enables more fluent, readable type conversions.

### Single-Argument Constructors

When a constructor has exactly one argument, it can be called as a method on that argument:

```suflae
# Constructor declaration
routine s32.__create__!(from_text: Text<letter32>) -> s32:
    # parse text to s32

# Traditional call syntax
let x = s32!("42")

# Method-chain syntax (equivalent)
let x = "42".s32!()
```

### Using `forward` Keyword

For constructors with multiple parameters, use `forward` on the first parameter to enable method-chain syntax:

```suflae
# Constructor with forward keyword
routine s32.__create__!(forward from_text: Text<letter32>, base: s32 = 10) -> s32:
    # parse text to s32 with specified base

# Traditional call syntax
let hex = s32!(from_text: "FF", base: 16)

# Method-chain syntax (equivalent)
let hex = "FF".s32!(base: 16)
```

### Fluent Conversion Chains

Method-chain constructors enable fluent conversion pipelines. Remember: chain length > 1 means each element on its own
line:

```suflae
# Chain multiple conversions - each on its own line
let result = "42"
    .s32!()
    .f64!()

# Complex transformation chain
let processed = raw_input
    .trim()
    .s32!()
    .abs()
    .f64!()

# Single element - no need to break
let parsed = "42".s32!()
```

### Benefits

- **Readability**: `value.TargetType!()` reads more naturally than `TargetType!(value)`
- **Chainability**: Enables fluent conversion pipelines
- **Consistency**: Aligns with other method-chain operations in Suflae

See [Suflae Code Style - Method Chaining](Suflae-Code-Style.md#method-chaining) for full chaining guidelines.

---

## Visibility Modifiers

Suflae uses visibility modifiers before routines:

```suflae
entity Animal:
    var name: Text

    # Public method
    public routine speak() -> Text:
        return f"{me.name} makes a sound"

    # Private helper
    private routine internal_process():
        # ...

    # Family-visible (subclasses)
    public(family) routine protected_method():
        # ...
```

---

## Routine Attributes

### `@crash_only`

Prevents generation of safe variants for `!` routines:

```suflae
@crash_only
routine internal_op!(value: s32) -> s32:
    if value < 0:
        throw ValueError("negative")
    return value
```

---

## Return Statements

### Explicit Return

```suflae
routine add(a: s32, b: s32) -> s32:
    return a + b
```

### Early Return

```suflae
routine get_index!(items: List<s32>, target: s32) -> s32:
    for (index, item) in items.enumerate():
        if item == target:
            return index
    absent
```

### `absent` Return

In `!` routines, use `absent` to indicate "not found":

```suflae
routine get_item!(index: s32) -> Item:
    unless index >= 0 and index < me.length:
        absent
    return me.items[index]
```

---

## Exception Handling in Routines

Suflae supports `try`/`catch`/`finally` for exception handling:

```suflae
routine safe_divide(a: s32, b: s32) -> s32:
    try:
        return a // b
    catch DivisionByZeroError as e:
        show(f"Error: {e.message}")
        return 0

routine process_file(path: Text) -> Text:
    try:
        let file = open(path)
        return file.read_all()
    catch FileNotFoundError:
        return "File not found"
    finally:
        # Cleanup code
        pass
```

---

## Comparison with RazorForge

| Feature            | Suflae                       | RazorForge        |
|--------------------|------------------------------|-------------------|
| Block delimiter    | Colon + indentation          | Braces `{}`       |
| No return type     | `-> None` or omit            | `-> void` or omit |
| Else-if            | `elif`                       | `elseif`          |
| Exception handling | `try`/`catch`/`finally`      | Result-based      |
| Visibility         | `public`, `private` keywords | Same              |

---

## Summary

| Feature           | Syntax                        | Purpose                    |
|-------------------|-------------------------------|----------------------------|
| Basic routine     | `routine name() -> T:`        | Standard function          |
| Method            | `routine Type.name():`        | Instance method            |
| Extension method  | `routine Type.name():`        | Add method to any type     |
| `me` keyword      | `me.field`                    | Reference to instance      |
| Common routine    | `common routine Type.name():` | Entity-level static        |
| Suspended routine | `suspended routine name():`   | Async function             |
| Crashable         | `routine name!():`            | Can throw/absent           |
| Generic           | `routine name<T>():`          | Type parameter             |
| Constraint        | `where T follows P`           | Generic constraint         |
| Lambda            | `x => x * 2`                  | Anonymous function         |
| Constructor       | `__create__`                  | Custom construction        |
| Method-chain ctor | `"42".s32!()`                 | Fluent constructor call    |
| `forward` param   | `forward param: T`            | Enable method-chain syntax |
| Destructor        | `__destroy__`                 | Cleanup on destroy         |
| Operator          | `__add__`, `__eq__`, etc.     | Operator overload          |

## See Also

- [RazorForge Routines](RazorForge-Routines.md) - RazorForge syntax comparison
- [Pattern Matching](Pattern-Matching.md) - `!` routines and error handling patterns
- [Suflae Error Handling](Suflae-Error-Handling.md) - Exception handling
- [Generics](Generics.md) - Generic programming in depth
- [Suflae Control Flow](Suflae-Control-Flow.md) - Control flow statements
