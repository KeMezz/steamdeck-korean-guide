# 2단계 — Fcitx5 한글 입력 설정 (AI 에이전트 가능)

distrobox 컨테이너 안 GUI 앱(브라우저, 터미널 등)에서 한글을 자모분리 없이 입력할 수 있게 만드는 단계. [`1-bootstrap.md`](./1-bootstrap.md)를 끝낸 후 진행.

호스트 자체 KDE 앱(시스템 설정, 시작 메뉴 검색바 등)에서도 한글이 필요하면 이 단계를 마친 뒤 [`3-optional-host-input.md`](./3-optional-host-input.md)로 추가 진행.

## AI 에이전트가 진행하는 경우 — 사전 점검 (Preflight)

이 파일을 실행하기 전에 다음 세 가지를 순서대로 확인. 하나라도 통과 못 하면 **멈추고 사용자에게 알릴 것**.

### 1. 세 파일 모두 읽고 전체 흐름 파악

`1-bootstrap.md`(사용자 수동 사전작업), 본 파일, `3-optional-host-input.md`(선택 사후작업)을 모두 읽고 무엇이 자기 책임이고 무엇은 사용자가 이미 했는지 이해할 것. **본인이 실행할 파일은 본 파일 한 개뿐.**

### 2. 컨테이너 내부에서 실행 중인지 확인

```bash
[ -f /run/.containerenv ] && grep -E '^ID=' /etc/os-release
```

`ID=arch`가 출력되어야 함. 호스트에서 돌고 있다면 멈추고 "distrobox enter dev로 컨테이너 안에서 다시 호출해달라"고 사용자에게 안내.

### 3. 사용자가 1-bootstrap.md를 끝냈는지 확인

```bash
{ which claude || which codex; } && which yay
```

claude/codex 중 하나와 yay가 모두 있어야 함. 없으면 **즉시 멈추고** 사용자에게 "먼저 `1-bootstrap.md`를 따라가서 distrobox 컨테이너 셋업과 앱 설치를 마친 뒤 다시 호출해달라"고 안내. 부트스트랩은 인터랙티브 sudo, AUR PGP 키 import 프롬프트, `distrobox enter` 흐름이 섞여 있어 에이전트가 안정적으로 진행할 수 없음 — 무리하게 시도하지 말 것.

### 자동화 시 주의사항

세 점검을 통과한 후 본 파일을 실행할 때:

- 모든 명령은 비대화형으로 작성됨 (`--noconfirm`, `cat <<EOF` 등)
- **너는 컨테이너 안에 있지만 대부분의 명령은 호스트를 대상으로 함.** 호스트 명령은 `distrobox-host-exec`로 감쌀 것: `flatpak install --user`, `flatpak run`, `kwriteconfig6`, `sudo reboot`, 호스트 프로세스 확인 등. 컨테이너에서 직접 실행하는 건 2단계의 `sudo pacman -S fcitx5-gtk` 하나뿐
- 컨테이너 sudo는 distrobox 기본 설정상 NOPASSWD라 `pacman` 명령은 비밀번호 없이 통과
- `~/`, `~/.config`, `~/.var/app` 등은 호스트/컨테이너 공유 (같은 `$HOME`)이라 어느 쪽에서 써도 결과 동일
- **사용자 통과가 필요한 유일한 지점은 마지막 `sudo reboot` (8단계)**. 이전 단계는 모두 비대화형 진행 가능 — Flatpak은 `--user`로 설치하므로 sudo/polkit 불필요. 재부팅에서 멈추고 사용자에게 명확히 확인 요청 후 실행
- 만약 호스트에서 `sudo` 비밀번호 프롬프트가 뜬다면(예: 사용자가 시스템 정책을 바꿔둔 경우) 우회 시도 말고 사용자에게 명령을 넘길 것

## 핵심 함정

