# Eternal Types in Suflae

## Overview

An `eternal` type in Suflae is an **application-scoped singleton actor** that provides a globally accessible,
thread-safe coordination point for your application. It combines the actor model with singleton semantics to create a
permanent foundation that lives for the entire program lifetime.

## The "Why" of Eternal

Use an `eternal` type when you need:

- **Application-wide singletons** - Logger, configuration, metrics
- **Central coordination** - Global state, service registry, event bus
- **Thread-safe globals** - Accessible from multiple tasks without manual locking
- **Bootstrap context** - Application initialization and lifecycle management

## The Foundation Stone Analogy

Think of an `eternal` type as the **foundation stone** of your application:

- It's permanent - laid once at the start, never removed
- It's central - accessible from anywhere in the application
- It's stable - provides a reliable base for everything else
- It's singular - there's only one foundation

## Core Semantics

### Application Scope

`eternal` types are accessible **everywhere** without imports:

```suflae
# start.sf - Application entry point
eternal AppCore:
    logger: Logger
    config: Config
    metrics: Metrics

routine start():
    # Initialize eternal fields
    AppCore.logger = Logger(level: LogLevel.INFO)
    AppCore.config = load_config()
    AppCore.metrics = Metrics()

    # Start application
    run_server()

# handlers.sf - Different file, no import needed
routine handle_request(req: Request):
    AppCore.logger.log(f"Request: {req.path}")  # Direct access
    AppCore.metrics.increment("requests")
```

### Actor Model Thread Safety

`eternal` types use the **actor model** for automatic thread safety:

```suflae
eternal AppCore:
    request_count: Integer
    active_users: Set<Text>

# Multiple tasks can safely access AppCore
routine worker_1():
    AppCore.request_count += 1  # Message to actor

routine worker_2():
    AppCore.request_count += 1  # Another message to actor

# All accesses are serialized by the actor - no data races!
```

**How it works:**

- All field accesses become **messages** sent to the actor
- The actor processes messages **one at a time** (serial)
- No explicit locking needed
- Thread-safe by design

See [Suflae Concurrency Model](Suflae-Concurrency-Model.md) for details on the actor model.

### Immortal Lifetime

`eternal` types **never die**:

```suflae
eternal AppCore:
    logger: Logger

routine start():
    AppCore.logger = Logger()
    # Logger lives forever, never GC'd
    # Always accessible until program exits
```

**Characteristics:**

- Created once at application start
- Lives for entire program lifetime
- Never garbage collected
- Placed in "immortal generation" (GC skips it)

## Declaration Rules

### Start File Only

`eternal` types can **only be declared in the start file** (entry point):

```suflae
# start.sf - ✅ OK
eternal AppCore:
    logger: Logger
    config: Config

routine start():
    # Entry point
    pass

# utils.sf - ❌ CE: eternal only allowed in start file
# eternal UtilsCore:
#     pass
```

**Rationale:**

- Centralizes all application-level singletons
- Clear bootstrap/initialization point
- Prevents hidden globals in libraries
- One place to see all eternal state

### Naming Convention

Use **PascalCase** for eternal type names:

```suflae
# ✅ GOOD
eternal AppCore:
    pass

eternal ServiceRegistry:
    pass

# ❌ BAD
eternal app_core:  # Use PascalCase
    pass

eternal APPCORE:  # Not SCREAMING_SNAKE_CASE
    pass
```

### Single Declaration

Only **one eternal type** allowed per application:

```suflae
# ✅ OK - One eternal type
eternal AppCore:
    logger: Logger
    config: Config
    metrics: Metrics

# ❌ CE: Only one eternal type allowed
# eternal AppConfig:
#     settings: Dict<Text, Text>
```

**Design rationale:**

- Encourages cohesive application state
- Prevents "eternal pollution"
- Clear single coordination point
- If you need more organization, use nested entities

## Syntax

### Declaration

```suflae
eternal TypeName:
    field1: Type1
    field2: Type2
    field3: Type3
```

### Access

```suflae
# Direct field access (becomes actor message)
TypeName.field1 = value
let x = TypeName.field2

# Method calls (if fields are entities with methods)
TypeName.logger.log("Event")
TypeName.metrics.increment("counter")
```

## Field Access Semantics

### Automatic Message Passing

All field accesses are **messages** to the actor:

```suflae
eternal AppCore:
    counter: Integer

# These become actor messages:
AppCore.counter += 1       # increment message
let c = AppCore.counter    # get message
AppCore.counter = 100      # set message
```

**Under the hood:**

```suflae
# Compiler generates something like:
shared entity AppCoreActor:
    counter: Integer

    routine get_counter() -> Integer:
        return me.counter

    routine set_counter(value: Integer):
        me.counter = value

    routine increment_counter():
        me.counter += 1

global let AppCore = AppCoreActor(...)
```

### Thread-Safe by Default

No manual locking needed:

```suflae
eternal AppCore:
    active_connections: Integer

# Safe from multiple tasks
for i in 0 to 100:
    spawn_task:
        AppCore.active_connections += 1

# Always correct - actor serializes all increments
show(AppCore.active_connections)  # Output: 100
```

## Initialization

### Lazy Initialization

Fields can be initialized in the `start()` routine:

```suflae
eternal AppCore:
    logger: Logger
    config: Config
    db_pool: DatabasePool

routine start():
    # Initialize fields in order
    AppCore.config = load_config("app.toml")
    AppCore.logger = Logger(level: AppCore.config.log_level)
    AppCore.db_pool = DatabasePool(url: AppCore.config.db_url)

    # Start application
    run_server()
```

### Default Values

Fields can have default values:

```suflae
eternal AppCore:
    logger: Logger = Logger()  # Default logger
    request_count: Integer = 0
    start_time: DateTime = DateTime.now()

routine start():
    # Fields already initialized
    AppCore.logger.log("Application starting")
```

### Initialization Order

Fields are initialized **in declaration order**:

```suflae
eternal AppCore:
    config: Config = load_config()     # 1. Load config first
    logger: Logger = Logger(
        level: AppCore.config.log_level  # 2. Can use config
    )
    metrics: Metrics = Metrics(
        logger: AppCore.logger  # 3. Can use logger
    )
```

## Common Patterns

### Application Context

Centralize application-wide services:

```suflae
eternal AppContext:
    logger: Logger
    config: Config
    db_pool: DatabasePool
    cache: Cache
    metrics: Metrics

routine start():
    # Bootstrap all services
    AppContext.config = load_config()
    AppContext.logger = Logger(level: AppContext.config.log_level)
    AppContext.db_pool = DatabasePool(url: AppContext.config.db_url)
    AppContext.cache = Cache(max_size: AppContext.config.cache_size)
    AppContext.metrics = Metrics()

    # Start application
    serve(port: AppContext.config.port)

# Usage in handlers
routine handle_user_request(user_id: Integer) -> User:
    AppContext.logger.log(f"Fetching user {user_id}")
    AppContext.metrics.increment("user_requests")

    when AppContext.cache.get(f"user:{user_id}"):
        is None:
            AppContext.logger.log("Cache miss")
        else user:
            AppContext.logger.log("Cache hit")
            return user

    let user = AppContext.db_pool.query_user(user_id)
    AppContext.cache.set(f"user:{user_id}", user)
    return user
```

### Global Counters and Metrics

Track application-wide statistics:

```suflae
eternal Metrics:
    request_count: Integer = 0
    error_count: Integer = 0
    active_tasks: Integer = 0
    start_time: DateTime = DateTime.now()

routine handle_request(req: Request):
    Metrics.request_count += 1
    Metrics.active_tasks += 1

    try:
        process(req)
    catch err:
        Metrics.error_count += 1
        throw err
    finally:
        Metrics.active_tasks -= 1

routine show_stats():
    let uptime = DateTime.now() - Metrics.start_time
    show(f"Uptime: {uptime}")
    show(f"Requests: {Metrics.request_count}")
    show(f"Errors: {Metrics.error_count}")
    show(f"Active: {Metrics.active_tasks}")
```

### Service Registry

Register and lookup services:

```suflae
eternal Services:
    registry: Dict<Text, Service> = Dict()

routine start():
    # Register services
    Services.registry["auth"] = AuthService()
    Services.registry["email"] = EmailService()
    Services.registry["payments"] = PaymentService()

routine handle_login(credentials: Credentials):
    when Services.registry.get("auth"):
        is Some(auth_service):
            auth_service.login(credentials)
        is None:
            throw ServiceNotFoundError("auth")
```

### Feature Flags

