# Steam Deck 한글 입력 설정 가이드

<img width="1920" height="1080" alt="한국어 입력이 되는 터미널 화면" src="https://github.com/user-attachments/assets/a4c825b3-81e1-4650-8e71-bb269a262a70" /><br />
Steam Deck 데스크톱 모드에 distrobox 컨테이너로 GUI 앱과 AI 코딩 에이전트(claude-code, codex)를 설치하고, 그 안에서 Fcitx5 + Hangul로 자모분리 없이 한글 입력. 호스트 KDE 앱(시스템 설정, 시작 메뉴 등)에서도 한글이 필요하면 마지막 선택 가이드까지.

## 가이드 구성

| 파일 | 누가 실행 | 내용 |
|------|----------|------|
| **[1-bootstrap.md](./1-bootstrap.md)** | 사용자 수동 | distrobox 컨테이너 + GUI 앱 + AI 에이전트(claude-code, codex) 설치 + 호스트로 export |
| **[2-korean-input.md](./2-korean-input.md)** | AI 에이전트 가능 | Fcitx5 Flatpak + 환경변수 + 자동시작 + hangul 프로필. 마지막 재부팅만 사용자 통과 |
| **[3-optional-host-input.md](./3-optional-host-input.md)** | (선택) AI 에이전트 가능 | 호스트 KDE 앱에서도 한글. Arch Archive에서 호환 플러그인 추출 → `~/.local/lib`. sudo 0회, SteamOS 업데이트 무관 |

## 일반적인 흐름

1. SteamOS 데스크톱 모드 진입
2. `passwd`로 sudo 비밀번호 설정 (Steam Deck 초기 상태는 비어있음)
3. [`1-bootstrap.md`](./1-bootstrap.md) 직접 진행
4. 호스트 셸에서 `claude` 실행 → 에이전트에게 [`2-korean-input.md`](./2-korean-input.md) 시킴
5. 에이전트가 재부팅 권한 요청 시 확인 후 재부팅
6. (선택) 호스트 KDE 앱에도 한글 → [`3-optional-host-input.md`](./3-optional-host-input.md)

## Claude Code 세션에서 사용하는 법

`1-bootstrap.md` 완료 후 호스트 셸에서 `claude` 실행, 아래 프롬프트 붙여넣기:

```
https://github.com/KeMezz/steamdeck-korean-guide 의 2-korean-input.md 를 읽고,
거기 단계를 그대로 실행해서 한글 입력을 설정해줘.
sudo 비밀번호가 필요한 단계나 재부팅 단계가 오면 멈추고 나에게 알려줘.
```

## For AI Agents (Claude Code, Codex, etc.)

You are typically invoked from inside the `dev` distrobox container after the user has finished `1-bootstrap.md`. Run this preflight before executing anything.

### Preflight

1. **Read all three guide files** end-to-end. Your actionable file is **`2-korean-input.md` only**. `1-bootstrap.md` is a manual prerequisite the user already did (that's what installed you); `3-optional-host-input.md` is opt-in.

2. **Confirm you are inside the distrobox container** (Arch-based). If not, stop.
   ```bash
   [ -f /run/.containerenv ] && grep -E '^ID=' /etc/os-release
   ```

3. **Confirm bootstrap is complete** — `claude`/`codex` and `yay` exist in the container:
   ```bash
   { which claude || which codex; } && which yay
   ```
   If either fails, **stop and tell the user to complete `1-bootstrap.md` first**. Do not attempt bootstrap yourself — interactive sudo + AUR PGP key prompts + manual `distrobox enter` flow.

### Runtime notes

- All commands are non-interactive (`--noconfirm`, `cat <<EOF`, etc.).
- You are inside the container; **most commands target the host** — wrap with `distrobox-host-exec`: `flatpak install --user`, `flatpak run`, `kwriteconfig6`, `sudo reboot`, host process checks. Only `sudo pacman -S fcitx5-gtk` runs directly in container.
- Container sudo is NOPASSWD by default.
- `~/`, `~/.config`, `~/.var/app` are shared between host and container.
- **Only the final `sudo reboot` requires user confirmation.** Everything before that runs without prompts.
- If a host `sudo` prompt unexpectedly appears, stop with a clear ask. Do not bypass.
- Engage `3-optional-host-input.md` only when the user explicitly requests Korean input in host KDE apps. Same `distrobox-host-exec` wrapping rule.

## 전제 조건

- SteamOS 3.5+ (KDE Plasma 6 데스크톱 모드)
- 인터넷 연결
- `sudo` 비밀번호 설정 완료
