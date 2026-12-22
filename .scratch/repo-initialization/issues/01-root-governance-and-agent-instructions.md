# 01: Root Governance, Agent Instructions, and Devcontainer Blueprint

**What to build:** Establish the repository's shared AI agent instructions, contributor and devcontainer conventions, and language-agnostic root `.gitignore`, so both humans and coding agents have a crisp operating manual from the first commit.

**Blocked by:** None (can start immediately)

**Status:** done

- [x] `AGENTS.md` is authored following `writing-for-agents` (lean context load, sharp context pointers to `GLOSSARY.md`, `docs/adr/`, `docs/agents/issue-tracker.md`, `docs/agents/domain.md`, `CONTRIBUTING.md`, `CURRICULUM.md`, `ROADMAP.md`, installed skill workflow map, and guidance for project-specific `AGENTS.md` files).
- [x] `CONTRIBUTING.md` documents lazy project creation, lean per-project documentation minimum (`README.md` only; all other docs opt-in), native language conventions, Conventional Commits, ADR/glossary discipline, testing/benchmarking expectations, and a concrete devcontainer blueprint mounting the monorepo root at `/workspaces/ground-zero` with project-scoped `workspaceFolder`.
- [x] `.gitignore` ignores OS and editor junk without locking the root to any language and keeps `.scratch/` tracked per ADR-0003.
