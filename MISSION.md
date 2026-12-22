# Mission

## Why Ground Zero Exists

Modern software engineering makes it easy to ship systems by composing frameworks, SDKs, managed databases, proxies, and message brokers without ever seeing what happens below the public API. That abstraction accelerates product delivery, but it hides the invariants, failure modes, memory layouts, kernel boundaries, and performance trade-offs that govern real production incidents and architectural decisions.

**Ground Zero** exists to invert that default. Every study session and codebase here is built from first principles to answer *how* foundational infrastructure works internally—down to sockets, syscalls, threads, page layouts, write-ahead logs, query plans, and wire protocols.

## Learning Philosophy

1. **Internals over API usage**: Never treat a production technology as a black box. Understand the mechanism by studying primary sources (RFCs, kernel docs, papers, real source code) and building a clean, inspectable implementation yourself.
2. **Theory paired with code**: Theoretical study without implementation produces fragile mental models; implementation without theory produces accidental design. Every Independent Project connects directly to Theoretical Subjects in [CURRICULUM.md](CURRICULUM.md).
3. **Failure-first engineering**: A system is only understood when you can predict how it behaves under partial writes, packet loss, slow consumers, lock contention, clock skew, crash recovery, and resource exhaustion.
4. **Measured performance**: Intuition about latency, throughput, allocations, and tail latency is routinely wrong. Benchmarks, profiling, and reproducible stress tests are first-class deliverables.
5. **Cohesive design over proliferation**: Group tightly related mechanisms into deep, cohesive Independent Projects rather than scattering trivial micro-demos across dozens of folders.

## Scope Boundary

- **In scope**: Systems and backend engineering internals across Networking, Concurrency, Caching, Backend Components, Database Engineering, Storage Engine Internals, Messaging Systems, and (in later phases) Observability, Distributed Systems, Scheduling, Orchestration, and Complete Systems.
- **Out of scope**: General computer science foundations, discrete mathematics, competitive programming, and classic algorithm/data-structure drills. Those are studied in a separate repository. Data structures appear in Ground Zero only when specialized for systems constraints (such as disk-paged B+ Trees, LSM compaction tiers, concurrent skiplists, or inverted postings lists).

## Four-Tier Taxonomy

Ground Zero maintains strict boundaries among four structural levels defined in [GLOSSARY.md](GLOSSARY.md):

1. **Theoretical Subject**: A conceptual topic, protocol, or internal mechanism studied in [CURRICULUM.md](CURRICULUM.md) (for example, TCP congestion control, MVCC snapshot isolation, or page cache writeback). It has no standalone codebase of its own.
2. **Internal Component**: A cohesive subsystem or module built *inside* an Independent Project (for example, a chunked transfer parser inside `HTTP Engine`, a write-ahead log inside `B+ Tree Storage Engine`, or a circuit breaker inside `Resilience Toolkit`). It is never split into an unnecessary standalone project directory.
3. **Independent Project**: A self-contained directory inside a phase-numbered Domain (for example, `01-networking/http-engine/` or `06-storage/lsm-storage-engine/`) with its own language, dependencies, tests, benchmarks, and optional devcontainer. It solves one cohesive infrastructure problem end-to-end.
4. **Complete System**: A production-style end-to-end application integrating multiple Independent Projects across Domains (for example, combining storage, caching, messaging, IAM, and observability into one cohesive service architecture). Complete Systems belong to future phases after core infrastructure mastery is established.

## Definition of Mastery

A project in Ground Zero is complete not when the happy path compiles, but when:

- Its internal invariants hold under fault injection, concurrency stress, and crash recovery.
- Its performance characteristics are measured, explained, and compared against real production systems.
- Its trade-offs can be defended cleanly in a senior/staff-level architecture review or systems interview.
