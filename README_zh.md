[English](README.md) | [日本語](README_ja.md) | 中文

# NEXA

NEXA 是一门小巧的静态检查语言，可直接编译为原生可执行文件。执行路径中没有解释器，也没有字节码虚拟机：编译器用 Rust 编写，生成原生汇编并链接为真正的二进制文件。

NEXA 围绕三个理念构建：

- **简单。** 语法小巧，没有类型注解，没有分号。只要能读懂程序，就能预测它的行为。
- **执行快。** 原生代码、带检查的算术运算、寄存器分配，以及紧凑的编辑-运行-修复循环。
- **构建快。** 编译器本身约 1.2 MB，构建一个 hello-world 程序约需 30 毫秒。

## 快速上手

**安装预编译二进制文件（Linux x86-64、Intel macOS、Apple Silicon macOS、Windows x86-64、ARM Linux）：**

从 [GitHub Releases](https://github.com/NEXA-New-Language/nexa/releases/tag/v1.6.0) 下载对应平台的压缩包，或在 Linux x86-64 上执行：

```sh
./install.sh
```

**从源码安装：**

```sh
cargo install --git https://github.com/NEXA-New-Language/nexa --locked nexa
```

**Hello, NEXA：**

```sh
nexa new hello
cd hello
nexa run
```

```nexa
let name = "NEXA"
print("Hello " + name)
```

## v1.1 包含什么

1.1 版本是第一个感觉像一门完整语言的版本：

- **返回值**——动作可以返回一个值（`return a + b`），包括递归（`fib(10) = 55`）。
- **数组**——`[1, 2, 3]`、索引、`len()`，带边界检查。
- **结构体**——`struct Point { x: Int, y: Int }`、嵌套字段、引用计数。
- **导入**——`import "utils.nexa"`，以及用于包的 `import mylib`。
- **重载**——多个动作可以共享一个名字，按参数类型区分。
- **内存释放**——字符串和结构体采用引用计数；在循环中重写字符串的程序占用内存有界。
- **寄存器分配**——前四个整数和浮点变量保存在寄存器中。浮点循环从 65 毫秒降到 12 毫秒，与 C++ 和 Rust 在同一循环上的成绩持平。
- **四个原生目标平台**——x86-64 Linux、ARM Linux（树莓派、ARM 服务器）、Windows x86-64 和 Intel Mac。一门语言，四个二进制文件。
- **NEXA UI 1.0**——声明式 UI（`app("Counter") { ... }`），可编译为真正的原生窗口（GTK 3），也可以无头运行。

完整故事见[v1.0 到 v1.1](docs/v1.0-to-v1.1_zh.md)。

## v1.2–v1.6 的新内容

自 v1.1 以来，编译器增加了第五个目标平台和更广的 UI 支持：

- **v1.2**——修复了重载解析（由调用点的类型决定）；整数值浮点数打印为 `4.0`；结构体可以打印，也可以用 `==` 比较；数组采用引用计数并会被释放，新增了 `append(arr, value)` 内置函数；简单动作会被内联。
- **v1.3**——原生 Apple Silicon 后端（`aarch64-apple-darwin`）和用于交叉编译的 `--target` 标志：`nexa build --target aarch64-apple-darwin`。
- **v1.5**——UI 程序除了 Linux 之外，也可以在 Windows x86-64 和 Apple Silicon Mac 上编译。例外是 Intel Mac：UI 程序会在那里 panic。
- **v1.6**——NEXA UI 1.6：列表渲染（`ForEach`、`remove_at`）、文件持久化（`save_text` / `load_text` / `split`）、条件渲染（UI 树中的 `if`）、`Tabs` 导航、`Scroll` 和样式属性（`color` / `font_size` / `bold`）。另外，`nexa check` 现在会报告它找到的每一个错误，单文件运行也能像项目构建一样解析导入的重载。

## 包

依赖可以来自经过审核的包索引、git 仓库或本地路径：

```sh
nexa search            # 列出/搜索索引
nexa add math          # 从索引添加
nexa add math@0.1.0    # 确切的索引版本（--version 0.1.0 也可以）
nexa add --git https://github.com/user/helper --tag v0.1.0
nexa add helper --path ../helper
```

然后在程序中写 `import math`。索引是 [nexa-index](https://github.com/NEXA-New-Language/nexa-index) 仓库（每个包一个 `packages/<name>.toml` 文件；发布就是向它提交 pull request），种子包为 `math` 和 `strings`。目前还没有托管注册表——没有账户，没有发布 API——索引版本也只有确切版本，没有版本范围。获取依赖会调用系统的 `git`，因此必须安装 `git`；`nexa.lock` 固定每个依赖的完整提交 SHA，已缓存的包可以离线重新构建，只有 `nexa update` 会推进分支依赖。关于安全，直说：构建时不会运行任何东西，但依赖代码在运行时以完全权限运行（`save_text` / `load_text` 没有沙盒），所以只添加你信任的包。详情见[规范第 16 节](docs/spec_zh.md)。

## 文档

- [语言规范（v1.6）](docs/spec_zh.md)——整门语言，详尽无遗。
- [v1.0 到 v1.1](docs/v1.0-to-v1.1_zh.md)——NEXA 如何一步步演进，逐个功能讲述。
- [目标平台](docs/targets_zh.md)——五个原生目标平台及使用方法。
- [基准测试](docs/benchmarks_zh.md)——与 Python、Node、C++ 和 Rust 对比的实测数据。
- [NEXA UI 1.6](docs/ui_zh.md)——声明式 UI 语言。

## 编译器

编译器位于 [NEXA-New-Language/nexa](https://github.com/NEXA-New-Language/nexa)。它用 Rust 编写，仅依赖 `serde` 和 `toml`，以 MIT 许可证发布。

## 许可证

本站点及文档采用 MIT 许可证，与编译器相同。见 [LICENSE](LICENSE)。
