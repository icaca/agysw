# agysw

[English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | **한국어**

Antigravity CLI(`agy`) 다중 계정 관리 도구: 로그인, 계정 전환, 남은 사용량 확인.

**순수 로컬 스크립트, 네트워크 통신 없음**: `agysw` 자체는 어떠한 네트워크 요청도 보내지 않으며 자격 증명이나 데이터를 업로드하지 않습니다. 로컬 파일만 다루고 로컬 `agy` CLI를 호출합니다(로그인 및 사용량 조회 시의 네트워크 통신은 전적으로 `agy`가 수행합니다).

## 설치 (macOS / Linux)

요구 사항: `agy`, `python3`(표준 라이브러리만 사용).

```bash
mkdir -p ~/.local/bin
curl -fsSL https://raw.githubusercontent.com/icaca/agysw/main/agysw -o ~/.local/bin/agysw
chmod +x ~/.local/bin/agysw
```

`agysw`를 찾을 수 없다는 메시지가 나오면 `~/.local/bin`을 `PATH`에 추가하세요:

```bash
# macOS (zsh)
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc

# Linux (bash)
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc
```

## 사용법

```
agysw login [별칭] [--no-browser]  새 계정에 로그인하고 저장 (별칭 기본값은 이메일)
agysw save  [별칭]                 현재 로그인된 계정을 저장(가져오기), 이름 변경에도 사용
agysw use   <별칭>                 지정한 계정으로 전환
agysw ls    [--json]               저장된 계정 목록 표시 (* 는 현재 계정)
agysw rm    <별칭>                 저장된 계정 삭제 (로그아웃하지 않음)
agysw usage [--json]               모든 계정의 남은 사용량을 동시에 조회 (all과 동일)
agysw all   [--json]               모든 계정의 남은 사용량을 동시에 조회
```

메시지 언어는 시스템 로캘(`LC_ALL` / `LC_MESSAGES` / `LANG`, 기본값은 영어)을 따르며, `AGYSW_LANG=en|zh-CN|zh-TW|ja|ko`로 지정할 수 있습니다.

출력 예시:

```
$ agysw all
   ACCOUNT              Gemini 5H / WEEKLY         Claude/GPT 5H / WEEKLY          TOKEN EXPIRE  LAST
*  1 alice@example.com  100% (3h 1m)  1% (7h 40m)  68% (3h 52m)  84% (6d 22h 52m)  59m           Now
```

## 동작 원리

- 현재 자격 증명: `~/.gemini/antigravity-cli/antigravity-oauth-token-unified`
- 계정 저장 파일: `~/.gemini/agy-profiles/<별칭>.json` (권한 600)
- token에 포함된 이메일로 계정을 식별하며, agy가 token을 갱신하면 해당 저장 파일에 자동으로 동기화됩니다.
- 사용량은 `agy usage --json`에서 가져옵니다.
- `login`은 `agy logout`을 실행하지 않습니다(기존 token이 폐기되는 것을 방지). 대신 현재 자격 증명을 백업한 뒤 로그인하며, 실패 시 자동으로 복원합니다.

## 주의 사항

- 실행 중인 agy 세션은 메모리에 token을 보유하고 있으므로, 전환 후에는 agy를 **종료하고 다시 시작**해야 적용됩니다(`agy -c`로 이전 대화를 이어갈 수 있습니다). `agysw use` 실행 전에 agy를 먼저 종료하는 것을 권장합니다.
- `all` / `usage`는 격리된 임시 `HOME`에서 동시에 조회하므로 현재 로그인 자격 증명을 변경하지 않습니다.
- 계정 저장 파일은 곧 로그인 자격 증명이므로 절대 커밋하거나 공유하지 마세요.
