[English](spec.md) | 日本語 | [中文](spec_zh.md)

# NEXA言語仕様 — v1.6

これは、バージョン1.7.0時点のNEXA言語の完全な仕様です。NEXAは小さく静的にチェックされる言語で、ネイティブ実行ファイルへ直接コンパイルします。インタプリタもバイトコードVMもありません。

## 1. 設計

- **小さな文法。** わずかな構文要素、型注釈なし、セミコロンなし。
- **静的にチェックされる。** スコープ、束縛の規則、オペランドの型、アクションのアリティ、引数の型はすべて、コード生成の前にチェックされる。
- **ネイティブ。** コンパイラはネイティブアセンブリを出力し、実際のバイナリをリンクする。生成されるプログラムは、LinuxとmacOSではSystem V AMD64 ABI、WindowsではWindows x64呼び出し規約、ARM LinuxではAAPCS64 ABIを使う。
- **実行時にチェックされる。** 整数オーバーフロー、ゼロ除算、範囲外インデックスは、間違った値を黙って生むのではなく、メッセージ付きでトラップし、終了ステータス1で終了する。

## 2. 字句構造

- **文**は改行で区切られる。セミコロンは禁止。
- **行コメント**は `//` で始まり、行末まで続く。
- **識別子**は、変数、アクション、構造体型、フィールドの名前。
- **キーワードと予約名：** `let`、`var`、`const`、`action`、`struct`、`app`、`state`、`if`、`else`、`while`、`repeat`、`return`、`import`、`and`、`or`、`not`、`true`、`false`。組み込み名の `print`、`assert`、`len`、`append`、`remove_at`、`save_text`、`load_text`、`split` も予約されており、変数名やアクション名には使えない。

## 3. 型

NEXAには4つのスカラー型と2つの複合型がある。

| 型 | 値 | 例 |
|------|--------|----------|
| `Int` | 64ビット符号付き整数 | `0`、`42`、`-7` |
| `Float` | 64ビット浮動小数点 | `3.14`、`0.5` |
| `String` | UTF-8テキスト | `"hello"` |
| `Bool` | 真偽値 | `true`、`false` |
| `Array(T)` | 1つの型 `T` の値のリスト | `[1, 2, 3]` |
| `Struct` | 名前付きフィールドのグループ | `Point { x: 10, y: 20 }` |

言語には**型注釈はない**。型は推論される。変数の型は初期化子から、アクションパラメータの型は使い方と呼び出し箇所から推論される。型を特定できないパラメータはデフォルトで `String` になる。矛盾する使い方はコンパイルエラーになる。

## 4. 束縛

```nexa
let name = "NEXA"   // immutable: cannot be reassigned
var score = 100     // mutable: can be reassigned
const limit = 10    // immutable constant
```

- `let` と `const` の束縛は再代入できない。`var` の束縛はできる。
- 不変の束縛に再代入するとコンパイルエラーになる。
- 変数は使う前に宣言しなければならない。外側のスコープの変数をシャドウすることは許されるが、`nexa lint` が警告として報告する。

## 5. 式

### 5.1 リテラル

整数、浮動小数点、文字列、真偽値のリテラル。文字列リテラルはダブルクォートを使う。

### 5.2 算術

`+`、`-`、`*`、`/`、`%` は `Int` と `Float` に使える。オペランドの型は一致しなければならない。整数の除算と剰余は、ゼロ除算と `MIN / -1` のオーバーフローでトラップする。

`+` は文字列の連結も行う。`"Hello " + name`。文字列の等価性（`==`、`!=`）は内容を比較する。

### 5.3 比較

`==`、`!=`、`<`、`<=`、`>`、`>=`。オペランドの型は一致しなければならない。配列全体は比較できない。要素を比較すること。構造体全体は `==` で比較できる（フィールドごとに比較する。異なる構造体型は決して等しくならない）。

### 5.4 論理

`and`、`or`、`not`。レキサは `&&`、`||`、`!` も受け付ける。条件は `Bool` でなければならない。

### 5.5 インデックス

```nexa
let scores = [10, 20, 30]
print(scores[1])   // 20
scores[0] = 99
```

インデックスは `Int` でなければならない。インデックスは境界チェックされる。負のインデックスや範囲外のインデックスは `index out of bounds` でトラップし、終了ステータス1で終了する。

### 5.6 フィールドアクセス

