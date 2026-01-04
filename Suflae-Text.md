# Text Handling in Suflae

## Core Types

| Type         | Description                 |
|:-------------|:----------------------------|
| `Letter`     | 32-bit Unicode codepoint    |
| `Text`       | Immutable Unicode text      |
| `TextBuffer` | Mutable Unicode text buffer |

**For raw binary data**, see [Suflae-Bytes](Suflae-Bytes.md).

---

## Letter Type

`Letter` is a 32-bit Unicode codepoint (UTF-32), the fundamental unit of text.

**Important**: A `Letter` represents a single Unicode **codepoint**, not a grapheme cluster. This means a single visible
character (like an emoji with skin tone modifier) may be composed of multiple `Letter` values.

```suflae
let a: Letter = 'A'        # Latin letter (32-bit)
let emoji: Letter = '😀'   # Emoji (single codepoint)
let cjk: Letter = '中'     # CJK character
```

### Letter Operations

```suflae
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

## Text (Immutable)

**Text** is an immutable string type using 32-bit characters (UTF-32).

```suflae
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

**Characteristics:**

- **UTF-32 internally**: O(1) character indexing
- **Immutable**: Cannot be modified after creation
- **Dynamic capacity**: Size determined at creation
- **Entity semantics**: Shared references

---

## TextBuffer (Mutable)

**TextBuffer** is a mutable text buffer using 32-bit characters (UTF-32).

```suflae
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

**Characteristics:**

- **UTF-32 internally**: O(1) character indexing
- **Mutable**: Can be modified
- **Dynamic capacity**: Grows as needed
- **Entity semantics**: Shared references

---

## Text Literals

```suflae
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

```suflae
let name = "Alice"
let user = User(name: "Bob", age: 30)
let items = List<Integer>()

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

```suflae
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

```suflae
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

```suflae
# \uXXXXXXXX - Unicode codepoint escape (exactly 8 hex digits)
let letter: Letter = '\u00000041'        # 'A'
let emoji: Letter = '\u0001F600'         # 😀
let poop: Letter = '\u0001F4A9'          # 💩

let text: Text = "Hello \u00004E16\u0000754C"  # "Hello 世界"
```

---

## Common Operations

### Text Operations (Immutable)

```suflae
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
for letter in text:
    process(letter)
```

### TextBuffer Operations (Mutable)

```suflae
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
for letter in buffer:
    process(letter)
```

### Conversion

```suflae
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
```

---

## Text Building

```suflae
# Building mutable text with TextBuffer
let buffer: TextBuffer = TextBuffer()
buffer.add_all("Hello")
buffer.add_last(' ')
buffer.add_all("World")

# In-place modification (only with TextBuffer)
buffer[6] = 'U'  # Changes "World" to "Uorld"

# Immutable text concatenation
let name: Text = "Alice"
let age_str: Text = "30"
let message = f"User {name} is {age_str} years old"

# Concatenation (creates new Text)
let result: Text = "Hello" + " " + "World"
```

---

## Writing Files

```suflae
# Write Text to file (encodes as UTF-8)
let text: Text = "Hello, World!"
write_file("output.txt", text)

# Write TextBuffer to file
let buffer: TextBuffer = TextBuffer()
buffer.add_all("Hello, World!")
write_file("output.txt", buffer.Text())
```

---

## Internationalization

### Best Practices

```suflae
# Store all user-facing text as Text
let message: Text = "Hello, 世界!"

# Use resource files for translations
import i18n/messages
let localized = messages.get("welcome", locale: "ja-JP")

# Don't assume character width
# 'A' is 1 column, '中' is 2 columns, '👨‍👩‍👧‍👦' is 1 grapheme cluster

# For display width, use proper libraries
import text/display
let width = display.width(text)
```

---

## Performance Considerations

| Type         | Memory per element | Indexing |
|--------------|--------------------|----------|
| `Text`       | 4 bytes (Letter)   | O(1)     |
| `TextBuffer` | 4 bytes (Letter)   | O(1)     |

**Recommendation:**

- Use `Text`/`TextBuffer` for text processing (Unicode, O(1) character indexing)
- Use `Bytes`/`BytesBuffer` for binary data (see [Suflae-Bytes](Suflae-Bytes.md))

---

## Type Summary

| Type         | Mutable | Use Case                    |
|--------------|---------|-----------------------------|
| `Text`       | No      | Default text, O(1) indexing |
| `TextBuffer` | Yes     | Building/modifying text     |

**Character Type:**

| Type     | Size   | Purpose           |
|----------|--------|-------------------|
| `Letter` | 32-bit | Unicode codepoint |

---

**For raw binary data**, see [Suflae-Bytes](Suflae-Bytes.md).

**Note**: Suflae does not have fixed-size text types (`FixedText<N>`, `ValueText<N>`, etc.). For those, use RazorForge.