Global feature toggles:

```suflae
eternal Features:
    enable_new_ui: Bool = false
    enable_beta_features: Bool = false
    debug_mode: Bool = false

routine start():
    # Load from config or environment
    let config = load_config()
    Features.enable_new_ui = config.get("new_ui", false)
    Features.enable_beta_features = config.get("beta", false)
    Features.debug_mode = is_development_mode()

routine render_page():
    if Features.enable_new_ui:
        return render_new_ui()
    else:
        return render_old_ui()
```

## Best Practices

### 1. Keep Eternal State Focused

Don't make `eternal` a dumping ground for everything:

```suflae
# ❌ BAD - Too many unrelated things
eternal AppCore:
    logger: Logger
    config: Config
    random_cache_1: Cache
    temp_buffer: List<Integer>
    some_counter: Integer
    user_settings: Dict<Text, Text>
    # ... 50 more fields

# ✅ GOOD - Focused, cohesive state
eternal AppCore:
    logger: Logger
    config: Config
    metrics: Metrics
    services: ServiceRegistry
```

### 2. Initialize in start()

Use the entry point for clear initialization:

```suflae
eternal AppCore:
    logger: Logger
    config: Config

routine start():
    # Clear initialization order
    AppCore.config = load_config()
    AppCore.logger = Logger(level: AppCore.config.log_level)

    # Then start app
    run_application()
```

### 3. Use Nested Entities for Organization

Don't flatten everything into eternal:

```suflae
# Define supporting entities
entity LoggingSystem:
    var logger: Logger
    var log_level: LogLevel
    var log_file: Text

entity MetricsSystem:
    var counters: Dict<Text, Integer>
    var timers: Dict<Text, Duration>

# Group in eternal
eternal AppCore:
    logging: LoggingSystem
    metrics: MetricsSystem
    config: Config

# Clean access
AppCore.logging.logger.log("Event")
AppCore.metrics.counters.increment("requests")
```

### 4. Document Eternal Fields

Make it clear what each field is for:

```suflae
eternal AppCore:
    ### Application-wide logger for all modules
    logger: Logger

    ### Loaded from app.toml at startup
    config: Config

    ### PostgreSQL connection pool
    db_pool: DatabasePool

    ### Request metrics and counters
    metrics: Metrics
```

### 5. Avoid Business Logic in Eternal

Keep it as infrastructure, not business logic:

```suflae
# ❌ BAD - Business logic in eternal
eternal AppCore:
    routine calculate_user_discount(user: User) -> Decimal:
        # Complex business logic here
        pass

# ✅ GOOD - Infrastructure only
eternal AppCore:
    logger: Logger
    config: Config

# Business logic in dedicated modules
routine calculate_user_discount(user: User) -> Decimal:
    # Business logic here
    AppCore.logger.log(f"Calculating discount for {user.id}")
    # ...
```

## Performance Characteristics

| Operation            | Cost             | Notes                                |
|----------------------|------------------|--------------------------------------|
| Field read           | Message passing  | Serialized by actor                  |
| Field write          | Message passing  | Serialized by actor                  |
| Method call on field | Direct + Message | Message to eternal, then direct call |
| Memory overhead      | Actor + Channel  | One-time cost per eternal type       |
| GC cost              | None             | Immortal - GC skips it               |

**Performance tips:**

1. **Batch operations** - Don't access eternal in tight loops
   ```suflae
   # ❌ BAD - Accessing eternal in loop
   for i in 0 to 1000000:
       AppCore.counter += 1  # 1M messages!

   # ✅ GOOD - Batch the operation
   let local_sum = 0
   for i in 0 to 1000000:
       local_sum += 1
   AppCore.counter += local_sum  # 1 message
   ```

2. **Cache eternal values locally**
   ```suflae
   # ❌ BAD - Repeated access
   for item in items:
       process(item, logger: AppCore.logger)  # Message every iteration

   # ✅ GOOD - Cache locally
   let logger = AppCore.logger  # One message
   for item in items:
       process(item, logger: logger)  # Direct access
   ```

3. **Use for coarse-grained coordination** - Not for high-frequency operations

## Comparison with Other Patterns

### vs. `global var`

| Aspect            | `eternal`         | `global var`     |
|-------------------|-------------------|------------------|
| **Scope**         | Application-wide  | File-scoped      |
| **Thread Safety** | Automatic (actor) | Manual           |
| **Access**        | No import needed  | Need to import   |
| **Use Case**      | App singletons    | File-level state |

