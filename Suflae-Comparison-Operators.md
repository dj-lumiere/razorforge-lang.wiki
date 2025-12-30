# Comparison Operator Chaining in Suflae

## Overview

Suflae supports comparison operator chaining, allowing mathematical-style comparisons like `a < b < c` without verbose
`and` operators.

## Chaining Rules

Comparison chains must follow these three patterns:

### 1. Equality Only

```suflae
if a == b == c == d:
    show("All values are equal")
```

### 2. Ascending Direction (<, <=, ==)

```suflae
# Strict ascending
if a < b < c:
    show("Strictly increasing")

# Non-strict ascending
if a <= b <= c:
    show("Non-decreasing")

# Mixed with equality
if a < b == c < d:
    show("b and c are equal, in ascending context")

# Range with equality
if 0 <= score == high_score <= 100:
    show("New high score in valid range!")
```

### 3. Descending Direction (>, >=, ==)

```suflae
# Strict descending
if a > b > c:
    show("Strictly decreasing")

# Non-strict descending
if a >= b >= c:
    show("Non-increasing")

# Practical example
if max >= value == expected >= min:
    show("Expected value within bounds")
```

## Invalid Chains

Mixing directions is **not allowed** and will result in a compile error:

```suflae
# ERROR: Cannot mix ascending and descending
if a < b > c:           # ERROR: Direction change
    pass
if a >= b <= c:         # ERROR: Direction change
    pass
if a >= b == c <= d:    # ERROR: >= then <=
    pass
if a < b == c > d:      # ERROR: < then >
    pass
```

## Desugaring

Chains are desugared into AND operations of adjacent pairs:

```suflae
# Source
if a < b == c <= d:
    show("Chain matched")

# Desugars to
let __b = b      # Evaluated once
let __c = c      # Evaluated once
if a < __b and __b == __c and __c <= d:
    show("Chain matched")
```

## Important Notes

1. **Single Evaluation**: Each expression in the chain is evaluated exactly once
2. **Short-Circuit**: The chain stops evaluating as soon as a comparison fails
3. **Type Consistency**: All values in the chain must be comparable types
4. **No != operator**: The `!=` operator cannot be used in chains

## Practical Examples

### Range Checking

```suflae
routine validate_age(age: Integer) -> Bool:
    return 0 <= age <= 150

routine in_bounds(x: Integer, y: Integer, width: Integer, height: Integer) -> Bool:
    return 0 <= x < width and 0 <= y < height
```

### Finding Patterns

```suflae
routine find_plateau(arr: List<Integer>, i: Integer) -> Bool:
    if i == 0 or i >= arr.length - 1:
        return false
    return arr[i - 1] < arr[i] == arr[i + 1]  # Peak followed by plateau
```

### Validating Sorted Lists with Duplicates

```suflae
routine is_sorted_segment(arr: List<Integer>, i: Integer) -> Bool:
    if i <= 0 or i >= arr.length - 2:
        return false
    return arr[i - 1] <= arr[i] == arr[i + 1] <= arr[i + 2]
```

## Auto-Generated Comparison Operators

Only `__eq__` and `__cmp__` need manual implementation. The compiler auto-generates the rest:

| Operator | Method    | Generated From                          |
|----------|-----------|-----------------------------------------|
| `==`     | `__eq__`  | User-defined                            |
| `<=>`    | `__cmp__` | User-defined (returns `ComparisonSign`) |
| `!=`     | `__ne__`  | `not __eq__(you)`                       |
| `<`      | `__lt__`  | `__cmp__(you) is ME_SMALL`              |
| `<=`     | `__le__`  | `__cmp__(you) is not ME_LARGE`          |
| `>`      | `__gt__`  | `__cmp__(you) is ME_LARGE`              |
| `>=`     | `__ge__`  | `__cmp__(you) is not ME_SMALL`          |

### ComparisonSign Choice

```suflae
choice ComparisonSign:
    ME_SMALL: -1   # me < you
    SAME: 0        # me == you
    ME_LARGE: 1    # me > you
```

### Example

```suflae
record Temperature:
    celsius: Decimal

# Only define these two:
routine Temperature.__eq__(you: Temperature) -> Bool:
    return me.celsius == you.celsius

routine Temperature.__cmp__(you: Temperature) -> ComparisonSign:
    when:
        me.celsius < you.celsius => return ComparisonSign.ME_SMALL
        me.celsius > you.celsius => return ComparisonSign.ME_LARGE
        else => return ComparisonSign.SAME

# Compiler auto-generates __ne__, __lt__, __le__, __gt__, __ge__
# Now you can use all comparison operators:
let a = Temperature(20.0)
let b = Temperature(25.0)
show(a < b)   # true (uses generated __lt__)
show(a != b)  # true (uses generated __ne__)
```

### Rationale

- Prevents inconsistent implementations (e.g., `a < b` and `a >= b` both true)
- Reduces boilerplate
- Single source of truth for ordering logic

## See Also

- [Suflae Operators](Suflae-Operators.md) - All operators
- [RazorForge Comparison Operators](RazorForge-Comparison-Operators.md) - RazorForge version
