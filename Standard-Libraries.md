# Standard Library Reference

## Overview

RazorForge and Suflae share a comprehensive standard library designed for modern application development. Both languages
have access to the same modules, with some Suflae-specific concurrency features and RazorForge-specific systems
programming features.

## Implementation Strategy

The standard library leverages battle-tested external libraries via FFI:

- **JSON**: simdjson or yyjson
- **CSV**: libcsv
- **Regex**: PCRE2
- **Compression**: zlib, libbz2, liblzma, libarchive
- **Crypto**: OpenSSL or libsodium
- **HTTP**: libcurl (client), libevent (server)
- **Database**: libsqlite3
- **Numeric**: MPFR/libtommath (arbitrary precision), Intel DFP (decimal float)
- **GC**: Boehm GC (Suflae cycle detection)
- **Async I/O**: libuv
- **Coroutines**: libco

RazorForge provides low-level FFI bindings, Suflae provides ergonomic wrappers.

---

## Library Organization

The standard library is organized into three tiers: **core** (language fundamentals), **std** (cross-platform
utilities), and specialized modules.

### Core Modules (`core/`)

Language fundamentals and low-level primitives:

- **`core/primitives`**: Fundamental built-in types
    - `sN`, `uN`, `fN`, `dN` numeric types
    - `letter` character types
    - `boolean`

- **`core/language`**: Core language feature support
    - `Record`, `Choice`, `Variant` support
    - `Entity` support (opt-out for heap-free environments)

- **`core/control`**: Control flow and error handling primitives
    - `Maybe`, `Result`

- **`core/arch`**: Hardware-specific features
    - Inline Assembly Support
    - Atomics (`AtomicNumeric`)

### Standard Library (`std/`)

Cross-platform application utilities:

- **`std/app`**: Application environment management
    - `app/config`: OS detection, environment variables (`.env` file support)
    - `app/cli`: Command-line argument parsing

- **`std/io`**: High-level input/output operations
    - `io/console`: Console I/O (`ask`, `show`, `warn`)
    - `io/fs`: Cross-platform file system API

- **`std/data`**: Data structures and formats
    - `data/collections`: Core collection types (`List`, `Dict`, `SortedDict`, etc.)

- **`std/text`**: Primary `Text` type and supporting functions
    - `text/regex`: Regular expression support

- **`std/time`**: Time handling
    - `time/datetime`: `DateTime` and `Date` types
    - `time/duration`: `Duration` type and literal support

- **`std/net`**: Cross-platform networking
    - `net/tcp`, `net/udp`

- **`std/memory`**: Explicit memory management tools
    - `memory/rc`: Single-threaded reference counting (`MemoryShare`)
    - `memory/arc`: Atomic reference counting (`ThreadMemoryShare`)
    - `memory/layout`: `MemorySize` literal support and alignment tools

- **`std/threading`**: Low-level concurrency primitives
    - `threading/thread`: Direct OS thread access
    - `threading/mutex`: Synchronization tools

- **`std/meta`**: Compiler and runtime interaction
    - `meta/compiler`: The `CompilerService`

- **`std/math`**: Mathematics related functions
    - `math/random`: Secure random number generation

- **`std/c_subsystem`**: C FFI features (Only for RazorForge)

### Suflae-Specific Features

Modules that require Suflae's runtime:

- **`std/math`**: High-precision numeric types
    - `Integer`, `Decimal`, `Fraction`

- **`std/gc`**: Garbage collector for cycle detection in Suflae's memory model

### Post-v1.0 Modules

Features planned after the initial release:

- **`std/meta/reflection`**: Runtime reflection service
- **`std/web`**: Official HTTP client/server framework
- **`std/data`**: Extended format support
    - `data/json`, `data/csv`, `data/compression`
- **`std/db`**: Database connectors
    - `db/sqlite`
- **`std/security`**: Cryptography and hashing
    - `security/crypto`
- **`std/os`**: Platform-specific API access
    - `os/windows`, `os/linux`, `os/macos`
- **`std/realitybender`**: Ultimate "danger zone" tools (separate from a standard library)
    - `realitybender/objecthacker`, `realitybender/metamorph`, `realitybender/mutant`

