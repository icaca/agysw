# agysw

[English](README.md) | [简体中文](README.zh-CN.md) | **繁體中文** | [日本語](README.ja.md) | [한국어](README.ko.md)

Antigravity CLI（`agy`）多帳號管理工具：登入、切換帳號、查看剩餘用量。

**純本機腳本，不連網**：`agysw` 本身不發起任何網路請求，不上傳任何憑證或資料；僅操作本機檔案並呼叫本機 `agy` CLI（登入和查詢用量時的網路通訊完全由 `agy` 自身完成）。

## 安裝（macOS / Linux）

相依套件：`agy`、`python3`（僅標準函式庫）。

```bash
mkdir -p ~/.local/bin
curl -fsSL https://raw.githubusercontent.com/icaca/agysw/main/agysw -o ~/.local/bin/agysw
chmod +x ~/.local/bin/agysw
```

如提示找不到 `agysw`，請將 `~/.local/bin` 加入 `PATH`：

```bash
# macOS (zsh)
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc

# Linux (bash)
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc
```

## 用法

```
agysw login [別名] [--no-browser]  登入新帳號並儲存（別名預設為電子郵件）
agysw save  [別名]                 儲存（匯入）目前已登入帳號，也可用於改名
agysw use   <別名>                 切換到指定帳號
agysw ls    [--json]               列出已儲存帳號（* 為目前帳號）
agysw rm    <別名>                 刪除已儲存帳號（不登出）
agysw usage [--json]               並行查看所有帳號剩餘用量（同 all）
agysw all   [--json]               並行查看所有帳號剩餘用量
```

提示語言跟隨系統 locale（`LC_ALL` / `LC_MESSAGES` / `LANG`，預設英文），可用 `AGYSW_LANG=en|zh-CN|zh-TW|ja|ko` 指定。

範例輸出：

```
$ agysw all
   ACCOUNT              Gemini 5H / WEEKLY         Claude/GPT 5H / WEEKLY          TOKEN EXPIRE  LAST
*  1 alice@example.com  100% (3h 1m)  1% (7h 40m)  68% (3h 52m)  84% (6d 22h 52m)  59m           Now
```

## 原理

- 目前憑證：`~/.gemini/antigravity-cli/antigravity-oauth-token-unified`
- 帳號存檔：`~/.gemini/agy-profiles/<別名>.json`（權限 600）
- 透過 token 中的電子郵件識別帳號；agy 重新整理 token 後會自動同步回對應存檔。
- 用量來自 `agy usage --json`。
- `login` 不會執行 `agy logout`（避免舊 token 被撤銷），而是先備份目前憑證再登入，失敗時自動還原。

## 注意

- 已執行的 agy 工作階段在記憶體中持有 token，切換後需**結束並重新啟動** agy 才會生效（可用 `agy -c` 繼續上次對話）。建議先結束 agy 再執行 `agysw use`。
- `all` / `usage` 在隔離的暫存 `HOME` 中並行查詢，不會變更目前的登入憑證。
- 帳號存檔即登入憑證，請勿提交或分享。
