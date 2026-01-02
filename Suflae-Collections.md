# Suflae Collections

Suflae provides a comprehensive set of dynamic, heap-allocated collections with automatic memory management. All
collections in Suflae use reference semantics and are managed by a combination of reference counting (RC) and garbage
collection (GC).

## Table of Contents

- [Overview](#overview)
- [Collection Philosophy](#collection-philosophy)
- [Entity Types](#entity-types)
- [Performance Characteristics](#performance-characteristics)
- [Usage Examples](#usage-examples)

---

## Overview

Suflae collections are designed for ease of use and flexibility:

- **Automatic Memory Management**: Reference counting with cycle-detecting garbage collection
- **Dynamic Growth**: All collections grow automatically as needed
- **No Fixed-Size Types**: Focus on dynamic, heap-allocated collections
- **Reference Semantics**: Assignment creates references, not copies
- **Indentation-Based Syntax**: Clean, readable code structure

---

## Collection Philosophy

Suflae prioritizes developer productivity and safety:

- **No Manual Memory Management**: All collections are automatically deallocated
- **Growth on Demand**: Collections resize automatically, no capacity planning needed
- **Type Safety**: Generic type parameters ensure compile-time safety
- **Rich API**: Comprehensive methods for common operations
- **Iteration Support**: All collections support for-in loops and iterators

---

## Entity Types

All Suflae collections are entity types (heap-allocated with reference semantics).

### List<T>

Dynamic array that grows automatically. Optimized for append operations and random access.

**Complexity**:

- Add/Remove (end): O(1) amortized
- Index access: O(1)
- Add/Remove (middle): O(n)

**Example**:

```suflae
let items = List<S32>()
items.add_last(42)
items.add_last(13)
items.add_last(7)

let first = items[0]      # 42 (__getitem__!)
let last = items[^1]      # 7 (negative indexing)

for item in items:
    write!(item)

items.add(at: 1, 99)               # Insert at index 1
let popped = items.remove_last!()  # Remove and return last element
```

**Methods**:

| Method             | Parameters                  | Returns | Description                                            |
|--------------------|-----------------------------|---------|--------------------------------------------------------|
| `add_last`         | `value: T`                  | —       | Append to end (O(1) amortized)                         |
| `add_first`        | `value: T`                  | —       | Prepend to start (O(n))                                |
| `add`              | `at: UAddr, value: T`       | —       | Insert at position (O(n))                              |
| `add_all`          | `items: List<T>`            | —       | Add multiple at end                                    |
| `add_all`          | `at: UAddr, items: List<T>` | —       | Add multiple at position                               |
| `[index]`          | `index: UAddr`              | `T`     | Get element (`__getitem__!`, crashes if out of bounds) |
| `[index] = value`  | `index: UAddr, value: T`    | —       | Set element (`__setitem__!`, crashes if out of bounds) |
| `try_getitem`      | `index: UAddr`              | `T?`    | Safe get                                               |
| `try_setitem`      | `index: UAddr, value: T`    | `Bool?` | Safe set                                               |
| `remove_last!`     | —                           | `T`     | Remove from end (O(1), crashes if empty)               |
| `remove_first!`    | —                           | `T`     | Remove from start (O(n), crashes if empty)             |
| `remove!`          | `at: UAddr`                 | `T`     | Remove at position (O(n), crashes if out of bounds)    |
| `try_remove_last`  | —                           | `T?`    | Safe remove from end                                   |
| `try_remove_first` | —                           | `T?`    | Safe remove from start                                 |
| `try_remove`       | `at: UAddr`                 | `T?`    | Safe remove at position                                |
| `count`            | —                           | `UAddr` | Number of elements                                     |
| `is_empty`         | —                           | `Bool`  | Check if empty                                         |
| `clear`            | —                           | —       | Remove all elements                                    |

---

### BitList

Growable bit vector. Efficient storage for boolean flags.

**Complexity**:

- Set/Get bit: O(1)
- Add bit: O(1) amortized
- Count ones: O(n)

**Example**:

```suflae
let flags = BitList()
flags.add_last(true)
flags.add_last(false)
flags.add_last(true)

flags[1] = true           # __setitem__! (crash if out of bounds)
let bit = flags[0]        # __getitem__! (crash if out of bounds)

let ones = flags.count_ones()
if flags.all():
    write!("All bits are set")
if flags.any():
    write!("At least one bit is set")
```

**Methods**:

| Method          | Parameters                | Returns   | Description                                        |
|-----------------|---------------------------|-----------|----------------------------------------------------|
| `add_last`      | `bit: Bool`               | —         | Append bit to end                                  |
| `[index]`       | `index: UAddr`            | `Bool`    | Get bit (`__getitem__!`, crashes if out of bounds) |
| `[index] = bit` | `index: UAddr, bit: Bool` | —         | Set bit (`__setitem__!`, crashes if out of bounds) |
| `try_getitem`   | `index: UAddr`            | `Bool?`   | Safe get                                           |
| `try_setitem`   | `index: UAddr, bit: Bool` | `Bool?`   | Safe set                                           |
| `count`         | —                         | `UAddr`   | Number of bits                                     |
| `count_ones`    | —                         | `UAddr`   | Number of true bits                                |
| `all`           | —                         | `Bool`    | All bits true?                                     |
| `any`           | —                         | `Bool`    | Any bit true?                                      |
| `and`           | `other: BitList`          | `BitList` | Bitwise AND                                        |
| `or`            | `other: BitList`          | `BitList` | Bitwise OR                                         |
| `xor`           | `other: BitList`          | `BitList` | Bitwise XOR                                        |
| `not`           | —                         | `BitList` | Bitwise NOT                                        |
| `clear`         | —                         | —         | Remove all bits                                    |

---

### Deque<T>

Double-ended queue. Efficient insertion and removal at both ends.

**Complexity**:

- Add/Remove (both ends): O(1)
- Index access: O(1)
- Add/Remove (middle): O(n)

**Example**:

```suflae
let queue = Deque<Task>()

queue.add_last(task1)     # Add to back
queue.add_first(task2)    # Add to front

let front = queue.remove_first!()  # Remove from front (crash if empty)
let back = queue.remove_last!()    # Remove from back (crash if empty)

# Random access
let elem = queue[5]       # __getitem__! (crash if out of bounds)

# Rotation
queue.rotate_left(2)
queue.rotate_right(3)
```

**Methods**:

| Method             | Parameters               | Returns | Description                                            |
|--------------------|--------------------------|---------|--------------------------------------------------------|
| `add_last`         | `value: T`               | —       | Add to end (O(1))                                      |
| `add_first`        | `value: T`               | —       | Add to front (O(1))                                    |
| `add_all`          | `items: List<T>`         | —       | Add multiple at end                                    |
| `remove_last!`     | —                        | `T`     | Remove from end (crashes if empty)                     |
| `remove_first!`    | —                        | `T`     | Remove from front (crashes if empty)                   |
| `try_remove_last`  | —                        | `T?`    | Safe remove from end                                   |
| `try_remove_first` | —                        | `T?`    | Safe remove from front                                 |
| `[index]`          | `index: UAddr`           | `T`     | Get element (`__getitem__!`, crashes if out of bounds) |
| `[index] = value`  | `index: UAddr, value: T` | —       | Set element (`__setitem__!`, crashes if out of bounds) |
| `try_getitem`      | `index: UAddr`           | `T?`    | Safe get                                               |
| `try_setitem`      | `index: UAddr, value: T` | `Bool?` | Safe set                                               |
| `count`            | —                        | `UAddr` | Number of elements                                     |
| `is_empty`         | —                        | `Bool`  | Check if empty                                         |
| `rotate_left`      | `n: UAddr`               | —       | Rotate elements left                                   |
| `rotate_right`     | `n: UAddr`               | —       | Rotate elements right                                  |
| `clear`            | —                        | —       | Remove all elements                                    |

---

### Dict<K, V>

Hash map for key-value pairs. Fast average-case operations.

**Complexity**:

- Add/Lookup/Remove: O(1) average, O(n) worst case
- Iteration: O(n)

**Implementation**: Uses separate chaining with `SortedDict` for collision resolution, ensuring ordered traversal within
collision chains.

**Example**:

```suflae
let users = Dict<S32, User>()

# Adding
users.add(123, User("Alice"))
users.add(456, User("Bob"))

# Accessing (crash if not found)
let user = users[123]              # __getitem__!
let maybe = users.try_getitem(999) # Returns User?

# Updating existing (crash if not found)
users[123] = User("Alicia")        # __setitem__!

if users.contains_key(123):
    write!(users[123].name)

# Removing (crash if not found)
users.remove!(456)
users.try_remove(999)  # Returns User?

# Iteration
for (id, user) in users:
    write!("User {id}: {user.name}")
```

**Methods**:

| Method          | Parameters          | Returns   | Description                                            |
|-----------------|---------------------|-----------|--------------------------------------------------------|
| `add`           | `key: K, value: V`  | —         | Add new key-value pair                                 |
| `add_all`       | `other: Dict<K, V>` | —         | Add all from another dict                              |
| `[key]`         | `key: K`            | `V`       | Get value (`__getitem__!`, crashes if not found)       |
| `[key] = value` | `key: K, value: V`  | —         | Update existing (`__setitem__!`, crashes if not found) |
| `try_getitem`   | `key: K`            | `V?`      | Safe get                                               |
| `try_setitem`   | `key: K, value: V`  | `Bool?`   | Safe set                                               |
| `remove!`       | `key: K`            | `V`       | Remove (crashes if not found)                          |
| `try_remove`    | `key: K`            | `V?`      | Safe remove                                            |
| `contains_key`  | `key: K`            | `Bool`    | Check if key exists                                    |
| `keys`          | —                   | `List<K>` | Get all keys                                           |
| `values`        | —                   | `List<V>` | Get all values                                         |
| `count`         | —                   | `UAddr`   | Number of entries                                      |
| `is_empty`      | —                   | `Bool`    | Check if empty                                         |
| `clear`         | —                   | —         | Remove all entries                                     |

---

### Set<T>

Hash set for unique values. Fast membership testing.

**Complexity**:

- Add/Contains/Remove: O(1) average, O(n) worst case
- Iteration: O(n)

**Implementation**: Uses separate chaining with `SortedSet` for collision resolution, ensuring ordered traversal within
collision chains.

**Example**:

```suflae
let unique = Set<S32>()

unique.add(5)
unique.add(10)
unique.add(5)  # No effect - already present
unique.add_all([1, 2, 3])

if unique.contains(5):
    write!("Found 5")

# Remove (crash if not found)
unique.remove!(5)
unique.try_remove(999)  # Returns Bool?

# Set operations
let set1 = Set<S32>()
let set2 = Set<S32>()

let union = set1.union(set2)
let intersection = set1.intersection(set2)
let difference = set1.difference(set2)
```

**Methods**:

| Method         | Parameters       | Returns  | Description                   |
|----------------|------------------|----------|-------------------------------|
| `add`          | `value: T`       | —        | Add element (no-op if exists) |
| `add_all`      | `items: List<T>` | —        | Add multiple elements         |
| `remove!`      | `value: T`       | —        | Remove (crashes if not found) |
| `try_remove`   | `value: T`       | `Bool?`  | Safe remove                   |
| `contains`     | `value: T`       | `Bool`   | Check membership              |
| `union`        | `other: Set<T>`  | `Set<T>` | Set union                     |
| `intersection` | `other: Set<T>`  | `Set<T>` | Set intersection              |
| `difference`   | `other: Set<T>`  | `Set<T>` | Set difference                |
| `is_subset`    | `other: Set<T>`  | `Bool`   | Check if subset               |
| `count`        | —                | `UAddr`  | Number of elements            |
| `is_empty`     | —                | `Bool`   | Check if empty                |
| `clear`        | —                | —        | Remove all elements           |

---

### SortedDict<K, V>

B-tree map with keys always in sorted order. Efficient for range queries and ordered iteration.

**Complexity**:

- Add/Lookup/Remove: O(log n)
- Indexing: O(log n)
- Range queries: O(log n + k) where k is result size
- Iteration: O(n) in sorted order

**Example**:

```suflae
let sorted_users = SortedDict<Text, User>()

sorted_users.add("Alice", user1)
sorted_users.add("Charlie", user2)
sorted_users.add("Bob", user3)

sorted_users["Alice"] = user1_updated  # Update (crash if not found)

# Iterates in alphabetical order: Alice, Bob, Charlie
for (name, user) in sorted_users:
    write!("{name}: {user.email}")

# Range queries
let range = sorted_users.range("A", "C")  # Keys from "A" to "C"
```

**Methods**:

| Method          | Parameters         | Returns                 | Description                                            |
|-----------------|--------------------|-------------------------|--------------------------------------------------------|
| `add`           | `key: K, value: V` | —                       | Add key-value pair                                     |
| `[key]`         | `key: K`           | `V`                     | Get value (`__getitem__!`, crashes if not found)       |
| `[key] = value` | `key: K, value: V` | —                       | Update existing (`__setitem__!`, crashes if not found) |
| `try_getitem`   | `key: K`           | `V?`                    | Safe get                                               |
| `try_setitem`   | `key: K, value: V` | `Bool?`                 | Safe set                                               |
| `remove!`       | `key: K`           | `V`                     | Remove (crashes if not found)                          |
| `try_remove`    | `key: K`           | `V?`                    | Safe remove                                            |
| `contains_key`  | `key: K`           | `Bool`                  | Check if key exists                                    |
| `range`         | `from: K, to: K`   | `List<DictEntry<K, V>>` | Get entries in range                                   |
| `count`         | —                  | `UAddr`                 | Number of entries                                      |
| `is_empty`      | —                  | `Bool`                  | Check if empty                                         |
| `clear`         | —                  | —                       | Remove all entries                                     |

---

### SortedSet<T>

B-tree set with elements always in sorted order. Supports indexing and range queries.

**Complexity**:

- Add/Contains/Remove: O(log n)
- Indexing: O(log n)
- Range queries: O(log n + k)
- Iteration: O(n) in sorted order

**Example**:

```suflae
let scores = SortedSet<S32>()

scores.add(95)
scores.add(87)
scores.add(92)
scores.add(78)

# Access by index (sorted order, crash if out of bounds)
let lowest = scores[0]    # 78 (__getitem__!)
let highest = scores[^1]  # 95

# Range queries
let passing = scores.range(80, 100)  # All scores 80-100

# Remove (crash if not found)
scores.remove!(87)
```

**Methods**:

| Method        | Parameters       | Returns   | Description                                             |
|---------------|------------------|-----------|---------------------------------------------------------|
| `add`         | `value: T`       | —         | Add element                                             |
| `add_all`     | `items: List<T>` | —         | Add multiple elements                                   |
| `[index]`     | `index: UAddr`   | `T`       | Get by index (`__getitem__!`, crashes if out of bounds) |
| `try_getitem` | `index: UAddr`   | `T?`      | Safe get by index                                       |
| `remove!`     | `value: T`       | —         | Remove (crashes if not found)                           |
| `try_remove`  | `value: T`       | `Bool?`   | Safe remove                                             |
| `contains`    | `value: T`       | `Bool`    | Check membership                                        |
| `range`       | `from: T, to: T` | `List<T>` | Get elements in range                                   |
| `rank`        | `value: T`       | `UAddr`   | Position in sorted order                                |
| `count`       | —                | `UAddr`   | Number of elements                                      |
| `is_empty`    | —                | `Bool`    | Check if empty                                          |
| `clear`       | —                | —         | Remove all elements                                     |

---

### SortedList<T>

B-tree that allows duplicate elements. Maintains sort order with efficient indexing. Read-only indexing (no
`__setitem__!`).

**Complexity**:

- Add: O(log n)
- Indexing: O(log n)
- Remove: O(log n)
- Iteration: O(n) in sorted order

**Example**:

```suflae
let grades = SortedList<F64>()

grades.add(85.5)
grades.add(92.0)
grades.add(85.5)  # Duplicates allowed
grades.add(78.5)

# Access by index (crash if out of bounds)
let median = grades[grades.count() // 2]  # __getitem__!

# Remove (crash if not found)
grades.remove!(85.5)

# Find range
let count = grades.count_range(80.0, 90.0)  # Count items in range
```

**Methods**:

| Method        | Parameters       | Returns   | Description                                             |
|---------------|------------------|-----------|---------------------------------------------------------|
| `add`         | `value: T`       | —         | Add element (maintains sort)                            |
| `add_all`     | `items: List<T>` | —         | Add multiple elements                                   |
| `[index]`     | `index: UAddr`   | `T`       | Get by index (`__getitem__!`, crashes if out of bounds) |
| `try_getitem` | `index: UAddr`   | `T?`      | Safe get by index                                       |
| `remove!`     | `value: T`       | —         | Remove (crashes if not found)                           |
| `try_remove`  | `value: T`       | `Bool?`   | Safe remove                                             |
| `range`       | `from: T, to: T` | `List<T>` | Get elements in range                                   |
| `count_range` | `from: T, to: T` | `UAddr`   | Count items in range                                    |
| `count`       | —                | `UAddr`   | Number of elements                                      |
| `is_empty`    | —                | `Bool`    | Check if empty                                          |
| `clear`       | —                | —         | Remove all elements                                     |

---

### PriorityQueue<TElement, TPriority>

Binary min-heap for priority-based processing. Elements with lowest priority values are processed first.

**Complexity**:

- Add: O(log n)
- Remove (min): O(log n)
- Peek: O(1)

**Example**:

```suflae
let tasks = PriorityQueue<Task, S32>()

tasks.add(critical_task, 1)      # Priority 1 (highest)
tasks.add(normal_task, 5)        # Priority 5
tasks.add(low_priority_task, 10) # Priority 10 (lowest)

# Process tasks by priority
while not tasks.is_empty():
    let next_task = tasks.remove_first!()  # Gets critical_task first (crash if empty)
    process(next_task)

# Safe variant
let maybe = tasks.try_remove_first()

# Peek without removing
let highest = tasks.peek()
```

**Methods**:

| Method             | Parameters                               | Returns     | Description                            |
|--------------------|------------------------------------------|-------------|----------------------------------------|
| `add`              | `element: TElement, priority: TPriority` | —           | Add element with priority              |
| `remove_first!`    | —                                        | `TElement`  | Remove min priority (crashes if empty) |
| `try_remove_first` | —                                        | `TElement?` | Safe remove min                        |
| `peek`             | —                                        | `TElement?` | View min without removing              |
| `count`            | —                                        | `UAddr`     | Number of elements                     |
| `is_empty`         | —                                        | `Bool`      | Check if empty                         |
| `clear`            | —                                        | —           | Remove all elements                    |

**Use Cases**:

- Task scheduling
- Dijkstra's algorithm
- Event simulation
- Job queuing systems

---

## Performance Characteristics

### Hash-Based Collections (Dict, Set)

- **Average Case**: O(1) for insert, lookup, delete
- **Worst Case**: O(n) when many hash collisions occur
- **Space**: O(n)
- **Load Factor**: Automatically managed, rehashes when needed

### Sorted Collections (SortedDict, SortedSet, SortedList)

All use B-tree structures for balanced performance:

- **Insert/Delete/Search**: O(log n)
- **Indexing**: O(log n)
- **Range queries**: O(log n + k) where k is result size
- **Iteration**: O(n) in sorted order
- **Space**: O(n)

### Dynamic Lists (List, BitList, Deque)

- **Push/Pop (end)**: O(1) amortized
- **Push/Pop (front, Deque only)**: O(1)
- **Random access**: O(1)
- **Insert/Delete (middle)**: O(n)
- **Space**: O(n) with some overhead for growth

### Priority Queue

- **Push**: O(log n)
- **Pop (min)**: O(log n)
- **Peek**: O(1)
- **Space**: O(n)

---

## Usage Examples

### Collection Initialization

```suflae
# Entity collections with type inference
let list = List<S32>()
let dict = Dict<Text, User>()
let set = Set<F64>()
let sorted = SortedDict<Text, S32>()
let queue = PriorityQueue<Task, S32>()

# With initial values
let numbers = List<S32>([1, 2, 3, 4, 5])
```

### Working with Nested Collections

```suflae
# List of lists
let matrix = List<List<F64>>()
matrix.add_last(List<F64>([1.0, 2.0, 3.0]))
matrix.add_last(List<F64>([4.0, 5.0, 6.0]))

let cell = matrix[0][1]  # 2.0

# Dict of lists
let groups = Dict<Text, List<User>>()
groups.add("admins", List<User>())
groups["admins"].add_last(admin_user)
```

### Range Queries with Sorted Collections

```suflae
let timestamps = SortedList<F64>()
timestamps.add(1.5)
timestamps.add(2.3)
timestamps.add(4.7)
timestamps.add(3.1)

# Get all timestamps between 2.0 and 4.0
let range = timestamps.range(2.0, 4.0)  # [2.3, 3.1]

# Count items in range
let count = timestamps.count_range(2.0, 4.0)  # 2
```

### Set Operations

```suflae
let set1 = Set<S32>([1, 2, 3, 4])
let set2 = Set<S32>([3, 4, 5, 6])

let union = set1.union(set2)              # {1, 2, 3, 4, 5, 6}
let intersection = set1.intersection(set2) # {3, 4}
let difference = set1.difference(set2)     # {1, 2}

if set1.is_subset(set2):
    write!("set1 is subset of set2")
```

### Priority Queue for Task Scheduling

```suflae
record Task:
    name: Text
    deadline: F64

let scheduler = PriorityQueue<Task, F64>()

# Add tasks with deadlines as priority
scheduler.add(Task("Deploy", 1.5), 1.5)
scheduler.add(Task("Review", 3.0), 3.0)
scheduler.add(Task("Fix bug", 0.5), 0.5)

# Process tasks by deadline
while not scheduler.is_empty():
    let next = scheduler.remove_first!()
    write!("Processing: {next.name}")  # "Fix bug", "Deploy", "Review"
```

### Dictionary Patterns

```suflae
let cache = Dict<Text, Result>()

# Get or add pattern
if not cache.contains_key(key):
    cache.add(key, compute_expensive_result())

let result = cache[key]

# Update existing
if cache.contains_key(key):
    cache[key] = new_value

# Counting pattern
let word_counts = Dict<Text, S32>()
for word in words:
    if word_counts.contains_key(word):
        word_counts[word] = word_counts[word] + 1
    else:
        word_counts.add(word, 1)
```

### Memory Management

All Suflae collections are automatically managed:

```suflae
routine process_data():
    let temp_list = List<S32>()
    temp_list.add_last(1)
    temp_list.add_last(2)
    # temp_list is automatically deallocated when routine returns

let global_dict = Dict<Text, User>()

routine add_user(name: Text, user: User):
    global_dict.add(name, user)
    # user is reference counted, deallocated when no references remain
```

---

## See Also

- [RazorForge-Collections](RazorForge-Collections.md) - RazorForge's 3-tier collection system
- [Suflae-Text](Suflae-Text.md) - String and text handling in Suflae
- [Suflae-Memory-Model](Suflae-Memory-Model.md) - Understanding automatic memory management
