# Distrobox 셋업 가이드

Steam Deck 데스크톱 모드에 Arch Linux 기반 distrobox 컨테이너를 만들고, 필요한 GUI/CLI 앱을 설치한 뒤 호스트에서 실행 가능하도록 export 하는 방법.

## 왜 distrobox인가

SteamOS는 root가 read-only라 `sudo pacman -S` 로 설치한 시스템 패키지가 OS 업데이트 후 사라짐. distrobox 컨테이너(`~/.local/share/containers/`)는 홈 디렉토리에 저장되어 보존되며, 일반 Arch Linux처럼 패키지 관리 가능.

## 1. distrobox 설치 확인

SteamOS 3.5+ 에는 distrobox가 사전 설치되어 있음. 확인:

```bash
which distrobox
distrobox --version
```

없으면 [distrobox 공식 설치 가이드](https://distrobox.it/#installation) 참고.

## 2. Arch Linux 컨테이너 생성

`dev`라는 이름으로 Arch Linux 최신 이미지 컨테이너 생성:

```bash
distrobox create -i archlinux:latest -n dev
```

처음이라면 podman이 이미지를 받아오느라 몇 분 걸림.

## 3. 컨테이너 진입

```bash
distrobox enter dev
```

이 시점부터 프롬프트는 컨테이너 내부 셸. 종료는 `exit` 또는 `Ctrl+D`.

## 4. 패키지 시스템 초기 설정

컨테이너 내부에서:

```bash
# 키링 초기화 (안 하면 패키지 검증 실패)
sudo pacman-key --init
sudo pacman-key --populate archlinux

# 시스템 업데이트
sudo pacman -Syu --noconfirm

# 빌드 도구 (AUR 사용에 필요)
sudo pacman -S --noconfirm base-devel git
```

## 5. AUR 헬퍼 (yay) 설치

AUR 패키지(zen-browser, ghostty 등)를 설치하려면 필요:

```bash
cd /tmp
git clone https://aur.archlinux.org/yay-bin.git
cd yay-bin
makepkg -si --noconfirm
cd ~
rm -rf /tmp/yay-bin
```

## 6. 자주 쓰는 앱 설치 예시

### 6.1 브라우저 — Zen Browser (Firefox 기반)

```bash
yay -S --noconfirm zen-browser-bin
```

### 6.2 터미널 — Ghostty

```bash
yay -S --noconfirm ghostty
```

### 6.3 1Password (선택)

```bash
yay -S --noconfirm 1password
```

### 6.4 기타 개발 도구 예시

```bash
sudo pacman -S --noconfirm \
  neovim \
  tmux \
  ripgrep \
  fd \
  fzf \
  bat \
  eza \
  zsh \
  jq \
  unzip
```

## 7. 호스트로 앱 export

컨테이너 안에서 설치한 GUI 앱을 호스트의 KDE 메뉴/런처에서 바로 실행할 수 있도록 export:

```bash
# Ghostty 예시
distrobox-export --app com.mitchellh.ghostty
```

`--app <ID>`의 ID는 `~/.local/share/applications/` 또는 `/usr/share/applications/` 안의 desktop 파일 이름(.desktop 확장자 제외).

확인:

```bash
ls /usr/share/applications/ | grep -i ghostty
```

export 결과는 호스트의 `~/.local/share/applications/dev-<원본이름>.desktop`로 생성됨. 이름에 `(on dev)`가 붙음.

### Zen Browser 같은 AUR 패키지의 경우

AUR 패키지는 직접 desktop entry를 호스트의 `~/.local/share/applications/`에 등록하기도 함. 이 경우는 별도 export 없이도 호스트에서 보이지만, 환경변수 전달 방식이 다름. 자세한 차이는 [korean-input-setup.md](./korean-input-setup.md)의 7단계 참고.

명시적으로 distrobox-export로 래핑하려면:

```bash
distrobox-export --app zen
```

## 8. CLI 도구 export (선택)

CLI 도구를 호스트의 PATH에서 바로 실행하려면:

```bash
# 컨테이너 내부에서
distrobox-export --bin /usr/bin/<도구명> --export-path ~/.local/bin
```

예:

```bash
distrobox-export --bin /usr/bin/nvim --export-path ~/.local/bin
distrobox-export --bin /usr/bin/rg --export-path ~/.local/bin
```

`~/.local/bin`이 호스트 셸의 PATH에 포함되어 있어야 함 (대부분 기본 포함).

## 9. 컨테이너 종료

```bash
exit
```

## 컨테이너 관리 명령어 요약

```bash
distrobox list                  # 모든 컨테이너 확인
distrobox enter dev             # 컨테이너 진입
distrobox stop dev              # 컨테이너 정지
distrobox rm dev                # 컨테이너 삭제 (홈은 보존)
distrobox upgrade dev           # 컨테이너 패키지 업데이트
```

## 트러블슈팅

### `pacman` 설치 시 키링 오류

```bash
sudo pacman-key --init
sudo pacman-key --populate archlinux
sudo pacman -S archlinux-keyring
```

### export한 앱이 호스트 메뉴에 안 보임

```bash
# KDE 캐시 갱신
kbuildsycoca6 --noincremental
```

또는 로그아웃 → 재로그인.

### AUR 빌드 시 PGP 키 검증 실패

`yay` 빌드 중 key import를 묻는 인터랙티브 프롬프트가 뜨면 사용자에게 확인 받아 `y` 입력. 자동화에서는:

```bash
yay -S --noconfirm --mflags "--skippgpcheck" <패키지>
```

(보안상 권장되지는 않음 — 가능하면 키 import로 해결)

## 다음 단계

설치 완료 후 한글 입력 설정: [korean-input-setup.md](./korean-input-setup.md)
