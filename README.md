# ClipVault

Clipboard history for macOS, in the menu bar. Press a shortcut
(⌘⇧V by default), pick an item, and it pastes into the app you were
using — similar to Windows+V.

![ClipVault](docs/screenshot.png)

## Features

- History for text, images, files, links and hex colors
- Click an item to copy and paste it; ⌘1–⌘9 for quick paste
- Search and filter by type; pin items you reuse
- Paste as plain text, copy only, and preview from the context menu
- Custom global shortcut, chosen on first launch
- Pause recording with ⌘⇧P; exclude apps by bundle ID
- Optional launch at login; no Dock icon
- Native Swift (AppKit/SwiftUI), no third-party dependencies

History is stored only on your Mac, in
`~/Library/Application Support/ClipVault/`. Items marked concealed or
transient by password managers are not recorded. The app makes no
network requests; the "Check for updates" button in Settings just opens
the Releases page in your browser.

## Install

Download `ClipVault.dmg` from the [Releases](../../releases) page, open
it, and drag ClipVault to Applications.

The app is not notarized yet, so on first launch right-click it and
choose **Open**, then **Open** again. macOS only asks once.

On first launch you can set your shortcut and enable launch at login.
Granting Accessibility permission (System Settings → Privacy &
Security → Accessibility) lets ClipVault paste directly into the
previous app; without it, clicking an item copies it and you paste
with ⌘V.

Requires macOS 13 or later. The release build is universal
(Apple Silicon and Intel).

## Shortcuts

| Action | Shortcut |
|---|---|
| Open ClipVault | ⌘⇧V (configurable) |
| Paste item 1–9 | ⌘1 … ⌘9 |
| Navigate / paste / close | ↑ ↓ / Enter / Esc |
| Delete selected item | ⌘⌫ |
| Pause or resume recording | ⌘⇧P |

## Build from source

Requires Xcode or the Command Line Tools (`xcode-select --install`).

```bash
git clone <repository-url>
cd mac-clipboard
./build.sh --install
swift test
```

`build.sh` builds a universal `ClipVault.app`; `--install` also copies
it to /Applications and launches it.

## Notes

macOS does not notify apps when the clipboard changes, so ClipVault
polls the pasteboard `changeCount` on a timer with a wide tolerance.

## License

[MIT](LICENSE)
