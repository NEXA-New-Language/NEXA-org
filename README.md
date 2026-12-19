English | [日本語](README_ja.md) | [中文](README_zh.md)

# NEXA

NEXA is a small, statically checked language that compiles directly to native executables. There is no interpreter and no bytecode VM in the execution path: the compiler, written in Rust, emits native assembly and links a real binary.

NEXA is built around three ideas:

- **Simple.** A small grammar, no type annotations, no semicolons. If you can read the program, you can predict what it does.
- **Fast to execute.** Native code, checked arithmetic, register allocation, and a tight edit-run-fix loop.
- **Fast to build.** The compiler itself is about 1.2 MB and builds a hello-world program in about 30 ms.

## Quick start

**Install the prebuilt binary (Linux x86-64, macOS Intel, macOS Apple Silicon, Windows x86-64, ARM Linux):**

Download the archive for your platform from [GitHub Releases](https://github.com/NEXA-New-Language/nexa/releases/tag/v1.7.0), or on Linux x86-64:

```sh
./install.sh
```

**From source:**

```sh
cargo install --git https://github.com/NEXA-New-Language/nexa --locked nexa
```

**Hello, NEXA:**

```sh
nexa new hello
cd hello
nexa run
```

```nexa
let name = "NEXA"
print("Hello " + name)
```

## What is in v1.1

Version 1.1 is the first release that feels like a complete language:

- **Return values** — actions can hand values back (`return a + b`), including recursion (`fib(10) = 55`).
- **Arrays** — `[1, 2, 3]`, indexing, `len()`, bounds-checked.
- **Structs** — `struct Point { x: Int, y: Int }`, nested fields, reference-counted.
- **Import** — `import "utils.nexa"` and `import mylib` for packages.
- **Overloading** — several actions can share one name, told apart by parameter types.
- **Memory freeing** — strings and structs are reference counted; a program that rewrites a string in a loop keeps bounded memory.
- **Register allocation** — the first four integer and float variables live in registers. A float loop went from 65 ms to 12 ms, tied with C++ and Rust on the same loop.
- **Four native targets** — x86-64 Linux, ARM Linux (Raspberry Pi, ARM servers), Windows x86-64, and Intel Mac. One language, four binaries.
- **NEXA UI 1.0** — a declarative UI (`app("Counter") { ... }`) that compiles to a real native window (GTK 3) or runs headless.

Read the full story in [v1.0 to v1.1](docs/v1.0-to-v1.1.md).

## What is new in v1.2 – v1.6

Since v1.1, the compiler has grown a fifth target and a wider UI:

- **v1.2** — Overload resolution fixed (call-site types decide); whole-valued floats print as `4.0`; structs can be printed and compared with `==`; arrays are reference counted and freed, with a new `append(arr, value)` builtin; simple actions are inlined.
- **v1.3** — Native Apple Silicon backend (`aarch64-apple-darwin`) and a wired `--target` flag for cross-compiling: `nexa build --target aarch64-apple-darwin`.
- **v1.5** — UI programs now compile for Windows x86-64 and Apple Silicon Mac as well as Linux. Intel Mac is the exception: UI programs panic there.
- **v1.6** — NEXA UI 1.6: list rendering (`ForEach`, `remove_at`), file persistence (`save_text` / `load_text` / `split`), conditional rendering (`if` in the UI tree), `Tabs` navigation, `Scroll`, and styling props (`color` / `font_size` / `bold`). Also: `nexa check` now reports every error it finds, and single-file runs resolve imported overloads like project builds do.

## Packages

Dependencies can come from a curated package index, a git repository, or a local path:

```sh
nexa search            # list/search the index
nexa add math          # from the index
nexa add math@0.1.0    # an exact index version (--version 0.1.0 also works)
nexa add --git https://github.com/user/helper --tag v0.1.0
nexa add helper --path ../helper
```

Then `import math` in your program. The index is the [nexa-index](https://github.com/NEXA-New-Language/nexa-index) repository (one `packages/<name>.toml` file per package; publishing is a pull request to it), seeded with `math` and `strings`. There is no hosted registry yet — no accounts, no publish API — and index versions are exact only, with no version ranges. Fetching shells out to the system `git`, so `git` must be installed; `nexa.lock` pins each dependency's full commit SHA, cached packages rebuild offline, and only `nexa update` moves branch dependencies. Plainly on security: nothing runs at build time, but dependency code runs at runtime with full permissions (`save_text` / `load_text` are unsandboxed), so only add packages you trust. See [section 16 of the specification](docs/spec.md#16-the-project-system-and-cli) for the details.

## Documentation

- [Language specification (v1.6)](docs/spec.md) — the whole language, exhaustively.
- [v1.0 to v1.1](docs/v1.0-to-v1.1.md) — how NEXA evolved, feature by feature.
- [Targets](docs/targets.md) — the five native targets and how to use them.
- [Benchmarks](docs/benchmarks.md) — measured numbers against Python, Node, C++, and Rust.
- [NEXA UI 1.6](docs/ui.md) — the declarative UI language.

## The compiler

The compiler lives at [NEXA-New-Language/nexa](https://github.com/NEXA-New-Language/nexa). It is written in Rust, uses only `serde` and `toml` as dependencies, and is released under the MIT license.

## License

This site and its documentation are MIT licensed, same as the compiler. See [LICENSE](LICENSE).
