# Contributing & Conventions

This document defines how work is organized, documented, containerized, tested, and committed in Ground Zero. For the step-by-step workflow and chat prompts used when starting a new Independent Project, see [docs/project-kickoff.md](docs/project-kickoff.md).

## 1. Directory & Project Creation Rules

- **Lazy creation**: Never create empty Domain folders (`<NN>-<domain>/`) or Independent Project folders ahead of time. Create a directory only when implementation of that project begins. See [ADR-0001](docs/adr/0001-phase-numbered-domain-layout.md).
- **Exact paths**: Match the `Repository location` defined in [ROADMAP.md](ROADMAP.md):
  - `01-networking/<project>/`
  - `02-concurrency/<project>/`
  - `03-caching/<project>/`
  - `04-backend/<project>/`
  - `05-databases/<project>/`
  - `06-storage/<project>/`
  - `07-messaging/<project>/`
- **No root build lock-in**: Do not add a root `package.json`, `Cargo.toml`, `go.mod`, `Makefile`, or monorepo orchestrator (Nx, Turborepo, Bazel, etc.). Each Independent Project owns its own dependency manifest and build tooling.
- **Native language conventions**: Inside each project directory, follow idiomatic conventions of the selected programming language (for example, `cmd/` + `internal/` for Go, `src/` + `benches/` + `tests/` for Rust, `include/` + `src/` + `tests/` + `CMakeLists.txt` or `Makefile` for C).

## 2. Per-Project Documentation Conventions

Keep documentation proportional to project complexity. Do not create empty placeholder files for simple projects.

- **Required minimum**: Every Independent Project must have a `README.md` explaining what it builds, how to run tests/benchmarks, and key findings.
- **Opt-in files** (add only when they carry genuine value):
  - `THEORY.md` — Deep protocol/internals notes, invariants, state diagrams, and primary-source citations.
  - `DESIGN.md` — Module seams, data formats, memory/disk layouts, concurrency model, and trade-offs.
  - `REQUIREMENTS.md` — Detailed functional/non-functional contracts refined from [ROADMAP.md](ROADMAP.md).
  - `INTERVIEW.md` — Worked answers, whiteboarding notes, and trade-off discussions for senior-level questions.
  - `AGENTS.md` — Project-specific agent instructions (authored with `writing-for-agents`; record only project-local details).
  - `docs/adr/` — Project-scoped ADRs using sequential numbering (`0001-slug.md`) when a decision is hard to reverse, surprising without context, and involves real trade-offs.
  - `.devcontainer/`, `Dockerfile`, `compose.yaml` — Isolated development and test dependencies when local host tooling is insufficient or external services (such as PostgreSQL for `Database Internals Lab`) are required.

## 3. Devcontainer Reference Blueprint

Every project devcontainer must mount the **monorepo root** at `/workspaces/ground-zero` while setting `workspaceFolder` to the **individual project directory**. See [ADR-0002](docs/adr/0002-devcontainer-monorepo-root-mount.md).

This guarantees every container automatically has:
- Full root Git metadata (`.git/`) for commits, diffs, and history.
- Root documentation (`GLOSSARY.md`, `ROADMAP.md`, `CURRICULUM.md`, `AGENTS.md`, `docs/adr/`).
- Shared agent skills in `.agents/skills/`.
- Completely isolated project runtime, compiler, and package dependencies.

### Reference `.devcontainer/devcontainer.json`

```json
{
  "name": "Ground Zero — <Project Name>",
  "build": {
    "dockerfile": "../Dockerfile",
    "context": ".."
  },
  "workspaceMount": "source=${localWorkspaceFolder}/../..,target=/workspaces/ground-zero,type=bind,consistency=cached",
  "workspaceFolder": "/workspaces/ground-zero/<NN>-<domain>/<project>",
  "remoteEnv": {
    "GROUND_ZERO_ROOT": "/workspaces/ground-zero"
  },
  "customizations": {
    "vscode": {
      "settings": {
        "git.openRepositoryInParentFolders": "always"
      }
    }
  }
}
```

### Multi-Service Variant (`compose.yaml`)

When a project needs external dependencies (for example, PostgreSQL in `05-databases/database-internals-lab/`), reference `../compose.yaml` from `.devcontainer/devcontainer.json` with `"service": "dev"` and mount `../..:/workspaces/ground-zero:cached` on the `dev` service while setting `working_dir: /workspaces/ground-zero/<NN>-<domain>/<project>`. Keep external service images minimal and pinned by major/minor version.

## 4. Architecture Decisions & Glossary Hygiene

- **Glossary (`GLOSSARY.md`)**: Keep definitions tight (1–2 sentences), opinionated (include `_Avoid_` terms), and free of implementation details. Update inline during `grill-with-docs` or `domain-modeling`.
- **ADRs (`docs/adr/`)**: Record an ADR only when all three hold: (1) hard to reverse, (2) surprising without context, and (3) a genuine trade-off with rejected alternatives. Use `0001-slug.md` sequential numbering. Repo-wide ADRs go in root `docs/adr/`; project-specific ADRs go in `<NN>-<domain>/<project>/docs/adr/`.

## 5. Testing, Benchmarking & Failure Verification

- **Behavior at seams (`tdd`)**: Test through public interfaces/seams rather than internal implementation details. Agree on test seams before writing tests.
- **Deterministic failure tests**: Every project must verify its listed failure scenarios from [ROADMAP.md](ROADMAP.md) using reproducible harnesses (fault injection, simulated packet drops, torn writes, timeouts, race detectors, sanitizers).
- **Reproducible benchmarks**: Record benchmark commands, hardware/runtime notes, and measured latency percentiles (p50/p95/p99), throughput, and allocations in the project's `README.md` or `benchmarks/`.

## 6. Git & Commit Conventions

Use **Conventional Commits** scoped to the relevant document, skill, or project slug:

```text
<type>(<scope>): <imperative summary>
```

- **Types**: `feat`, `fix`, `refactor`, `perf`, `test`, `bench`, `docs`, `chore`, `build`
- **Scopes**: `root`, `roadmap`, `curriculum`, `skills`, `adr`, or the project kebab-case slug (for example, `http-engine`, `lsm-storage-engine`).
- **Examples**:
  - `docs(root): initialize repository governance and roadmap`
  - `feat(http-engine): implement HTTP/1.1 chunked transfer decoder`
  - `perf(bplus-tree-storage-engine): reduce page latch contention during splits`
  - `fix(dns-resolver): handle CNAME compression pointer loops`
- **Specs & tickets**: Commit `.scratch/<feature-slug>/spec.md` and `.scratch/<feature-slug>/issues/*.md` alongside the work they govern (per [ADR-0003](docs/adr/0003-tracked-local-markdown-specs.md)).
