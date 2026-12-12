[English](ui.md) | 日本語 | [中文](ui_zh.md)

# NEXA UI

NEXA UIは、NEXAに組み込まれた宣言的UI言語です。UIプログラムはプログラム全体です。`app("Name") { ... }` が唯一のトップレベル項目です。他のNEXAプログラムと同じパイプラインでネイティブバイナリにコンパイルされます。バックエンドはネイティブUIランタイム（`src/ui/runtime.c`）であり、HTML、CSS、JS、ブラウザではありません。

UI 1.6の目標：凝ったアプリを、直感的に作れること。リスト、ファイルへの永続化、条件描画、タブ、スクロール、スタイリングはすべて、同じ小さな宣言的構文で1行で書けます。

## 最初のUIプログラム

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

## state

`state` は変更可能な値を宣言します。型は初期化子から推論されます（`Int`、`Float`、`String`、`Bool`、構造体、または配列）。stateが変わるたびにUIは再評価されます。stateはイベントハンドラ内で代入でき（`count = count + 1`）、アクション呼び出しで初期化することもできます（`state todos = load_todos()`）。

UIプログラムはappと並んでアクション宣言を含むことができるため、イベントハンドラはヘルパーを呼べます。オーバーロードされたものも含みます。

## コンポーネント

`Window`、`Column`、`Row`、`Container`、`Scroll`、`Text`、`Button`、`TextField`、`Checkbox`、`Spacer`、`Divider`、`Image`、`ForEach`、`Tabs`。加えて、ツリー内の `if` / `else if` / `else`。

共通のプロパティ：`width`、`height`、`padding`、`margin`、`spacing`、`background` と `color`（`"#RRGGBB"` 形式の文字列）、`font_size`、`bold`、`align`、`visible`。`title` と `size(w, h)` は `Window` のみです。`Window` はちょうど1つ必要です。

### リスト：ForEach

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

テンプレートは要素ごとに1回描画されます。`todo` は要素、`i` はそのインデックスで、テンプレートとそのハンドラの中で見えます（各行のハンドラは自分の行に対して作用します）。`append(todos, x)` はリストを伸ばし、`remove_at(todos, i)` は要素を1つ削除します（範囲外はトラップします）。

### 条件描画：if

```nexa
if len(todos) == 0 {
    Text("No tasks yet")
} else if screen == "Stats" {
    Text("Stats screen")
} else {
    Text("List screen")
}
```

選択された分岐だけが描画されます。プロパティを分岐の直下に置くことはできません。その中のコンポーネントに置いてください。

### ナビゲーション：Tabs

```nexa
state screen = "List"
...
Tabs(screen, ["List", "Stats"])
if screen == "List" { ... } else if screen == "Stats" { ... }
```

`Tabs` は `String` のstateに束縛されます。タブをクリックするとstateはそのラベルに設定され、`if` の分岐が画面を描画します。

### スクロール：Scroll

```nexa
Scroll {
    height(300)
    Column {
        ForEach(todo, i in todos) { Text(todo.title) }
    }
}
```

縦にスクロールするコンテナです。`height` でスクロール領域のサイズを指定します。

### スタイリングプロパティ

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

`color`/`background` は `"#RRGGBB"` を取ります（検証されます）。`font_size` は数値のポイント、`bold` はBoolです。プロパティの重複はエラーです。

## ファイル：save_text / load_text / split

言語レベルの組み込み関数です（UI専用ではありません）。文法の変更はありません。

- `save_text(path, text)` — ファイルを上書きします。開けないパスは実行時エラーです。
- `load_text(path)` — ファイルの内容、またはファイルが存在しない場合（初回起動）は `""`。
- `split(text, sep)` — `[String]` の断片。`split("", sep)` は `[]`、空の区切り文字は `[text]` を返し、末尾の区切り文字は最後に空の断片を生みます。

パスは与えられたとおりに、作業ディレクトリからの相対パスとして使われます。サンドボックスはありません。

```nexa
action load_todos() {
    let lines = split(load_text("todos.txt"), "\n")
    ...
}
```

08-todoデモは、これらすべてを組み合わせた、永続化するTODOアプリです。

## イベント

- `Button` の `on_click { ... }`。
- `TextField`（String）と `Checkbox`（Bool）の `on_change(value) { ... }`。

ハンドラの本体は通常のNEXA文です。`TextField` と `Checkbox` は、対応する型の `state` 変数に束縛しなければなりません。ハンドラ内の値付き `return` はエラーです。素の `return` は許されます。

## バックエンド

- **ウィンドウバックエンド（GTK 3）。** ディスプレイが利用できる場合、バイナリは実際のネイティブウィンドウを開き、イベントのたびにウィジェットをその場で更新します。GTKは手書きの宣言でリンクします。ビルドマシンでGTKがリンクできない場合でも、プログラムはビルドでき、ヘッドレスで動作します。動的な領域（`ForEach`、`if`、`Tabs`）は描画のたびに再構築されるため、その中の状態を持つウィジェットは再描画でフォーカスを失うことがあります。
- **ヘッドレスバックエンド。** それ以外の場合、および `NEXA_UI_HEADLESS=1` の場合、バイナリはUIツリーのスナップショットを標準出力に表示し、標準入力からイベントを読み取ります。`click <button or tab label>`、`type <field key> <value>`、`toggle <checkbox key>`、`help`、`quit`（EOFでも終了します）。イベントごとに再描画されるため、stateの変化は次のスナップショットで見えます。これがテストで使うバックエンドです。

## サンプル

コンパイラリポジトリには3つのサンプルがあります。`ui_counter.nexa`、`ui_form.nexa`、`ui_calculator.nexa` です。計算機はエンドツーエンドで検証済みです。7+8=15、9*6=54、8/2=4、5/0→0。nexa-demoリポジトリには、UI 1.6の全機能を使う、永続化するTODOアプリ `08-todo` が追加されています。

## 制限

- UIはx86-64 Linux、ARM Linux、Windows x86-64、Apple Silicon Macでサポートされています。Intel MacではUIプログラムはサポートされていません。
- WindowsとApple Silicon MacのUIプログラムは、今のところヘッドレスでの動作しか確認されていません。実際のウィンドウはまだ観測されていません。Apple SiliconのUIバイナリはリンク済みですが、一度も実行されていません。
- ファイルパスはアプリが指定し、サンドボックスはありません。相対パスは作業ディレクトリに対して解決されます。
- 空の配列リテラルはまだ要素型を推論できません（`var todos = []` はエラーです）。ダミー要素から始めて、それを `remove_at` してください。08-todoがそうしています。
- UIランタイムはC（`src/ui/runtime.c`）で、コンパイラに組み込まれ、リンク時にそのまま書き出されます。
- Qtは検討されましたが却下されました。UIはGTK 3とヘッドレスバックエンドのままです。
