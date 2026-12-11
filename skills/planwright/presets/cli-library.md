# Preset: CLI tool or library

## Questions
1. Kind: CLI, library or SDK, scaffolding tool, plugin, framework adapter.
2. Audience: internal or public registry (npm, PyPI, crates.io, NuGet, Maven, pkg.go.dev)?
3. Runtime targets: supported language versions, operating systems, browser and server, module formats (ESM only or dual).
4. Public API surface and stability promise: semantic versioning policy, deprecation process.
5. Dependencies: zero-dependency goal? Size budget?
6. Security-sensitive? (crypto, parsing, auth: needs vectors, fuzzing, review)
7. Docs: README, API reference, examples, docs site.
8. Release: automated changelog and publishing, provenance and signing.

## Suggested decisions
- Test depth: unit-heavy with high coverage, golden outputs for CLIs (temp-dir fixtures, avoid large snapshots), test vectors and property or fuzz tests for parsers and crypto, a compatibility matrix in CI across supported versions.
- Checklist focus: public API stability, error model, docs, license, SECURITY.md, contribution guide, release automation, supply-chain hygiene.
- Usually no design step, no gateway, no database.

## Scaffold (verify against official docs and pin current versions at plan time)
- Node: `npm init` with a bundler of choice
- Python: `uv init --lib` or `uv init --package`
- Rust: `cargo new --lib`
- Go: `go mod init <module>`
- .NET: `dotnet new classlib` or `dotnet new console`
- Java/Kotlin: `gradle init`

## Example plan excerpt
- Phase 0 Foundation: package layout, build, lint, test, CI matrix. Done when: CI green on all supported versions and a hello-world import works.
- Phase 1 Core API with tests and docs for each public function. Done when: coverage threshold met and every public symbol documented.
- Phase 2 CLI or integrations, error messages, examples.
- Phase 3 Release: changelog automation, provenance, first public version, issue and PR templates.
