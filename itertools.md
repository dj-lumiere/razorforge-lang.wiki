# Itertools

## Overview

RazorForge/Cake provides LINQ-style iteration operations for collections. All operations work with pure lambdas (no
capture) and chain fluently.

## Core Iteration Operations

### Filtering and Projection

```razorforge
# Filter elements
list.where(x => x > 0)              # Keep elements matching predicate
list.where_not(x => x.invalid)      # Keep elements NOT matching predicate

# Transform elements  
list.select(x => x * 2)             # Project/transform each element
list.select_many(x => x.children)   # Flatten nested collections

# Take/Skip
list.take(5)                        # Take first n elements
list.take_while(x => x < 100)       # Take while predicate is true
list.skip(10)                       # Skip first n elements
list.skip_while(x => x < 0)         # Skip while predicate is true
```

### Ordering

```razorforge
list.order_by(x => x.value)         # Sort ascending by key
list.order_by_desc(x => x.value)    # Sort descending by key
list.then_by(x => x.name)           # Secondary sort (after order_by)
list.then_by_desc(x => x.priority)  # Secondary sort descending
list.reverse()                      # Reverse order
```

### Grouping and Aggregation

```razorforge
# Grouping
list.group_by(x => x.category)      # Group by key selector
list.group_by(x => x.type, v => v.value)  # Group with value selector

# Aggregation
list.count()                        # Count all elements
list.count(x => x.active)           # Count matching elements
list.sum(x => x.value)              # Sum values
list.average(x => x.score)          # Average values
list.min(x => x.price)              # Minimum value
list.max(x => x.price)              # Maximum value

# Boolean checks
list.any(x => x.valid)              # True if any match
list.all(x => x.valid)              # True if all match
list.none(x => x.error)             # True if none match
```

### Element Access

```razorforge
list.first()                        # First element (crashes if empty)
list.first_or_default()             # First element or default value
list.first(x => x.active)           # First matching element
list.last()                         # Last element
list.last_or_default()              # Last element or default
list.single()                       # Single element (crashes if not exactly 1)
list.single_or_default()            # Single element or default
list.element_at(5)                  # Element at index
list.element_at_or_default(5)       # Element at index or default
```

### Set Operations

```razorforge
list1.union(list2)                  # Combine unique elements
list1.intersect(list2)              # Common elements
list1.except(list2)                 # Elements in list1 not in list2
list1.concat(list2)                 # Concatenate (keeps duplicates)
list.distinct()                     # Remove duplicates
list.distinct_by(x => x.id)         # Remove duplicates by key
```

## Iterator Manipulation

### Navigation

```razorforge
iter.next()                         # Move to next element
iter.prev()                         # Move to previous element
iter.rewind()                       # Reset to beginning
iter.seek(10)                       # Jump to position
iter.peek()                         # Look at next without moving
iter.has_next()                     # Check if more elements
iter.position()                     # Current position
```

### Zipping and Combining

```razorforge
# Zip operations
iter1.zip(iter2)                    # Combine parallel elements into tuples
iter1.zip_longest(iter2, default)   # Zip with default for shorter sequence
iter1.zip_with(iter2, (a, b) => a + b)  # Zip with combiner function

# Cartesian product
iter1.product(iter2)                # All combinations (a1,b1), (a1,b2), ...
iter1.product(iter2, iter3)         # Three-way product

# Window operations
list.windowed(3)                    # Sliding window of size 3
list.windowed(3, 2)                 # Window size 3, step 2
list.pairwise()                     # Adjacent pairs (windowed(2))
```

## Combinatorics

```razorforge
# Combinations - order doesn't matter
list.combinations(2)                # All 2-element combinations
list.combinations_with_replacement(2)  # Combinations allowing duplicates

# Permutations - order matters
list.permutations()                 # All permutations of full list
list.permutations(3)                # All 3-element permutations

# Examples
[1,2,3].combinations(2)             # [(1,2), (1,3), (2,3)]
[1,2,3].permutations(2)             # [(1,2), (2,1), (1,3), (3,1), (2,3), (3,2)]
[1,2].combinations_with_replacement(2)  # [(1,1), (1,2), (2,2)]
```

## Partitioning and Chunking

