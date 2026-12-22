# Phase-Numbered Domain Layout with Lazy Project Creation

Ground Zero organizes Independent Projects into phase-numbered short Domain directories at the repository root (`01-networking/`, `02-concurrency/`, `03-caching/`, `04-backend/`, `05-databases/`, `06-storage/`, `07-messaging/`) containing unnumbered kebab-case project directories (for example, `01-networking/http-engine/` and `06-storage/lsm-storage-engine/`). Individual Domain and Independent Project directories are created lazily only when implementation starts, and the repository root never introduces a mandatory language runtime, build tool, or monorepo framework.

## Considered Options

- **Unnumbered flat domain directories (`networking/`, `storage/`)**: avoids coupling folder names to Phase numbers, but loses natural roadmap ordering in file explorers and terminal listings.
- **Numbering both Domain and Independent Project directories (`01-networking/01-network-toolkit/`)**: makes paths noisier and forces directory renames if project sequence within a Phase shifts.
- **Nested parent folder (`domains/<domain>/<project>/`)**: adds an extra path segment to every command, devcontainer `workspaceFolder`, and import path without clear benefit.

## Consequences

- File listings at the repository root reflect the exact Phase progression of `ROADMAP.md`, while project slugs remain clean and stable inside each Domain.
- Because directories are created lazily, the initialized repository contains zero empty placeholder folders and zero root-level build lock-in.
