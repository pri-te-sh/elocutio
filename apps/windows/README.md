# Elocutio for Windows

**Status: pre-release.** The Windows app builds from source on `main`, but there is no installer download yet, and only Notepad has been checked with the overlay. Expect rough edges.

The Windows port is tracked in [issue #18](https://github.com/pri-te-sh/elocutio/issues/18) and lands in four milestones:

| Milestone | Pull request | State |
| --- | --- | --- |
| 1. Shared desktop core and UI, Windows shell scaffold | [#19](https://github.com/pri-te-sh/elocutio/pull/19) | Merged |
| 2. UI Automation text broker and safe write-back | [#21](https://github.com/pri-te-sh/elocutio/pull/21) | Merged |
| 3. Non-activating underline and hover overlay | [#22](https://github.com/pri-te-sh/elocutio/pull/22) | Merged |
| 4. Installer polish, rich-text preservation, feedback, appearance | [#23](https://github.com/pri-te-sh/elocutio/pull/23) | In review |

## What it does today

The Windows app shares its backend (`crates/elocutio-desktop`) and its Svelte UI (`packages/desktop-ui`) with macOS. Only the platform layer is Windows-specific:

- **Text access:** UI Automation `ValuePattern`/`TextPattern` on a dedicated STA thread (`src-tauri/src/windows_broker/automation_service.rs`).
- **Write path:** span replacement through UI Automation where the control allows it, otherwise the clipboard and Ctrl+V, with read-back verification (`windows_broker/mod.rs`, `windows_broker/clipboard.rs`).
- **Password fields:** refused for both reading and writing when UI Automation reports `IsPassword` or the Win32 edit has `ES_PASSWORD`.
- **Clipboard:** the previous clipboard is snapshotted and restored, and the temporary text is marked so Windows Clipboard History and Cloud Clipboard do not keep it.
- **Overlay:** a non-activating, click-through window with underlines and a hover card, positioned from UI Automation bounds with per-monitor DPI handling.
- **Keys:** Windows Credential Manager, through `keyring`'s `windows-native` backend.
- **Data:** `%APPDATA%\elocutio\` (Roaming AppData). See [`docs/PRIVACY.md`](../../docs/PRIVACY.md).
- **Shortcuts:** Ctrl+Alt+Shift+E (rewrite selection), Ctrl+Alt+Shift+A (analyze field), Ctrl+Alt+Shift+Z (undo the last edit).
- **Bundles:** debug NSIS and MSI installers built in CI (`.github/workflows/windows-app.yml`). They are unsigned.

## Verified apps

| App | Overlay | Write path |
| --- | --- | --- |
| Notepad | Checked | Not yet recorded as verified |

Other apps (Chrome, Edge, VS Code, Slack, Word, Outlook, Teams, Discord, Obsidian, Notion) are in the curated list and are enabled by default, but they are not verified. The source of truth is `windowsOverlaySupported` and `windowsWriteLadderVerified` in [`crates/elocutio-desktop/src/app_matrix.json`](../../crates/elocutio-desktop/src/app_matrix.json). Some apps (games, remote desktops, custom-drawn editors) will never be supported.

## Build from source

Prerequisites: Windows 11 (the version it has been tested on), the [Tauri 2 prerequisites for Windows](https://tauri.app/start/prerequisites/) (Microsoft C++ Build Tools and WebView2), Rust via rustup, Node.js 22+, and pnpm 11+.

```powershell
pnpm install
pnpm --filter @elocutio/windows build
cargo test --manifest-path crates/elocutio-desktop/Cargo.toml
cargo test --manifest-path apps/windows/src-tauri/Cargo.toml
cd apps/windows
pnpm tauri dev                                 # run in development mode
pnpm exec tauri build --debug --bundles nsis,msi   # build debug installers
```

## Not done yet

- A signed installer and a download link.
- Code signing, SmartScreen reputation, and an updater.
- A security review of `windows_broker/` (see [`docs/SECURITY-REVIEW.md`](../../docs/SECURITY-REVIEW.md) §10).
- The browser extension, which is not built on any platform yet.
- Verification in apps other than Notepad.
