# Cake Data Types: A Guide for Application Developers

Welcome to the world of Cake's data types. In Cake, everything is designed to be "sweet"—simple, safe, and productive.
The type system is built on three core concepts that allow you to model any part of your application with clarity and
confidence.

---

## The Three Data Types of Cake

| Keyword      | The "Why" (Intent)                                     | The "What" (Semantics)       | Analogy          |
|:-------------|:-------------------------------------------------------|:-----------------------------|:-----------------|
| **`record`** | For simple, disposable **values**.                     | Value Semantics (Copied)     | A **Brick**      |
| **`entity`** | For complex **objects** with a unique identity.        | Reference Semantics (Shared) | A **Steel Beam** |
| **`choice`** | For a value that represents one of several **states**. | Enumeration                  | A **Switch**     |

---

## 1. `record`: The Brick (For Values)

* **The "Why":** You use a `record` when you need to represent a simple **value**. It's a temporary piece of data whose
  identity *is* its content. Think of coordinates, colors, or configuration settings.
* **The Analogy:** A `record` is like a **brick**. It's a simple, self-contained unit. When you need another one, you
  make a copy. Changing one brick doesn't affect any other brick.

### Behavior in Cake

In Cake, `record`s are automatically copied on assignment. This makes your code predictable and prevents "spooky action
at a distance."

```cake
record Point:
    x: f32
    y: f32

let p1 = Point(10f32, 20f32)
let p2 = p1 # p2 is a complete, new COPY of p1.

# Mutating p2 does not affect p1.
p2.x = 99f32

show(p1.x) # Output: 10
````

### Key Rules

* Has **value semantics** (always copied).
* Its size is fixed.
* Can only contain other `record`s or primitive types.

-----

## 2\. `entity`: The Steel Beam (For Objects)

* **The "Why":** You use an `entity` when you need to represent a **complex object with a unique identity** that
  persists over time and can be shared across your application. Think of a `User`, a `Document`, or a
  `NetworkConnection`.
* **The Analogy:** An `entity` is like a **steel beam** in a building. It's a unique, structural component. Different
  parts of the building can connect to the same beam, and if the beam is painted, everyone sees the change.

### Behavior in Cake

Cake makes sharing `entity`s effortless and safe. When you assign an `entity`, you are automatically creating a new *
*shared reference** to the original object. The memory is managed for you by Cake's automatic reference counting (ARC)
and garbage collector (GC).

```cake
entity User:
    name: Text

let u1 = User("Alice")

# This automatically creates a new shared reference. u1 and u2 now
# both point to the exact same User object.
let u2 = u1

# Mutating the object through one reference is visible to all others.
u2.name = "Alice Smith"

show(u1.name) # Output: "Alice Smith"
```

### Key Rules

* Has **reference semantics** (always shared).
* Its size can be dynamic.
* Can contain any other type, including `List`s, `Dict`s, and other `entity`s.

-----

## 3\. `choice`: The Switch (For States)

* **The "Why":** You use a `choice` when a value can be one of a small, fixed set of **states** or options. Think of
  application status, user roles, or event types.
* **The Analogy:** A `choice` is like a **light switch**. It can only be in one of a few defined positions (`On`, `Off`,
  `Dimmed`).

### Behavior in Cake

A `choice` is a simple value type used for clarity and type safety. It prevents you from accidentally using an invalid
state.

```cake
choice AppStatus:
    LOADING,
    RUNNING,
    PAUSED,
    ERROR

var current_status = AppStatus.LOADING

# ... later ...
current_status = AppStatus.RUNNING

# 'when' expressions are perfect for handling choices.
when current_status:
    is AppStatus.LOADING => show("Please wait..."),
    is AppStatus.RUNNING => show("Welcome!"),
    else => alert("An error occurred.")
```

### Key Rules

* Represents a selection from a finite set of named states.
* Makes your code self-documenting and safe.

This simple, three-part system provides all the tools you need to build any Cake application, from a simple script to a
complex web service, with a focus on clarity, safety, and developer happiness.
