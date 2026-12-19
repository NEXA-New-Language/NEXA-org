English | [日本語](spec_ja.md) | [中文](spec_zh.md)

# NEXA Language Specification — v1.6

This is the complete specification of the NEXA language as of version 1.7.0. NEXA is a small, statically checked language that compiles directly to native executables. There is no interpreter and no bytecode VM.

## 1. Design

- **Small grammar.** A handful of constructs, no type annotations, no semicolons.
- **Statically checked.** Scoping, binding rules, operand types, action arity, and argument types are all checked before code generation.
- **Native.** The compiler emits native assembly and links a real binary. Generated programs use the System V AMD64 ABI on Linux and macOS, the Windows x64 calling convention on Windows, and the AAPCS64 ABI on ARM Linux.
- **Checked at runtime.** Integer overflow, divide-by-zero, and out-of-bounds indexing trap with a message and exit status 1 instead of silently producing a wrong value.

## 2. Lexical structure

- **Statements** are separated by newlines. Semicolons are forbidden.
- **Line comments** start with `//` and run to the end of the line.
- **Identifiers** are names for variables, actions, struct types, and fields.
- **Keywords and reserved names:** `let`, `var`, `const`, `action`, `struct`, `app`, `state`, `if`, `else`, `while`, `repeat`, `return`, `import`, `and`, `or`, `not`, `true`, `false`. The builtin names `print`, `assert`, `len`, `append`, `remove_at`, `save_text`, `load_text`, and `split` are reserved and cannot be used as variable or action names.

## 3. Types

NEXA has four scalar types and two compound types:

| Type | Values | Examples |
|------|--------|----------|
| `Int` | 64-bit signed integers | `0`, `42`, `-7` |
| `Float` | 64-bit floating point | `3.14`, `0.5` |
| `String` | UTF-8 text | `"hello"` |
| `Bool` | truth values | `true`, `false` |
| `Array(T)` | a list of values of one type `T` | `[1, 2, 3]` |
| `Struct` | a named group of fields | `Point { x: 10, y: 20 }` |

There are **no type annotations** in the language. Types are inferred: a variable's type comes from its initializer, and an action parameter's type is inferred from its uses and call sites. A parameter whose type cannot be pinned down defaults to `String`. Conflicting uses are a compile error.

## 4. Bindings

```nexa
let name = "NEXA"   // immutable: cannot be reassigned
var score = 100     // mutable: can be reassigned
const limit = 10    // immutable constant
```

- `let` and `const` bindings cannot be reassigned. `var` bindings can.
- Reassigning an immutable binding is a compile error.
- A variable must be declared before use. Shadowing a variable from an outer scope is allowed but reported by `nexa lint` as a warning.

## 5. Expressions

### 5.1 Literals

Integer, floating-point, string, and boolean literals. String literals use double quotes.

### 5.2 Arithmetic

`+`, `-`, `*`, `/`, `%` on `Int` and `Float`. Operands must have matching types. Integer division and modulo trap on division by zero and on the `MIN / -1` overflow case.

`+` also concatenates strings: `"Hello " + name`. String equality (`==`, `!=`) compares content.

### 5.3 Comparison

`==`, `!=`, `<`, `<=`, `>`, `>=`. Operands must have matching types. Whole arrays cannot be compared; compare their elements instead. Whole structs can be compared with `==` (field by field; different struct types are never equal).

### 5.4 Boolean logic

`and`, `or`, `not`. The lexer also accepts `&&`, `||`, `!`. Conditions must be `Bool`.

### 5.5 Indexing

```nexa
let scores = [10, 20, 30]
print(scores[1])   // 20
scores[0] = 99
```

The index must be an `Int`. Indexing is bounds-checked: a negative or out-of-range index traps with `index out of bounds` and exits 1.

### 5.6 Field access

```nexa
print(p.x)
p.x = 30
print(player.pos.x)  // nested access
```

### 5.7 Calls

```nexa
print("hello")
print(len(scores))
let total = sum(scores)
```

### 5.8 `len`

