# 3단계 (선택) — 호스트 KDE 데스크톱 한글 입력

호스트 KDE Plasma 앱(시스템 설정, 시작 메뉴 검색바, KRunner, Dolphin 등)에서 한글 입력. [`2-korean-input.md`](./2-korean-input.md)까지 끝낸 뒤 진행.

> 사용자 수동 진행 권장. sudo + polkit 프롬프트가 많고, **SteamOS 시스템 업데이트가 들어오면 휘발됨** (`/usr`이 새 스냅샷으로 교체). 업데이트 후엔 이 가이드를 다시 실행해야 호스트 한글이 복구됨.

## 왜 별도 설치가 필요한가

호스트 Qt6 앱은 `/usr/lib/qt6/plugins/platforminputcontexts/`에서 fcitx IM 플러그인을 로드해야 fcitx5와 통신 가능. Flatpak Fcitx5는 그 플러그인을 자기 샌드박스 안에만 동봉하고 호스트 Qt6에서는 ABI상 로드 불가. 호스트 SteamOS pacman으로 `fcitx5-qt`와 `fcitx5-gtk`를 추가 설치 필요.

---

## 1. SteamOS read-only 해제

```bash
sudo steamos-readonly disable
```

## 2. pacman 키링 초기화

SteamOS 미러는 자체 서명 키(`ci-package-builder-1@steamos.cloud`)를 쓰므로 **`holo` 키링이 필수**. Arch 키링만 populate하면 검증 실패.

```bash
sudo pacman-key --init
sudo pacman-key --populate archlinux
sudo pacman-key --populate holo
```

## 3. fcitx5 IM 플러그인 설치

```bash
sudo pacman -Syy
sudo pacman -S --noconfirm --needed fcitx5-qt fcitx5-gtk
```

`fcitx5-qt`는 Qt5/Qt6 IM 플러그인을, `fcitx5-gtk`는 GTK2/3/4 immodule을 깔아줌.

## 4. 검증

```bash
ls /usr/lib/qt6/plugins/platforminputcontexts/ | grep fcitx
ls /usr/lib/gtk-3.0/*/immodules/ | grep fcitx
ls /usr/lib/gtk-4.0/*/immodules/ | grep fcitx
```

`libfcitx5platforminputcontextplugin.so`, `im-fcitx5.so`, `libim-fcitx5.so`가 보이면 OK.

## 5. 적용

```bash
sudo reboot
```

부분 재시작도 가능:

```bash
kquitapp6 plasmashell && kstart plasmashell &
```

## SteamOS 업데이트 후 복구

OS 업데이트 후 호스트 한글이 다시 안 되면 1~3단계만 재실행. (`fcitx5-qt`/`fcitx5-gtk` 패키지가 캐시에 남아있으면 빠르게 끝남.)

---

## 파일 체크리스트

| 경로 | 용도 |
|------|------|
| `/usr/lib/qt6/plugins/platforminputcontexts/libfcitx5*.so` | 호스트 Qt6 IM 플러그인 |
| `/usr/lib/gtk-{3,4}.0/*/immodules/*fcitx5*` | 호스트 GTK IM 모듈 |
