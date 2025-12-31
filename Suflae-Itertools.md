# Itertools in Suflae

## Overview

Suflae provides LINQ-style iteration operations for collections. All operations work with lambdas that can capture
copyable or sharable objects from their environment, and chain fluently.

### Lambda Capture Rules

A key feature of `Itertools` is the ability for lambdas (anonymous routines) to "capture" variables from their
surrounding scope. This allows for concise and readable code. The safety of these captures is guaranteed by Suflae's
memory model.

#### Capture Semantics in Suflae

In Suflae, the capture behavior is automatic and safe:

- Capturing a `record`: The `record` is copied by value into the lambda. The lambda works with an independent copy,
  ensuring no side effects.

- Capturing an `entity`: The reference to the `entity` is shared (via reference counting). The lambda holds a reference
  to the original object.

- Capturing a `shared entity`: The thread-safe reference is shared (via atomic reference counting), allowing the lambda
  to be used safely across concurrent tasks.

```suflae
let threshold = 100
let numbers = [50, 120, 80, 200]

# This lambda captures the 'threshold' variable (copied by value)
let large_numbers = numbers.where(n => n > threshold)
```

## Views vs Slicing

Iterator operations return **views** (lazy, no allocation), not new collections.

### View Types

```suflae
# Iterator operations return views - no allocation
let taken = list.take(10)           # TakenView<List<Integer>>
let filtered = list.where(x => x>0) # WhereView<List<Integer>>

# Views are lazy - nothing computed yet
# Chain views, then materialize once
let result = list
    .skip(5)           # SkippedView - no allocation
    .take(10)          # TakenView - no allocation
    .where(x => x > 0) # WhereView - no allocation
    .to_list()         # NOW allocates: List<T>
```

### Slicing vs Views

| Syntax          | Returns        | Allocates | Use Case                       |
|-----------------|----------------|-----------|--------------------------------|
| `list[0 to 10]` | `List<T>`      | Yes       | Need an independent copy       |
| `list.take(10)` | `TakenView<T>` | No        | Chaining, iteration, lazy eval |

```suflae
# Slicing creates a new list
let copy = list[0 to 10]           # New List<Integer> allocated
copy.push(42)                       # Doesn't affect original

# View is just a window into original
let view = list.take(10)           # TakenView - no copy
for item in view:
    show(item)                     # Reads from original list
```

---

## Core Iteration Operations

### Filtering and Projection

```suflae
# Filter elements
list.where(x => x > 0)              # WhereView - keep matching
list.where_not(x => x.invalid)      # WhereView - keep non-matching

# Transform elements
list.select(x => x * 2)             # SelectView - transform each
list.select_many(x => x.children)   # SelectManyView - flatten

# Take/Skip
list.take(5)                        # TakenView - first n elements
list.take_while(x => x < 100)       # TakeWhileView - while predicate true

# Enumerate - pairs each element with its index
list.enumerate()                    # EnumerateView - (index, element) pairs
list.enumerate(start: 1)            # Start from custom index
list.skip(10)                       # Skip first n elements
list.skip_while(x => x < 0)         # Skip while predicate is true
```

### Ordering

```suflae
list.order_by(key: x => x.value)         # Sort ascending by key
list.order_by_desc(key: x => x.value)    # Sort descending by key
list.then_by(key: x => x.name)           # Secondary sort (after order_by)
list.then_by_desc(key: x => x.priority)  # Secondary sort descending
list.reverse()                           # Reverse order
```

### Grouping and Aggregation

```suflae
# Grouping
list.group_by(key: x => x.category)      # Group by key selector
list.group_by(key: x => x.type, value: v => v.value)  # Group with value selector

# Accumulation
list.accumulate(start: 0, with: (acc, x) => acc + x)
list.count(where: x => x.active)    # Count matching elements
list.sum(by: x => x.value)          # Sum values
list.average(by: x => x.score)      # Average values
list.min(by: x => x.price)          # Minimum value
list.max(by: x => x.price)          # Maximum value

# Boolean checks
list.any(where: x => x.valid)       # True if any match
list.all(where: x => x.valid)       # True if all match
list.none(where: x => x.error)      # True if none match
```

### Element Access

```suflae
list.first()                        # First element (crashes if empty)
list.first_or_default()             # First element or default value
list.first(where: x => x.active)    # First matching element
list.last()                         # Last element
list.last_or_default()              # Last element or default
list.last(where: x => x.active)     # Last matching element
```

### Set Operations

```suflae
list1.union(with: list2)            # Combine unique elements
list1.intersect(with: list2)        # Common elements
list1.except(with: list2)           # Elements in list1 not in list2
list1.extend(with: list2)           # Concatenate (keeps duplicates)
list.distinct()                     # Remove duplicates
list.distinct_by(key: x => x.id)    # Remove duplicates by key
```

## Iterator Manipulation

### Navigation

```suflae
iter.next()                         # Move to next element
iter.prev()                         # Move to previous element
iter.rewind()                       # Reset to beginning
iter.seek(10)                       # Jump to position
iter.peek()                         # Look at next without moving
iter.has_next()                     # Check if more elements
iter.position()                     # Current position
```

### Zipping and Combining

