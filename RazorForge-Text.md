# Text Handling in RazorForge

## Core Types

RazorForge provides text types organized by memory model:

| Type                 | Memory Model       | Capacity          | In-place mod. |
|:---------------------|:-------------------|:------------------|:--------------|
| `ValueText<N>`       | Record (value)     | Fixed `N` letters | Disallowed    |
| `FixedText<N>`       | Resident (bounded) | Up to `N` letters | Disallowed    |
| `FixedTextBuffer<N>` | Resident (bounded) | Up to `N` letters | Allowed       |
| `Text`               | Entity (dynamic)   | Growable          | Disallowed    |
| `TextBuffer`         | Entity (dynamic)   | Growable          | Allowed       |

**For raw binary data**, see [RazorForge-Bytes](RazorForge-Bytes.md).

---

## Letter Type

`Letter` is a 32-bit Unicode codepoint (UTF-32), the fundamental unit of text.

**Important**: A `Letter` represents a single Unicode **codepoint**, not a grapheme cluster. This means a single
visible character (like an emoji with skin tone modifier or a base character with combining diacritics) may be composed
of multiple `Letter` values. RazorForge does not support grapheme cluster separation.

```razorforge
let a: Letter = 'A'        # Latin letter (32-bit)
let emoji: Letter = '😀'   # Emoji (single codepoint)
let cjk: Letter = '中'     # CJK character
```

### Letter Operations

```razorforge
let ch: Letter = 'A'

# Don't allow arithmetic (prevents bugs)
# ch + 1  # ERROR: Can't add to letters

# Use explicit navigation
let next = ch.skip(1)      # 'B'
let prev = ch.rewind(1)    # '@'

# Or work with codepoints
let code = ch.codepoint()           # 65u32
let new_letter = Letter(code + 1)   # Explicit
```

---

## Entity Text Types (Dynamic)

### Text (Immutable)

**Text** is an immutable string type using 32-bit characters internally.

```razorforge
let message: Text = "Hello, 世界!"

# Text is immutable - these operations create NEW text values
let updated = message + "!"         # Concatenation creates new Text
let substring = message.slice(from: 0, to: 5).Text()  # Subsequence via slice
# message[0] = 'h'  # ERROR: Text is immutable

# Multiline support
let multiline: Text = "This is
a multiline
text"
```

**Use Cases:**

- Immutable strings that won't change
- String literals and constants
- Functional-style text processing
- When you need to share text without mutation concerns

**Characteristics:**

- **UTF-32 internally**: O(1) character indexing
- **Immutable**: Cannot be modified after creation
- **Dynamic capacity**: Size determined at creation
- **Entity semantics**: Shared references (use `share()`, `copy()`)

### TextBuffer (Mutable)

**TextBuffer** is a mutable text buffer using 32-bit characters.

```razorforge
let buffer: TextBuffer = TextBuffer()

buffer.add_last('H')
buffer.add_all("ello, World!")
buffer[0] = 'h'  # OK: TextBuffer is mutable (__setitem__!)
```

**Methods**:

| Method             | Parameters                     | Returns   | Description                                                  |
|--------------------|--------------------------------|-----------|--------------------------------------------------------------|
| `add_last`         | `letter: Letter`               | —         | Append single letter                                         |
| `add_first`        | `letter: Letter`               | —         | Prepend single letter                                        |
| `add`              | `at: UAddr, letter: Letter`    | —         | Insert letter at position                                    |
| `add_all`          | `text: Text`                   | —         | Append multiple letters                                      |
| `add_all`          | `at: UAddr, text: Text`        | —         | Insert multiple at position                                  |
| `remove_last!`     | —                              | `Letter`  | Remove from end (crashes if empty)                           |
| `remove_first!`    | —                              | `Letter`  | Remove from start (crashes if empty)                         |
| `remove!`          | `at: UAddr`                    | `Letter`  | Remove at position (crashes if out of bounds)                |
| `try_remove_last`  | —                              | `Letter?` | Safe remove from end                                         |
| `try_remove_first` | —                              | `Letter?` | Safe remove from start                                       |
| `try_remove`       | `at: UAddr`                    | `Letter?` | Safe remove at position                                      |
| `__getitem__!`     | `index: UAddr`                 | `Letter`  | Get letter via `[index]` (crashes if out of bounds)          |
| `__setitem__!`     | `index: UAddr, letter: Letter` | —         | Set letter via `[index] = letter` (crashes if out of bounds) |
| `try_getitem`      | `index: UAddr`                 | `Letter?` | Safe get                                                     |
| `try_setitem`      | `index: UAddr, letter: Letter` | `Bool?`   | Safe set                                                     |
| `count`            | —                              | `UAddr`   | Number of letters                                            |
| `is_empty`         | —                              | `Bool`    | Check if empty                                               |
| `clear`            | —                              | —         | Remove all letters                                           |

**Use Cases:**

- Building strings incrementally
- String manipulation and processing
- When you need mutable text operations
- Text parsing and tokenization

---