```nexa
print(p.x)
p.x = 30
print(player.pos.x)  // nested access
```

### 5.7 呼び出し

```nexa
print("hello")
print(len(scores))
let total = sum(scores)
```

### 5.8 `len`

`len()` は配列または文字列の長さを返す。`len` は予約名である。

## 6. 文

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

条件は `Bool` でなければならない。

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

回数は整数式でなければならない。

### 6.4 `return`

```nexa
action add(a, b) {
    return a + b
}
```

素の `return` は、voidアクションを途中で抜ける。値付き `return` は呼び出し元に値を返す。その値は束縛することも式の中で使うこともできる。1つのアクション内のすべての値付き `return` は同じ型でなければならず、値付きアクションはすべてのパスで値を返さなければならない（たとえば `if`/`else` の両方の分岐で）。void値を返すのはエラーである。UIハンドラ内の値付き `return` はエラーである。素の `return` はそこで許される。

### 6.5 代入

```nexa
score = score + 1
scores[0] = 99
p.x = 30
```

代入できるのは、`var` の束縛、配列の要素、構造体のフィールド、UIの `state` だけである。

## 7. アクション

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

- アクションはトップレベルで `action name(params) { ... }` として宣言する。
- パラメータの型注釈も戻り値の型注釈もない。パラメータの型は呼び出し箇所と使い方から推論され、戻り値の型は `return` 文から推論される。
- 引数の数が間違っていたり、引数の型が合わなかったりする呼び出しはコンパイルエラーになる。
- アクションは自分自身（再帰）や他のアクションを呼ぶことができる。

### 7.1 オーバーロード

複数のアクションが1つの名前を共有でき、推論されたパラメータの型で区別される。呼び出しは、引数の型と互換性のある最も具体的なオーバーロードに解決される。引数の型にすでに固定されているパラメータは、固定されていないパラメータより優先される。どのオーバーロードにも一致しない呼び出しや、2つのオーバーロードに同等に一致する呼び出しはエラーになる。パラメータの型が同一の2つのオーバーロードは拒否される。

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

これが単相性の罠への答えである。1つの定義は2つの型を取ることはできないが、2つの定義ならできる。

## 8. 構造体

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

- フィールドの型は `Int`、`Float`、`String`、`Bool`、または他の構造体名である。（配列はまだフィールドの型にはできない。）
- 構造体リテラルは、宣言されたすべてのフィールドをちょうど1回ずつ与えなければならない。
- 前方参照は許される。構造体は、後で宣言される構造体を参照できる。
- 構造体の値はヒープブロックへのポインタである。`let q = p` は同じブロックをエイリアスする。1つの名前からフィールドに代入すると、もう1つの名前からも見える。
- 構造体はアクションのパラメータ（型は呼び出し箇所から推論される）にもUIのstateにもできる。
- 構造体全体を出力したり `==` で比較したりできる（`Point{x: 1, y: 2.0}` のように出力され、`==` はフィールドごとに比較する。異なる構造体型は決して等しくならない）。
- 構造体ブロックは、文字列フィールドや構造体フィールドも含めて参照カウントされる。そのため、ループ内で作られた構造体は、置き換えられると解放される。

## 9. 配列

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

- 配列リテラルは1つの型の要素を持つ。ネストもできる。`[[1, 2], [3]]` は `Array(Array(Int))` である。
- 空のリテラルは拒否される（要素の型を推論できない）。型が混ざった要素も拒否される。
- 配列は長さヘッダ付きのヒープ値である。`let b = a` は同じ要素をエイリアスする。1つの名前から書き込むと、もう1つの名前からも見える。
- 配列パラメータの要素型は呼び出し箇所から推論される。
- 配列を出力したり `==` で比較したりはできない。代わりに要素を出力・比較すること。
- 配列は参照カウントされる。置き換えられると解放される。`append(arr, value)` はその場で追加する（セクション11を参照）。

## 10. モジュール（import）

プログラムを複数ファイルに分割し、ライブラリを再利用する。

```nexa
import "utils.nexa"          // a file, relative to the importing file
import "lib/helpers.nexa"    // subdirectories work
import mylib                 // a package from nexa.toml [dependencies]
```

