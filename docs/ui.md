English | [日本語](ui_ja.md) | [中文](ui_zh.md)

# NEXA UI

NEXA UI is a declarative UI language built into NEXA. A UI program is a whole program: `app("Name") { ... }` is the only top-level item. It compiles to a native binary through the same pipeline as any other NEXA program — the backend is a native UI runtime (`src/ui/runtime.c`), not HTML, CSS, JS, or a browser.

UI 1.6 goal: fancy apps, built intuitively. Lists, file persistence, conditional rendering, tabs, scrolling, and styling are all one-liners in the same small declarative syntax.

## A first UI program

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

## State

`state` declares a mutable value. Its type is inferred from the initializer — `Int`, `Float`, `String`, `Bool`, a struct, or an array — and the UI re-evaluates whenever state changes. State can be assigned inside event handlers (`count = count + 1`), and initialized from an action call (`state todos = load_todos()`).

A UI program may contain action declarations alongside the app, so event handlers can call helpers, including overloaded ones.

## Components

`Window`, `Column`, `Row`, `Container`, `Scroll`, `Text`, `Button`, `TextField`, `Checkbox`, `Spacer`, `Divider`, `Image`, `ForEach`, and `Tabs`, plus `if` / `else if` / `else` in the tree.

Common properties: `width`, `height`, `padding`, `margin`, `spacing`, `background` and `color` (`"#RRGGBB"` strings), `font_size`, `bold`, `align`, and `visible`. `title` and `size(w, h)` are on `Window` only. Exactly one `Window` is required.

### Lists: ForEach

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

The template renders once per element; `todo` is the element and `i` its index, visible inside the template and its handlers (each row's handler acts on its own row). `append(todos, x)` grows the list, `remove_at(todos, i)` deletes one element (out of range traps).

### Conditional rendering: if

```nexa
if len(todos) == 0 {
    Text("No tasks yet")
} else if screen == "Stats" {
    Text("Stats screen")
} else {
    Text("List screen")
}
```

Only the taken branch renders. Properties cannot sit directly in a branch — put them on a component inside it.

### Navigation: Tabs

```nexa
state screen = "List"
...
Tabs(screen, ["List", "Stats"])
if screen == "List" { ... } else if screen == "Stats" { ... }
```

`Tabs` is bound to a `String` state; clicking a tab sets the state to that label, and `if` branches render the screens.

### Scrolling: Scroll

```nexa
Scroll {
    height(300)
    Column {
        ForEach(todo, i in todos) { Text(todo.title) }
    }
}
```

A vertically scrolling container; `height` sizes the scroll area.

### Styling props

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

`color`/`background` take `"#RRGGBB"` (validated), `font_size` is numeric points, `bold` is Bool. Duplicate props are an error.

## Files: save_text / load_text / split

Language-level builtins (not UI-only), no grammar change:

- `save_text(path, text)` — overwrite a file. A path that cannot be opened is a runtime error.
- `load_text(path)` — file contents, or `""` when the file does not exist (first launch).
- `split(text, sep)` — `[String]` pieces; `split("", sep)` is `[]`, an empty separator returns `[text]`, a trailing separator yields a final empty piece.

Paths are used exactly as given, relative to the working directory. There is no sandbox.

```nexa
action load_todos() {
    let lines = split(load_text("todos.txt"), "\n")
    ...
}
```

The 08-todo demo combines all of this into a persistent todo app.

## Events

- `on_click { ... }` on `Button`.
- `on_change(value) { ... }` on `TextField` (String) and `Checkbox` (Bool).

Handler bodies are normal NEXA statements. `TextField` and `Checkbox` must be bound to a `state` variable of the matching type. A valued `return` inside a handler is an error; a bare `return` is allowed.

## Backends

- **Windowed backend (GTK 3).** When a display is available, the binary opens a real native window and updates its widgets in place after every event. GTK is linked through hand-written declarations; if GTK cannot be linked on the build machine, the program still builds and runs headless. Dynamic regions (`ForEach`, `if`, `Tabs`) are rebuilt on every render, so stateful widgets inside them can lose focus on re-render.
- **Headless backend.** Otherwise, and with `NEXA_UI_HEADLESS=1`, the binary prints a snapshot of the UI tree to stdout and reads events from stdin: `click <button or tab label>`, `type <field key> <value>`, `toggle <checkbox key>`, `help`, `quit` (EOF also exits). Each event re-renders, so state changes are visible in the next snapshot. This is the backend the tests use.

## Examples

The compiler repository ships three examples: `ui_counter.nexa`, `ui_form.nexa`, and `ui_calculator.nexa`. The calculator was verified end to end: 7+8=15, 9*6=54, 8/2=4, 5/0→0. The nexa-demo repository adds `08-todo`, a persistent todo app using every UI 1.6 feature.

## Limitations

- UI is supported on x86-64 Linux, ARM Linux, Windows x86-64, and Apple Silicon Mac. UI programs are not supported on Intel Mac.
- UI programs on Windows and Apple Silicon Mac have only been exercised headless so far; a real window has not been observed yet. The Apple Silicon UI binary has been linked but never executed.
- File paths are app-specified with no sandbox; relative paths resolve against the working directory.
- An empty array literal cannot infer its element type yet (`var todos = []` is an error); start from a dummy element and `remove_at` it, as 08-todo does.
- The UI runtime is C (`src/ui/runtime.c`), embedded in the compiler and written out verbatim at link time.
- Qt was considered and declined; the UI stays with GTK 3 and the headless backend.
