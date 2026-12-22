# Project Kickoff Playbook (Learning-First)

A practical, scene-by-scene guide for starting and completing any **Independent Project** from [ROADMAP.md](../ROADMAP.md) while ensuring **you** build the core engineering skill instead of letting the agent write everything for you.

---

## How You Work With the Agent (3 Modes)

Per [AGENTS.md](../AGENTS.md), **Mode 1 is the default** across Ground Zero:

1. **Coach Mode (Default — You Write the Code)**
   - The agent teaches theory, grills your design, defines interfaces/seams, lists test scenarios, guides debugging hypotheses, and reviews your diffs — without writing your core implementation code.
2. **TDD Pair Mode (Opt-In per Ticket)**
   - Ask the agent to write only the **failing test contract** at an agreed seam; you write the implementation to make it go green.
3. **Setup & Scaffolding Mode (Always Allowed)**
   - Let the agent handle repetitive setup: `.scratch/` specs/tickets, `Dockerfile`, `.devcontainer/`, `compose.yaml`, `README.md` templates, and ADRs — keeping your brainpower on the systems internals.

### Checking Status Anytime (`ground-zero-status`)

Whenever you return to the repo after a break, just ask in chat:
> *"Run `ground-zero-status` — where did we leave off, what tickets are unblocked, and which ADRs apply?"*

The agent will read `ROADMAP.md`, `.scratch/*/issues/`, `docs/adr/`, and `git status` and give you a compact status dashboard with one recommended next step.

---

## One-Time Pre-Flight (Before Your First Project)

If you haven't committed the initialized repository yet:

```bash
git add .
git commit -m "docs(root): initialize ground-zero repository"
git push -u origin main
```

---

## Step-by-Step Walkthrough (Starting Any New Project)

### Scene 1 — Pick the Project & Study Theory (No Folders, No Code Yet)

**What you do:**
1. Open the project in [ROADMAP.md](../ROADMAP.md) and check its **Prerequisites** (Section 4) and **Related curriculum topics** (Section 16).
2. Read those topic entries in [CURRICULUM.md](../CURRICULUM.md).

**What you type in chat:**
> *"I'm starting `<Project Name>`. Don't create files or write code yet. Use `teach` (or `research`) to walk me through `<TOPIC-IDs>` from `CURRICULUM.md` so I understand the exact internals and failure modes first."*

If anything feels unclear at any point:
> *"`/wait-what` — explain `<concept>` again in plain English."*

**Done when:** You can explain the underlying protocol, OS interface, data layout, and core failure modes in your own words.

---

### Scene 2 — Propose Your Design & Get Grilled (`grill-with-docs`)

**What you do:** Think through your rough design (language, environment/devcontainer, wire/disk format, key modules) and let the agent challenge your assumptions.

**What you type in chat:**
> *"Let's run `grill-with-docs` for `<Project Name>` based on `ROADMAP.md`. Here's my initial idea: `<language, rough architecture, devcontainer plan>`. Challenge my trade-offs, edge cases, and module seams, and update `GLOSSARY.md` / ADRs inline."*

**What happens:**
- The agent asks structured rounds of design questions until no ambiguities remain.
- New ubiquitous terms go into [GLOSSARY.md](../GLOSSARY.md); hard-to-reverse trade-offs go into ADRs (`docs/adr/`).

**Done when:** Every major architectural question is settled and you agree on the module seams.

---

### Scene 3 — Turn Decisions into Spec & Small Tickets (`to-spec` → `to-tickets`)

**What you do:** Freeze the agreed design into a local spec and small vertical slices under `.scratch/<project-slug>/` (tracked in Git per [ADR-0003](adr/0003-tracked-local-markdown-specs.md)).

**What you type in chat:**
> *"Run `to-spec` to write `.scratch/<project-slug>/spec.md`, then run `to-tickets` to break it into small vertical tickets under `.scratch/<project-slug>/issues/` aligned with the `ROADMAP.md` milestones."*

**What happens:**
- You get `.scratch/<project-slug>/spec.md` and numbered files (`01-*.md`, `02-*.md`, ...) with explicit `Blocked by:` edges and acceptance criteria.
- You now have a crystal-clear ordered queue of small, verifiable slices.

