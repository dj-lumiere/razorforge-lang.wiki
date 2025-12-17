# Entities in Suflae

## Overview

An `entity` in Suflae is a **reference type with automatic shared semantics**, designed for representing complex objects
with unique identity that persist over time and can be shared across your application.

## The "Why" of Entities

Use an `entity` when you need to model:

- Complex objects with unique identity (e.g., `User`, `Document`, `NetworkConnection`)
- Objects that need to be shared and mutated across different parts of your code
- Objects with dynamic size (containing `List`, `Dict`, or other collections)
- Stateful objects that persist over time

## The Steel Beam Analogy

Think of an `entity` as a **steel beam** in a building:

- It's a unique, structural component with a specific identity
- Different parts of the building can connect to the same beam
- If the beam is painted (mutated), everyone sees the change
- The beam persists as long as it's structurally necessary

## Core Semantics

### Reference Semantics (Shared by Default)

When you assign an entity, you automatically create a **shared reference** to the original object:

```suflae
entity User:
    var name: Text

let u1 = User("Alice")

# This automatically creates a new shared reference.
# u1 and u2 now both point to the exact same User object.
let u2 = u1

# Mutating the object through one reference is visible to all others.
u2.name = "Alice Smith"

show(u1.name)  # Output: "Alice Smith"
```

### Automatic Memory Management

Entities are managed by Suflae's **Reference Counting (RC) / Atomic Reference Counting (ARC)** and **incremental garbage
collector**:

- Memory is automatically allocated when you create an entity
- Memory is automatically freed when no references remain
- Circular references are detected and cleaned up by the GC
- You never need to manually free memory

### Equality in Entities

Entities support both value equality and reference equality:

```suflae
entity Document:
    var title: Text

let doc1 = Document("Title")
let doc2 = Document("Title")
let doc3 = doc1  # Shared reference

# Value equality - compares by content
show(doc1 == doc2)  # Output: true (same content)
show(doc1 == doc3)  # Output: true (same content)

# Reference equality - checks if same instance
show(doc1 === doc2)  # Output: false (different objects)
show(doc1 === doc3)  # Output: true (same object)
```

## Basic Entity Declaration

```suflae
entity User:
    # Entity body here
    pass
```

## Field Mutability

Entity fields **MUST** declare `var` or `let` for mutability:

- **`var`** - Mutable field (can be modified after construction)
- **`let`** - Immutable field (set once at construction, cannot be modified)

```suflae
entity Document:
    let id: Integer          # Immutable - set once at construction
    var title: Text          # Mutable - can be changed
    var version: Integer     # Mutable

let doc = Document(id: 1, title: "Draft", version: 1)

# ✅ Allowed - modifying var fields
doc.title = "Final Version"
doc.version = 2

# ❌ Compile Error - cannot modify let field
doc.id = 2  # ERROR: Cannot mutate immutable field 'id'
```

### Example with Multiple Fields

```suflae
entity User:
    let user_id: Integer     # Immutable
    var name: Text           # Mutable
    var email: Text          # Mutable

let user = User(user_id: 42, name: "Alice", email: "alice@example.com")

# ✅ Modify mutable fields
user.name = "Alice Smith"
user.email = "alice.smith@example.com"

# ❌ ERROR: Cannot modify immutable field
# user.user_id = 100  # Compile error
```

## Thread Safety

### Single-Threaded by Default

Entities are **not thread-safe by default** for performance:

```suflae
entity Counter:
    var value: Integer = 0

public routine Counter.increment():
    me.value += 1  # Fast, but not thread-safe
```

### Opt-In Thread Safety

Use the `shared` keyword to make entities thread-safe:

```suflae
entity ThreadSafeCounter:
    var value: Integer = 0

public routine ThreadSafeCounter.increment():
    me.value += 1  # Automatically thread-safe with Arc + Mutex

shared let thread_safe_counter = ThreadSafeCounter()
thread_safe_counter.increment()
```

## Compiler-Generated Methods (Overridable)

All entities automatically get these methods with default implementations. You can override any of them:

