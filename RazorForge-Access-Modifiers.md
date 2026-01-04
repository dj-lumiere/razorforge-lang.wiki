# Access Modifiers in RazorForge

## Overview

RazorForge provides a precise three-level access control system with fine-grained getter/setter control. Access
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

## Complete Example: Bank Account System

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
    internal var balance_cents: S64
    internal var overdraft_limit: S64

    # Public with private setter: Anyone can read, only this file can write
    public private(set) var account_number: Text
    public private(set) var holder_name: Text

    # Public: Anyone can read and write
    public var is_active: Bool
}

# Private helper - only this file
private routine Account.log_transaction(amount: S64, desc: Text) {
    me.transaction_log.add_last(Transaction(
        amount: amount,
        description: desc,
        timestamp: now()
    ))
}

# Public API
public routine Account.deposit(amount: S64) {
    me.balance_cents = me.balance_cents + amount
    me.log_transaction(amount, "Deposit")  # ✅ Can call private (same file)
}

public routine Account.withdraw!(amount: S64) {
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
internal routine Account.calculate_interest() -> S64 {
    # ✅ Can access internal fields (same module)
    if me.balance_cents > 0 {
        return me.balance_cents * 5 / 100  # 5% interest
    }
    return 0
}

public routine Account.apply_monthly_interest() {
    let interest = me.calculate_interest()  # ✅ Internal OK (same module)
    me.balance_cents = me.balance_cents + interest  # ✅ Internal OK

    # ❌ me.transaction_log.add_last(...)  # CE: private is file-only
    # ❌ me.log_transaction(...)       # CE: private routine is file-only
}

@readonly
public routine Account.is_overdrawn() -> Bool {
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
    internal var balance_cents: S64
    public var is_active: Bool
}
```

```razorforge
# File: banking/Account.Audit.rf
namespace banking  # ✅ SAME module

# Extension method in same module
public routine Account.audit_balance() -> Bool {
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

| Context                                     | Default Access |
|---------------------------------------------|----------------|
| Type declaration (entity, resident, record) | `public`       |
| Field inside type                           | `public`       |
| Method (routine TypeName.method_name)       | `public`       |
| Top-level routine                           | `public`       |

---

## Getter/Setter Access Control

RazorForge supports fine-grained access control for field getters and setters, similar to Swift's `private(set)` syntax.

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
    public private(set) var count: UAddr

    # Module read, private write
    internal private(set) var version: U32

    # Public read, module write (allows same-module optimization)
    public internal(set) var capacity: UAddr

    # Fully public (mutable)
    public var name: Text

    # Fully private
    private var buffer: Snatched<T>
}
```

### Validation Rules

**Valid combinations** follow the hierarchy `private < internal < public`:

```razorforge
# ✅ Valid: Setter is more restrictive than getter
public private(set) var x: S32      # public read, private write
public internal(set) var y: S32     # public read, internal write
internal private(set) var z: S32    # internal read, private write
```

**Invalid combinations** violate the hierarchy:

```razorforge
# ❌ CE: Setter cannot be less restrictive than getter
private public(set) var x: S32      # ❌ Compile Error
private internal(set) var y: S32    # ❌ Compile Error
internal public(set) var z: S32     # ❌ Compile Error
```

### Common Patterns

#### Pattern 1: Public Counter (Read-Only from Outside)

```razorforge
public entity Database {
    # Users can read count, but only internal code can modify
    public private(set) var connection_count: U32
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
    public internal(set) var credit_score: S32
    internal private(set) var risk_level: S32  # Module read, private write
}

# File: banking/Account.Risk.rf
namespace banking

routine Account.recalculate_risk() {
    me.credit_score = compute_score(me)  # ✅ OK: same module
    # me.risk_level = 5                  # ❌ CE: setter is private (different file)
}
```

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

- [RazorForge Data Types](RazorForge-Data-Types.md) - Type system overview
- [RazorForge Routines](RazorForge-Routines.md) - Extension methods and privacy
- [Suflae Access Modifiers](Suflae-Access-Modifiers.md) - Suflae version
