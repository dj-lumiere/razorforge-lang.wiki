# Comparison Operator Chaining

## Overview

Both RazorForge and Suflae support comparison operator chaining, allowing mathematical-style comparisons like
`a < b < c`
without verbose `and` operators.

## Chaining Rules

Comparison chains must follow these three patterns:

### 1. Equality Only

```razorforge
# RazorForge
if a == b == c == d {
    show("All values are equal")
}
```

```suflae
# Suflae
if a == b == c == d:
    show("All values are equal")
```

### 2. Ascending Direction (<, <=, ==)

```razorforge
# RazorForge - valid ascending chains
if a < b < c {                    # Strict ascending
    show("Strictly increasing")
}

if a <= b <= c {                  # Non-strict ascending
    show("Non-decreasing")
}

if a < b == c < d {               # Mixed with equality
    show("b and c are equal, in ascending context")
}

if 0 <= index == target < length {  # Practical example
    show("Found target at valid index")
}
```

```suflae
# Suflae - same patterns
if a < b < c:                     # Strict ascending
    show("Strictly increasing")

if a <= b <= c:                   # Non-strict ascending
    show("Non-decreasing")

if a < b == c < d:                # Mixed with equality
    show("b and c are equal, in ascending context")

if 0 <= score == high_score <= 100:  # Range with equality
    show("New high score in valid range!")
```

### 3. Descending Direction (>, >=, ==)

```razorforge
# RazorForge
if a > b > c {                    # Strict descending
    show("Strictly decreasing")
}

if a >= b >= c {                  # Non-strict descending
    show("Non-increasing")
}

if a > b == c > d {               # Mixed with equality
    show("b and c are equal, in descending context")
}
```

```suflae
# Suflae
if a > b > c:                     # Strict descending
    show("Strictly decreasing")

if a >= b >= c:                   # Non-strict descending
    show("Non-increasing")

if max >= value == expected >= min:  # Practical example
    show("Expected value within bounds")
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
let _tmp_b = b      # Evaluated once
let _tmp_c = c      # Evaluated once
if a < _tmp_b and _tmp_b == _tmp_c and _tmp_c <= d {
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

```suflae
routine validate_age(age: Integer) -> Boolean:
    return 0 <= age <= 150

routine in_bounds(x: Integer, y: Integer, width: Integer, height: Integer) -> Boolean:
    return 0 <= x < width and 0 <= y < height
```

### Finding Patterns

```razorforge
routine find_plateau(arr: List<s32>, i: sysuint) -> bool {
    if i == 0 or i >= arr.len() - 1 {
        return false
    }
    return arr[i-1] < arr[i] == arr[i+1]  # Peak followed by plateau
}
```

### Validating Sorted Arrays with Duplicates

```suflae
routine is_sorted_segment(arr: List<Integer>, i: Integer) -> Boolean:
    if i <= 0 or i >= arr.length - 2:
        return false
    return arr[i-1] <= arr[i] == arr[i+1] <= arr[i+2]
```
