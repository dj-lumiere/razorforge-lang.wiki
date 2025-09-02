# Text and I/O

# Text and String Handling

## Core Types

### Letter

A single Unicode codepoint, stored as a 32-bit value.

```razorforge
let a: Letter = 'A'      # Latin letter
let emoji: Letter = '😀'  # Emoji (single codepoint)
let cjk: Letter = '中'   # CJK character
```

### Text

UTF-8 encoded text, the default string type. Memory efficient with variable-width encoding.

```razorforge
let message = Text(''Hello, 世界!'')  # UTF-8 by default
let multiline = ''This is
a multiline
string'' # It supports multiline by default!
```

### Text8

Fixed 8-bit encoding for legacy systems and specific protocols.

```razorforge
let ascii = Text8(''Hello'')              # ASCII/Latin-1
let cp437 = Text8(data, encoding: CP437)  # DOS encoding
```

### Text16

Fixed 16-bit encoding for Windows interop and Asian encodings.

```razorforge
let utf16 = Text16(''Hello'', encoding: UTF16)
let korean = Text16(data, encoding: CP949)
let japanese = Text16(data, encoding: ShiftJIS)
```

### Text32

Fixed 32-bit encoding for O(1) character access.

```razorforge
let indexed = Text32(''Hello'')
let third_char = indexed[2]  # O(1) access
```

## String Literals

```razorforge
# Text literals (UTF-8)
let text = ''Hello, world!''         # Regular text
let raw = r''C:\Users\path''         # Raw string (no escapes)
let formatted = f''Value: {x}''      # String interpolation

# Specific encodings
let text8 = t8''ASCII only''        # Text8 literal
let text16 = t16''한글''             # Text16 literal
let text32 = t32''😀🎉''            # Text32 literal

# Byte strings
let bytes = b''Hello\xFF''          # Byte literal

# Character literals
let letter = 'A'                    # Single character
let unicode = '\u{1F600}'           # Unicode escape
```

## Common Operations

### Conversion Between Types

```razorforge
# Convert to list of letters (codepoints)
let text = Text(''Hello 世界'')
let letters: List<Letter> = text.letters()

# Convert between encodings
let utf8 = Text(''Hello'')
let utf16 = utf8.text16()
let ascii = utf8.text8()  # May lead to unexpected letter splitting.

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

For efficient text building, use `Editable` - a rewritable text builder that is essentially `List<Letter>` and supports
rewriting and appending:

```razorforge
# Building strings efficiently with Editable (which is List<Letter>)
var text = Editable()
text.append(''Hello'')
text.append('' '')
text.append(''World'')

# Rewrite parts of the text
text.rewrite(6, 11, ''Universe'')  # Changes "World" to "Universe"

# Use f-strings for formatted building
let name = ''Alice''
let age = 30
var formatted = Editable()
formatted.append(f''User: {name}'')
formatted.append(''\n'')  # Add newline
formatted.append(f''Age: {age}'')

# Convert to read-only Text when done
let final_text: Text = formatted.text()

# Direct string interpolation (creates Text directly)
let message = f''User {name} is {age} years old''

# Iteration (since Editable is List<Letter>)
for letter in text {
    process(letter)
}
```

## I/O with Encodings

### Reading Files

```razorforge
# Default: assumes UTF-8
let content = read_file(''data.txt'')  # Crashes if not valid UTF-8

# Explicit encoding for legacy files
let legacy = read_file(''old.txt'', encoding: CP949)

# Binary read then decode
let bytes = read_bytes(''data.bin'')
let text = Text(bytes, encoding: Latin1)
```

### Writing Files

```razorforge
# Default: writes UTF-8
write_file(''output.txt'', text)

# Explicit encoding for legacy systems
write_file(''legacy.txt'', text.encode(CP949))

# For Cake: even simpler
write_file(''output.txt'', message)  # Always UTF-8
```

## Internationalization Readiness

### What's Supported

- ✅ **Full Unicode Support**: All text types handle Unicode correctly
- ✅ **Encoding Flexibility**: Can work with legacy encodings when needed
- ✅ **Proper Character Boundaries**: No breaking in middle of grapheme clusters
- ✅ **Memory Efficient**: UTF-8 by default (same as web standards)
- ✅ **Explicit Operations**: No hidden encoding conversions

### What's Not Built-In

- ❌ **Locale-Specific Formatting**: Number/date formatting per culture
- ❌ **Collation**: Culture-aware sorting
- ❌ **Text Shaping**: Complex script rendering (Arabic, Devanagari)
- ❌ **Normalization**: Unicode normalization forms (NFC, NFD)
- ❌ **Grapheme Clustering**: Single Letter may not be single visible character

### I18n Best Practices

```razorforge
# Store all user-facing text as UTF-8
let message = Text(''Hello, 世界!'')

# Use resource files for translations
import i18n/messages
let localized = messages.get(''welcome'', locale: ''ja-JP'')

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
let price = f''{amount} dollars''

# Good - use formatting library
import formatting/locale
let price = locale.format_currency(amount, ''USD'')

# Dates
let date_str = locale.format_date(date, style: Short)

# Numbers
let num_str = locale.format_number(1234.56)
# US: ''1,234.56''
# DE: ''1.234,56''
```

## Cake Simplifications

In Cake, text handling is even simpler:

```cake
# Just use Text - always UTF-8
let message = Text(''Hello, 世界!'')

# Automatic conversion from literals
let greeting = ''Hello''  # Automatically Text

# List of letters when needed
let letters = message.letters()

# No encoding complexity exposed
let content = read_file(''data.txt'')  # UTF-8 or crash
write_file(''output.txt'', content)    # Always UTF-8
```

## Performance Considerations

| Operation         | Text (UTF-8) | Text8   | Text16  | Text32  |
|-------------------|--------------|---------|---------|---------|
| Memory per ASCII  | 1 byte       | 1 byte  | 2 bytes | 4 bytes |
| Memory per CJK    | 3 bytes      | N/A     | 2 bytes | 4 bytes |
| Indexing          | O(n)         | O(1)    | O(1)*   | O(1)    |
| Iteration         | O(n)         | O(n)    | O(n)    | O(n)    |
| Web compatibility | Native       | Convert | Convert | Convert |

*Text16 is O(1) for BMP characters, O(n) for surrogate pairs

## Text Literals

Both languages use two single quotes for texts:

- Regular texts: `''text''`
- Raw texts: `r''raw''`
- Format texts: `f''formatted {expr}''` (f prefix required)

Both languages use one single quotes for letters:

- Letter: `'A'` (single character)
- Unicode escapes: `'\uXXXX'` (4-byte), `'\UXXXXXXXX'` (8-byte)

RazorForge specific:

- Text8: `t8''text''`
- Text16: `t16''text''`
- Text32: `t32''text''`
- Bytes: `b''\x48\x65''`

## I/O Operations

### Cake I/O

```cake
import io/{write, read_line}
import fs/{read_file, write_file}

recipe main():
    # Console I/O
    write(''Enter your name:'')
    let name = read_line()
    
    # File I/O
    let content = read_file(''input.txt'')
    unless content:
        write(''Failed to read file'')
        return
    
    write_file(''output.txt'', content.upper())
```

### RazorForge I/O

```razorforge
import io/{write, read_line}
import fs/{read_file!, write_file!}

func main() {
    # Console I/O
    write(''Enter your name:'')
    let name = read_line()
    
    # File I/O with ! (can crash)
    let content = read_file!(''input.txt'')
    write_file!(''output.txt'', content.to_upper())
}
```