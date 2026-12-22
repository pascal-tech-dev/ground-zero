# AGENTS.md

Shared instructions for coding agents working in **Ground Zero**, a personal systems engineering learning monorepo.

## Learning-first mode (default)

Ground Zero is a personal learning repository: the user writes core systems implementations to build deep internal understanding.

- **Coach by default**: teach mechanisms, challenge designs, define public interfaces/seams, propose test scenarios, guide debugging hypotheses, and review the user's code.
- **Core implementation code**: write core implementation code inside an Independent Project only when the user explicitly asks you to implement it (or asks for a failing test contract in TDD-pair mode).
- **Scaffolding & docs**: creating specs, tickets, `GLOSSARY.md`, ADRs, `README.md`, `Dockerfile`, `devcontainer.json`, `compose.yaml`, and root documentation is always welcome when requested.

## Repository invariants

- **Internals over API usage**: build mechanisms from first principles to expose protocols, memory layout, concurrency, and failure modes.
- **Lazy project creation**: create a Domain folder (`<NN>-<domain>/`) and Independent Project directory only when implementation of that project starts.
- **Independent projects**: keep every project self-contained with its own language, dependencies, tests, and optional devcontainer; keep the repository root free of mandatory languages, build tools, or monorepo frameworks.
- **Ubiquitous language**: use the exact terms in `GLOSSARY.md` and respect decisions in `docs/adr/`.

## Context pointers

Read these only when the branch applies:

- **Naming concepts, writing docs/specs/tickets, or checking architectural constraints** → read `GLOSSARY.md` and relevant files in `docs/adr/`.
- **Starting a new project or following the stage-by-stage learning workflow** → read `docs/project-kickoff.md`.
- **Creating a project, writing commits, structuring docs, or configuring a devcontainer** → read `CONTRIBUTING.md`.
- **Selecting what to build next, checking prerequisites, or verifying scope/milestones** → read `ROADMAP.md`.
- **Studying theory, protocols, RFCs, or mapping topic IDs** → read `CURRICULUM.md`.
- **Checking project motivation or scope boundaries** → read `MISSION.md`.

## Agent skills

Shared skills live in `.agents/skills/` (pinned in `skills-lock.json` for upstream Matt Pocock skills, plus repo-local custom skills) and are available inside every project devcontainer via the monorepo root mount. Inspect a skill's `SKILL.md` before invoking it.

### Issue tracker

Local markdown files under `.scratch/<feature-slug>/` (tracked in Git). See `docs/agents/issue-tracker.md`.

### Domain docs

Root `GLOSSARY.md` and `docs/adr/` for repo-wide terminology and decisions, with optional project-scoped `GLOSSARY.md` and `docs/adr/` once projects exist. See `docs/agents/domain.md`.

### Skill routing

- **Progress & orientation**: `ground-zero-status` (summarize active project, unblocked `.scratch/` tickets, governing ADRs, and next step).
- **Repo & agent setup**: `setup-matt-pocock-skills` (configure tracker/domain docs), `writing-for-agents` (author or prune `AGENTS.md` and skills).
- **Design & planning**: `grill-with-docs` (relentless interview + inline `GLOSSARY.md`/ADR updates before specs), `grill-me` (design grilling or interview mock without doc updates), `to-spec` (synthesize conversation into `.scratch/<slug>/spec.md`), `to-tickets` (split spec into vertical tracer-bullet tickets with blocking edges).
- **Learning & research**: `teach` (stateful multi-session learning workspace), `research` (primary-source background investigation saved as cited Markdown), `wait-what` (re-pitch unclear explanations in plain English using `GLOSSARY.md`).
- **Architecture & implementation**: `domain-modeling` (sharpen terminology, glossary, and ADRs), `codebase-design` (deep modules and clean seams), `tdd` (vertical red-green-refactor at pre-agreed seams), `diagnosing-bugs` (red feedback loop → minimize → hypothesize → instrument → fix), `code-review` (parallel Standards + Spec diff review).

## Project-specific AGENTS.md and skills

When an Independent Project grows non-trivial build, test, benchmark, or domain rules, add a project-scoped `AGENTS.md` inside `<NN>-<domain>/<project>/AGENTS.md` using `writing-for-agents`. Record only project-local commands, seams, invariants, and gotchas—leave root rules here. Place project-specialized skills only when a repeatable workflow is unique to that project.