`len()` returns the length of an array or a string. `len` is a reserved name.

## 6. Statements

### 6.1 `if` / `else` / `else if`

```nexa
if score >= 100 {
    print("great")
} else if score >= 50 {
    print("ok")
} else {
    print("keep going")
}
```

The condition must be a `Bool`.

### 6.2 `while`

```nexa
var i = 0
while i < 10 {
    print(i)
    i = i + 1
}
```

### 6.3 `repeat`

```nexa
repeat 3 {
    print("hello")
}
```

The count must be an integer expression.

### 6.4 `return`

```nexa
action add(a, b) {
    return a + b
}
```

A bare `return` exits a void action early. A valued `return` hands a value back to the caller; the value can be bound or used in an expression. Every valued `return` in one action must have the same type, and a valued action must return on every path (both branches of an `if`/`else`, for example). Returning a void value is an error. A valued `return` inside a UI handler is an error; a bare `return` is allowed there.

### 6.5 Assignment

```nexa
score = score + 1
scores[0] = 99
p.x = 30
```

Only `var` bindings, array elements, struct fields, and UI `state` can be assigned to.

## 7. Actions

```nexa
action greet(target) {
    print("Hello " + target)
}

action fib(n) {
    if n < 2 {
        return n
    }
    return fib(n - 1) + fib(n - 2)
}

greet("NEXA")
print(fib(10))  // 55
```

- Actions are declared at the top level with `action name(params) { ... }`.
- There are no parameter type annotations and no return type annotation. Parameter types are inferred from call sites and uses; the return type is inferred from the `return` statements.
- Calling an action with the wrong number of arguments, or with argument types that do not match, is a compile error.
- Actions may call themselves (recursion) and each other.

### 7.1 Overloading

Several actions may share one name, told apart by their inferred parameter types. A call resolves to the most specific overload compatible with its argument types — a parameter already pinned to the argument's type beats an unpinned one. A call matching no overload, or two overloads equally well, is an error. Two overloads with identical parameter types are rejected.

```nexa
action log(msg) {
    print(msg)
}
action log(n) {
    print(n + 1)
}

log("hello")  // the String overload
log(41)       // the Int overload, prints 42
```

This is the answer to the monomorphic trap: one definition cannot take two types, but two definitions can.

## 8. Structs

```nexa
struct Point {
    x: Int
    y: Int
}

struct Player {
    name: String
    pos: Point
    hp: Int
}

let p = Point { x: 10, y: 20 }
print(p.x)   // 10
p.x = 30

let player = Player { name: "rintaro", pos: p, hp: 100 }
print(player.pos.x)  // 30
```

- Field types are `Int`, `Float`, `String`, `Bool`, or another struct name. (Arrays are not yet allowed as field types.)
- A struct literal must give every declared field exactly once.
- Forward references are allowed: a struct may refer to a struct declared later.
- A struct value is a pointer to a heap block. `let q = p` aliases the same block: assigning a field through one name is visible through the other.
- Structs can be action parameters (their type is inferred from the call site) and UI state.
- A whole struct can be printed (`Point{x: 1, y: 2.0}`) and compared with `==` (field by field; different struct types are never equal).
- Struct blocks are reference counted, including their string and struct fields, so a struct created in a loop is freed when it is replaced.

## 9. Arrays

```nexa
let scores = [10, 20, 30]
print(len(scores))  // 3
print(scores[1])    // 20
scores[0] = 99

action sum(arr) {
    var total = 0
    var i = 0
    while i < len(arr) {
        total = total + arr[i]
        i = i + 1
    }
    return total
}
print(sum(scores))  // 149
```

- An array literal holds elements of one type. Nested arrays work: `[[1, 2], [3]]` is `Array(Array(Int))`.
- Empty literals are rejected (the element type cannot be inferred), and so are mixed element types.
- An array is a heap value with a length header. `let b = a` aliases the same elements: writing through one name is visible through the other.
- An array parameter's element type is inferred from the call site.
- Arrays cannot be printed or compared with `==`; print or compare their elements instead.
- Arrays are reference counted: an array is freed when it is replaced. `append(arr, value)` appends in place (see section 11).

