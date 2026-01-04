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
    show(msg)

# Or omit return type (defaults to Blank)
routine log_message(msg: Text):
    show(msg)
```

### No Nested Routines

**Nested routine definitions are banned.** Routines can only be declared at module level or as methods on types.

```suflae
# ❌ BANNED: Nested routine inside another routine
routine outer():
    routine inner():  # CE: Nested routines not allowed
        pass

# ✅ OK: Use module-level private routines instead
private routine helper(x: Integer) -> Integer:
    return x * 2

public routine process(data: List<Integer>) -> List<Integer>:
    return data.select(x => helper(x)).List()
```

**Rationale:**

- Simpler scoping rules - no nested scope chains
- Lambda captures are clear (only from immediate routine scope)
- Encourages explicit data flow through parameters
- Use lambdas for simple inline functions, private routines for complex helpers

### Organizing Helper Routines

Since nested routines and multiline lambdas are both banned, use these patterns for helper functions:

| Need                     | Solution                                  |
|--------------------------|-------------------------------------------|
| Simple one-liner         | Lambda: `let f = x => x * 2`              |
| Reusable type operation  | Extension method: `routine List<T>.sum()` |
| Complex one-off helper   | Private module routine                    |
| Group of related helpers | Separate file in same namespace           |

**Extension methods** are for operations that conceptually belong to the type:

```suflae
# ✅ Good extension method - belongs on List
routine List<T>.sum() -> T requires T follows Addable:
    # ...

# ❌ Bad extension method - too specific, pollutes List's API
routine List<Integer>.calculate_quarterly_tax() -> Integer:
    # ...
```

**Private module routines** are for implementation details:

```suflae
# Helper specific to this module's logic
private routine calculate_tax_for_region(items: List<Integer>, region: Integer) -> Integer:
    var total = 0
    for item in items:
        if item > 0:
            total += item * get_rate(region)
    return total

public routine generate_report(data: List<Integer>):
    let tax = calculate_tax_for_region(data, 5)
    # ...
```

**Namespace organization** for related helpers:

```
MyFeature/
├── Report.sf           # public API
├── ReportHelpers.sf    # private/internal helper routines
└── Report.Formatting.sf # extension methods for formatting
```

---

## Methods

Methods are routines associated with a type. **Methods MUST be declared outside the type scope** using
`Type.method_name` syntax:

```suflae
record Point:
    x: S32
    y: S32

# ✅ Correct: Methods declared outside type scope
routine Point.distance_to(you: Point) -> F64:
    let dx = F64(me.x - you.x)
    let dy = F64(me.y - you.y)
    return (dx * dx + dy * dy).sqrt()

routine Point.abs() -> F64:
    return (F64(me.x) ** 2 + F64(me.y) ** 2).sqrt()
```

**❌ In-scope methods are BANNED:**

```suflae
# ❌ Compile Error: Methods cannot be declared inside type scope
record Point:
    x: S32
    y: S32

    routine distance_to(you: Point) -> F64:  # ❌ NOT ALLOWED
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
routine Point.is_origin() -> Bool:
    return me.x == 0 and me.y == 0

# Usage
let p = Point(x: 0, y: 0)
p.is_origin()  # true
```

### Extension Methods

In Suflae, most types (entity, record) are **open by default**, meaning you can add methods to any type from
anywhere using the same `Type.method_name` syntax:

```suflae
# In your own module, extend a type from another module
import Collections/List

# Add a new method to List<T> - no special keyword needed
routine List.second!<T>() -> T:
    return me[1]

# Now you can use it
let items = List<Integer>()
items.add_last(10)
items.add_last(20)
let val = items.second!()  # Returns 20
```

This works because there's no distinction between "internal" and "extension" methods - all methods are declared the same
way with `Type.method_name()`.

#### Extension Methods in Separate Files

You can organize extension methods in separate files while keeping them in the same namespace as the type. This enables
clean separation of concerns:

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
requires T follows Comparable:
    # Sorting algorithm

public routine List.reverse<T>():
    # Reversal algorithm
```

