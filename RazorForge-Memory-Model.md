# RazorForge Memory Model

## Table of Contents

- [The Story of Memory](#the-story-of-memory)
- [Core Concept: Links, Not Ownership](#core-concept-links-not-ownership)
- [Scoped Access: viewing, hijacking, and locking](#scoped-access-viewing-hijacking-and-locking)
- [Access Token Types](#access-token-types)
- [The Invalidation Principle](#the-invalidation-principle)
- [Container Semantics](#container-semantics)
- [Core Operations](#core-operations)
- [Wrapper Types](#wrapper-types)
- [The Floating Entity Rule](#the-floating-entity-rule)
- [The Exception: Usurping Recipes](#the-exception-usurping-recipes)
- [Automatic Operations](#automatic-operations)
- [Detailed Token Behaviors](#detailed-token-behaviors)
- [danger! Zone—Breaking All Rules](#danger-zonebreaking-all-rules)
- [Memory Operation Matrix](#memory-operation-matrix)
- [Common Patterns](#common-patterns)
- [No Partial Access](#no-partial-access)
- [Philosophy: Why This Works](#philosophy-why-this-works)
- [Comparison with Other Languages](#comparison-with-other-languages)
- [Innovation Summary](#innovation-summary)
- [Cake Simplifications](#cake-simplifications)

---

## The Story of Memory

RazorForge memory management follows a simple narrative:

1. **Recipes create floating entities**—exist in memory but no one has a link to them
2. **First person establishes a link**—"catching" creates a symbolic link (pointer) to the entity
3. **Creating tokens invalidates source**—each token transformation breaks the previous link
4. **Out of scope = everything dies**—links severed, entities destroyed, no questions asked

The `!` suffix marks operations that can crash/panic on invalid use—these are the "dangerous" actions in our story.

## Core Concept: Links, Not Ownership

When you "catch" a floating entity, you're not taking possession—you're establishing a symbolic link to it:

```razorforge
public recipe __create__() -> Node {
    return Node(42)  # entity exists in memory, floating (no links yet)
}

let mine = Node()  # 'mine' establishes first link to the floating entity
                     # NOT moving/copying, just creating a pointer
```

## Scoped Access: `viewing`, `hijacking`, and `locking`

RazorForge provides **scoped statement syntax** for safe, temporary access to entities and residents:

### `viewing` — Scoped Read-Only Access

**Syntax:** `viewing <object> as <handle> { ... }`

```razorforge
viewing logger as v {
    show(v.to_text())
    show(v.log_count)
} # Access released automatically
```

**Properties:**

- ✅ Read-only access
- ✅ Can be copied (e.g., `f(v, v)` is allowed)
- ✅ Multiple viewers can coexist
- ✅ Works on `resident`, `entity`, `Shared<T>`, `ThreadSharedRead<T>`, and downgrade from `hijacking`/`locking`

**Returns:** `Viewed<T>` token

### `hijacking` — Scoped Exclusive Access (Single-threaded)

**Syntax:** `hijacking <object> as <handle> { ... }`

```razorforge
hijacking logger as h {
    h.log("Event")
    h.log_count += 1
} # Exclusive access released automatically
```

**Properties:**

- ✅ Exclusive write access (single-threaded)
- ❌ Cannot be copied (e.g., `f(h, h)` is an error - violates uniqueness)
- ❌ No other access allowed while hijacked
- ✅ Works on `resident`, `entity`, and `Shared<T>`

**Returns:** `Hijacked<T>` token

### `locking` — Scoped Exclusive Access (Multi-threaded)

**Syntax:** `locking <thread_shared> as <handle> { ... }`

```razorforge
let shared = logger.thread_share!()

locking shared as l {
    l.log("Event")
    l.log_count += 1
} # Lock released automatically
```

**Properties:**

- ✅ Exclusive write access (multi-threaded with lock)
- ❌ Cannot be copied (e.g., `f(l, l)` is an error - violates uniqueness)
- ❌ No other access allowed while locked
- ✅ **Only works on `ThreadShared<T>` and `ThreadSharedRead<T>`** (not regular entities/residents)
- ✅ Automatically acquires lock (mutex or write lock) on entry, releases on scope exit

**Returns:** `Locked<T>` token (holds mutex guard or write lock guard)

### Scoped Access Rules

1. **Scoped statements** — Use `viewing`/`hijacking`/`locking` syntax, NOT method calls
2. **Uniqueness** — `Hijacked<T>` and `Locked<T>` cannot be copied (pass same token twice is error)
3. **Copyable** — `Viewed<T>` CAN be copied (pass same token multiple times is safe)
4. **Whole object access** — Must access entire object, not individual fields
5. **Downgrade allowed** — Can create `viewing` from within `hijacking` or `locking`
6. **No promotion** — Cannot convert scoped tokens to `Shared`/`ThreadShared`
7. **No double lock** — `Hijacked<T>` and `Locked<T>` handles cannot be re-locked/re-hijacked

**[Complete scoped access rules →](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Memory-Access-Rules)**

### Scoped vs Token-Based Access

RazorForge provides **two distinct access mechanisms**:

**Scoped Access** (`viewing`/`hijacking`/`locking`) - Temporary, scope-bound:

- ✅ Works with `resident`, `entity`, and thread-safe wrappers
- ✅ Automatic lifetime management (scope-bound)
- ✅ No promotion to long-lived references
- ✅ Compile-time enforced access rules
- ✅ Returns: `Viewed<T>`, `Hijacked<T>`, or `Locked<T>` tokens

**Token-Based Access** (`share!`, `watch!`, `thread_share!`, `thread_watch!`, `thread_shared_read!`, `thread_watched_read!`) - Long-lived wrappers:

- ✅ Works with both `resident` and `entity`
- ✅ Creates wrapped tokens (`Shared<T>`, `Watched<T>`, `ThreadShared<T>`, `ThreadWatched<T>`, `ThreadSharedRead<T>`, `ThreadWatchedRead<T>`)
- ✅ Can be stored, passed around, returned
- ✅ Invalidates source on creation

**The Three Scoped Tokens:**

- `Viewed<T>` — Read-only access (from `viewing`)
- `Hijacked<T>` — Mutable single-threaded access (from `hijacking`)
- `Locked<T>` — Mutable multi-threaded access with mutex (from `locking`)

**Important:** Scoped tokens (`Viewed<T>`, `Hijacked<T>`, `Locked<T>`) are **scoped-only**—they cannot be created via
functions and cannot escape their scope.

**When to use which:**

- Use **scoped** (`viewing`/`hijacking`/`locking`) for temporary access that doesn't need to escape the scope
- Use **tokens** (`share!`, `watch!`, etc.) for long-lived references that need to be stored/returned

### Example: All Three Scoped Access Patterns

```razorforge
entity Counter {
    value: s32
}

# Single-threaded access
let counter = Counter(value: 0)

viewing counter as v {
    show(v.value)  # Read-only
}

hijacking counter as h {
    h.value += 1  # Mutable, single-threaded

    # Can downgrade to read-only
    viewing h as v {
        show(v.value)
    }
}

# Multi-threaded access (exclusive)
let shared = counter.thread_share!()

locking shared as l {
    l.value += 10  # Mutable, multi-threaded (holds mutex)

    # Can downgrade to read-only
    viewing l as v {
        show(v.value)
    }
}  # Mutex automatically released

# Multi-threaded access (read-optimized) - Library
let read_shared = counter.thread_shared_read!()

viewing read_shared as v {
    show(v.value)  # Concurrent reads (holds read lock)
}

locking read_shared as l {
    l.value += 10  # Exclusive write (holds write lock)
}  # Write lock automatically released
```

**The pattern:**

- `Viewed<T>` — Read (single-threaded, or read lock for ThreadSharedRead, or no lock for ThreadShared viewing from locking downgrade)
- `Hijacked<T>` — Write (single-threaded)
- `Locked<T>` — Write (multi-threaded, holds mutex for ThreadShared or write lock for ThreadSharedRead)

---

## Access Token Types

RazorForge provides **two categories** of access tokens:

### Scoped Tokens (Temporary, Cannot Escape Scope)

These are created by scoped statements and cannot be stored or returned:

- 👁️ **`Viewed<T>`** — Read-only access (from `viewing`)
- ✋ **`Hijacked<T>`** — Mutable single-threaded access (from `hijacking`)
- 🔒 **`Locked<T>`** — Mutable multi-threaded access with mutex (from `locking`)

**Properties:**

- ✅ Automatic lifetime management
- ✅ Cannot escape scope
- ✅ Cannot be stored in fields
- ✅ Compile-time enforced

### Long-Lived Tokens (Can Be Stored/Returned)

These are created by token methods and invalidate the source:

**Group 2—Reference Counting (Single-threaded)**

- 🟢 **`Shared<T>`** (from `share!`) — Shared ownership with interior mutability (RC+RefCell)
- 🟤 **`Watched<T>`** (from `watch!`) — Weak observer (doesn't prevent destruction)

**Group 3—Thread-Safe Reference Counting (Exclusive Access)**

- 🔵 **`ThreadShared<T>`** (from `thread_share!`) — Thread-safe shared ownership (Arc+Mutex)
- 🟣 **`ThreadWatched<T>`** (from `thread_watch!`) — Thread-safe weak observer

**Group 4—Thread-Safe Reference Counting (Read-Optimized)** *(Library)*

- 🟦 **`ThreadSharedRead<T>`** (from `thread_shared_read!`) — Thread-safe read-optimized (Arc+RwLock)
- 🟪 **`ThreadWatchedRead<T>`** (from `thread_watched_read!`) — Thread-safe weak observer (read-optimized)

**Critical Rule**: Once you choose a group (2, 3, or 4), you cannot mix with other groups. Pick your color scheme and
commit!

**Key Differences:**

| Aspect           | Scoped Tokens                              | Long-Lived Tokens                                         |
|------------------|--------------------------------------------|-----------------------------------------------------------|
| **Creation**     | `viewing`/`hijacking`/`locking` statements | `share!`/`watch!`/`thread_share!`/`thread_watch!`/`thread_shared_read!`/`thread_watched_read!` methods |
| **Lifetime**     | Scope-bound only                           | Can be stored/returned                                    |
| **Invalidation** | No (temporary borrow)                      | Yes (source becomes deadref)                              |
| **Use Case**     | Temporary access                           | Persistent references                                     |

## The Invalidation Principle

**Every token creation invalidates the source:**

```razorforge
let obj = get_node()        # obj links to node

# ANY of these invalidates obj:
let s = obj.share!()               # obj becomes deadref
let ts = obj.thread_share!()       # obj becomes deadref
let trs = obj.thread_shared_read!() # obj becomes deadref

# obj.value = 42                   # ERROR: obj is invalidated!
```

This prevents bypassing the memory safety system—you can't have both direct access and wrapped access simultaneously.

## Container Semantics

### Containers Own Their Contents By Default

**Containers move values in and out:**

```razorforge
# Default: containers OWN their contents
let list: List<Node> = List()
let node = Node(42)
list.push(node)          # node moved into list, becomes deadref
# node.value = 10        # ERROR: node is dead

let retrieved = list.pop()  # Moves back out, you own it again
retrieved.value = 10        # OK: now valid
```

### No Lifetime Issues

Since moved entities become deadrefs, there are no lifetime problems:

- Original reference is invalidated
- Container fully owns the entity
- Can only retrieve by moving out (pop, remove, etc.)

### Explicit Sharing When Needed

```razorforge
# For shared access, use Shared<T> explicitly
let list: List<Shared<Node>> = List()
let node = Node(42)
let shared = node.share!()  # node invalidated
list.push(shared)           # Shared reference added
# Can still access through list
```

### Dict (Not Map) Key Semantics

Dict keys must be Hashable:

```razorforge
# Option 1: Copyable keys (primitives, records)
let dict: Dict<s32, Node> = Dict()
dict.insert(42, node)  # Key copied, value moved

# Option 2: Shared keys for entities
let dict: Dict<Shared<Text<letter>>, Node> = Dict()
let key: Text<letter> = "hello"
dict.insert(key.share!(), node)  # Key shared, value moved
```

### Nested Container Types

```razorforge
# Owned list in dict
Dict<s32, List<Node>>  # Dict owns Lists, Lists own Nodes

# Shared structures  
Dict<Shared<Text>, Shared<List<Shared<Node>>>>  # Everything shared

# Mixed ownership
Dict<s32, Shared<List<Node>>>  # Dict owns shared lists that own nodes
```

## Core Operations

```razorforge
# Creating floating entities
public recipe __create__() -> Node {
    return Node(42)  # entity exists, floating, no links
}

# Establishing first link  
let mine = Node()  # 'mine' points to the floating entity

# Creating tokens (each invalidates source)
let exclusive = mine.hijack!()  # mine invalidated, exclusive points through Hijacked wrapper
let shared = mine.share!()      # mine invalidated, shared points through RC wrapper
let thread = mine.thread_share!()   # mine invalidated, thread points through Arc wrapper

# Taking back ownership (when safe)
let stolen = shared.steal!()    # shared invalidated, direct link restored (if RC=1)

# Container operations
let list: List<Node> = List()
list.push(node)                 # node moved in, becomes deadref
let out = list.pop()            # moved back out
```

## Wrapper Types

**All entity instances must be wrapped**—no naked entities allowed (except when owned)!

```razorforge
# Owned (no wrapper needed)
Node  # Direct ownership when caught or in containers

# Group 0 - Read-Only Access (Copyable)
Viewed<T>       # Read-only copyable access token

# Group 1 - Exclusive Borrowing
Hijacked<T>     # Exclusive write access (unique, non-copyable)

# Group 2 - Single-threaded Reference Counting
Shared<T>       # RC+RefCell wrapped link
Watched<T>      # Weak reference link

# Group 3 - Multi-threaded Reference Counting
ThreadShared<T>  # Arc+Mutex wrapped link
ThreadWatched<T> # Thread-safe weak link

# Unsafe token (danger! only)
Snatched<T>      # Forcibly taken, ignoring all rules
```

## The Floating entity Rule

**Recipes can only return floating (unwrapped) entities or shared tokens**, never exclusive tokens:

```razorforge
# ✅ ALLOWED - Returns floating entity
public recipe __create__() -> Node {
    return Node(42)  # entity floats out, waiting for a link
}

# ✅ ALLOWED - Returns shared tokens (Group 2/3)
public recipe __create__() -> Shared<Node> {
    return Node(42).share!()  # Regular recipes CAN return shared tokens
}

public recipe __create__() -> ThreadShared<Node> {
    return Node(42).thread_share!()  # Also fine
}

# ❌ FORBIDDEN - Regular recipes cannot return exclusive tokens
recipe get_exclusive() -> Hijacked<Node> {
    let node = Node()
    return node.hijack!()  # COMPILER ERROR: Only usurping recipes can return Hijacked!
}
```

## The Exception: Usurping Recipes

ONLY for exclusive tokens (Hijacked), we need special handling:

```razorforge
# Exclusive tokens require usurping keyword
usurping recipe transform(h: Hijacked<Node>) -> Hijacked<Node> {
    h.value *= 2
    return h  # Transfers exclusive ownership
}

usurping recipe pick_best(h1: Hijacked<Node>, h2: Hijacked<Node>) -> Hijacked<Node> {
    return if h1.value > h2.value then h1 else h2
}
```

### Why Only Hijacked Is Special

**Hijacked (Group 1)**: Represents EXCLUSIVE ownership

- Only ONE can exist
- Must be explicitly transferred
- Requires usurping to make transfer visible

**All Other Tokens (Group 2/3)**: Represent SHARED access

- Multiple can exist (RC/Arc)
- Can be created freely
- Regular functions can return them

## Automatic Operations

### Linking Is Implicit

```razorforge
let data = create_data()  # Automatically establishes link to floating return
```

### Auto-Token Creation for Arguments

```razorforge
# Recipes declare what token type they need
recipe modify(doc: Hijacked<Document>) { }
recipe share_work(doc: Shared<Document>) { }

# Callers just pass the entity - automatic token creation!
let doc = Document()
modify(doc)       # Automatic hijack!() + invalidate doc
share_work(doc)   # Automatic share!() + invalidate doc
```

### Auto-Reveal for Access

The compiler automatically dereferences wrapper types:

```razorforge
let shared = data.share!()  # data invalidated
shared.field = 42            # Compiler handles RC access

let thread = data.thread_share!()  # data invalidated
thread.field = 100             # Compiler handles mutex lock/unlock
```

## Detailed Token Behaviors

**Note:** `Viewed<T>` and `Hijacked<T>` are created through scoped statements only (
see [Scoped Access](#scoped-access-viewing-and-hijacking)). Below are the behaviors of the 4 long-lived token types.

### 🟢 share!—Single-Thread Shared Ownership

```razorforge
let data = Node()
let shared1 = data.share!()     # data invalidated, RC = 1
let shared2 = shared1           # RC = 2, both point to same entity

# Interior mutability (like Rc<RefCell<T>>)
shared1.value = 42              # Through RC wrapper
shared2.value = 100             # Both can modify

# Create weak references
let weak = shared1.watch!()     # shared1 still valid (can watch shared)
```

### 🟤 watch!—Single-Thread Weak Observer

```razorforge
let data = Node()
let shared = data.share!()      # data invalidated
let watched = shared.watch!()   # shared still valid

# Must check if alive
if watched.try_share!() is Shared<Node> s {
    s.value = 42                
} else {
    # Reference is dead
}
```

### 🔵 thread_share!—Thread-Safe Shared Ownership

```razorforge
let data = Node()
let thread1 = data.thread_share!()  # data invalidated, Arc = 1
let thread2 = thread1                # Arc = 2

# Thread-safe mutation (automatic locking)
thread1.value = 42                 # Lock, modify, unlock
thread2.value = 100                # Lock, modify, unlock

# Send across threads (lambdas are pure, no captures)
recipe increment(n: ThreadShared<Node>) {
    n.value += 10
}
spawn_thread_func!(increment, thread2)
```

### 🟣 thread_watch!—Thread-Safe Weak Observer

```razorforge
let data = Node()
let thread = data.thread_share!()       # data invalidated
let watched = thread.thread_watch!()    # thread still valid

if watched.try_thread_share!() is ThreadShared<Node> s {
    s.value = 42
}
```

### steal!—Reclaim Direct Link

```razorforge
let data = Node()
let shared = data.share!()      # data invalidated
# ... use shared ...
# When RC = 1 (you're alone)
let mine_again = shared.steal!() # shared invalidated, direct link restored!

let hij = mine_again.hijack!()
let mine_again2 = hij.steal!() # possible always for hijack and refer.
```

### release!—Release the RC.

```razorforge
let shared = data.share!()  # RC = 1
let s2 = shared             # RC = 2
process(s2)
s2.release!()               # s2 invalidated, RC = 1
let owned = shared.steal!() # Works now!
```

In debug mode, you can get info about the reference count variable info.

```razorforge
# Debug build tracks all shared references
let shared = data.share!()  # Tracked: "shared" at line 10
let s2 = shared             # Tracked: "s2" at line 11  
let s3 = shared             # Tracked: "s3" at line 12

process(s2)
s2.release!()               # Removed from tracking

# At scope end or steal attempt:
let owned = shared.steal!() # Debug: WARNING: Unreleased references!
# "s3" created at line 12
# RC=2, cannot steal (need RC=1)
```

## danger! Zone—Breaking All Rules

In `danger!` blocks, you can violate all safety rules:

### snatch!—Force Ownership (Unsafe)

```razorforge
danger! {
    let data = Node()
    let shared = data.share!()      # data invalidated, RC = 1
    let shared2 = shared            # RC = 2
    
    # Forcibly take ownership, ignoring RC
    let snatched: Snatched<Node> = shared.snatch!()
    
    # WARNING: shared and shared2 are now dangling!
    # Any access to them will cause undefined behavior
}
```

### Working with Snatched Types

```razorforge
recipe process_snatched(node: Snatched<Node>) {
    danger! {
        # Must be in danger! to access snatched data
        node.value = 42
    
        # Can convert to owned if you take responsibility
        let owned = node.reveal!()  # "I promise this is safe"
    }
}

danger! {
    let snatched = shared.snatch!()
    process_snatched(snatched)  # Can pass to recipes
}

# Real use case: emergency resource cleanup
recipe emergency_shutdown(resources: Hijacked<List<Shared<Resource>>>) {
    danger! {
        for shared_res in resources {
            # Don't care about other references, must clean up NOW
            let snatched = shared_res.snatch!()
            
            # Force cleanup even if others are using it
            cleanup_resource(snatched)
        }
    }
}

recipe cleanup_resource(res: Snatched<Resource>) {
    danger! {
        res.file_handle.close!()
        res.network_socket.shutdown!()
        res.memory.free!()
        
        # Take ownership for final disposal
        let owned = res.own!()
        # owned drops here
    }
}
```

### Mix Incompatible Groups

```razorforge
danger! {
    let data = Node()
    let shared = data.share!()      # data invalidated, Group 2
    let hijacked = shared.hijack!() # Normally ERROR, allowed in danger!
    # Living dangerously with mixed access!
}
```

### Snatched<T>

`Snatched<T>` is a tainted wrapper that marks forcibly taken ownership:

- Created only through `snatch!()` in danger! blocks
- Indicates unsafe provenance
- Can be passed to recipes (satisfies wrapper requirement)
- Must be handled with extreme care

#### Why Snatched<T> Is Important

- Type safety even in unsafe code—Can't accidentally mix snatched with normal types
- Clear contamination—Snatched data is visibly tainted
- Recipe arguments—Can pass snatched data to recipes
- Audit trail—Can grep for Snatched< to find all violent operations

#### Warning

⚠️ `snatch!()` is a last resort operation!
Using `snatch!()` indicates either:

- An emergency (system shutdown, crash recovery)
- A design flaw (should restructure to avoid)

If you're snatching regularly, reconsider your architecture.

## Memory Operation Matrix

| From ↓ To →          | move        | steal! | share! 🟢     | watch! 🟤     | thread_share! 🔵 | thread_watch! 🟣 | snatch! 💀 |
|----------------------|-------------|--------|---------------|---------------|------------------|------------------|------------|
| **Owned**            | ✅ Container | ✅      | ✅             | ❌             | ✅                | ❌                | ✅ danger!  |
| **Shared 🟢**        | ❌           | ✅*     | ✅ Inc RC      | ✅ Create weak | ❌ Wrong group    | ❌                | ✅ danger!  |
| **Watched 🟤**       | ❌           | ❌      | ✅ Via try_    | ✅ Multiple    | ❌ Wrong group    | ❌                | ✅ danger!  |
| **ThreadShared 🔵**  | ❌           | ✅*     | ❌ Wrong group | ❌             | ✅ Inc Arc        | ✅ Create weak    | ✅ danger!  |
| **ThreadWatched 🟣** | ❌           | ❌      | ❌ Wrong group | ❌             | ✅ Via try_       | ✅ Multiple       | ✅ danger!  |
| **Snatched 💀**      | ❌           | ❌      | ❌             | ❌             | ❌                | ❌                | ❌ Already  |

*Only when RC/Arc = 1

**Note on Scoped Tokens:** `Viewed<T>` and `Hijacked<T>` are scope-bound only (created via `viewing`/`hijacking`
statements). They cannot be created via functions and thus don't appear in this matrix. They exist only within their
scoped block and cannot be converted to other token types.

**Note**: All transitions (except creating multiple Shared/Watched references) invalidate the source.

## Common Patterns

### Building Shared Data Structures

```razorforge
entity Node {
    value: s32,
    next: Shared<Node>?,
    prev: Watched<Node>?  # Weak to prevent cycles
}

recipe link_two_nodes(n1: Shared<Node>, n2: Shared<Node>) {
    n1.next = n2
    n2.prev = n1.watch!()  # Create weak back-reference
}
```

### Working with Containers

```razorforge
# Owned container - moves values
recipe process_list() -> List<Node> {
    let list: List<Node> = List()

    let n1 = Node(1)
    list.push(n1)  # n1 moved in, becomes deadref

    let n2 = Node(2)
    list.push(n2)  # n2 moved in, becomes deadref

    return list  # Return whole list
}

# Shared container - for multiple access
recipe shared_cache() -> Dict<Shared<Text<letter>>, Shared<Document>> {
    let cache = Dict()

    let key: Text<letter> = "report"
    let doc = Document()

    cache.insert(key.share!(), doc.share!())  # Both shared
    # key and doc are now deadref, access through cache

    return cache
}
```

## Inline Equivalency

Non-usurping recipes preserve tokens through inline equivalency:

```razorforge
recipe process(h: Hijacked<Node>) {
    h.value = 42
}

let h = node.hijack!()
process(h)  # h still valid - not consumed
use(h)  # Can still use h

# This is equivalent to inlining:
let h = node.hijack!()
{ h.value = 42 }  # Inlined body
use(h)  # Of course h is still valid!
```

Only usurping recipes transfer ownership.

## Container Element Access

Elements in containers cannot be individually accessed with scoped statements:

```razorforge
let list: List<Node> = [Node(1), Node(2), Node(3)]

# ERROR: Can't view/hijack element in place
# viewing list[0] as v { ... }
# hijacking list[0] as h { ... }

# Option 1: Remove from container first
let elem = list.pop()
hijacking elem as h {
    h.value = 42
}

# Option 2: Access the entire container
hijacking list as h {
    h[0].value = 42  # Modify through container
}

viewing list as v {
    show(v[0].value)  # Read through container
}
```

## No Partial Access

Entities and residents maintain validity as a whole—you cannot view/hijack individual fields:

```razorforge
entity Person {
    var first_name: Text
    var last_name: Text
}

let p = Person("John", "Doe")

# ERROR: Cannot access individual fields
# viewing p.first_name as v { ... }
# hijacking p.first_name as h { ... }

# Correct: Access whole entity
viewing p as v {
    show(v.first_name)  # Read through whole entity
}

hijacking p as h {
    h.first_name = "Jane"  # Modify through whole entity
}
```

This maintains entity invariants established by constructors.

### Thread-Safe Structures

```razorforge
entity ThreadSafeNode {
    value: s32,
    next: ThreadShared<ThreadSafeNode>?,
    prev: ThreadWatched<ThreadSafeNode>?
}

recipe build_concurrent_list() -> ThreadShared<ThreadSafeNode> {
    let node = ThreadSafeNode(1, none, none)
    let thread = node.thread_share!()   # node invalidated

    # Pass to thread with explicit parameter (lambdas are pure)
    recipe increment(n: ThreadShared<ThreadSafeNode>) {
        n.value += 10
    }
    spawn_thread_func!(increment, thread)

    return thread
}
```

### Processing Collections with LINQ-style Operations

```razorforge
# Pure lambdas (no captures allowed)
recipe process_data(items: Hijacked<List<s32>>) -> List<s32> {
    items
        .where(x => x > 0)           # Keep positive numbers
        .select(x => x * x)          # Square them
        .order_by_desc(x => x)       # Sort descending
        .take(10)                    # Take top 10
        .to_list()                   # Materialize result
}
```

## Philosophy: Why This Works

### No Lifetime Annotations Needed

By forbidding reference returns from recipes, we eliminate the entire category of lifetime problems:

- Can't return reference to local variable ✓
- Can't create dangling references ✓
- Can't have complex lifetime relationships ✓

### Containers as Owners

Containers are just another form of ownership:

- Moving into container invalidates source (deadref)
- No lifetime issues because the original is dead
- Must explicitly use `Shared<T>` for shared access

### Theatrical Memory Management

Every operation is dramatic and visible:

- **steal!**—Taking back what's yours
- **hijack!**—Forceful exclusive control
- **snatch!**—Violent taking (danger only)
- **share!**—Giving everyone RC keys
- **watch!**—Observing from a distance

### Clear Mental Model

1. entities float until linked
2. Choose your token type (invalidates the source)
3. Containers own by default (move semantics)
4. Everything dies at the scope end

### The Invalidation Principle

Every memory operation (except creating multiple readers/watchers) invalidates its source. This ensures:

- No bypassing wrapper protections
- No mixed access patterns
- Clear ownership at all times
- No accidental aliasing

## Comparison with Other Languages

| Feature                  | RazorForge             | Rust               | C++                   | Swift                 | Go                 |
|--------------------------|------------------------|--------------------|-----------------------|-----------------------|--------------------|
| **Ownership Transfer**   | `steal!()` explicit    | Move (implicit)    | Move (often implicit) | Value/Reference types | GC (no ownership)  |
| **Source Invalidation**  | Always explicit        | Sometimes implicit | Never                 | Never                 | N/A                |
| **Container Semantics**  | Move by default        | Move by default    | Copy/Move varies      | Copy/Reference        | GC                 |
| **Container Types**      | Owned or Shared<T>     | Any type           | Any type              | Any type              | Any type           |
| **Dict vs Map**          | Dict                   | HashMap            | map/unordered_map     | Dictionary            | map                |
| **Mutable Borrow**       | `hijack!()` 🔴         | `&mut T`           | `T&` or `T*`          | `inout`               | Everything mutable |
| **Immutable Borrow**     | `view!()` 🟡           | `&T`               | `const T&`            | `let` binding         | N/A                |
| **Reference Counting**   | `share!()` 🟢          | `Rc<RefCell<T>>`   | `shared_ptr`          | `entity` (ARC)        | GC                 |
| **Thread-Safe RC**       | `thread_share!()` 🔵   | `Arc<Mutex<T>>`    | `shared_ptr` + mutex  | Actors                | Channels           |
| **Weak References**      | `watch!()` 🟤          | `Weak<T>`          | `weak_ptr`            | `weak`                | N/A                |
| **Lifetime Annotations** | ❌ Not needed!          | ✅ Required         | ❌ None                | ❌ None                | ❌ None             |
| **Memory Safety**        | Compile-time + runtime | Compile-time       | Manual                | Runtime (ARC)         | GC                 |
| **Unsafe Escape**        | `danger!` blocks       | `unsafe` blocks    | Everything            | `unsafe`              | `unsafe`           |

## Innovation Summary

RazorForge introduces several novel concepts:

1. **Floating entities**—Functions return unlinked entities that must be caught
2. **Invalidation Principle**—Every token creation invalidates the source (except copyable Viewed)
3. **Container Ownership**—Containers own by default, move semantics
4. **No Mixed Types**—Containers can't mix owned and shared
5. **Colored Token System**—Seven explicit access types in four exclusive groups:
    - 🟡 Group 0: `Viewed<T>` (read-only, copyable)
    - 🔴 Group 1: `Hijacked<T>` (exclusive, unique)
    - 🟢🟤 Group 2: `Shared<T>`, `Watched<T>` (RC)
    - 🔵🟣 Group 3: `ThreadShared<T>`, `ThreadWatched<T>` (Arc)
6. **Scoped Access Statements**—`viewing` and `hijacking` for temporary access
7. **Theatrical Operations**—Memory operations as dramatic actions (steal!, hijack!, snatch!)
8. **No Lifetime Annotations**—Prevented by design, not checked
9. **Explicit Crashability**—`!` suffix warns of panic potential

This creates a memory model that is:

- **Teachable**—Visual metaphors everyone understands
- **Safe**—Compile-time guarantees with runtime checks where needed
- **Explicit**—Every dangerous operation is visible
- **Complete**—Covers single-thread, multi-thread, and unsafe scenarios

The model proves you can have memory safety without lifetime annotations by simply preventing the operations that would
require them, while making all memory operations explicit and invalidating sources to prevent aliasing bugs.

## Cake Simplifications

Cake handles memory tokens automatically:

**RazorForge (explicit)**:

```razorforge
let data = Node()
let shared = data.share!()      // Manual RC
let thread = data.thread_share!() // Manual Arc + Mutex
```

**Cake (automatic)**:

```cake
let data = Node()                # Just works (RC)
shared let data = Node()         # Thread-safe (Arc + Mutex)
```

For full Cake concurrency details,
see [Cake Concurrency Model](https://github.com/dj-lumiere/razorforge-lang/wiki/Cake-Concurrency-Model).
