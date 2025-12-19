# RazorForge/Suflae Keyword Reference

## Keywords Different from Traditional Languages

| Traditional         | RazorForge/Suflae | Purpose                              |
|---------------------|-------------------|--------------------------------------|
| `function`/`func`   | `routine`         | Function declaration                 |
| `class`             | `entity`          | Reference type (reference on assign) |
| `struct`            | `record`          | Value type (copy on assign)          |
| `enum`              | `choice`          | Enumeration                          |
| `enum` (rust)       | `variant`         | Tagged union (immediate dismantling) |
| `union`             | `mutant`          | Untagged union (danger zone only)    |
| `interface`/`trait` | `protocol`        | Interface/trait definition           |
| `self`/`this`       | `me`              | Current instance reference           |
| `Self` (Rust/Swift) | `MyType`          | Type of current instance             |
| `super`/`base`      | `parent`          | Parent class reference               |
| `extends`           | `from`            | Inheritance                          |
| `implements`        | `follows`         | Protocol implementation              |
| `Option<T>` (rust)  | `Maybe<T>`/`T?`   | Nullable                             |
| `static` (class)    | `common`          | Class-level static                   |
| `static` (file)     | `global`          | File-level static                    |
| `const`             | `preset`          | Constant/compile-time value          |
| `switch`/`match`    | `when`            | Pattern matching                     |
| `protected`         | `family`          | Family access modifier               |
| `internal`          | `internal`        | Module access modifier               |
| `alias`/`typedef`   | `define`          | Type alias                           |
| `static_assert`     | `requires`        | Compile-time assertion               |
| `assert`            | `verify`          | Runtime assertion                    |
| `yield`             | `generate`        | Generator/iterator yield             |
| `async`             | `suspended`       | Asynchronous function                |
| `await`             | `waitfor`         | Wait for async result                |
| `unsafe`            | `danger`          | Unsafe code block                    |
| `null`              | `None`            | Absence of value                     |
| `void`              | `Blank`           | Unit type / No return value          |
| `main`              | `start`           | Program entry point                  |

## Memory Allocation Terminology (RazorForge Only)

| Traditional Memory Area | RazorForge Concept | Purpose                                |
|-------------------------|--------------------|----------------------------------------|
| Stack memory            | `temporary`        | Auto-cleanup memory (TemporarySlice)   |
| Heap memory             | `dynamic`          | Manual lifetime control (DynamicSlice) |
| Static/BSS/Data         | `persistent`       | Program-lifetime persistent memory     |

## Memory Tokens/Handles (RazorForge Only)

### Single-threaded Handles (Owning/Storable)

| RazorForge Type | Rust Equivalent      | C++ Equivalent       | Purpose                                     |
|-----------------|----------------------|----------------------|---------------------------------------------|
| Owned Entity    | `T` (ownership)      | `unique_ptr<T>`, `T` | Direct ownership                            |
| `Shared<T>`     | `Rc<T>`              | `shared_ptr<T>`      | Reference counted ownership (direct access) |
| `Tracked<T>`    | `Weak<T>`            | `weak_ptr<T>`        | Weak reference to Shared                    |
| `Snatched<T>`   | `*const T`, `*mut T` | `void*`, `T*`        | Unsafe raw pointer (danger blocks only)     |

### Single-threaded Tokens (Temporary/Non-storable)

| RazorForge Type | Rust Equivalent | C++ Equivalent | Purpose                                       |
|-----------------|-----------------|----------------|-----------------------------------------------|
| `Viewed<T>`     | `&T`            | `const T&`     | Read-only temporary access (from `.view()`)   |
| `Hijacked<T>`   | `&mut T`        | `T&`           | Exclusive temporary access (from `.hijack()`) |

### Multi-threaded Handles (Owning/Storable)

| RazorForge Type            | Rust Equivalent  | C++ Equivalent                | Purpose                                  |
|----------------------------|------------------|-------------------------------|------------------------------------------|
| `Shared<T, Mutex>`         | `Arc<Mutex<T>>`  | `shared_ptr<mutex<T>>`        | Thread-safe shared ownership (exclusive) |
| `Shared<T, MultiReadLock>` | `Arc<RwLock<T>>` | `shared_ptr<shared_mutex<T>>` | Thread-safe shared (concurrent reads)    |
| `Shared<T, RejectEdit>`    | `Arc<T>`         | `shared_ptr<const T>`         | Thread-safe immutable (no locks)         |
| `Tracked<T, Policy>`       | `Weak<Arc<...>>` | `weak_ptr<shared_ptr<...>>`   | Weak reference to Shared                 |

