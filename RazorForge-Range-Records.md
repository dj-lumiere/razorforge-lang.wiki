# Range Objects in RazorForge

## Overview

Range objects are value types (records) that represent a span between two values. They provide an efficient way to
represent intervals, slices, and sequences.

## Structure

Ranges are implemented as records containing:

- `first`: The beginning value of the range (inclusive)
- `last`: The ending value of the range (exclusive)
- `step`: The increment between values (optional, defaults to 1)

## Syntax

```razorforge
var index_range = 0 to 10         # [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
var stepped_range = 2 to 20 by 2  # [2, 4, 6, 8, 10, 12, 14, 16, 18]
```

## Usage Examples

### List Slicing

```razorforge
var numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
var slice = numbers.slice(from: 2, to: 7).List()  # [3, 4, 5, 6, 7] (indices 2, 3, 4, 5, 6)
```

### Iteration

```razorforge
for i in 0 to 10 {
    show(i)  # Prints 0, 1, 2, 3, 4, 5, 6, 7, 8, 9
}

# With step
for i in 0 to 20 by 2 {
    show(i)  # Prints 0, 2, 4, 6, 8, 10, 12, 14, 16, 18
}

# Reverse iteration
for i in 10 downto 0 {
    show(i)  # Prints 10, 9, 8, 7, 6, 5, 4, 3, 2, 1
}
```

### Bounds Checking

```razorforge
var valid_range = 0 to 100
if value in valid_range {
    # value is within bounds (0 <= value < 100)
}
```

## Range Types

### Exclusive Upper Bound

The `to` keyword creates ranges with exclusive upper bound (like Python's `range()`):

```razorforge
var range = 0 to 5   # [0, 1, 2, 3, 4] - first inclusive, last exclusive
var stepped = 0 to 10 by 2  # [0, 2, 4, 6, 8]
```

This design matches array indexing: `0 to array.count()` iterates all elements.

### Step Values

```razorforge
var forward = 0 to 10 by 2    # [0, 2, 4, 6, 8]
var backward = 10 downto 0    # [10, 9, 8, 7, 6, 5, 4, 3, 2, 1]
var skip_three = 0 to 15 by 3 # [0, 3, 6, 9, 12]
```

## Performance Considerations

- Ranges are stack-allocated records (value types)
- No heap allocation overhead
- Efficient for iteration and bounds checking
- Copy-by-value semantics

## Memory Layout

```razorforge
record Range<T>: IndexableIterable {
    T first    # Inclusive first
    T last     # Exclusive last
    T step     # Optional, defaults to 1
    T current
}
```

## Iterator Interfaces

### Iterable

Basic forward iteration support.

**Methods:**

- `is_first()`: Check if at beginning
- `is_last()`: Check if at end
- `next()`: Move to next element
- `skip(n)`: Skip forward n elements

```razorforge
var range = 0 to 5
while not range.is_end() {
    show(range.current)  # Prints 0, 1, 2, 3, 4
    range.next()
}
```

### ReverseIterable

Bidirectional iteration support.

**Methods:**

- `prev()`: Move to the previous element
- `rewind(n)`: Move backward n elements

```razorforge
var range = 0 to 10
range.skip(5)   # Move to position 5
range.prev()    # Back to position 4
range.rewind(2) # Back to position 2
```

### IndexableIterable

Random access iteration support.

**Methods:**

- `get_item(index)`: Access element at index (used by `[]` operator)

```razorforge
var range = 0 to 100 by 5
var tenth = range[10]  # Uses get_item internally (value: 50)
var start_val = range.first
var end_val = range.last
```

## See Also

- [RazorForge Operators](RazorForge-Operators.md) - Range operators
- [RazorForge Control Flow](RazorForge-Control-Flow.md) - For loops with ranges
- [Suflae Range Records](Suflae-Range-Records.md) - Suflae version
