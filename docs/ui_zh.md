[English](ui.md) | [日本語](ui_ja.md) | 中文

# NEXA UI

NEXA UI 是内置于 NEXA 的声明式 UI 语言。一个 UI 程序就是一个完整的程序：`app("Name") { ... }` 是唯一的顶层项。它通过与任何其他 NEXA 程序相同的流水线编译为原生二进制文件——后端是一个原生 UI 运行时（`src/ui/runtime.c`），而不是 HTML、CSS、JS 或浏览器。

UI 1.6 的目标：以直观的方式构建精致的应用。列表、文件持久化、条件渲染、标签页、滚动和样式，在同一套小巧的声明式语法中都只需一行。

## 第一个 UI 程序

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

            Button("Reset") {
                on_click {
                    count = 0
                }
            }
        }
    }
}
```

## 状态

`state` 声明一个可变的值。它的类型从初始值推断——`Int`、`Float`、`String`、`Bool`、结构体或数组——每当状态变化时，UI 都会重新求值。状态可以在事件处理器内赋值（`count = count + 1`），也可以由一次动作调用初始化（`state todos = load_todos()`）。

一个 UI 程序可以在 app 旁边包含动作声明，因此事件处理器可以调用辅助函数，包括重载的函数。

## 组件

`Window`、`Column`、`Row`、`Container`、`Scroll`、`Text`、`Button`、`TextField`、`Checkbox`、`Spacer`、`Divider`、`Image`、`ForEach` 和 `Tabs`，以及树中的 `if` / `else if` / `else`。

通用属性：`width`、`height`、`padding`、`margin`、`spacing`、`background` 和 `color`（`"#RRGGBB"` 字符串）、`font_size`、`bold`、`align` 和 `visible`。`title` 和 `size(w, h)` 仅属于 `Window`。必须恰好有一个 `Window`。

### 列表：ForEach

```nexa
ForEach(todo, i in todos) {
    Row {
        Text(todo.title)
        Button("Delete " + todo.title) {
            on_click { remove_at(todos, i) }
        }
    }
}
```

模板为每个元素渲染一次；`todo` 是元素，`i` 是它的索引，在模板及其处理器内可见（每行的处理器作用于它自己的行）。`append(todos, x)` 使列表增长，`remove_at(todos, i)` 删除一个元素（越界会陷阱）。

### 条件渲染：if

```nexa
if len(todos) == 0 {
    Text("No tasks yet")
} else if screen == "Stats" {
    Text("Stats screen")
} else {
    Text("List screen")
}
```

只有被选中的分支会被渲染。属性不能直接放在分支中——请把它放在分支内的组件上。

### 导航：Tabs

```nexa
state screen = "List"
...
Tabs(screen, ["List", "Stats"])
if screen == "List" { ... } else if screen == "Stats" { ... }
```

`Tabs` 绑定到一个 `String` 状态；点击标签页会把状态设置为该标签，`if` 分支则渲染各个画面。

### 滚动：Scroll

```nexa
Scroll {
    height(300)
    Column {
        ForEach(todo, i in todos) { Text(todo.title) }
    }
}
```

一个垂直滚动的容器；`height` 决定滚动区域的大小。

### 样式属性

```nexa
Text("Title") {
    color("#1E90FF")
    font_size(24)
    bold(true)
}
Button("Add") {
    background("#1E90FF")
    color("#FFFFFF")
    bold(true)
    on_click { ... }
}
```

`color`/`background` 接受 `"#RRGGBB"`（会校验），`font_size` 是数值点数，`bold` 是 Bool。重复的属性是错误。

## 文件：save_text / load_text / split

语言层面的内置函数（并非 UI 专属），没有语法变更：

- `save_text(path, text)` —— 覆盖一个文件。无法打开的路径是运行时错误。
- `load_text(path)` —— 文件内容，或当文件不存在时（首次启动）为 `""`。
- `split(text, sep)` —— `[String]` 片段；`split("", sep)` 是 `[]`，空分隔符返回 `[text]`，末尾的分隔符会产生一个最后的空片段。

路径按给定的样子使用，相对于工作目录。没有沙箱。

```nexa
action load_todos() {
    let lines = split(load_text("todos.txt"), "\n")
    ...
}
```

08-todo 示例将这一切组合成一个持久化的待办事项应用。

## 事件

- `Button` 上的 `on_click { ... }`。
- `TextField`（String）和 `Checkbox`（Bool）上的 `on_change(value) { ... }`。

处理器主体是普通的 NEXA 语句。`TextField` 和 `Checkbox` 必须绑定到一个类型匹配的 `state` 变量。在处理器内使用带值的 `return` 是错误；裸 `return` 是允许的。

## 后端

- **窗口后端（GTK 3）。**有显示器可用时，二进制文件会打开一个真正的原生窗口，并在每次事件后就地更新其控件。GTK 通过手写的声明链接；如果构建机器上无法链接 GTK，程序仍能构建并以无头模式运行。动态区域（`ForEach`、`if`、`Tabs`）在每次渲染时都会重建，因此其中的有状态控件可能在重新渲染时失去焦点。
- **无头后端。**其他情况下，以及设置了 `NEXA_UI_HEADLESS=1` 时，二进制文件会把 UI 树的快照打印到标准输出，并从标准输入读取事件：`click <button or tab label>`、`type <field key> <value>`、`toggle <checkbox key>`、`help`、`quit`（EOF 也会退出）。每个事件都会重新渲染，因此状态变化会在下一次快照中可见。这是测试使用的后端。

## 示例

编译器仓库附带三个示例：`ui_counter.nexa`、`ui_form.nexa` 和 `ui_calculator.nexa`。计算器已端到端验证：7+8=15、9*6=54、8/2=4、5/0→0。nexa-demo 仓库新增了 `08-todo`，一个使用全部 UI 1.6 功能的持久化待办事项应用。

## 限制

- UI 支持 x86-64 Linux、ARM Linux、Windows x86-64 和 Apple Silicon Mac。Intel Mac 上不支持 UI 程序。
- Windows 和 Apple Silicon Mac 上的 UI 程序目前仅在无头模式下验证过，尚未观察到真实窗口。Apple Silicon 的 UI 二进制文件已链接，但从未执行过。
- 文件路径由应用指定，没有沙箱；相对路径相对于工作目录解析。
- 空数组字面量还不能推断其元素类型（`var todos = []` 是错误）；请从一个虚拟元素开始并对它使用 `remove_at`，正如 08-todo 所做的那样。
- UI 运行时是 C 代码（`src/ui/runtime.c`），嵌入在编译器中，在链接时原样写出。
- Qt 曾被考虑过但被否决；UI 仍使用 GTK 3 和无头后端。
