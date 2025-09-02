# Comparison Operator Chaining

## Overview

Both RazorForge and Cake support comparison operator chaining, allowing mathematical-style comparisons like `a < b < c`
without verbose `and` operators.

## Chaining Rules

Comparison chains must follow these three patterns:

### 1. Equality Only

```razorforge
# RazorForge
if a == b == c == d {
    write(''All values are equal'')
}
```

```cake
# Cake
if a == b == c == d:
    write(''All values are equal'')
```

### 2. Ascending Direction (<, <=, ==)

```razorforge
# RazorForge - valid ascending chains
if a < b < c {                    # Strict ascending
    write(''Strictly increasing'')
}

if a <= b <= c {                  # Non-strict ascending
    write(''Non-decreasing'')
}

if a < b == c < d {               # Mixed with equality
    write(''b and c are equal, in ascending context'')
}

if 0 <= index == target < length {  # Practical example
    write(''Found target at valid index'')
}
```

```cake
# Cake - same patterns
if a < b < c:                     # Strict ascending
    write(''Strictly increasing'')

if a <= b <= c:                   # Non-strict ascending
    write(''Non-decreasing'')

if a < b == c < d:                # Mixed with equality
    write(''b and c are equal, in ascending context'')

if 0 <= score == high_score <= 100:  # Range with equality
    write(''New high score in valid range!'')
```

### 3. Descending Direction (>, >=, ==)

```razorforge
# RazorForge
if a > b > c {                    # Strict descending
    write(''Strictly decreasing'')
}

if a >= b >= c {                  # Non-strict descending
    write(''Non-increasing'')
}

if a > b == c > d {               # Mixed with equality
    write(''b and c are equal, in descending context'')
}
```

```cake
# Cake
if a > b > c:                     # Strict descending
    write(''Strictly decreasing'')

if a >= b >= c:                   # Non-strict descending
    write(''Non-increasing'')

if max >= value == expected >= min:  # Practical example
    write(''Expected value within bounds'')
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
    write(''Chain matched'')
}

# Desugars to
let _tmp_b = b      # Evaluated once
let _tmp_c = c      # Evaluated once
if a < _tmp_b and _tmp_b == _tmp_c and _tmp_c <= d {
    write(''Chain matched'')
}
```

## Important Notes

1. **Single Evaluation**: Each expression in the chain is evaluated exactly once
2. **Short-Circuit**: The chain stops evaluating as soon as a comparison fails
3. **Type Consistency**: All values in the chain must be comparable types
4. **No != operator**: The `!=` operator cannot be used in chains

## Practical Examples

### Range Checking

```cake
recipe validate_age(age: Integer) -> Boolean:
    return 0 <= age <= 150

recipe in_bounds(x: Integer, y: Integer, width: Integer, height: Integer) -> Boolean:
    return 0 <= x < width and 0 <= y < height
```

### Finding Patterns

```razorforge
func find_plateau(arr: List<i32>, i: usys) -> bool {
    if i == 0 or i >= arr.len() - 1 {
        return false
    }
    return arr[i-1] < arr[i] == arr[i+1]  # Peak followed by plateau
}
```

### Validating Sorted Arrays with Duplicates

```cake
recipe is_sorted_segment(arr: List<Integer>, i: Integer) -> Boolean:
    if i <= 0 or i >= arr.length - 2:
        return false
    return arr[i-1] <= arr[i] == arr[i+1] <= arr[i+2]
```