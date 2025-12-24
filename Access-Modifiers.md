# Access Modifiers

## Overview

RazorForge and Suflae provide a precise four-level access control system with fine-grained getter/setter control. Access
modifiers control who can access fields, methods, and types.

**Key Design Choice:** Methods are **public by default** to encourage clear, discoverable APIs. Fields are **private by
default** to encourage encapsulation.

---

## The Three Access Levels

| Modifier   | Scope       | Description                                 | Available For |
|------------|-------------|---------------------------------------------|---------------|
| `private`  | File-only   | Accessible only within the declaring file   | All types     |
| `internal` | Module-wide | Accessible within the same namespace/module | All types     |
| `public`   | Everywhere  | Accessible from any module                  | All types     |

**Access Hierarchy:** `private` < `internal` < `public`

---

## RazorForge Example: Bank Account System

A complete example showing all access levels working together across multiple files.

```razorforge
# ═══════════════════════════════════════════════════════════════════════════════
# File: banking/Account.rf
# ═══════════════════════════════════════════════════════════════════════════════
namespace banking

public entity Account {
    # Private: Only this file can access (implementation detail)
    private var transaction_log: List<Transaction>

    # Internal: Same module can access (for banking algorithms)
    internal var balance_cents: s64
    internal var overdraft_limit: s64

    # Public with private setter: Anyone can read, only this file can write
    public private(set) var account_number: Text<letter32>
    public private(set) var holder_name: Text<letter32>

    # Public: Anyone can read and write
    public var is_active: bool
}

# Private helper - only this file
private routine Account.log_transaction(amount: s64, desc: Text<letter32>) {
    me.transaction_log.push(Transaction(
        amount: amount,
        description: desc,
        timestamp: now()
    ))
}

# Public API
public routine Account.deposit(amount: s64) {
    me.balance_cents = me.balance_cents + amount
    me.log_transaction(amount, "Deposit")  # ✅ Can call private (same file)
}

public routine Account.withdraw!(amount: s64) {
    if me.balance_cents - amount < -me.overdraft_limit {
        throw InsufficientFundsError(
            requested: amount,
            available: me.balance_cents + me.overdraft_limit
        )
    }
    me.balance_cents = me.balance_cents - amount
    me.log_transaction(-amount, "Withdrawal")
}

# Public getter for balance (in dollars, not cents)
@readonly
public routine Account.balance() -> Decimal {
    return Decimal(me.balance_cents) / 100
}
```

```razorforge
# ═══════════════════════════════════════════════════════════════════════════════
# File: banking/Account.Analytics.rf (SAME module, DIFFERENT file)
# ═══════════════════════════════════════════════════════════════════════════════
namespace banking

# Internal routine - only banking module can use
internal routine Account.calculate_interest() -> s64 {
    # ✅ Can access internal fields (same module)
    if me.balance_cents > 0 {
        return me.balance_cents * 5 / 100  # 5% interest
    }
    return 0
}

public routine Account.apply_monthly_interest() {
    let interest = me.calculate_interest()  # ✅ Internal OK (same module)
    me.balance_cents = me.balance_cents + interest  # ✅ Internal OK

    # ❌ me.transaction_log.push(...)  # CE: private is file-only
    # ❌ me.log_transaction(...)       # CE: private routine is file-only
}

@readonly
public routine Account.is_overdrawn() -> bool {
    return me.balance_cents < 0  # ✅ internal accessible
}
```

```razorforge
# ═══════════════════════════════════════════════════════════════════════════════
# File: myapp/main.rf (DIFFERENT module)
# ═══════════════════════════════════════════════════════════════════════════════
namespace myapp

import banking/Account

routine start() {
    let account = Account(
        account_number: "123-456-789",
        holder_name: "Alice Smith"
    )

    # ✅ Public methods
    account.deposit(10000)          # $100.00
    account.withdraw!(2500)         # $25.00

    # ✅ Public fields (read)
    show(account.holder_name)       # "Alice Smith"
    show(account.balance())         # 75.00
    show(account.is_active)         # true

    # ✅ Public field (write)
    account.is_active = false

    # ❌ CE: Cannot write to public private(set) field
    # account.account_number = "999"

    # ❌ CE: Cannot access internal fields
    # account.balance_cents = 999999
    # account.overdraft_limit = 0

    # ❌ CE: Cannot access private fields
    # account.transaction_log

    # ❌ CE: Cannot call internal routine
    # account.calculate_interest()
}
```

