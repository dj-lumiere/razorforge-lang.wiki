# Seqtools in RazorForge

## Overview

RazorForge provides LINQ-style sequence operations for collections. All operations work with lambdas that can capture
sharable objects from their environment, and chain fluently.

---

## The Sequence Protocol

`Sequence<T>` is a **protocol** (not a concrete type) that defines lazy iteration capability.

```razorforge
protocol Sequence<T> {
    routine has_next() -> Bool
    routine next!() -> T
}
```

### Types That Follow Sequence

| Type               | Produces                    |
|--------------------|-----------------------------|
| `Range`            | `Sequence<S64>`             |
| `List<T>`          | `Sequence<T>`               |
| `Set<T>`           | `Sequence<T>`               |
| `Dict<K, V>`       | `Sequence<DictEntry<K, V>>` |
| `Text`             | `Sequence<Letter>`          |
| Generator routines | `Sequence<T>`               |

### Sequence Operations Return Sequences

All Seqtools operations take something following `Sequence<T>` and return something following `Sequence<U>`:

```razorforge
# Each operation returns something following Sequence<T>
let taken = list.take(10)           # follows Sequence<S32>
let filtered = list.where(x => x > 0)  # follows Sequence<S32>
let mapped = list.select(x => x * 2)   # follows Sequence<S32>

# Chain operations - all lazy, no allocation until materialized
let result = list
    .skip(5)           # follows Sequence<S32>
    .take(10)          # follows Sequence<S32>
    .where(x => x > 0) # follows Sequence<S32>
    .List()            # NOW allocates: List<S32>
```

---

## Lambda Capture Rules

A key feature of `Seqtools` is the ability for lambdas (anonymous routines) to "capture" variables from their
surrounding scope. Captures are **explicit** using the `given` keyword.

### Capture Syntax

```razorforge
let data = MyData().share()  # Create a shared token
let threshold = 100

# (params) given (captures) => expr
let results = my_list.where(item given threshold => item.value > threshold)
let processed = my_list.select(item given data => item.process_with(data))

# Multiple captures
let filtered = my_list.where(item given (data, threshold) =>
    item.value > threshold and item.check(data))

# Comparison chaining
let in_range = my_list.where(x given (min, max) => min <= x < max)
```

### What Can Be Captured

- `Shared<T>`, `Tracked<T>`, `Snatched<T>` - Memory handles (by reference)
- Value types (`record`, `variant`, `choice`) - Copied by value

**Cannot capture**: Raw `entity`/`resident`, scope-bound tokens (`Viewed`, `Hijacked`, `Seized`, `Inspected`).