## Resident Text Types (Fixed-Size)

### FixedText<N> (Immutable)

Fixed-capacity immutable text with **resident semantics**.

```razorforge
let message: FixedText<64> = FixedText("Hello, World!")
show(message.count()) # 13
# Maximum 64 characters
```

**Use Cases:**

- Immutable global configuration strings
- Fixed-size constant text in embedded systems
- Real-time systems with bounded memory

### FixedTextBuffer<N> (Mutable)

Fixed-capacity mutable text buffer with **resident semantics**. Same API as TextBuffer but with `!` on add operations (
crash if full).

```razorforge
let buffer: FixedTextBuffer<64> = FixedTextBuffer()
buffer.add_all!("Hello")
buffer.add_all!(", World!")
# Maximum 64 characters
```

**Methods**: Same as `TextBuffer`, but add operations can crash if full:

- `add_last!`, `add_first!`, `add!`, `add_all!` - crash if capacity exceeded
- `try_add_last`, `try_add_first`, etc. - safe variants

---

## Record Text Types (Value Semantics)

### ValueText<N> (Immutable)

Fixed-size immutable text with **value semantics** (copied on assignment).

```razorforge
let name: ValueText<32> = "Alice"

# Value semantics - full copy on assignment
let copy = name   # Full copy, 32 characters x 32 bits
```

**Use Cases:**

- Small immutable text in records
- Network packet headers with fixed-size fields
- Variant payloads requiring fixed size
- Stack-allocated strings

---

## Text Literals

```razorforge
# Text literals (32-bit UTF-32)
let text: Text = "Hello, world!"

# Raw text (no escapes)
let raw: Text = r"C:\Users\path"

# Format text (interpolation)
let formatted: Text = f"Value: {x}"

# Character literals
let ch: Letter = 'A'       # 32-bit Unicode codepoint
```

---

## Text Interpolation (F-Text)

F-text allows embedding expressions inside text literals using `{}` placeholders.

### Allowed Expressions

F-text supports **Level 3** expressions: identifiers, field access, and method calls.

| Expression Type     | Allowed | Example                       |
|---------------------|---------|-------------------------------|
| Identifiers         | ✅       | `f"{name}"`                   |
| Field access        | ✅       | `f"{user.name}"`              |
| Method calls        | ✅       | `f"{list.count()}"`           |
| Operators           | ❌       | `f"{a + b}"` — CE             |
| Complex expressions | ❌       | `f"{if x > 0 then ...}"` — CE |

### Examples

```razorforge
let name = "Alice"
let user = User(name: "Bob", age: 30)
let items = List<S32>()

# ✅ Allowed
f"{name}"                    # Identifier
f"{user.name}"               # Field access
f"{user.age}"                # Field access
f"{items.count()}"           # Method call
f"Hello, {name.to_uppercase()}!"  # Method call

# ❌ Not allowed - use temp variables
# f"{a + b}"                 # CE: Operators not allowed
# f"{x * 2}"                 # CE: Operators not allowed
# f"{if active then "yes" else "no"}"  # CE: Complex expression
```

### Workaround for Complex Expressions

Use temporary variables for operators and complex logic:

```razorforge
# ❌ Not allowed
# f"Sum: {a + b}"
# f"Result: {x * y + z}"

# ✅ Use temp variables
let sum = a + b
let result = x * y + z
f"Sum: {sum}"
f"Result: {result}"

# ❌ Not allowed
# f"Status: {if active then "on" else "off"}"

# ✅ Use temp variable
let status = if active then "on" else "off"
f"Status: {status}"
```

### Literal Braces

Use `{{` and `}}` to insert literal brace characters:

```razorforge
# Literal braces
f"JSON: {{\"name\": \"{name}\"}}"   # JSON: {"name": "Alice"}
f"Set notation: {{1, 2, 3}}"        # Set notation: {1, 2, 3}
f"Mix: {{key: {value}}}"            # Mix: {key: 42}
```

### Rationale

- **Readability:** F-text should be readable at a glance
- **Parsing simplicity:** No operator precedence handling inside `{}`
- **Encourages clarity:** Complex logic belongs in named variables

## Escape Sequences

### Common Escapes

| Escape | Meaning         |
|--------|-----------------|
| `\\`   | Backslash       |
| `\'`   | Single quote    |
| `\"`   | Double quote    |
| `\n`   | Newline         |
| `\r`   | Carriage return |
| `\t`   | Tab             |
| `\0`   | Null            |

### Unicode Escape

```razorforge
# \uXXXXXXXX - Unicode codepoint escape (exactly 8 hex digits)
let letter: Letter = '\u00000041'        # 'A'
let emoji: Letter = '\u0001F600'         # 😀
let poop: Letter = '\u0001F4A9'          # 💩

let text: Text = "Hello \u00004E16\u0000754C"  # "Hello 世界"
```

---

## Common Operations

### Text Operations (Immutable)