```suflae
# global var - file scoped
# utils.sf
global var FILE_CACHE = Cache()  # Only in utils.sf

# eternal - app scoped
# start.sf
eternal AppCore:
    cache: Cache  # Accessible everywhere
```

### vs. `shared entity`

| Aspect          | `eternal`        | `shared entity`   |
|-----------------|------------------|-------------------|
| **Instances**   | Exactly one      | Can have multiple |
| **Scope**       | Application-wide | Where you pass it |
| **Declaration** | Start file only  | Anywhere          |
| **Lifetime**    | Forever          | Until GC'd        |

```suflae
# shared entity - multiple instances
entity Counter:
    var value: Integer

shared let counter1 = Counter(value: 0)
shared let counter2 = Counter(value: 100)

# eternal - one instance
eternal AppCore:
    counter: Integer = 0
```

### vs. `common` (Static Class Members)

| Aspect            | `eternal`         | `common`      |
|-------------------|-------------------|---------------|
| **Scope**         | Application-wide  | Entity-scoped |
| **Thread Safety** | Automatic (actor) | Manual        |
| **Organization**  | Flat namespace    | Per-entity    |

```suflae
# common - per entity
entity DatabaseConnection:
    common active_connections: Integer = 0

    routine connect():
        DatabaseConnection.active_connections += 1

# eternal - app-wide
eternal AppCore:
    db_connections: Integer = 0
```

## Scope Hierarchy Summary

```
common    = Entity-scoped   (shared by all instances of an entity)
global    = File-scoped     (accessible within one file/module)
eternal   = Application-scoped (accessible everywhere, start file only)
```

## Error Messages

The compiler enforces `eternal` rules:

```suflae
# ❌ CE: eternal outside start file
# lib.sf
eternal LibCore:
    pass
```

```
Error: eternal types can only be declared in the start file
  --> lib.sf:2:1
   |
 2 | eternal LibCore:
   | ^^^^^^^ eternal declaration not allowed here
   |
Help: eternal types must be declared in the application entry point (start.sf)
      Move this declaration to your start file.
```

```suflae
# ❌ CE: Multiple eternal types
eternal AppCore:
    pass

eternal ServiceCore:
    pass
```

```
Error: Only one eternal type allowed per application
  --> start.sf:5:1
   |
 5 | eternal ServiceCore:
   | ^^^^^^^ second eternal declaration
   |
Note: First eternal type declared here:
  --> start.sf:1:1
   |
 1 | eternal AppCore:
   | ^^^^^^^
   |
Help: Combine all application-level state into a single eternal type.
      Consider using nested entities for organization.
```

## Design Rationale

### Why Actor Model?

Automatic thread safety without manual locking:

```suflae
eternal AppCore:
    counter: Integer = 0

# Safe from 100 concurrent tasks - no locks needed!
for i in 0 to 100:
    spawn_task:
        AppCore.counter += 1
```

### Why Start File Only?

Forces centralization and visibility:

```suflae
# All app state visible in one place
# start.sf
eternal AppCore:
    logger: Logger
    config: Config
    metrics: Metrics
    # ... everything in one place

# No hidden globals scattered across files
```

### Why Single Eternal Type?

Encourages cohesive design:

```suflae
# ✅ One well-organized eternal type
eternal AppCore:
    infrastructure: Infrastructure
    services: ServiceRegistry
    state: ApplicationState

# Better than many scattered eternals:
# eternal LoggingCore: ...
# eternal MetricsCore: ...
# eternal ConfigCore: ...
# eternal StateCore: ...
```

### Why Immortal Lifetime?

Matches application lifecycle:

```suflae
# Eternal state lives as long as the app
routine start():
    AppCore.logger.log("Starting")
    # ...
    run_forever()
    # AppCore never dies, never GC'd
```

## See Also

- [Suflae Concurrency Model](Suflae-Concurrency-Model.md)—Actor model and `shared` keyword
- [Suflae Entities](Suflae-Entities.md)—Reference types and automatic memory management
- [Suflae Code Style](Suflae-Code-Style.md)—Best practices for eternal types
- [Keyword Comparison](Keyword-Comparison.md)—eternal vs. patterns in other languages
