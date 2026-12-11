# Preset: TV, kiosk and embedded

## Questions
1. Target: smart TV platform (Tizen, webOS, Android TV), digital signage, kiosk on a PC or small board, other embedded device.
2. Runtime: packaged web app, Electron or Chromium kiosk, native app. Minimum OS and firmware versions.
3. Input: remote control navigation, touch, keyboard, barcode scanners; focus handling rules.
4. Always-on needs: auto-start, watchdog and auto-restart, memory leak tolerance, scheduled reboots.
5. Connectivity: offline behavior, local cache, update channel, remote management and logs.
6. Provisioning: how devices are set up and replaced; device identity; fleet size.
7. Screen sizes and safe areas; content refresh model (schedules, playlists).
8. Store or certification requirements for the platform.

## Suggested decisions
- Test depth: logic unit tests, emulator or real-device smoke tests, a soak-test checklist (run for days), remote-control navigation checks.
- Checklist focus: watchdog, remote logs without personal data, update rollout and rollback, device provisioning, offline cache, security of exposed devices.

## Scaffold (verify against official docs and pin current versions at plan time)
- Tizen: Tizen Studio and CLI project templates
- webOS: the webOS CLI (`ares-*` tools) templates
- Android TV: Android Studio TV templates
- Kiosk: Electron or a Chromium kiosk flag setup on the target OS

## Example plan excerpt
- Phase 0 Foundation: app shell, build and sideload to a real device, remote logging. Done when: the app starts on the target device and logs reach the server.
- Phase 1 Core screens with remote navigation. Done when: every screen is reachable and focus never gets stuck.
- Phase 2 Offline cache, auto-restart, update channel. Done when: a 72-hour soak run passes.
- Phase 3 Fleet rollout: provisioning script, rollback rehearsal, runbook.