## 10. Modules (import)

Split a program across files and reuse libraries:

```nexa
import "utils.nexa"          // a file, relative to the importing file
import "lib/helpers.nexa"    // subdirectories work
import mylib                 // a package from nexa.toml [dependencies]
```

- `import "utils.nexa"` loads a file relative to the importing file. The path must end in `.nexa`.
- `import mylib` loads a package declared in `nexa.toml` `[dependencies]` — added from the package index (`nexa add mylib`), from a git repository (`nexa add --git <url>`), or from a local path (`nexa add mylib --path ../mylib`); see section 16. It resolves to that package's entry file.
- The imported file's statements run at the import point, in program order, before the importing file's later statements. Its actions and declarations become part of the one program namespace.
- A file is loaded once, even when several files import it (diamond imports work). Circular imports are an error, and the error shows the import chain.
- Errors name the file they live in, including imported files.
- An imported file can also hold a UI program's helper actions.

## 11. Builtins

| Builtin | Description |
|---------|-------------|
| `print(value)` | Prints an `Int`, `Float`, `String`, `Bool`, or struct. Whole-valued floats print with a decimal point (`4.0`). Arrays cannot be printed whole. |
| `assert(condition)` | The argument must be a `Bool`. A failed assertion prints `assertion failed` to stderr and exits with status 1. |
| `len(x)` | Returns the length of an array or a string. |
| `append(arr, value)` | Appends `value` to the array variable `arr`. Statement only; mutates the array in place. |
| `remove_at(arr, index)` | Removes the element at `index` from the array variable `arr`. Statement only; an out-of-range index traps. |
| `save_text(path, text)` | Overwrites the file at `path` with `text`. Statement only. Paths are used as given (relative paths resolve against the working directory); there is no sandbox. An unopenable path is a runtime error. |
| `load_text(path)` | Returns the contents of the file at `path` as a `String`, or `""` if the file does not exist. |
| `split(text, sep)` | Splits `text` on every occurrence of `sep` and returns an array of `String`. `split("", sep)` is `[]`; an empty separator returns `[text]`. |
| `now()` | Returns the current Unix time in seconds (`Int`). |
| `today()` | Returns the local date as `"YYYY-MM-DD"`. |
| `format_datetime(ts)` | Formats a Unix timestamp in local time as `"YYYY-MM-DD HH:MM:SS"`; out of range returns `""`. |
| `json_escape(s)` | Returns `s` escaped for inclusion in a JSON string (no surrounding quotes). |
| `json_has(json, key)` | Whether the top-level object in `json` has `key`. |
| `json_get_string/int/float/bool(json, key)` | Extracts a top-level key from a JSON object; missing or wrong-typed values return `""`/`0`/`0.0`/`false`. |
| `http_get(url)` / `http_post(url, body)` | HTTP via the system `curl`; returns the response body, or `""` on communication failure. |
| `http_get_headers(url, headers)` / `http_post_headers(url, body, headers)` | Like the above, with `[String]` headers of the form `"Name: value"`. |
| `http_status()` | Status code of the last HTTP request, or 0 if none or it failed. |

`print`, `assert`, `len`, `append`, `remove_at`, `save_text`, `load_text`, `split`, and the datetime/JSON/HTTP builtins above are reserved names.

## 12. Memory model

- **Strings** are reference counted. Every string carries a 24-byte header (length, capacity, reference count) before its data. A count of 0 means the string is immortal (a literal). A fresh string starts at 1.
- Copying a string variable, or passing one as an action argument, retains it. Reassigning a variable, returning from an action, or finishing a temporary (a concatenation printed or compared and then discarded) releases it. The buffer is freed when the count reaches 0.
- **Structs** are reference counted the same way, including their string and struct fields.
- **Arrays** are reference counted like strings and structs (see section 9).
- String concatenation over-allocates, and `s = s + e` appends in place when the string is uniquely owned, so building a long string in a loop does not reallocate every time.
- A long-running program that rewrites a string in a loop keeps a bounded amount of memory instead of leaking one buffer per rewrite. A loop creating 1,000,000 fresh strings keeps peak memory around 1 MB.

