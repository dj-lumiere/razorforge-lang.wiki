# Generics and Type Requirements

## Type Parameters

Both Suflae and RazorForge support generic types with type parameters:

```razorforge
record Container<T> {
    value: T
}

routine process<T>(item: T) -> T {
    return item
}
```

```suflae
entity Container<T>:
    value: T

routine process<T>(item: T) -> T:
    return item
```

## Type Requirements

Type constraints are specified using the `@type_requirement` attribute:

### Inheritance Constraints (from)

Require type to inherit from a parent entity:

```razorforge
@type_requirement(T => T from Animal)
record Zoo<T> {
    animals: List<T>
}

# Usage
let dog_zoo = Zoo<Dog>()      # OK: Dog from Animal
let car_zoo = Zoo<Car>()      # ERROR: Car not from Animal
```

### Feature Constraints (follows)

Require type to implement features/traits:

```razorforge
@type_requirement(T => T follows Comparable)
routine sort<T>(list: List<T>) {
    # Can use Comparable methods on T
}

# Multiple features
@type_requirement(T => T follows Hashable, Comparable, Serializable)
record IndexedSet<T> {
    items: Dict<s32, T>
}
```

### Exact Type Constraints (is)

Require type to be a specific type:

```razorforge
@type_requirement(T => T is s32)
record IntegerContainer<T> {
    value: T  # Must be s32
}
```

### Combined Constraints

Multiple requirements can be combined:

```razorforge
@type_requirement(T => T from Widget, T => T follows Drawable, Clickable)
record InteractiveWidget<T> {
    component: T
}
```

## Variance

### Covariance

Collections are covariant—a collection of a subtype can be used where a collection of the supertype is expected:

```razorforge
entity Animal { }
entity Dog from Animal { }

let dogs: List<Dog> = List<Dog>()
let animals: List<Animal> = dogs  # OK: covariant

# Check with 'from' operator
if dogs from List<Animal> {
    # This is true
}
```

### Type Checking

Use the `from` operator to check type relationships at runtime:

```razorforge
routine feed_animals(animals: List<Animal>) {
    if animals from List<Dog> {
        # Special handling for dogs
    }
}
```

## Associated Types

Generic types can have dependent/associated types:

```razorforge
@type_requirement(T => T follows Container)
record Processor<T> {
    # T.Element is an associated type from Container
    routine process(container: T) -> T.Element {
        return container.first()
    }
}
```

## Generic Methods

Methods can have their own type parameters:

```razorforge
record DataStore {
    @type_requirement(T => T follows Serializable)
    routine save<T>(item: T) {
        # Serialize and save
    }
    
    @type_requirement(T => T from BaseModel)
    routine load<T>() -> T? {
        # Load and deserialize
    }
}
```

## Type Inference

The compiler infers types where possible:

```razorforge
let list = List<s32>()  # Explicit
list.push(42)           # T inferred as s32

routine identity<T>(x: T) -> T {
    return x
}

let result = identity(5)  # T inferred as s32
```

## Suflae Specifics

In Suflae, the syntax is similar but follows Suflae conventions:

```suflae
@type_requirement(T => T from SuflaeObject, T => T follows Comparable)
entity SortedContainer<T>:
    items: List<T>
    
    routine add(item: T):
        items.push(item)
        items.sort()  # Can use because T follows Comparable
```

## Common Generic Types

### Collections

- `List<T>`—Dynamic array
- `Dict<K, V>`—Hash map with key type K, value type V
- `Set<T>`—Unique values

### Result Types

- `Maybe<T>`—May contain value of type T
- `Result<T>`—Success with T or error with E

### Smart Pointers

- `Retained<T>`—Single-threaded reference counted pointer
- `Shared<T, Policy>`—Multi-threaded reference counted pointer
- `Tracked<T>`—Weak reference

## Examples

### Generic Stack Implementation

```razorforge
entity Stack<T> {
    items: List<T>
    
    routine push(item: T) {
        items.push(item)
    }
    
    routine pop!() -> T {
        if items.is_empty() {
            return NoSuchElementError()
        }
        return items.pop()
    }
}

# Usage
let int_stack = Stack<s32>()
int_stack.push(42)
let value = int_stack.try_pop()  # s32?
```

### Constrained Generic Function

```razorforge
@type_requirement(T => T follows Numeric)
routine sum<T>(values: List<T>) -> T {
    var total = T.zero()  # Numeric provides zero()
    for value in values {
        total += value  # Numeric provides += operator
    }
    return total
}

# Usage
let numbers = List<f64>([1.5, 2.5, 3.5])
let total = sum(numbers)  # 7.5
```
