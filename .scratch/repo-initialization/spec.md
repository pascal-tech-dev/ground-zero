# Specification: Ground Zero Repository Initialization

**Status:** done

## Problem Statement

An engineer building a long-term personal systems engineering learning monorepo needs a clean, durable repository foundation before implementing the first Independent Project. Without shared governance, ubiquitous language, a structured study curriculum, an ordered implementation roadmap, reproducible devcontainer conventions, and configured AI agent skills, future sessions drift into inconsistent terminology, premature scaffolding, shallow API tutorials instead of internals study, and duplicated environment configuration.

## Solution

Initialize the Ground Zero root repository with shared documentation, repo-local Matt Pocock agent skills, architectural decision records, ubiquitous language definitions, and a complete 7-Phase implementation roadmap and curriculum — without creating premature Independent Project directories or introducing any root-level language runtime or monorepo framework.

## User Stories

1. As the repository owner, I want a single root Git repository with no mandatory root-level programming language, build system, or monorepo framework, so that each Independent Project stays completely self-contained.
2. As the repository owner, I want all 15 selected Matt Pocock skills installed inside the repository under `.agents/skills/` and pinned via `skills-lock.json`, so that every future project devcontainer inherits shared agent skills automatically.
3. As the repository owner, I want local-markdown tracker conventions documented in `docs/agents/issue-tracker.md` and tracked in Git under `.scratch/`, so that specs and tickets remain portable across machines and devcontainers without requiring external issue tracker CLIs.
4. As the repository owner, I want a canonical `GLOSSARY.md` distinguishing Theoretical Subject, Internal Component, Independent Project, Complete System, Phase, Domain, Milestone, Specification, and Ticket, so that all docs and agent sessions share exact vocabulary.
5. As the repository owner, I want hard-to-reverse architectural choices recorded as concise ADRs in `docs/adr/`, so that future sessions understand why phase-numbered Domain directories, root-mounted devcontainers, and Git-tracked `.scratch/` artifacts were chosen.
6. As the repository owner, I want a lean, pointer-driven `AGENTS.md` authored with `writing-for-agents`, so that AI agents follow repository conventions and invoke the right skills without wasting context window budget.
7. As the repository owner, I want a clear `MISSION.md` articulating the "internals over API usage" learning philosophy and explicitly excluding computer science foundations and algorithms (studied in a separate repo), so that scope stays focused.
8. As the repository owner, I want a comprehensive `CURRICULUM.md` with stable topic IDs across Phases 1–7 plus structured outlines for future phases, so that theoretical study connects directly to practical implementation projects.
9. As the repository owner, I want a complete `ROADMAP.md` preserving all 7 Phases and all 24 exact Independent Project names, with every single project defining all 17 required planning sections and cross-referencing `CURRICULUM.md` topic IDs.
10. As the repository owner, I want a practical `CONTRIBUTING.md` establishing lean per-project documentation minimums (`README.md` only, with optional docs opt-in by complexity), Conventional Commits, native language conventions, and a concrete monorepo-root-mounted devcontainer reference blueprint.
11. As the repository owner, I want a welcoming, scannable `README.md` that serves as the navigation hub to all root documents, Phase progress overview, and bootstrap workflow for starting an Independent Project.
12. As the repository owner, I want zero empty Independent Project directories created during initialization, so that directories only appear when real implementation begins.

## Implementation Decisions