---

## Core Language Features

### Collections

**Availability:** Both languages

**Types:**

- `List<T>` - Dynamic array
- `Dict<K, V>` - Hash map
- `Set<T>` - Hash set
- `Deque<T>` - Double-ended queue
- `SortedSet<T>` - B-tree set
- `SortedList<T>` - B-tree list (allows duplicates)
- `SortedDict<K, V>` - B-tree map
- `PriorityQueue<T>` - Binary heap

**Fixed-size (RazorForge, opt-in for Suflae):**

- `FixedList<T, N>` - Fixed-capacity list
- `BitList` - Heap-allocated bit vector
- `ValueText<N>` - Immutable fixed-size text

### Text Processing

**Availability:** Both languages

**Types:**

- `Text` - UTF-32 (default, immutable)
- `TextBuffer` - UTF-32 (mutable)
- `Bytes` - UTF-8 (I/O boundaries, immutable)
- `BytesBuffer` - UTF-8 (mutable)
- `letter` - 32-bit Unicode codepoint
- `letter8` - 8-bit character (UTF-8 code unit)
- `ValueText<N>` - Immutable fixed-size text (record, hashable) (Only for RazorForge)
- `ValueBytes<N>` - Immutable fixed-size bytes (Only for RazorForge)

**Note:** UTF-16 (`letter16`) is no longer a first-class citizen. Use conversion methods when needed.

**Bytes Operations (minimal API):**

- `Text()` - Convert to UTF-32
- `count()` - Byte count
- `split(delimiter)` - Split into parts
- `lines()` - Split by newlines
- `words()` - Split by whitespace
- `trim()`, `trim_start()`, `trim_end()` - Remove whitespace
- `trim_indent()` - Remove common indentation
- `is_empty()` - Check if empty
- `starts_with(prefix)`, `ends_with(suffix)` - Prefix/suffix checks

---

## Data Formats

### base64

**Availability:** Both languages

```suflae
import base64

let encoded = base64.encode("Hello, world!")
let decoded = base64.decode(encoded)
```

### json

**Availability:** Both languages  
**Implementation:** simdjson or yyjson via FFI

```suflae
import json

# Parsing
let data = json.parse("""{"name": "Alice", "age": 30}""")
when data:
    is Error e => show("Parse error: {e}")
    obj => show(obj["name"])

# Serialization
let text = json.stringify({"name": "Alice", "age": 30})
let pretty = json.stringify_pretty(data, indent: 2)
```

**Types:**

```suflae
choice Value:
    Null
    Boolean(bool)
    Number(Decimal)
    String(Text)
    List(List<Value>)
    Object(Dict<Text, Value>)
```

### csv

**Availability:** Both languages  
**Implementation:** libcsv via FFI

```suflae
import csv

# Simple parsing
let rows = csv.parse("name,age\nAlice,30\nBob,25")

# With headers
let records = csv.parse_with_headers("name,age\nAlice,30")
# Returns List<Dict<Text, Text>>

# Writing
let output = csv.write([["Alice", "30"], ["Bob", "25"]])

# Streaming for large files
suspended routine process_csv(path: Text):
    let reader = waitfor csv.read_rows(path)
    loop:
        when waitfor reader.next():
            is Error => break
            is None => break
            row => process(row)
```

### regex

**Availability:** Both languages  
**Implementation:** PCRE2 via FFI

```suflae
import regex

let email_regex = regex.compile(r"[a-z]+@[a-z]+\.[a-z]+")

# Matching
if email_regex.matches("alice@example.com"):
    show("Valid email")

# Finding
when email_regex.find("Contact: alice@example.com"):
    is None => show("No match")
    match => show("Found at {match.start}: {match.text}")

# Replacing
let censored = email_regex.replace_all(text, "[EMAIL]")
```

**Types:**

