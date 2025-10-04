# Record vs Entity

## Core Distinction

The fundamental difference between records and entities is about **value semantics** vs **reference semantics**.

## Records (Value Types)

### Definition

Records are **value types** that are always copied when assigned or passed to recipes.

```razorforge
record Point {
    x: f32,
    y: f32
}

# Usage
let p1 = Point(1.0, 2.0)
let p2 = p1              # p2 is a COPY of p1
p2.x = 5.0               # Only p2 changes, p1.x is still 1.0
```

```cake
record Point:
    x: Decimal
    y: Decimal

# Usage  
let p1 = Point(1.0, 2.0)
let p2 = p1              # p2 is a COPY of p1
p2.x = 5.0               # Only p2 changes, p1.x is still 1.0
```

### Characteristics

1. **Stack Allocation**: Usually allocated on the stack (or inline in containing types)
2. **Copy Semantics**: Assignment always creates a complete copy
3. **No Inheritance**: Cannot inherit from or be inherited by other types
4. **No Null**: Cannot be null (unless explicitly nullable with `?`)
5. **Performance**: Faster allocation, better cache locality
6. **Byte-by-Byte Copy**: Deep copy of all data (no shallow copies)
7. **Hashable**: Can be used in hash recipe.
8. **No Rewrites**: Cannot be rewritten.

### Memory Layout

```
Stack:
[Point p1: x=1.0, y=2.0]  # 8 bytes inline
[Point p2: x=5.0, y=2.0]  # Another 8 bytes (independent copy)
```

### Restrictions

In both languages:

- records can **only contain other value types**
- records **CANNOT HAVE MEMORY TOKEN TYPES**
- records have a size limit of **32KiB** to protect from stack overflowing.

```razorforge
record Valid {
    x: s32,
    y: f64,
    point: Point        # OK: Point is also a record
}

record Invalid {
    x: s32,
    # list: List<s32>  # ERROR: List is a entity!
    # int: Integer     # ERROR: Integer is also a entity!
}

record Invalid2 {
    x: s32,
    # y: Hijacked<List<s32> # ERROR: No token types on record
}
```

## Entities (Reference Types)

### Definition

Entities are **reference types** that are shared via references.

```razorforge
entity Document {
    title: Text,
    pages: s32
}

# RazorForge - explicit memory operations
let doc1 = Document("Title", 10)
let doc2 = doc1.share!()         # doc2 shares reference
doc2.pages = 20                  # Both see the change
```

```cake
entity Document:
    title: Text
    pages: Integer

# Cake - automatic sharing
let doc1 = Document("Title", 10)
let doc2 = doc1                  # doc2 shares reference automatically
doc2.pages = 20                  # Both see the change
```

### Characteristics

1. **Heap Allocation**: Always allocated on the heap
2. **Reference Semantics**: Assignment shares the reference
3. **Inheritance**: Can inherit and be inherited
4. **Nullable**: Can be null
5. **Identity**: Has object identity (can compare references) by id() method.
6. **Memory Operations**: Can use RazorForge memory operations (share!, hijack!, etc.)

### Memory Layout

```
Stack:                    Heap:
[doc1: ptr] ────────────> [Document: title="Title", pages=20]
[doc2: ptr] ────────────/
```

## Decision Guide

### Use Records When:

- Data is small (typically < 16~32 bytes)
- You want value semantics (independent copies)
- Data is read-only or rarely modified
- You need better performance (stack allocation)
- Examples: Point, Color, Vector3, Complex numbers

### Use Entities When:

- Data is large or complex
- You want shared references
- You need inheritance/polymorphism
- Object identity matters
- You need RazorForge memory operations
- Examples: Document, User, NetworkConnection, GameEntity

## Comparison Table

| Aspect             | Record              | Entity                       |
|--------------------|---------------------|------------------------------|
| **Storage**        | Stack/Inline        | Heap                         |
| **Assignment**     | Copies entire value | Copies reference             |
| **Equality**       | Value equality      | Reference equality (default) |
| **Inheritance**    | Not supported       | Supported                    |
| **Null**           | Cannot be null      | Can be null                  |
| **Memory ops**     | Not supported       | share!, hijack!, etc.        |
| **Performance**    | Faster allocation   | Slower allocation            |
| **Size guideline** | Small (<= 32 kiB)   | Any size                     |

## Language-Specific Notes

### RazorForge

- Records require explicit `copy!()` for assignment
- Entities require explicit memory operations (`share!`, `hijack!`, etc.)
- Both are explicit about their semantics

### Cake

- Records (called `value`) copy automatically
- Entities share automatically via RC and incremental GC
- Seamless but with clear semantics

## Common Pitfall: The 2D List Problem

This is why Python's list multiplication is dangerous:

```python
# Python - WRONG!
matrix = [[0] * 3] * 3
matrix[0][0] = 1
# All rows now show [1,0,0] because they share the same reference!
```

With proper record/entity distinction:

```cake
# Cake - CORRECT!
value Row:
    values: List<Integer, 3> = [0, 0, 0]

let matrix = List<Row>(3)  # 3 independent Row copies
matrix[0].values[0] = 1    # Only first row affected
```

## Implementation Detail

### RazorForge Memory Model

Only entities can participate in the memory model (`share!`, `hijack!`, etc.). This is why internal types like RCBlock
must
be entities:

```razorforge
# RefCountController must be a entity to use memory operations
entity RefCountController<T> {
    strong_count: sysuint,
    weak_count: sysuint,
    data: T
}
```

### Cake Memory Model

Value types are automatically copied, reference types are automatically RC'd with cycle detection via incremental GC.
