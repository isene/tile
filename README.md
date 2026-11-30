# tile - Pure Assembly Tiling Window Manager

<img src="img/tile.svg" align="left" width="150" height="150">

![Version](https://img.shields.io/badge/version-0.1.96-blue)
![Assembly](https://img.shields.io/badge/language-x86__64%20Assembly-purple)
![License](https://img.shields.io/badge/license-Unlicense-green)
![Platform](https://img.shields.io/badge/platform-Linux%20x86__64-blue)
![Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)
![Binary](https://img.shields.io/badge/binary-~136KB-orange)
![X11](https://img.shields.io/badge/protocol-X11%20wire-ff6600)
[![Energy class A](https://raw.githubusercontent.com/isene/grade/HEAD/badges/A.svg "tile: energy class A")](https://github.com/isene/grade#grades-measured)
[![Energy class C](https://raw.githubusercontent.com/isene/grade/HEAD/badges/C.svg "strip: energy class C")](https://github.com/isene/grade#grades-measured)

Tiling window manager written in x86_64 Linux assembly. No libc, no
toolkit, pure syscalls. Speaks X11 wire protocol directly via Unix
socket.

Part of the **[CHasm](https://github.com/isene/chasm)** (CHange to ASM)
suite, alongside [bare](https://github.com/isene/bare) (shell),
[show](https://github.com/isene/show) (file viewer), and
[glass](https://github.com/isene/glass) (terminal emulator).

<br clear="left"/>

![tile in action](img/screenshot.png)

A tile-managed desktop: row-of-squares bar across the top, tabs on
the left, workspace indicators on the right, glass panes in a
master/stack layout, **strip** + the **asmites** (the per-segment
programs in [chasm-bits](https://github.com/isene/chasm-bits))
driving the status row above tile's bar, **show** in the left +
bottom-right panes, **bare** behind the prompt. Every binary on
screen is pure x86_64 assembly.

**Status: daily-driver since 2026-04 (the author runs nothing else).**
See [PLAN.md](PLAN.md) for the full architecture and roadmap, and
[CONFIG-FUTURE.md](CONFIG-FUTURE.md) for hardcoded constants that may
become `~/.tilerc` keys later.

## Goals

- Replace i3 + i3bar + i3status + conky + stalonetray for the
  author's daily workflow
- No floating windows. Tiling only.
- Tabbed layout as default (matches typical vim/glass usage)
- Smart workspace cycling (Win+Right/Left walks only populated
  workspaces; Win+N jumps direct)
- Workspace pinned to output (external monitor always shows a
  designated workspace)
- A real bar (`strip`) with system tray (XEMBED) — coming in phase 2

## Build (requires nasm and ld)

```bash
git clone https://github.com/isene/tile.git
cd tile
make
```

## Run safely under Xephyr (development)

[Xephyr](https://www.freedesktop.org/wiki/Software/Xephyr/) is a
nested X server that runs as a window inside your existing X
session. tile inside Xephyr cannot affect your host i3/Gnome/KDE
session, so a crash or bug just kills the Xephyr window.

```bash
sudo apt install xserver-xephyr        # Debian/Ubuntu (Arch: xorg-server-xephyr)

make xephyr                            # windowed Xephyr (1280x800)
make xephyr-multi                      # dual-output simulation (+xinerama)
```

### A subtlety about keybindings

Xephyr (even with `-fullscreen`) does **not** shield keystrokes from
the host window manager. The host WM's passive key grabs fire first —
if your host i3 binds `Mod4+Return`, then `Mod4+Return` typed inside
Xephyr is captured by i3, not delivered to tile.

For development under i3, bind tile to chords i3 doesn't grab. Alt is
essentially unused by typical i3 configs, so the built-in defaults
(when there is no `~/.tilerc`) are:

| Key | Action |
|-----|--------|
| `Alt+Return`  | Spawn glass |
| `Alt+q`       | Close the focused window cleanly (WM_DELETE_WINDOW) |
| `Alt+Shift+q` | Exit tile |

Once you cold-switch from i3 to tile on real hardware, `Mod4+`-style
binds work fine — see `tilerc.example` for the config syntax.

To launch a test app inside the Xephyr session:

```bash
DISPLAY=:9 glass                        # or: DISPLAY=:9 xterm
```

## Current capabilities

- X11 wire protocol over Unix socket, MIT-MAGIC-COOKIE-1 authentication
- Claims SubstructureRedirectMask on the root (single-WM enforcement)
- ICCCM `WM_DELETE_WINDOW` — `kill` asks the app to close cleanly
- **10 workspaces** with `workspace N` / `move-to N` / smart cycling
  (`workspace next-populated` walks only populated workspaces) /
  `workspace back-and-forth`
- **Per-workspace layout**: TABBED, SPLIT_H, SPLIT_V, MASTER. New
  windows append; cycle / reorder / move tabs across workspaces.
  Closing the active tab auto-focuses the next-most-recent one.
  Tab cycling in TABBED reconfigures the new active before mapping,
  so siblings sized in MASTER/SPLIT take the full TABBED geometry
  on cycle (no half-screen leftovers).
- **Multi-output (Xinerama)** with workspace-pinned outputs: a
  designated workspace always shows on the external monitor.
- **Row-of-squares bar** at the very top: WS squares grouped
  `[1 2 3]·[4 5 6]·[7 8 9]·[0]` with configurable per-WS colour
  overrides, vertical separator bar, layout-mode glyph (TABBED ☰,
  SPLIT_H ▌▐, SPLIT_V ▀▄, MASTER ▌▘▖), then the tab strip
  (current = bright, others dimmed).
- **strip status row** (companion bar) with text segments fed by
  the [chasm-bits](https://github.com/isene/chasm-bits) asmites
  (clock, battery, cpu, mem, disk, net, mailbox, brightness, vol,
  weather, wintitle). Per-segment refresh interval, `+N` leading-gap
  override, `>` to set a segment and all after it flush right,
  `@wintitle:N` a window title at least N letters wide that runs on
  to the segments set flush right,
  default-fg colour, all driven by `~/.striprc`. `blocks = 1` puts
  each segment on a block of colour, carried on through the gap after
  it; `colours = #a, #b, ...` gives the segments colours in turn,
  `block_text` the letters on a block and `bold = 1` bold letters. The
  LCARS view of [fe2o3](https://github.com/isene/fe2o3) sets them.
  `segment_fg = #rrggbb` gives every segment's letters one colour
  instead of the one on its own line; colours a segment prints itself
  stay. The bar draws half-width katakana too. The matrix view uses both.
- **XEMBED system tray** (phase 2c) — apps that emit `_NET_WM_S0`
  selection requests dock into strip's tray area.
- **Stash / unstash** — i3 scratchpad replacement: a small LIFO of
  unmapped tabs you can pop back to the current workspace.
- **In-place restart** — `restart` action does
  `execve("/proc/self/exe")`, picking up a freshly-built tile binary
  without losing any X clients (X owns the windows, WM just
  reconnects).
- WM-initiated unmaps don't get treated as window-closed
- **Pager requests**: a `_NET_ACTIVE_WINDOW` ClientMessage raises that
  window's tab, a `_NET_CURRENT_DESKTOP` one (`wmctrl -s N`, 0-based)
  switches workspace, so other programs never have to fake Mod4+N
- `~/.tilerc` and `~/.striprc` config parsers (reload via SIGUSR1)

See `tilerc.example` for the full config syntax. Recognised
statements: `bind <chord> <action> [arg]`, `exec <cmdline>`,
`key = value` for bar appearance, `# comments`.
Modifiers: `Shift`, `Ctrl`/`Control`, `Alt`/`Mod1`, `Mod4`/`Win`/`Super`.
Actions: `exec`, `exec-here`, `kill`, `exit`, `workspace`, `move-to`,
`focus`, `move-tab`, `stash`, `unstash`, `layout`,
`spawn-split`, `reload`, `restart`, `overview`, `keys`, `fullscreen`.

The `fullscreen` action gives the focused window the whole output, strip
included, with no border, and raises it. Pressing it again restores the
workspace layout. One window per workspace can be fullscreen, and the
state clears by itself when that window closes.

The `overview` action opens a navigable **HyperList of every window**,
grouped by workspace:

```
WS 1
   glass: Pointer ~/src
   glass: vim main.asm
WS 7
   Firefox: Example Docs
WS 8
   glass: htop
```

Each row is one window, labelled `class: title` (from `WM_CLASS` +
`_NET_WM_NAME`) with a colour bullet matching its tab colour. Walk the
list with **↑/↓** (or `j`/`k`, with wraparound), `Home`/`End`,
`PageUp`/`PageDown`. **Enter** jumps: on a `WS N` header it switches to
that workspace; on a window row it makes that window the active tab
*and* switches to its workspace. **Esc** closes. Selection starts on the
current workspace.

Text is drawn with an embedded A8 glyph atlas via the X RENDER extension
(the same path `strip` uses), so tile needs no font server. The whole
engine is cold until the overview is first opened; nothing is captured
or polled when it's closed. Bind it with e.g. `bind Mod4+o
overview`.

The `keys` action opens a **key reference** on the same overlay: every
key combo the CHasm suite owns, in columns, one colour per section. A
section stays whole in one column when it fits. The content is the live output of
[`chasm-keys --popup`](https://github.com/isene/chasm/blob/master/chasm-keys),
which reads the three rc files on every open.

A rebound key therefore shows up the next time you look. Type to search:
rows that match light up, the rest fade. `Tab` flips between what a key
does (the default) and the command behind it. `Esc` closes. Bind it with
e.g. `bind Mod4+Shift+plus keys` (on a Norwegian layout that is Mod4+?).
Both popups leave the strip and the square row visible.

## Tests

```bash
make && test/run.sh
```

Each check is a fault that was once reported, and it fails on the build
from before its fix. They run on a scratch
[frame](https://github.com/isene/frame) that draws to plain memory (build
it beside this repo, or set `FRAME=`), so no screen is needed and a real
desktop is never touched. GitHub runs them on every push.

## Packages

**Debian/Ubuntu**: every release ships a dependency-free static amd64
`.deb` — grab it from the
[latest release](https://github.com/isene/tile/releases/latest) and:

```bash
sudo apt install ./tile_*_amd64.deb
```

**Arch**: a `PKGBUILD` is included in the repo root:

```bash
git clone https://github.com/isene/tile.git && cd tile && makepkg -si
```

The packages install the strip status bar as `tile-strip`
(`/usr/bin/strip` belongs to binutils).


## Energy

The energy badge at the top works like the label on a fridge.
[grade](https://github.com/isene/grade#grades-measured) measured tile and its status bar, strip, while nobody used the laptop. tile used under 0.1 mW, which is class A. strip used 6.2 mW with the small programs it runs, which is class C. The biggest part of that is reading the battery every 10 seconds.
The classes run from A, under 1 mW, to G, over 300 mW.

## License

[Unlicense](https://unlicense.org/) (public domain)
