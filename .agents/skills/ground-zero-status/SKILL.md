---
name: ground-zero-status
description: Report current Ground Zero progress, active Independent Project, unblocked frontier tickets from .scratch/, governing ADRs, and the single next learning/implementation step. Use when the user asks "what's next", "what tickets are left", "project status", "where did we leave off", or wants to check ADR alignment.
---

# Ground Zero Status

Read-only snapshot of repository progress, unblocked tickets, and governing ADRs. Do not edit files during this skill.

## Process

1. **Identify active Phase and Project**
   - Read the `## Progress Checklist` in `ROADMAP.md`.
   - Find the first unchecked Independent Project and check whether its `<NN>-<domain>/<project>/` directory already exists on disk.

2. **Compute the ticket frontier**
   - Scan `.scratch/*/spec.md` and `.scratch/*/issues/*.md`.
   - For each active effort (where `spec.md` is not `Status: done`, or the user named a specific feature/project), read every issue file's `Status:` and `Blocked by:` lines.
   - Classify tickets into:
     - **In progress**: `Status: in-progress` or `claimed`
     - **Ready (unblocked frontier)**: open tickets whose `Blocked by:` list is `None` or references only `done`/`resolved` tickets
     - **Blocked**: open tickets waiting on incomplete blockers
     - **Done**: `Status: done` or `resolved`
   - If no active `.scratch/<project-slug>/` exists for the next unchecked project, report that the project has not been grilled/specced yet.

3. **Gather governing ADRs & workspace state**
   - List root ADRs in `docs/adr/` (title + one-line rule) and any project-local ADRs in `<NN>-<domain>/<project>/docs/adr/` if that project exists.
   - Run `git status --short` to surface uncommitted work and flag any obvious conflict with a governing ADR.

4. **Report**
   Output one compact dashboard with four headings:
   - **Active Project**: Phase, Project Name, path (exists / not created yet), and linked `CURRICULUM.md` topic IDs.
   - **Tickets**: completed count, in-progress items, **Unblocked Next** (ordered by ticket number), and blocked items with their blockers.
   - **Governing ADRs**: concise bullet list of relevant root + project ADRs (plus any ADR conflict warning).
   - **Recommended Next Step**: one concrete next action aligned with `AGENTS.md` Learning-First mode and `docs/project-kickoff.md`.

## Completion criterion

Every open ticket in the active `.scratch/` directory is accounted for with accurate blocker resolution, every relevant ADR is checked, and the output ends with one clear next action.
