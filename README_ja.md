[English](README.md) | 日本語 | [中文](README_zh.md)

# NEXA

NEXAは、ネイティブ実行ファイルへ直接コンパイルする、小さく静的にチェックされる言語です。実行経路にインタプリタもバイトコードVMもありません。Rustで書かれたコンパイラがネイティブアセンブリを出力し、実際のバイナリをリンクします。

NEXAは3つの考えを軸にしています。

- **シンプル。** 小さな文法、型注釈なし、セミコロンなし。プログラムが読めれば、何をするか予測できる。
- **実行が速い。** ネイティブコード、チェック付き算術、レジスタ割り当て、そしてタイトな編集・実行・修正ループ。
- **ビルドが速い。** コンパイラ自体は約1.2 MBで、hello-worldプログラムを約30 msでビルドする。

## クイックスタート

**プリビルドバイナリをインストールする（Linux x86-64、macOS Intel、macOS Apple Silicon、Windows x86-64、ARM Linux）:**

プラットフォーム用のアーカイブを[GitHub Releases](https://github.com/NEXA-New-Language/nexa/releases/tag/v1.7.0)からダウンロードするか、Linux x86-64では次のコマンドを実行してください。

```sh
./install.sh
```

**ソースからビルドする:**

```sh
cargo install --git https://github.com/NEXA-New-Language/nexa --locked nexa
```

**Hello, NEXA:**

```sh
nexa new hello
cd hello
nexa run
```

```nexa
let name = "NEXA"
print("Hello " + name)
```

## v1.1の内容

バージョン1.1は、完成した言語だと実感できる初めてのリリースです。

- **戻り値** — アクションが値を返せる（`return a + b`）。再帰も含む（`fib(10) = 55`）。
- **配列** — `[1, 2, 3]`、インデックス、`len()`、境界チェック付き。
- **構造体** — `struct Point { x: Int, y: Int }`、ネストしたフィールド、参照カウント。
- **import** — ファイル用の `import "utils.nexa"` と、パッケージ用の `import mylib`。
- **オーバーロード** — 複数のアクションが同じ名前を共有でき、パラメータの型で区別される。
- **メモリ解放** — 文字列と構造体は参照カウントされる。ループ内で文字列を書き換えるプログラムでも、メモリ使用量は有界に収まる。
- **レジスタ割り当て** — 最初の4つの整数変数と浮動小数点変数がレジスタに置かれる。floatループは65 msから12 msになり、同じループでC++やRustと並んだ。
- **4つのネイティブターゲット** — x86-64 Linux、ARM Linux（Raspberry Pi、ARMサーバー）、Windows x86-64、Intel Mac。1つの言語、4つのバイナリ。
- **NEXA UI 1.0** — 宣言的UI（`app("Counter") { ... }`）。実際のネイティブウィンドウ（GTK 3）にコンパイルされるか、ヘッドレスで動作する。

詳しい話は[v1.0からv1.1へ](docs/v1.0-to-v1.1_ja.md)をご覧ください。

## v1.2～v1.6の新機能

v1.1以降、コンパイラは5つ目のターゲットと、より広いUI対応を手に入れました。

- **v1.2** — オーバーロード解決を修正（呼び出し箇所の型で決まる）。整数値のFloatは `4.0` と表示される。構造体を出力したり `==` で比較したりできるようになった。配列は参照カウントされて解放されるようになり、新しい `append(arr, value)` 組み込みが追加された。シンプルなアクションはインライン化される。
- **v1.3** — ネイティブApple Siliconバックエンド（`aarch64-apple-darwin`）と、クロスコンパイル用の `--target` フラグ：`nexa build --target aarch64-apple-darwin`。
- **v1.5** — UIプログラムが、Linuxに加えてWindows x86-64とApple Silicon Macでもコンパイルできるようになった。例外はIntel Macで、UIプログラムはパニックする。
- **v1.6** — NEXA UI 1.6：リスト描画（`ForEach`、`remove_at`）、ファイル保存（`save_text` / `load_text` / `split`）、条件描画（UIツリー内の `if`）、`Tabs` ナビゲーション、`Scroll`、スタイルプロパティ（`color` / `font_size` / `bold`）。あわせて、`nexa check` が見つけたエラーをすべて報告するようになり、単一ファイル実行でもインポートしたオーバーロードがプロジェクトビルドと同じように解決されるようになった。

## パッケージ

依存関係は、キュレーションされたパッケージインデックス、gitリポジトリ、またはローカルパスから取得できます。

```sh
nexa search            # インデックスを一覧・検索
nexa add math          # インデックスから追加
nexa add math@0.1.0    # 正確なインデックスバージョン（--version 0.1.0 も可）
nexa add --git https://github.com/user/helper --tag v0.1.0
nexa add helper --path ../helper
```

あとはプログラムで `import math` と書くだけです。インデックスは [nexa-index](https://github.com/NEXA-New-Language/nexa-index) リポジトリで、パッケージごとに1つの `packages/<name>.toml` ファイルを持ち、公開はそこへのプルリクエストで行います。初期パッケージとして `math` と `strings` が入っています。ホスト型レジストリはまだありません。アカウントも公開APIもなく、インデックスのバージョンは正確な指定のみで、バージョン範囲はありません。取得はシステムの `git` を外部実行するため、`git` のインストールが必要です。`nexa.lock` は各依存関係の完全なコミットSHAを固定し、キャッシュ済みパッケージはオフラインで再ビルドでき、ブランチ依存関係を進めるのは `nexa update` だけです。セキュリティについて率直に言うと、ビルド時に実行されるものはありませんが、依存関係のコードは実行時に完全な権限で動きます（`save_text` / `load_text` にサンドボックスはありません）。信頼できるパッケージだけを追加してください。詳しくは[仕様のセクション16](docs/spec_ja.md)をご覧ください。

## ドキュメント

- [言語仕様（v1.6）](docs/spec_ja.md) — 言語の全体像を余すところなく解説。
- [v1.0からv1.1へ](docs/v1.0-to-v1.1_ja.md) — NEXAがどのように進化したか、機能ごとに。
- [ターゲット](docs/targets_ja.md) — 5つのネイティブターゲットとその使い方。
- [ベンチマーク](docs/benchmarks_ja.md) — Python、Node、C++、Rustとの計測結果。
- [NEXA UI 1.6](docs/ui_ja.md) — 宣言的UI言語。

## コンパイラ

コンパイラは[NEXA-New-Language/nexa](https://github.com/NEXA-New-Language/nexa)にあります。Rustで書かれており、依存関係は `serde` と `toml` のみで、MITライセンスで公開されています。

## ライセンス

このサイトとドキュメントは、コンパイラと同じくMITライセンスです。[LICENSE](LICENSE)をご覧ください。
