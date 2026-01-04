# Seqtools in Suflae

## Overview

Suflae provides LINQ-style sequence operations for collections. All operations work with lambdas that can capture
copyable or sharable objects from their environment, and chain fluently.

---

## The Sequence Protocol

`Sequence<T>` is a **protocol** (not a concrete type) that defines lazy iteration capability.

```suflae
protocol Sequence<T>:
    routine has_next() -> Bool
    routine next!() -> T
```

### Types That Follow Sequence

| Type               | Produces                    |
|--------------------|-----------------------------|
| `Range`            | `Sequence<Integer>`         |
| `List<T>`          | `Sequence<T>`               |
| `Set<T>`           | `Sequence<T>`               |
| `Dict<K, V>`       | `Sequence<DictEntry<K, V>>` |
| `Text`             | `Sequence<Letter>`          |
| Generator routines | `Sequence<T>`               |

### Sequence Operations Return Sequences

All Seqtools operations take something following `Sequence<T>` and return something following `Sequence<U>`:

```suflae
# Each operation returns something following Sequence<T>
let taken = list.take(10)           # follows Sequence<Integer>
let filtered = list.where(x => x > 0)  # follows Sequence<Integer>
let mapped = list.select(x => x * 2)   # follows Sequence<Integer>

# Chain operations - all lazy, no allocation until materialized
let result = list
    .skip(5)           # follows Sequence<Integer>
    .take(10)          # follows Sequence<Integer>
    .where(x => x > 0) # follows Sequence<Integer>
    .List()            # NOW allocates: List<Integer>
```

---

## Lambda Capture Rules

A key feature of `Seqtools` is the ability for lambdas (anonymous routines) to "capture" variables from their
surrounding scope. Captures are **explicit** using the `given` keyword.

### Capture Syntax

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

### Capture Behavior

The compiler decides storage based on type:

- `record`, `variant`, `choice` - Copied by value (independent copy)
- `entity` - Reference shared (refcount incremented)

See [Lambda Expressions in Routines](Suflae-Routines.md#capture-semantics) for full details.

---

## Slicing

The `.slice()` method extracts a subsequence using start and end indices. It accepts any `IndexNumber` (integers or
`BackIndex`).

```suflae
let list = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]

# Slice with regular indices
list.slice(from: 2, to: 7)           # indices 2, 3, 4, 5, 6

# Slice with BackIndex (^n = from end)
list.slice(from: 0, to: ^1)          # all but last
list.slice(from: ^3, to: ^0)         # last 3 elements

# Mix indices and BackIndex
list.slice(from: 2, to: ^2)          # from index 2 to third-from-end

# Materialize when needed
let sublist = list.slice(from: 2, to: 7).List()
```

### IndexNumber Protocol

`IndexNumber` abstracts over all valid index types:

```suflae
protocol IndexNumber:
    routine to_index(length: Integer) -> Integer
```

Implementors: `Integer`, `BackIndex`

See [Range and Indexing](Suflae-Range-Records.md) for details on `BackIndex` and `IndexNumber`.

---

## Iterator Adapter Types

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

### Indexing

The `[]` operator is for **single element access only**:

```suflae
let item = list[5]    # Single element access
let byte = data[0]    # First byte
```

For extracting ranges, use Seqtools methods like `.slice()`, `.take()`, `.skip()`.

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

# Take/Skip/Slice
list.take(5)                        # Sequence<T> - first n elements
list.take_while(x => x < 100)       # Sequence<T> - while predicate true
list.skip(10)                       # Sequence<T> - skip first n elements
list.skip_while(x => x < 0)         # Sequence<T> - skip while predicate is true
list.slice(from: 2, to: 7)          # Sequence<T> - elements from index 2 to 6 (exclusive)
list.slice(from: 2, to: 7).List()   # Materialize slice to List<T>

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
let result = query.List()           # Materialize to list
let first = query.first()           # Get first (executes minimum needed)

# Force immediate execution
query.force()                       # Execute all operations
query.cache()                       # Execute and cache results
```

### Materialization Methods

| Method                                | Returns      | Description                   |
|---------------------------------------|--------------|-------------------------------|
| `.List()`                             | `List<T>`    | Materialize into a list       |
| `.Dict(key: Routine, value: Routine)` | `Dict<K, V>` | Materialize into a dictionary |
| `.Set()`                              | `Set<T>`     | Materialize into a set        |
| `.count()`                            | `Integer`    | Count elements (terminal)     |
| `.first()`                            | `T?`         | Get first element (terminal)  |
| `.last()`                             | `T?`         | Get last element (terminal)   |
| `.any()`                              | `Bool`       | Check if any match (terminal) |
| `.all()`                              | `Bool`       | Check if all match (terminal) |
| `.sum()`                              | `T`          | Sum elements (terminal)       |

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
        .List()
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
    return users.where(u => u.is_active).List()

routine get_user_names(users: List<User>) -> List<Text>:
    return users.select(u => u.name).List()

routine get_adult_names(users: List<User>) -> List<Text>:
    return users
        .where(u => u.age >= 18)
        .select(u => u.name)
        .order_by(key: n => n)
        .List()
```

## Performance Considerations

1. **Lazy by default** — Operations don't execute until needed
2. **Use `force()` carefully** — Forces full evaluation
3. **Prefer single pass** — Chain operations to avoid multiple iterations
4. **Watch for materialization** — `.List()` triggers execution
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
