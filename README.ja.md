# agysw

[English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | **日本語** | [한국어](README.ko.md)

Antigravity CLI（`agy`）のマルチアカウント管理ツール：ログイン、アカウント切り替え、残り使用量の確認。

**完全ローカルのスクリプトで、ネットワーク通信なし**：`agysw` 自体はネットワークリクエストを一切行わず、認証情報やデータをアップロードしません。ローカルファイルの操作とローカルの `agy` CLI の呼び出しのみを行います（ログインや使用量照会時の通信はすべて `agy` 自身が行います）。

## インストール（macOS / Linux）

依存関係：`agy`、`python3`（標準ライブラリのみ）。

```bash
mkdir -p ~/.local/bin
curl -fsSL https://raw.githubusercontent.com/icaca/agysw/main/agysw -o ~/.local/bin/agysw
chmod +x ~/.local/bin/agysw
```

`agysw` が見つからない場合は、`~/.local/bin` を `PATH` に追加してください：

```bash
# macOS (zsh)
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc

# Linux (bash)
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc
```

## 使い方

```
agysw login [エイリアス] [--no-browser]  新しいアカウントにログインして保存（エイリアスの既定値はメールアドレス）
agysw save  [エイリアス]                 現在ログイン中のアカウントを保存（インポート）、名前変更にも使用
agysw use   <エイリアス>                 指定したアカウントに切り替え
agysw ls    [--json]                     保存済みアカウントを一覧表示（* は現在のアカウント）
agysw rm    <エイリアス>                 保存済みアカウントを削除（ログアウトはしない）
agysw usage [--json]                     全アカウントの残り使用量を並行して確認（all と同じ）
agysw all   [--json]                     全アカウントの残り使用量を並行して確認
```

メッセージの言語はシステムのロケール（`LC_ALL` / `LC_MESSAGES` / `LANG`、既定は英語）に従います。`AGYSW_LANG=en|zh-CN|zh-TW|ja|ko` で指定することもできます。

出力例：

```
$ agysw all
   ACCOUNT              Gemini 5H / WEEKLY         Claude/GPT 5H / WEEKLY          TOKEN EXPIRE  LAST
*  1 alice@example.com  100% (3h 1m)  1% (7h 40m)  68% (3h 52m)  84% (6d 22h 52m)  59m           Now
```

## 仕組み

- 現在の認証情報：`~/.gemini/antigravity-cli/antigravity-oauth-token-unified`
- アカウント保存先：`~/.gemini/agy-profiles/<エイリアス>.json`（パーミッション 600）
- token 内のメールアドレスでアカウントを識別します。agy が token を更新すると、対応する保存ファイルへ自動的に同期されます。
- 使用量は `agy usage --json` から取得します。
- `login` は `agy logout` を実行しません（古い token の失効を避けるため）。代わりに現在の認証情報をバックアップしてからログインし、失敗した場合は自動的に復元します。

## 注意事項

- 実行中の agy セッションはメモリ上に token を保持しているため、切り替え後は agy を**終了して再起動**する必要があります（`agy -c` で前回の会話を続行できます）。`agysw use` の実行前に agy を終了することを推奨します。
- `all` / `usage` は隔離された一時的な `HOME` で並行して照会するため、現在のログイン認証情報は変更されません。
- アカウントの保存ファイルはログイン認証情報そのものです。コミットや共有は絶対にしないでください。