```suflae
# File: stdlib/Collections/List.Conversions.sf (another separate file!)
namespace Collections  # SAME namespace

# More extension methods
public routine List.to_set<T>() -> Set<T>
requires T follows Hashable:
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
    items.add_last(3)
    items.add_last(1)
    items.add_last(2)

    # All these methods work, regardless of which file they're defined in
    items.sort()            # From List.Algorithms.sf
    items.reverse()         # From List.Algorithms.sf
    let s = items.to_set()  # From List.Conversions.sf
```

**Privacy Rules**: Extension methods follow the standard access modifier rules (
see [Access Modifiers](Suflae-Access-Modifiers.md)):

- ✅ **Same file** - Can access `private`, `internal`, and `public` members
- ✅ **Same module, different file** - Can access `internal` and `public` members
- ❌ **Different module** - Can only access `public` members

---

## Routine Variants

### Regular Routine

Standard routine declaration:

```suflae
routine calculate(a: S32, b: S32) -> S32:
    return a + b
```

### Common Routine (Type-level Static)

`common routine` defines a routine at the type level (like static methods). These have no `me` receiver and are called
on the type itself.

**Types that support `common` routines:**

| Type      | Supports `common`? | Common Use Cases                          |
|-----------|--------------------|-------------------------------------------|
| `entity`  | ✅ YES              | Factory methods, singletons               |
| `record`  | ✅ YES              | Factory methods, parsing, constants       |
| `choice`  | ✅ YES              | Parsing, utilities                        |
| `variant` | ❌ NO               | No routines allowed (unpacking tool only) |

```suflae
entity Counter:
    var count: S32 = 0

common routine Counter.create() -> Counter:
    return Counter(count: 0)

# Usage
let c = Counter.create()  # Called on type, not instance
```

**Examples on other types:**

```suflae
# Record with common routine
record Point:
    x: Decimal
    y: Decimal

common routine Point.origin() -> Point:
    return Point(x: 0.0, y: 0.0)

# Choice with common routine
choice HttpMethod:
    GET
    POST
    PUT
    DELETE

common routine HttpMethod.parse!(text: Text) -> HttpMethod:
    when text:
        "GET" => return HttpMethod.GET
        "POST" => return HttpMethod.POST
        "PUT" => return HttpMethod.PUT
        "DELETE" => return HttpMethod.DELETE
        else => throw ParseError(message: f"Unknown method: {text}")

# Usage
let origin = Point.origin()
let method = HttpMethod.parse!("GET")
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

### Generator Routine (`generate` keyword)

Any routine using the `generate` keyword becomes a generator. The return type must be `Sequence<T>`.

```suflae
routine fibonacci() -> Sequence<Integer>:
    var a = 0
    var b = 1
    loop:
        generate a
        (a, b) = (b, a + b)

for num in fibonacci():
    if num > 100:
        break
    show(num)  # 0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89
```

**Generators are pure iteration machines**, not closures. They have strict limitations:

| Feature            | Allowed                                       |
|--------------------|-----------------------------------------------|
| `generate` keyword | ✅ Yields values to caller                     |
| Infinite loops     | ✅ Allowed (fibonacci example)                 |
| Captures (`given`) | ❌ Not allowed - pass state as parameters      |
| Delegation         | ❌ No `generate from seq` - use explicit loops |
| Bidirectional      | ❌ No `send()` equivalent - one-way only       |

#### Correct: Pass State as Parameters

```suflae
routine count_from(start: Integer) -> Sequence<Integer>:
    var n = start
    loop:
        generate n
        n += 1

for i in count_from(10):
    if i > 15:
        break
    show(i)  # 10, 11, 12, 13, 14, 15
```

#### Correct: Explicit Loops for Flattening

```suflae
routine flatten(lists: List<List<Integer>>) -> Sequence<Integer>:
    for list in lists:
        for item in list:
            generate item
