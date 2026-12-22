# Ground Zero

Shared domain language for the Ground Zero engineering learning monorepo. Every root document, specification, ticket, and project doc uses these terms with their exact meanings below.

## Learning & Structural Taxonomy

**Theoretical Subject**:
A conceptual topic, protocol, or internal mechanism studied in `CURRICULUM.md` with no standalone codebase of its own.
_Avoid_: Mini-project, toy app, reading note

**Internal Component**:
A cohesive subsystem or module implemented inside an **Independent Project** rather than given its own directory or runtime.
_Avoid_: Standalone service, micro-project, sub-repo

**Independent Project**:
A self-contained implementation directory inside a **Domain** with its own language, dependencies, tests, benchmarks, and optional devcontainer, created only when implementation starts.
_Avoid_: Package, workspace member, module (for the whole directory)

**Complete System**:
An end-to-end production-style application integrating multiple **Independent Projects** across **Domains**, reserved for future phases beyond Phase 7.
_Avoid_: Toy system, capstone demo

## Roadmap Organization

**Phase**:
An ordered curriculum and implementation stage in `ROADMAP.md` grouping one **Domain**'s **Independent Projects** around a shared progression of prerequisites.
_Avoid_: Track, sprint, epoch

**Domain**:
A top-level engineering discipline (such as Networking, Concurrency, or Storage Engine Internals) that owns a phase-numbered root directory containing its **Independent Projects**.
_Avoid_: Category, folder, topic

**Milestone**:
A verifiable vertical slice within an **Independent Project** that demonstrates concrete runtime behavior, tests, or benchmarks before advancing further.
_Avoid_: Task list, phase, horizontal layer

**Specification**:
A tracker artifact under `.scratch/<feature-slug>/spec.md` synthesized from an architectural grilling session that captures scope, user stories, decisions, and verification seams.
_Avoid_: RFC, design doc (use `DESIGN.md` for permanent project architecture docs)

**Ticket**:
A single tracer-bullet work item under `.scratch/<feature-slug>/issues/<NN>-<slug>.md` with explicit blocking edges and acceptance criteria.
_Avoid_: Todo, subtask, backlog item
