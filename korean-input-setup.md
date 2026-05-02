# Steam Deck 한글 입력 설정 (Fcitx5 + Distrobox)

Steam Deck 데스크톱 모드에서 한글 입력기를 설정하는 가이드. distrobox로 export한 GUI 앱(zen-browser, ghostty 등)에서도 자모분리 없이 정상 입력되도록 구성.

## 핵심 함정

설정 전에 알아야 할 비직관적인 부분들. 여기서 막히면 입력이 동작하지 않음:

- Fcitx5 Flatpak은 `~/.config/fcitx5/`가 아닌 **`~/.var/app/org.fcitx.Fcitx5/config/fcitx5/`**를 사용 (XDG_CONFIG_HOME이 샌드박스용으로 격리됨)
- KDE plasma-workspace env 스크립트는 **실행 권한 필수**
- distrobox 컨테이너 내부에 `fcitx5-gtk` 모듈이 있어야 GTK 앱이 fcitx에 연결됨
- Flatpak 설치는 SteamOS 업데이트 후에도 보존됨 (pacman 설치는 휘발됨)

---

## 설치 순서

### 1. Fcitx5 Flatpak 설치

```bash
flatpak install -y --system flathub \
  org.fcitx.Fcitx5 \
  org.fcitx.Fcitx5.Addon.Hangul
```

### 2. Distrobox 컨테이너에 fcitx5-gtk 설치

distrobox export로 GUI 앱을 사용 중이라면 컨테이너 내부에서:

```bash
sudo pacman -S fcitx5-gtk
```

(Distrobox hook의 `execv failed` 에러는 무시 가능)

### 3. 환경변수 설정

#### `~/.profile`

```bash
export GTK_IM_MODULE=fcitx
export QT_IM_MODULE=fcitx
export XMODIFIERS=@im=fcitx
export INPUT_METHOD=fcitx
export SDL_IM_MODULE=fcitx
```

#### `~/.bashrc`

```bash
export GTK_IM_MODULE=fcitx
export QT_IM_MODULE=fcitx
export XMODIFIERS=@im=fcitx
```

#### `~/.config/plasma-workspace/env/input.sh` (KDE 세션 환경변수)

```bash
mkdir -p ~/.config/plasma-workspace/env/
cat > ~/.config/plasma-workspace/env/input.sh << 'EOF'
export GTK_IM_MODULE=fcitx
export QT_IM_MODULE=fcitx
export XMODIFIERS=@im=fcitx
export INPUT_METHOD=fcitx
export SDL_IM_MODULE=fcitx
EOF

# 실행 권한 필수! 없으면 KDE가 source 하지 않음
chmod +x ~/.config/plasma-workspace/env/input.sh
```

### 4. Fcitx5 자동시작 등록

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

### 5. Fcitx5 프로필 작성 (가장 중요)

**Flatpak 전용 경로**에 작성. 일반 `~/.config/fcitx5/`가 아님:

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

이 파일이 없으면 Fcitx5는 매번 keyboard-us만 있는 기본 프로필을 자동 생성하고, hangul 애드온은 OnDemand 속성 때문에 로드되지 않음.

### 6. KDE 가상 키보드 설정 (Wayland 세션 전용)

Wayland 세션이라면:

```bash
kwriteconfig6 --file kwinrc --group Wayland --key InputMethod \
  "/var/lib/flatpak/app/org.fcitx.Fcitx5/x86_64/stable/active/export/share/applications/org.fcitx.Fcitx5.desktop"
```

X11 세션이면 무시 가능 (XIM 경로로 동작).

### 7. Distrobox export된 앱의 desktop entry 수정

`distrobox-export`로 정식 래핑된 desktop entry는 호스트 환경변수가 자동 전달되므로 수정 불필요.

호스트에서 직접 실행되는 desktop entry(예: AUR 패키지가 자체 등록한 것)는 환경변수가 누락될 수 있음. zen-browser처럼 호스트에서 직접 실행되는 경우 모든 `Exec=` 줄에 추가:

```diff
- Exec=/usr/bin/distrobox-enter -n dev -- /opt/zen-browser-bin/zen-bin %u
+ Exec=/usr/bin/distrobox-enter -n dev -- env GTK_IM_MODULE=fcitx XMODIFIERS=@im=fcitx /opt/zen-browser-bin/zen-bin %u
```

### 8. 재부팅

KDE 세션 환경변수와 autostart를 깨끗하게 적용하기 위해 재부팅.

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

### 환경변수 적용 확인

```bash
echo $GTK_IM_MODULE  # fcitx
echo $XMODIFIERS     # @im=fcitx
```

---

## 트러블슈팅

### 입력이 전혀 안 됨

- `~/.var/app/org.fcitx.Fcitx5/config/fcitx5/profile` 존재 여부 및 hangul 등록 확인
- `~/.config/plasma-workspace/env/input.sh`에 실행 권한 있는지 확인

### 웹브라우저 입력창에서 자모분리

- distrobox 컨테이너에 `fcitx5-gtk` 설치됐는지 확인
- 호스트 직접 실행 desktop entry라면 Exec에 `env GTK_IM_MODULE=fcitx XMODIFIERS=@im=fcitx` 추가됐는지 확인

### Fcitx5가 자동시작되지 않음

- `~/.config/autostart/org.fcitx.Fcitx5.desktop`의 Exec 경로 확인
- `flatpak list | grep fcitx`로 설치 상태 확인

---

## 파일 체크리스트

| 경로 | 용도 |
|------|------|
| `~/.profile` | 셸 환경변수 |
| `~/.bashrc` | 인터랙티브 셸 환경변수 |
| `~/.config/plasma-workspace/env/input.sh` | KDE 세션 환경변수 (실행권한 필수) |
| `~/.config/autostart/org.fcitx.Fcitx5.desktop` | Fcitx5 자동시작 |
| `~/.var/app/org.fcitx.Fcitx5/config/fcitx5/profile` | Fcitx5 입력기 프로필 (Flatpak 샌드박스 경로) |
| `~/.config/kwinrc` (Wayland 세션만) | KDE 가상 키보드 |
| `~/.local/share/applications/dev-*.desktop` | distrobox-export 앱 환경변수 |

---

## 참고

- [Fcitx5 ArchWiki](https://wiki.archlinux.org/title/Fcitx5)
- [Using Fcitx 5 on Wayland](https://fcitx-im.org/wiki/Using_Fcitx_5_on_Wayland)
- [Localization/Korean - ArchWiki](https://wiki.archlinux.org/title/Localization/Korean)
