[English](targets.md) | 日本語 | [中文](targets_zh.md)

# ターゲット

NEXAは5つのターゲット向けにネイティブバイナリをコンパイルします。1つの言語、5つのバイナリ。どのターゲットでも、同じプログラムは同じように動作します。ただし、UIプログラムはIntel Macではサポートされていません。

## 5つのターゲット

| ターゲット | トリプル | バックエンド | 状態 |
|--------|--------|---------|--------|
| x86-64 Linux | `x86_64-unknown-linux-gnu` | `src/codegen/x86_64.rs` | 完成（UIを含む） |
| ARM Linux | `aarch64-unknown-linux-gnu` | `src/codegen/aarch64.rs` | 定数除算の強度削減を除いて完成 |
| Windows x86-64 | `x86_64-pc-windows-gnu` | `src/codegen/win64.rs` | 完成（UIを含む） |
| Intel Mac | `x86_64-apple-darwin` | `src/codegen/macos.rs` | UIを除いて完成。バイナリはLinux上では実行できない |
| Apple Silicon Mac | `aarch64-apple-darwin` | `src/codegen/macos_arm.rs` | 完成（UIを含む）。バイナリはLinux上では実行できない |

ネイティブのARM Windowsはありません。Prismの翻訳機能がそれらのマシンをカバーします。Apple Silicon Macはv1.3からネイティブ対応で、Rosetta 2は不要になりました。

## バックエンドの違い

5つのバックエンドはすべて同じヒープレイアウトを共有するため、プログラムのデータはどのターゲットでも同じように動作します。24バイトの文字列ヘッダ（長さ、容量、参照カウント）、24バイトの配列ヘッダ（長さ、容量、sharedフラグ）、構造体は8バイトの参照カウントヘッダにフィールドあたり8バイトです。チェック付き算術、参照カウント、境界チェックも、どこでも同じように動作します。

違うのはマシンの方です。

- **x86-64 Linux** — System V AMD64 ABI。整数変数と真偽値変数はcallee-savedレジスタr12〜r15、浮動小数点変数はxmm6〜xmm9（caller-saved、呼び出しの前後で退避）。PIE＋フルRELRO＋実行不可スタック。
- **AArch64** — AAPCS64。値はx0/d0、整数変数はcallee-savedのx19〜x22、浮動小数点変数はcallee-savedのd8〜d11。ヒープレイアウトもチェック付き算術も同じ。
- **Windows x86-64** — Windows x64呼び出し規約。整数引数はrcx/rdx/r8/r9、浮動小数点引数はxmm0〜xmm3、戻りアドレスの下に32バイトのシャドウ空間。浮動小数点変数xmm6〜xmm9はWindowsではcallee-saved（Linuxと異なり）、そのため呼び出しの前後で退避することはありません。ランタイムヘルパーはMinGW CRTを呼びます。
- **Intel Mac** — Linuxと同じSystem V呼び出し規約のため、引数の受け渡し、レジスタ割り当て、マジック除算、peepholeは変わりません。変わるのは出力形式です。Mach-Oセクション（`__TEXT,__text` / `__TEXT,__const` / `__DATA,__data`）、すべてのCシンボルに `_` プレフィックス（`_main`、`_printf`、`___nexa_runtime_error`）、ランタイムヘルパーはmacOS libcを呼びます。
- **Apple Silicon Mac** — Linuxと同じSystem V呼び出し規約のため、引数の受け渡し、レジスタ割り当て、マジック除算、peepholeは変わりません。変わるのは出力形式です。Mach-Oセクション、すべてのCシンボルに `_` プレフィックス、ランタイムヘルパーはmacOS libc（AArch64）を呼びます。

## ターゲットの選択

ターゲットは `--target` フラグで選択します（v1.3から配線済み）。

```sh
nexa build --target aarch64-apple-darwin   # Apple Silicon Mac
nexa run --target win64                    # Windows x86-64
```

`Target` には5つのバリアントがあります。`X86_64`、`Aarch64`、`Win64`、`Macos`、`MacosArm` です。`Target::from_str` は `x86_64`、`aarch64`、`win64`、`macos`、`x86_64-macos`、`darwin`、`intel-mac` を受け付けます。Apple Silicon向けは `aarch64-apple-darwin`、`arm64-macos`、`apple-silicon`、`aarch64-macos`、`macos-arm` です。ライブラリAPI（`compile_to_binary_for_target`、`Target`）でも同じ5つのターゲットが使えます。

```rust
use nexa::{compile_to_binary_for_target, Target};

compile_to_binary_for_target("main.nexa", &source, "out", Target::Win64)?;
```

## クロスコンパイルのツールチェイン

ネイティブでない各ターゲットは、環境変数で選ぶクロスコンパイラを使ってリンクします。

| ターゲット | 変数 | デフォルト |
|--------|----------|---------|
| AArch64 | `NEXA_AARCH64_CC` | `aarch64-linux-gnu-gcc` |
| Windows | `NEXA_WIN64_CC` | `x86_64-w64-mingw32-gcc-posix` |
| Intel Mac | `NEXA_MACOS_CC` | `zig cc -target x86_64-macos.11.0-none` |
| Apple Silicon Mac | `NEXA_MACOS_ARM_CC` | `zig cc -target aarch64-macos.11.0-none` |

- AArch64では、その変数が設定されている場合、さらに `--sysroot=$NEXA_AARCH64_SYSROOT` も使います。
- macOSではZigを使います。ZigはmacOS SDKを内蔵しているため、Linux上でMach-Oバイナリをアセンブルしてリンクできます。

GitHub Actionsでは、リリースワークフローがこれらを `apt install gcc-aarch64-linux-gnu` と `gcc-mingw-w64-x86-64`、そしてmacOS用に `cargo-zigbuild` でインストールします。

## 各ターゲットのテスト

- **x86-64 Linux** — ビルドしたプログラムを直接実行してテストします。
- **AArch64** — ツールチェインがある場合、小さなプログラムをビルドして `qemu-aarch64-static` で実行してテストし、ない場合は空振りでパスします。
- **Windows** — ツールチェインがある場合、Wineで実行してテストします（Wineの並列実行は直列化され、`\r\n` の出力は正規化されます）。ない場合は空振りでパスします。
- **Intel Mac** — アセンブリと、Zigで有効なMach-O 64ビット x86_64実行ファイルにアセンブル＋リンクできることをテストし、ない場合は空振りでパスします。Mach-OバイナリはLinux上では実行できないため、ここでは実行時の出力は検証しません。初めての本物の実行時テストには、実際のIntel Macが必要です。
- **Apple Silicon Mac** — アセンブリと、Zigで有効なMach-O 64ビット arm64実行ファイルにアセンブル＋リンクできることをテストし、ない場合は空振りでパスします。Mach-OバイナリはLinux上では実行できないため、ここでは実行時の出力は検証しません。初めての本物の実行時テストには、実際のApple Silicon Macが必要です。

## リリースアーティファクト

各v1.6.0リリースでは、GitHub Actionsでビルドした5つのアーカイブ（および `.sha256` チェックサム）を公開します。

- `nexa-1.6.0-x86_64-linux.tar.gz`
- `nexa-1.6.0-aarch64-linux.tar.gz`
- `nexa-1.6.0-x86_64-windows.zip`
- `nexa-1.6.0-x86_64-macos.tar.gz`
- `nexa-1.6.0-aarch64-macos.tar.gz`

各アーカイブには、`nexa` コンパイラバイナリ（Windowsでは `nexa.exe`）、LICENSE、README、examplesが含まれます。