```

#### Generator Rules

| Rule                      | Behavior                                                 |
|---------------------------|----------------------------------------------------------|
| **Return type**           | Must be `Sequence<T>` (CE otherwise)                     |
| **Mixed return/generate** | `return`, `throw`, or `absent` ends iteration            |
| **Nested lambdas**        | `generate` only valid at generator level, not in lambdas |
| **State storage**         | Heap-allocated coroutine frame                           |
| **Error handling**        | Iteration stops, exception propagates to caller          |

#### Why No Captures?

Generators don't support `given` captures because they are pure iteration machines, not closures. If you need external
state, pass it as parameters. This keeps generators simple and predictable.

```suflae
# ❌ Not allowed - no captures
# routine bad() -> Sequence<Integer>:
#     let start = get_start()
#     () given start => ...

# ✅ Pass state as parameter
routine good(start: Integer) -> Sequence<Integer>:
    var n = start
    loop:
        generate n
        n += 1
```

---

## Crashable Routines (`!` Suffix)

The `!` suffix indicates a routine that has the potential to crash. This opens the `throw` and `absent` keywords:

```suflae
routine divide!(a: S32, b: S32) -> S32:
    if b == 0:
        throw DivisionByZeroError()
    return a // b

routine get_user!(id: U64) -> User:
    unless database.has(id):
        absent  # Value not found
    return database.get(id)
```

### Compiler-Generated Variants

Based on what keywords a `!` routine uses, the compiler generates safe variants:

| Contains             | Generated Variants                 |
|----------------------|------------------------------------|
| `absent` only        | `try_` (Maybe)                     |
| `throw` only         | `try_` (Maybe), `check_` (Result)  |
| `throw` AND `absent` | `try_` (Maybe), `lookup_` (Lookup) |

```suflae
# User writes:
routine divide!(a: S32, b: S32) -> S32:
    if b == 0:
        throw DivisionByZeroError()
    return a // b

# Compiler generates:
# - try_divide(a, b) -> Maybe<S32>
# - check_divide(a, b) -> Result<S32>
```

### `@crash_only` Attribute

Use `@crash_only` to prevent the compiler from generating safe variants:

```suflae
@crash_only
routine internal_divide!(a: S32, b: S32) -> S32:
    if b == 0:
        throw DivisionByZeroError()
    return a // b
# No try_/check_/lookup_ variants generated
```

---

## Parameters

### Required Parameters

```suflae
routine greet(name: Text, age: S32):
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
routine create_rect(width: S32, height: S32, x: S32 = 0, y: S32 = 0) -> Rect:
    return Rect(width, height, x, y)

# Usage with named arguments
let r = create_rect(width: 100, height: 50, y: 10)
```

### Varargs (Variable Arguments)

Suflae supports varargs with specific rules:

**Key Rules:**

- Varargs parameter **MUST be FIRST** in the parameter list
- Only **ONE varargs** parameter per routine
- Varargs are **positional** (passed without names)
- All other parameters **MUST be named** when calling

```suflae
# Varargs parameter is first, followed by named parameters
routine format_list(values...: Integer, separator: Text = ", ") -> Text:
    let result = ""
    for value, index in values.enumerate():
        if index > 0:
            result = result + separator
        result = result + value.to_text()
    return result

# ✅ Correct usage - varargs positional, others named
let output1 = format_list(1, 2, 3, separator: "; ")
let output2 = format_list(10, 20, 30, 40, 50)
let output3 = format_list(100)  # Single vararg value

# ❌ COMPILE ERROR - varargs must be positional
# let bad = format_list(values: [1, 2, 3])  # ERROR

# ❌ COMPILE ERROR - non-varargs must be named
# let bad = format_list(1, 2, 3, ", ")  # ERROR: separator must be named
```

**Varargs with required named parameters:**

```suflae
routine print_with_prefix(items...: Text, prefix: Text, uppercase: Bool = false):
    for item in items:
        let output = if uppercase then item.to_uppercase() else item
        show(f"{prefix}{output}")

# ✅ All calls require named parameters after varargs
print_with_prefix("apple", "banana", "cherry", prefix: "Item: ")
print_with_prefix("hello", "world", prefix: ">> ", uppercase: true)

