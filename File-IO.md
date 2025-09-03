# File I/O Operations

File I/O operations are separate from text manipulation to provide clear distinction between file system operations and
string handling.

## FileIO Modes

The `FileIO` enum defines the modes for file operations:

```razorforge
enum FileIO {
    Read,    # Open file for reading
    Write,   # Open file for writing (truncates existing)
    Append   # Open file for appending
}
```

## File Opening Syntax

Use the `using open!(filename, mode: FileIO.Mode)` syntax for safe file handling:

### Reading Files

```razorforge
# Read entire file content
using open!(''data.txt'', mode: FileIO.Read) as file {
    let content = file.read_all!()  # Crashes if not valid UTF-8
}

# Read with specific encoding
using open!(''old.txt'', mode: FileIO.Read, encoding: CP949) as file {
    let content = file.read_all!()
}

# Read line by line
using open!(''input.txt'', mode: FileIO.Read) as file {
    while let line = file.read_line!() {
        process(line)
    }
}
```

### Writing Files

```razorforge
# Write text to file (overwrites existing)
using open!(''output.txt'', mode: FileIO.Write) as file {
    file.write!(''Hello, world!'')
}

# Write with explicit encoding
using open!(''legacy.txt'', mode: FileIO.Write, encoding: CP949) as file {
    file.write!(text)
}
```

### Appending to Files

```razorforge
# Append to existing file
using open!(''log.txt'', mode: FileIO.Append) as file {
    file.write!(''New log entry\n'')
}
```

## Binary File Operations

For binary data, use byte operations:

```razorforge
# Read binary data
using open!(''data.bin'', mode: FileIO.Read) as file {
    let bytes = file.read_bytes!(1024)  # Read up to 1024 bytes
}

# Write binary data
using open!(''output.bin'', mode: FileIO.Write) as file {
    file.write_bytes!(byte_data)
}
```

## Error Handling

File operations use the `!` suffix to indicate they can crash. For non-crashing alternatives:

```razorforge
# Using try-catch for error handling
try {
    using open!(''might_not_exist.txt'', mode: FileIO.Read) as file {
        let content = file.read_all!()
        process(content)
    }
} catch FileNotFoundError {
    handle_missing_file()
} catch IOError as e {
    handle_io_error(e)
}

# Using optional return values (safer alternative)
match try_open(''uncertain.txt'', mode: FileIO.Read) {
    is Error error => handle_error(error)
    _ => {
        let content = file.read_all()
        process(content)
    }
}
```

## Cake Simplifications

In Cake, file I/O is even simpler:

```cake
# Read file
using open(''data.txt'', mode: FileIO.Read) as file:
    let content = file.read_all()

# Write file  
using open(''output.txt'', mode: FileIO.Write) as file:
    file.write(''Hello from Cake!'')

# Append to file
using open(''log.txt'', mode: FileIO.Append) as file:
    file.write(''Log entry\n'')
```

## File System Operations

Beyond file I/O, additional file system operations:

```razorforge
import fs

# Check file existence
if fs.exists(''file.txt'') {
    process_file()
}

# Create directory
fs.create_dir!(''new_folder'')

# List directory contents
let entries = fs.list_dir!(''./'')

# Copy and move files
fs.copy!(''source.txt'', ''dest.txt'')
fs.move!(''old.txt'', ''new.txt'')

# Delete files
fs.remove!(''unwanted.txt'')
```

## Best Practices

1. **Always use `using` blocks** for automatic resource cleanup
2. **Handle encoding explicitly** when working with non-UTF-8 files
3. **Use appropriate file modes** - don't use Write when you mean Append
4. **Consider error handling** - file operations can fail
5. **Separate file I/O from text manipulation** - don't mix concerns

## Performance Considerations

| Operation        | Performance | Memory Usage | Notes                         |
|------------------|-------------|--------------|-------------------------------|
| `read_all!()`    | Fast        | High         | Loads entire file into memory |
| `read_line!()`   | Moderate    | Low          | Streams line by line          |
| `read_bytes!(n)` | Fast        | Fixed        | Fixed buffer size             |
| Buffered writes  | Fast        | Moderate     | Batches multiple writes       |

For large files, prefer streaming operations over loading everything into memory at once.