```suflae
# Zip operations
iter1.zip(with: iter2)              # Combine parallel elements into records
iter1.zip_longest(with: iter2, fill: default)   # Zip with default for shorter sequence
iter1.zip_with(with: iter2, by: (a, b) => a + b)  # Zip with combiner routine

# Cartesian product
iter1.product(with: iter2)          # All combinations (a1,b1), (a1,b2), ...
iter1.product(with: iter2, with: iter3)  # Three-way product

# Window operations
list.windowed(count: 3)             # Sliding window of size 3
list.windowed(count: 3, step: 2)    # Window size 3, step 2
list.pairwise()                     # Adjacent pairs (windowed(2))
```

## Combinatorics

```suflae
# Combinations - order doesn't matter
list.combinations(pick: 2)                # All 2-element combinations
list.combinations_with_replacement(pick: 2)  # Combinations allowing duplicates

# Permutations - order matters
list.permutations()                 # All permutations of full list
list.permutations(pick: 3)          # All 3-element permutations

# Examples
[1, 2, 3].combinations(pick: 2)             # [(1, 2), (1, 3), (2, 3)]
[1, 2, 3].permutations(pick: 2)             # [(1, 2), (1, 3), (2, 1), (2, 3), (3, 1), (3, 2)]
[1, 2].combinations_with_replacement(pick: 2)  # [(1, 1), (1, 2), (2, 2)]
```

## Partitioning and Chunking

```suflae
list.chunk(size: 5)                 # Split into chunks of size 5
list.chunk_by(key: x => x.category) # Split when key changes
list.partition(by: x => x.valid)    # Split into (matching, non-matching)
list.batch(size: 10)                # Process in batches
```

## Lazy Evaluation

Most operations are lazy and only execute when materialized:

```suflae
# Lazy chain - nothing executes yet
let query = numbers
    .where(x => x > 0)
    .select(x => x * x)
    .order_by(x => x)
    .take(10)

# Materialization - executes the chain
let result = query.to_list()        # Force to list
let first = query.first()           # Get first (executes minimum needed)

# Force immediate execution
query.force()                       # Execute all operations
query.cache()                       # Execute and cache results
```

### Materialization Methods

| Method              | Returns      | Description                        |
|---------------------|--------------|------------------------------------|
| `.to_list()`        | `List<T>`    | Collect into a list                |
| `.to_dict(key_rtn)` | `Dict<K, V>` | Collect into a dictionary          |
| `.to_set()`         | `Set<T>`     | Collect into a set                 |
| `.count()`          | `Integer`    | Count elements (terminal)          |
| `.first()`          | `T?`         | Get first element (terminal)       |
| `.last()`           | `T?`         | Get last element (terminal)        |
| `.any()`            | `Bool`       | Check if any match (terminal)      |
| `.all()`            | `Bool`       | Check if all match (terminal)      |
| `.sum()`            | `T`          | Sum elements (terminal)            |
| `.force()`          | `()`         | Force execution without collecting |

## Common Patterns

### Pipeline Processing

```suflae
routine process_records(records: List<Record>) -> List<Summary>:
    return records
        .where(r => r.valid)
        .group_by(key: r => r.category)
        .select(g => Summary(
            category: g.key,
            total: g.sum(by: r => r.value),
            count: g.count()
        ))
        .order_by_desc(key: s => s.total)
        .to_list()
```

### Data Analysis

```suflae
routine analyze_data(data: List<DataPoint>) -> Stats:
    return Stats(
        mean: data.average(by: d => d.value),
        min: data.min(by: d => d.value),
        max: data.max(by: d => d.value),
        std_dev: calculate_std_dev(data: data),
        quartiles: data
            .order_by(key: d => d.value)
            .percentiles(at: [25, 50, 75])
    )
```

### Filtering and Transformation

```suflae
routine get_active_users(users: List<User>) -> List<User>:
    return users.where(u => u.is_active).to_list()

routine get_user_names(users: List<User>) -> List<Text>:
    return users.select(u => u.name).to_list()

routine get_adult_names(users: List<User>) -> List<Text>:
    return users
        .where(u => u.age >= 18)
        .select(u => u.name)
        .order_by(key: n => n)
        .to_list()
```

## Performance Considerations

1. **Lazy by default** — Operations don't execute until needed
2. **Use `force()` carefully** — Forces full evaluation
3. **Prefer single pass** — Chain operations to avoid multiple iterations
4. **Watch for materialization** — `to_list()` triggers execution
5. **Consider memory** — Some operations like `group_by` may hold the entire result in memory

## Comparison with Other Languages

| Operation | Suflae        | Python                | JavaScript |
|-----------|---------------|-----------------------|------------|
| Filter    | `where`       | `filter`              | `filter`   |
| Transform | `select`      | `map`                 | `map`      |
| Sort      | `order_by`    | `sorted`              | `sort`     |
| Group     | `group_by`    | `groupby`             | `groupBy`  |
| Reduce    | `accumulate`  | `reduce`/`functools`  | `reduce`   |
| Sum/Count | `sum`/`count` | `sum`/`len`           | N/A        |
| Lazy eval | ✅ Default     | ❌ Must use generators | ❌ Not lazy |

## See Also

- [Suflae Core](Suflae-Core.md) - Core collection types
- [Suflae Control Flow](Suflae-Control-Flow.md) - Loops and iteration
- [RazorForge Itertools](RazorForge-Itertools.md) - RazorForge version
