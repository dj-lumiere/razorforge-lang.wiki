# RazorForge Data Types: A Guide for Precision Programmers

The RazorForge type system is designed for **precision, control, and explicitness**. It provides a set of powerful,
specialized tools for modeling data, each with a clear purpose ("why"), a specific set of rules, and a designated home
in your program's memory.

Mastering these types is the key to writing sharp, performant, and safe systems-level code.

---

## The Five Data Types of RazorForge

| Keyword        | The "Why" (Intent)    | Semantics                   | Size    | Memory Space            |
|:---------------|:----------------------|:----------------------------|:--------|:------------------------|
| **`record`**   | Temporary **Values**  | Value (Copy)                | Fixed   | Mostly **`temporary`**  |
| **`resident`** | Permanent **Objects** | Reference (Share)           | Fixed   | Mostly **`persistent`** |
| **`entity`**   | Dynamic **Objects**   | Reference (Share)           | Dynamic | **`dynamic`**           |
| **`choice`**   | A set of **States**   | Enumeration                 | Fixed   | Mostly **`temporary`**  |
| **`variant`**  | A set of **Forms**    | Tagged Union of **Records** | Fixed   | Mostly **`temporary`**  |

---

## 1. `record`: The Brick (For Values)

* **The "Why":** For simple **values** where the content *is* the identity. Used for coordinates, math vectors, or small
  data packets that are cheap to copy.
* **The Rules:**
    * Has **value semantics**. Assignment copies the entire value.
    * Mostly lives in the **`temporary`** memory space (the stack), but `record` inside `entity` lives in `dynamic` and
      `record` inside `resident` lives in `persistent`.
    * Must have a **fixed size** known at compile time.
    * Can only contain other `record`s or primitives.

```razorforge
record Point { x: f32, y: f32 }

# Mutability is controlled by the binding
var p1 = Point(1.0, 2.0)
p1.x = 99.0 # Allowed because p1 is a 'var'.

let p2 = Point(0.0, 0.0)
# p2.x = 5.0 # COMPILE ERROR! Cannot mutate a 'let'-bound record.
````

-----

## 2\. `resident`: The Foundational Pillar (For Permanent Objects)

* **The "Why":** For defining **permanent, foundational objects** that serve as a stable cornerstone for your
  application's architecture (e.g., a global logger, a hardware driver interface, fixed-size collections).
* **The Rules:**
    * Has **reference semantics** (a stable identity and memory address).
    * Must have a **fixed size** known at compile time.
    * Can only contain `record`s, or other `resident`s. It **cannot** contain `entity`s.
    * It is the only reference type that can be a `global`, living in the **`persistent`** memory space.
    * Safe access requires a **Scope-Bound Resource Management (SBRM)** block (`using`).
    * **Memory location is context-dependent**:
        * Global `resident` → `persistent` space (intended primary use case)
        * Local `resident` → `dynamic` space (heap-allocated)
        * `resident` in `entity` → `dynamic` space (inline with entity)

<!-- end list -->

```razorforge
resident SystemLogger { ... }
global var logger = SystemLogger()

recipe do_work() {
    # To safely interact with a global resident, you must acquire a
    # temporary, exclusive handle. This is a compile-time enforced lock.
    using logger.hijack!() as handle {
        handle.log("System event occurred.")
    } # The "lock" is automatically released here.
}
```

**See Also**: [RazorForge Resident and Fixed Collections](RazorForge-Resident-and-Fixed-Collections.md) for detailed information about `resident` types and the fixed-size collections (`FixedList`, `FixedDict`, `FixedSet`, `FixedBitList`, `FixedDeque`) that use them.

-----

## 3\. `entity`: The Steel Beam (For Dynamic Objects)

* **The "Why":** For representing **complex objects with a dynamic lifetime and size**. This is your primary tool for
  building the stateful, runtime-managed parts of your program.
* **The Rules:**
    * Has **reference semantics**.
    * Its size can be **dynamic** (it can contain a `List`, `Dict`, etc.).
    * Lives in the **`dynamic`** memory space (the heap).
    * Follows the **Theatrical Memory Model**: all sharing and ownership transfers must be explicit. Simple assignment
      is a compile error.

<!-- end list -->

```razorforge
entity Document {
    title: Text 
}

let doc1 = Document("My Doc")
# let doc2 = doc1 # COMPILE ERROR! Must be explicit.
let doc2 = doc1.share!() # OK: Creates an explicit shared reference. Also, the doc1 is not linked to anything.
```

-----

## 4\. `choice`: The Switch (For States)

* **The "Why":** For modeling a value that can be one of a small, fixed set of simple, stateless **options**.
* **The Rules:** A simple enumeration of named states.

<!-- end list -->

```razorforge
choice FileAccess {
    READ,
    WRITE,
    READ_WRITE
}

let mode = FileAccess.READ
```

-----

## 5\. `variant`: The Shape-Shifter (For Forms)

* **The "Why":** For modeling a value that can take one of several different **structures** or **forms**, where each
  form can carry a different data payload.
* **The Rules:** A tagged union. The compiler enforces that you handle all possible forms. Also, the member of all
  the branches should be all `record`s, otherwise compile error.

<!-- end list -->

```razorforge
variant NetworkEvent {
    CONNECT(None),
    DISCONNECT(None),
    DATA_RECEIVED(payload: Chunk<u8, 1024>)
}

let event = NetworkEvent.DATA_RECEIVED(...)

when event {
    is NetworkEvent.CONNECT => show("Connected!"),
    is NetworkEvent.DATA_RECEIVED(p) => process_payload(p),
    is NetworkEvent.DISCONNECT => show("Disconnected.")
}