```suflae
entity Regex:
    pass

routine Regex.matches(text: Text) -> bool
routine Regex.find(text: Text) -> Maybe<Match>
routine Regex.find_all(text: Text) -> List<Match>
routine Regex.replace(text: Text, replacement: Text) -> Text
routine Regex.replace_all(text: Text, replacement: Text) -> Text

entity Match:
    var text: Text
    var start: Integer
    var end: Integer
    var groups: List<Text>
```

---

## File System & I/O

### io

**Availability:** Both languages

```suflae
import io

# Simple file operations
let content = read_file("data.txt")
write_file("output.txt", "Hello, world!")

# Streaming
using open("data.txt", mode: FileIO.Read) as file:
    let line = file.read_line()
    
using open("output.txt", mode: FileIO.Write) as file:
    file.write("Hello, world!")
```

### fs

**Availability:** Both languages

```suflae
import fs

# Directory operations
fs.create_dir("new_folder")
fs.remove_dir("old_folder")
let files = fs.list_dir("./")
let all_files = fs.walk("./")  # Recursive

# File operations
fs.copy("source.txt", "dest.txt")
fs.move("old.txt", "new.txt")
fs.remove("unwanted.txt")

# Queries
if fs.exists("file.txt"):
    if fs.is_file("file.txt"):
        show("It's a file")
    elif fs.is_dir("file.txt"):
        show("It's a directory")

# Path manipulation
let path = fs.join(["folder", "subfolder", "file.txt"])
let dir = fs.dirname("/path/to/file.txt")
let name = fs.basename("/path/to/file.txt")
let ext = fs.extension("file.txt")
```

### console

**Availability:** Both languages

```suflae
import console

# Input (stdin)
let name = input_line("What's your name? ")

# Output (stdout)
show("Hello, world!")
show_line("With newline")

# Error output (stderr)
alert("Warning: Something happened")
alert_line("Error with newline")
```

---

## Network & Web

### http/client

**Availability:** Both languages  
**Implementation:** libcurl via FFI

```suflae
import http/client

# Simple API
let response = waitfor http.get("https://api.example.com/users")
when response:
    is Crashable e => show("Request failed: {e}")
    else resp => show("Status: {resp.status}, Body: {resp.body}")

# POST with body
let result = waitfor http.post("https://api.example.com/users", 
    body: """{"name": "Alice"}""")

# Advanced API
let client = HttpClient(timeout: 30s, headers: {
    "User-Agent": "MyApp/1.0"
})
let response = waitfor client.request("GET", url, body: None)
```

**Types:**

```suflae
entity HttpClient:
    pass

public routine HttpClient.__create__(timeout: Duration, headers: Dict<Text, Text>)
suspended routine HttpClient.request(method: Text, url: Text, body: Maybe<Text>) -> Result<Response>

entity Response:
    var status: Integer
    var headers: Dict<Text, Text>
    var body: Text
```

### http/server

**Availability:** Both languages  
**Implementation:** libevent via FFI

```suflae
import http/server

suspended routine handle_index(req: Request) -> Response:
    return Response(200, "Hello, World!", {})

suspended routine handle_user(req: Request) -> Response:
    let user_id = req.params["id"]
    return Response(200, f"User {user_id}", {})

suspended routine start():
    let server = Server(8080)
    server.route("/", handle_index)
    server.route("/users/:id", handle_user)
    server.static_files("/static", "./public")
    waitfor server.listen()
```

**Types:**

```suflae
entity Server:
    pass

public routine Server.__create__(port: Integer)
routine Server.route(path: Text, handler: Handler)
routine Server.static_files(path: Text, directory: Text)
routine Server.middleware(mw: Middleware)
suspended routine Server.listen()

type Handler = suspended routine(Request) -> Response

entity Request:
    var method: Text
    var path: Text
    var headers: Dict<Text, Text>
    var body: Text
    var params: Dict<Text, Text>

entity Response:
    pass

public routine Response.__create__(status: Integer, body: Text, headers: Dict<Text, Text>)
```

### websocket

**Availability:** Both languages  
**Implementation:** libwebsockets via FFI

