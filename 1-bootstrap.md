# 1단계 — Distrobox 부트스트랩 (사용자 수동)

Arch Linux distrobox 컨테이너를 만들고, GUI 앱과 AI 코딩 에이전트(claude-code, openai-codex)를 설치한 뒤 호스트로 export하는 단계.

이 단계는 사용자가 직접 실행. AI 에이전트는 아직 컨테이너 안에 깔리지 않은 상태이므로 자동화 불가. 끝낸 뒤 [`2-korean-input.md`](./2-korean-input.md)부터 에이전트에게 맡김.

---

## 1. distrobox 설치 확인 (호스트)

SteamOS 3.5+ 사전 설치됨:

```bash
which distrobox && distrobox --version
```

없으면 [distrobox 공식 설치 가이드](https://distrobox.it/#installation) 참고.

---

## 2. Arch Linux 컨테이너 생성 (호스트)

```bash
distrobox create -i archlinux:latest -n dev
```

---

## 3. 컨테이너 진입

```bash
distrobox enter dev
```

이후 명령은 모두 컨테이너 내부에서 실행. 종료는 `exit` 또는 `Ctrl+D`.

---

## 4. 패키지 시스템 초기 설정

```bash
sudo pacman-key --init
sudo pacman-key --populate archlinux
sudo pacman -Syu --noconfirm
sudo pacman -S --noconfirm base-devel git
```

---

## 5. AUR 헬퍼 (yay) 설치

```bash
cd /tmp
git clone https://aur.archlinux.org/yay-bin.git
cd yay-bin
makepkg -si --noconfirm
cd ~
rm -rf /tmp/yay-bin
```

---

## 6. 자주 쓰는 앱 설치

### 6.1 GUI 앱

```bash
yay -S --noconfirm zen-browser-bin    # Firefox 기반 브라우저
yay -S --noconfirm ghostty            # 터미널
yay -S --noconfirm 1password          # 1Password (선택)
```

### 6.2 AI 코딩 에이전트 CLI

```bash
yay -S --noconfirm claude-code openai-codex-bin
```

`claude-code`는 `claude` 명령으로, `openai-codex-bin`은 `codex` 명령으로 실행됨.

### 6.3 기타 개발 도구

```bash
sudo pacman -S --noconfirm \
  neovim tmux ripgrep fd fzf bat eza jq unzip
```

---

## 7. 호스트로 앱 export

### 7.1 GUI 앱 (호스트 KDE 메뉴에 등록)

```bash
distrobox-export --app ghostty
distrobox-export --app zen
distrobox-export --app 1password
```

`--app` 인자는 desktop 파일 부분 문자열 매칭이라 짧은 이름으로 충분 (예: `ghostty`만 적어도 `com.mitchellh.ghostty.desktop` 매칭). 호스트 메뉴에서 이름 뒤에 `(on dev)`가 붙음.

### 7.2 CLI 도구 (호스트 PATH에 등록)

```bash
distrobox-export --bin /usr/bin/claude --export-path ~/.local/bin
distrobox-export --bin /usr/bin/codex  --export-path ~/.local/bin
distrobox-export --bin /usr/bin/nvim   --export-path ~/.local/bin
distrobox-export --bin /usr/bin/rg     --export-path ~/.local/bin
```

호스트 터미널에서 `claude`로 컨테이너의 claude-code 직접 실행.

---

## 컨테이너 관리 명령어 요약

```bash
distrobox list                  # 모든 컨테이너 확인
distrobox enter dev             # 컨테이너 진입
distrobox stop dev              # 컨테이너 정지
distrobox rm dev                # 컨테이너 삭제 (홈 디렉토리는 보존)
distrobox upgrade dev           # 컨테이너 패키지 업데이트
```

---

## 트러블슈팅

### AUR 빌드 시 PGP 키 검증 실패

`yay` 빌드 중 key import 프롬프트가 뜨면 `y` 입력해 통과. 또는:

```bash
yay -S --noconfirm --mflags "--skippgpcheck" <패키지>
```

### export한 앱이 호스트 메뉴에 안 보임

```bash
kbuildsycoca6 --noincremental
```

또는 로그아웃 → 재로그인.

---

## 다음 단계

호스트 셸에서 `claude` 실행 → 에이전트에게 [`2-korean-input.md`](./2-korean-input.md)를 따라가라고 지시.
