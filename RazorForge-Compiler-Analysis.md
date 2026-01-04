# RazorForge Compiler Analysis

## Overview

This document explains how the RazorForge compiler performs **automatic inference** to determine method behavior,
enabling safe and ergonomic memory access without manual annotations.

**Two key inference systems:**

1. **Method Mutation Inference** - Determines which methods mutate `me`
2. **Migratable Modification Inference** - Determines which methods can relocate container buffers

Both systems work automatically at compile time, requiring **no manual annotations** from the programmer.

**Related documentation:**

- [RazorForge Memory Model](RazorForge-Memory-Model) - Core memory management and token types
- [RazorForge Containers And Iterators](RazorForge-Containers-And-Iterators) - Container semantics and iteration

---

## Table of Contents

- [Method Mutation Inference](#method-mutation-inference)
    - [The Problem: API Duplication and Unclear Mutation](#the-problem-api-duplication-and-unclear-mutation)
    - [The Solution: Automatic Mutation Inference](#the-solution-automatic-mutation-inference)
    - [How It Works](#how-it-works)
    - [Usage with Tokens](#usage-with-tokens)
    - [Container Access with Inferred Mutation](#container-access-with-inferred-mutation)
    - [No Const Correctness Problem](#no-const-correctness-problem)
    - [Benefits](#benefits)
    - [Implementation Details](#implementation-details)
    - [Summary](#summary)
- [Migratable Modification Inference](#migratable-modification-inference)
    - [The Rule](#the-rule)
    - [Automatic Migratable Inference](#automatic-migratable-inference)
    - [The Base Case: Heap Buffer Relocation](#the-base-case-heap-buffer-relocation)
    - [Inference Process](#inference-process)
    - [Enforcement](#enforcement)
    - [Why This Design](#why-this-design)
- [Comparison: Mutation vs Migratable Inference](#comparison-mutation-vs-migratable-inference)

---

## Method Mutation Inference

### The Problem: API Duplication and Unclear Mutation

Without compile-time knowledge of which methods mutate `me`, the language would face two problems:

**Problem 1: API Duplication**

```razorforge
# ❌ WITHOUT INFERENCE - Need separate methods for viewed/hijacked
entity List<T> {
    private var buffer: pointer
    private var count: UAddr
}

routine List<T>.get(index: UAddr) -> Viewed<T> {
    # Read-only version for Viewed<List<T>>
    return me.buffer[index].view()
}

routine List<T>.get_mut(index: UAddr) -> Hijacked<T> {
    # Mutable version for Hijacked<List<T>>
    return me.buffer[index].hijack()
}
```

**Problem 2: Unclear Self-Modifying Behavior**

```razorforge
# Without annotations, unclear which methods mutate
routine Counter.increment() { ... }  # Does this mutate me?
routine Counter.get_value() { ... }  # What about this?
```

### The Solution: Automatic Mutation Inference

RazorForge's compiler **automatically infers** which methods mutate `me` by analyzing:

1. **Direct field writes** - `me.field = value` marks method as mutating
2. **Call graph analysis** - Calling a mutating method marks caller as mutating
3. **Transitive propagation** - Mutation flows through the entire call chain

**No manual annotations needed** - the compiler determines this automatically at compile time.

### How It Works

```razorforge
entity Counter {
    private var value: S32
}

# Compiler infers: NOT mutating (only reads me.value)
routine Counter.get_value() -> S32 {
    return me.value
}

# Compiler infers: mutating (writes to me.value)
routine Counter.increment() {
    me.value += 1
}

# Compiler infers: mutating (calls increment which mutates)
routine Counter.add(amount: S32) {
    for i in 0 to amount - 1 {
        me.increment()  # Calls mutating method
    }
}
```

### Usage with Tokens

Once the compiler knows which methods mutate, tokens work seamlessly:

```razorforge
let counter = Counter(value: 0)

# ✅ Read-only token can call non-mutating methods
viewing counter as v {
    show(v.get_value())  # OK - get_value() doesn't mutate
}

# ❌ Read-only token cannot call mutating methods
viewing counter as v {
    v.increment()  # Compile error: increment() mutates, but v is Viewed<Counter>
}

# ✅ Mutable token can call any method
hijacking counter as h {
    show(h.get_value())  # OK - non-mutating
    h.increment()        # OK - mutating
    h.add(amount: 5)     # OK - mutating
}
```

### Container Access with Inferred Mutation

The real power shows with container element access:

```razorforge
entity List<T> {
    private var buffer: pointer
    private var count: UAddr
}

# Single method adapts to caller's token type
routine List<T>.get!(index: UAddr) -> T {
    if index >= me.count {
        throw IndexOutOfBounds()
    }
    # Compiler infers: NOT mutating (only reads)
    return me.buffer[index]
}

# Usage automatically adapts
let list: List<Counter> = build_list()

# Viewed<List<Counter>> → returns Viewed<Counter>
let view_elem = list.view().get!(index: 0)  # view_elem is Viewed<Counter>
show(view_elem.get_value())  # ✅ Can call non-mutating methods

# Hijacked<List<Counter>> → returns Hijacked<Counter>
let hijack_elem = list.hijack().get!(index: 0)  # hijack_elem is Hijacked<Counter>
hijack_elem.increment()  # ✅ Can call mutating methods
```

### No Const Correctness Problem

Unlike C++ const correctness, RazorForge's mutation inference is **not viral**:

```razorforge
# ❌ C++ style would require const annotations everywhere
# routine Counter.get_value() const -> S32 { ... }
# routine show(const Counter& c) { ... }
# routine process(const List<Counter>& list) { ... }
# # Const annotations spread through entire call chain!

# ✅ RazorForge - no annotations needed
routine Counter.get_value() -> S32 {
    return me.value  # Compiler infers: not mutating
}

routine show_counter(c: Viewed<Counter>) {
    show(c.get_value())  # Just works - compiler knows get_value() is safe
}

routine process(list: Viewed<List<Counter>>) {
    for i in 0 to list.count - 1 {
        show_counter(list.get!(index: i))  # Automatic token propagation
    }
}
```

### Benefits

**1. Single API** - No need for separate `get`/`get_mut` methods.
**2. Clear semantics** - Compiler enforces which methods work with which tokens.
**3. No viral annotations** - Methods don't need `mutates` or `const` keywords.
**4. Compile-time safe** - Errors caught at call site, not runtime.
**5. Performance** - Analysis is ~5-10% compile time, comparable to type inference.
**6. Natural code** - Write methods normally, compiler figures out mutation.

### Implementation Details

The compiler performs **three-phase analysis**:

**Phase 1: Direct Analysis**

```
For each method:
    If writes to any field of me → mark as mutating
    If calls .hijack() on me fields → mark as mutating
```

**Phase 2: Call Graph Propagation**

```
Build call graph
For each method that calls a mutating method:
    Mark as mutating
Repeat until fixpoint (no changes)
```

**Phase 3: Token Checking**

```
At each method call on a token:
    If token is Viewed<T> or Inspected<T>:
        If method mutates → compile error
    If token is Hijacked<T> or Seized<T>:
        Allow any method
```

### Summary

Mutation inference eliminates the const correctness problem while maintaining compile-time safety:

- ✅ **No API duplication** - single method adapts to token type
- ✅ **Clear mutation semantics** - compiler knows which methods mutate
- ✅ **No viral annotations** - no need to mark methods as const/mutating
- ✅ **Automatic token propagation** - return types adapt based on receiver
- ✅ **Compile-time safe** - mutation violations caught at compile time
- ✅ **Performance** - ~5-10% compile time overhead (acceptable cost)

---

## Migratable Modification Inference

### The Rule

Migratable operations are operations that can **relocate container buffers**. They are **banned during iteration** for
all tokens (Viewed, Hijacked, Inspected, Seized) to prevent iterator invalidation. Outside iteration, exclusive tokens (
Hijacked/Seized) can perform migratable operations.

### Automatic Migratable Inference

The compiler automatically infers which methods can trigger buffer relocation by analyzing whether they modify
internal heap buffers in ways that can cause reallocation. **No manual annotations needed.**

### The Base Case: Heap Buffer Relocation

**Base case:** A method is migratable if it can relocate the internal heap buffer (by changing pointer, size, or
capacity in ways that trigger reallocation), rather than just writing data within the existing allocation.

```razorforge
entity List<T> {
    # Internal heap buffer managed by compiler (not user-visible)
    private var count: UAddr
}

# Compiler infers: MIGRATABLE (can relocate buffer)
routine List<T>.add_last(value: T) {
    # Potentially resizes buffer, changes count
    # Can trigger buffer relocation → migratable
}

# Compiler infers: MIGRATABLE (can relocate buffer)
routine List<T>.remove_last!() -> T {
    # Removes element, changes count, potentially shrinks buffer
    # Can trigger buffer relocation → migratable
}

# Compiler infers: MIGRATABLE (can relocate buffer)
routine List<T>.remove(index: UAddr) -> T {
    # Removes element, shifts data, potentially reallocates
    # Can trigger buffer relocation → migratable
}

# Compiler infers: NON-MIGRATABLE (only reads data)
routine List<T>.__getitem__(index: UAddr) -> T {
    # Called via list[index] - reads element only
    danger! {
        return me.buffer.read_as<T>(offset: index)
    }
    # Only reads from existing allocation → non-migratable
}

# Compiler infers: NON-MIGRATABLE (only writes data in-place)
routine List<T>.__setitem__(index: UAddr, value: T) {
    # Called via list[index] = value - mutates element in-place
    danger! {
        me.buffer.write_as<T>(offset: index, value: value)
    }
    # Only writes to existing allocation → non-migratable
}
```

### Inference Process

The compiler performs migratable analysis similar to mutation inference:

1. **Direct analysis** - Does the method modify internal heap buffers in ways that can trigger relocation?
2. **Call graph analysis** - Does the method call migratable methods on `me`?
3. **Transitive propagation** - Migratable property flows through the call chain

**Important:** Conditional branches don't matter - if *any* code path can trigger buffer relocation, the entire
method is migratable. This ensures safety across all possible execution paths.

```razorforge
routine List<T>.maybe_push(value: T, condition: Bool) {
    if condition {
        me.add_last(value)  # Migratable operation in conditional branch
    }
    # Entire method is migratable - banned during iteration
}
```

### Enforcement

```razorforge
# ✅ ALLOWED - Exclusive tokens can call migratable methods OUTSIDE iteration
hijacking list as h {
    h.add_last(new_item)   # ✅ OK - not iterating, exclusive access
    h.remove_last!()            # ✅ OK - not iterating, exclusive access
    h.remove(0)        # ✅ OK - not iterating, exclusive access

    # ❌ BANNED - Migratable methods during iteration
    for item in h {
        item.mutate()     # ✅ OK - element mutation
        h[0] = new_value  # ✅ OK - write operation
        # h.add_last(x)       # ❌ BANNED - migratable op during iteration (would invalidate iterator)
    }

    h.add_last(another)    # ✅ OK again - iteration finished
}

# ❌ BANNED - Read-only tokens never allow migratable operations
viewing list as v {
    # v.add_last(x)  # ❌ Compile error - read-only token
    show(v[0])  # ✅ OK - read-only access
}

# ✅ ALLOWED - Owned containers always allow migratable operations
list.add_last(new_item)
list.remove_last!()
list.remove(0)

# ✅ ALLOWED - Consuming iteration (RWM permission)
var kept: List<Node> = List()
for item in steal list {
    if condition(item) {
        kept.add_last(item)  # Keep this one
    }
    # Otherwise item is dropped
}
```

### Why This Design

1. **Buffer relocation safety** - Migratable operations can relocate the buffer to a new memory address. During
   iteration, this would invalidate the iterator's pointer.
2. **Automatic inference** - Like mutation inference, migratable detection is automatic. No manual annotations needed.
3. **Permission model clarity** - The R/RW/RWM model maps naturally:
    - **R** = Read-only (Viewed/Inspected)
    - **RW** = Read + Write in-place (Hijacked/Seized during iteration)
    - **RWM** = Read + Write + Migratable (Hijacked/Seized outside iteration, or owned containers)
4. **Iterator invalidation prevention** - Banning migratable ops during iteration prevents classic "iterator
   invalidation" bugs.
5. **Consistency** - Same rules for single-threaded (Hijacked) and multi-threaded (Seized).
6. **Direct field access works** - Inside entity methods, direct field access doesn't create tokens:
   ```razorforge
   entity MyEntity {
       var items: List<T>
   }

   routine MyEntity.add_item(item: T) {
       me.items.add_last(item)  # ✅ Direct field access, not a token, always RWM
   }
   ```

---

## Comparison: Mutation vs Migratable Inference

| Aspect               | Mutation Inference                      | Migratable Inference                                    |
|----------------------|-----------------------------------------|---------------------------------------------------------|
| **What it detects**  | Methods that write to fields            | Methods that can relocate buffers                       |
| **Base case**        | Field writes (`me.field = value`)       | Heap buffer relocations                                 |
| **Allowed on**       | Hijacked/Seized tokens (mutable)        | Owned containers, or exclusive tokens outside iteration |
| **Forbidden on**     | Viewed/Inspected tokens (read-only)     | All tokens during iteration, read-only tokens always    |
| **Purpose**          | Prevent mutation through read-only refs | Prevent iterator invalidation via buffer relocation     |
| **Call propagation** | Yes - transitive through call graph     | Yes - transitive through call graph                     |
| **Inference method** | Three-phase analysis                    | Three-phase analysis                                    |
| **Annotations**      | None required                           | None required                                           |
| **Performance cost** | ~5-10% compile time                     | ~5-10% compile time                                     |
| **Multi-threading**  | Applies to Inspected/Seized tokens      | Applies to Inspected/Seized tokens                      |

**Key insight:** Both systems use the same inference algorithm (direct analysis → call graph → propagation), but detect
different kinds of operations. Mutation inference is about *what can mutate data*, while migratable inference is about
*what can relocate buffers*.

---

---

## Error Handling Code Generation

### Overview

The RazorForge compiler automatically generates safe error handling variants from user-written `!` functions. **Users
write the crashable version, compiler generates the safe variants.**

**Key principle:** Users NEVER manually write `-> Result<T>` or `-> Lookup<T>` return types. Instead:

1. User writes a `!` function with `throw` and/or `absent`
2. Compiler analyzes the function body
3. Compiler automatically generates appropriate safe variants

**Related documentation:**

- [RazorForge Error Handling](RazorForge-Error-Handling) - User-facing error handling syntax and usage

### Generation Rules

The compiler determines which variants to generate based on the presence of `throw` and `absent` keywords:

| `throw` | `absent` | Generated Variants                                             | User Wrote            |
|---------|----------|----------------------------------------------------------------|-----------------------|
| no      | no       | **Compile Error** - `!` functions must use `throw` or `absent` | `routine foo!() -> T` |
| no      | yes      | `try_foo()` → `T?`                                             | `routine foo!() -> T` |
| yes     | no       | `try_foo()` → `T?`, `check_foo()` → `Result<T>`                | `routine foo!() -> T` |
| yes     | yes      | `try_foo()` → `T?`, `lookup_foo()` → `Lookup<T>`               | `routine foo!() -> T` |

### Case 1: Only `absent` - Generates `try_` variant

```razorforge
# User writes:
routine get_item!(id: U64) -> Item {
    unless storage.has(id) {
        absent  # Only absent, no throw
    }
    return storage.get(id)
}

# Compiler generates:
# routine try_get_item(id: U64) -> Item? {
#     unless storage.has(id) {
#         return none
#     }
#     return storage.get(id)
# }
```

**Generated behavior:**

- `try_get_item()` returns `Item?` (Maybe)
- `absent` becomes `return none`
- User's `get_item!()` crashes with `AbsentValueError` if absent is hit

### Case 2: Only `throw` - Generates `try_` and `check_` variants

```razorforge
# User writes:
routine divide!(a: S32, b: S32) -> S32 {
    if b == 0 {
        throw DivisionError(message: "Division by zero")
    }
    return a // b
}

# Compiler generates:
# routine try_divide(a: S32, b: S32) -> S32? {
#     if b == 0 {
#         return none  # Errors become none
#     }
#     return a // b
# }
#
# routine check_divide(a: S32, b: S32) -> Result<S32> {
#     if b == 0 {
#         return DivisionError(message: "Division by zero")
#     }
#     return a // b
# }
```

**Generated behavior:**

- `try_divide()` returns `S32?` - errors become `none`
- `check_divide()` returns `Result<S32>` - preserves error information
- User's `divide!()` crashes immediately on error

### Case 3: Both `throw` AND `absent` - Generates `try_` and `lookup_` variants

```razorforge
# User writes:
routine get_user!(id: U64) -> User {
    if id == 0 {
        throw ValidationError(message: "Invalid ID")
    }

    unless database.has(id) {
        absent  # Has both throw and absent
    }

    return database.get(id)
}

# Compiler generates:
# routine try_get_user(id: U64) -> User? {
#     if id == 0 {
#         return none  # Errors become none
#     }
#     unless database.has(id) {
#         return none  # absent becomes none
#     }
#     return database.get(id)
# }
#
# routine lookup_get_user(id: U64) -> Lookup<User> {
#     if id == 0 {
#         return ValidationError(message: "Invalid ID")
#     }
#     unless database.has(id) {
#         return none  # absent becomes none in Lookup context
#     }
#     return database.get(id)
# }
```

**Generated behavior:**

- `try_get_user()` returns `User?` - both errors and absent become `none`
- `lookup_get_user()` returns `Lookup<User>` - distinguishes errors from absence
- User's `get_user!()` crashes on error or absent

### Type Constructor Generation

Type constructors follow the same pattern:

```razorforge
# Built-in type constructor (user doesn't write this, but conceptually):
# routine S32.__create__!(text: Text) -> S32 {
#     # Parse text, throw ParseError if invalid
# }

# Compiler generates:
# - S32!(text) - crashable constructor (built-in)
# - check_s32(text) -> Result<S32> - safe with error info
# - try_s32(text) -> S32? - safe, errors become none

# Usage:
let num1 = S32!("42")           # Crashes on invalid input
let num2 = check_s32("42")      # Returns Result<S32>
let num3 = try_s32("42")        # Returns S32?
```

### Analysis Algorithm

The compiler performs **three-phase analysis** on `!` functions:

**Phase 1: Keyword Detection**

```
For each ! function:
    Scan function body for:
        - throw statements → mark has_throw = true
        - absent keyword → mark has_absent = true

    If neither throw nor absent found:
        → Compile Error: "! functions must use throw or absent"
```

**Phase 2: Variant Generation**

```
Based on (has_throw, has_absent):
    (false, false) → Error
    (false, true)  → Generate try_ only
    (true, false)  → Generate try_ + check_
    (true, true)   → Generate try_ + lookup_
```

**Phase 3: Code Transformation**

```
For each generated variant:
    try_ variant:
        Replace throw → return none
        Replace absent → return none
        Wrap return value in Maybe<T>

    check_ variant:
        Replace throw → return error (as-is)
        Keep return value wrapped in Result<T>

    lookup_ variant:
        Replace throw → return error (as-is)
        Replace absent → return none
        Keep return value wrapped in Lookup<T>
```

### Conditional Branches

Conditional presence of `throw` or `absent` still marks the entire function:

```razorforge
# Has throw in conditional branch → generates check_ variant
routine maybe_fail!(condition: Bool) -> S32 {
    if condition {
        throw SomeError(message: "Failed")
    }
    return 42
}
# Compiler generates: try_maybe_fail(), check_maybe_fail()

# Has absent in loop → generates lookup_ variant (with throw elsewhere)
routine search!(items: List<Item>, predicate: Predicate) -> Item {
    if items.is_empty() {
        throw EmptyListError()
    }

    for item in items.iterate() {
        if predicate(item) {
            return item
        }
    }

    absent  # Not found
}
# Compiler generates: try_search(), lookup_search()
```

### Performance Characteristics

**Compile-Time:**

- **Analysis cost**: ~2-5% additional compile time
- **Code generation**: Linear with function size
- **No runtime overhead**: All variants generated at compile time

**Generated Code:**

- **Zero overhead**: Generated variants have identical performance to hand-written equivalents
- **No dynamic dispatch**: All type information resolved at compile time
- **Inline-friendly**: Generated functions eligible for inlining like any other function

### Benefits

✅ **Single source of truth** - Write `!` function once, get all variants
✅ **No manual wrapping** - Compiler handles Result/Maybe/Lookup wrapping
✅ **Type safety** - All error types checked at compile time
✅ **Consistent naming** - Automatic try_/check_/lookup_ prefixes
✅ **No boilerplate** - Don't write three versions of each function
✅ **Clear intent** - `!` suffix signals "this can fail"

### Comparison with Other Inference Systems

| Aspect                | Mutation Inference     | Migratable Inference      | Error Handling Generation     |
|-----------------------|------------------------|---------------------------|-------------------------------|
| **Input**             | Field writes           | Heap buffer relocations   | `throw`/`absent` keywords     |
| **Output**            | Mutating/non-mutating  | Migratable/non-migratable | try_/check_/lookup_ variants  |
| **Analysis type**     | Call graph propagation | Call graph propagation    | Keyword detection + transform |
| **Code generation**   | None                   | None                      | Multiple function variants    |
| **Compile-time cost** | ~5-10%                 | ~5-10%                    | ~2-5%                         |
| **Runtime cost**      | Zero                   | Zero                      | Zero                          |

---

## Summary

RazorForge's compiler analysis provides:

✅ **Automatic mutation detection** - No need for `const` or `mut` annotations
✅ **Automatic migratable detection** - No need for `@migratable` attributes
✅ **Automatic error handling variants** - Write `!` function once, get all safe variants
✅ **Single API** - Methods work with any token type, compiler adapts
✅ **Compile-time safety** - All violations caught before runtime
✅ **Not viral** - Annotations don't spread through call chains
✅ **Transparent** - Same algorithm for both inference systems
✅ **Performant** - ~5-10% compile time overhead (acceptable)
✅ **Consistent** - Same rules for single-threaded and multi-threaded
✅ **Permission model** - Clear R/RW/RWM levels based on token type and iteration state

The compiler does the heavy lifting so you can write natural, idiomatic code without manual annotations.