- Fcitx5 Flatpak의 설정 경로는 `~/.var/app/org.fcitx.Fcitx5/config/fcitx5/` (XDG_CONFIG_HOME 격리)
- KDE plasma-workspace env 스크립트는 실행 권한 필수
- 컨테이너 내부에 `fcitx5-gtk`가 있어야 export GTK 앱이 fcitx에 연결됨
- 이 단계 범위는 컨테이너 export 앱 + Flatpak 앱. 호스트 KDE 앱은 [3단계](./3-optional-host-input.md)에서 처리

---

## 1. Fcitx5 Flatpak 설치 (호스트)

```bash
flatpak install -y --user flathub \
  org.fcitx.Fcitx5 \
  org.fcitx.Fcitx5.Addon.Hangul
```

(컨테이너 안이라면 `distrobox-host-exec`로 감싸서. 이미 `--system`으로 설치돼 있다면 그대로 둬도 무방.)

---

## 2. 컨테이너에 fcitx5-gtk 설치

컨테이너 내부에서:

```bash
sudo pacman -S --noconfirm fcitx5-gtk
```

(Distrobox hook의 `execv failed` 에러는 무시 가능)

---

## 3. 환경변수 설정 (호스트)

세 곳에 동일한 IM 환경변수를 등록.

### `~/.profile`

```bash
cat >> ~/.profile << 'EOF'
export GTK_IM_MODULE=fcitx
export QT_IM_MODULE=fcitx
export XMODIFIERS=@im=fcitx
export INPUT_METHOD=fcitx
export SDL_IM_MODULE=fcitx
EOF
```

### `~/.bashrc` (인터랙티브 셸용)

```bash
cat >> ~/.bashrc << 'EOF'
export GTK_IM_MODULE=fcitx
export QT_IM_MODULE=fcitx
export XMODIFIERS=@im=fcitx
EOF
```

### `~/.config/plasma-workspace/env/input.sh` (KDE 세션 환경변수)

```bash
mkdir -p ~/.config/plasma-workspace/env/
cat > ~/.config/plasma-workspace/env/input.sh << 'EOF'
export GTK_IM_MODULE=fcitx
export QT_IM_MODULE=fcitx
export XMODIFIERS=@im=fcitx
export INPUT_METHOD=fcitx
export SDL_IM_MODULE=fcitx
EOF
chmod +x ~/.config/plasma-workspace/env/input.sh
```

---

## 4. Fcitx5 자동시작 등록

```bash
mkdir -p ~/.config/autostart
cat > ~/.config/autostart/org.fcitx.Fcitx5.desktop << 'EOF'
[Desktop Entry]
Name=Fcitx 5
Comment=Start Input Method
Exec=/usr/bin/flatpak run --branch=stable --arch=x86_64 --command=/app/bin/fcitx5 org.fcitx.Fcitx5
Icon=org.fcitx.Fcitx5
Terminal=false
Type=Application
Categories=System;Utility;
StartupNotify=false
X-GNOME-AutoRestart=false
X-GNOME-Autostart-Notify=false
X-KDE-autostart-after=panel
X-KDE-StartupNotify=false
X-KDE-Wayland-VirtualKeyboard=true
X-Flatpak=org.fcitx.Fcitx5
EOF
```

---

## 5. Fcitx5 프로필 작성

Flatpak 샌드박스 경로(`~/.var/app/...`)에 작성. 이 파일이 없으면 hangul 애드온이 OnDemand 속성 때문에 로드되지 않음.

```bash
mkdir -p ~/.var/app/org.fcitx.Fcitx5/config/fcitx5/
cat > ~/.var/app/org.fcitx.Fcitx5/config/fcitx5/profile << 'EOF'
[Groups/0]
Name=Default
Default Layout=us
DefaultIM=hangul

[Groups/0/Items/0]
Name=keyboard-us
Layout=

[Groups/0/Items/1]
Name=hangul
Layout=

[GroupOrder]
0=Default
EOF
```

---

## 6. KDE 가상 키보드 설정 (Wayland 세션 전용)

Wayland 세션이라면:

