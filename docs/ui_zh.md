[English](ui.md) | [日本語](ui_ja.md) | 中文

# NEXA UI 1.0

NEXA UI 是内置于 NEXA 的声明式 UI 语言。一个 UI 程序就是一个完整的程序：`app("Name") { ... }` 是唯一的顶层项。它通过与任何其他 NEXA 程序相同的流水线编译为原生二进制文件——后端是一个原生 UI 运行时（`src/ui/runtime.c`），而不是 HTML、CSS、JS 或浏览器。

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

`state` 声明一个可变的值。它的类型从初始值推断——`Int`、`Float`、`String` 或 `Bool`——每当状态变化时，UI 都会重新求值。状态可以在事件处理器内赋值（`count = count + 1`）。

一个 UI 程序可以在 app 旁边包含动作声明，因此事件处理器可以调用辅助函数，包括重载的函数。

## 组件

`Window`、`Column`、`Row`、`Container`、`Text`、`Button`、`TextField`、`Checkbox`、`Spacer`、`Divider` 和 `Image`。

通用属性：`width`、`height`、`padding`、`margin`、`spacing`、`background`（一个 `"#RRGGBB"` 字符串）、`align` 和 `visible`。`title` 和 `size(w, h)` 仅属于 `Window`。必须恰好有一个 `Window`。

## 事件

- `Button` 上的 `on_click { ... }`。
- `TextField`（String）和 `Checkbox`（Bool）上的 `on_change(value) { ... }`。

处理器主体是普通的 NEXA 语句。`TextField` 和 `Checkbox` 必须绑定到一个类型匹配的 `state` 变量。在处理器内使用带值的 `return` 是错误；裸 `return` 是允许的。

## 后端

- **窗口后端（GTK 3）。**有显示器可用时，二进制文件会打开一个真正的原生窗口，并在每次事件后就地更新其控件。GTK 通过手写的声明链接；如果构建机器上无法链接 GTK，程序仍能构建并以无头模式运行。
- **无头后端。**其他情况下，以及设置了 `NEXA_UI_HEADLESS=1` 时，二进制文件会把 UI 树的快照打印到标准输出，并从标准输入读取事件：`click <button label>`、`type <field key> <value>`、`toggle <checkbox key>`、`help`、`quit`（EOF 也会退出）。每个事件都会重新渲染，因此状态变化会在下一次快照中可见。这是测试使用的后端。

## 示例

编译器仓库附带三个示例：`ui_counter.nexa`、`ui_form.nexa` 和 `ui_calculator.nexa`。计算器已端到端验证：7+8=15、9*6=54、8/2=4、5/0→0。

## 限制

- UI 支持 x86-64 Linux、ARM Linux、Windows x86-64 和 Apple Silicon Mac。Intel Mac 上不支持 UI 程序。
- Windows 和 Apple Silicon Mac 上的 UI 程序目前仅在无头模式下验证过，尚未观察到真实窗口。
- UI 运行时是 C 代码（`src/ui/runtime.c`），嵌入在编译器中，在链接时原样写出。
- Qt 曾被考虑过但被否决；UI 仍使用 GTK 3 和无头后端。