- `import "utils.nexa"` は、importするファイルから相対的なファイルを読み込む。パスは `.nexa` で終わらなければならない。
- `import mylib` は、`nexa.toml` の `[dependencies]` で宣言されたパッケージを読み込む。パッケージインデックスから追加したもの（`nexa add mylib`）、gitリポジトリから追加したもの（`nexa add --git <url>`）、ローカルパスから追加したもの（`nexa add mylib --path ../mylib`）のいずれでもよい（セクション16を参照）。そのパッケージのエントリファイルに解決される。
- importされたファイルの文は、importの位置で、プログラムの順序通りに、importするファイルの後続の文の前に実行される。そのアクションと宣言は、1つのプログラム名前空間の一部になる。
- ファイルは、複数のファイルからimportされても1回だけ読み込まれる（ダイヤモンドimportも動作する）。循環importはエラーで、エラーにはimportの連鎖が表示される。
- エラーは、importされたファイルも含め、そのエラーが存在するファイル名を示す。
- importされたファイルは、UIプログラムのヘルパーアクションを持つこともできる。

## 11. 組み込み関数

| 組み込み関数 | 説明 |
|---------|-------------|
| `print(value)` | `Int`、`Float`、`String`、`Bool`、構造体を出力する。整数値のFloatは小数点付きで出力される（`4.0`）。配列は全体では出力できない。 |
| `assert(condition)` | 引数は `Bool` でなければならない。失敗したアサーションは `assertion failed` を標準エラー出力に表示し、終了ステータス1で終了する。 |
| `len(x)` | 配列または文字列の長さを返す。 |
| `append(arr, value)` | 値 `value` を配列変数 `arr` に追加する。文としてのみ使え、配列をその場で変更する。 |
| `remove_at(arr, index)` | 配列変数 `arr` の `index` 番目の要素を削除する。文としてのみ使える。範囲外のインデックスはトラップする。 |
| `save_text(path, text)` | `path` のファイルを `text` で上書きする。文としてのみ使える。パスはそのまま使われ（相対パスは作業ディレクトリ基準）、サンドボックスはない。開けないパスは実行時エラーになる。 |
| `load_text(path)` | `path` のファイルの内容を `String` で返す。ファイルが無ければ `""` を返す。 |
| `split(text, sep)` | `text` を `sep` の出現ごとに分割し、`String` の配列を返す。`split("", sep)` は `[]`、空のセパレータは `[text]` を返す。 |
| `now()` | Returns the current Unix time in seconds (`Int`). |
| `today()` | Returns the local date as `"YYYY-MM-DD"`. |
| `format_datetime(ts)` | Formats a Unix timestamp in local time as `"YYYY-MM-DD HH:MM:SS"`; out of range returns `""`. |
| `json_escape(s)` | Returns `s` escaped for inclusion in a JSON string (no surrounding quotes). |
| `json_has(json, key)` | Whether the top-level object in `json` has `key`. |
| `json_get_string/int/float/bool(json, key)` | Extracts a top-level key from a JSON object; missing or wrong-typed values return `""`/`0`/`0.0`/`false`. |
| `http_get(url)` / `http_post(url, body)` | HTTP via the system `curl`; returns the response body, or `""` on communication failure. |
| `http_get_headers(url, headers)` / `http_post_headers(url, body, headers)` | Like the above, with `[String]` headers of the form `"Name: value"`. |
| `http_status()` | Status code of the last HTTP request, or 0 if none or it failed. |

`print`、`assert`、`len`、`append`、`remove_at`、`save_text`、`load_text`、`split`、および上記の日時/JSON/HTTP組み込み関数は予約名である。

## 12. メモリモデル

- **文字列**は参照カウントされる。すべての文字列はデータの前に24バイトのヘッダ（長さ、容量、参照カウント）を持つ。カウント0は文字列が不滅であること（リテラル）を意味する。新しい文字列は1から始まる。
- 文字列変数をコピーしたり、アクションの引数として渡したりすると、参照が保持される。変数への再代入、アクションからの復帰、一時値の終了（連結結果を出力・比較して破棄するなど）は参照を解放する。カウントが0になるとバッファが解放される。
- **構造体**も同じように参照カウントされる。文字列フィールドや構造体フィールドも含む。
- **配列**も文字列や構造体と同じように参照カウントされる（セクション9を参照）。
- 文字列の連結は余分に確保し、`s = s + e` は文字列が一意に所有されている場合にインプレースで追加する。そのため、ループ内で長い文字列を作っても毎回再確保されることはない。
- ループ内で文字列を書き換える長時間動作するプログラムでも、書き換えごとに1つのバッファをリークするのではなく、メモリ使用量は有界に収まる。1,000,000個の新しい文字列を生成するループでも、ピークメモリは約1 MBに収まる。