# ❌ COMPILE ERROR - missing required named parameter
# print_with_prefix("test")  # ERROR: 'prefix' is required
```

**Empty varargs:**

```suflae
routine log_errors(errors...: Text, severity: Text = "ERROR"):
    if errors.is_empty():
        show("No errors")
        return
    for error in errors:
        show(f"[{severity}] {error}")

# ✅ Can call with zero varargs (just named parameters)
log_errors(severity: "WARNING")

# ✅ Or with varargs
log_errors("Connection failed", "Timeout", severity: "CRITICAL")
```

```suflae
routine log_errors(errors...: Formattable, severity: Text = "ERROR"):
    for error in errors:
        show(f"[{severity.to_text()}] {error}")

# ✅ Can call with zero varargs (just named parameters)
log_errors(severity: "WARNING")

# ✅ Or with varargs
log_errors("ERROR CODE", 404, ':', "Connection failed", "Timeout", severity: "CRITICAL")
```

**Type of varargs parameter:**

The varargs parameter is always a `List<T>` inside the routine:

```suflae
routine sum_all(numbers...: Integer) -> Integer:
    let total = 0
    # numbers is List<Integer>
    for num in numbers:
        total += num
    return total

let result = sum_all(1, 2, 3, 4, 5)  # Output: 15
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
let x = identity<S32>(42)
let (a, b) = swap<Text>("first", "second")
```

### Generic Constraints

Use `requires` clause to constrain generic types:

```suflae
routine max<T>(a: T, b: T) -> T requires T follows Comparable:
    return if a > b then a else b

routine process<T>(data: T) requires T is record:
    # T must be a record type
```

### Constraint Types

| Constraint       | Syntax                        | Meaning              |
|------------------|-------------------------------|----------------------|
| Protocol/Feature | `T follows Feature`           | T implements Feature |
| Kind             | `T is record` / `T is entity` | T is a specific kind |

---

## Lambda Expressions

Lambdas are anonymous, single-expression functions using the `=>` arrow syntax.

### Arrow Syntax

```suflae
# Single parameter (parentheses optional)
let double = x => x * 2
let square = (x) => x * x

# Multiple parameters (parentheses required)
let add = (a, b) => a + b

# No parameters (parentheses required)
let get_value = () => 42
```

### Type Inference and Annotations

Lambda parameter types are inferred from context. You can also specify them explicitly:

```suflae
# Fully inferred (from context like Seqtools)
list.select(x => x * 2)

# Explicit parameter types
let multiply = (x: Integer, y: Integer) => x * y

# Full type annotation on variable (last type is return type)
let multiply: Routine<Integer, Integer, Integer> = (x, y) => x * y

# Return type is ALWAYS inferred from the expression
# There is no syntax for explicit return type on the lambda itself
```

### Capture Semantics

Lambdas can capture variables from their enclosing scope using the `given` keyword. Captures are **explicit and required
**.

#### Capture Syntax

```suflae
# (params) given (captures) => expr
(x, y) given (data, threshold) => x.value > threshold and y.check(data)

# Single param, single capture - parentheses optional
x given threshold => x > threshold

# No captures - 'given' omitted
x => x * 2
(x, y) => x + y
```

#### Syntax Variations

| Scenario                     | Syntax                        |
|------------------------------|-------------------------------|
| No captures                  | `x => expr`                   |
| Single param, single capture | `x given y => expr`           |
| Multi params, single capture | `(x, y) given z => expr`      |
| Single param, multi captures | `x given (y, z) => expr`      |
| Multi params, multi captures | `(x, y) given (a, b) => expr` |

#### Capture Rules

| Rule         | Description                                                 |
|--------------|-------------------------------------------------------------|
| **Required** | Must declare captures with `given`, otherwise compile error |
| **By name**  | Captures use the same name from enclosing scope             |
| **Storage**  | Compiler decides: records copied, entities by reference     |

```suflae
let threshold = 100              # Integer (record)
let processor = DataProcessor()  # entity

# ✅ Correct
let f = x given (threshold, processor) => x.value > threshold and processor.validate(x)
# threshold: copied into lambda (value type)
# processor: reference captured, refcount++ (entity)