```razorforge
list.chunk(5)                       # Split into chunks of size 5
list.chunk_by(x => x.category)      # Split when key changes
list.partition(x => x.valid)        # Split into (matching, non-matching)
list.batch(10)                      # Process in batches\
```

## Lazy Evaluation

Most operations are lazy and only execute when materialized:

```razorforge
# Lazy chain - nothing executes yet
let query = numbers
    .where(x => x > 0)
    .select(x => x * x)
    .order_by(x => x)
    .take(10)

# Materialization - executes the chain
let result = query.to_list()        # Force to list
let array = query.to_array()        # Force to array
let first = query.first()           # Get first (executes minimum needed)

# Force immediate execution
query.force()                       # Execute all operations
query.cache()                       # Execute and cache results
```

## Memory Model Integration

Itertools respect RazorForge's memory model:

```razorforge
# Operations on different wrapper types
recipe process_shared(items: Shared<List<i32>>) {
    # Shared allows mutation through iterator
    items.where(x => x > 0)
         .select(x => x * 2)
         .to_list()
}

recipe process_referred(items: Referred<List<i32>>) {
    # Referred allows read-only operations
    let sum = items.sum(x => x)
    let max = items.max(x => x)
}

recipe process_hijacked(items: Hijacked<List<i32>>) {
    # Hijacked allows full mutation
    items.where(x => x < 0)
         .for_each(x => x.negate!())  # Mutate in place
}
```

## Lambda Restrictions

Remember: Lambdas are pure and cannot capture outer variables:

```razorforge
let threshold = 100

# ❌ ERROR: Cannot capture threshold
list.where(x => x > threshold)

# ✅ OK: Use named function
recipe above_100(x: i32) -> bool {
    x > 100
}
list.where(above_100)

# ✅ OK: Use method that takes parameter
list.where_greater_than(100)
```

## Common Patterns

### Pipeline Processing

```razorforge
recipe process_records(records: Referred<List<Record>>) -> List<Summary> {
    records
        .where(r => r.valid)
        .group_by(r => r.category)
        .select(g => Summary {
            category: g.key,
            total: g.sum(r => r.value),
            count: g.count()
        })
        .order_by_desc(s => s.total)
        .to_list()
}
```

### Data Analysis

```razorforge
recipe analyze_data(data: Referred<List<DataPoint>>) {
    let stats = {
        mean: data.average(d => d.value),
        min: data.min(d => d.value),
        max: data.max(d => d.value),
        std_dev: calculate_std_dev(data),
        quartiles: data
            .order_by(d => d.value)
            .percentiles([25, 50, 75])
    }
}
```

### Batch Processing

```razorforge
recipe batch_process(items: Hijacked<List<Item>>) {
    items
        .chunk(100)                 # Process in batches of 100
        .for_each_parallel(batch => {
            batch.for_each(item => item.process!())
        })
}
```

## Performance Considerations

1. **Lazy by default** — Operations don't execute until needed
2. **Use `force()` carefully** — Forces full evaluation
3. **Prefer single pass** — Chain operations to avoid multiple iterations
4. **Watch for materialization** — `to_list()`, `to_array()` trigger execution
5. **Consider memory** — Some operations like `group_by` hold entire result in memory

## Comparison with Other Languages

| Operation    | RazorForge    | C# LINQ            | Python                | Rust               | JavaScript         |
|--------------|---------------|--------------------|-----------------------|--------------------|--------------------|
| Filter       | `where`       | `Where`            | `filter`              | `filter`           | `filter`           |
| Transform    | `select`      | `Select`           | `map`                 | `map`              | `map`              |
| Sort         | `order_by`    | `OrderBy`          | `sorted`              | `sort_by`          | `sort`             |
| Group        | `group_by`    | `GroupBy`          | `groupby`             | `group_by`         | `groupBy`          |
| Aggregate    | `sum`/`count` | `Sum`/`Count`      | `sum`/`len`           | `sum`/`count`      | `reduce`           |
| Lazy eval    | ✅ Default     | ✅ Default          | ❌ Must use generators | ✅ Default          | ❌ Not lazy         |
| Pure lambdas | ✅ Enforced    | ❌ Captures allowed | ❌ Captures allowed    | ❌ Captures allowed | ❌ Captures allowed |