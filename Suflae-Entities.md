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

## Available Methods and Operators

| Method / Operator | Type            | Description                                                                                                                                        |
|-------------------|-----------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| `to_text()`       | Instance Method | Returns a string representation of the entity's state. Essential for showing objects.                                                              |
| `to_debug()`      | Instance Method | Returns a detailed debug string showing the entity's internal state and identity.                                                                  |
| `memory_size()`   | Instance Method | Returns the current size of the entity in bytes. Can be dynamic since entities can contain collections.                                            |
| `id()`            | Instance Method | Returns the entity's unique identity. Essential since entities have unique identities.                                                             |
| `hash()`          | Instance Method | (Optional) Returns a hash value based on the entity's stable `id()`. <br/>Allows entities to be used in `Set` or as `Dict` keys by identity. <br/> |
| `copy()`          | Instance Method | Creates a deep copy of the entity, providing an independent duplicate. Essential for when you need a separate object with the same content.        |
| `==`, `!=`        | Operator        | Value equality: compares entities by their content. More intuitive default for equality checks.                                                    |
| `===`, `!==`      | Operator        | Reference equality: checks if two variables point to the exact same object instance. Essential for explicit identity checks.                       |
| `is`, `isnot`     | Operator        | Type check: verifies if a value is of a specific entity type.                                                                                      |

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
