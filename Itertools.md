# Itertools

## Overview

RazorForge/Suflae provides LINQ-style iteration operations for collections. All operations work with lambdas that can
capture copyable or sharable objects from their environment, and chain fluently.

### Lambda Capture Rules

A key feature of `Itertools` is the ability for lambdas (anonymous routines) to "capture" variables from their
surrounding
scope. This allows for concise and readable code. The safety of these captures is guaranteed by the core memory model of
each language.

Example:

```
let threshold = 100
let numbers = [50, 120, 80, 200]

# This lambda captures the 'threshold' variable.
let large_numbers = numbers.where(n => n > threshold)
```

#### Capture Semantics in Suflae

In Suflae, the capture behavior is automatic and safe:

- Capturing a `record`: The `record` is copied by value into the lambda. The lambda works with an independent copy,
  ensuring
  no side effects.

- Capturing an `entity`: The reference to the `entity` is shared (via reference counting). The lambda holds a reference
  to the
  original object.

- Capturing a `shared entity`: The thread-safe reference is shared (via atomic reference counting), allowing the lambda
  to
  be used safely across concurrent tasks.

#### Capture Semantics in RazorForge

In RazorForge, captures must be explicit and align with the memory token system:

- A lambda cannot capture raw, owned `entity`. This would violate the ownership model.

- A lambda can only capture `Retained<T>`, `Shared<T, Policy>`, `Tracked<Retained<T>>`, `Tracked<Shared<T, Policy>>`.
  The token itself dictates
  how
  the captured
  variable can be accessed, preserving RazorForge's memory safety guarantees. Note that `Hijacked<T>` CANNOT be
  captured.

```
let data = MyData().share() # Create a shared token

# The lambda captures the 'Shared<MyData>' token, not the raw object.
let results = my_list.select(item => item.process_with(data))
```

This approach provides the convenience of closures while upholding the explicitness and safety of RazorForge's memory
model.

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
iter1.zip(with: iter2)              # Combine parallel elements into tuples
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

```razorforge
# Combinations - order doesn't matter
list.combinations(pick: 2)                # All 2-element combinations
list.combinations_with_replacement(pick: 2)  # Combinations allowing duplicates

# Permutations - order matters
list.permutations()                 # All permutations of full list
list.permutations(pick: 3)                # All 3-element permutations

# Examples
[1,2,3].combinations(pick: 2)             # [(1,2), (1,3), (2,3)]
[1,2,3].permutations(pick: 2)             # [(1,2), (2,1), (1,3), (3,1), (2,3), (3,2)]
[1,2].combinations_with_replacement(pick: 2)  # [(1,1), (1,2), (2,2)]
```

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
let result = query.to_list()        # Force to list
let first = query.first()           # Get first (executes minimum needed)

# Force immediate execution
query.force()                       # Execute all operations
query.cache()                       # Execute and cache results
```

### Lazy Iterator Scope Rules

**Lazy iterators cannot escape their scope** - they must be materialized within the scope where the underlying
collection is accessible.

```razorforge
# ✅ Materialize inside scope
viewing users as u {
    let active = u.where(is_active).to_list()  # ✅ Materialized inside scope
    let count = u.where(is_admin).count()      # ✅ Terminal operation inside scope
}
# 'active' list can be used outside the scope

# ❌ Cannot store lazy iterator
var saved: Iterator<User>
viewing users as u {
    saved = u.where(is_active)  # ❌ CE: Cannot escape scope
}
```

**Why this restriction?**

- Lazy iterators hold references to the underlying collection
- The collection's access token (Viewed, Hijacked, etc.) expires at scope end
- Iterators must complete before the access token becomes invalid

**Materialization Methods:**

| Method              | Returns      | Description                        |
|---------------------|--------------|------------------------------------|
| `.to_list()`        | `List<T>`    | Collect into a list                |
| `.to_dict(key_rtn)` | `Dict<K, V>` | Collect into a dictionary          |
| `.to_set()`         | `Set<T>`     | Collect into a set                 |
| `.count()`          | `uaddr`      | Count elements (terminal)          |
| `.first()`          | `T?`         | Get first element (terminal)       |
| `.last()`           | `T?`         | Get last element (terminal)        |
| `.any()`            | `bool`       | Check if any match (terminal)      |
| `.all()`            | `bool`       | Check if all match (terminal)      |
| `.sum()`            | `T`          | Sum elements (terminal)            |
| `.force()`          | `()`         | Force execution without collecting |

**Correct pattern:**

```razorforge
routine get_active_users(users: Retained<List<User>>) -> List<User> {
    viewing users as u {
        return u.where(is_active).to_list()  # ✅ Materialize before return
    }
}

# ❌ Incorrect - would try to return lazy iterator
routine bad(users: Retained<List<User>>) -> Iterator<User> {
    viewing users as u {
        return u.where(is_active)  # ❌ CE: Iterator cannot escape
    }
}
```

## Memory Model Integration

Itertools respect RazorForge's memory model:

```razorforge
# Operations on different wrapper types
routine process_shared(items: Shared<List<s32>, Mutex>) {
    # Shared allows mutation through seizing
    seizing items as i {
        i.where(x => x > 0)
         .select(x => x * 2)
         .to_list()
    }
}

routine process_referred(items: Referred<List<s32>>) {
    # Referred allows read-only operations
    let sum = items.sum(x => x)
    let max = items.max(x => x)
}

routine process_hijacked(items: Hijacked<List<s32>>) {
    # Hijacked allows full mutation
    items.where(x => x < 0)
         .for_each(x => x.negate!())  # Mutate in place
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
        .to_list()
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

### Batch Processing

```razorforge
routine batch_process(items: Hijacked<List<Item>>) {
    items
        .chunk(size: 100)           # Process in batches of 100
        .for_each_parallel(action: batch => {
            batch.for_each(action: item => item.process!())
        })
}
```

## Performance Considerations

1. **Lazy by default** — Operations don't execute until needed
2. **Use `force()` carefully** — Forces full evaluation
3. **Prefer single pass** — Chain operations to avoid multiple iterations
4. **Watch for materialization** — `to_list()` trigger execution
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