## 13. Runtime traps

These conditions stop the program with a message on stderr and exit status 1:

| Condition | Message |
|-----------|---------|
| Integer overflow (`+`, `-`, `*`, unary `-`, in-place `x = x ± e`) | `integer overflow` |
| Division or modulo by zero | runtime error (division) |
| Signed division overflow (`MIN / -1`) | runtime error (division) |
| Array index out of bounds (negative or too large) | `index out of bounds` |
| Failed assertion | `assertion failed` |

The constant folder uses checked arithmetic too, so an overflowing constant expression is never silently folded into a wrong value. Division or modulo by zero is never folded, so it still traps at runtime.

## 14. Code generation and optimization

Generated programs are native binaries. The backend:

- Maintains 16-byte stack alignment and supports integer and floating-point register/stack arguments.
- Applies constant folding of pure literal expressions (arithmetic, comparisons, boolean logic, string concatenation).
- Turns integer self-assignments (`i = i + 1`) into a single `add` on the variable's slot, and float self-assignments into a single `addsd`.
- Turns comparisons of a variable against a constant into a single memory-vs-immediate `cmp`, and lets `if`/`while` conditions jump directly off the flags.
- Keeps only the taken branch for constant `if` conditions; `while false` emits nothing.
- Reduces division by a constant divisor to a shift (power of two) or a Granlund-Montgomery magic multiply.
- Allocates the first four integer/boolean/struct/array variables to callee-saved registers (r12–r15 on x86-64, x19–x22 on AArch64) and the first four float variables to xmm6–xmm9 (d8–d11 on AArch64). Variables past the fourth spill to the stack and still compute correctly. String variables stay on the stack; UI state stays in the global state array.
- Hardens binaries by default: position-independent executables with full RELRO (`-z relro -z now`) and a non-executable stack on Linux.

On the 10,000,000-iteration summation loop used for benchmarking, the optimizations bring the release binary from about 20 ms to about 12 ms, on par with `g++ -O2` for the same loop.

## 15. UI programs

A UI program is a whole program: `app("Name") { ... }` is the only top-level item. See [NEXA UI 1.6](ui.md) for the full UI specification.

```nexa
app("Counter") {
    state count = 0

    Window {
        title("Counter")
        size(480, 320)

        Column {
            spacing(12)
            padding(16)

            Text("Hello, NEXA!")
            Text(count)

            Button("Increment") {
                on_click {
                    count = count + 1
                }
            }
        }
    }
}
```

UI programs compile to native binaries through the same pipeline. A UI program may contain action declarations alongside the app, so its event handlers can call helpers (including overloaded ones). UI state types are inferred from their initializers (`Int`, `Float`, `String`, `Bool`, struct, or array). Since UI 1.6 the tree also has list rendering (`ForEach`), conditional rendering (`if` / `else if` / `else`), `Tabs` navigation, a `Scroll` container, and styling props (`color`, `font_size`, `bold`).

## 16. The project system and CLI

```sh
nexa new my_app        # create a project
nexa check             # type-check the project (reports every error it finds)
nexa lint              # advisory warnings (unused variables, unused actions, shadowing)
nexa build             # build the binary
nexa build --release   # optimized build
nexa build --target aarch64-apple-darwin  # cross-compile for Apple Silicon Mac
nexa run               # build and run
nexa run file.nexa     # compile and run a single file
nexa test              # run the project's tests
nexa search            # list packages in the index
nexa search math       # search the index by name/description
nexa add math          # add a package from the index
nexa add math@0.1.0    # add an exact index version (--version 0.1.0 also works)
nexa add --git https://github.com/user/helper --tag v0.1.0  # add a git dependency
nexa add helper --path ../helper   # add a local path dependency
nexa remove helper     # remove a dependency
nexa update            # fetch and move branch dependencies
nexa clean             # remove build output
nexa --version         # print the compiler version
```