## 13. 実行時トラップ

以下の条件では、プログラムは標準エラー出力にメッセージを出して停止し、終了ステータス1で終了する。

| 条件 | メッセージ |
|-----------|---------|
| 整数オーバーフロー（`+`、`-`、`*`、単項 `-`、インプレース `x = x ± e`） | `integer overflow` |
| ゼロによる除算または剰余 | runtime error (division) |
| 符号付き除算のオーバーフロー（`MIN / -1`） | runtime error (division) |
| 配列インデックスの範囲外（負または大きすぎる） | `index out of bounds` |
| 失敗したアサーション | `assertion failed` |

定数フォルダもチェック付き算術を使うため、オーバーフローする定数式が黙って間違った値に畳み込まれることはない。ゼロによる除算や剰余は決して畳み込まれないため、実行時にトラップする。

## 14. コード生成と最適化

生成されるプログラムはネイティブバイナリである。バックエンドは次のことを行う。

- 16バイトのスタックアライメントを維持し、整数と浮動小数点のレジスタ引数・スタック引数をサポートする。
- 純粋なリテラル式（算術、比較、論理、文字列連結）の定数畳み込みを行う。
- 整数の自己代入（`i = i + 1`）を変数のスロットに対する1つの `add` に、浮動小数点の自己代入を1つの `addsd` に変換する。
- 変数と定数の比較を1つのメモリ対即値の `cmp` に変換し、`if`/`while` の条件がフラグから直接ジャンプできるようにする。
- 定数の `if` 条件では取られる分岐だけを残す。`while false` は何も出力しない。
- 定数除数による除算を、シフト（2の累乗の場合）またはGranlund-Montgomeryのマジック乗算に変換する。
- 最初の4つの整数・真偽値・構造体・配列変数をcallee-savedレジスタ（x86-64ではr12〜r15、AArch64ではx19〜x22）に、最初の4つの浮動小数点変数をxmm6〜xmm9（AArch64ではd8〜d11）に割り当てる。5番目以降の変数はスタックに退避され、それでも正しく計算される。文字列変数はスタックに残る。UIのstateはグローバルなstate配列に残る。
- バイナリはデフォルトで堅牢化される。位置独立実行ファイル、フルRELRO（`-z relro -z now`）、Linuxでは実行不可スタック。

ベンチマークに使われる10,000,000回反復の合計ループでは、これらの最適化によりリリースバイナリは約20 msから約12 msになり、同じループの `g++ -O2` と並ぶ。

## 15. UIプログラム

UIプログラムはプログラム全体である。`app("Name") { ... }` が唯一のトップレベル項目である。UIの完全な仕様は[NEXA UI 1.6](ui_ja.md)を参照。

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

UIプログラムは同じパイプラインでネイティブバイナリにコンパイルされる。UIプログラムはappと並んでアクション宣言を含むことができるため、イベントハンドラはヘルパーを呼べる（オーバーロードされたものも含む）。UIのstateの型は初期化子から推論される（`Int`、`Float`、`String`、`Bool`、構造体、配列）。UI 1.6からは、リスト描画（`ForEach`）、条件描画（`if` / `else if` / `else`）、`Tabs` ナビゲーション、`Scroll` コンテナ、スタイルプロパティ（`color`、`font_size`、`bold`）もツリーに書ける。

## 16. プロジェクトシステムとCLI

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

- プロジェクトのメタデータは `nexa.toml` に、解決済みのパッケージ状態は `nexa.lock` にある。ビルド出力は設定された `build` ディレクトリの下に書き込まれる。
- 依存関係は `nexa.toml` に3つの形式で書ける。

  ```toml
  [dependencies]
  math = "0.1.0"
  helper = { git = "https://github.com/user/helper", tag = "v0.1.0" }
  local = { path = "../local" }
  ```

  単なるバージョン文字列（`math = "0.1.0"`）は、パッケージインデックスにある正確なバージョンを指す。バージョン範囲はまだない。バージョンは完全一致のチェックにのみ使われる。git依存関係は `git = "<url>"` に加えて、任意で `tag`、`branch`、`rev` を指定できる。複数指定された場合は `rev` が優先される。ローカルの `path` 形式は従来通りである。
