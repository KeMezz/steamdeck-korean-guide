# Steam Deck 한글 입력 설정 가이드

<img width="1920" height="1080" alt="한국어 입력이 되는 터미널 화면" src="https://github.com/user-attachments/assets/a4c825b3-81e1-4650-8e71-bb269a262a70" /><br />
Steam Deck 데스크톱 모드에서 Fcitx5 기반 한글 입력기를 설정하는 가이드. distrobox로 export한 GUI 앱(Firefox 계열 브라우저, 터미널 등)에서도 자모분리 없이 정상 입력되도록 구성.

## 가이드 구성

| 파일 | 누가 실행? | 설명 |
|------|-----------|------|
| **[korean-input-setup.md](./korean-input-setup.md)** | AI 에이전트 가능 | Fcitx5 + Hangul 입력기 설치 및 설정 |
| [appendix-distrobox-setup.md](./appendix-distrobox-setup.md) | 사용자 수동 | (선택) Arch Linux distrobox 컨테이너 + GUI 앱 설치 |

## 일반적인 흐름

1. SteamOS 데스크톱 모드 진입
2. `passwd`로 sudo 비밀번호 설정 (Steam Deck 초기 상태는 비어있음)
3. (선택) [appendix-distrobox-setup.md](./appendix-distrobox-setup.md) 따라 distrobox 컨테이너와 필요한 앱 설치 — 여기서 Claude Code 같은 AI 에이전트도 함께 설치
4. AI 에이전트에게 [korean-input-setup.md](./korean-input-setup.md)를 실행하도록 요청
5. 재부팅

## Claude Code 세션에서 사용하는 법

distrobox 컨테이너 안에 Claude Code를 설치한 뒤, 새 세션에서 아래 프롬프트를 그대로 붙여넣으면 됩니다.

```
https://github.com/KeMezz/steamdeck-korean-guide 의 README.md 와 korean-input-setup.md 를 읽고,
korean-input-setup.md 의 단계를 그대로 실행해서 한글 입력을 설정해줘.
재부팅이 필요한 단계가 오면 멈추고 나에게 알려줘.
```

에이전트가 `WebFetch` 또는 `gh api` 로 가이드를 가져온 뒤, 단계별로 명령을 실행함.

## For AI Agents (Claude Code, Codex, etc.)

**Your job is `korean-input-setup.md`.** That file is the AI-executable portion of this guide — code blocks are runnable as-is, and the steps are scripted end-to-end.

`appendix-distrobox-setup.md` is a prerequisite the user does manually before invoking you. You typically would not run those steps; if the user already invoked you, the distrobox setup is already done. However, if the user is on a fresh system and asks you to walk through everything, point them to that appendix and have them complete it before continuing.

Notes for `korean-input-setup.md`:

- All commands are non-interactive (use `-y`, `--noconfirm`, `cat <<EOF` etc.).
- The reboot at the end can be triggered by you (`sudo reboot`), but confirm with the user first since their session terminates.
- Step 2 (`fcitx5-gtk` in distrobox) and Step 7 (desktop entry env vars) only apply if the user uses distrobox. Skip them otherwise.

## 전제 조건

- SteamOS 3.5+ (KDE Plasma 6 데스크톱 모드)
- 인터넷 연결
- `sudo` 비밀번호 설정 완료
