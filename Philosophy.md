# Design Philosophy: From Sweet to Sharp, Seemlessly

## Core Principles

We prioritize:

- **Total development cost** over raw runtime performance
- **Clear, descriptive words** over obscure historical terms
- **Explicit** over implicit
- **Consistency** over clever inconsistency
- **Honesty** over marketing hype

### Programming Should Be Fun

**We believe coding should be enjoyable, not a battle with the language.**

Too many languages make you fight:

- C++: Fight the compiler for hours over template errors
- Rust: Fight the borrow checker until you understand lifetimes
- C: Fight segfaults and memory leaks constantly
- Java: Fight verbose ceremony and boilerplate

**Our languages fight for you, not against you:**

### The Real Cost Equation

```
Total Cost = Dev Time + Maintenance Time + Runtime Cost + Bug Fixing
```

A program that runs 20% slower but:

- Takes half the time to write
- Has fewer bugs
- Is easier to maintain

...is cheaper overall.

**We optimize the equation, not just one term.**

### RazorForge Philosophy

**"Make Programming Sharp Again"**

- **Explicit over Implicit**: Every operation is visible and intentional
- **Zero Abstraction Overhead**: Abstractions cause no additional runtime overhead compared to the equivalent manual
  code.
- **Control**: Direct access to memory and hardware when needed
- **Safety with Escape Hatches**: Safe by default, but `danger!` blocks when required

### Cake Philosophy

**"Make Programming Sweet Again"**

- **Developer Happiness**: Writing code should be fun, not frustrating
- **Correctness by Default**: Integer/Decimal instead of overflow-prone fixed types
- **Automatic Memory Management**: Let the runtime handle the boring parts
- **Simplicity**: One obvious way to do things

## Performance Philosophy

### We Don't Claim "Zero-Cost Abstractions"

We're honest: **every abstraction has costs.**

Even the language itself costs:

- Compile time (vs raw assembly)
- Binary size (vs hand-coded)
- Learning curve (vs knowing nothing)

**We claim: "Pay Only For What You Use"**

**Don't use feature X?** Don't pay for it:

- No RC? No reference counting overhead
- No threads? No atomic operations
- No optionals? No tag bytes

**Use feature X?** Pay minimal necessary cost:

- RC: ~5 cycles per operation (can't be cheaper)
- Bounds check: ~2 cycles (often optimized away)
- Thread-safe RC: ~10-20 cycles (atomics are expensive)

**Tradeoffs are explicit:**

```razorforge
let shared = doc.share!()        // Pay: RC overhead (visible)
let thread_safe = doc.thread_share!()  // Pay: atomic overhead (visible)
```

You choose. You control. You know the cost.

### No Hidden Runtime Systems

Unlike other languages:

- ❌ No GC running in background (RazorForge)
- ❌ No mandatory dynamic dispatch (only if you use protocols)
- ❌ No global scheduler overhead (only if you spawn threads)

**Cake exception:** GC is always present, but that's explicit in the language choice.

## Memory Management Philosophy

### Two Approaches, One Philosophy

We believe memory management requires **different tools for different jobs**.

### RazorForge: Explicit Control

**When you need:**

- Predictable performance
- No GC pauses
- Minimal overhead
- Systems programming

**You get:**

- Manual tokens (`share!`, `hijack!`, `steal!`)
- Explicit invalidation (visible in code)
- RC for sharing, weak refs for cycles
- `danger!` blocks for zero-cost operations

**Philosophy:** "Make the invisible visible"

- Ownership transfers are explicit operations
- When a variable becomes invalid, you see it happen
- No hidden moves, no lifetime annotations
- Complexity is necessary, but honest

### Cake: Automatic Simplicity

**When you need:**

- Fast development
- Simple mental model
- Freedom from memory management
- Application programming

**You get:**

- Garbage collection (handles cycles)
- RC for immediate cleanup (deterministic for most objects)
- No manual cycle breaking
- `shared` keyword for thread safety

**Philosophy:** "Make the common case simple"

- Most objects don't form cycles → RC
- Cycles exist? → GC handles them
- No memory leaks, no manual management
- Simplicity is worth occasional GC pauses

### The Honest Tradeoff

**RazorForge:**

- Runtime cost: Minimal (manual control)
- Developer cost: Higher (explicit everything)
- Best for: Systems, drivers, real-time, high-performance

**Cake:**

- Runtime cost: Low (GC pauses 1-10ms)
- Developer cost: Lower (automatic memory)
- Best for: Web, CLI, services, applications

**Neither is "better"—they're tools for different jobs.**

## Naming Philosophy

### Why Over What, What Over How

**Priority order:**

1. **WHY** - What's the purpose/intent?
2. **WHAT** - What is it semantically?
3. **HOW** - How is it implemented? (last resort)

**Examples:**

**Good (WHY-focused):**

- `SortedDict` - Use when you need sorted keys
- `PriorityQueue` - Use when you need priority ordering
- `share!()` - Use when you want to share ownership

**Acceptable (WHAT-focused):**

- `choice` - It's a choice between options
- `record` - It's a record of data
- `entity` - It's an entity with identity

**Last resort (HOW-focused, only when necessary):**

- `SHA256Hash` - Algorithm matters, not substitutable (LSP fails)
- `Text8`, `Text16` - Encoding matters for FFI
- `f32`, `f64` - Precision matters, not substitutable

**Bad (HOW-focused without justification):**

- `BTreeMap` - Should be `SortedDict` (implementation detail leaking)
- `BinaryHeap` - Should be `PriorityQueue` (user doesn't care about binary)

### Why This Matters

**Code should read like intent:**

```cake
// Clear intent
let sorted = SortedDict<Text, User>()
let queue = PriorityQueue<Task>()

// Obscure implementation
let btree = BTreeMap<Text, User>()  // Why B-tree? User must know
let heap = BinaryHeap<Task>()       // Why binary? User must know
```

## Safety Philosophy

### Safe By Default, Unsafe When Needed

**RazorForge:**

```razorforge
// Safe by default
let x = list[i]  // Bounds checked (debug)

// Opt out when proven safe
danger! {
    let x = list.get_unchecked(i)  // Zero checks
}
```

**Cake:**

```cake
// Always safe (GC prevents use-after-free)
let item = list[i]  // Bounds checked

// No unsafe escape hatch in Cake
// Use RazorForge if you need it
```

### Make Invalid States Unrepresentable

**Use types to prevent bugs:**

```razorforge
// Can't use entity after invalidation
let owned = doc.hijack!()
// 'doc' is now deadref - compiler prevents use

// Optional vs nullable
let maybe: Document? = ...  // Explicit: might be None
let doc: Document = ...      // Guaranteed: never None
```

### Errors Are Values, Not Exceptions

**No hidden control flow:**

```razorforge
// In 0.2+ with Result<T>
recipe divide(a: s32, b: s32) -> Result<s32, Text> {
    if b == 0:
        return error("division by zero")
    return ok(a / b)
}

// Error handling is visible
let result = divide(10, 0)
when result:
    is Ok value => display(value)
    is Error msg => display(msg)
```

## Language Design Philosophy

### One Language Isn't Enough

We rejected the "one language for everything" approach.

**Instead: Two languages, one family**

**Why two languages?**

- Memory management requires different tools for different problems
- Systems programming needs control (RazorForge)
- Application programming needs convenience (Cake)
- Trying to do both in one language creates compromise and complexity

**Better:** Two focused languages that excel at their domains.

### Consistency Across The Family

**Shared syntax and semantics:**

- Same keywords where possible (`recipe`, `entity`, `record`, `choice`)
- Same control flow (`when`, `loop`, `for`)
- Same pattern matching
- Same standard library (Cake imports RazorForge modules)

**Differences only where necessary:**

- Memory management (tokens vs GC)
- Concurrency (explicit vs automatic)
- Numeric defaults (fixed vs arbitrary precision)

### Learn Once, Use Twice

**Know RazorForge?** Most syntax transfers to Cake.
**Know Cake?** Understand 80% of RazorForge.

## Design Anti-Patterns We Avoid

### ❌ "Zero-Cost" Marketing Lies

We don't claim abstractions are free. We tell you what they cost.

### ❌ Hidden Complexity

No invisible moves, no implicit conversions, no hidden allocations.

### ❌ Developer Hostility

**We avoid language designs that fight users:**

- Complex lifetime systems (Rust - powerful but painful)
- Null pointers everywhere (C - footgun by default)
- Undefined behavior (C/C++ - landmines everywhere)
- Verbose boilerplate (Java - ceremony over substance)
- Silent failures (Go's `if err != nil` on every line)

**If a feature makes developers sad, we don't add it.**

### ❌ One-Size-Fits-All

No compromise language trying to do everything poorly.

### ❌ Backward Compatibility At All Costs

We're not C++ accumulating 50 years of cruft. Breaking changes are acceptable if they improve the language.

### ❌ "Simple" Means "Weak"

Cake is straightforward but powerful. Simplicity in syntax, power in semantics.

### ❌ "Powerful" Means "Obscure"

RazorForge is powerful but explicit. Power through control, not magic.

## Success Criteria

**We've succeeded when:**

**For RazorForge:**

- Systems programmers choose it over C/C++ (clearer than C++, safer than C)
- Memory errors are caught at compile time (not runtime)
- Performance is predictable (no hidden costs)
- **Writing low-level code feels empowering, not painful**

**For Cake:**

- Application developers choose it over Python/Go (faster than Python, simpler than Go)
- Memory leaks are impossible (GC handles it)
- Development is rapid (less ceremony, more features)
- **Writing applications feels delightful, not tedious**

**For both:**

- Code is self-documenting (intent is clear from names)
- Errors are helpful (suggestions, not cryptic messages)
- Documentation is honest (admits tradeoffs, not marketing)
- **Developers smile while coding, not grind their teeth**

**The ultimate metric: Do people ENJOY using our languages?**

Not just tolerate. Not just use because they have to. **Enjoy.**

---

**We're building the languages we wished existed:**

- Fun to write
- Honest about costs
- Explicit about tradeoffs
- Focused on total developer happiness
- No marketing BS, just good engineering and good vibes
