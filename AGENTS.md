# FVWM CDE Theme — AGENTS.md

## What This Is

An FVWM theme that emulates CDE (Common Desktop Environment). Part of the `fvwm-themes` system — configured via `.cfg` component files, not bare FVWM config.

## Directory Layout

| Path | Purpose |
|---|---|
| `theme.cfg` | **Master component registry.** Declares all components, their dependencies, options, and load order. Every file loaded by FVWM is declared here. |
| `theme-name.cfg` | Theme name metadata |
| `settings.cfg` | Sub-component options (animation, sound player, background, icon styles, session manager, xinerama, etc.) |
| `background.cfg` | Background image/color options |
| `colors.cfg` | Color scheme selector (41 CDE palettes via FvwmM4) |
| `bindings.cfg` | Keyboard shortcut variant selector |
| `modules.cfg` | Panel size option (Small / Large / None) |
| `buttons.cfg` | Window button variant selector |
| `fonts.cfg` | Font variant selector |
| `menustyle.cfg` | Menu style variant selector |
| `windowlook.cfg` | Window decoration variant selector |

### Core Components (loaded by `theme.cfg`)

| File | Purpose |
|---|---|
| `fonts` | Font function definitions (`FuncFvwmSetFont-*`). Actual font strings are set in the files that *call* these functions (see below). |
| `windowlook` | Window title bar font, icon title font, border style, button styles |
| `menustyle` | Menu font, menu layout options |
| `menus` | Root menu (`MenuFvwmRoot`) — XDG application categories, theme management, window ops, quit |
| `menus-programs` | Screen saver, window manager switcher menus. (Old Shells/Programs/System menus removed — replaced by XDG menu) |
| `modules/fonts` | Module-specific fonts (Pager BalloonFont, SmallFont) |
| `modules/main` | Module startup/stop functions. Loads `FvwmButtons-Panel` |
| `modules/styles` | Window styles for FvwmButtons-Panel and modules |
| `modules/buttonbar/large` | Large CDE panel layout (860×77) |
| `modules/buttonbar/small` | Small CDE panel layout (573×51) |
| `modules/create-buttonbar-config` | Perl script that dynamically generates panel config based on screen resolution |
| `bindings` | Key and mouse bindings. Uses `KeyMM` custom macro for modifier-restricted keys |
| `bindings.restrict-modifiers.yes/no` | Variant files — `yes` adds Shift requirement to Alt-Fn keys |
| `bindings.switch-mouse-2-3.yes/no` | Variant files — swap mouse buttons 2 and 3 |
| `buttons` | Window button layout (MWM style), mouse bindings on buttons |
| `functions` | Core FVWM functions (maximize, iconify, window list, etc.) |
| `functions-appbind` | Application bindings (terminal, editor, browser, mail, etc.) — **still uses xterm** |
| `globalfeel` | Focus policy, click-to-raise, snap/attraction settings |
| `globallook` | Default colorsets, FvwmIdent config |
| `styles` | Per-application window styles (sticky, no-title, etc.) |
| `cursors` | Cursor definitions |
| `sound` | Sound event files |
| `startup` | Start/Init/Restart function hooks (currently empty) |
| `images/` | Theme images (decor, menu icons, module icons) |
| `images/module/` | Panel button icons, has `large/` and `small/` subdirs |
| `scripts/` | FvwmScript applets (`FvwmApplet-CDEDayLarge`, `FvwmApplet-CDEDaySmall`) |
| `colors/main/` | Main colorset definitions |
| `colors/schemes/` | 41 CDE color scheme `.dp` files (Alpine, Arizona, etc.) |

### Personal Override Layer

`~/.fvwm/themes/personal/` — files here override theme defaults via the `*-extra` component mechanism. Key files:
- `menus-extra` — add personal menu entries
- `functions-appbind-extra` — override application bindings

## Font Configuration

Fonts use **XFT format** (FreeType). Pattern: `"xft:FontFamily:size=N:antialias=True"`

Font assignments are split across multiple files:

| Where | What | Currently Set To |
|---|---|---|
| `windowlook` (lines 1-2, 15-16) | Window title, Icon title | `xft:Ubuntu Nerd Font:size=14/12` |
| `menustyle` (line 11) | Menu font | `xft:Ubuntu Nerd Font:size=14` |
| `modules/fonts` (lines 2-9) | Pager BalloonFont, SmallFont | `xft:Ubuntu Nerd Font:size=12/8` |
| `fonts` (line 19) | FvwmIdent | `xft:UbuntuMono Nerd Font:size=13` |

The `fonts` file defines *functions* (`FuncFvwmSetFont-WindowTitle`, etc.) that other files call with the actual font string. Changing a font requires updating the calling site, not the function definition.

