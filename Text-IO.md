# Text Handling

## Core Types

### Letter Types

#### Letter

A single Unicode codepoint. The actual storage size varies by suffix:

- **Letter8**: 8-bit character (ASCII/extended ASCII)
- **Letter16**: 16-bit character (BMP characters)
- **Letter**: Alias that defaults to the appropriate size for the language context (32-bit)

```razorforge
let a: Letter = 'A'      # Latin letter
let emoji: Letter = '😀'  # Emoji (single codepoint)
let cjk: Letter = '中'   # CJK character

# Explicit sizing
let ascii: Letter8 = l8'A'
let bmp: Letter16 = l16'中'
```

### Text Types

#### Text = List<Letter>

**Text is simply a mutable list of letters.** No special string type - it's just a regular collection.

- **RazorForge**: `Text` is `List<Letter8>` (UTF-8 compatible)
- **Cake**: `Text` is `List<Letter32>` (for simplicity and O(1) access)

```razorforge
let message = "Hello, 世界!"  # Creates List<Letter8> in RazorForge
let multiline = "This is
a multiline
text" # It supports multiline by default!

# Text is mutable like any list
message[0] = 'h'  # Now "hello, 世界!"
message.append('!')  # Now "hello, 世界!!"
message.insert(5, ',')  # Insert at position
```

#### Text8 = List<Letter8>

8-bit text, primarily UTF-8 but also supports legacy encodings.

```razorforge
let utf8 = t8"Hello, 世界!"        # List<Letter8>
let ascii = t8"Hello"              # ASCII/Latin-1
# Since it's just a list, you can modify it
utf8[0] = l8'h'  # Now "hello, 世界!"
```

#### Text16 = List<Letter16>

16-bit text for Windows interop and Asian encodings.

```razorforge
let utf16 = t16"Hello"
utf16.append(l16'!')  # Append a 16-bit character
```

#### Text32 = List<Letter32>

32-bit text (UTF-32) for O(1) character access.

```razorforge
let indexed = t32"Hello"
indexed[2] = 'L'  # O(1) access and modification
```

#### Language-Specific Defaults

- **RazorForge**:
    - `"text"` → `List<Letter8>` (UTF-8 compatible, memory efficient)
- **Cake**:
    - `"text"` → `List<Letter32>` (UTF-32, simpler indexing)

## String Literals

```razorforge
# Text literals (creates List<Letter>)
let text = "Hello, world!"         # List<Letter8> in RazorForge
let raw = r"C:\Users\path"         # Raw text (no escapes)
let formatted = f"Value: {x}"      # String interpolation

# Specific encodings
let text8 = t8"ASCII only"        # List<Letter8>
let text16 = t16"한글"             # List<Letter16>
let text32 = t32"😀🎉"            # List<Letter32>

# Character literals
let letter = 'A'                    # Single character
let unicode = '\u00FF'              # Unicode escape (\uXX for 8-bit)
let unicode16 = '\u1234'            # Unicode escape (\uXXXX for 16-bit)
let unicode32 = '\u12345678'        # Unicode escape (\uXXXXXXXX for 32-bit)
let letter8 = l8'A'
let letter16 = l16'A'
```

## Common Operations

Since text is just `List<Letter>`, all list operations work:

### Basic List Operations

```razorforge
let text = "Hello"  # List<Letter8>

# Indexing and modification
text[0] = l8'h'     # "hello"
let first = text[0] # Get first letter

# Length
let len = text.length()

# Appending
text.append(l8'!')  # "hello!"

# Inserting
text.insert(5, l8',')  # "hello,!"

# Slicing
let sub = text[1..4]  # "ell" (creates new list)

# Iteration (it's just a list!)
for letter in text {
    process(letter)
}
```

### Conversion Between Types

```razorforge
# Convert between encodings (creates new lists)
let utf8 = "Hello"         # List<Letter8>
let utf16 = utf8.to_text16()  # List<Letter16>
let utf32 = utf8.to_text32()  # List<Letter32>

# Explicit encoding
let legacy = text.encode(encoding: CP949)
```

### Letter Operations

```razorforge
let letter: Letter = 'A'

# Don't allow arithmetic (prevents bugs)
# letter + 1  # ERROR: Can't add to letters

# Use explicit navigation
let next = letter.skip(1)      # 'B'
let prev = letter.rewind(1)    # '@'

# Or work with codepoints
let code = letter.codepoint()      # 65u32
let new_letter = Letter(code + 1)  # Explicit
```

### Text Building and Manipulation

Since text is just a list, building is straightforward:

