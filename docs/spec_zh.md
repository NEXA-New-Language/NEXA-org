[English](spec.md) | [日本語](spec_ja.md) | 中文

# NEXA 语言规范 — v1.6

这是截至 1.7.0 版本的 NEXA 语言完整规范。NEXA 是一门小巧的、静态检查的语言，可直接编译为原生可执行文件。没有解释器，也没有字节码虚拟机。

## 1. 设计

- **小巧的语法。** 只有少数几种结构，没有类型注解，没有分号。
- **静态检查。** 作用域、绑定规则、操作数类型、动作参数个数和参数类型都在代码生成之前检查。
- **原生。** 编译器生成原生汇编并链接为真正的二进制文件。生成的程序在 Linux 和 macOS 上使用 System V AMD64 ABI，在 Windows 上使用 Windows x64 调用约定，在 ARM Linux 上使用 AAPCS64 ABI。
- **运行时检查。** 整数溢出、除以零和越界索引会触发陷阱，输出一条消息并以退出状态 1 退出，而不是悄悄产生错误的值。

## 2. 词法结构

- **语句**以换行分隔。分号是被禁止的。
- **行注释**以 `//` 开头，一直持续到行尾。
- **标识符**是变量、动作、结构体类型和字段的名称。
- **关键字和保留名：** `let`、`var`、`const`、`action`、`struct`、`app`、`state`、`if`、`else`、`while`、`repeat`、`return`、`import`、`and`、`or`、`not`、`true`、`false`。内置名称 `print`、`assert`、`len`、`append`、`remove_at`、`save_text`、`load_text` 和 `split` 是保留的，不能用作变量名或动作名。

## 3. 类型

NEXA 有四种标量类型和两种复合类型：

| 类型 | 值 | 示例 |
|------|--------|----------|
| `Int` | 64 位有符号整数 | `0`、`42`、`-7` |
| `Float` | 64 位浮点数 | `3.14`、`0.5` |
| `String` | UTF-8 文本 | `"hello"` |
| `Bool` | 真值 | `true`、`false` |
| `Array(T)` | 同一类型 `T` 的值的列表 | `[1, 2, 3]` |
| `Struct` | 一组命名字段 | `Point { x: 10, y: 20 }` |

语言中**没有类型注解**。类型是推断出来的：变量的类型来自其初始值，动作参数的类型则根据其使用和调用点推断。无法确定类型的参数默认为 `String`。相互冲突的使用是编译错误。

## 4. 绑定

```nexa
let name = "NEXA"   // immutable: cannot be reassigned
var score = 100     // mutable: can be reassigned
const limit = 10    // immutable constant
```

- `let` 和 `const` 绑定不可重新赋值。`var` 绑定可以重新赋值。
- 重新赋值不可变绑定是编译错误。
- 变量必须先声明后使用。遮蔽外层作用域的变量是允许的，但 `nexa lint` 会将其报告为警告。

## 5. 表达式

### 5.1 字面量

整数、浮点数、字符串和布尔字面量。字符串字面量使用双引号。

### 5.2 算术

`+`、`-`、`*`、`/`、`%` 可用于 `Int` 和 `Float`。操作数必须具有相同的类型。整数除法和取模在除以零以及 `MIN / -1` 溢出情况下会触发陷阱。

`+` 还可以连接字符串：`"Hello " + name`。字符串相等（`==`、`!=`）比较的是内容。

### 5.3 比较

`==`、`!=`、`<`、`<=`、`>`、`>=`。操作数必须具有相同的类型。整个数组不能比较；请改为比较它们的元素。整个结构体可以用 `==` 比较（逐字段比较；不同结构体类型永远不相等）。

### 5.4 布尔逻辑

`and`、`or`、`not`。词法分析器也接受 `&&`、`||`、`!`。条件必须是 `Bool`。

### 5.5 索引

```nexa
let scores = [10, 20, 30]
print(scores[1])   // 20
scores[0] = 99
```

