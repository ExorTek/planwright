# Architecture patterns

Propose one style per project with a one-line reason; the user approves. Record it in the decisions table and an ADR. Default lean: the simplest style that fits; a modular monolith beats microservices until there is a real reason.

## Core rule (all server styles)
`domain/` and `application/` are framework-free: no web framework, ORM or driver imports. Frameworks live in `infrastructure/` (DB, queues, external APIs) and `interfaces/` (HTTP routes, CLI, consumers). Dependencies point inward. This keeps logic testable without I/O and lets the framework be swapped.

## System styles
| Style | Choose when | Avoid when | Notes |
|---|---|---|---|
| Monolith (layered) | Small app, one team, short timeline | Several bounded areas growing apart | Fastest start |
| Modular monolith | Default for real products: several business areas, one deploy | Teams need independent deploys or scaling | Modules talk through public interfaces or in-process events; one DB, schema or collection ownership per module |
| Microservices | Independent scaling or deploy is proven necessary, several teams | Solo or small team, unclear boundaries | Needs service discovery, tracing, per-service DB, contract tests, gateway |
| Event-driven | Async workflows, integrations, audit trails, fan-out | Simple CRUD | Outbox pattern, idempotent consumers, retries and dead-letter queues; a lightweight queue for small, a broker such as RabbitMQ or Kafka for larger |
| Serverless / BaaS | Spiky low traffic, quick MVP, BaaS backend | Long-running jobs, heavy local logic, vendor lock-in concerns | Watch cold starts and costs |
| Local-first | Desktop or kiosk, sensitive data, offline | Multi-user real-time collaboration without sync design | SQLite, encrypted at rest, backup and restore, optional sync later |

## Code-level patterns (pick only what the project needs)
- **Hexagonal / clean (ports and adapters):** the core rule above, made explicit with ports (interfaces) and adapters. Good for anything long-lived.
- **CQRS:** separate read models from writes when reads are heavy or shaped differently. Not by default.
- **Event sourcing:** only when a full history is the product (ledgers, audit-critical). Costly; needs an ADR.
- **Repository and unit of work:** around DB access in `infrastructure/`.
- **BFF (backend for frontend):** when web and mobile need very different payloads.
- **Plugin architecture:** for CLIs, libraries and frameworks that support encapsulated plugins.
- **Monorepo package layout (libraries):** one package per concern, an umbrella package, the module formats and release tooling of the ecosystem.

## Frontend structure
- Feature-based folders over type-based (`features/<name>/` with components, hooks, api).
- State: local first; server state through a data-fetching library; global store only with a reason.
- For desktop shells such as Electron: main, preload and renderer split; renderer never touches Node APIs directly; IPC through a typed or validated channel list.

## Example skeleton (modular monolith; adapt names to the stack's conventions)
```
apps/api/src/
  modules/<module>/
    domain/          entities, value objects, rules (no framework)
    application/     use cases, ports (no framework)
    infrastructure/  repositories, external clients
    interfaces/      http routes, consumers
  shared/            config, logging, errors
packages/            shared libraries (if any)
```

## Questions to ask
1. Which style, given team size, deploy needs and timeline? (propose one)
2. Module boundaries: list the business areas and who owns which data.
3. Sync or async between modules? Any workflow that needs events or a queue?
4. Is the core rule (framework-free domain and application) applied fully, or relaxed for a small tool?
5. Any pattern beyond the default (CQRS, event sourcing, BFF)? Each needs a reason.