## CDE Panel (FvwmButtons-Panel)

The CDE front panel is a `FvwmButtons` module:

- **Layout configs**: `modules/buttonbar/large` (860×77) and `modules/buttonbar/small` (573×51)
- **Dynamic config**: `modules/create-buttonbar-config` (Perl) — generates config based on screen width, panel button count
- **Size selection**: Controlled by `modules.cfg` option `option.default=1` (1=small, 2=large, 3=disabled). Change `option.default=2` for large.
- **Panel sections**: Menu button (left), drag handle, iconify button (right), center panel (Swallow FvwmButton-CenterPanel + xclock), drawer buttons with arrow icons
- **Module startup**: `modules/main` — `FuncFvwmStartThemeModules` starts the panel

## Menu System

### Root Menu (`menus` → `MenuFvwmRoot`)

XDG application menus loaded via `PipeRead` at startup:

```fvwm
PipeRead `xdg_menu --format fvwm2 --root-menu /etc/xdg/menus/arch-applications.menu | sed 's/xterm -e/kitty -e/g'`
```

This replaces the old hardcoded Shells/Programs/System/Personal menus. Categories mapped:

| Root Menu Entry | XDG Popup |
|---|---|
| Accessories | `xdg_menu-Accessories` |
| Internet | `xdg_menu-Internet` |
| Office | `xdg_menu-Office` |
| Programming | `xdg_menu-Development` |
| Graphics | `xdg_menu-Graphics` |
| Sound & Video | `xdg_menu-Multimedia` |
| Games | `xdg_menu-Games` |
| Education | `xdg_menu-Education` |
| System Tools | `xdg_menu-System` |
| Settings | `xdg_menu-Settings` |

Additional root menu items: Terminal (kitty), Theme Management, Configuration, FVWM Modules, Window Operations, Quit.

### Key Bindings (in `bindings`)

| Binding | Action |
|---|---|
| `Alt+F1` | Root menu |
| `Alt+F2` | Window list |
| `Alt+F3` | Window ops menu |
| `Alt+F4` | Close window |
| `Alt+F5` | Raise/Lower |
| `Alt+F6` | Restore |
| `Alt+F7` | Move |
| `Alt+F8` | Resize |
| `Alt+F9` | Iconify |
| `Alt+F10` | Maximize |
| `Super+Q` | Close window |
| `Super+Return` | Launch kitty |

FVWM modifier codes: `4` = Super (Mod4), `M` = Alt (Mod1), `C` = Ctrl, `S` = Shift, `A` = Any.

`KeyMM` is a theme macro that conditionally requires Shift when `bindings.restrict-modifiers.yes` is active.

## Color Scheme System

Colors are generated at runtime by `FvwmM4` processing `.dp` files from `colors/schemes/`. The active scheme is selected in `colors.cfg` (`option.default=15` = Default). Colorsets are referenced as `$[fg.csN]`, `$[bg.csN]`, `$[shadow.csN]`, `$[hilight.csN]` throughout the theme.

## Application Bindings (`functions-appbind`)

All application functions use a 3-button convention:
- **Button 1** (`FuncFvwmXxx`): Primary app
- **Button 2** (`FuncFvwm2Xxx`): Secondary app
- **Button 3** (`FuncFvwm3Xxx`): Tertiary app

**Important**: `functions-appbind` still hardcodes `xterm` in many places (FuncFvwmTerminal, FuncFvwmRunInXterm, FuncFvwmViewManPage, etc.). These are independent from the XDG menu kitty substitution.

## Theme Config System (`*.cfg` files)

Each `.cfg` file declares a component with:
- `option+file=` / `option.value+file=` — selectable variants (radio buttons in the theme GUI)
- `variant+file=` — auto-detected or selectable sub-variants
- `provides` / `requires` / `depends` — dependency resolution
- `complements=` — overlay files read after the main component

The theme engine (`fvwm-themes-config` / `fvwm-themes-start`) reads these `.cfg` files, resolves dependencies, and generates the RC files (`~/.fvwm/themes-rc-3`, `~/.fvwm/themes/current-main/themes-rc-2`) that FVWM actually loads.

**Do not edit the RC files directly** — they are regenerated. Edit the theme component files or use `fvwm-themes-config` to change options.

## XDG Menu Integration

The XDG menu is loaded at FVWM startup via `PipeRead` in the RC files. Terminal apps use `kitty` instead of `xterm` via `sed` substitution in the PipeRead command.

The RC files are:
- `~/.fvwm/themes-rc-3` — primary runtime config
- `~/.fvwm/themes/current-main/themes-rc-2` — backup/alternate runtime config

Both must be kept in sync for changes to take effect.