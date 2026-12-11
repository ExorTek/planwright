# Preset: desktop

## Questions
1. Operating systems: Windows, macOS, Linux.
2. Approach: Electron, Tauri, .NET (WPF, WinUI, MAUI, Avalonia), Qt, Flutter desktop, native Swift/AppKit. Ask; weigh footprint, team skills, native access.
3. Single PC or shared network? Local-only data? Encryption at rest? Multi-user or multi-company on one machine?
4. Hardware access: printers, scanners, USB devices, serial ports?
5. Updates and distribution: auto-update, installer type, code signing, store or direct download, licensing or activation if sold?
6. Data safety: backup and restore for the user's machine, import and export formats, crash logs without personal data.

## Suggested decisions
- Local single-PC apps: embedded database (SQLite) is usually enough; a separate server is often unnecessary.
- Test depth: unit core logic, integration for storage and IPC, E2E smoke through the desktop test driver, manual install and upgrade checklist per phase.
- Checklist focus: backup and restore, update channel and rollback, code signing, encryption, file locations, accessibility, i18n.
- Design step: recommended.

## Scaffold (verify against official docs and pin current versions at plan time)
- Electron: an official or community electron-vite template; `npm create @quick-start/electron@latest`
- Tauri: `npm create tauri-app@latest`
- .NET: `dotnet new wpf`, `dotnet new maui`, or the Avalonia template (`dotnet new avalonia.app`)
- Flutter: `flutter create --platforms=windows,macos,linux <name>`

## Example plan excerpt
- Phase 0 Foundation: workspace layout, storage layer with migrations, CI build and installer. Done when: the installer runs on a clean machine and the app starts.
- Phase 1 Core records and calculations with reference tests. Done when: reference cases pass.
- Phase 2 Reports, export, backup and restore. Done when: a restore on a clean machine reproduces the data.
- Phase 3 Packaging, signing, auto-update, user guide.