---

## Suflae Example: Game Character System

The same concepts in Suflae syntax.

```suflae
# ═══════════════════════════════════════════════════════════════════════════════
# File: game/Character.sf
# ═══════════════════════════════════════════════════════════════════════════════
namespace game

public entity Character:
    # Private: Only this file (implementation secrets)
    private var damage_multiplier: Decimal
    private var status_effects: List<StatusEffect>

    # Internal: Same module (for game engine)
    internal var current_hp: Integer
    internal var max_hp: Integer
    internal var position: Point

    # Public with private setter: Read anywhere, write here only
    public private(set) var name: Text
    public private(set) var level: Integer

    # Public: Full access
    public var is_alive: bool

# Private helper - same file only
private routine Character.apply_damage_modifiers(base: Integer) -> Integer:
    var damage = base
    for effect in me.status_effects:
        damage = effect.modify_damage(damage)
    return Integer(Decimal(damage) * me.damage_multiplier)

# Public API
public routine Character.take_damage(amount: Integer):
    let actual = me.apply_damage_modifiers(amount)  # ✅ Private OK (same file)
    me.current_hp = me.current_hp - actual
    if me.current_hp <= 0:
        me.current_hp = 0
        me.is_alive = false

public routine Character.heal(amount: Integer):
    me.current_hp = min(me.current_hp + amount, me.max_hp)
    if me.current_hp > 0:
        me.is_alive = true

@readonly
public routine Character.health_percentage() -> Decimal:
    return Decimal(me.current_hp) / Decimal(me.max_hp) * 100
```

```suflae
# ═══════════════════════════════════════════════════════════════════════════════
# File: game/Character.Combat.sf (SAME module, DIFFERENT file)
# ═══════════════════════════════════════════════════════════════════════════════
namespace game

# Internal: Only game module can use this
internal routine Character.calculate_attack_power() -> Integer:
    # ✅ Can access internal fields
    return me.level * 10 + (me.max_hp / 10)

public routine Character.attack(target: Character):
    let power = me.calculate_attack_power()  # ✅ Internal OK (same module)
    target.take_damage(power)

    # ❌ me.damage_multiplier = 2.0  # CE: private is file-only
    # ❌ me.status_effects.clear()   # CE: private is file-only

public routine Character.move_to(new_position: Point):
    me.position = new_position  # ✅ Internal OK (same module)

@readonly
public routine Character.distance_to(other: Character) -> Decimal:
    let dx = me.position.x - other.position.x  # ✅ Internal OK
    let dy = me.position.y - other.position.y
    return sqrt(dx * dx + dy * dy)
```

```suflae
# ═══════════════════════════════════════════════════════════════════════════════
# File: myapp/main.sf (DIFFERENT module)
# ═══════════════════════════════════════════════════════════════════════════════
namespace myapp

import game/Character

routine start():
    let hero = Character(name: "Hero", level: 10, max_hp: 100)
    let enemy = Character(name: "Goblin", level: 5, max_hp: 50)

    # ✅ Public methods
    hero.attack(enemy)
    hero.heal(20)

    # ✅ Public fields (read)
    show(hero.name)                # "Hero"
    show(hero.level)               # 10
    show(hero.health_percentage()) # 100.0

    # ✅ Public field (write)
    hero.is_alive = true

    # ❌ CE: Cannot write to public private(set) field
    # hero.name = "Cheater"
    # hero.level = 9999

    # ❌ CE: Cannot access internal fields
    # hero.current_hp = 9999
    # hero.position = Point(0, 0)

    # ❌ CE: Cannot access private fields
    # hero.damage_multiplier = 100.0
    # hero.status_effects.clear()

    # ❌ CE: Cannot call internal routine
    # hero.calculate_attack_power()
```

