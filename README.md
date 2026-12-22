# agysw

**English** | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | [한국어](README.ko.md)

Multi-account manager for Antigravity CLI (`agy`): log in, switch accounts, and check remaining usage.

**Purely local script, no networking**: `agysw` itself makes no network requests and never uploads any credentials or data. It only operates on local files and invokes the local `agy` CLI (all network traffic during login and usage queries is performed by `agy` itself).

## Installation (macOS / Linux)

Requirements: `agy`, `python3` (standard library only).

```bash
mkdir -p ~/.local/bin
curl -fsSL https://raw.githubusercontent.com/icaca/agysw/main/agysw -o ~/.local/bin/agysw
chmod +x ~/.local/bin/agysw
```

If `agysw` is not found, add `~/.local/bin` to your `PATH`:

```bash
# macOS (zsh)
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc

# Linux (bash)
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc
```

## Usage

```
agysw login [alias] [--no-browser]  Log in to a new account and save it (alias defaults to email)
agysw save  [alias]                 Save (import) the currently logged-in account; also used to rename
agysw use   <alias>                 Switch to the specified account
agysw ls    [--json]                List saved accounts (* marks the current one)
agysw rm    <alias>                 Remove a saved account (does not log out)
agysw usage [--json]                Check remaining usage of all accounts concurrently (same as all)
agysw all   [--json]                Check remaining usage of all accounts concurrently
```

Messages follow the system locale (`LC_ALL` / `LC_MESSAGES` / `LANG`, English by default); override with `AGYSW_LANG=en|zh-CN|zh-TW|ja|ko`.

Example output:

```
$ agysw all
   ACCOUNT              Gemini 5H / WEEKLY         Claude/GPT 5H / WEEKLY          TOKEN EXPIRE  LAST
*  1 alice@example.com  100% (3h 1m)  1% (7h 40m)  68% (3h 52m)  84% (6d 22h 52m)  59m           Now
```

## How it works

- Current credential: `~/.gemini/antigravity-cli/antigravity-oauth-token-unified`
- Account profiles: `~/.gemini/agy-profiles/<alias>.json` (permission 600)
- Accounts are identified by the email in the token; when agy refreshes a token, it is automatically synced back to the corresponding profile.
- Usage data comes from `agy usage --json`.
- `login` does not run `agy logout` (to avoid revoking the old token). Instead, it backs up the current credential before logging in and restores it automatically on failure.

## Notes

- A running agy session holds the token in memory. After switching, you must **quit and restart** agy for the change to take effect (use `agy -c` to continue the previous conversation). It is recommended to quit agy before running `agysw use`.
- `all` / `usage` query concurrently in an isolated temporary `HOME` and do not modify the current login credential.
- Account profiles are login credentials — never commit or share them.