| Method Signature                         | Type     | Default Behavior                                  | When to Override                    |
|------------------------------------------|----------|---------------------------------------------------|-------------------------------------|
| `EntityType.to_text() -> Text`           | Instance | Type name with public/internal/family fields only | Custom display format               |
| `EntityType.to_debug() -> Text`          | Instance | All fields including private, with ID             | Deep inspection format              |
| `EntityType.memory_size() -> MemorySize` | Instance | Shallow size (struct only, not heap data)         | Deep memory accounting              |
| `EntityType.hash() -> Integer`           | Instance | Hash based on unique `id()` (identity hash)       | Custom hash strategy                |
| `EntityType.id() -> Integer`             | Instance | Unique object identity (memory address-based)     | Never override                      |
| `EntityType.copy() -> EntityType`        | Instance | Deep copy of all fields                           | Custom copy logic                   |
| `EntityType.__eq__(you: Me) -> bool`     | Operator | Field-by-field value comparison                   | Custom equality logic               |
| `EntityType.__ne__(you: Me) -> bool`     | Operator | `!(me == you)`                                    | Never override (Compiler Generated) |
| `===`, `!==`                             | Operator | Reference equality/inequality check               | Special compiler operator           |
| `is`, `isnot`                            | Operator | Type check                                        | Built-in, cannot override           |

**Important Notes:**

- **Entities ARE hashable** in Suflae (hash based on identity, not value)
- Entities can be used as `Dict` keys or in `Set` collections (by identity)
- Use `===` and `!==` for reference equality (same object instance)
- Use `==` and `!=` for value equality (same content)
- `hash()` is based on `id()`, making entities usable in collections

### Default Implementations

```suflae
entity Document:
    let id: Integer
    var title: Text
    var content: Text
    private var internal_state: Integer

# Compiler generates (you can override any of these):

# 1. to_text() - User-facing display (public/internal/family fields only)
routine Document.to_text() -> Text:
    return f"Document(id: {me.id}, title: {me.title})"
    # Note: internal_state is private, not shown

# 2. to_debug() - Debug display (ALL fields including private)
routine Document.to_debug() -> Text:
    return f"Document@{me.id()}(id: {me.id}, title: {me.title}, content: {me.content}, internal_state: {me.internal_state})"

# 3. memory_size() - Shallow size (struct only, not heap allocations)
routine Document.memory_size() -> MemorySize:
    return MemorySize(32)  # Size of Document struct itself (not Text heap data)

# 4. hash() - Identity hash (based on unique id)
routine Document.hash() -> Integer:
    return me.id()  # Hash by identity, not value

# 5. id() - Unique identity (NEVER override this)
routine Document.id() -> Integer:
    return internal_object_id(me)  # Based on memory address

# 6. copy() - Deep copy
routine Document.copy() -> Document:
    return Document(
        id: me.id,
        title: me.title.copy(),
        content: me.content.copy(),
        internal_state: me.internal_state
    )

# 7. __eq__() - Value equality (field comparison)
routine Document.__eq__(you: Document) -> bool:
    return me.id == you.id and
           me.title == you.title and
           me.content == you.content and
           me.internal_state == you.internal_state

# 8. __ne__() - Not equal
routine Document.__ne__(you: Document) -> bool:
    return !(me == you)

# Note: ===, !==, is, isnot are special compiler operators and cannot be overridden
```

### Overriding Methods

Override when the default behavior isn't suitable:

```suflae
entity User:
    let user_id: Integer
    var name: Text
    var email: Text
    private var password_hash: Text

# Override to_text() for security (hide sensitive data)
routine User.to_text() -> Text:
    return f"User(id: {me.user_id}, name: {me.name})"
    # Don't show email or password_hash

# Override to_debug() to show more context
routine User.to_debug() -> Text:
    return f"User@{me.id()}(user_id: {me.user_id}, name: {me.name}, email: {me.email}, has_password: {me.password_hash.length() > 0})"
    # Show whether password exists, but not the hash itself

# Override memory_size() for deep accounting
entity DocumentTree:
    var root: Document
    var children: List<Document>

routine DocumentTree.memory_size() -> MemorySize:
    var total = MemorySize(16)  # Struct overhead
    total += me.root.memory_size()
    for child in me.children:
        total += child.memory_size()
    return total

# Override __eq__() for custom equality (e.g., by ID only)
entity Product:
    let product_id: Integer
    var name: Text
    var price: Decimal

routine Product.__eq__(you: Product) -> bool:
    # Consider products equal if they have the same ID
    # (ignore name/price changes)
    return me.product_id == you.product_id

# Override hash() for custom hash strategy (e.g., by product_id field)
routine Product.hash() -> Integer:
    # Hash by product_id instead of object identity
    return me.product_id.hash()

# Override copy() for custom copy logic
entity Connection:
    var socket: SocketHandle
    var buffer: List<Integer>

routine Connection.copy() -> Connection:
    # Don't copy the socket - create a new one
    return Connection(
        socket: create_new_socket(),
        buffer: me.buffer.copy()
    )
```

