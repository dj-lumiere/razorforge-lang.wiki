# Range Objects in Suflae

## Overview

Range objects are value types (records) that represent a span between two values. They provide an efficient way to
represent intervals, slices, and sequences.

## Structure

Ranges are implemented as records containing:

- `first`: The beginning value of the range
- `last`: The ending value of the range
- `step`: The increment between values (optional, defaults to 1)

## Syntax

```suflae
var index_range = 0 to 10         # [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
var stepped_range = 2 to 20 by 2  # [2, 4, 6, 8, 10, 12, 14, 16, 18, 20]
```

## Usage Examples

### List Slicing

```suflae
var numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
var slice = numbers[2 to 7]  # [3, 4, 5, 6, 7, 8]
```

### Iteration

```suflae
for i in 0 to 10:
    show(i)

# With step
for i in 0 to 20 by 2:
    show(i)  # Prints 0, 2, 4, 6, 8, 10, 12, 14, 16, 18, 20

# Reverse iteration
for i in 10 downto 0:
    show(i)  # Prints 10, 9, 8, 7, 6, 5, 4, 3, 2, 1, 0
```

### Bounds Checking

```suflae
var valid_range = 0 to 100
if value in valid_range:
    # value is within bounds
```

## Range Types

### Inclusive by Default

The `to` keyword creates inclusive ranges (both start and end included):

```suflae
var range = 0 to 5   # [0, 1, 2, 3, 4, 5] - inclusive on both ends
var stepped = 0 to 10 by 2  # [0, 2, 4, 6, 8, 10]
```

### Step Values

```suflae
var forward = 0 to 10 by 2    # [0, 2, 4, 6, 8, 10]
var backward = 10 downto 0    # [10, 9, 8, 7, 6, 5, 4, 3, 2, 1, 0]
var skip_three = 0 to 15 by 3 # [0, 3, 6, 9, 12, 15]
```

## Performance Considerations

- Ranges are stack-allocated records (value types)
- No heap allocation overhead
- Efficient for iteration and bounds checking
- Copy-by-value semantics

## Memory Layout

```suflae
record Range<T>: IndexableIterable:
    T first
    T last
    T step  # Optional, defaults to 1
    T current
```

## Iterator Interfaces

### Iterable

Basic forward iteration support.

**Methods:**

- `is_first()`: Check if at beginning
- `is_last()`: Check if at end
- `next()`: Move to next element
- `skip(n)`: Skip forward n elements

```suflae
var range = 0 to 5
while not range.is_end():
    show(range.current)
    range.next()
```

### ReverseIterable

Bidirectional iteration support.

**Methods:**

- `prev()`: Move to the previous element
- `rewind(n)`: Move backward n elements

```suflae
var range = 0 to 10
range.skip(5)   # Move to position 5
range.prev()    # Back to position 4
range.rewind(2) # Back to position 2
```

### IndexableIterable

Random access iteration support.

**Methods:**

- `get_item(index)`: Access element at index (used by `[]` operator)

```suflae
var range = 0 to 100 by 5
var tenth = range[10]  # Uses get_item internally
var first = range.first
var last = range.last
```

## See Also

- [Suflae Operators](Suflae-Operators.md) - Range operators
- [Suflae Control Flow](Suflae-Control-Flow.md) - For loops with ranges
- [RazorForge Range Records](RazorForge-Range-Records.md) - RazorForge version