索引必须是 `Int`。索引是边界检查的：负数或超出范围的索引会触发陷阱，输出 `index out of bounds` 并以 1 退出。

### 5.6 字段访问

```nexa
print(p.x)
p.x = 30
print(player.pos.x)  // nested access
```

### 5.7 调用

```nexa
print("hello")
print(len(scores))
let total = sum(scores)
```

### 5.8 `len`

`len()` 返回数组或字符串的长度。`len` 是一个保留名。

## 6. 语句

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

条件必须是 `Bool`。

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

计数值必须是整数表达式。

### 6.4 `return`

```nexa
action add(a, b) {
    return a + b
}
```

裸 `return` 会提前退出一个无返回值的动作。带值的 `return` 会把值交还给调用者；该值可以被绑定或在表达式中使用。同一个动作中的每个带值 `return` 必须具有相同的类型，且带值动作必须在每条路径上都返回（例如 `if`/`else` 的两个分支）。返回一个 void 值是错误的。在 UI 处理程序中使用带值 `return` 是错误的；裸 `return` 在那里是允许的。

### 6.5 赋值

```nexa
score = score + 1
scores[0] = 99
p.x = 30
```

只有 `var` 绑定、数组元素、结构体字段和 UI `state` 可以被赋值。

## 7. 动作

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

- 动作在顶层以 `action name(params) { ... }` 的形式声明。
- 没有参数类型注解，也没有返回类型注解。参数类型根据调用点和使用情况推断；返回类型根据 `return` 语句推断。
- 以错误的参数个数调用动作，或传入不匹配的参数类型，都是编译错误。
- 动作可以调用自身（递归）和彼此。

### 7.1 重载

多个动作可以共享同一个名称，根据其推断出的参数类型加以区分。一次调用会解析为与其参数类型兼容的最具体的重载——一个已经确定为参数类型的形参，优先于未确定的形参。没有匹配的重载，或两个重载同等匹配，都是错误。两个参数类型完全相同的重载会被拒绝。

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

这就是对单态陷阱的回答：一个定义不能接受两种类型，但两个定义可以。

## 8. 结构体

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

- 字段类型为 `Int`、`Float`、`String`、`Bool` 或另一个结构体名称。（数组目前还不能用作字段类型。）
- 结构体字面量必须恰好给出每个已声明字段一次。
- 允许前向引用：一个结构体可以引用之后声明的结构体。
- 结构体值是指向堆块的指针。`let q = p` 是同一块的别名：通过一个名称给字段赋值，通过另一个名称也能看到。
- 结构体可以作为动作参数（其类型根据调用点推断）和 UI 状态。
- 整个结构体可以打印（如 `Point{x: 1, y: 2.0}`），也可以用 `==` 比较（逐字段比较；不同结构体类型永远不相等）。
- 结构体块是引用计数的，包括其字符串和结构体字段，因此在循环中创建的结构体在被替换时会被释放。

## 9. 数组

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

- 数组字面量包含同一种类型的元素。嵌套数组可以正常工作：`[[1, 2], [3]]` 是 `Array(Array(Int))`。
- 空字面量会被拒绝（无法推断元素类型），混合元素类型也会被拒绝。
- 数组是带有长度头的堆值。`let b = a` 是同一组元素的别名：通过一个名称写入，通过另一个名称也能看到。
- 数组参数的元素类型根据调用点推断。
- 数组不能整体打印，也不能用 `==` 比较；请改为打印或比较其元素。
- 数组是引用计数的：被替换时会被释放。`append(arr, value)` 会就地追加（见第 11 节）。

## 10. 模块（导入）

将程序拆分到多个文件并复用库：

```nexa
import "utils.nexa"          // a file, relative to the importing file
import "lib/helpers.nexa"    // subdirectories work
import mylib                 // a package from nexa.toml [dependencies]
```