### Multi-threaded Tokens (Temporary/Non-storable)

| RazorForge Type | Rust Equivalent                        | C++ Equivalent              | Purpose                                     |
|-----------------|----------------------------------------|-----------------------------|---------------------------------------------|
| `Inspected<T>`  | `RwLockReadGuard<T>`                   | `shared_lock<shared_mutex>` | Read-only scoped access (from `inspecting`) |
| `Seized<T>`     | `MutexGuard<T>`, `RwLockWriteGuard<T>` | `unique_lock<mutex>`        | Exclusive scoped access (from `seizing`)    |

### Access Syntax Comparison

| Operation                 | RazorForge                                 | Rust                                  | C++                                   |
|---------------------------|--------------------------------------------|---------------------------------------|---------------------------------------|
| Read-only borrow          | `entity.view()` → `Viewed<T>`              | `&entity` → `&T`                      | `const entity&` → `const T&`          |
| Exclusive borrow          | `entity.hijack()` → `Hijacked<T>`          | `&mut entity` → `&mut T`              | `entity&` → `T&`                      |
| Single-threaded RC        | `entity.share()` → `Shared<T>`             | `Rc::new(entity)` → `Rc<T>`           | `make_shared<T>()` → `shared_ptr<T>`  |
| Weak (single-threaded)    | `shared.track()` → `Tracked<T>`            | `Rc::downgrade()` → `Weak<T>`         | `weak_ptr<T>(shared)` → `weak_ptr<T>` |
| Multi-threaded sharing    | `entity.share(policy: P)` → `Shared<T, P>` | `Arc::new(Mutex::new(entity))`        | `make_shared<mutex<T>>()`             |
| Weak (multi-threaded)     | `shared.track()` → `Tracked<T, P>`         | `Arc::downgrade()` → `Weak<Arc<...>>` | `weak_ptr<shared_ptr<...>>`           |
| Lock for exclusive access | `seizing shared as s { ... }`              | `shared.lock().unwrap()`              | `unique_lock<mutex> lock(mtx)`        |
| Lock for read access      | `inspecting shared as i { ... }`           | `shared.read().unwrap()`              | `shared_lock<shared_mutex> lock`      |

### Key Differences from Other Languages

**vs Rust:**

- RazorForge uses explicit `.view()`/`.hijack()` methods instead of `&`/`&mut` operators
- RazorForge forbids returning temporary tokens (no lifetime annotations needed)
- RazorForge uses `Shared<T>` for single-threaded RC, `Shared<T, Policy>` for multi-threaded
- RazorForge's `Shared<T>` allows direct field access (no `.borrow()` needed)
- RazorForge requires scoped syntax for multi-threaded locks (prevents lock churn)

**vs C++:**

- RazorForge enforces borrow checking at compile time (like Rust)
- RazorForge's temporary tokens cannot be stored or returned (compile error)
- RazorForge separates handles (storable) from tokens (temporary) explicitly
- RazorForge's locking is always RAII-scoped (automatic release)

## Keywords Same as Traditional Languages

| Keyword               | Purpose                             |
|-----------------------|-------------------------------------|
| `let`                 | Read-only binding                   |
| `var`                 | Rewritable binding                  |
| `if`/`elseif`/`else`  | Conditional branching               |
| `for`/`while`/`loop`  | Iteration                           |
| `break`               | Loop control                        |
| `return`              | Function return                     |
| `import`              | Module import                       |
| `using`               | Resource management/using statement |
| `as`                  | Type casting/aliasing               |
| `with`                | Context/with statement              |
| `where`               | Constraint clause                   |
| `in`                  | Containment                         |
| `to`/`downto`/`by`    | Range/iteration operators           |
| `and`/`or`/`not`      | Logical operators                   |
| `is`/`isnot`          | Type checking                       |
| `true`/`false`/`none` | Boolean/null literals               |
| `private`/`public`    | Access modifiers                    |
| `imported`            | External/foreign function           |
| `pass`                | No-op statement                     |
| `then`                | Conditional then clause             |
| `unless`              | Negative conditional                |

## Compound/Negation Keywords

| Keyword      | Purpose                   |
|--------------|---------------------------|
| `notfrom`    | Not inheriting from       |
| `notin`      | Not in collection         |
| `notfollows` | Not implementing protocol |