---

### Scene 4 — Create the Project Directory & Dev Environment (Setup Only)

**What you do:** Only now create `<NN>-<domain>/<project>/` (lazy creation per [ADR-0001](adr/0001-phase-numbered-domain-layout.md)).

**What you type in chat (if you want the agent to scaffold setup files):**
> *"Create the empty project skeleton at `<NN>-<domain>/<project>/` with `README.md`, native manifest (`go.mod` / `Cargo.toml` / etc.), local `.gitignore`, and a `.devcontainer/` following `CONTRIBUTING.md`. Do NOT write any implementation code."*

**What happens:**
- The project directory exists with isolated tooling and (if using a devcontainer) mounts `/workspaces/ground-zero` so root `.git`, docs, and `.agents/skills/` stay accessible inside the container ([ADR-0002](adr/0002-devcontainer-monorepo-root-mount.md)).

---

### Scene 5 — Build One Ticket at a Time (Your Learning Loop)

Pick the first unblocked ticket (e.g., `01-*.md`) and repeat this tight loop:

1. **Agree on the interface & tests (Coach or TDD Pair)**
   > *"I'm starting Ticket `01`. Don't write the implementation — help me design a deep module interface (`codebase-design`) and list the exact test cases and edge cases I need to pass."*
   *(Or in TDD Pair mode: "Write only the failing test contract at the agreed seam; I'll implement it.")*

2. **You write the implementation and tests**
   - Work through the red → green cycle yourself.
   - Include deterministic tests for the **Failure scenarios** (Section 14 of [ROADMAP.md](../ROADMAP.md)), race detector (`-race`), or sanitizers (ASan/TSan).

3. **If you get stuck on a bug or perf issue (`diagnosing-bugs`)**
   > *"My test is failing on `<symptom>`. Don't hand me the fix — guide me through `diagnosing-bugs` to build a tight repro and test hypotheses."*

4. **Review your code like a staff engineer (`code-review`)**
   > *"Run `code-review` on my changes against `main` using `.scratch/<project-slug>/spec.md`."*

5. **Benchmark & Commit**
   - Run the relevant **Benchmarking scenarios** (Section 13) and record results in the project's `README.md`.
   - Commit with Conventional Commits (e.g., `feat(<project-slug>): ...`) and mark the ticket `Status: done`.

---

### Scene 6 — Close Out & Mock Interview

Once all tickets for the project are `done`:

1. Verify every item in Section 15 (**Completion criteria**) of [ROADMAP.md](../ROADMAP.md).
2. Run a senior-level mock interview on your own code using Section 17 (**Senior-level interview questions**):
   > *"Use `grill-me` to run a senior-level architecture and internals interview on my `<Project Name>` implementation, covering the questions in `ROADMAP.md`."*
3. Check off `- [x] <Project Name>` in [README.md](../README.md) and [ROADMAP.md](../ROADMAP.md), mark `.scratch/<project-slug>/spec.md` as `done`, and commit.

---

## Concrete First-Project Example: `1.1 Network Toolkit`

1. **Study**: Chat → *"Walk me through `NET-01` and `NET-02` from `CURRICULUM.md` using `teach`. No code yet."*
2. **Grill**: Chat → *"Run `grill-with-docs` for `Network Toolkit`. I want to use Go and a Linux devcontainer so I can experiment with `epoll` directly."*
3. **Spec & Tickets**: Chat → *"Run `to-spec` and `to-tickets` for `network-toolkit`."* → produces `01-tcp-framing-codec.md`, `02-tcp-server-deadlines-drain.md`, `03-udp-reliable-transport.md`, `04-epoll-reactor-benchmarks.md`.
4. **Scaffold**: Chat → *"Scaffold `01-networking/network-toolkit/` with `README.md`, `go.mod`, and a Linux Go `.devcontainer/` per `CONTRIBUTING.md`. No source code yet."*
5. **Build Ticket `01`**: Chat → *"For Ticket `01`, help me design the framing seam and test cases; I'll write the codec myself."* → you code it → run `code-review` → commit → move to Ticket `02`.
6. **Check status anytime**: Chat → *"Run `ground-zero-status` — what's next?"*