# ❌ CE: 'processor' used but not declared as capture
let bad = x => processor.validate(x)

# ✅ Comparison chaining
let in_range = x given (min, max) => min <= x < max
```

#### What Can Be Captured

**Capture behavior (compiler decides):**

- `record`, `variant`, `choice` - Copied by value (independent copy)
- `entity` - Reference shared (refcount incremented)
- `shared entity` - Thread-safe reference shared (atomic refcount)

```suflae
let threshold = 100              # Integer (record, copied)
let processor = DataProcessor()  # entity (reference shared)

let filtered = list.where(x given (threshold, processor) =>
    x.value > threshold and processor.validate(x))

# Safe to use - processor reference keeps entity alive
```

Unlike RazorForge, Suflae has no ownership restrictions on captures - the garbage collector handles lifetimes
automatically. Any variable can be captured.

### What Lambdas Don't Support

| Feature                | Supported | Alternative                  |
|------------------------|-----------|------------------------------|
| Multi-statement body   | ❌ No      | Use named routine            |
| Trailing lambda syntax | ❌ No      | Use `fn(x => ...)`           |
| Method references      | ❌ No      | Use `x => x.method()`        |
| Recursive lambdas      | ❌ No      | Use named routine            |
| Explicit return type   | ❌ No      | Use variable type annotation |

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
routine Sequence<T>.select<T, U>(transform: Routine<T, U>) -> Sequence<U>:
    # implementation

# Usage
let numbers = [1, 2, 3, 4, 5]
let doubled = numbers.select(x => x * 2)
```

---

## The Routine Type

The `Routine` type represents first-class functions (lambdas, function references). The syntax uses generic parameters
where
**the last type parameter is always the return type**, and all preceding parameters are the input types:

| Syntax                     | Meaning                           |
|----------------------------|-----------------------------------|
| `Routine<Blank>`           | zero params, returns Blank        |
| `Routine<S32>`             | zero params, returns S32          |
| `Routine<S32, Blank>`      | one S32 param, returns Blank      |
| `Routine<S32, S32>`        | one S32 param, returns S32        |
| `Routine<S32, S32, S32>`   | two S32 params, returns S32       |
| `Routine<Text, S32, Bool>` | Text and S32 params, returns Bool |

```suflae
# A routine that takes two S32 and returns S32
let add: Routine<S32, S32, S32> = (a, b) => a + b

# A routine that takes no params and returns S32
let get_value: Routine<S32> = () => 42

# A routine that takes S32 and returns nothing
let log_number: Routine<S32, Blank> = n => show(n)
```

### Why No Tuple Syntax?

You might expect `Routine<(S32, S32), S32>` to group parameters, but Suflae intentionally has **no tuple types**.

**Rationale:**

1. **Tuples lack named fields** - `(42, "hello", true)` is unclear; what does each position mean?
2. **Records are better** - For grouping values, define a record with named fields
3. **Refactoring safety** - Named fields catch errors when you reorder; tuples silently break
4. **Self-documentation** - `point.x` is clearer than `point.0`

For "multiple returns", define a named record:

```suflae
record DivisionResult:
    quotient: S32
    remainder: S32

routine divmod(a: S32, b: S32) -> DivisionResult:
    return DivisionResult(quotient: a // b, remainder: a % b)
```

---

**Note**: Suflae does not support C-FFI or external routines. For foreign function interfaces and C interop,
use [RazorForge](RazorForge-Routines.md) with the [C-Subsystem](RazorForge-C-Subsystem.md).

---

## Special Routines

### Constructor (`__create__`)

Custom constructors for types:

```suflae
routine Point.__create__(x: S32, y: S32) -> Point:
    me.x = x
    me.y = y
    return me

public routine Animal.__create__(name: Text, species: Text) -> Animal:
    me.name = name
    me.species = species
    return me
```

### Copy (`__copy__`)

Custom copy behavior:

```suflae
routine Buffer.__copy__(you: Buffer) -> Buffer:
    let new_buffer = Buffer.__create__(you.size)
    # Copy data...
    return new_buffer
```

### Operator Overloads

