# Range and Indexing in RazorForge

## Overview

RazorForge provides Range for iteration and BackIndex for end-relative indexing. These are distinct concepts with
clear boundaries.

| Type          | Purpose                | Example                       |
|---------------|------------------------|-------------------------------|
| `Range`       | Iteration only         | `for i in 0 to 10`            |
| `BackIndex`   | Index from end         | `list[^1]`                    |
| `IndexNumber` | Protocol for any index | `list.slice(from: 2, to: ^1)` |

---

## Range (Iteration Only)

`Range` is a **non-generic** record using `S64` for all fields. It represents a sequence of integers for iteration.

```razorforge
record Range {
    start: S64
    end: S64
    step: S64
}
```

### Syntax

```razorforge
# Basic range (exclusive end)
for i in 0 to 10 {
    show(i)  # 0, 1, 2, 3, 4, 5, 6, 7, 8, 9
}

# With step
for i in 0 to 20 by 2 {
    show(i)  # 0, 2, 4, 6, 8, 10, 12, 14, 16, 18
}

# Reverse iteration
for i in 10 downto 0 {
    show(i)  # 10, 9, 8, 7, 6, 5, 4, 3, 2, 1
}

# Reverse with step
for i in 100 downto 0 by 10 {
    show(i)  # 100, 90, 80, 70, 60, 50, 40, 30, 20, 10
}
```

### Range Keywords

| Keyword  | Direction  | Inclusive/Exclusive            |
|----------|------------|--------------------------------|
| `to`     | Ascending  | Start inclusive, end exclusive |
| `downto` | Descending | Start inclusive, end exclusive |
| `by`     | N/A        | Step modifier                  |

### Why Non-Generic?

Range uses `S64` because:

1. **Simplicity** - No `Range<S32>` vs `Range<S64>` confusion
2. **Common case** - Loop indices are almost always integers
3. **Float ranges are dangerous** - `0.0 to 1.0 by 0.1` has precision issues
4. **Covers all cases** - S64 handles any practical iteration count

For float sequences, use explicit generators:

```razorforge
routine float_range(start: F64, end: F64, step: F64) -> Sequence<F64> {
    var x = start
    while x < end {
        generate x
        x += step
    }
}

for x in float_range(0.0, 1.0, 0.1) {
    show(x)
}
```

### Range as Sequence

Range follows `Sequence<S64>`:

```razorforge
# Range supports Seqtools operations
let evens = (0 to 100)
    .where(x => x % 2 == 0)
    .take(10)
    .List()

# Contains check
if 50 in 0 to 100 {
    show("In range")
}
```

---

## BackIndex (Index From End)

`BackIndex` represents an offset from the end of a collection. Created with the `^` operator.

```razorforge
record BackIndex {
    offset: UAddr   # 1 = last, 2 = second-to-last, etc.
}
```

### Syntax

```razorforge
let list = [10, 20, 30, 40, 50]

# Single element access
list[^1]   # 50 (last element)
list[^2]   # 40 (second-to-last)
list[^5]   # 10 (fifth-from-end = first)

# Works with __getitem__ and __setitem__
list[^1] = 99   # Set last element
```

### BackIndex Rules

| Allowed | Context                                                 |
|---------|---------------------------------------------------------|
| Yes     | `__getitem__!` / `__setitem__!` (single element access) |
| Yes     | `.slice()` method (start/end positions)                 |
| No      | Range (`to` / `downto`)                                 |
| No      | Other contexts                                          |

```razorforge
# ✅ Allowed
list[^1]
list.slice(from: 0, to: ^1)

# ❌ Not allowed - Range doesn't accept BackIndex
# for i in 0 to ^1 { }  # CE: Range requires S64
```

---

## IndexNumber Protocol

`IndexNumber` is a protocol that abstracts over any valid index type. This allows methods like `.slice()` to accept
both regular indices and BackIndex without forcing users to cast to `UAddr`.

```razorforge
protocol IndexNumber {
    routine to_index(length: UAddr) -> UAddr
}
```

### Implementors

All integer types and BackIndex implement `IndexNumber`:

| Type                      | `to_index(length)`         |
|---------------------------|----------------------------|
| `S8`, `S16`, `S32`, `S64` | Direct conversion to UAddr |
| `U8`, `U16`, `U32`, `U64` | Direct conversion to UAddr |
| `SAddr`, `UAddr`          | Direct (no conversion)     |
| `BackIndex`               | `length - offset`          |

### Usage in Slice

```razorforge
# slice accepts any IndexNumber
routine Sequence<T>.slice(from: IndexNumber, to: IndexNumber) -> Sequence<T>

# All of these work:
list.slice(from: 2, to: 10)          # S64, S64
list.slice(from: 0, to: ^1)          # S64, BackIndex
list.slice(from: ^5, to: ^1)         # BackIndex, BackIndex
list.slice(from: start, to: end)     # Any integer variables
```

### Why IndexNumber?

Without `IndexNumber`, you'd have to write:

```razorforge
# ❌ Tedious - forcing UAddr everywhere
list.slice(from: UAddr(2), to: UAddr(10))
```

With `IndexNumber`:

```razorforge
# ✅ Just works with any integer
list.slice(from: 2, to: 10)
list.slice(from: n, to: ^1)
```

---

## Slicing (Method Only)

Slicing uses the `.slice()` method, not special syntax. This keeps Range for iteration and slicing separate.

```razorforge
let list = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]

# Slice returns Sequence<T> (lazy)
list.slice(from: 2, to: 7)           # elements at indices 2, 3, 4, 5, 6
list.slice(from: 0, to: ^1)          # all but last
list.slice(from: ^3, to: ^0)         # last 3 elements
list.slice(from: 5, to: list.count()) # from index 5 to end

# Materialize when needed
let sublist = list.slice(from: 2, to: 7).List()
```

### Convenience Methods

For common patterns, use dedicated methods:

```razorforge
list.take(5)          # first 5 elements
list.skip(3)          # skip first 3
list.tail(3)          # last 3 elements
list.init()           # all but last
list.drop_last(2)     # all but last 2
```

---

## Summary

| Concept      | Type          | Syntax                   | Purpose                         |
|--------------|---------------|--------------------------|---------------------------------|
| Iteration    | `Range`       | `0 to 10`, `10 downto 0` | Loop sequences                  |
| End-relative | `BackIndex`   | `^1`, `^2`               | Index from end                  |
| Any index    | `IndexNumber` | Protocol                 | Accept any integer or BackIndex |
| Slicing      | Method        | `.slice(from:, to:)`     | Extract subsequence             |

---

## See Also

- [RazorForge Seqtools](RazorForge-Seqtools.md) - Sequence operations including slice
- [RazorForge Control Flow](RazorForge-Control-Flow.md) - For loops with ranges
- [RazorForge Operators](RazorForge-Operators.md) - Range operators
- [Suflae Range Records](Suflae-Range-Records.md) - Suflae version
