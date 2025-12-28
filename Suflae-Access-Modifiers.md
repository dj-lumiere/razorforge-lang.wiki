# Access Modifiers in Suflae

## Overview

Suflae provides a precise three-level access control system with fine-grained getter/setter control. Access modifiers
control who can access fields, methods, and types.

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

## Complete Example: Game Character System

A complete example showing all access levels working together across multiple files.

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
    public var is_alive: Bool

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

```suflae
# File: game/Character.sf
namespace game

public entity Character:
    private var status_effects: List<StatusEffect>
    internal var current_hp: Integer
    public var is_alive: Bool
```

```suflae
# File: game/Character.Render.sf
namespace game  # ✅ SAME module

# Extension method in same module
public routine Character.render_health_bar():
    # me.status_effects  # ❌ CE: private is file-only
    me.current_hp        # ✅ OK: internal accessible in same module
    me.is_alive          # ✅ OK: public
    draw_bar(me.current_hp)
```

```suflae
# File: myapp/character_helpers.sf
namespace myapp  # ❌ DIFFERENT module

import game/Character

# Extension method in different module
public routine Character.display_status():
    # me.status_effects  # ❌ CE: private
    # me.current_hp      # ❌ CE: internal not accessible
    me.is_alive          # ✅ OK: public
    show(if me.is_alive then "Alive" else "Dead")
```

**Key Rules:**

- **`private`** — Never accessible outside declaring file
- **`internal`** — Accessible in same module (namespace)
- **`public`** — Always accessible

---

## Default Access Levels

If no access modifier is specified:

| Context                           | Default Access |
|-----------------------------------|----------------|
| Type declaration (entity, record) | `public`       |
| Field inside type                 | `public`       |
| Method (routine TypeName.method)  | `public`       |
| Top-level routine                 | `public`       |

---

## Getter/Setter Access Control

Suflae supports fine-grained access control for field getters and setters, similar to Swift's `private(set)` syntax.

### Syntax

```suflae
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

```suflae
public entity List<T>:
    # Public read, private write (most common pattern)
    public private(set) var count: Integer

    # Module read, private write
    internal private(set) var version: Integer

    # Public read, module write (allows same-module optimization)
    public internal(set) var capacity: Integer

    # Fully public (mutable)
    public var name: Text

    # Fully private
    private var buffer: List<T>
```

### Validation Rules

**Valid combinations** follow the hierarchy `private < internal < public`:

```suflae
# ✅ Valid: Setter is more restrictive than getter
public private(set) var x: Integer      # public read, private write
public internal(set) var y: Integer     # public read, internal write
internal private(set) var z: Integer    # internal read, private write
```

**Invalid combinations** violate the hierarchy:

```suflae
# ❌ CE: Setter cannot be less restrictive than getter
private public(set) var x: Integer      # ❌ Compile Error
private internal(set) var y: Integer    # ❌ Compile Error
internal public(set) var z: Integer     # ❌ Compile Error
```

### Common Patterns

#### Pattern 1: Public Counter (Read-Only from Outside)

```suflae
public entity Database:
    # Users can read count, but only internal code can modify
    public private(set) var connection_count: Integer

routine Database.connect():
    me.connection_count = me.connection_count + 1  # ✅ OK: same file

# Usage
let db = Database()
show(db.connection_count)  # ✅ OK: public read
db.connection_count = 5    # ❌ CE: setter is private
```

#### Pattern 2: Module-Internal State with Public Read

```suflae
# File: game/Player.sf
namespace game

public entity Player:
    # External code can read, same module can write
    public internal(set) var score: Integer
    internal private(set) var combo_multiplier: Integer  # Module read, private write

# File: game/Player.Scoring.sf
namespace game

routine Player.add_points(base: Integer):
    me.score = me.score + base * me.combo_multiplier  # ✅ OK: same module
    # me.combo_multiplier = 5  # ❌ CE: setter is private (different file)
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
4. **Universal** — Same rules for entity and record

## See Also

- [Suflae Data Types](Suflae-Data-Types.md) - Type system overview
- [Suflae Routines](Suflae-Routines.md) - Extension methods and privacy
- [RazorForge Access Modifiers](RazorForge-Access-Modifiers.md) - RazorForge version
