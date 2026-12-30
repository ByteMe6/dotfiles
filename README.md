<div align="center">

# Hyprland · Arch Linux

Lua configuration · Wallpaper colours by Matugen

<samp>
Hyprland · Waybar · Rofi · Kitty · Fish · Eww · Mako · Matugen
</samp>

<br>

![Arch Linux](https://img.shields.io/badge/Arch_Linux-1793D1?style=for-the-badge&logo=archlinux&logoColor=white)
![Hyprland](https://img.shields.io/badge/Hyprland_0.55+-58E1FF?style=for-the-badge&logo=hyprland&logoColor=black)
![Wayland](https://img.shields.io/badge/Wayland-FFBB00?style=for-the-badge&logo=wayland&logoColor=black)
![Lua](https://img.shields.io/badge/config_in_Lua-2C2D72?style=for-the-badge&logo=lua&logoColor=white)
![Fish](https://img.shields.io/badge/fish_shell-4AAE47?style=for-the-badge&logo=gnubash&logoColor=white)

<br>

<a href="pics/Showcase.mp4"><img src="pics/showcase.gif" width="800" alt="Desktop tour: Waybar, Wi-Fi, brightness, Rofi and tiled Kitty terminals"></a>

**[Watch the full tour · 1080p MP4 · 21 s](https://raw.githubusercontent.com/ByteMe6/dotfiles/master/pics/Showcase.mp4)** · [Setup](#install) · [Keybinds](#keybinds)

</div>

---

## Desktop

![Two tiled Kitty windows running cmatrix and fastfetch](pics/shot-split.png)

<table>
<tr>
<td width="50%"><img src="pics/shot-terminal.png" alt="Kitty with Fastfetch"></td>
<td width="50%"><img src="pics/shot-rofi.png" alt="Rofi menu"></td>
</tr>
<tr><td align="center">Kitty · Fish · Fastfetch</td><td align="center">Rofi · demo menu</td></tr>
<tr>
<td align="center"><img width="320" src="pics/shot-wifi.png" alt="Eww Wi-Fi network switcher"></td>
<td align="center"><img width="320" src="pics/shot-brightness.png" alt="Eww brightness slider"></td>
</tr>
<tr>
<td align="center"><sub>Eww — Wi-Fi networks, refresh and signal strength</sub></td>
<td align="center"><sub>Eww brightness popup — external monitor over DDC/CI</sub></td>
</tr>
</table>

---

## Stack

| | | |
|---|---|---|
| **Compositor** | [Hyprland](https://hypr.land) 0.55+ | Lua config, dwindle, 2-pass blur, custom bezier |
| **Wallpaper** | hyprpaper | |
| **Bar** | Waybar | grouped modules, mpris, DDC brightness button, XKB menu |
| **Launcher** | Rofi | `drun` + `calc` + `filebrowser` + `window`, tabbed |
| **Widgets** | Eww | Wi-Fi network picker and brightness popup |
| **Terminal** | Kitty | `background_opacity 0.5`, JetBrains Mono NL |
| **Shell** | Fish | fastfetch on interactive start |
| **Notifications** | Mako | per-app rules |
| **Lock** | swaylock | |
| **Colours** | [Matugen](https://github.com/InioX/matugen) | Material You palette from the wallpaper |
| **Fetch** | fastfetch | boxed layout, Kitty graphics-protocol logo |

---

## Notable

**Colours follow the wallpaper.** Run `matugen image /path/to/wallpaper.png` to regenerate the Waybar, Eww and Rofi palettes. Set the matching wallpaper in `hypr/hyprpaper.conf`.

```toml
[templates.waybar]
input_path     = '~/.config/matugen/templates/waybar.css'
output_path    = '~/.config/waybar/theme.css'
reload_command = 'pkill -USR2 waybar'
```

`waybar/style.css` holds the structure plus fallback colours, then `@import "theme.css"` so the
generated palette wins. Change wallpaper → bar re-tints, no restart.

**Wi-Fi panel.** Click the network icon to open Eww. The active network appears first, followed by nearby networks sorted by signal. Click a saved network to connect or the active one to disconnect. For a new secured network, set up the password in NetworkManager first. The tour uses sample network names and a curated Rofi menu.

**Three keyboard layouts.** `us,ru,ua` on <kbd>Ctrl</kbd>+<kbd>Space</kbd>. The Waybar module shows
`ENG`/`RU`/`UA`; `waybar/scripts/lang.sh` reads the live list from `hyprctl` and anchors a Rofi picker
under the indicator.

**Side mouse buttons switch workspaces.** `mouse:275` / `mouse:276` move to the previous/next
workspace (`hypr/conf/keybinds.lua`).

---

## Keybinds

`mainMod` = <kbd>Super</kbd>

<kbd>Super</kbd> + <kbd>Return</kbd> opens Kitty, <kbd>Super</kbd> + <kbd>Tab</kbd> opens Rofi, and <kbd>Super</kbd> + <kbd>E</kbd> opens Dolphin.

<table>
<tr><td valign="top">

**Window & workspace**

| Keys | |
|---|---|
| <kbd>Super</kbd>+<kbd>Q</kbd> | close |
| <kbd>Super</kbd>+<kbd>F</kbd> | fullscreen |
| <kbd>Super</kbd>+<kbd>V</kbd> | float |
| <kbd>Super</kbd>+<kbd>P</kbd> | pseudo |
| <kbd>Super</kbd>+<kbd>←↑↓→</kbd> | focus |
| <kbd>Super</kbd>+<kbd>1…0</kbd> | workspace |
| <kbd>Super</kbd>+<kbd>Shift</kbd>+<kbd>1…0</kbd> | move to workspace |

</td><td valign="top">

**Scratchpads & hardware**

| Keys | |
|---|---|
| <kbd>Super</kbd>+<kbd>S</kbd> | magic scratchpad |
| <kbd>F7</kbd> / <kbd>F8</kbd> | monitor brightness (DDC) |
| <kbd>Ctrl</kbd>+<kbd>Space</kbd> | cycle kb layout |
| `XF86Audio*` | pamixer / playerctl |

</td></tr>
</table>

Mouse: <kbd>Super</kbd>+drag to move, +right-drag to resize, +scroll to change workspace.

---

## Layout

```
dotfiles/
├── hypr/
│   ├── hyprland.lua          # entry point
│   ├── conf/*.lua            # env, monitors, input, workspaces,
│   │                         # windowrules, keybinds, autostart
│   ├── hyprlang-backup/      # pre-Lua config, kept as a fallback
│   ├── hyprpaper.conf
│   └── check-config.sh
├── waybar/       config, style.css, theme.css (generated), scripts/
├── rofi/         config.rasi  (+ an old wofi theme under rofi/wofi/)
├── eww/          eww.yuck, eww.scss, scripts/  ← Wi-Fi + DDC brightness
├── matugen/      config.toml, templates/
├── kitty/        kitty.conf, themes/
├── fish/         config.fish, conf.d/
├── fastfetch/    config.jsonc + logo
├── mako/  swaylock/  wofi/
├── controller-wofi.py        # DualSense → launcher (lives in ~/.local/bin)
└── pics/                     # wallpapers + sanitized UI previews
```

Note: the directory is `conf/`, **not** `conf.d/` — Lua's `require()` treats `.` as a path separator,
so `"conf.d/x"` would resolve to `conf/d/x`.

---

## Install

Directories mirror `~/.config`, so symlink what you want:

```bash
git clone https://github.com/ByteMe6/dotfiles ~/dotfiles
cd ~/dotfiles

for d in hypr waybar rofi eww matugen kitty fish fastfetch mako swaylock wofi; do
    ln -sT "$PWD/$d" ~/.config/"$d"
done

install -Dm755 controller-wofi.py ~/.local/bin/controller-wofi.py
```

Packages: **[DEPENDENCIES.md](DEPENDENCIES.md)**.

Existing config directories are skipped with an error. Back them up before replacing them. The active Lua configuration starts at `hypr/hyprland.lua`; `hypr/check-config.sh` checks the legacy configuration.

---

## Local customization

Machine-specific paths, monitor settings and private application shortcuts may need adjusting
before installation. Personal network names and application windows are intentionally excluded
from the screenshots.

---

<div align="center">
<sub>Wallpaper: Thorfinn, <i>Vinland Saga</i> — <code>pics/torfinBack.png</code>.</sub>
</div>
