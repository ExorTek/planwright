# Preset: mobile

## Questions
1. Platforms: iOS, Android, or both. Tablet support?
2. Approach: native (Swift/SwiftUI, Kotlin/Compose), React Native (Expo or bare), Flutter, Kotlin Multiplatform, or PWA/web wrapper. Ask; weigh team skills and needed native features.
3. Offline-first? Sync and conflict rules? Local storage and encryption?
4. Device features: camera, location, NFC, Bluetooth, background tasks, push notifications, biometrics.
5. Backend and auth: own API, BaaS, social login?
6. Distribution: store accounts, review rules, TestFlight and internal testing, device and OS minimums, in-app purchases?

## Suggested decisions
- Test depth: unit tests for logic, UI-flow tests for critical journeys (Maestro or native UI tests), manual device checklist per phase.
- Checklist focus: offline sync, push, deep links, crash reporting, app signing, store policies, accessibility, i18n, privacy labels.
- Design step: recommended; define platform conventions up front.

## Scaffold (verify against official docs and pin current versions at plan time)
- Expo: `npx create-expo-app@latest`
- Flutter: `flutter create <name>`
- Kotlin Multiplatform: the official project wizard
- Native: Android Studio and Xcode project templates

## Example plan excerpt
- Phase 0 Foundation: project, CI build for both platforms, signing set up. Done when: a debug build installs on a real device and CI builds pass.
- Phase 1 Core flow with local data. Done when: the main journey works offline and its UI-flow test passes.
- Phase 2 Sync and notifications. Done when: conflict cases from the plan pass.
- Phase 3 Beta: internal testing track, crash reporting, store listing assets.
