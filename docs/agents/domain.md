# Domain Docs

How the engineering skills should consume this repo's domain documentation when exploring the codebase.

## Before exploring, read these

- **`GLOSSARY.md`** at the repo root (and any project-scoped `GLOSSARY.md` when working inside an individual project).
- **`docs/adr/`** at the repo root for repository-wide decisions, plus any project-scoped `docs/adr/` inside the active project directory.

If any of these files don't exist, **proceed silently**. Don't flag their absence; don't suggest creating them upfront. The `/domain-modeling` skill (reached via `/grill-with-docs`) creates them lazily when terms or decisions actually get resolved.

## File structure

Repository root holds shared Ground Zero vocabulary and repo-wide ADRs:

```
/
├── GLOSSARY.md
├── docs/
│   └── adr/
│       └── 0001-phase-numbered-domain-layout.md
└── <NN>-<domain>/<project>/     ← created only when implementation begins
    └── docs/adr/                ← optional project-specific decisions
```

## Use the glossary's vocabulary

When your output names a domain concept (in an issue title, a design doc, a spec, a hypothesis, or a test name), use the term as defined in `GLOSSARY.md`. Don't drift to synonyms the glossary explicitly avoids.

If the concept you need isn't in the glossary yet, that's a signal: either you're inventing language the project doesn't use (reconsider) or there's a real gap (note it for `/domain-modeling`).

## Flag ADR conflicts

If your output contradicts an existing ADR, surface it explicitly rather than silently overriding:

> _Contradicts ADR-0001 (slug), but worth reopening because…_