```razorforge
# Building texts (just list operations)
var text = List<Letter8>()
text.extend("Hello")    # Append all letters from "Hello"
text.append(l8' ')
text.extend("World")

# In-place modification
text[6] = l8'U'  # Changes "World" to "Uorld"
text[7..11] = "niverse"  # Changes "Uorld" to "Universe"

# Use f-texts for formatted building
let name = "Alice"
let age = 30
let message = f"User {name} is {age} years old"  # Creates List<Letter>

# Concatenation (list concatenation)
let result = "Hello" + " " + "World"  # List concatenation
```

### Writing Files

```razorforge
# Default: writes UTF-8
write_file("output.txt", text)

# Explicit encoding for legacy systems
write_file("legacy.txt", text.encode(CP949))

# For Cake: even simpler
write_file("output.txt", message)  # Always UTF-8
```

## Internationalization Readiness

### What's Supported

- ✅ **Full Unicode Support**: All text types handle Unicode correctly
- ✅ **Encoding Flexibility**: Can work with legacy encodings when needed
- ✅ **Proper Character Boundaries**: No breaking in middle of grapheme clusters
- ✅ **Memory Efficient**: UTF-8 by default (same as web standards)
- ✅ **Explicit Operations**: No hidden encoding conversions
- ✅ **Mutable by Default**: Text can be modified in-place like any list

### What's Not Built-In

- ❌ **Locale-Specific Formatting**: Number/date formatting per culture
- ❌ **Collation**: Culture-aware sorting
- ❌ **Text Shaping**: Complex script rendering (Arabic, Devanagari)
- ❌ **Normalization**: Unicode normalization forms (NFC, NFD)
- ❌ **Grapheme Clustering**: Single Letter may not be single visible character

### I18n Best Practices

```razorforge
# Store all user-facing text as UTF-8
let message = "Hello, 世界!"  # List<Letter8>

# Use resource files for translations
import i18n/messages
let localized = messages.get("welcome", locale: "ja-JP")

# Don't assume character width
# 'A' is 1 column, '中' is 2 columns, '👨‍👩‍👧‍👦' is 1 grapheme cluster

# For display width, use proper libraries
import text/display
let width = display.width(text)  # Handles wide chars, combining marks
```

### Formatting for I18n

```razorforge
# Don't hardcode formats
# Bad
let price = f"{amount} dollars"

# Good - use formatting library
import formatting/locale
let price = locale.format_currency(amount, "USD")

# Dates
let date_str = locale.format_date(date, style: Short)

# Numbers
let num_str = locale.format_number(1234.56)
# US: "1,234.56"
# DE: "1.234,56"
```

## Cake Simplifications

In Cake, text handling is even simpler:

```cake
# Just use text - always List<Letter32>
let message = "Hello, 世界!"

# Automatic conversion from literals
let greeting = "Hello"  # Automatically List<Letter32>

# Since it's a list, all list operations work
message[0] = 'h'  # "hello, 世界!" (uses Letter which is 32-bit in Cake)
message.append('!')
```

## Performance Considerations

| Operation         | Text (UTF-8)* | Text8   | Text16  | Text32  |
|-------------------|---------------|---------|---------|---------|
| Memory per ASCII  | 1 byte        | 1 byte  | 2 bytes | 4 bytes |
| Memory per CJK    | 3 bytes       | N/A     | 2 bytes | 4 bytes |
| Indexing          | O(1)          | O(1)    | O(1)    | O(1)    |
| Modification      | O(1)          | O(1)    | O(1)    | O(1)    |
| Iteration         | O(n)          | O(n)    | O(n)    | O(n)    |
| Web compatibility | Native        | Convert | Convert | Convert |

* this is true for RazorForge. In cake, Text == Text32.

Since text is just a list, you get all the performance characteristics of the underlying list implementation.

## Text Literals

Both languages use double quotes for texts:

- Regular texts: `"text"`
- Raw texts: `r"raw"`
- Format texts: `f"formatted {expr}"` (f prefix required)

Both languages use single quotes for letters:

- Letter: `'A'` (single character)
- Unicode escapes:
    - 8-bit: `l8'\uXX'` (2 hex digits)
    - 16-bit: `l16'\uXXXX'` (4 hex digits)
    - 32-bit: `'\uXXXXXXXX'` (8 hex digits)

RazorForge specific:

- Text8: `t8"text"`
- Text16: `t16"text"`
- Text32: `t32"text"`

## Key Insight: Text = List<Letter>

The fundamental insight is that **text is not a special type** - it's just a regular list of letters. This means:

- All list operations work on text
- Text is mutable by default
- No special string manipulation APIs needed
- Concatenation is just list concatenation
- Slicing works like list slicing
- You can use all existing list algorithms on text

This design removes the complexity of having separate string and list types, making the language more consistent and
easier to learn.