```suflae
import websocket

# Client
suspended routine ws_client():
    let ws = waitfor websocket.connect("ws://localhost:8080")
    waitfor ws.send("Hello")
    let msg = waitfor ws.receive()
    ws.close()

# Server
suspended routine handle_ws(conn: WebSocketConnection):
    loop:
        when waitfor conn.receive():
            is Error => break
            msg => waitfor conn.send(f"Echo: {msg}")
```

### tcp & udp

**Availability:** Both languages  
**Implementation:** OS APIs via FFI

```suflae
import tcp

# TCP client
suspended routine tcp_client():
    let conn = waitfor tcp.connect("localhost", 8080)
    waitfor conn.send("GET / HTTP/1.1\r\n\r\n")
    let response = waitfor conn.receive(1024)
    conn.close()

# TCP server
suspended routine tcp_server():
    let listener = tcp.listen("0.0.0.0", 8080)
    loop:
        let conn = waitfor listener.accept()
        spawn_task(handle_client, conn)
```

---

## Time & Date

### datetime

**Availability:** Both languages

```suflae
import datetime

# Current time
let now = DateTime.now()

# Construction
let specific = DateTime(2025, 1, 15, 14, 30, 0)
let from_ts = DateTime.from_timestamp(1705329000)

# Parsing
let parsed = DateTime.parse("2025-01-15 14:30:00", format: "YYYY-MM-DD HH:mm:ss")

# Arithmetic
let tomorrow = now.add(1d)
let last_week = now.subtract(7d)
let diff = tomorrow.diff(now)  # Returns Duration

# Formatting
let iso = now.iso8601()
let custom = now.format("YYYY-MM-DD HH:mm:ss")

# Components
show(f"Year: {now.year}, Month: {now.month}, Day: {now.day}")
```

**Duration literals** (already documented):

```suflae
let timeout = 5s + 500ms
let week = 7d
let hour = 60m
```

---

## Compression

### compression

**Availability:** Both languages  
**Implementation:** zlib, libbz2, liblzma, libarchive via FFI

```suflae
import compression

# Simple API
let compressed = compression.compress_gzip("Hello, world!")
let original = compression.decompress_gzip(compressed)

# Archive operations
let files = {
    "file1.txt": "Content 1",
    "file2.txt": "Content 2"
}
let zip_data = compression.compress_zip(files)
let extracted = compression.decompress_zip(zip_data)

# Streaming for large files
waitfor compression.compress_file("large.txt", "large.txt.gz", format: CompressionFormat.Gzip)
waitfor compression.decompress_file("large.txt.gz", "large.txt")
```

**Formats:**

```suflae
choice CompressionFormat:
    GZIP
    BZIP2
    XZ
    ZIP
    TAR
    SEVEN_ZIP
```

---

## Security & Hashing

### hashlib

**Availability:** Both languages  
**Implementation:** OpenSSL via FFI

```suflae
import hashlib

# Hashing
let sha256 = hashlib.sha256("Hello, world!")
let sha512 = hashlib.sha512(data)
let md5 = hashlib.md5(data)  # Available but discouraged

# HMAC
let signature = hashlib.hmac_sha256(message, key)
```

### crypto

**Availability:** Both languages  
**Implementation:** OpenSSL or libsodium via FFI

```suflae
import crypto

# Symmetric encryption
let encrypted = crypto.encrypt_aes256(plaintext, key)
let decrypted = crypto.decrypt_aes256(encrypted, key)

# Asymmetric encryption
let (public_key, private_key) = crypto.generate_keypair()
let encrypted = crypto.encrypt_rsa(plaintext, public_key)
let decrypted = crypto.decrypt_rsa(encrypted, private_key)

# Digital signatures
let signature = crypto.sign(message, private_key)
let valid = crypto.verify(message, signature, public_key)
```

### random

**Availability:** Both languages  
**Implementation:** OS crypto APIs

```suflae
import random

# Secure random bytes
let bytes = random.bytes(32)

# Random integers
let num = random.int_range(1, 100)

# Random from list
let items = ["a", "b", "c"]
let selected = random.choose(items)
```

---

## Database

### sqlite

**Availability:** Both languages  
**Implementation:** libsqlite3 via FFI

