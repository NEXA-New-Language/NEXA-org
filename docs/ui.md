English | [日本語](ui_ja.md) | [中文](ui_zh.md)

# NEXA UI 1.0

NEXA UI is a declarative UI language built into NEXA. A UI program is a whole program: `app("Name") { ... }` is the only top-level item. It compiles to a native binary through the same pipeline as any other NEXA program — the backend is a native UI runtime (`src/ui/runtime.c`), not HTML, CSS, JS, or a browser.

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

`state` declares a mutable value. Its type is inferred from the initializer — `Int`, `Float`, `String`, or `Bool` — and the UI re-evaluates whenever state changes. State can be assigned inside event handlers (`count = count + 1`).

A UI program may contain action declarations alongside the app, so event handlers can call helpers, including overloaded ones.

## Components

`Window`, `Column`, `Row`, `Container`, `Text`, `Button`, `TextField`, `Checkbox`, `Spacer`, `Divider`, and `Image`.

Common properties: `width`, `height`, `padding`, `margin`, `spacing`, `background` (a `"#RRGGBB"` string), `align`, and `visible`. `title` and `size(w, h)` are on `Window` only. Exactly one `Window` is required.

## Events

- `on_click { ... }` on `Button`.
- `on_change(value) { ... }` on `TextField` (String) and `Checkbox` (Bool).

Handler bodies are normal NEXA statements. `TextField` and `Checkbox` must be bound to a `state` variable of the matching type. A valued `return` inside a handler is an error; a bare `return` is allowed.

## Backends

- **Windowed backend (GTK 3).** When a display is available, the binary opens a real native window and updates its widgets in place after every event. GTK is linked through hand-written declarations; if GTK cannot be linked on the build machine, the program still builds and runs headless.
- **Headless backend.** Otherwise, and with `NEXA_UI_HEADLESS=1`, the binary prints a snapshot of the UI tree to stdout and reads events from stdin: `click <button label>`, `type <field key> <value>`, `toggle <checkbox key>`, `help`, `quit` (EOF also exits). Each event re-renders, so state changes are visible in the next snapshot. This is the backend the tests use.

## Examples

The compiler repository ships three examples: `ui_counter.nexa`, `ui_form.nexa`, and `ui_calculator.nexa`. The calculator was verified end to end: 7+8=15, 9*6=54, 8/2=4, 5/0→0.

## Limitations

- UI is supported on x86-64 Linux, ARM Linux, Windows x86-64, and Apple Silicon Mac. UI programs are not supported on Intel Mac.
- UI programs on Windows and Apple Silicon Mac have only been exercised headless so far; a real window has not been observed yet.
- The UI runtime is C (`src/ui/runtime.c`), embedded in the compiler and written out verbatim at link time.
- Qt was considered and declined; the UI stays with GTK 3 and the headless backend.