---

## Access Modifier Table

### For Fields and Methods

| Context                     | `private` | `internal` | `public` |
|-----------------------------|-----------|------------|----------|
| Same file                   | ✅ Yes     | ✅ Yes      | ✅ Yes    |
| Same module, different file | ❌ No      | ✅ Yes      | ✅ Yes    |
| Different module            | ❌ No      | ❌ No       | ✅ Yes    |

### For Types

| Context          | `private` | `internal` | `public` |
|------------------|-----------|------------|----------|
| Same file        | ✅ Yes     | ✅ Yes      | ✅ Yes    |
| Same module      | ❌ No      | ✅ Yes      | ✅ Yes    |
| Different module | ❌ No      | ❌ No       | ✅ Yes    |

---

## Extension Methods and Access

Extension methods follow the same access rules based on their namespace:

```razorforge
# File: banking/Account.rf
namespace banking

public entity Account {
    private var transaction_log: List<Transaction>
    internal var balance_cents: s64
    public var is_active: bool
}
```

```razorforge
# File: banking/Account.Audit.rf
namespace banking  # ✅ SAME module

# Extension method in same module
public routine Account.audit_balance() -> bool {
    # me.transaction_log  # ❌ CE: private is file-only
    me.balance_cents      # ✅ OK: internal accessible in same module
    me.is_active          # ✅ OK: public
    return me.balance_cents >= 0
}
```

```razorforge
# File: myapp/account_helpers.rf
namespace myapp  # ❌ DIFFERENT module

import banking/Account

# Extension method in different module
public routine Account.display_status() {
    # me.transaction_log  # ❌ CE: private
    # me.balance_cents    # ❌ CE: internal not accessible
    me.is_active          # ✅ OK: public
    show(if me.is_active then "Active" else "Inactive")
}
```

**Key Rules:**

- **`private`** — Never accessible outside declaring file
- **`internal`** — Accessible in same module (namespace)
- **`public`** — Always accessible

---

## Default Access Levels

If no access modifier is specified:

| Context                                     | Default Access        |
|---------------------------------------------|-----------------------|
| Type declaration (entity, resident, record) | `private` (file-only) |
| Field inside type                           | `private` (file-only) |
| Method (routine TypeName.method_name)       | `public`              |
| Top-level routine                           | `private` (file-only) |

**Key principle:** Methods are **public by default** to encourage clear APIs. Fields are **private by default** to
encourage encapsulation.

---

## Getter/Setter Access Control

RazorForge and Suflae support fine-grained access control for field getters and setters, similar to Swift's
`private(set)` syntax.

### Syntax

```razorforge
<getter-access> <setter-access>(set) var field: Type
```

The setter access MUST be equal to or more restrictive than the getter access.

### Access Hierarchy for Validation

```
private < internal < public
```

### The 6 Valid Combinations

| # | Syntax                  | Getter Access | Setter Access | Use Case                            |
|---|-------------------------|---------------|---------------|-------------------------------------|
| 1 | `public`                | public        | public        | Fully mutable public field          |
| 2 | `public internal(set)`  | public        | internal      | Public read, module write           |
| 3 | `public private(set)`   | public        | private       | Public read, private write (common) |
| 4 | `internal`              | internal      | internal      | Module-internal mutable field       |
| 5 | `internal private(set)` | internal      | private       | Module read, private write          |
| 6 | `private`               | private       | private       | Fully private field                 |

### Examples

```razorforge
public entity List<T> {
    # Public read, private write (most common pattern)
    public private(set) var count: uaddr

    # Module read, private write
    internal private(set) var version: u32

    # Public read, module write (allows same-module optimization)
    public internal(set) var capacity: uaddr

    # Fully public (mutable)
    public var name: Text

    # Fully private
    private var buffer: pointer
}
```

