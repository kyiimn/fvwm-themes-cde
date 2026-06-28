# AGENTS.md — ~/.fvwm

FVWM 2.7.0 window manager configuration. Static single-config setup, migrated from fvwm-themes to a flat file layout. No build system, no tests, no package manager — just FVWM config files.

## Architecture

`config` is the entry point. FVWM auto-discovers it at `$HOME/.fvwm/config` (first hit in the search order). It `Read`s the rest in order:

```
config → colors → settings → menus → windowops → panel → startup
```

| File | Role |
|---|---|
| `config` | Entry point. Env vars, ImagePath, helper functions, StartFunction/InitFunction. |
| `colors` | 41 Colorsets (Solaris CDE palette: purple-blue workspace, rose-magenta active windows, light blue-gray panel/menus). `FuncFvwmDecorBackground`, color table. Background: `xsetroot -solid "#6B6B9E"`. |
| `settings` | Global feel, fonts, global look, buttons, cursors, bindings, functions, app bindings, styles, window look, menu style, event handler, animation, banner, session manager. ~1400 lines, the biggest file. |
| `menus` | Root menu, XDG app menu, help, modules, configuration, quit, window manager switcher. XDG submenus are generated at runtime — see below. |
| `windowops` | Window operation menus (mouse button 2/3, titlebar), screenshot/print functions, screensaver menu. |
| `panel` | CDE front panel (FvwmButtons-Panel + FvwmButton-CenterPanel), FvwmPager, system tray (stalonetray), xeyes, xlogo, wmclock, task bar (FvwmIconMan), icon placement, desktop names. |
| `startup` | Locale, IME (ibus), XDG menu generation, background apps. |
| `images/` | 230 icons. Symlinks: `menu`, `16x16`, `mini`, `bar` → `16x16-kde`; `norm` → `48x48-infox`. |
| `sounds/` | 8 `.au` files for window events. |

## Critical syntax rules

**FVWM variables use `$[VAR]`, not `$VAR`.** Shell-style `$VAR` is treated as a literal string and `Read` will fail silently:
```fvwm
# WRONG — file not found
Read $FVWM_USERDIR/colors
# RIGHT
Read $[FVWM_USERDIR]/colors
```

## FVWM 2.7.0 compatibility gotchas

These were removed from this config because they error or warn on 2.7.0:

| Removed | Reason | Replacement used |
|---|---|---|
| `SnapAttraction` (standalone) | DEPRECATED | `Style * SnapAttraction 0` |
| `SnapGrid` (standalone) | DEPRECATED | `Style * SnapGrid 1 1` |
| `EdgeResistance scrolling moving` (3-arg) | DEPRECATED | `EdgeResistance delay` + `Style * EdgeMoveDelay` + `Style * EdgeMoveResistance` |
| `GNOMEUseHints` / `GNOMEIgnoreHints` | Bad style option (GNOME1 support not compiled in this build) | Removed entirely |
| `HilightIconBackgroundColorset N` | Not a valid Style option in 2.7.0 | Removed; `IconBackgroundColorset` is the only valid variant |
| `SameType` param to SnapAttraction | Unconsumed argument warning | Dropped |

## XDG menu is runtime-generated, not hardcoded

`menus` contains `Popup "xdg_menu-Accessories"` etc. but does **not** define those menus. They are created at FVWM startup by:

```fvwm
PipeRead `xdg_menu --format fvwm2 | sed 's/xterm -e/kitty -e/g'`
```

This lives in `startup` (last file loaded). If `xdg_menu` is missing or fails, those submenus will be empty — that's expected, not a bug. Do not hardcode `xdg_menu-*` menu definitions in `menus`.

## Testing config changes

No X server running? Use Xvfb for headless validation:

```bash
Xvfb :99 -screen 0 1280x1024x24 &>/dev/null &
sleep 1
DISPLAY=:99 timeout 5 fvwm -f ~/.fvwm/config 2>&1 | grep '\[fvwm\]'
# exit code 124 = timeout = config loaded OK (fvwm ran until killed)
# any [fvwm][...] ERROR lines = problems
killall Xvfb
```

Zero `[fvwm]` lines = clean load.

## fvwm-themes removal

This config was migrated from fvwm-themes. `fvwm-themes-start`, `fvwm-themes-config`, `fvwm-themes-script` are **not installed**. The `fvwm-themes.desktop` xsession entry exists but its `Exec` binary is missing — use the `fvwm.desktop` xsession entry instead (launches `/usr/bin/fvwm` which auto-finds `~/.fvwm/config`).