- `import "utils.nexa"` 加载一个相对于导入文件的文件。路径必须以 `.nexa` 结尾。
- `import mylib` 加载在 `nexa.toml` `[dependencies]` 中声明的包——可以是从包索引添加的（`nexa add mylib`）、从 git 仓库添加的（`nexa add --git <url>`），或从本地路径添加的（`nexa add mylib --path ../mylib`）；见第 16 节。它会解析为该包的入口文件。
- 被导入文件的语句在导入点按程序顺序运行，在导入文件的后续语句之前。其动作和声明成为同一个程序命名空间的一部分。
- 一个文件只会被加载一次，即使多个文件导入它（菱形导入可以正常工作）。循环导入是错误的，错误会显示导入链。
- 错误会标明其所在的文件，包括被导入的文件。
- 被导入的文件也可以存放 UI 程序的辅助动作。

## 11. 内置函数

| 内置函数 | 说明 |
|---------|-------------|
| `print(value)` | 打印 `Int`、`Float`、`String`、`Bool` 或结构体。整数值浮点数带小数点打印（如 `4.0`）。数组不能整体打印。 |
| `assert(condition)` | 参数必须是 `Bool`。断言失败时向 stderr 打印 `assertion failed` 并以状态 1 退出。 |
| `len(x)` | 返回数组或字符串的长度。 |
| `append(arr, value)` | 将值 `value` 追加到数组变量 `arr`。仅可作语句使用；就地修改数组。 |
| `remove_at(arr, index)` | 删除数组变量 `arr` 中下标为 `index` 的元素。仅可作语句使用；下标越界会触发 trap。 |
| `save_text(path, text)` | 用 `text` 覆盖 `path` 处的文件。仅可作语句使用。路径按原样使用（相对路径以工作目录为基准），没有沙盒。无法打开的路径是运行时错误。 |
| `load_text(path)` | 以 `String` 返回 `path` 处文件的内容；文件不存在时返回 `""`。 |
| `split(text, sep)` | 按 `sep` 的每次出现拆分 `text`，返回 `String` 数组。`split("", sep)` 是 `[]`；空分隔符返回 `[text]`。 |
| `now()` | Returns the current Unix time in seconds (`Int`). |
| `today()` | Returns the local date as `"YYYY-MM-DD"`. |
| `format_datetime(ts)` | Formats a Unix timestamp in local time as `"YYYY-MM-DD HH:MM:SS"`; out of range returns `""`. |
| `json_escape(s)` | Returns `s` escaped for inclusion in a JSON string (no surrounding quotes). |
| `json_has(json, key)` | Whether the top-level object in `json` has `key`. |
| `json_get_string/int/float/bool(json, key)` | Extracts a top-level key from a JSON object; missing or wrong-typed values return `""`/`0`/`0.0`/`false`. |
| `http_get(url)` / `http_post(url, body)` | HTTP via the system `curl`; returns the response body, or `""` on communication failure. |
| `http_get_headers(url, headers)` / `http_post_headers(url, body, headers)` | Like the above, with `[String]` headers of the form `"Name: value"`. |
| `http_status()` | Status code of the last HTTP request, or 0 if none or it failed. |

`print`、`assert`、`len`、`append`、`remove_at`、`save_text`、`load_text` 和 `split` 是保留名。

## 12. 内存模型

- **字符串**是引用计数的。每个字符串在数据之前带有一个 24 字节的头（长度、容量、引用计数）。计数为 0 表示该字符串是不朽的（字面量）。新字符串从 1 开始。
- 复制字符串变量，或将其作为动作参数传递时，会保留它。重新赋值变量、从动作返回，或完成一个临时值（打印或比较后丢弃的连接结果）时，会释放它。当计数降到 0 时，缓冲区会被释放。
- **结构体**以同样的方式引用计数，包括其字符串和结构体字段。
- **数组**与字符串和结构体一样采用引用计数（见第 9 节）。
- 字符串连接会过度分配，并且当字符串被唯一拥有时，`s = s + e` 会原地追加，因此在循环中构建长字符串时不会每次都重新分配。
- 在循环中重写字符串的长期运行程序会保持有限的内存占用，而不是每次重写都泄漏一个缓冲区。在循环中创建 1,000,000 个新字符串时，峰值内存保持在 1 MB 左右。