### Validation Rules

**Valid combinations** follow the hierarchy `private < internal < public`:

```razorforge
# ✅ Valid: Setter is more restrictive than getter
public private(set) var x: s32      # public read, private write
public internal(set) var y: s32     # public read, internal write
internal private(set) var z: s32    # internal read, private write
```

**Invalid combinations** violate the hierarchy:

```razorforge
# ❌ CE: Setter cannot be less restrictive than getter
private public(set) var x: s32      # ❌ Compile Error
private internal(set) var y: s32    # ❌ Compile Error
internal public(set) var z: s32     # ❌ Compile Error
```

### Common Patterns

#### Pattern 1: Public Counter (Read-Only from Outside)

```razorforge
public entity Database {
    # Users can read count, but only internal code can modify
    public private(set) var connection_count: u32
}

routine Database.connect() {
    me.connection_count = me.connection_count + 1  # ✅ OK: same file
}

# Usage
let db = Database()
show(db.connection_count)  # ✅ OK: public read
db.connection_count = 5    # ❌ CE: setter is private
```

#### Pattern 2: Module-Internal State with Public Read

```razorforge
# File: banking/Account.rf
namespace banking

public entity Account {
    # External code can read, same module can write
    public internal(set) var credit_score: s32
    internal private(set) var risk_level: s32  # Module read, private write
}

# File: banking/Account.Risk.rf
namespace banking

routine Account.recalculate_risk() {
    me.credit_score = compute_score(me)  # ✅ OK: same module
    # me.risk_level = 5                  # ❌ CE: setter is private (different file)
}
```

### Comparison with Other Languages

| Language              | Getter/Setter Syntax                 | Notes                         |
|-----------------------|--------------------------------------|-------------------------------|
| **RazorForge/Suflae** | `public private(set) var x: s32`     | 6 valid combinations          |
| **Swift**             | `public private(set) var x: Int`     | Similar approach, inspiration |
| **C#**                | `public int X { get; private set; }` | Property syntax, verbose      |
| **Kotlin**            | `var x: Int private set`             | Similar but reversed order    |
| **Rust**              | Separate getter/setter methods       | No built-in syntax            |

---

## Design Rationale

### Why Three Levels?

1. **`private` (file-only)** — Tightest encapsulation, prevents misuse even within module
2. **`internal` (module-wide)** — Multi-file organization with encapsulation
3. **`public` (global)** — Explicit public API

### Why Module = Namespace?

**Consistency:** The namespace declaration defines the module:

- `namespace Collections` in all files → same module
- Enables multi-file organization with clear boundaries
- Aligns with `internal` access control

---

## Comparison with Other Languages

| Concept        | RazorForge/Suflae | C#                                  | Rust         | Java              | C++      |
|----------------|-------------------|-------------------------------------|--------------|-------------------|----------|
| File-only      | `private`         | `private` (file in partial classes) | `pub(self)`  | —                 | —        |
| Module/Package | `internal`        | `internal`                          | `pub(crate)` | `package-private` | —        |
| Public         | `public`          | `public`                            | `pub`        | `public`          | `public` |

---

## Summary

| Access Level    | Keyword    | Scope                 | Use Case                                  |
|-----------------|------------|-----------------------|-------------------------------------------|
| **File-only**   | `private`  | This file only        | Implementation details, internal state    |
| **Module-wide** | `internal` | Same namespace/module | Multi-file organization, module internals |
| **Global**      | `public`   | Everywhere            | Public API, exported functionality        |

**Design Principles:**

1. **Methods public by default** — Encourages clear, discoverable APIs
2. **Fields private by default** — Encourages encapsulation and information hiding
3. **Module = namespace** — Clear boundaries for multi-file organization
4. **Universal** — Same rules for entity, resident, record

## See Also

- [RazorForge Types](RazorForge-Types.md) - Type system overview
- [RazorForge Routines](RazorForge-Routines.md) - Extension methods and privacy
- [Suflae Types](Suflae-Types.md) - Suflae type declarations