## Key Rules

1. **Reference semantics**—Always shared on assignment
2. **Dynamic size**—Can contain collections and other entities
3. **Heap-allocated**—Lives in dynamic memory space
4. **Automatic memory management**—RC and GC handles lifecycle
5. **Single-threaded by default**—Use `shared` for thread safety

## Example: Complete Entity

```suflae
entity ShoppingCart:
    private var items: List<Item> = []
    private var total: Decimal = 0.0
    public var customer: Text

public routine ShoppingCart.add_item(item: Item):
    me.items.append(item)
    me.total += item.price

public routine ShoppingCart.get_total() -> Decimal:
    return me.total

public routine ShoppingCart.checkout():
    # Process checkout
    me.items.clear()
    me.total = 0.0

# Usage
let cart = ShoppingCart(customer: "Alice")
cart.add_item(Item("Book", 29.99))

# Sharing the cart
let shared_cart = cart  # Automatic shared reference
shared_cart.add_item(Item("Pen", 2.99))

show(cart.get_total())  # Output: 32.98 (both references see the same cart)
```

## Contrast with Records

| Aspect        | `entity`                      | `record`                |
|---------------|-------------------------------|-------------------------|
| **Semantics** | Reference (Shared)            | Value (Copied)          |
| **Size**      | Dynamic                       | Fixed                   |
| **Memory**    | Heap (dynamic space)          | Stack (temporary space) |
| **Use case**  | Complex objects with identity | Simple values           |
| **Analogy**   | Steel Beam                    | Brick                   |

```suflae
entity UserEntity:
    var name: Text

record UserRecord:
    var name: Text

let e1 = UserEntity("Alice")
let e2 = e1  # Shared reference
e2.name = "Bob"
show(e1.name)  # Output: "Bob"

let r1 = UserRecord("Alice")
let r2 = r1  # Copy
r2.name = "Bob"
show(r1.name)  # Output: "Alice"
```

## Inheritance and Extension

### Entities are Open by Default

Entities can be inherited (subclassed) without any special modifier. Use `sealed` keyword to prevent inheritance.

```suflae
# Base entity - can be inherited
entity Animal:
    var name: Text

routine Animal.speak():
    show("...")

# Derived entity
entity Dog from Animal:
    var breed: Text

override routine Dog.speak():
    show("Woof!")

# Sealed entity - cannot be inherited
sealed entity FinalClass:
    value: Integer

# ❌ CE: Cannot inherit from sealed entity
# entity Derived from FinalClass:
#     pass

let dog = Dog(name: "Buddy", breed: "Labrador")
dog.speak()  # Output: "Woof!"
```

### Routines are Final by Default

Routines (methods) cannot be overridden unless marked with `open` keyword in the parent. Use `override` keyword to
explicitly override.

```suflae
entity Vehicle:
    pass

open routine Vehicle.start():
    show("Starting vehicle")

routine Vehicle.stop():  # Final - cannot be overridden
    show("Stopping vehicle")

entity Car from Vehicle:
    pass

override routine Car.start():
    show("Starting car engine")

# ❌ CE: Cannot override final routine
# override routine Car.stop():
#     pass
```

### Inheritance Keywords

| Keyword    | Target  | Effect                                        |
|------------|---------|-----------------------------------------------|
| `sealed`   | Entity  | Prevents inheritance (makes entity final)     |
| `open`     | Routine | Allows routine to be overridden in subclasses |
| `override` | Routine | Explicitly marks routine as overriding parent |

### Summary

| Aspect             | Default  | Modifier                                |
|--------------------|----------|-----------------------------------------|
| Entity inheritance | Open     | `sealed` to prevent                     |
| Routine override   | Final    | `open` to allow, `override` to override |
| Extension methods  | Anywhere | Can extend any type from any file       |

## See Also

- [Access Modifiers](Access-Modifiers.md)—Detailed guide on access control
- [Suflae Data Types](Suflae-Data-Types.md)—Overview of the three-type system
- [Suflae Memory Model](Suflae-Memory-Model.md)—Details on ARC and garbage collection
- [Suflae Concurrency Model](Suflae-Concurrency-Model.md)—Thread safety with `shared` keyword