```suflae
import sqlite

# Open database
let db = sqlite.open("app.db")

# Execute SQL
db.execute("CREATE TABLE users (id INTEGER, name TEXT)", [])
db.execute("INSERT INTO users VALUES (?, ?)", [1, "Alice"])

# Query
let rows = db.query("SELECT * FROM users WHERE id = ?", [1])
for row in rows:
    show(f"Name: {row.get_text('name')}")

# Transactions
db.begin_transaction()
db.execute("INSERT INTO users VALUES (?, ?)", [2, "Bob"])
db.commit()

db.close()
```

**Types:**

```suflae
entity Database:
    pass

routine Database.open(path: Text) -> Result<Database>
routine Database.execute(sql: Text, params: List<Value>) -> Result<Void>
routine Database.query(sql: Text, params: List<Value>) -> Result<List<Row>>
routine Database.begin_transaction()
routine Database.commit()
routine Database.rollback()
routine Database.close()

entity Row:
    pass

routine Row.get(column: Text) -> Value
routine Row.get_int(column: Text) -> Integer
routine Row.get_text(column: Text) -> Text
routine Row.get_real(column: Text) -> Decimal
```

---

## Concurrency

### Suflae Concurrency

**Availability:** Suflae only  
**Implementation:** libuv (async I/O) + libco (coroutines) + custom scheduler

```suflae
import concurrency

# Spawn tasks (green threads)
let task = spawn_task(worker, arg1, arg2)

# Wait for completion
let result = waitfor task

# Task utilities
let results = waitfor join_all([task1, task2, task3])
let (first, remaining) = waitfor select_first([task1, task2, task3])

# Cancel task
task.cancel()

# Check status
if task.is_done():
    show("Task completed")
```

**Types:**

```suflae
entity Task<T>:
    pass

suspended routine Task<T>.wait() -> T  # Called via 'waitfor task'
routine Task<T>.is_done() -> bool
routine Task<T>.cancel()

routine spawn_task<T>(routine: routine, ...args) -> Task<T>
suspended routine join_all<T>(tasks: List<Task<T>>) -> List<T>
suspended routine select_first<T>(tasks: List<Task<T>>) -> (T, List<Task<T>>)
```

### channels

**Availability:** Suflae only

```suflae
import channels

# Create channel
let (sender, receiver) = channel<Message>()

# Or with capacity
let (tx, rx) = channel<Integer>(capacity: 1000)

# Send/receive
sender.send(message)
let msg = waitfor receiver.receive()

# Non-blocking
when sender.try_send(message):
    is Error => show("Channel full")
    _ => show("Sent")

when receiver.try_receive():
    is None => show("Channel empty")
    msg => show("Got: {msg}")

# Close channel
sender.close()
```

**Types:**

```suflae
entity Sender<T>:
    pass

routine Sender<T>.send(value: T)
routine Sender<T>.try_send(value: T) -> Result<Void>
routine Sender<T>.close()

entity Receiver<T>:
    pass

suspended routine Receiver<T>.receive() -> Result<T>
routine Receiver<T>.try_receive() -> Maybe<T>
```

### RazorForge Threading

**Availability:** RazorForge only  
**Implementation:** pthread or CreateThread via FFI

```razorforge
# OS threads (1:1)
routine worker(data: Shared<Data, Mutex>) {
    seizing data as d {
        d.process()
    }
}

let data = Data().share(policy: Mutex)
let thread = spawn_thread(worker, data)
join_thread(thread)

# Green threads (shared with Suflae)
spawn_task(worker, data)
```

---

## Testing

### testing

**Availability:** Both languages

```suflae
import testing

# Define tests
test "addition works":
    assert 2 + 2 == 4

test "string operations":
    let text = "Hello"
    assert text.length == 5
    assert text.uppercase() == "HELLO"

test "async operation":
    suspended routine test_fetch():
        let result = waitfor fetch_data()
        assert result.is_ok()

# Assertions
routine assert(condition: bool, message: Text)
routine assert_eq<T>(left: T, right: T, message: Text)
routine assert_ne<T>(left: T, right: T, message: Text)
```

**Run tests:**