```suflae
routine Point.__add__(you: Point) -> Point:
    return Point(x: me.x + you.x, y: me.y + you.y)

routine Point.__eq__(you: Point) -> Bool:
    return me.x == you.x and me.y == you.y

routine Point.__neg__() -> Point:
    return Point(x: -me.x, y: -me.y)
```

---

## Method-Chain Style Constructors

Constructors can be called using method-chain syntax when they have **exactly one argument**. This enables fluent,
readable type conversions.

**Exceptions (NOT chainable):**

- Multi-argument constructors - use traditional call syntax
- `common` routines - no receiver (`me`), must use `Type.method()` syntax

### Single-Argument Constructors

When a constructor has exactly one argument, it can be called as a method on that argument:

```suflae
# Constructor declaration
routine S32.__create__!(from_text: Text) -> S32:
    # parse text to S32

# Traditional call syntax
let x = S32!("42")

# Method-chain syntax (equivalent)
let x = "42".S32!()
```

### Fluent Conversion Chains

Method-chain constructors enable fluent conversion pipelines. Remember: chain length > 1 means each element on its own
line:

```suflae
# Chain multiple conversions - each on its own line
let result = "42"
    .S32!()
    .F64!()

# Complex transformation chain
let processed = raw_input
    .trim()
    .S32!()
    .abs()
    .F64!()

# Single element - no need to break
let parsed = "42".S32!()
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
public routine Animal.speak() -> Text:
    return f"{me.name} makes a sound"

# Private helper
private routine Animal.private_process():
    # ...

# Internal visibility (same module)
internal routine Animal.internal_method():
    # ...
```

---

## Routine Attributes

### `@crash_only`

Prevents generation of safe variants for `!` routines:

```suflae
@crash_only
routine internal_op!(value: S32) -> S32:
    if value < 0:
        throw ValueError("negative")
    return value
```

---

## Return Statements

### Explicit Return

```suflae
routine add(a: S32, b: S32) -> S32:
    return a + b
```

### Early Return

```suflae
routine get_index!(items: List<S32>, target: S32) -> S32:
    for (index, item) in items.enumerate():
        if item == target:
            return index
    absent
```

### `absent` Return

In `!` routines, use `absent` to indicate "not found":

```suflae
routine get_item!(index: S32) -> Item:
    unless index >= 0 and index < me.length:
        absent
    return me.items[index]
```

---

## Exception Handling in Routines

Suflae supports `try`/`catch`/`finally` for exception handling:

```suflae
routine safe_divide(a: S32, b: S32) -> S32:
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

## Summary

| Feature           | Syntax                        | Purpose                 |
|-------------------|-------------------------------|-------------------------|
| Basic routine     | `routine name() -> T:`        | Standard function       |
| Method            | `routine Type.name():`        | Instance method         |
| Extension method  | `routine Type.name():`        | Add method to any type  |
| `me` keyword      | `me.field`                    | Reference to instance   |
| Common routine    | `common routine Type.name():` | Entity-level static     |
| Suspended routine | `suspended routine name():`   | Async function          |
| Generator routine | `generate` keyword            | Lazy sequence producer  |
| Crashable         | `routine name!():`            | Can throw/absent        |
| Generic           | `routine name<T>():`          | Type parameter          |
| Constraint        | `requires T follows P`        | Generic constraint      |
| Lambda            | `x => x * 2`                  | Anonymous function      |
| Constructor       | `__create__`                  | Custom construction     |
| Method-chain ctor | `"42".S32!()`                 | Fluent constructor call |
| Destructor        | `__destroy__`                 | Cleanup on destroy      |
| Operator          | `__add__`, `__eq__`, etc.     | Operator overload       |

## See Also

- [RazorForge Routines](RazorForge-Routines.md) - RazorForge syntax comparison
- [Pattern Matching](Suflae-Pattern-Matching.md) - `!` routines and error handling patterns
- [Suflae Error Handling](Suflae-Error-Handling.md) - Exception handling
- [Generics](Suflae-Generics.md) - Generic programming in depth
- [Suflae Control Flow](Suflae-Control-Flow.md) - Control flow statements
