# File I/O Operations

File I/O operations are separate from text manipulation to provide clear distinction between file system operations and
text handling.

## FileIO Modes

The `FileIO` choice defines the modes for file operations:

```razorforge
choice FileIO {
    READ    # Open file for reading
    WRITE   # Open file for writing (truncates existing)
    APPEND  # Open file for appending
}
```

## File Opening Syntax

Use the `using open!(filename, mode: FileIO.Mode)` syntax for safe file handling:

### Reading Files (Text by default)

Text input functions return `Text` (UTF-32) by default:

```razorforge
# Read entire file content as Text
using open!("data.txt", mode: READ) as file {
    let content = file.read_all()        # All content as Text
}

# Read line by line
using open!("input.txt", mode: READ) as file {
    for line in file.read_lines() {      # Iterator of Text lines
        process(line)
    }
}

# Read with specific encoding
using open!("old.txt", mode: READ, encoding: CP949) as file {
    let content = file.read_all()        # Decoded to Text
}

# Other text input functions
using open!("data.txt", mode: READ) as file {
    let line = file.read_line()          # Read one line as Text
    let word = file.read_word()          # Read one word as Text
    let chars = file.read_letters(10)    # Read 10 codepoints as Text
    let words = file.read_words()        # All words as List<Text>
}
```

### Reading Files (Bytes opt-in)

For raw binary input, use the explicit bytes variants:

```razorforge
# Read binary data
using open!("data.bin", mode: READ) as file {
    let raw = file.read_raw()            # All content as Bytes
    let chunk = file.read_bytes(1024)    # Read up to 1024 bytes
}
```

### Writing Files

Write methods are on the file stream object:

```razorforge
# Single value - static dispatch (optimized)
routine FileStream.write(value: Representable, sep: Text = " ", end: Text = "\n")

# Multiple values - dynamic dispatch via @erased
routine FileStream.write(values...: @erased Representable, sep: Text = " ", end: Text = "\n")
```

- `value` / `values...` — argument(s) that implement `Representable`
- `sep` — separator between values (default: space)
- `end` — string appended after all values (default: newline)

**Note:** Single-argument calls use static dispatch for better optimization. If you pass `Bytes`, it writes raw bytes directly.

```razorforge
# Write text to file (overwrites existing)
using open!("output.txt", mode: WRITE) as file {
    file.write("Hello, world!")                    # With newline
    file.write("No newline", end: "")              # Without newline
    file.write("a", "b", "c", sep: ", ")           # "a, b, c\n"
}

# Write with explicit encoding
using open!("legacy.txt", mode: WRITE, encoding: CP949) as file {
    file.write(text)
}

# Write binary data (pass Bytes, writes raw)
using open!("output.bin", mode: WRITE) as file {
    file.write(byte_data)                          # Bytes written directly
}
```

### Appending to Files

```razorforge
# Append to existing file
using open!("log.txt", mode: APPEND) as file {
    file.write("New log entry")
    file.write("Timestamp:", timestamp, sep: " ")
}
```

## Error Handling

File operations use the `!` suffix to indicate they can crash. For non-crashing alternatives:

```razorforge
# Using optional return values (safer alternative)
when check_open("uncertain.txt", mode: READ) {
    is Crashable error => handle_error(error)
    else file => using file {
        let content = file.read_all()
        process(content)
    }
}
```

## Suflae Usage

Suflae uses the same API:

```suflae
# Read file (returns Text)
using open("data.txt", mode: READ) as file:
    let content = file.read_all()
    let lines = file.read_lines()

# Read binary (returns Bytes)
using open("image.png", mode: READ) as file:
    let raw = file.read_raw()

# Write file
using open("output.txt", mode: WRITE) as file:
    file.write("Hello from Suflae!")
    file.write("a", "b", "c", sep: ", ")

# Append to file
using open("log.txt", mode: APPEND) as file:
    file.write("Log entry")
```

## File System Operations

Beyond file I/O, additional file system operations:

```razorforge
import fs

# Check file existence
if fs.exists("file.txt") {
    process_file()
}

# Create directory
fs.create_dir!("new_folder")

# List directory contents
let entries = fs.list_dir!("./")

# Copy and move files
fs.copy!("source.txt", "dest.txt")
fs.move!("old.txt", "new.txt")

# Delete files
fs.remove!("unwanted.txt")
```

## API Summary

### Input Functions (Text by default)

| Function               | Returns      | Description       |
|------------------------|--------------|-------------------|
| `file.read_all()`      | `Text`       | Read entire file  |
| `file.read_line()`     | `Text`       | Read one line     |
| `file.read_word()`     | `Text`       | Read one word     |
| `file.read_letters(n)` | `Text`       | Read n codepoints |
| `file.read_lines()`    | `List<Text>` | Read all lines    |
| `file.read_words()`    | `List<Text>` | Read all words    |

### Input Functions (Bytes opt-in)

| Function             | Returns | Description               |
|----------------------|---------|---------------------------|
| `file.read_raw()`    | `Bytes` | Read entire file as bytes |
| `file.read_bytes(n)` | `Bytes` | Read up to n bytes        |

### Output Functions

| Function                          | Dispatch | Description                          |
|-----------------------------------|----------|--------------------------------------|
| `file.write(value, sep, end)`     | Static   | Write single value (Text or Bytes)   |
| `file.write(values..., sep, end)` | Dynamic  | Write multiple values                |

**Note:** Passing `Bytes` to `write()` writes raw bytes directly.

## Best Practices

1. **Always use `using` blocks** for automatic resource cleanup
2. **Handle encoding explicitly** when working with non-UTF-8 files
3. **Use appropriate file modes**—don't use WRITE when you mean APPEND
4. **Consider error handling**—file operations can fail
5. **Use `read_*` for text, `read_raw`/`read_bytes` for binary**

## Performance Considerations

| Operation        | Performance | Memory Usage | Notes                         |
|------------------|-------------|--------------|-------------------------------|
| `read_all()`     | Fast        | High         | Loads entire file into memory |
| `read_line()`    | Moderate    | Low          | Streams line by line          |
| `read_lines()`   | Moderate    | Low          | Iterator, streams lazily      |
| `read_bytes(n)`  | Fast        | Fixed        | Fixed buffer size             |
| Buffered writes  | Fast        | Moderate     | Batches multiple writes       |

For large files, prefer streaming operations (`read_lines()`, `read_line()`) over loading everything into memory at once.
