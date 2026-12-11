# Preset: game

## Questions
1. Genre, 2D or 3D, single or multiplayer, session length, core loop in one sentence.
2. Engine or stack: web (Three.js, Phaser, PixiJS, custom ECS), Godot, Unity, Unreal, Bevy, custom. Ask; weigh team skills, target platforms, bundle size.
3. Target platforms and distribution: browser portals, mobile stores, desktop stores, consoles? Platform SDK requirements (ads, saves, leaderboards)?
4. Input: touch, keyboard and mouse, gamepad; accessibility options.
5. Performance targets: frame rate, load size, memory, low-end devices.
6. Assets: who makes them, formats, licenses and attribution (fonts, audio, sprites, 3D models), asset pipeline.
7. Save data, progression, monetization, analytics (privacy rules).
8. Playtest plan: who tests, how often.

## Suggested decisions
- Test depth: unit tests for pure logic (state, math, ECS systems), a smoke test that the game boots, a manual playtest checklist per phase, performance checks on a low-end target. No pixel tests.
- Checklist focus: asset pipeline and licenses, bundle size budget, platform SDK compliance, save-data migration, accessibility, analytics privacy.
- Design step: ask; for games it often means a prototype or art direction board rather than screens.

## Scaffold (verify against official docs and pin current versions at plan time)
- Web: Vite with Three.js or Phaser (check the engine's own starter)
- Godot: the editor's project wizard
- Unity or Unreal: their Hub or Launcher templates
- Rust: `cargo new` then add Bevy
- Python: `uv init` then add pygame

## Example plan excerpt
- Phase 0 Foundation: project, game loop, input layer, CI build. Done when: a blank scene runs at target frame rate on the reference device.
- Phase 1 Core loop prototype. Done when: three playtesters can finish a session and the loop is fun enough to continue (the user's call).
- Phase 2 Content, audio, UI, save data. Done when: the content list in the plan is complete and saves survive an update.
- Phase 3 Polish and release: performance pass, platform SDK checks, store or portal submission.