## 13. 运行时陷阱

以下情况会使程序向 stderr 输出一条消息并以退出状态 1 停止：

| 条件 | 消息 |
|-----------|---------|
| 整数溢出（`+`、`-`、`*`、一元 `-`、原地 `x = x ± e`） | `integer overflow` |
| 除以零或对零取模 | runtime error (division) |
| 有符号除法溢出（`MIN / -1`） | runtime error (division) |
| 数组索引越界（负数或过大） | `index out of bounds` |
| 断言失败 | `assertion failed` |

常量折叠器同样使用带检查的算术，因此溢出的常量表达式永远不会被悄悄折叠为错误的值。除以零或对零取模永远不会被折叠，因此它仍会在运行时触发陷阱。

## 14. 代码生成与优化

生成的程序是原生二进制文件。后端：

- 保持 16 字节栈对齐，并支持整数和浮点数的寄存器/栈参数。
- 对纯字面量表达式（算术、比较、布尔逻辑、字符串连接）应用常量折叠。
- 将整数自赋值（`i = i + 1`）转换为对变量槽位的一条 `add` 指令，将浮点自赋值转换为一条 `addsd`。
- 将变量与常量的比较转换为一条内存与立即数的 `cmp`，并让 `if`/`while` 条件直接根据标志位跳转。
- 对常量 `if` 条件只保留被执行的分支；`while false` 不生成任何代码。
- 将除以常量除数的除法削弱为移位（2 的幂）或 Granlund-Montgomery 魔法乘法。
- 将前四个整数/布尔/结构体/数组变量分配到被调用者保存寄存器（x86-64 上的 r12–r15，AArch64 上的 x19–x22），将前四个浮点变量分配到 xmm6–xmm9（AArch64 上的 d8–d11）。第四个之后的变量溢出到栈上，仍能正确计算。字符串变量保留在栈上；UI 状态保留在全局状态数组中。
- 默认加固二进制文件：在 Linux 上生成位置无关可执行文件，带完整 RELRO（`-z relro -z now`）和不可执行栈。

在用于基准测试的 10,000,000 次迭代求和循环中，这些优化将发布版二进制文件的运行时间从约 20 ms 降至约 12 ms，与同一循环的 `g++ -O2` 相当。

## 15. UI 程序

UI 程序是一个完整的程序：`app("Name") { ... }` 是唯一的顶层项。完整的 UI 规范见 [NEXA UI 1.6](ui_zh.md)。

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

UI 程序通过同一条流水线编译为原生二进制文件。UI 程序可以在 app 旁边包含动作声明，因此其事件处理程序可以调用辅助函数（包括重载的辅助函数）。UI 状态的类型根据其初始值推断（`Int`、`Float`、`String`、`Bool`、结构体或数组）。自 UI 1.6 起，树中还可以写列表渲染（`ForEach`）、条件渲染（`if` / `else if` / `else`）、`Tabs` 导航、`Scroll` 容器和样式属性（`color`、`font_size`、`bold`）。

## 16. 项目系统与 CLI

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

- 项目元数据位于 `nexa.toml`；已解析的包状态位于 `nexa.lock`。构建输出写入配置的 `build` 目录下。
- 依赖在 `nexa.toml` 中有三种形式：

  ```toml
  [dependencies]
  math = "0.1.0"
  helper = { git = "https://github.com/user/helper", tag = "v0.1.0" }
  local = { path = "../local" }
  ```

  纯版本字符串（`math = "0.1.0"`）是包索引中的一个确切版本。目前没有版本范围：版本仅用于精确匹配检查。git 依赖使用 `git = "<url>"`，并可选择性地加上 `tag`、`branch` 或 `rev`；如果同时给出多个，`rev` 优先。本地 `path` 形式保持不变。
