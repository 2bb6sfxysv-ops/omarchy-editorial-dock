# Editorial Dock

A drop-in replacement for Omarchy's built-in `omarchy.dock` service (`clonedFrom: "omarchy.dock"`), pairing a matte smoked-glass dock shelf and subtle running-app indicator dots with a rounded 5-column App Grid overlay.

![Editorial Dock & App Grid preview](./preview.png)

## Features

- **Smoked-glass dock shelf**: `16px` rounded pill (`0.78` alpha in `glassy` mode with `1px` live theme hairline border) that works cleanly with Hyprland's `dock-glassy` blur.
- **Running-app indicator dots**: subtle `6×3px` horizontal and `3×8px` vertical accent-colored pill dots centered beside/beneath running apps.
- **Rounded 5-column App Grid**: `16px` translucent tray card with layered drop shadow, `Style.easeOut` scale+opacity open animation honoring `Style.reduceMotion`, rounded pill search bar with vector magnifying glass and `×` clear button, full-tile rounded selection highlight with hairline accent border, and `12px` rounded right-click menus.
- **Live themed icon-set support**: watches `~/.local/state/omarchy/current/{icons.name,theme.name,icons.revision}` and indexes active themed icons with cache-busted `?rev=` URLs so switched icon sets (e.g. Papercraft) update live across the dock and App Grid.
- **Clone-safe host fallback**: upstream `shell.qml` passes a restricted `pluginShellApi` (without `shellConfig`, `defaultsConfig`, or `appLibrary`) to third-party `service` clones. `Dock.qml` cleanly falls back to watching `~/.config/omarchy/shell.json` and `/usr/share/omarchy/config/omarchy/shell.json` via `FileView`, and wraps Quickshell's `DesktopEntries` (filtering `hidden` entries and normalizing `.desktop` IDs) + `Quickshell.iconPath` for full pinned-app and App Grid parity.
- **Full stock parity**: keeps auto-hide/visibility modes (`always`, `first-app`, `hidden`, `off`), drag-reorder, drag-from-grid-to-dock pinning, right-click pin/unpin/quit/uninstall confirmation, `omarchy dock` CLI commands, and `omarchy-dock` IPC.
- **Live themed**: zero hardcoded hex colors — binds solely to `Commons.Color.*`, `Style.*`, and `Util.alpha(...)`.

## Warm Editorial Suite

Part of a matching suite of drop-in Omarchy shell plugins:

- [Command Palette](https://github.com/2bb6sfxysv-ops/omarchy-command-palette) — replaces `omarchy.menu`
- [Editorial Image Picker](https://github.com/2bb6sfxysv-ops/omarchy-editorial-image-picker) — replaces `omarchy.image-picker`
- [Editorial Floating Bar](https://github.com/2bb6sfxysv-ops/omarchy-editorial-bar) — replaces `omarchy.bar`
- **Editorial Dock** (this repo) — replaces `omarchy.dock`

## Installation

```bash
omarchy plugin add https://github.com/2bb6sfxysv-ops/omarchy-editorial-dock.git --enable
omarchy restart shell
```

## Removal

```bash
omarchy plugin remove io.github.2bb6sfxysv-ops.editorial-dock
omarchy plugin enable omarchy.dock
omarchy restart shell
```

## External Dependencies & Security Notes

- Uses standard Omarchy / desktop commands already shipped with Omarchy (`omarchy-dock`, `omarchy-launch-tui`, `omarchy-remove-launcher-entry`, `omarchy-hyprland-workspace-layout-current`, `omarchy-hyprland-workspace-layout-toggle`, `omarchy-hyprland-workspace-layout-default`, `uwsm-app`, `gtk-launch`).
- Reads `~/.config/omarchy/shell.json` and `/usr/share/omarchy/config/omarchy/shell.json` read-only via `FileView` strictly for the dock configuration fallback; writes go through `omarchy-dock`.
- No `sudo` or `pkexec`, no network calls, and does not overwrite user configuration files directly.

## Known Limitation

- In the `localAppLibrary` fallback used for third-party dock clones, app version labels under focused grid tiles are blank and click-focus uses default Omarchy behavior.

## License & Credits

MIT License — see [LICENSE](./LICENSE). Based on Omarchy's built-in `omarchy.dock` plugin by David Heinemeier Hansson and the Omarchy contributors.
