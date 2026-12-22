# Track Local Markdown Specs and Tickets in Git Under .scratch/

Ground Zero uses the local-markdown issue tracker convention under `.scratch/<feature-slug>/` and commits those files to Git rather than gitignoring them or relying on GitHub Issues. Because this is a solo personal learning monorepo without a mandatory `gh` CLI dependency, tracking specs and tickets directly in Git preserves architectural reasoning, grilling outcomes, and vertical-slice progression alongside the code across machines and devcontainers.

## Considered Options

- **GitHub Issues (`gh` CLI)**: adds external CLI/auth friction inside devcontainers and splits design history out of the Git clone.
- **Gitignoring `.scratch/`**: treats specs and tickets as disposable local notes, losing the traceability between grilling decisions, specs, and implemented projects.

## Consequences

- Every initialization effort or project feature leaves a self-contained audit trail in `.scratch/<feature-slug>/spec.md` and `.scratch/<feature-slug>/issues/<NN>-<slug>.md`.
- Local markdown tracker conventions in `docs/agents/issue-tracker.md` remain portable across host shells and isolated devcontainers with zero network dependency.
