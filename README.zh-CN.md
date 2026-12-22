# agysw

[English](README.md) | **简体中文** | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | [한국어](README.ko.md)

Antigravity CLI（`agy`）多账号管理工具：登录、切换账号、查看剩余用量。

**纯本地脚本，不联网**：`agysw` 本身不发起任何网络请求，不上传任何凭证或数据；仅操作本地文件并调用本机 `agy` CLI（登录和查询用量时的网络通信完全由 `agy` 自身完成）。

## 安装（macOS / Linux）

依赖：`agy`、`python3`（仅标准库）。

```bash
mkdir -p ~/.local/bin
curl -fsSL https://raw.githubusercontent.com/icaca/agysw/main/agysw -o ~/.local/bin/agysw
chmod +x ~/.local/bin/agysw
```

如提示找不到 `agysw`，将 `~/.local/bin` 加入 `PATH`：

```bash
# macOS (zsh)
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc

# Linux (bash)
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc
```

## 用法

```
agysw login [别名] [--no-browser]  登录新账号并保存（别名默认为邮箱）
agysw save  [别名]                 保存（导入）当前已登录账号，也可用于改名
agysw use   <别名>                 切换到指定账号
agysw ls    [--json]               列出已保存账号（* 为当前）
agysw rm    <别名>                 删除已保存账号（不登出）
agysw usage [--json]               并发查看所有账号剩余用量（同 all）
agysw all   [--json]               并发查看所有账号剩余用量
```

提示语言跟随系统 locale（`LC_ALL` / `LC_MESSAGES` / `LANG`，默认英文），可用 `AGYSW_LANG=en|zh-CN|zh-TW|ja|ko` 指定。

示例输出：

```
$ agysw all
   ACCOUNT              Gemini 5H / WEEKLY         Claude/GPT 5H / WEEKLY          TOKEN EXPIRE  LAST
*  1 alice@example.com  100% (3h 1m)  1% (7h 40m)  68% (3h 52m)  84% (6d 22h 52m)  59m           Now
```

## 原理

- 当前凭证：`~/.gemini/antigravity-cli/antigravity-oauth-token-unified`
- 账号存档：`~/.gemini/agy-profiles/<别名>.json`（权限 600）
- 通过 token 中的邮箱识别账号；agy 刷新 token 后会自动同步回对应存档。
- 用量来自 `agy usage --json`。
- `login` 不会执行 `agy logout`（避免旧 token 被吊销），而是先备份当前凭证再登录，失败自动恢复。

## 注意

- 已运行的 agy 会话在内存中持有 token，切换后需**退出并重启** agy 才生效（可用 `agy -c` 继续上次对话）。建议先退出 agy 再执行 `agysw use`。
- `all` / `usage` 在隔离的临时 `HOME` 中并发查询，不会改动当前登录凭证。
- 账号存档即登录凭证，请勿提交或分享。
