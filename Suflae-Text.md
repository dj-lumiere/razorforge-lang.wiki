# Text Handling in Suflae

## Core Types

| Type         | Description                   |
|:-------------|:------------------------------|
| `Letter`     | 32-bit Unicode codepoint      |
| `Text`       | Immutable Unicode text        |
| `TextBuffer` | Mutable Unicode text buffer   |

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
let substring = message[0 to 5]     # Subsequence by index range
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

buffer.append('H')
buffer.extend("ello, World!")
buffer[0] = 'h'  # OK: TextBuffer is mutable
```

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

## Escape Sequences

### Common Escapes

| Escape | Meaning          |
|--------|------------------|
| `\\`   | Backslash        |
| `\'`   | Single quote     |
| `\"`   | Double quote     |
| `\n`   | Newline          |
| `\r`   | Carriage return  |
| `\t`   | Tab              |
| `\0`   | Null             |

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

# Indexing (read-only)
let first = text[0]  # Get first Letter
# text[0] = 'h'  # ERROR: Text is immutable

# Length
let len = text.count

# Subsequence by index range
let sub = text[1 to 4]  # "ell"

# Concatenation (creates new Text)
let result = text + ", World!"

# Iteration
for letter in text:
    process(letter)
```

### TextBuffer Operations (Mutable)

```suflae
let buffer: TextBuffer = TextBuffer()

# Appending
buffer.append('H')       # Add single letter
buffer.extend("ello!")   # Add multiple letters

# Indexing and modification
buffer[0] = 'h'          # Modify in place
let first = buffer[0]    # Get first letter

# Inserting
buffer.insert(5, ',')    # Insert at position

# Length
let len = buffer.count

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
let mutable = immutable.to_buffer()  # TextBuffer
let back_to_text = mutable.to_text() # Text
```

---

## Text Building

```suflae
# Building mutable text with TextBuffer
let buffer: TextBuffer = TextBuffer()
buffer.extend("Hello")
buffer.append(' ')
buffer.extend("World")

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
buffer.extend("Hello, World!")
write_file("output.txt", buffer.to_text())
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
|--------------|-------------------|----------|
| `Text`       | 4 bytes (Letter)  | O(1)     |
| `TextBuffer` | 4 bytes (Letter)  | O(1)     |

**Recommendation:**

- Use `Text`/`TextBuffer` for text processing (Unicode, O(1) character indexing)
- Use `Bytes`/`BytesBuffer` for binary data (see [Suflae-Bytes](Suflae-Bytes.md))

---

## Type Summary

| Type         | Mutable | Use Case                    |
|--------------|---------|------------------------------|
| `Text`       | No      | Default text, O(1) indexing  |
| `TextBuffer` | Yes     | Building/modifying text      |

**Character Type:**

| Type     | Size   | Purpose           |
|----------|--------|-------------------|
| `Letter` | 32-bit | Unicode codepoint |

---

**For raw binary data**, see [Suflae-Bytes](Suflae-Bytes.md).

**Note**: Suflae does not have fixed-size text types (`FixedText<N>`, `ValueText<N>`, etc.). For those, use RazorForge.
