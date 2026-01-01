# Seqtools in Suflae

## Overview

Suflae provides LINQ-style sequence operations for collections. All operations work with lambdas that can capture
copyable or sharable objects from their environment, and chain fluently.

### Lambda Capture Rules

A key feature of `Seqtools` is the ability for lambdas (anonymous routines) to "capture" variables from their
surrounding scope. Captures are **explicit** using the `given` keyword.

#### Capture Syntax

```suflae
let threshold = 100
let processor = DataProcessor()

# (params) given (captures) => expr
let large_numbers = numbers.where(n given threshold => n > threshold)
let processed = items.select(item given processor => processor.transform(item))

# Multiple captures
let filtered = items.where(item given (processor, threshold) =>
    item.value > threshold and processor.validate(item))

# Comparison chaining
let in_range = numbers.where(x given (min, max) => min <= x < max)
```

#### Capture Behavior

The compiler decides storage based on type:

- `record`, `variant`, `choice` - Copied by value (independent copy)
- `entity` - Reference shared (refcount incremented)
- `shared entity` - Thread-safe reference (atomic refcount)

See [Lambda Expressions in Routines](Suflae-Routines.md#capture-semantics) for full details.

## Sequences vs Slicing

Sequence operations return `Sequence<T>` (lazy, no allocation), not new collections.

### Sequence Type

```suflae
# Sequence operations return Sequence<T> - no allocation
let taken: Sequence<Integer> = list.take(10)
let filtered: Sequence<Integer> = list.where(x => x > 0)

# Sequences are lazy - nothing computed yet
# Chain sequences, then materialize once
let result = list
    .skip(5)           # Sequence<Integer> - no allocation
    .take(10)          # Sequence<Integer> - no allocation
    .where(x => x > 0) # Sequence<Integer> - no allocation
    .to_list()         # NOW allocates: List<Integer>
```

### Iterator Adapter Types

These types are used by iterator operations. They support destructuring for convenient access.

#### `Indexed<T>` — Index/Value Pairs

```suflae
for item in list.enumerate():
    show(f"{item.index}: {item.value}")

# Destructuring (recommended)
for (index, value) in list.enumerate():
    show(f"{index}: {value}")
```

#### `DictEntry<K, V>` — Key/Value Pairs

```suflae
for entry in dict:
    show(f"{entry.key}: {entry.value}")

# Destructuring (recommended)
for (key, value) in dict:
    show(f"{key}: {value}")
```

#### `Zipped<A, B, ...>` — Parallel Element Pairs

```suflae
for pair in list1.zip(with: list2):
    show(f"{pair.first}, {pair.second}")

# Destructuring (recommended)
for (a, b) in list1.zip(with: list2):
    show(f"{a}, {b}")

# Chained zip - automatically flattens (NOT nested)
for (a, b, c) in list1.zip(with: list2).zip(with: list3):
    show(f"{a}, {b}, {c}")
# Results in Zipped<A, B, C>, not Zipped<Zipped<A, B>, C>
```

### Slicing vs Sequences

| Syntax          | Returns       | Allocates | Use Case                       |
|-----------------|---------------|-----------|--------------------------------|
| `list[0 to 10]` | `List<T>`     | Yes       | Need an independent copy       |
| `list.take(10)` | `Sequence<T>` | No        | Chaining, iteration, lazy eval |

```suflae
# Slicing creates a new list
let copy = list[0 to 10]           # New List<Integer> allocated
copy.push(42)                       # Doesn't affect original

# Sequence is just a lazy view into original
let seq = list.take(10)            # Sequence<Integer> - no copy
for item in seq:
    show(item)                     # Reads from original list
```

---

## Core Iteration Operations

### Filtering and Projection

```suflae
# Filter elements - returns Sequence<T>
list.where(x => x > 0)              # Sequence<Integer> - keep matching
list.where_not(x => x.invalid)      # Sequence<T> - keep non-matching

# Transform elements
list.select(x => x * 2)             # Sequence<Integer> - transform each
list.select(x => x.name)            # Sequence<Text> - transform to different type
list.select_many(x => x.children)   # Sequence<Child> - flatten nested sequences

# Take/Skip
list.take(5)                        # Sequence<T> - first n elements
list.take_while(x => x < 100)       # Sequence<T> - while predicate true
list.skip(10)                       # Sequence<T> - skip first n elements
list.skip_while(x => x < 0)         # Sequence<T> - skip while predicate is true

# Enumerate - pairs each element with its index
list.enumerate()                    # Sequence<Indexed<T>> - index/value pairs
list.enumerate(start: 1)            # Start from custom index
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

## Sequence Manipulation

### Navigation

```suflae
seq.next()                          # Move to next element
seq.prev()                          # Move to previous element
seq.rewind()                        # Reset to beginning
seq.seek(10)                        # Jump to position
seq.peek()                          # Look at next without moving
seq.has_next()                      # Check if more elements
seq.position()                      # Current position
```

### Zipping and Combining

```suflae
# Zip operations
seq1.zip(with: seq2)                # Combine parallel elements into records
seq1.zip_longest(with: seq2, fill: default)   # Zip with default for shorter sequence
seq1.zip_with(with: seq2, by: (a, b) => a + b)  # Zip with combiner routine

# Cartesian product - also returns Zipped, flattens when chained
seq1.product(with: seq2)                      # Zipped<A, B> - all combinations
seq1.product(with: seq2).product(with: seq3)  # Zipped<A, B, C> - flattened

# Window operations
list.windowed(count: 3)             # Sliding window of size 3
list.windowed(count: 3, step: 2)    # Window size 3, step 2
list.pairwise()                     # Adjacent pairs (windowed(2))
```

## Combinatorics

```suflae
# Combinations (choose) - order doesn't matter
list.choose(2)                      # All 2-element combinations
list.multichoose(2)                 # Combinations with replacement

# Permutations (arrange) - order matters
list.arrange()                      # All permutations of full list
list.arrange(3)                     # All 3-element permutations
list.multiarrange(2)                # Permutations with replacement

# Examples
[1, 2, 3].choose(2)                 # [[1, 2], [1, 3], [2, 3]]
[1, 2, 3].arrange(2)                # [[1, 2], [1, 3], [2, 1], [2, 3], [3, 1], [3, 2]]
[1, 2, 3].multichoose(2)            # [[1, 1], [1, 2], [1, 3], [2, 2], [2, 3], [3, 3]]
[1, 2, 3].multiarrange(2)           # [[1, 1], [1, 2], [1, 3], [2, 1], [2, 2], [2, 3], [3, 1], [3, 2], [3, 3]]
```

**Return types:**

- `choose`/`multichoose`/`arrange`/`multiarrange` → `Sequence<List<T>>` (homogeneous picks)
- `zip`/`product` → `Sequence<Zipped<A, B, ...>>` (heterogeneous combinations)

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
- [RazorForge Seqtools](RazorForge-Seqtools.md) - RazorForge version