- **Repository layout (ADR-0001)**: Organize future Independent Projects into phase-numbered short Domain folders at root (`01-networking/`, `02-concurrency/`, `03-caching/`, `04-backend/`, `05-databases/`, `06-storage/`, `07-messaging/`) with unnumbered kebab-case project slugs. Create no Domain or Independent Project directories during initialization.
- **Devcontainer & shared skills (ADR-0002)**: Keep `.agents/skills/` as the single canonical repo-local skills directory. Document a reference devcontainer blueprint in `CONTRIBUTING.md` that bind-mounts the monorepo root to `/workspaces/ground-zero` and sets `workspaceFolder` to `/workspaces/ground-zero/<NN>-<domain>/<project>`, preserving root `.git`, root docs, and `.agents/skills/`.
- **Tracker & Git hygiene (ADR-0003)**: Track `.scratch/<feature-slug>/` in Git as the local-markdown issue tracker configured by `setup-matt-pocock-skills`. Keep `.gitignore` minimal and language-agnostic at root (OS/editor artifacts only).
- **Language strategy in `ROADMAP.md`**: Recommend a systems-focused polyglot baseline — Go for Networking, Concurrency orchestration, Caching, Backend Components, Messaging, and Database lab/migration tooling; C or Rust for Native Thread Pool and Phase 6 Storage Engine Internals where manual memory/page layout and OS primitives are the core lesson; TypeScript or Go for ORM Engine — while reminding readers that each Independent Project remains free to choose its own language.
- **Documentation discipline**: Author `AGENTS.md` following `writing-for-agents` (sharp context pointers, progressive disclosure, positive phrasing, zero no-op filler). Require only `README.md` as the per-project minimum in `CONTRIBUTING.md`, treating `THEORY.md`, `DESIGN.md`, `REQUIREMENTS.md`, `INTERVIEW.md`, `AGENTS.md`, ADRs, and container configs as opt-in based on project complexity. Use Conventional Commits.
- **Curriculum & Roadmap coupling**: Assign stable topic IDs in `CURRICULUM.md` (`NET-*`, `CON-*`, `CAC-*`, `BKD-*`, `DB-*`, `STO-*`, `MSG-*`) and cite those exact IDs in Section 16 ("Related curriculum topics") of every project in `ROADMAP.md`.

## Testing Decisions

Because repository initialization produces documentation, configuration, and agent skill scaffolding rather than compiled runtime code, verification runs at four observable seams:

1. **Filesystem structure seam**: Assert all 15 Matt Pocock skills exist under `.agents/skills/` with valid `SKILL.md` files, all 6 required root documents plus `GLOSSARY.md`, `docs/agents/*`, `docs/adr/*`, `.gitignore`, and `.scratch/repo-initialization/` exist, and zero premature Domain/Independent Project directories or root build manifests exist.
2. **Roadmap completeness seam**: Programmatically audit `ROADMAP.md` to confirm exact Phase order (1–7), exact match for all 24 specified Independent Project names, and presence of all 17 numbered/named sections under every single project.
3. **Cross-reference integrity seam**: Programmatically verify that every `CURRICULUM.md` topic ID referenced in `ROADMAP.md` exists in `CURRICULUM.md`, and every relative markdown file link across root docs (`README.md`, `AGENTS.md`, `MISSION.md`, `CONTRIBUTING.md`, `CURRICULUM.md`, `ROADMAP.md`) resolves to an existing file or heading.
4. **Glossary consistency seam**: Review root documents to verify they follow `GLOSSARY.md` terms and respect ADRs 0001–0003.

## Out of Scope

- Creating any Phase 1–7 Domain directories (`01-networking/`, etc.) or scaffolding any Independent Project source code, tests, or active `.devcontainer/` folders.
- Designing detailed project specs for Future Phases (Observability, Distributed Systems, Scheduling, Orchestration, Complete Backend Applications) beyond high-level curriculum outlines and roadmap notes.
- Computer science foundations and general algorithms (studied in a separate repository).
- Installing or configuring GitHub Issues (`gh` CLI) or CI pipelines.

## Further Notes

- Future Independent Projects will follow the full skill loop established here: `teach`/`research` for study, `grill-with-docs` for design, `to-spec` + `to-tickets` for slicing, `domain-modeling`/`codebase-design`/`tdd` for building, `diagnosing-bugs` for debugging, and `code-review` before committing.
