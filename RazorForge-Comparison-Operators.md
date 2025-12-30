# Comparison Operator Chaining in RazorForge

## Overview

RazorForge supports comparison operator chaining, allowing mathematical-style comparisons like `a < b < c` without
verbose `and` operators.

## Chaining Rules

Comparison chains must follow these three patterns:

### 1. Equality Only

```razorforge
if a == b == c == d {
    show("All values are equal")
}
```

### 2. Ascending Direction (<, <=, ==)

```razorforge
# Strict ascending
if a < b < c {
    show("Strictly increasing")
}

# Non-strict ascending
if a <= b <= c {
    show("Non-decreasing")
}

# Mixed with equality
if a < b == c < d {
    show("b and c are equal, in ascending context")
}

# Practical example
if 0 <= index == target < length {
    show("Found target at valid index")
}
```

### 3. Descending Direction (>, >=, ==)

```razorforge
# Strict descending
if a > b > c {
    show("Strictly decreasing")
}

# Non-strict descending
if a >= b >= c {
    show("Non-increasing")
}

# Mixed with equality
if a > b == c > d {
    show("b and c are equal, in descending context")
}
```

## Invalid Chains

Mixing directions is **not allowed** and will result in a compile error:

```razorforge
# ERROR: Cannot mix ascending and descending
if a < b > c { }           # ERROR: Direction change
if a >= b <= c { }         # ERROR: Direction change
if a >= b == c <= d { }    # ERROR: >= then <=
if a < b == c > d { }      # ERROR: < then >
```

## Desugaring

Chains are desugared into AND operations of adjacent pairs:

```razorforge
# Source
if a < b == c <= d {
    show("Chain matched")
}

# Desugars to
let __b = b      # Evaluated once
let __c = c      # Evaluated once
if a < __b and __b == __c and __c <= d {
    show("Chain matched")
}
```

## Important Notes

1. **Single Evaluation**: Each expression in the chain is evaluated exactly once
2. **Short-Circuit**: The chain stops evaluating as soon as a comparison fails
3. **Type Consistency**: All values in the chain must be comparable types
4. **No != operator**: The `!=` operator cannot be used in chains

## Practical Examples

### Range Checking

```razorforge
routine validate_age(age: S32) -> Bool {
    return 0 <= age <= 150
}

routine in_bounds(x: S32, y: S32, width: S32, height: S32) -> Bool {
    return 0 <= x < width and 0 <= y < height
}
```

### Finding Patterns

```razorforge
routine find_plateau(arr: List<S32>, i: UAddr) -> Bool {
    if i == 0 or i >= arr.len() - 1 {
        return false
    }
    return arr[i - 1] < arr[i] == arr[i + 1]  # Peak followed by plateau
}
```

### Validating Sorted Lists with Duplicates

```razorforge
routine is_sorted_segment(arr: List<S32>, i: UAddr) -> Bool {
    if i <= 0 or i >= arr.len() - 2 {
        return false
    }
    return arr[i - 1] <= arr[i] == arr[i + 1] <= arr[i + 2]
}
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

```razorforge
choice ComparisonSign {
    ME_SMALL: -1   # me < you
    SAME: 0        # me == you
    ME_LARGE: 1    # me > you
}
```

### Example

```razorforge
record Temperature {
    celsius: F32
}

# Only define these two:
routine Temperature.__eq__(you: Temperature) -> Bool {
    return me.celsius == you.celsius
}

routine Temperature.__cmp__(you: Temperature) -> ComparisonSign {
    when {
        me.celsius < you.celsius => return ComparisonSign.ME_SMALL
        me.celsius > you.celsius => return ComparisonSign.ME_LARGE
        else => return ComparisonSign.SAME
    }
}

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

- [RazorForge Operators](RazorForge-Operators.md) - All operators
- [Suflae Comparison Operators](Suflae-Comparison-Operators.md) - Suflae version