```razorforge
let text: Text = "Hello"

# Indexing (read-only, crash if out of bounds)
let first = text[0]  # Get first Letter (__getitem__!)
# text[0] = 'h'  # ERROR: Text is immutable

# Length
let len = text.count()  # UAddr

# Subsequence via slice
let sub = text.slice(from: 1, to: 4).Text()  # "ell"

# Concatenation (creates new Text)
let result = text + ", World!"

# Iteration
for letter in text {
    process(letter)
}
```

### TextBuffer Operations (Mutable)

```razorforge
let buffer: TextBuffer = TextBuffer()

# Adding letters
buffer.add_last('H')       # Add single letter at end
buffer.add_all("ello!")    # Add multiple letters at end
buffer.add_first('!')      # Add at start
buffer.add(at: 5, ',')     # Insert at position

# Indexing and modification (crash if out of bounds)
buffer[0] = 'h'            # Modify in place (__setitem__!)
let first = buffer[0]      # Get first letter (__getitem__!)

# Removing (crash if empty/out of bounds)
let last = buffer.remove_last!()
let removed = buffer.remove!(at: 3)

# Safe variants
let maybe = buffer.try_getitem(100)
let ok = buffer.try_setitem(100, 'x')

# Length
let len = buffer.count()  # UAddr

# Iteration
for letter in buffer {
    process(letter)
}
```

### Conversion

```razorforge
# Text to Bytes (UTF-8 encoding)
let text: Text = "Hello"
let bytes = text.encode_utf8()   # Text -> Bytes (UTF-8 encoded)

# Bytes to Text (explicit UTF-8 decoding)
let data: Bytes = b"Hello"
let decoded = data.decode_utf8()        # Bytes -> Text (can fail if invalid UTF-8)
let lossy = data.decode_utf8_lossy()    # Replace invalid sequences with U+FFFD

# Convert between immutable and mutable
let immutable: Text = "Hello"
let mutable = immutable.TextBuffer()  # TextBuffer
let back_to_text = mutable.Text()     # Text

# UTF-16 conversion (for Windows FFI)
let utf16_data: List<U16> = text.to_utf16()

danger! {
    MessageBoxW(0, utf16_data.snatch(), ...)
}
```

---

## UTF-16 Handling

RazorForge does not have a first-class UTF-16 text type. UTF-16 is handled via conversion methods for Windows FFI:

```razorforge
let text: Text = "Hello Windows"

# Convert to U16 list for Windows API
let utf16: List<U16> = text.to_utf16()

danger! {
    # Pass to Windows API
    MessageBoxW(0, utf16.snatch(), caption.to_utf16().snatch(), 0)
}
```

**Rationale:**

- UTF-16 is a "worst of both worlds" encoding (variable width like UTF-8, but uses more memory)
- Most code doesn't need UTF-16 - only Windows FFI
- Conversion at boundaries keeps the type system simple

---

## Writing Files

```razorforge
# Write Text to file (encodes as UTF-8)
let text: Text = "Hello, World!"
write_file("output.txt", text)

# Explicit encoding for Text
write_file("output.txt", text, encoding: UTF8)   # Default
write_file("legacy.txt", text, encoding: CP949)  # Legacy encoding
```

---

## Internationalization

### What's Supported

- **Full Unicode Support**: All text types handle Unicode codepoints correctly
- **Encoding Flexibility**: Can convert to legacy encodings when needed
- **O(1) Indexing**: UTF-32 internal representation

### What's Not Built-In

- **Locale-Specific Formatting**: Number/date formatting per culture
- **Collation**: Culture-aware sorting
- **Text Shaping**: Complex script rendering (Arabic, Devanagari)
- **Normalization**: Unicode normalization forms (NFC, NFD)
- **Grapheme Cluster Separation**: Indexing works at codepoint level

### Best Practices

```razorforge
# Store all user-facing text as Text
let message: Text = "Hello, 世界!"

# Use resource files for translations
import i18n/messages
let localized = messages.get("welcome", locale: "ja-JP")

# For display width, use proper libraries
import text/display
let width = display.width(text)  # Handles wide chars
```

---

## Performance Considerations

| Type         | Memory per element | Indexing |
|--------------|--------------------|----------|
| `Text`       | 4 bytes (Letter)   | O(1)     |
| `TextBuffer` | 4 bytes (Letter)   | O(1)     |

**Recommendation:**

- Use `Text`/`TextBuffer` for text processing (Unicode, O(1) character indexing)
- Use `Bytes`/`BytesBuffer` for binary data (see [RazorForge-Bytes](RazorForge-Bytes.md))

---

## Type Summary

| Category     | Immutable      | Mutable              |
|--------------|----------------|----------------------|
| **Entity**   | `Text`         | `TextBuffer`         |
| **Resident** | `FixedText<N>` | `FixedTextBuffer<N>` |
| **Record**   | `ValueText<N>` | —                    |

**Character Type:**

| Type     | Size   | Purpose           |
|----------|--------|-------------------|
| `Letter` | 32-bit | Unicode codepoint |

---

**For raw binary data**, see [RazorForge-Bytes](RazorForge-Bytes.md).
