# Ground Zero

A personal software engineering learning monorepo dedicated to understanding how software systems work internally through theoretical study, first-principles implementation, experimentation, and architectural reasoning.

> **Philosophy**: Build the internals instead of merely wrapping existing libraries. Computer science foundations and general algorithms are studied in a separate repository and are outside Ground Zero's scope.

## Navigation

- [MISSION.md](MISSION.md) — Motivation, learning philosophy, scope boundaries, and the 4-tier taxonomy (`Theoretical Subject`, `Internal Component`, `Independent Project`, `Complete System`).
- [CURRICULUM.md](CURRICULUM.md) — Comprehensive engineering study curriculum with stable topic IDs across Phases 1–7 and future phase outlines.
- [ROADMAP.md](ROADMAP.md) — Ordered implementation plan covering all 7 Phases and 24 Independent Projects, each specified across 17 structured dimensions.
- [CONTRIBUTING.md](CONTRIBUTING.md) — Repository conventions, lean documentation rules, Git workflow, and the monorepo-root-mounted devcontainer blueprint.
- [docs/project-kickoff.md](docs/project-kickoff.md) — Step-by-step playbook, checklists, and chat prompts for starting and completing any Independent Project.
- [AGENTS.md](AGENTS.md) — Shared AI coding agent instructions and Matt Pocock skill routing.
- [GLOSSARY.md](GLOSSARY.md) — Canonical ubiquitous language for the repository.
- [docs/adr/](docs/adr/) — Architecture Decision Records documenting load-bearing structural choices.

## Repository Principles

- **Single root Git repository**: one history across all Domains and Independent Projects.
- **Phase-numbered Domain layout**: future projects live under `<NN>-<domain>/<project>/` (for example, `01-networking/http-engine/`), created lazily only when implementation begins. See [ADR-0001](docs/adr/0001-phase-numbered-domain-layout.md).
- **Self-contained projects**: each Independent Project owns its programming language, runtime, dependencies, build tool, tests, benchmarks, and optional devcontainer. No root-level language runtime or monorepo framework is imposed.
- **Shared environment access**: project devcontainers bind-mount the monorepo root at `/workspaces/ground-zero` and set `workspaceFolder` to the project directory, preserving access to root `.git`, root documentation, and shared skills in `.agents/skills/`. See [ADR-0002](docs/adr/0002-devcontainer-monorepo-root-mount.md).
- **Tracked local specs and tickets**: design specs and tracer-bullet tickets live in `.scratch/<feature-slug>/` and are committed to Git. See [ADR-0003](docs/adr/0003-tracked-local-markdown-specs.md).

## Implementation Roadmap Overview

### Phase 1 — Networking (`01-networking/`)
- [ ] Network Toolkit
- [ ] HTTP Engine
- [ ] DNS Resolver

### Phase 2 — Concurrency (`02-concurrency/`)
- [ ] Concurrency Toolkit
- [ ] Execution Engine
- [ ] Resource Manager
- [ ] Native Thread Pool

### Phase 3 — Caching (`03-caching/`)
- [ ] Cache Engine

### Phase 4 — Backend Components (`04-backend/`)
- [ ] Application Runtime
- [ ] Resilience Toolkit
- [ ] Identity & Access Management
- [ ] Webhook Service
- [ ] Reverse Proxy
- [ ] Load Balancer

### Phase 5 — Database Engineering (`05-databases/`)
- [ ] Database Internals Lab
- [ ] Migration Engine
- [ ] ORM Engine

### Phase 6 — Storage Engine Internals (`06-storage/`)
- [ ] Storage Toolkit
- [ ] B+ Tree Storage Engine
- [ ] LSM Storage Engine
- [ ] Full-Text Index Engine

### Phase 7 — Messaging Systems (`07-messaging/`)
- [ ] Message Broker
- [ ] Event Persistence Engine
- [ ] Stream Processor

*Future phases (Observability, Distributed Systems, Scheduling, Orchestration, and Complete Backend Applications) will be designed after completing core foundations.*

## Starting an Independent Project

Follow the full step-by-step checklist, skill prompts, and worked example in [docs/project-kickoff.md](docs/project-kickoff.md). At a glance:

1. Read the project's 17-section specification in [ROADMAP.md](ROADMAP.md) and its linked `Theoretical Subject` IDs in [CURRICULUM.md](CURRICULUM.md).
2. Study the underlying theory using `research` and `teach` (and `wait-what` whenever a mechanism feels fuzzy).
3. Run `grill-with-docs` to pressure-test scope, seams, invariants, and trade-offs; update `GLOSSARY.md` and ADRs inline.
4. Generate a spec (`to-spec`) and vertical tracer-bullet tickets (`to-tickets`) under `.scratch/<project-slug>/`.
5. Create `<NN>-<domain>/<project>/` following [CONTRIBUTING.md](CONTRIBUTING.md) (minimum `README.md`, native language layout, optional devcontainer).
6. Implement slice-by-slice with `codebase-design` and `tdd`, investigate defects or regressions with `diagnosing-bugs`, and verify diffs with `code-review`.