```bash
$ suflae test
Running 3 tests...
✓ addition works (0.1ms)
✓ string operations (0.2ms)
✓ async operation (15.3ms)
All tests passed (3/3)
```

---

## Reflection & Metadata

### Runtime/CompilerService

**Availability:** Both languages  
**Implementation:** LLVM metadata

```suflae
import Runtime/CompilerService

# Type information (compile-time)
let type_name = CompilerService.get_compile_type_name<List<s32>>()
let size = CompilerService.size_of<s32>()
let align = CompilerService.align_of<f64>()

# Field information
let fields = CompilerService.field_names<Person>()
let types = CompilerService.field_types<Person>()
let count = CompilerService.field_count<Person>()

# Method checking
if CompilerService.has_method<List<s32>>("push"):
    show("List has push method")

# Source location (debugging)
let line = CompilerService.get_line_number()
let file = CompilerService.get_file_name()
let caller = CompilerService.get_caller_name()
```

### Runtime/Reflection

**Availability:** Both languages

```suflae
import Runtime/Reflection

# Runtime type info
let type_name = reflection.get_type_name(obj)
let type_id = reflection.get_type_id(obj)
let bases = reflection.get_base_types(obj)

# Field access
let value = reflection.get_field_value(obj, "name")
reflection.set_field_value!(obj, "age", 31)

# Method access
let methods = reflection.get_public_methods(obj)

# Serialization
let json = reflection.to_json(obj)
let obj2 = reflection.from_json!(User, json)
```

---

## Systems Programming (RazorForge Only)

### memory

**Availability:** RazorForge only

```razorforge
import memory

# Manual allocation
using get_heap(1024b) as ptr {
    # Use memory
}  # Automatically freed

using get_stack(256b) as ptr {
    # Stack allocation
}

# Direct memory operations (in danger! blocks)
danger! {
    let addr: uaddr = 0x1000
    write_as<s32>(addr, 42)
    let value = read_as<s32>(addr)
}
```

### C_subsystem

**Availability:** RazorForge only

```razorforge
import C_subsystem

imported("C") {
    routine malloc(size: uaddr) -> cptr<cvoid>
    routine free(ptr: cptr<cvoid>)
    routine strlen(s: cptr<cchar>) -> uaddr
}

# Create C-compatible functions
@[no_mangle]
imported("C") routine add(a: cint, b: cint) -> cint {
    return a + b
}
```

### realitybender

**Availability:** RazorForge only (danger! blocks)

See [Reality Bender](https://github.com/dj-lumiere/razorforge-lang/wiki/Reality-Bender) for full documentation:

- `realitybender/objecthacker` - Break encapsulation
- `realitybender/mutant` - Untagged unions
- `realitybender/chimera` - Tagged unions
- `realitybender/metamorph` - Runtime code execution

### simd

**Availability:** RazorForge primarily  
**Implementation:** LLVM vector types

```razorforge
import simd

# Vector operations
let v1 = Vec4f32(1.0, 2.0, 3.0, 4.0)
let v2 = Vec4f32(5.0, 6.0, 7.0, 8.0)
let result = v1 + v2  # SIMD addition
```

---

## Numeric Libraries

### math

**Availability:** Both languages  
**Implementation:** LLVM intrinsics + MPFR/libbf via FFI

```suflae
import math

# Basic operations
let x = math.sqrt(16.0)
let y = math.sin(3.14159)
let z = math.log(100.0)

# Arbitrary precision (Suflae)
let big = math.pow(Integer(2), Integer(1000))
let precise = math.sqrt(Decimal("2.0"))
```

---

## Summary

**Comprehensive standard library with:**

- Data formats (JSON, CSV, base64)
- Network (HTTP client/server, WebSocket, TCP, UDP)
- Database (SQLite)
- Compression (gzip, zip, tar, 7z, etc.)
- Security (hashing, encryption, secure random)
- Testing framework
- Full concurrency support (Suflae: green threads + channels, RazorForge: OS threads)
- Systems programming (RazorForge: C FFI, unsafe operations, SIMD)

All implemented via FFI to battle-tested C libraries, wrapped with ergonomic APIs for both languages.
