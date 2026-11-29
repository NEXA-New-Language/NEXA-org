English | [日本語](targets_ja.md) | [中文](targets_zh.md)

# Targets

NEXA compiles to native binaries for four targets. One language, four binaries, the same program behaving identically on each.

## The four targets

| Target | Triple | Backend | Status |
|--------|--------|---------|--------|
| x86-64 Linux | `x86_64-unknown-linux-gnu` | `src/codegen/x86_64.rs` | Complete, including UI |
| ARM Linux | `aarch64-unknown-linux-gnu` | `src/codegen/aarch64.rs` | Complete except UI and constant-divisor strength reduction |
| Windows x86-64 | `x86_64-pc-windows-gnu` | `src/codegen/win64.rs` | Complete except UI |
| Intel Mac | `x86_64-apple-darwin` | `src/codegen/macos.rs` | Complete except UI; binaries cannot be run on Linux |

No native ARM Windows or Apple Silicon macOS. Prism (Windows) and Rosetta 2 (macOS) translation cover those machines.

## How the backends differ

All four backends share the same heap layouts, so a program's data behaves identically on every target: a 24-byte string header (length, capacity, refcount), a 24-byte array header (length, capacity, shared flag), and an 8-byte refcount header plus 8 bytes per field for structs. Checked arithmetic, reference counting, and bounds checking work the same everywhere.

What differs is the machine:

- **x86-64 Linux** — System V AMD64 ABI. Integer and boolean variables in callee-saved r12–r15, float variables in xmm6–xmm9 (caller-saved, spilled around calls). PIE + full RELRO + non-executable stack.
- **AArch64** — AAPCS64. Values in x0/d0, integer variables in callee-saved x19–x22, float variables in callee-saved d8–d11. Same heap layouts, same checked arithmetic.
- **Windows x86-64** — Windows x64 calling convention: integer arguments in rcx/rdx/r8/r9, float arguments in xmm0–xmm3, a 32-byte shadow space below the return address. Float variables in xmm6–xmm9 are callee-saved on Windows (unlike Linux), so they are never spilled around calls. Runtime helpers call the MinGW CRT.
- **Intel Mac** — the same System V calling convention as Linux, so argument passing, register allocation, magic division, and peepholes are unchanged. What changes is the output format: Mach-O sections (`__TEXT,__text` / `__TEXT,__const` / `__DATA,__data`), every C symbol prefixed with `_` (`_main`, `_printf`, `___nexa_runtime_error`), and runtime helpers calling the macOS libc.

## Selecting a target

Targets are selected through the library API today:

```rust
use nexa::{compile_to_binary_for_target, Target};

compile_to_binary_for_target("main.nexa", &source, "out", Target::Win64)?;
```

`Target` has four variants: `X86_64`, `Aarch64`, `Win64`, `Macos`. `Target::from_str` accepts `x86_64`, `aarch64`, `win64`, `macos`, `x86_64-macos`, `darwin`, and `intel-mac`.

**The CLI `--target` flag is not wired yet.** `nexa build` and `nexa run` always build for x86-64 Linux. Wiring it is the next step after v1.1.

## Cross-compilation toolchains

Each non-native target links through a cross-compiler, chosen by environment variable:

| Target | Variable | Default |
|--------|----------|---------|
| AArch64 | `NEXA_AARCH64_CC` | `aarch64-linux-gnu-gcc` |
| Windows | `NEXA_WIN64_CC` | `x86_64-w64-mingw32-gcc-posix` |
| macOS | `NEXA_MACOS_CC` | `zig cc -target x86_64-macos.11.0-none` |

- AArch64 also uses `--sysroot=$NEXA_AARCH64_SYSROOT` when that variable is set.
- macOS uses Zig because it bundles the macOS SDK, so it can assemble and link Mach-O binaries on Linux.

On GitHub Actions, the release workflow installs these with `apt install gcc-aarch64-linux-gnu` and `gcc-mingw-w64-x86-64`, and `cargo-zigbuild` for macOS.

## Testing each target

- **x86-64 Linux** — tests run the built programs directly.
- **AArch64** — tests build small programs and run them under `qemu-aarch64-static` when the toolchain is present, and pass vacuously otherwise.
- **Windows** — tests run under Wine when the toolchain is present (parallel Wine runs are serialized, and `\r\n` output is normalized), and pass vacuously otherwise.
- **Intel Mac** — tests verify the assembly and that programs assemble and link into a valid Mach-O 64-bit x86_64 executable via Zig, and pass vacuously otherwise. Mach-O binaries cannot be run on Linux, so runtime output is not verified here; the first real runtime test needs an actual Intel Mac or Rosetta 2.

## Release artifacts

Each v1.1.0 release publishes four archives (plus `.sha256` checksums), built by GitHub Actions:

- `nexa-1.1.0-x86_64-linux.tar.gz`
- `nexa-1.1.0-aarch64-linux.tar.gz`
- `nexa-1.1.0-x86_64-windows.zip`
- `nexa-1.1.0-x86_64-macos.tar.gz`

Each archive contains the `nexa` compiler binary (or `nexa.exe` on Windows), the LICENSE, the README, and the examples.
