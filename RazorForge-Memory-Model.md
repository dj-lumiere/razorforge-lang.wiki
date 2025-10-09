# RazorForge Memory Model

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

## The 5 Access Tokens

Once you link to an entity, you can transform it into different access patterns. **Each transformation invalidates the
source link:**

### Group 1—Exclusive Borrowing (Single-threaded, requires usurping)

- 🔴 **`hijack!`**—Exclusive write access

### Group 2—Reference Counting (Single-threaded)

- 🟢 **`share!`**—Shared ownership with interior mutability (RC+RefCell)
- 🟤 **`watch!`**—Weak observer (doesn't prevent destruction)

### Group 3—Thread-Safe Reference Counting

- 🔵 **`thread_share!`**—Thread-safe shared ownership (Arc+Mutex)
- 🟣 **`thread_watch!`**—Thread-safe weak observer

**Critical Rule**: Once you choose a group, you cannot mix with other groups. Pick your color scheme and commit!

## The Invalidation Principle

**Every token creation invalidates the source:**

```razorforge
let obj = get_node()        # obj links to node

# ANY of these invalidates obj:
let h = obj.hijack!()       # obj becomes deadref
let s = obj.share!()        # obj becomes deadref
let ss = obj.thread_share!()  # obj becomes deadref

# obj.value = 42            # ERROR: obj is invalidated!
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
let dict: Dict<Shared<Text>, Node> = Dict()
let key = "hello"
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

# Group 1 - Exclusive Borrowing
Hijacked<T>    # Exclusive rewritable access via hijacked link

# Group 2 - Single-threaded Reference Counting
Shared<T>      # RC+RefCell wrapped link
Watched<T>     # Weak reference link

# Group 3 - Multi-threaded Reference Counting  
ThreadShared<T>  # Arc+Mutex wrapped link
ThreadWatched<T> # Thread-safe weak link

# Unsafe token (danger! only)
Snatched<T>     # Forcibly taken, ignoring all rules
```

## The Floating entity Rule

**Recipes can only return floating (unwrapped) entities or shared tokens**, never exclusive tokens:

```razorforge
# ✅ ALLOWED - Returns floating entity
public recipe __create___node() -> Node {
    return Node(42)  # entity floats out, waiting for a link
}

# ✅ ALLOWED - Returns shared tokens (Group 2/3)
public recipe create_shared() -> Shared<Node> {
    return Node(42).share!()  # Regular recipes CAN return shared tokens
}

public recipe create_thread_shared() -> ThreadShared<Node> {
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

### 🔴 hijack!—Exclusive Rewritable Access

```razorforge
let data = List<s32>()
let exclusive = data.hijack!()  # data invalidated, exclusive has wrapped link
exclusive.push(42)              # Can modify through exclusive access

# data.push(1)                  # ERROR: data is dead
# let s = exclusive.share!()    # ERROR: Can't share while hijacked
```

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
recipe increment(n: threadShared<Node>) {
    n.value += 10
}
spawn_thread_func!(increment, thread2)
```

### 🟣 thread_watch!—Thread-Safe Weak Observer

```razorforge
let data = Node()
let thread = data.thread_share!()       # data invalidated
let watched = thread.thread_watch!()    # thread still valid

if watched.try_thread_share!() is threadShared<Node> s {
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

| From ↓ To →          | move        | steal! | hijack! 🔴    | share! 🟢     | watch! 🟤     | thread_share! 🔵 | thread_watch! 🟣 | snatch! 💀 |
|----------------------|-------------|--------|---------------|---------------|---------------|------------------|------------------|------------|
| **Owned**            | ✅ Container | ✅      | ✅             | ✅             | ❌             | ✅                | ❌                | ✅ danger!  |
| **Hijacked 🔴**      | ❌           | ✅      | ❌             | ❌ Wrong group | ❌             | ❌ Wrong group    | ❌                | ✅ danger!  |
| **Shared 🟢**        | ❌           | ✅*     | ❌ Wrong group | ✅ Inc RC      | ✅ Create weak | ❌ Wrong group    | ❌                | ✅ danger!  |
| **Watched 🟤**       | ❌           | ❌      | ❌ Wrong group | ✅ Via try_    | ✅ Multiple    | ❌ Wrong group    | ❌                | ✅ danger!  |
| **ThreadShared 🔵**  | ❌           | ✅*     | ❌ Wrong group | ❌ Wrong group | ❌             | ✅ Inc Arc        | ✅ Create weak    | ✅ danger!  |
| **ThreadWatched 🟣** | ❌           | ❌      | ❌ Wrong group | ❌ Wrong group | ❌             | ✅ Via try_       | ✅ Multiple       | ✅ danger!  |
| **Snatched 💀**      | ❌           | ❌      | ❌             | ❌             | ❌             | ❌                | ❌                | ❌ Already  |

*Only when RC/Arc = 1

**Note**: All transitions (except creating multiple refers or watches) invalidate the source.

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
recipe shared_cache() -> Dict<Shared<Text>, Shared<Document>> {
    let cache = Dict()
    
    let key = Text("report")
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

Elements in containers cannot be individually hijacked:

```razorforge
let list: List<Node> = [Node(1), Node(2), Node(3)]
# let h = list[0].hijack!()  # ERROR: Can't hijack element in place

# Must remove from container first:
let elem = list.pop()
let h = elem.hijack!()  # OK: Now owned

# Or hijack the entire container:
let h_list = list.hijack!()
h_list[0].value = 42  # Modify through container
```

## No Partial Hijacking

entities maintain validity as a whole—you cannot hijack individual fields:

```razorforge
entity Person {
    first_name: Text
    last_name: Text
}

let p = Person!("John", "Doe")
# let h_first = p.first_name.hijack!()  # ERROR: Would break entity validity

let h = p.hijack!()  # Hijack whole person
h.first_name = "Jane"  # Modify through whole entity
```

This maintains entity invariants established by constructors.

### Thread-Safe Structures

```razorforge
entity ThreadSafeNode {
    value: s32,
    next: threadShared<ThreadSafeNode>?,
    prev: threadWatched<ThreadSafeNode>?
}

recipe build_concurrent_list() -> threadShared<ThreadSafeNode> {
    let node = ThreadSafeNode(1, none, none)
    let thread = node.thread_share!()   # node invalidated
    
    # Pass to thread with explicit parameter (lambdas are pure)
    recipe increment(n: threadShared<ThreadSafeNode>) {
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
| **Immutable Borrow**     | `hijack!()` 🔴         | `&T`               | `const T&`            | `let` binding         | N/A                |
| **Reference Counting**   | `share!()` 🟢          | `Rc<RefCell<T>>`   | `shared_ptr`          | `entity` (ARC)        | GC                 |
| **Thread-Safe RC**       | `thread_share!()` 🔵   | `Arc<Mutex<T>>`    | `shared_ptr` + mutex  | Actors                | Channels           |
| **Weak References**      | `watch!()` 🟤          | `Weak<T>`          | `weak_ptr`            | `weak`                | N/A                |
| **Lifetime Annotations** | ❌ Not needed!          | ✅ Required         | ❌ None                | ❌ None                | ❌ None             |
| **Memory Safety**        | Compile-time + runtime | Compile-time       | Manual                | Runtime (ARC)         | GC                 |
| **Unsafe Escape**        | `danger!` blocks       | `unsafe` blocks    | Everything            | `unsafe`              | `unsafe`           |

## Innovation Summary

RazorForge introduces several novel concepts:

1. **Floating entities**—Functions return unlinked entities that must be caught
2. **Invalidation Principle**—Every token creation invalidates the source
3. **Container Ownership**—Containers own by default, move semantics
4. **No Mixed Types**—Containers can't mix owned and shared
5. **Colored Token System**—Six explicit access types in three exclusive groups
6. **Theatrical Operations**—Memory operations as dramatic actions (steal!, hijack!, snatch!)
7. **No Lifetime Annotations**—Prevented by design, not checked
8. **Explicit Crashability**—`!` suffix warns of panic potential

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