```bash
kwriteconfig6 --file kwinrc --group Wayland --key InputMethod \
  "$HOME/.local/share/flatpak/app/org.fcitx.Fcitx5/x86_64/stable/active/export/share/applications/org.fcitx.Fcitx5.desktop"
```

X11 세션이면 무시 가능 (XIM 경로로 동작).

---

## 7. Distrobox export 앱 desktop entry 보강 (필요 시)

`distrobox-export --app`로 만든 entry는 환경변수가 자동 전달되므로 그대로 둠. AUR 패키지가 자체 등록한 entry나 컨테이너를 거치지 않는 wrapper는 누락될 수 있음 — 그 경우 `Exec=` 줄에 env 주입:

```diff
- Exec=/usr/bin/distrobox-enter -n dev -- /opt/zen-browser-bin/zen-bin %u
+ Exec=/usr/bin/distrobox-enter -n dev -- env GTK_IM_MODULE=fcitx XMODIFIERS=@im=fcitx /opt/zen-browser-bin/zen-bin %u
```

---

## 8. 재부팅

```bash
sudo reboot
```

세션이 종료되므로 사용자 확인 후 실행.

---

## 사용법

- 한/영 전환 기본 단축키: **Ctrl+Space**
- 시스템 트레이의 Fcitx5 아이콘에서 설정 변경
- 단축키 변경 등 설정: `flatpak run --command=fcitx5-configtool org.fcitx.Fcitx5`

---

## 검증

### Fcitx5가 실행 중인지

```bash
ps aux | grep [f]citx5-bin
```

### Hangul 애드온 로드 확인

```bash
flatpak run --command=fcitx5 org.fcitx.Fcitx5 --replace 2>&1 | grep "addon hangul"
```

`Loaded addon hangul` 출력되면 정상.

### 환경변수 적용 확인 (호스트 셸)

```bash
echo $GTK_IM_MODULE  # fcitx
echo $XMODIFIERS     # @im=fcitx
```

---

## 트러블슈팅

### 컨테이너 export한 GUI 앱에서 입력은 되는데 자모분리

- 컨테이너에 `fcitx5-gtk` 설치됐는지 확인 (2단계)
- 호스트 직접 실행 desktop entry라면 Exec에 `env GTK_IM_MODULE=fcitx XMODIFIERS=@im=fcitx` 추가됐는지 확인 (7단계)

### Fcitx5가 자동시작되지 않음

- `~/.config/autostart/org.fcitx.Fcitx5.desktop`의 Exec 경로 확인
- `flatpak list | grep fcitx`로 설치 상태 확인

### 호스트 KDE 앱(시스템 설정/시작 메뉴 등)에서 입력 안 됨

이 단계 범위 밖. → [`3-optional-host-input.md`](./3-optional-host-input.md)

---

## 파일 체크리스트

| 경로 | 용도 |
|------|------|
| `~/.profile` | 셸 환경변수 |
| `~/.bashrc` | 인터랙티브 셸 환경변수 |
| `~/.config/plasma-workspace/env/input.sh` | KDE 세션 환경변수 (실행권한 필수) |
| `~/.config/autostart/org.fcitx.Fcitx5.desktop` | Fcitx5 자동시작 |
| `~/.var/app/org.fcitx.Fcitx5/config/fcitx5/profile` | Fcitx5 입력기 프로필 |
| `~/.config/kwinrc` (Wayland만) | KDE 가상 키보드 |
| `~/.local/share/applications/dev-*.desktop` | distrobox-export 앱 entry |

---

## 다음 단계 (선택)

호스트 KDE 앱에서도 한글이 필요하면 → [`3-optional-host-input.md`](./3-optional-host-input.md)

---

## 참고

- [Fcitx5 ArchWiki](https://wiki.archlinux.org/title/Fcitx5)
- [Using Fcitx 5 on Wayland](https://fcitx-im.org/wiki/Using_Fcitx_5_on_Wayland)
- [Localization/Korean - ArchWiki](https://wiki.archlinux.org/title/Localization/Korean)