- Project metadata lives in `nexa.toml`; resolved package state lives in `nexa.lock`. Build output is written under the configured `build` directory.
- Dependencies come in three forms in `nexa.toml`:

  ```toml
  [dependencies]
  math = "0.1.0"
  helper = { git = "https://github.com/user/helper", tag = "v0.1.0" }
  local = { path = "../local" }
  ```

  A plain version string (`math = "0.1.0"`) is an exact version from the package index. There are no version ranges yet: the version is an exact-match check only. A git dependency takes `git = "<url>"` plus optionally `tag`, `branch`, or `rev`; if several are given, `rev` wins. The local `path` form is unchanged.
- **The package index** is a curated git repository, [NEXA-New-Language/nexa-index](https://github.com/NEXA-New-Language/nexa-index), with one file per package (`packages/<name>.toml`). `nexa add math`, `nexa add math@0.1.0`, and `nexa add math --version 0.1.0` resolve through it; `nexa search [query]` lists or searches it by name and description, case-insensitively. Publishing a package means opening a pull request to the index repository. The seed packages `math` and `strings` are in the index. There is no hosted registry yet: no accounts and no publish API.
- **Git dependencies** are added with `nexa add --git <url>`, optionally with `--tag v0.1.0`, `--branch main`, or `--rev <sha>`. The package name is read from the dependency's own `nexa.toml`. `nexa add helper --path ../helper` still adds a local path dependency.
- **Fetching shells out to the system `git`**, which must be installed. The compiler itself still depends only on `serde` and `toml` and contains no HTTP client. Fetched packages are cached under `~/.cache/nexa/git/` (Windows: `%LOCALAPPDATA%\nexa\cache`). `NEXA_CACHE_DIR` overrides the cache directory, `NEXA_INDEX_URL` overrides the index repository, and `NEXA_OFFLINE=1` forbids fetching.
- **`nexa.lock` pins the full commit SHA** of every fetched dependency as `source = "git+<url>#<SHA>"`. A cached pinned commit rebuilds offline, and plain builds do not re-fetch cached commits or branches; only `nexa update` fetches and moves branch dependencies. If refreshing the index fails, the cached index is used with a warning.
- Dependencies are resolved transitively and cycle-checked, as before, and verified against `nexa.lock` during builds.
- **Security, plainly:** there is no build-time execution (no postinstall scripts), but dependency code runs at runtime with full permissions — `save_text` / `load_text` are unsandboxed — so only add packages you trust. Trust in the index rests on pull-request review. Integrity rests on the pinned commit SHA in `nexa.lock`, not on the auxiliary FNV checksum.
- `nexa lint` reports advisory warnings without failing the build: unused variables (`let` / `var` / `const`), action parameters, and UI `state` that is never read (an assignment is a write, not a read); unused actions that are never called; shadowing. Warnings render with the file, line, column, and source line, headed `Warning:`, and never stop compilation.

## 17. What v1.6 does not yet do

Honest limitations, recorded so nobody is surprised:

- **UI is not supported on Intel Mac.** UI programs panic on that target.
- **Struct fields cannot be arrays.**
- **Block-scope-exit release is not done.** Strings and structs are released at function exit and on reassignment, not when a block ends.
- **Constant-divisor strength reduction is not ported to AArch64.** ARM always calls the `__nexa_div` / `__nexa_mod` helpers.
- **Mach-O binaries cannot be run on Linux.** There is no Mac or macOS emulator here; the macOS tests verify assemble + link, not runtime output.
- **There is no hosted package registry.** Packages come from the curated index repository (publishing is a pull request), a git URL, or a local path; there are no accounts and no publish API.
- **Exact versions only.** Index dependencies name one exact version; version ranges do not exist yet.
- **Fetching requires the system `git`.** The compiler shells out to it; HTTP builtins likewise use the system `curl`.
- **An empty array literal needs a determining use.** `var xs = []` works when a later `append`, assignment, argument, or return pins the element type; a never-determined `[]` is an error.
