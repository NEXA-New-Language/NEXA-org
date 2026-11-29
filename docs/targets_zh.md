[English](targets.md) | [日本語](targets_ja.md) | 中文

# 目标平台

NEXA 可为四个目标平台编译原生二进制文件。一门语言，四个二进制文件，同一个程序在每个平台上的行为完全相同。

## 四个目标平台

| 目标平台 | Triple | 后端 | 状态 |
|--------|--------|---------|--------|
| x86-64 Linux | `x86_64-unknown-linux-gnu` | `src/codegen/x86_64.rs` | 完整，包括 UI |
| ARM Linux | `aarch64-unknown-linux-gnu` | `src/codegen/aarch64.rs` | 除 UI 和常数除数强度削弱外完整 |
| Windows x86-64 | `x86_64-pc-windows-gnu` | `src/codegen/win64.rs` | 除 UI 外完整 |
| Intel Mac | `x86_64-apple-darwin` | `src/codegen/macos.rs` | 除 UI 外完整；二进制文件无法在 Linux 上运行 |

没有原生的 ARM Windows 或 Apple Silicon macOS。Prism（Windows）和 Rosetta 2（macOS）的翻译功能可覆盖这些机器。

## 后端有何不同

四个后端共享相同的堆布局，因此程序的数据在每个目标平台上的行为完全相同：24 字节字符串头（长度、容量、引用计数）、24 字节数组头（长度、容量、共享标志），以及结构体的 8 字节引用计数头加每个字段 8 字节。带检查的算术运算、引用计数和边界检查在各处的工作方式都相同。

不同的是机器本身：

- **x86-64 Linux**——System V AMD64 ABI。整数和布尔变量保存在被调用者保存寄存器 r12–r15 中，浮点变量保存在 xmm6–xmm9 中（调用者保存，在调用前后溢出到栈上）。PIE + 完整 RELRO + 不可执行栈。
- **AArch64**——AAPCS64。值保存在 x0/d0 中，整数变量保存在被调用者保存寄存器 x19–x22 中，浮点变量保存在被调用者保存寄存器 d8–d11 中。堆布局相同，带检查的算术运算相同。
- **Windows x86-64**——Windows x64 调用约定：整数参数使用 rcx/rdx/r8/r9，浮点参数使用 xmm0–xmm3，返回地址下方有 32 字节影子空间。浮点变量保存在 xmm6–xmm9 中，在 Windows 上它们是被调用者保存的（与 Linux 不同），因此在调用前后永远不需要溢出。运行时辅助函数调用 MinGW CRT。
- **Intel Mac**——与 Linux 相同的 System V 调用约定，因此参数传递、寄存器分配、魔法除法和窥孔优化都不变。变化的是输出格式：Mach-O 段（`__TEXT,__text` / `__TEXT,__const` / `__DATA,__data`），每个 C 符号都加 `_` 前缀（`_main`、`_printf`、`___nexa_runtime_error`），运行时辅助函数调用 macOS libc。

## 选择目标平台

目前通过库 API 选择目标平台：

```rust
use nexa::{compile_to_binary_for_target, Target};

compile_to_binary_for_target("main.nexa", &source, "out", Target::Win64)?;
```

`Target` 有四个变体：`X86_64`、`Aarch64`、`Win64`、`Macos`。`Target::from_str` 接受 `x86_64`、`aarch64`、`win64`、`macos`、`x86_64-macos`、`darwin` 和 `intel-mac`。

**CLI 的 `--target` 标志尚未接通。**`nexa build` 和 `nexa run` 始终为 x86-64 Linux 构建。接通它是 v1.1 之后的下一步。

## 交叉编译工具链

每个非原生目标平台通过交叉编译器链接，由环境变量选择：

| 目标平台 | 变量 | 默认值 |
|--------|----------|---------|
| AArch64 | `NEXA_AARCH64_CC` | `aarch64-linux-gnu-gcc` |
| Windows | `NEXA_WIN64_CC` | `x86_64-w64-mingw32-gcc-posix` |
| macOS | `NEXA_MACOS_CC` | `zig cc -target x86_64-macos.11.0-none` |

- 设置了 `NEXA_AARCH64_SYSROOT` 时，AArch64 还会使用 `--sysroot=$NEXA_AARCH64_SYSROOT`。
- macOS 使用 Zig，因为 Zig 内置了 macOS SDK，可以在 Linux 上汇编并链接 Mach-O 二进制文件。

在 GitHub Actions 上，发布工作流通过 `apt install gcc-aarch64-linux-gnu` 和 `gcc-mingw-w64-x86-64` 安装这些工具，并为 macOS 安装 `cargo-zigbuild`。

## 测试每个目标平台

- **x86-64 Linux**——测试直接运行构建好的程序。
- **AArch64**——工具链存在时，测试构建小程序并在 `qemu-aarch64-static` 下运行；否则空跑通过。
- **Windows**——工具链存在时，测试在 Wine 下运行（并行 Wine 运行会被串行化，`\r\n` 输出会被规范化）；否则空跑通过。
- **Intel Mac**——测试验证汇编代码，并验证程序能通过 Zig 汇编和链接为有效的 Mach-O 64 位 x86_64 可执行文件；否则空跑通过。Mach-O 二进制文件无法在 Linux 上运行，因此这里不验证运行时输出；第一次真正的运行时测试需要一台真正的 Intel Mac 或 Rosetta 2。

## 发布产物

每个 v1.1.0 版本发布四个压缩包（外加 `.sha256` 校验文件），由 GitHub Actions 构建：

- `nexa-1.1.0-x86_64-linux.tar.gz`
- `nexa-1.1.0-aarch64-linux.tar.gz`
- `nexa-1.1.0-x86_64-windows.zip`
- `nexa-1.1.0-x86_64-macos.tar.gz`

每个压缩包包含 `nexa` 编译器二进制文件（Windows 上为 `nexa.exe`）、LICENSE、README 和示例。