All `FuncFvwmThemes*` functions, theme management menus, `FvwmScript-ThemesCenter`, `FvwmForm-ThemeSettings`, and `FvwmM4` preprocessing have been removed. Colors are hardcoded hex values (pre-expanded from the CDE Cinnamon `.dp` palette).

## FvwmScript files

FvwmScript searches `$FVWM_USERDIR` then `$FVWM_DATADIR` (same as `Read`). System scripts in `/usr/share/fvwm/FvwmScript-*` are referenced by `menus`:

- `FvwmScript-BellSetup`, `KeyboardSetup`, `ScreenSetup`, `PointerSetup` — X config
- `FvwmScript-Colorset` — colorset editor
- `FvwmScript-FileBrowser` — file browser

Note: `FvwmScript-ColorSelector`, `FontSelector`, `IconBrowser`, `ImageBrowser` are fvwm-themes-only scripts and are **not installed**. They were removed from menus.

## CDE panel and right-bottom widgets

The CDE panel (`FvwmButtons-Panel`) is a 860x77 FvwmButtons at bottom-center. Internal grid is 43 columns x 9 rows with `BoxSize fixed`. Large buttons (3x7) measure 54x57px internally.

Right-bottom widgets (in `panel`), each 60x60 internal with `BorderWidth 3, FvwmBorder` and sunken relief (`Frame -1`, 1px shadow) using Colorset 8 (bg + hi/sh for shadow effect). Geometry offsets include border spacing (6px between buttons = 3px border x 2):

| Widget | FvwmButtons name | Geometry | Swallows | Notes |
|---|---|---|---|---|
| wmclock | `FvwmButtons-Clock` | `60x60-198-0` | `wmclock` | `Swallow(NoHints)`, `-24` flag |
| xlogo | `FvwmButtons-Logo` | `60x60-132-0` | `xlogo` | `Swallow(NoHints)`, `-geometry 1x1-3000-3000` (1:1, fills button) |
| xeyes | `FvwmButtons-Eyes` | `60x60-66-0` | `xeyes` | `Swallow` (Hints mode, respects aspect ratio). `-geometry 60x40-3000-3000` (3:2 aspect) |
| System tray | `FvwmButtons-Tray` | `60x60-0-0` | `stalonetray` | `Swallow(NoHints)` forces resize. `~/.stalonetrayrc`: `icon_size 16`, `slot_size 20`, `geometry 1x1-3000-3000` |
| wmpulsemixer | `FvwmButtons-Mixer` | `60x60-264-0` | `wmpulsemixer` | `Swallow(NoHints)`, `-a` flag (frameless) |
| wmcube | `FvwmButtons-SysMon` | `60x60-330-0` | `wmsysmon` | `Swallow(NoHints)`. Replaces wmcube which didn't render in Swallow |

Colorset 8 defines `hi` (hilight) and `sh` (shadow) colors for the sunken relief border — creates an inset shadow effect so content appears recessed into the button. `Frame -1` = 1px sunken relief (negative Frame inverts relief to sunken). Use `Swallow(NoHints)` for apps that should fill the button completely (stalonetray, xlogo); use plain `Swallow` (Hints mode) for apps with fixed aspect ratios (xeyes).

Both are started/stopped in `FuncFvwmStartThemeModules` / `FuncFvwmStopThemeModules`. The `NoHints` swallow flag is required — stalonetray and xeyes report their own size hints, which FvwmButtons must override to fit 54x57.

FvwmPager (`FvwmPager-Single`) is at `242x101-0-66` (right-bottom, above the tray buttons), `BorderWidth 3, FvwmBorder`.

Task bar (`FvwmIconMan-TaskBar`) is at the top of the screen (`+0+0`), shows open windows as buttons with `Format "%t"` (window title). Uses Colorset 10/11/12 for plain/focus/select states. `Resolution screen` shows only windows on current screen. `DontShow` excludes FVWM module windows. Mouse bindings: left=Focus, middle=Iconify, right=Close.

## Missing system commands

`xlock` and `xscreensaver-command` are not installed. The screensaver menu in `windowops` references them — those menu items will fail silently. Install `xlockmore` or `xscreensaver` if needed.

## Session manager

Uses `xsm`. Quit menu sends `killall -TERM xsm` / `killall -USR1 xsm` (save session). `SESSION_MANAGER_NAME=xsm` is set in `settings`.