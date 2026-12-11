[English](ui.md) | 日本語 | [中文](ui_zh.md)

# NEXA UI 1.0

NEXA UIは、NEXAに組み込まれた宣言的UI言語です。UIプログラムはプログラム全体です。`app("Name") { ... }` が唯一のトップレベル項目です。他のNEXAプログラムと同じパイプラインでネイティブバイナリにコンパイルされます。バックエンドはネイティブUIランタイム（`src/ui/runtime.c`）であり、HTML、CSS、JS、ブラウザではありません。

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

`state` は変更可能な値を宣言します。型は初期化子から推論されます（`Int`、`Float`、`String`、`Bool`）。stateが変わるたびにUIは再評価されます。stateはイベントハンドラ内で代入できます（`count = count + 1`）。

UIプログラムはappと並んでアクション宣言を含むことができるため、イベントハンドラはヘルパーを呼べます。オーバーロードされたものも含みます。

## コンポーネント

`Window`、`Column`、`Row`、`Container`、`Text`、`Button`、`TextField`、`Checkbox`、`Spacer`、`Divider`、`Image`。

共通のプロパティ：`width`、`height`、`padding`、`margin`、`spacing`、`background`（`"#RRGGBB"` 形式の文字列）、`align`、`visible`。`title` と `size(w, h)` は `Window` のみです。`Window` はちょうど1つ必要です。

## イベント

- `Button` の `on_click { ... }`。
- `TextField`（String）と `Checkbox`（Bool）の `on_change(value) { ... }`。

ハンドラの本体は通常のNEXA文です。`TextField` と `Checkbox` は、対応する型の `state` 変数に束縛しなければなりません。ハンドラ内の値付き `return` はエラーです。素の `return` は許されます。

## バックエンド

- **ウィンドウバックエンド（GTK 3）。** ディスプレイが利用できる場合、バイナリは実際のネイティブウィンドウを開き、イベントのたびにウィジェットをその場で更新します。GTKは手書きの宣言でリンクします。ビルドマシンでGTKがリンクできない場合でも、プログラムはビルドでき、ヘッドレスで動作します。
- **ヘッドレスバックエンド。** それ以外の場合、および `NEXA_UI_HEADLESS=1` の場合、バイナリはUIツリーのスナップショットを標準出力に表示し、標準入力からイベントを読み取ります。`click <button label>`、`type <field key> <value>`、`toggle <checkbox key>`、`help`、`quit`（EOFでも終了します）。イベントごとに再描画されるため、stateの変化は次のスナップショットで見えます。これがテストで使うバックエンドです。

## サンプル

コンパイラリポジトリには3つのサンプルがあります。`ui_counter.nexa`、`ui_form.nexa`、`ui_calculator.nexa` です。計算機はエンドツーエンドで検証済みです。7+8=15、9*6=54、8/2=4、5/0→0。

## 制限

- UIはx86-64 Linux、ARM Linux、Windows x86-64、Apple Silicon Macでサポートされています。Intel MacではUIプログラムはサポートされていません。
- WindowsとApple Silicon MacのUIプログラムは、今のところヘッドレスでの動作しか確認されていません。実際のウィンドウはまだ観測されていません。
- UIランタイムはC（`src/ui/runtime.c`）で、コンパイラに組み込まれ、リンク時にそのまま書き出されます。
- Qtは検討されましたが却下されました。UIはGTK 3とヘッドレスバックエンドのままです。
