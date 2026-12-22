# Devcontainers Mount the Monorepo Root with Project-Scoped Working Directories

Each Independent Project defines its own optional `.devcontainer/devcontainer.json` that bind-mounts the Ground Zero monorepo root to `/workspaces/ground-zero` while setting `workspaceFolder` to the individual project directory. This preserves full access to root Git metadata, root documentation (`GLOSSARY.md`, `ROADMAP.md`, `CURRICULUM.md`, `AGENTS.md`), and shared skills in `.agents/skills/` without duplicating them per container or introducing a root-level build toolchain.

## Considered Options

- **Mounting only the project directory**: breaks root `.git` operations and hides shared root docs and `.agents/skills/` inside the container.
- **A single root monorepo devcontainer**: forces every language runtime and dependency into one heavy container, violating per-project independence.
- **Symlinking `.cursor/skills/` to `.agents/skills/`**: unnecessary because Cursor discovers `.agents/skills/` natively as the universal skills path.

## Consequences

- Every project container can run `git` commands against the root repository and invoke shared Matt Pocock skills from `.agents/skills/` out of the box.
- Docker build contexts and dependency manifests remain strictly scoped to the project directory so runtimes stay lean and isolated.
