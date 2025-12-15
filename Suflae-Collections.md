# Suflae Collections

Suflae provides a comprehensive set of dynamic, heap-allocated collections with automatic memory management. All
collections in Suflae use reference semantics and are managed by a combination of reference counting (RC) and garbage
collection (GC).

## Table of Contents

- [Overview](#overview)
- [Collection Philosophy](#collection-philosophy)
- [Entity Types](#entity-types)
- [Tuple Types](#tuple-types)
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

- Push/Pop (end): O(1) amortized
- Index access: O(1)
- Insert/Delete (middle): O(n)

**Example**:

```suflae
let items = List<s32>()
items.push(42)
items.push(13)
items.push(7)

let first = items[0]      # 42
let last = items[^1]      # 7 (negative indexing)

for item in items:
    write!(item)

items.insert(1, 99)       # Insert at index 1
let popped = items.pop()  # Remove and return last element
```

**Common Methods**:

```suflae
let list = List<s32>()

# Adding elements
list.push(5)
list.insert(0, 10)
list.extend([1, 2, 3])

# Accessing elements
let elem = list[2]
let first = list.front()
let last = list.back()

# Removing elements
let popped = list.pop()
let removed = list.remove(1)
list.clear()

# Queries
let length = list.len()
if list.is_empty():
    write!("Empty list")

# Iteration
for item in list:
    write!(item)
```

---

### BitList

Growable bit vector. Efficient storage for boolean flags.

**Complexity**:

- Set/Get bit: O(1)
- Push bit: O(1) amortized
- Count ones: O(n)

**Example**:

```suflae
let flags = BitList()
flags.push(true)
flags.push(false)
flags.push(true)

flags[1] = true           # Set bit 1 to true
let bit = flags[0]        # Read bit 0

let ones = flags.count_ones()
if flags.all():
    write!("All bits are set")
if flags.any():
    write!("At least one bit is set")
```

**Bitwise Operations**:

```suflae
let bits1 = BitList()
let bits2 = BitList()

# Bitwise operations
let and_result = bits1.and(bits2)
let or_result = bits1.or(bits2)
let xor_result = bits1.xor(bits2)
let not_result = bits1.not()
```

---

### Deque<T>

Double-ended queue. Efficient insertion and removal at both ends.

**Complexity**:

- Push/Pop (both ends): O(1)
- Index access: O(1)
- Insert/Delete (middle): O(n)

**Example**:

```suflae
let queue = Deque<Task>()

queue.push_back(task1)    # Add to back
queue.push_front(task2)   # Add to front

let front = queue.pop_front()  # Remove from front
let back = queue.pop_back()    # Remove from back

# Random access
let elem = queue[5]

# Rotation
queue.rotate_left(2)
queue.rotate_right(3)
```

**Use Cases**:

- Task queues with priority insertions
- Sliding window algorithms
- Undo/redo stacks with bidirectional access

---

### Dict<K, V>

Hash map for key-value pairs. Fast average-case operations.

**Complexity**:

- Insert/Lookup/Delete: O(1) average, O(n) worst case
- Iteration: O(n)

**Implementation**: Uses separate chaining with `SortedDict` for collision resolution, ensuring ordered traversal within
collision chains.

**Example**:

```suflae
let users = Dict<s32, User>()

# Inserting
users[123] = User("Alice")
users[456] = User("Bob")
users.insert(789, User("Carol"))

# Accessing
if users.contains_key(123):
    let user = users[123]
    write!(user.name)

# Optional get
let maybe_user = users.get(999)  # Returns Option<User>

# Removing
users.remove(456)

# Iteration
for (id, user) in users:
    write!("User {id}: {user.name}")
```

**Common Methods**:

```suflae
let dict = Dict<Text, s32>()

dict["apple"] = 5
dict["banana"] = 3

# Query methods
if dict.contains_key("apple"):
    write!("Found apple")

let keys = dict.keys()      # Get all keys
let values = dict.values()  # Get all values

# Update or insert
dict.insert("cherry", 7)
dict.remove("banana")

# Size
let count = dict.len()
```

---

### Set<T>

Hash set for unique values. Fast membership testing.

**Complexity**:

- Insert/Contains/Delete: O(1) average, O(n) worst case
- Iteration: O(n)

**Implementation**: Uses separate chaining with `SortedSet` for collision resolution, ensuring ordered traversal within
collision chains.

**Example**:

```suflae
let unique = Set<Text>()

unique.insert("apple")
unique.insert("banana")
unique.insert("apple")  # No effect - already present

if unique.contains("apple"):
    write!("Apple found")

# Set operations
let set1 = Set<s32>()
let set2 = Set<s32>()

let union = set1.union(set2)
let intersection = set1.intersection(set2)
let difference = set1.difference(set2)
let is_subset = set1.is_subset(set2)
```

**Use Cases**:

- Removing duplicates from a sequence
- Membership testing
- Set algebra operations

---

### SortedDict<K, V>

B-tree map with keys always in sorted order. Efficient for range queries and ordered iteration.

**Complexity**:

- Insert/Lookup/Delete: O(log n)
- Indexing: O(log n)
- Range queries: O(log n + k) where k is result size
- Iteration: O(n) in sorted order

**Example**:

```suflae
let sorted_users = SortedDict<Text, User>()

sorted_users["Alice"] = user1
sorted_users["Charlie"] = user2
sorted_users["Bob"] = user3

# Iterates in alphabetical order: Alice, Bob, Charlie
for (name, user) in sorted_users:
    write!("{name}: {user.email}")

# Range queries
let range = sorted_users.range("A", "C")  # Keys from "A" to "C"
```

**Use Cases**:

- Maintaining sorted data
- Range queries
- Finding min/max keys efficiently

---

### SortedSet<T>

B-tree set with elements always in sorted order. Supports indexing and range queries.

**Complexity**:

- Insert/Contains/Delete: O(log n)
- Indexing: O(log n)
- Range queries: O(log n + k)
- Iteration: O(n) in sorted order

**Example**:

```suflae
let scores = SortedSet<s32>()

scores.insert(95)
scores.insert(87)
scores.insert(92)
scores.insert(78)

# Access by index (sorted order)
let lowest = scores[0]    # 78
let highest = scores[^1]  # 95

# Range queries
let passing = scores.range(80, 100)  # All scores 80-100

# Find rank
let rank = scores.rank(90)  # Position of 90 in sorted order
```

**Use Cases**:

- Leaderboards
- Sorted unique elements
- Finding k-th smallest/largest element

---

### SortedList<T>

B-tree that allows duplicate elements. Maintains sort order with efficient indexing.

**Complexity**:

- Insert: O(log n)
- Indexing: O(log n)
- Delete: O(log n)
- Iteration: O(n) in sorted order

**Example**:

```suflae
let grades = SortedList<f64>()

grades.insert(85.5)
grades.insert(92.0)
grades.insert(85.5)  # Duplicates allowed
grades.insert(78.5)

# Access by index
let median = grades[grades.len() / 2]

# Find range
let count = grades.count_range(80.0, 90.0)  # Count items in range
```

**Use Cases**:

- Maintaining sorted data with duplicates
- Finding median or percentiles
- Time-series data

---

### PriorityQueue<TElement, TPriority>

Binary min-heap for priority-based processing. Elements with lowest priority values are processed first.

**Complexity**:

- Push: O(log n)
- Pop (min): O(log n)
- Peek: O(1)

**Example**:

```suflae
let tasks = PriorityQueue<Task, s32>()

tasks.push(critical_task, 1)      # Priority 1 (highest)
tasks.push(normal_task, 5)        # Priority 5
tasks.push(low_priority_task, 10) # Priority 10 (lowest)

# Process tasks by priority
while not tasks.is_empty():
    let next_task = tasks.pop!()  # Gets critical_task first
    process(next_task)

# Peek without removing
let highest = tasks.peek()
```

**Use Cases**:

- Task scheduling
- Dijkstra's algorithm
- Event simulation
- Job queuing systems

---

## Tuple Types

### Tuple<T...>

Heterogeneous fixed-size collection with reference semantics. Used when tuple contains entity types.

**Example**:

```suflae
let mixed: Tuple<s32, Text, List<s32>> = (42, "hello", List<s32>())

let num = mixed[0]     # 42
let text = mixed[1]    # "hello"
let list = mixed[2]    # List<s32>

# Reference semantics
let alias = mixed      # Both reference the same tuple
```

### ValueTuple<T...>

Heterogeneous fixed-size collection with value semantics. Automatically used when all elements are record types.

**Example**:

```suflae
let point: ValueTuple<s32, s32, f64> = (10, 20, 5.5)

let x = point[0]  # 10
let y = point[1]  # 20
let z = point[2]  # 5.5

# Value semantics
let copy = point  # Full copy of all elements
```

**Automatic Selection**:

The compiler automatically chooses between `Tuple` and `ValueTuple` based on element types:

```suflae
# All records -> ValueTuple (value semantics)
let coords = (10, 20, 5.5)  # ValueTuple<s32, s32, f64>

# Contains entity -> Tuple (reference semantics)
let data = (42, List<s32>())  # Tuple<s32, List<s32>>
```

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

### Dynamic Arrays (List, BitList, Deque)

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
let list = List<s32>()
let dict = Dict<Text, User>()
let set = Set<f64>()
let sorted = SortedDict<Text, s32>()
let queue = PriorityQueue<Task, s32>()

# With initial values
let numbers = List<s32>([1, 2, 3, 4, 5])
```

### Working with Nested Collections

```suflae
# List of lists
let matrix = List<List<f64>>()
matrix.push(List<f64>([1.0, 2.0, 3.0]))
matrix.push(List<f64>([4.0, 5.0, 6.0]))

let cell = matrix[0][1]  # 2.0

# Dict of lists
let groups = Dict<Text, List<User>>()
groups["admins"] = List<User>()
groups["admins"].push(admin_user)
```

### Range Queries with Sorted Collections

```suflae
let timestamps = SortedList<f64>()
timestamps.insert(1.5)
timestamps.insert(2.3)
timestamps.insert(4.7)
timestamps.insert(3.1)

# Get all timestamps between 2.0 and 4.0
let range = timestamps.range(2.0, 4.0)  # [2.3, 3.1]

# Count items in range
let count = timestamps.count_range(2.0, 4.0)  # 2
```

### Set Operations

```suflae
let set1 = Set<s32>([1, 2, 3, 4])
let set2 = Set<s32>([3, 4, 5, 6])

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
    deadline: f64

let scheduler = PriorityQueue<Task, f64>()

# Add tasks with deadlines as priority
scheduler.push(Task("Deploy", 1.5), 1.5)
scheduler.push(Task("Review", 3.0), 3.0)
scheduler.push(Task("Fix bug", 0.5), 0.5)

# Process tasks by deadline
while not scheduler.is_empty():
    let next = scheduler.pop!()
    write!("Processing: {next.name}")  # "Fix bug", "Deploy", "Review"
```

### Dictionary Patterns

```suflae
let cache = Dict<Text, Result>()

# Get or insert pattern
if not cache.contains_key(key):
    cache[key] = compute_expensive_result()

let result = cache[key]

# Update existing
if cache.contains_key(key):
    cache[key] = new_value

# Counting pattern
let word_counts = Dict<Text, s32>()
for word in words:
    if word_counts.contains_key(word):
        word_counts[word] = word_counts[word] + 1
    else:
        word_counts[word] = 1
```

### Memory Management

All Suflae collections are automatically managed:

```suflae
def process_data():
    let temp_list = List<s32>()
    temp_list.push(1)
    temp_list.push(2)
    # temp_list is automatically deallocated when function returns

let global_dict = Dict<Text, User>()

def add_user(name: Text, user: User):
    global_dict[name] = user
    # user is reference counted, deallocated when no references remain
```

---

## See Also

- [RazorForge-Collections](RazorForge-Collections.md) - RazorForge's 3-tier collection system
- [Suflae-Text](Suflae-Text.md) - String and text handling in Suflae
- [Suflae-Memory-Model](Suflae-Memory-Model.md) - Understanding automatic memory management