See [Lambda Expressions in Routines](RazorForge-Routines.md#capture-semantics) for full details.

---

## Slicing

The `.slice()` method extracts a subsequence using start and end indices. It accepts any `IndexNumber` (integers or
`BackIndex`).

```razorforge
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

```razorforge
protocol IndexNumber {
    routine to_index(length: UAddr) -> UAddr
}
```

Implementors: `S8`, `S16`, `S32`, `S64`, `U8`, `U16`, `U32`, `U64`, `SAddr`, `UAddr`, `BackIndex`

See [Range and Indexing](RazorForge-Range-Records.md) for details on `BackIndex` and `IndexNumber`.

---

## Sequences vs Collections

### Iterator Adapter Types

These types are used by iterator operations. They support destructuring for convenient access.

#### `Indexed<T>` — Index/Value Pairs

```razorforge
for item in list.enumerate() {
    show(f"{item.index}: {item.value}")
}

# Destructuring (recommended)
for (index, value) in list.enumerate() {
    show(f"{index}: {value}")
}
```

#### `DictEntry<K, V>` — Key/Value Pairs

```razorforge
for entry in dict {
    show(f"{entry.key}: {entry.value}")
}

# Destructuring (recommended)
for (key, value) in dict {
    show(f"{key}: {value}")
}
```

#### `Zipped<A, B, ...>` — Parallel Element Pairs

```razorforge
for pair in list1.zip(with: list2) {
    show(f"{pair.first}, {pair.second}")
}

# Destructuring (recommended)
for (a, b) in list1.zip(with: list2) {
    show(f"{a}, {b}")
}

# Chained zip - automatically flattens (NOT nested)
for (a, b, c) in list1.zip(with: list2).zip(with: list3) {
    show(f"{a}, {b}, {c}")
}
# Results in Zipped<A, B, C>, not Zipped<Zipped<A, B>, C>
```

### Entity and Resident Types in Sequences

When `T` is an `entity` or `resident`, the compiler implicitly uses `Snatched<T>` (raw pointer) internally.
This is an implementation detail - you write `Sequence<User>`, not `Sequence<Snatched<User>>`.

| Type Category   | Examples                      | Internal Storage       |
|-----------------|-------------------------------|------------------------|
| Value types     | `record`, `variant`, `choice` | Stored directly        |
| Reference types | `entity`, `resident`          | Held via `Snatched<T>` |

### Indexing

The `[]` operator is for **single element access only**:

```razorforge
let item = list[5]    # Single element access
let byte = data[0]    # First byte
```

For extracting ranges, use Seqtools methods like `.slice()`, `.take()`, `.skip()`.

---

## Core Iteration Operations

### Filtering and Projection

```razorforge
# Filter elements - returns Sequence<T>
list.where(x => x > 0)              # Sequence<S32> - keep matching
list.where_not(x => x.invalid)      # Sequence<T> - keep non-matching

# Transform elements
list.select(x => x * 2)             # Sequence<S32> - transform each
list.select(x => x.name)            # Sequence<Text> - transform to different type
list.select_many(x => x.children)   # Sequence<Child> - flatten nested sequences

# Take/Skip/Slice
list.take(5)                        # Sequence<T> - first n elements
list.take_while(x => x < 100)       # Sequence<T> - while predicate true
list.skip(10)                       # Sequence<T> - skip first n
list.skip_while(x => x < 0)         # Sequence<T> - skip while true
list.slice(from: 2, to: 7)          # Sequence<T> - elements from index 2 to 6 (exclusive)

# Enumerate - pairs each element with its index
list.enumerate()                    # Sequence<Indexed<T>> - index/value pairs
list.enumerate(start: 1)            # Start from custom index
```

### Ordering

```razorforge
list.order_by(key: x => x.value)         # Sort ascending by key
list.order_by_desc(key: x => x.value)    # Sort descending by key
list.then_by(key: x => x.name)           # Secondary sort (after order_by)
list.then_by_desc(key: x => x.priority)  # Secondary sort descending
list.reverse()                           # Reverse order
```

### Grouping and Aggregation

```razorforge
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

```razorforge
list.first()                        # First element (crashes if empty)
list.first_or_default()             # First element or default value
list.first(where: x => x.active)    # First matching element
list.last()                         # Last element
list.last_or_default()              # Last element or default
list.last(where: x => x.active)     # Last matching element
```

### Set Operations

```razorforge
list1.union(with: list2)            # Combine unique elements
list1.intersect(with: list2)        # Common elements
list1.except(with: list2)           # Elements in list1 not in list2
list1.extend(with: list2)           # Concatenate (keeps duplicates)
list.distinct()                     # Remove duplicates
list.distinct_by(key: x => x.id)    # Remove duplicates by key
```

## Sequence Manipulation

### Navigation

```razorforge
seq.next()                          # Move to next element
seq.prev()                          # Move to previous element
seq.rewind()                        # Reset to beginning
seq.seek(10)                        # Jump to position
seq.peek()                          # Look at next without moving
seq.has_next()                      # Check if more elements
seq.position()                      # Current position
```

### Zipping and Combining

```razorforge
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

```razorforge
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

```razorforge
list.chunk(size: 5)                 # Split into chunks of size 5
list.chunk_by(key: x => x.category) # Split when key changes
list.partition(by: x => x.valid)    # Split into (matching, non-matching)
list.batch(size: 10)                # Process in batches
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
let result = query.List()           # Force to list
let first = query.first()           # Get first (executes minimum needed)

# Force immediate execution
query.force()                       # Execute all operations
query.cache()                       # Execute and cache results
```

### Lazy Sequence Scope Rules

**Lazy sequences cannot escape their scope** - they must be materialized within the scope where the underlying
collection is accessible.

```razorforge
# ✅ Materialize inside scope
viewing users as u {
    let active = u.where(is_active).List()  # ✅ Materialized inside scope
    let count = u.where(is_admin).count()      # ✅ Terminal operation inside scope
}
# 'active' list can be used outside the scope

# ❌ Cannot store lazy sequence
var saved: Sequence<User>
viewing users as u {
    saved = u.where(is_active)  # ❌ CE: Cannot escape scope
}
```

**Why this restriction?**

- Lazy sequences hold references to the underlying collection
- The collection's access token (Viewed, Hijacked, etc.) expires at scope end
- Sequences must complete before the access token becomes invalid

**Materialization Methods:**

| Method                                | Returns      | Description                   |
|---------------------------------------|--------------|-------------------------------|
| `.List()`                             | `List<T>`    | Materialize into a list       |
| `.Dict(key: Routine, value: Routine)` | `Dict<K, V>` | Materialize into a dictionary |
| `.Set()`                              | `Set<T>`     | Materialize into a set        |
| `.count()`                            | `UAddr`      | Count elements (terminal)     |
| `.first()`                            | `T?`         | Get first element (terminal)  |
| `.last()`                             | `T?`         | Get last element (terminal)   |
| `.any()`                              | `Bool`       | Check if any match (terminal) |
| `.all()`                              | `Bool`       | Check if all match (terminal) |
| `.sum()`                              | `T`          | Sum elements (terminal)       |

**Correct pattern:**

```razorforge
routine get_active_users(users: Shared<List<User>>) -> List<User> {
    return users.where(is_active).List()  # ✅ Materialize before return
}

# ❌ Incorrect - would try to return lazy sequence
routine bad(users: Shared<List<User>>) -> Sequence<User> {
    return users.where(is_active)  # ❌ CE: Sequence cannot escape
}
```

## Memory Model Integration

Seqtools respect RazorForge's memory model. Read operations can be applied directly to certain types.

### Direct Seqtools Access

| Type            | Direct Seqtools? | Reason                                |
|-----------------|------------------|---------------------------------------|
| `Snatched<T>`   | ✅ Yes            | Raw pointer, read is safe             |
| `Shared<T>`     | ✅ Yes            | Single-threaded, direct access        |
| `Viewed<T>`     | ✅ Yes            | Read-only token                       |
| `Hijacked<T>`   | ✅ Yes            | Exclusive mutable token               |
| `Seized<T>`     | ✅ Yes            | MT exclusive (already locked)         |
| `Inspected<T>`  | ✅ Yes            | MT read (already locked)              |
| `Tracked<T>`    | ❌ No             | Weak ref - might be invalid           |
| `Shared<T, P>`  | ❌ No             | MT handle - needs explicit locking    |
| `Tracked<T, P>` | ❌ No             | MT weak - needs lock + validity check |

### Examples

```razorforge
# ✅ Direct access - single-threaded handles and tokens
let shared_list: Shared<List<S32>> = list.share()
let result = shared_list.where(x => x > 0).List()

viewing list as v {
    v.take(10).enumerate().List()
}

hijacking list as h {
    h.where(x => x < 0).for_each(x => x.negate!())
}

# ❌ Multi-threaded requires explicit locking
let mt_shared: Shared<List<S32>, Mutex> = list.share<Mutex>()
# mt_shared.where(x => x > 0)  # CE: Use inspecting/seizing first

# ✅ Correct for multi-threaded
inspecting mt_shared as i {
    i.where(x => x > 0).List()
}

seizing mt_shared as s {
    s.where(x => x < 0).for_each(x => x.negate!())
}

# ❌ Weak references need validity check
let tracked: Tracked<List<S32>> = ...
# tracked.where(x => x > 0)  # CE: Weak ref might be invalid

# ✅ Upgrade weak to strong first
if let strong = tracked.upgrade() {
    strong.where(x => x > 0).List()
}
```

## Common Patterns

### Pipeline Processing

```razorforge
routine process_records(records: Referred<List<Record>>) -> List<Summary> {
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
}
```

### Data Analysis

```razorforge
routine analyze_data(data: Referred<List<DataPoint>>) -> Stats {
    return Stats(
        mean: data.average(by: d => d.value),
        min: data.min(by: d => d.value),
        max: data.max(by: d => d.value),
        std_dev: calculate_std_dev(data: data),
        quartiles: data
            .order_by(key: d => d.value)
            .percentiles(at: [25, 50, 75])
    )
}
```

## Performance Considerations

1. **Lazy by default** — Operations don't execute until needed
2. **Use `force()` carefully** — Forces full evaluation
3. **Prefer single pass** — Chain operations to avoid multiple iterations
4. **Watch for materialization** — `.List()` triggers execution
5. **Consider memory** — Some operations like `group_by` may hold the entire result in memory

## Comparison with Other Languages

| Operation | RazorForge    | C# LINQ       | Python                | Rust          | JavaScript |
|-----------|---------------|---------------|-----------------------|---------------|------------|
| Filter    | `where`       | `Where`       | `filter`              | `filter`      | `filter`   |
| Transform | `select`      | `Select`      | `map`                 | `map`         | `map`      |
| Sort      | `order_by`    | `OrderBy`     | `sorted`              | `sort_by`     | `sort`     |
| Group     | `group_by`    | `GroupBy`     | `groupby`             | `group_by`    | `groupBy`  |
| Reduce    | `accumulate`  | `Aggregate`   | `reduce`/`functools`  | `fold`        | `reduce`   |
| Sum/Count | `sum`/`count` | `Sum`/`Count` | `sum`/`len`           | `sum`/`count` | N/A        |
| Lazy eval | ✅ Default     | ✅ Default     | ❌ Must use generators | ✅ Default     | ❌ Not lazy |

## See Also

- [RazorForge Memory Model](RazorForge-Memory-Model.md) - Memory tokens and access patterns
- [RazorForge Core](RazorForge-Core.md) - Core collection types
- [Suflae Seqtools](Suflae-Seqtools.md) - Suflae version
