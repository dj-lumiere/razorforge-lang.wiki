# The Build System: A Comprehensive Guide

The Suflae and RazorForge ecosystem is built around a powerful, modern build system designed for clarity,
reproducibility,
and developer happiness. Inspired by best-in-class tools like Rust's Cargo, our build system uses a declarative manifest
file (`suflae.toml` or `razorforge.toml`) to manage every aspect of your project.

This approach aligns with our core philosophies:

- **Explicit over Implicit**: All build configurations are explicitly defined in one place.
- **Developer Happiness**: A rich set of intuitive CLI commands automates common tasks.
- **Reduces Total Development Cost**: A robust and reproducible build system saves countless hours of debugging and
  configuration management.

## The Manifest File: `suflae.toml` / `razorforge.toml`

For any non-trivial project, a TOML-based manifest file is the single source of truth. We chose TOML over JSON for its
superior readability, support for comments, and its status as an industry standard for project configuration.

### Example `razorforge.toml`

```toml
[package]
name = "my-engine"
version = "1.0.0"
authors = ["Your Name <email@example.com>"]
license = "MIT"
description = "A high-performance physics engine."
repository = "[https://github.com/username/my-engine](https://github.com/username/my-engine)"

# Minimum language version required
razorforge-version = "1.0"

[targets]
# A library target for the engine core
[targets.my-engine-lib]
type = "library"
entry = "src/lib.rf"
lib-type = "static" # Options: "static", "dynamic", ["static", "dynamic"]

# An executable target for a demo application
[targets.demo-app]
type = "executable"
entry = "src/main.rf"

[dependencies]
# Dependencies are fetched from the central package registry
linear-algebra = "^1.2.0"

# Git and local path dependencies are also supported
profiler = { git = "[https://github.com/user/profiler](https://github.com/user/profiler)", tag = "v1.1" }
common-types = { path = "../common-types" }

[dev-dependencies]
# Dependencies only used for running tests and benchmarks
testing = "^1.0.0"

[features]
# Feature flags allow for conditional compilation
default = ["double-precision"]
double-precision = [] # A simple flag
simd-avx2 = []        # Another flag to enable specific optimizations

# The profile section defines our intent-driven optimization strategies
[profile.debug]
# Default development profile. Fast compilation, slow runtime, full debug info.
opt-level = "debug"

[profile.release]
# Default production profile. Balanced optimization.
opt-level = "release"

[profile.release-time]
# For when runtime speed is the absolute priority.
opt-level = "release-time"
lto = true  # Enable Link-Time Optimization

[profile.release-space]
# For when binary size is the absolute priority (e.g., embedded).
opt-level = "release-space"
strip = true # Strip all non-essential symbols
````

## Build Profiles: Declaring Intent

We strongly oppose confusing, numbered optimization flags like `-O1`, `-O2`, etc. Instead, our build system uses four
clear, intent-driven **optimization profiles**.

- **`debug`**: For development. No optimizations, fast compile times, and includes all reflection and debug metadata
  automatically for the best debugging experience.
- **`release`**: The standard production profile. Enables safe, balanced optimizations like dead code elimination for
  efficient and stable binaries. Reflection metadata is opt-in.
- **`release-time`**: For maximum runtime performance. Enables aggressive, state-of-the-art optimizations like LTO, PGO,
  and auto-vectorization, even at the cost of longer compile times and larger binaries.
- **`release-space`**: For minimum binary size. Enables aggressive size-reduction techniques, critical for embedded
  systems and web deployment.

## The Lock File: `suflae.lock` / `razorforge.lock`

To ensure builds are 100% reproducible, the build tool generates a `*.lock` file the first time you build a project.
This file contains the exact versions and checksums of every dependency used.

- **Do not manually edit this file.**
- **Commit this file to version control.**

This guarantees that every developer on your team, as well as your CI/CD pipeline, will build the exact same binary with
the exact same dependencies every single time.

## The Command-Line Interface (CLI)

A rich set of CLI commands provides a seamless developer experience.

| Command                        | Purpose                                                                  |
|:-------------------------------|:-------------------------------------------------------------------------|
| `forge new <name>`             | Create a new RazorForge project.                                         |
| `bake new <name>`              | Create a new Suflae project.                                             |
| `forge build`                  | Build the project (defaults to debug or release profile).                |
| `forge build --profile <name>` | Build using a specific profile (e.g., `release-time`).                   |
| `forge run`                    | Build and run the executable target.                                     |
| `forge test`                   | Run all tests in the project.                                            |
| `forge check`                  | Compile the project without generating a binary for fast error checking. |
| `forge add <dep>`              | Add a new dependency to the manifest file.                               |
| `forge update`                 | Update dependencies to the latest compatible versions.                   |
| `forge clean`                  | Remove all build artifacts.                                              |
| `forge doc`                    | Generate documentation for the project.                                  |
| `forge format`                 | Format all code in the project according to the official style.          |

## Simple Scripting

For learning, quick experiments, or simple scripts, you don't need a manifest file. The tools can execute single files
directly.

Directly compile and run a single Suflae script:

```bash
bake my_script.sf
```

You can even use a shebang for executable scripts:

```bash
#!/usr/bin/env bake
show("Hello from a Suflae script! 🍰")
```
