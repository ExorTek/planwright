# Preset: browser extension

## Questions
1. Browsers: Chrome and Chromium family, Firefox, Safari. Manifest version supported by each store today (verify).
2. What it does on pages: content scripts, popup, side panel, background or service worker work, new-tab or options pages.
3. Permissions: the minimum set and a one-line justification for each; host permissions; optional permissions.
4. Data: what is read from pages, what is stored, anything sent to a server; privacy policy needed?
5. Framework and build: a cross-browser extension framework or plain manifest plus bundler.
6. Store review and distribution: accounts, review times, update path.

## Suggested decisions
- Test depth: unit tests for logic, an automated browser run with the extension loaded for key flows, manual check in each target browser.
- Checklist focus: least-privilege permissions, content security policy, service-worker lifecycle limits, storage and sync, privacy policy, update and rollback, store policy compliance.

## Scaffold (verify against official docs and pin current versions at plan time)
- Cross-browser framework: for example WXT (`npx wxt@latest init`); verify it is still maintained
- Plain: a manifest file, a bundler, and the browser's extension docs

## Example plan excerpt
- Phase 0 Foundation: manifest, build for each browser, CI packaging. Done when: the extension loads unpacked in each target browser.
- Phase 1 Core feature on the target pages. Done when: the automated flow passes and permissions are minimal.
- Phase 2 Options, storage, error handling.
- Phase 3 Store submission: listing, privacy policy, review fixes.