- **包索引**是一个经过审核的 git 仓库 [NEXA-New-Language/nexa-index](https://github.com/NEXA-New-Language/nexa-index)，每个包一个文件（`packages/<name>.toml`）。`nexa add math`、`nexa add math@0.1.0` 和 `nexa add math --version 0.1.0` 都通过它解析；`nexa search [query]` 按名称和描述列出或搜索索引，不区分大小写。发布一个包就是向索引仓库提交 pull request。种子包 `math` 和 `strings` 已在索引中。目前还没有托管注册表：没有账户，也没有发布 API。
- **git 依赖**用 `nexa add --git <url>` 添加，可选择性地加上 `--tag v0.1.0`、`--branch main` 或 `--rev <sha>`。包名从该依赖自己的 `nexa.toml` 中读取。`nexa add helper --path ../helper` 仍然可以添加本地路径依赖。
- **获取依赖会调用系统的 `git`**，因此必须安装 `git`。编译器本身仍然只依赖 `serde` 和 `toml`，不包含 HTTP 客户端。获取的包缓存在 `~/.cache/nexa/git/`（Windows 上为 `%LOCALAPPDATA%\nexa\cache`）。`NEXA_CACHE_DIR` 可覆盖缓存目录，`NEXA_INDEX_URL` 可覆盖索引仓库，`NEXA_OFFLINE=1` 禁止获取。
- **`nexa.lock` 固定每个已获取依赖的完整提交 SHA**，形式为 `source = "git+<url>#<SHA>"`。已缓存的固定提交可以离线重新构建，普通构建不会重新获取已缓存的提交或分支；只有 `nexa update` 会获取并推进分支依赖。如果刷新索引失败，会发出警告并使用已缓存的索引。
- 依赖与之前一样会传递解析、进行循环检查，并在构建期间根据 `nexa.lock` 进行验证。
- **关于安全，直说：**没有构建时执行（没有 postinstall 脚本），但依赖代码在运行时以完全权限运行——`save_text` / `load_text` 没有沙盒——所以只添加你信任的包。对索引的信任建立在 pull request 审查之上。完整性建立在 `nexa.lock` 中固定的提交 SHA 之上，而不是辅助的 FNV 校验和之上。
- `nexa lint` 报告建议性警告而不使构建失败：从未被读取的未使用变量（`let` / `var` / `const`）、动作参数和 UI `state`（赋值是写入，不是读取）；从未被调用的未使用动作；遮蔽。警告会以文件、行、列和源代码行呈现，以 `Warning:` 开头，绝不会阻止编译。

## 17. v1.6 尚未实现的功能

如实记录的限制，以免让任何人感到意外：

- **UI 在 Intel Mac 上不受支持。** UI 程序在该目标上会 panic。
- **结构体字段不能是数组。**
- **块作用域退出时释放尚未实现。** 字符串和结构体在函数退出时和重新赋值时释放，而不是在块结束时释放。
- **常量除数强度削弱尚未移植到 AArch64。** ARM 始终调用 `__nexa_div` / `__nexa_mod` 辅助函数。
- **Mach-O 二进制文件无法在 Linux 上运行。** 这里没有 Mac 或 macOS 模拟器；macOS 测试验证的是汇编 + 链接，而不是运行时输出。
- **没有托管包注册表。** 包来自经过审核的索引仓库（发布即提交 pull request）、git URL 或本地路径；没有账户，也没有发布 API。
- **只有确切版本。** 索引依赖指定一个确切版本；目前没有版本范围。
- **获取依赖需要系统的 `git`。** 编译器会调用它，自身没有 HTTP 客户端。
- **空数组字面量需要能确定类型的使用。** `var xs = []` 在后续 `append`、赋值、参数或返回值能确定元素类型时可用；始终无法确定的 `[]` 是错误。
