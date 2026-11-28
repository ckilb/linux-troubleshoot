# Global Mouse Gestures (BetterTouchTool-like) with InputActions on Aurora / KDE

## Goal

System-wide mouse gestures like BetterTouchTool on macOS — specifically
**Opera-style**: hold the right mouse button, draw a shape, release.

## System

- Aurora (ublue, `aurora-dx:stable`, Fedora 45 Kinoite base) — **atomic**, packages via `rpm-ostree`
- KDE Plasma / KWin **6.8.3**, Wayland
- Tool: [InputActions](https://github.com/InputActions/kwin) — a **KWin plugin** (not a replacement for KWin, Aurora's KWin stays untouched)
- Installed versions: `inputactions-kwin 0.9.2.1`, `inputactions-ctl 0.9.0.0`, `inputactions-overlay 0.10.0.0` (+ `yaml-cpp` from Fedora)

## Install (Fedora atomic)

There is no COPR/ublue package. Official way: build RPMs in a container whose
`kwin-devel` version matches the host KWin, then layer them.

```bash
# 1. check host KWin and what the container would build against
rpm -q kwin                                                    # kwin-6.8.3-1.fc45
podman run --rm registry.fedoraproject.org/fedora:45 dnf -q repoquery --latest-limit 1 kwin-devel   # 6.8.3

# 2. build RPMs in a throwaway container (output lands in ~/.local/share/inputactions-installer/)
mkdir -p ~/.local/share/inputactions-installer
curl -o ~/.local/share/inputactions-installer-install.sh \
  https://raw.githubusercontent.com/InputActions/installer/refs/heads/main/install.sh
chmod +x ~/.local/share/inputactions-installer-install.sh

podman run --rm --security-opt label=disable -v ~/.local/share:/data:z -e XDG_DATA_HOME=/data \
  registry.fedoraproject.org/fedora:45 bash -c '
    dnf -y install git cmake extra-cmake-modules gcc-g++ make qt6-qtbase-devel kwin-devel \
      kf6-ki18n-devel kf6-kguiaddons-devel kf6-kcmutils-devel kf6-kconfigwidgets-devel \
      qt6-qtbase qt6-qtdeclarative-devel kf6-kguiaddons kf6-ki18n wayland-devel yaml-cpp \
      yaml-cpp-devel libepoxy-devel libevdev libevdev-devel libdrm-devel cli11-devel rpm-build \
      layer-shell-qt-devel qt6-qttools-devel vulkan-headers libxkbcommon-devel
    /data/inputactions-installer-install.sh --ctl --kwin --overlay -p RPM --latest-stable'

# 3. layer on the host (no sudo needed here, polkit allows it) and reboot
cd ~/.local/share/inputactions-installer
rpm-ostree install ./inputactions-ctl.rpm ./inputactions-kwin.rpm ./inputactions-overlay.rpm
systemctl reboot
```

Enable the plugin (persists in `~/.config/kwinrc` → `[Plugins] kwin_gesturesEnabled=true`):

```bash
kwriteconfig6 --file kwinrc --group Plugins --key kwin_gesturesEnabled true
# or: System Settings → Desktop Effects → Tools → InputActions
```

## Config

File: `~/.config/inputactions/config.yaml` — auto-reloads on save.

| Gesture (hold right button) | Action |
|---|---|
| ← | Back |
| → | Forward |
| ↓ | New tab (Ctrl+T) |
| ↓→ | Close tab (Ctrl+W) |
| ↑↓ | Reload (F5) |
| ↓← | Minimize window |
| ↑→ | Maximize / restore window |
| ↑← | Reopen closed tab (Ctrl+Shift+T) |
| Meta + wheel | Volume |

Uses `type: stroke` (shape matched on button release), not `type: swipe`.
Swipes fire on direction, so multi-part gestures like "down, then right" are
impossible with them. Stroke and swipe triggers can't be mixed on the same
button.

```yaml
# InputActions config — docs: https://wiki.inputactions.org
# Auto-reloads on save. Check for mistakes with:  inputactions config issues
#
# Opera-style mouse gestures: hold RIGHT button, draw the shape, release.
# The shape is matched when you release, so multi-part gestures like
# "down, then right" work. A plain right-click still opens the context menu.
#
# Stroke codes were generated for perfect straight lines. To record your own
# shape instead: System Settings > Desktop Effects > InputActions (gear icon),
# or run:  inputactions record-stroke
#
# Gestures act on the active (focused) window.

mouse:
  gestures:
    # ← Left: Back
    - type: stroke
      strokes: [ 'ZDIAZAAyZAA=' ]
      mouse_buttons: [ right ]
      actions:
        - input:
            - mouse: [ back ]

    # → Right: Forward
    - type: stroke
      strokes: [ 'ADIAAGQyZAA=' ]
      mouse_buttons: [ right ]
      actions:
        - input:
            - mouse: [ forward ]

    # ↓ Down: New tab
    - type: stroke
      strokes: [ 'MgAAMjJkZAA=' ]
      mouse_buttons: [ right ]
      actions:
        - input:
            - keyboard: [ leftctrl+t ]

    # ↓→ Down, Right: Close tab
    - type: stroke
      strokes: [ 'AAAAMgBkMgBkZGQA' ]
      mouse_buttons: [ right ]
      actions:
        - input:
            - keyboard: [ leftctrl+w ]

    # ↑↓ Up, Down: Reload
    - type: stroke
      strokes: [ 'MmQAzjIAMjIyZGQA' ]
      mouse_buttons: [ right ]
      actions:
        - input:
            - keyboard: [ f5 ]

    # ↓← Down, Left: Minimize window (classic Opera)
    - type: stroke
      strokes: [ 'ZAAAMmRkMmQAZGQA' ]
      mouse_buttons: [ right ]
      actions:
        - plasma_shortcut: kwin,Window Minimize

    # ↑→ Up, Right: Maximize / restore window (extra, not Opera)
    - type: stroke
      strokes: [ 'AGQAzgAAMgBkAGQA' ]
      mouse_buttons: [ right ]
      actions:
        - plasma_shortcut: kwin,Window Maximize

    # ↑← Up, Left: Reopen closed tab (extra, not Opera)
    - type: stroke
      strokes: [ 'ZGQAzmQAMmQAAGQA' ]
      mouse_buttons: [ right ]
      actions:
        - input:
            - keyboard: [ leftctrl+leftshift+t ]

    # Unused shapes you can assign:
    #   ↑ up: 'MmQAzjIAZAA='

    # Meta + scroll wheel -> volume
    - type: wheel
      direction: up_down
      conditions:
        - $keyboard_modifiers == meta
      actions:
        - on: update
          interval: '+'
          input:
            - keyboard: [ volumedown ]
        - on: update
          interval: '-'
          input:
            - keyboard: [ volumeup ]
```

### Generating stroke codes

Strokes are normally recorded (`inputactions record-stroke` or the KCM in
System Settings → Desktop Effects → InputActions). The codes above were instead
generated from ideal polylines, by porting the encoder from the plugin source
(`lib/core/src/libinputactions/triggers/StrokeTrigger.cpp` → `Stroke::finish()`,
`dbus/DBusInterfaceBase.cpp` → `strokeToBase64()`). Each point becomes 4
signed bytes `x, y, t, alpha` × 100. Screen coords, y grows downward.

```python
import math, base64, struct
def enc(path):
    pts=[{'x':float(x),'y':float(y),'t':0.0,'a':0.0} for x,y in path]
    n=len(pts)-1; tot=0.0
    for i in range(n):
        tot+=math.hypot(pts[i+1]['x']-pts[i]['x'],pts[i+1]['y']-pts[i]['y']); pts[i+1]['t']=tot
    for p in pts: p['t']/=tot
    xs=[p['x'] for p in pts]; ys=[p['y'] for p in pts]
    s=max(max(xs)-min(xs),max(ys)-min(ys)) or 1
    cx=(min(xs)+max(xs))/2; cy=(min(ys)+max(ys))/2
    for p in pts: p['x']=(p['x']-cx)/s+0.5; p['y']=(p['y']-cy)/s+0.5
    for i in range(n): pts[i]['a']=math.atan2(pts[i+1]['y']-pts[i]['y'],pts[i+1]['x']-pts[i]['x'])/math.pi
    b=bytearray()
    for p in pts:
        for k in 'xyta': b+=struct.pack('b',int(p[k]*100))
    return base64.b64encode(bytes(b)).decode()

print(enc([(0,0),(0,1),(1,1)]))   # down, right -> 'AAAAMgBkMgBkZGQA'
```

A Python port of `Stroke::compare()` was used to check the codes: 200 sloppy
attempts per shape (±15° angle, 0.6–1.4× segment length) gave 0
misrecognitions.

## Pitfalls hit

- **Nothing works until reboot.** `rpm-ostree install` only stages a deployment. Check with `rpm -q inputactions-kwin`.
- **Docs track `main`, not the release.** wiki.inputactions.org/main documents unreleased code. `--latest-stable` builds the last tag (v0.9.2.1, whose core is from June 2026), which lacks e.g. the `activate_window` action. Using it made the whole config fail to load. Before using a docs feature, check the installed source: `~/.local/share/inputactions-installer/kwin/lib/core/src/libinputactions/config/parsers/core.cpp`.
- **Always validate after editing:** `inputactions config issues` (empty output = OK). Manual reload: `inputactions config reload`.
- `qdbus6` (used in the docs) is not on PATH on Aurora. Use `qdbus` (`/usr/lib64/qt6/bin/qdbus`).
- Gestures act on the **focused** window (no `activate_window` in this version).
- Ctrl+T/W are sent globally. In Konsole Ctrl+W deletes a word. Restrict with a condition like `$window_class matches brave` if needed.

## Maintenance: KWin updates

The plugin links against `libkwin.so.6`, which has no stable ABI, so it must
be built against the exact KWin version. After an Aurora image update bumps
KWin, gestures stop working (the plugin is refused, or rarely KWin crashes).
Rebuild:

```bash
rpm-ostree uninstall inputactions-ctl inputactions-kwin inputactions-overlay
# rerun the container build above (fedora image whose kwin-devel == new host kwin), then
cd ~/.local/share/inputactions-installer && rpm-ostree install ./inputactions-{ctl,kwin,overlay}.rpm
systemctl reboot
```

## Recovery

- Hold **Backspace + Space + Enter** for 2 s → suspends InputActions until the next config reload.
- If KWin crashes repeatedly: remove `kwin_gesturesEnabled=true` from `~/.config/kwinrc`.
- Full removal: `rpm-ostree uninstall inputactions-ctl inputactions-kwin inputactions-overlay` + reboot.

## Verify

```bash
rpm -q inputactions-kwin
qdbus org.kde.KWin /Effects org.kde.kwin.Effects.isEffectLoaded kwin_gestures   # true
inputactions config issues                                                       # no output
```
