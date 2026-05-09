# 3단계 (선택) — 호스트 KDE 데스크톱 한글 입력

호스트 KDE Plasma 앱(시스템 설정, 시작 메뉴 검색바, KRunner, Dolphin 등)에서 한글 입력. [`2-korean-input.md`](./2-korean-input.md)까지 끝낸 뒤 진행.

플러그인을 `~/.local/lib/`에 두고 environment.d로 등록하는 방식이라 sudo 없이 끝까지 자동화 가능, SteamOS 업데이트 후에도 유지됨.

## 0. 사전 점검 — 호스트 Qt6 / GLib 버전 확인

```bash
distrobox-host-exec bash -c '
echo "Qt6 max symbol: $(objdump -p /usr/lib/libQt6Core.so.6 | grep -oE "Qt_6\.[0-9]+" | sort -uV | tail -1)"
echo "GLib2: $(pacman -Q glib2 2>/dev/null || ls /usr/lib/libglib-2.0.so.0.* | head -1)"
'
```

본 가이드 핀 버전은 SteamOS 3.7 (Qt 6.8 / GLib 2.82) 기준. 다른 환경이면 [호환 버전 찾기](#호환-버전-찾기) 참고.

| 호스트 | 핀 버전 |
|--------|---------|
| Qt 6.8 | `fcitx5-qt-5.1.9-1` |
| GLib 2.82 | `fcitx5-gtk-5.1.3-1` |

---

## 1. 다운로드 + 추출

```bash
mkdir -p /tmp/fcitx-archive && cd /tmp/fcitx-archive
curl -sL -O https://archive.archlinux.org/packages/f/fcitx5-qt/fcitx5-qt-5.1.9-1-x86_64.pkg.tar.zst
curl -sL -O https://archive.archlinux.org/packages/f/fcitx5-gtk/fcitx5-gtk-5.1.3-1-x86_64.pkg.tar.zst
mkdir -p qt-extract gtk-extract
tar -C qt-extract  -xf fcitx5-qt-5.1.9-1-x86_64.pkg.tar.zst
tar -C gtk-extract -xf fcitx5-gtk-5.1.3-1-x86_64.pkg.tar.zst
```

---

## 2. ~/.local/lib에 배치

```bash
mkdir -p ~/.local/lib/qt6/plugins/platforminputcontexts
mkdir -p ~/.local/lib/gtk-3.0/3.0.0/immodules
mkdir -p ~/.local/lib/gtk-4.0/4.0.0/immodules

cp /tmp/fcitx-archive/qt-extract/usr/lib/qt6/plugins/platforminputcontexts/libfcitx5platforminputcontextplugin.so \
   ~/.local/lib/qt6/plugins/platforminputcontexts/
cp -P /tmp/fcitx-archive/qt-extract/usr/lib/libFcitx5Qt6DBusAddons.so* ~/.local/lib/

cp /tmp/fcitx-archive/gtk-extract/usr/lib/gtk-3.0/3.0.0/immodules/im-fcitx5.so \
   ~/.local/lib/gtk-3.0/3.0.0/immodules/
cp /tmp/fcitx-archive/gtk-extract/usr/lib/gtk-4.0/4.0.0/immodules/libim-fcitx5.so \
   ~/.local/lib/gtk-4.0/4.0.0/immodules/
cp -P /tmp/fcitx-archive/gtk-extract/usr/lib/libFcitx5GClient.so* ~/.local/lib/
```

---

## 3. GTK3 immodule 캐시 생성

```bash
distrobox-host-exec bash -c '
LD_LIBRARY_PATH="$HOME/.local/lib" \
gtk-query-immodules-3.0 ~/.local/lib/gtk-3.0/3.0.0/immodules/im-fcitx5.so \
  > ~/.local/lib/gtk-3.0/3.0.0/immodule.cache
'
```

---

## 4. 환경변수 등록

```bash
cat > ~/.config/environment.d/01-fcitx-host-plugins.conf << 'EOF'
QT_PLUGIN_PATH=${HOME}/.local/lib/qt6/plugins:${QT_PLUGIN_PATH}
GTK_IM_MODULE_FILE=${HOME}/.local/lib/gtk-3.0/3.0.0/immodule.cache
LD_LIBRARY_PATH=${HOME}/.local/lib:${LD_LIBRARY_PATH}
EOF

cat >> ~/.profile << 'EOF'

export QT_PLUGIN_PATH="$HOME/.local/lib/qt6/plugins:$QT_PLUGIN_PATH"
export GTK_IM_MODULE_FILE="$HOME/.local/lib/gtk-3.0/3.0.0/immodule.cache"
export LD_LIBRARY_PATH="$HOME/.local/lib:$LD_LIBRARY_PATH"
EOF
```

---

## 5. 적용

```bash
distrobox-host-exec sudo reboot
```

(사용자 세션 종료. AI 에이전트는 여기서 멈추고 사용자에게 확인 요청.)

재부팅 없이 즉시 검증하려면:

```bash
distrobox-host-exec bash -c '
systemctl --user set-environment \
  QT_PLUGIN_PATH="$HOME/.local/lib/qt6/plugins" \
  GTK_IM_MODULE_FILE="$HOME/.local/lib/gtk-3.0/3.0.0/immodule.cache" \
  LD_LIBRARY_PATH="$HOME/.local/lib"
systemctl --user restart plasma-plasmashell.service
'
```

---

## 검증

호스트 KDE 앱이 `~/.local/lib`의 플러그인을 실제 로드했는지:

```bash
distrobox-host-exec bash -c '
PID=$(pgrep -x plasmashell | head -1)
grep -iE "fcitx" /proc/$PID/maps | sort -u
'
```

`/home/deck/.local/lib/qt6/plugins/.../libfcitx5platforminputcontextplugin.so` 라인이 보이면 OK.

이후 시스템 설정 검색바, 시작 메뉴 검색, KRunner 등에서 **Ctrl+Space** → 한글 입력 시도.

---

## 트러블슈팅

### 한글 입력 안 됨 — 어디서 끊겼는지

```bash
distrobox-host-exec bash -c '
echo "[1] systemd user env:"
systemctl --user show-environment | grep -E "QT_PLUGIN_PATH|GTK_IM_MODULE_FILE|LD_LIBRARY_PATH"
PID=$(pgrep -x plasmashell | head -1)
echo "[2] plasmashell env:"
tr "\0" "\n" < /proc/$PID/environ | grep -E "QT_PLUGIN_PATH|GTK_IM_MODULE_FILE|LD_LIBRARY_PATH"
echo "[3] plasmashell loaded fcitx:"
grep -iE "fcitx" /proc/$PID/maps | sort -u
'
```

- [1] 비어있음 → `environment.d/01-fcitx-host-plugins.conf`가 systemd에 안 잡힘. 재로그인하거나 5단계 set-environment 재실행
- [2] 비어있음 → plasmashell이 옛 env로 실행 중. `systemctl --user restart plasma-plasmashell.service`
- [3] 비어있음 → 플러그인 로드 실패. ldd로 의존성 확인:
  ```bash
  distrobox-host-exec bash -c 'LD_LIBRARY_PATH="$HOME/.local/lib" ldd ~/.local/lib/qt6/plugins/platforminputcontexts/libfcitx5platforminputcontextplugin.so | grep -E "not found|version"'
  ```
  - `Qt_6.X not found` → 호스트보다 신버전 빌드. 더 옛 fcitx5-qt 버전 필요. ↓
  - `libFcitx5...not found` → 의존 라이브러리 누락. 2단계 다시.

### 호환 버전 찾기

호스트 Qt6이 6.8이 아닐 때:

```bash
mkdir -p /tmp/probe && cd /tmp/probe
HOST_QT=$(distrobox-host-exec bash -c "objdump -p /usr/lib/libQt6Core.so.6 | grep -oE 'Qt_6\.[0-9]+' | sort -uV | tail -1")
echo "Host Qt max: $HOST_QT"

curl -s https://archive.archlinux.org/packages/f/fcitx5-qt/ \
  | grep -oE 'fcitx5-qt-[0-9.]+-[0-9]+-x86_64\.pkg\.tar\.zst' \
  | sort -uV | tac | head -20 \
  | while read pkg; do
    curl -sL -o "$pkg" "https://archive.archlinux.org/packages/f/fcitx5-qt/$pkg"
    rm -rf ext && mkdir ext && tar -C ext -xf "$pkg" 2>/dev/null
    SO="ext/usr/lib/qt6/plugins/platforminputcontexts/libfcitx5platforminputcontextplugin.so"
    [ -f "$SO" ] || continue
    PKG_QT=$(distrobox-host-exec objdump -p "$(realpath $SO)" 2>/dev/null \
      | grep -oE 'Qt_6\.[0-9]+' | sort -uV | tail -1)
    echo "$pkg → requires $PKG_QT"
  done
```

호스트 Qt 이하를 요구하는 가장 최신 버전을 선택. fcitx5-gtk도 같은 방식 (GLib 빌드 버전이 호스트 GLib 이하인 것 중 최신).

---

## 파일 체크리스트

| 경로 | 용도 |
|------|------|
| `~/.local/lib/qt6/plugins/platforminputcontexts/libfcitx5platforminputcontextplugin.so` | Qt6 IM 플러그인 |
| `~/.local/lib/libFcitx5Qt6DBusAddons.so*` | Qt6 의존 라이브러리 |
| `~/.local/lib/gtk-{3,4}.0/.../immodules/*fcitx5*` | GTK3/4 immodule |
| `~/.local/lib/libFcitx5GClient.so*` | GTK 의존 라이브러리 |
| `~/.local/lib/gtk-3.0/3.0.0/immodule.cache` | GTK3 immodule 캐시 |
| `~/.config/environment.d/01-fcitx-host-plugins.conf` | systemd user env |
| `~/.profile` (덧붙임) | 셸 환경 보조 |