- **パッケージインデックス**は、キュレーションされたgitリポジトリ [NEXA-New-Language/nexa-index](https://github.com/NEXA-New-Language/nexa-index) で、パッケージごとに1ファイル（`packages/<name>.toml`）を持つ。`nexa add math`、`nexa add math@0.1.0`、`nexa add math --version 0.1.0` はこのインデックス経由で解決される。`nexa search [query]` は名前と説明でインデックスを一覧・検索する（大文字小文字を区別しない）。パッケージの公開は、インデックスリポジトリへのプルリクエストで行う。初期パッケージとして `math` と `strings` がインデックスに入っている。ホスト型レジストリはまだない。アカウントも公開APIもない。
- **git依存関係**は `nexa add --git <url>` で追加し、任意で `--tag v0.1.0`、`--branch main`、`--rev <sha>` を付けられる。パッケージ名は、その依存関係自身の `nexa.toml` から読み取られる。`nexa add helper --path ../helper` によるローカルパス依存関係の追加も従来通り使える。
- **取得はシステムの `git` を外部実行する**ため、`git` がインストールされている必要がある。コンパイラ自体の依存関係は引き続き `serde` と `toml` のみで、HTTPクライアントは含まない。取得したパッケージは `~/.cache/nexa/git/`（Windowsでは `%LOCALAPPDATA%\nexa\cache`）にキャッシュされる。`NEXA_CACHE_DIR` でキャッシュディレクトリを、`NEXA_INDEX_URL` でインデックスリポジトリを上書きでき、`NEXA_OFFLINE=1` は取得を禁止する。
- **`nexa.lock` は取得したすべての依存関係の完全なコミットSHAを固定する**（`source = "git+<url>#<SHA>"`）。キャッシュ済みの固定コミットはオフラインで再ビルドでき、通常のビルドはキャッシュ済みのコミットやブランチを再取得しない。取得してブランチ依存関係を進めるのは `nexa update` だけである。インデックスの更新に失敗した場合は、警告を出してキャッシュ済みのインデックスを使う。
- 依存関係は従来通り推移的に解決され、循環チェックが行われ、ビルド時に `nexa.lock` と照合される。
- **セキュリティについて率直に言うと:** ビルド時の実行はない（postinstallスクリプトはない）。しかし依存関係のコードは実行時に完全な権限で動く。`save_text` / `load_text` にサンドボックスはない。したがって、信頼できるパッケージだけを追加すること。インデックスへの信頼はプルリクエストのレビューに基づく。完全性は、補助的なFNVチェックサムではなく、`nexa.lock` に固定されたコミットSHAに基づく。
- `nexa lint` はビルドを失敗させることなく助言的な警告を報告する。未使用の変数（`let` / `var` / `const`）、アクションパラメータ、読まれることのないUIの `state`（代入は書き込みであり、読み取りではない）。呼ばれない未使用のアクション。シャドウイング。警告はファイル、行、列、ソース行とともに `Warning:` という見出し付きで表示され、コンパイルを止めることはない。

## 17. v1.6でまだできないこと

正直な制限事項。誰も驚かないよう記録しておく。

- **UIはIntel Macではサポートされていない。** そのターゲットではUIプログラムはパニックする。
- **構造体のフィールドは配列にできない。**
- **ブロック終了時の解放はまだ行われていない。** 文字列と構造体は、ブロックの終了時ではなく、関数の終了時と再代入時に解放される。
- **定数除数の強度削減はAArch64に移植されていない。** ARMは常に `__nexa_div` / `__nexa_mod` ヘルパーを呼ぶ。
- **Mach-OバイナリはLinux上では実行できない。** ここにはMacもmacOSエミュレータもない。macOSのテストはアセンブル＋リンクを検証するもので、実行時の出力ではない。
- **ホスト型パッケージレジストリはない。** パッケージは、キュレーションされたインデックスリポジトリ（公開はプルリクエスト）、git URL、またはローカルパスから取得する。アカウントも公開APIもない。
- **正確なバージョンのみ。** インデックス依存関係は正確なバージョンを1つ指定する。バージョン範囲はまだない。
- **取得にはシステムの `git` が必要。** コンパイラは `git` を外部実行し、独自のHTTPクライアントは持たない。
- **空の配列リテラルには型を決める使用が必要。** `var xs = []` は、後の `append`・代入・引数・戻り値で要素型が決まれば使える。決まらないままの `[]` はエラー。
