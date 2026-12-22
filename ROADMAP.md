# Implementation Roadmap

This roadmap defines the ordered **Phases** and **Independent Projects** of Ground Zero. Each project groups closely related capabilities as **Internal Components** rather than splitting trivial features into separate directories, and links directly to its **Theoretical Subjects** in [CURRICULUM.md](CURRICULUM.md).

> **Taxonomy reminder** (see [GLOSSARY.md](GLOSSARY.md) & [MISSION.md](MISSION.md)):
> - **Theoretical Subject**: Conceptual study in [CURRICULUM.md](CURRICULUM.md) (no standalone codebase).
> - **Internal Component**: Cohesive module built *inside* an Independent Project.
> - **Independent Project**: Self-contained directory created under `<NN>-<domain>/<project>/` only when implementation begins (see [ADR-0001](docs/adr/0001-phase-numbered-domain-layout.md)).
> - **Complete System**: End-to-end multi-domain application reserved for future phases beyond Phase 7.
>
> **Language policy**: Recommended languages reflect a systems-focused polyglot baseline (Go for network/concurrency/backend/messaging services; C or Rust where OS threads, memory ordering, and page-level disk layout are the lesson; TypeScript or Go for database ergonomics). Any project remains free to choose a different language when implementation begins.

## Progress Checklist

### Phase 1 — Networking
- [ ] [Network Toolkit](#11-network-toolkit)
- [ ] [HTTP Engine](#12-http-engine)
- [ ] [DNS Resolver](#13-dns-resolver)

### Phase 2 — Concurrency
- [ ] [Concurrency Toolkit](#21-concurrency-toolkit)
- [ ] [Execution Engine](#22-execution-engine)
- [ ] [Resource Manager](#23-resource-manager)
- [ ] [Native Thread Pool](#24-native-thread-pool)

### Phase 3 — Caching
- [ ] [Cache Engine](#31-cache-engine)

### Phase 4 — Backend Components
- [ ] [Application Runtime](#41-application-runtime)
- [ ] [Resilience Toolkit](#42-resilience-toolkit)
- [ ] [Identity & Access Management](#43-identity--access-management)
- [ ] [Webhook Service](#44-webhook-service)
- [ ] [Reverse Proxy](#45-reverse-proxy)
- [ ] [Load Balancer](#46-load-balancer)

### Phase 5 — Database Engineering
- [ ] [Database Internals Lab](#51-database-internals-lab)
- [ ] [Migration Engine](#52-migration-engine)
- [ ] [ORM Engine](#53-orm-engine)

### Phase 6 — Storage Engine Internals
- [ ] [Storage Toolkit](#61-storage-toolkit)
- [ ] [B+ Tree Storage Engine](#62-b-tree-storage-engine)
- [ ] [LSM Storage Engine](#63-lsm-storage-engine)
- [ ] [Full-Text Index Engine](#64-full-text-index-engine)

### Phase 7 — Messaging Systems
- [ ] [Message Broker](#71-message-broker)
- [ ] [Event Persistence Engine](#72-event-persistence-engine)
- [ ] [Stream Processor](#73-stream-processor)

---

## Phase 1 — Networking

### 1.1 Network Toolkit

#### 1. Project description
A foundational TCP/UDP networking toolkit built directly over OS sockets and length-prefixed/delimiter-framed binary streams, providing reusable transport primitives, custom wire framing, deadline enforcement, connection lifecycle management, and non-blocking event loop experimentation.

#### 2. Learning objectives
- Understand how TCP byte streams differ from application message boundaries and how framing eliminates partial-read bugs.
- Observe kernel socket buffers, `TIME_WAIT`, backpressure, half-closed connections, and non-blocking readiness (`epoll`/`kqueue`) firsthand.
- Implement deterministic connect/read/write deadlines, keepalive heartbeats, and graceful socket drain.

#### 3. Repository location
`01-networking/network-toolkit/`

#### 4. Prerequisites
- Familiarity with Unix file descriptors and basic systems programming.
- Study `NET-01` through `NET-04` in [CURRICULUM.md](CURRICULUM.md).

#### 5. Recommended programming language
**Go** (primary; clean syscall/netpoller visibility via `net` + `golang.org/x/sys/unix`) or **Rust** (`mio`/raw sockets).

#### 6. Difficulty level
Intermediate

#### 7. Internal components
- **TCP Stream Framing Codec**: Length-prefixed and delimiter-based incremental reader/writer handling short reads and partial writes.
- **UDP Datagram Transport**: Bounded datagram sender/receiver with sequence numbering, timeout retransmission, and MTU guardrails.
- **Event Loop Reactor Lab**: Minimal `epoll`/`kqueue` non-blocking multi-connection echo/mux server contrasting edge- vs. level-triggered readiness.
- **Connection Lifecycle & Keepalive Manager**: Idle timeout sweeper, heartbeat probes, half-close (`CloseWrite`), and graceful drain controller.
- **Network Fault Proxy Helper**: In-process fault injector simulating latency, jitter, packet drop, chunked 1-byte writes, and abrupt `RST`.

#### 8. Functional requirements
- Frame, transmit, and decode arbitrary binary payloads up to configurable max frame size over TCP without message corruption.
- Support bidirectional concurrent reads and writes over a single TCP connection with independent read/write deadlines.
- Implement a reliable request/reply helper over UDP with configurable retry budget and duplicate suppression.
- Provide a non-blocking `epoll`/`kqueue` server handling thousands of concurrent idle and active connections.

#### 9. Non-functional requirements
- Zero unbounded buffer growth: enforce hard max frame and per-connection read buffer limits.
- Zero goroutine/file-descriptor leaks after connection close or abrupt client disconnect.
- Predictable p99 latency under 1,000+ concurrent connections on loopback.

#### 10. Implementation milestones
1. Incremental length-prefixed framing codec proven against 1-byte-at-a-time chunked reads.
2. Concurrent TCP server/client with deadlines, keepalives, half-close, and clean shutdown.
3. UDP datagram framing with timeout/retry and duplicate detection.
4. Direct `epoll`/`kqueue` reactor server benchmarked against runtime-managed sockets.

#### 11. Related production technologies
- Netty, Tokio, Go `netpoller`, libuv, gRPC HTTP/2 framing layer.

#### 12. Testing strategy
- Unit tests for framing decoder across adversarial chunk splits (1-byte, mid-header, coalesced frames, oversized frames).
- Integration tests using the in-process fault injector for partial writes, abrupt `RST`, half-close, and idle disconnects.
- Race detector (`-race`) and FD leak assertions (`/proc/self/fd` or `lsof`) on every test suite run.

#### 13. Benchmarking scenarios
- Throughput (MB/s and frames/sec) across 64 B, 4 KiB, and 64 KiB payloads.
- Latency distribution (p50/p95/p99) at 100, 1,000, and 5,000 concurrent connections.
- Memory allocations per frame comparing pooled vs. unpooled read/write buffers.

#### 14. Failure scenarios
- Peer sends header declaring 100 MiB payload then stalls (slowloris / memory exhaustion attack).
- Peer sends `FIN` mid-frame or drops TCP connection with `RST` without closing cleanly.
- Kernel receive buffer fills due to slow consumer while sender keeps pushing (backpressure deadlock).
- UDP datagram exceeds path MTU or arrives duplicated/reordered.

#### 15. Completion criteria
- Framing codec passes fuzz tests and adversarial 1-byte split tests with zero panics or leaks.
- `epoll`/`kqueue` reactor handles 2,000+ simultaneous sockets with documented benchmark comparison.
- All four failure scenarios have automated deterministic regression tests.

#### 16. Related curriculum topics
- `NET-01`, `NET-02`, `NET-03`, `NET-04`

#### 17. Senior-level interview questions
- Why does TCP not preserve application message boundaries, and how do `read()` short counts manifest under load?
- What is the difference between `TIME_WAIT` and `CLOSE_WAIT`, and which one signals an application bug?
- When does edge-triggered `epoll` lose wakeups, and how do you prevent starvation on busy sockets?
- Why can enabling Nagle's algorithm together with TCP delayed ACK add 40–200 ms latency to small RPCs?

---

### 1.2 HTTP Engine

#### 1. Project description
An HTTP/1.1 server and client engine built directly on top of raw TCP sockets (without using `net/http` for parsing or transport), with optional TLS 1.3 and an exploratory HTTP/2 binary framing layer to understand HTTP semantics on the wire.

#### 2. Learning objectives
- Master HTTP/1.1 wire parsing, persistent keep-alive connections, chunked transfer encoding, and streaming bodies.
- Understand HTTP request smuggling (`CL.TE`/`TE.CL`) by implementing strict RFC 9112 parser validation.
- Contrast HTTP/1.1 head-of-line blocking with HTTP/2 stream multiplexing and flow control.

#### 3. Repository location
`01-networking/http-engine/`

#### 4. Prerequisites
- [Network Toolkit](#11-network-toolkit).
- Study `NET-05`, `NET-06`, `NET-07` in [CURRICULUM.md](CURRICULUM.md).

#### 5. Recommended programming language
**Go** (raw `net.Conn` / `crypto/tls` without `net/http`) or **Rust**.

#### 6. Difficulty level
Intermediate to Advanced

#### 7. Internal components
- **HTTP/1.1 Wire Parser & Serializer**: Incremental request/response line, header, `Content-Length`, and `Transfer-Encoding: chunked` + trailer parser/writer.
- **Connection Pool & Keep-Alive Manager**: Client-side idle persistent connection pool keyed by `(scheme, host, port)` with max idle/per-host limits.
- **Router & Handler Pipeline**: Radix-tree path router with streaming request/response body interfaces.
- **TLS & ALPN Wrapper**: TLS 1.3 listener/dialer with ALPN negotiation (`http/1.1`, `h2`).
- **HTTP/2 Framing Extension (Milestone 4)**: Binary frame codec (`SETTINGS`, `HEADERS`, `DATA`, `WINDOW_UPDATE`, `RST_STREAM`, `GOAWAY`) and stream state machine.

#### 8. Functional requirements
- Parse and serve compliant HTTP/1.1 requests with persistent connections, `Expect: 100-continue`, chunked request/response streaming, and trailers.
- Reject ambiguous or malformed requests (conflicting `Content-Length` + `Transfer-Encoding`, duplicate `Content-Length`, invalid header bytes).
- Provide an HTTP/1.1 client with connection pooling, redirect limits, and per-phase timeouts (dial, header, body).
- Implement an HTTP/2 multiplexed frame loop supporting concurrent streams over a single TCP/TLS connection.

#### 9. Non-functional requirements
- Bounded header size, header count, and request-line limits to prevent memory exhaustion.
- Streaming body processing with constant memory footprint for multi-hundred-megabyte transfers.
- Zero connection leaks under client aborts, malformed requests, and keep-alive timeout eviction.

#### 10. Implementation milestones
1. Strict HTTP/1.1 request/response parser and serializer tested against raw wire fixtures and `curl`.
2. Keep-alive server with streaming `Content-Length` and chunked transfer encoding, plus slow-header timeout defense.
3. HTTP/1.1 client with persistent connection pooling and interoperable tests against standard HTTP servers.
4. TLS 1.3 + ALPN support and minimal HTTP/2 binary framing + stream multiplexing prototype.

#### 11. Related production technologies
- NGINX, Hyper (Rust), Go `net/http`, Envoy HTTP connection manager, llhttp (Node.js).

#### 12. Testing strategy
- RFC 9112 compliance test suite using raw byte fixtures (chunked boundaries, obs-fold rejection, smuggling vectors).
- Interoperability tests running real `curl` and standard-library clients against the engine (and vice versa).
- Fuzz testing the wire parser on arbitrary byte streams to guarantee zero panics and bounded allocations.

#### 13. Benchmarking scenarios
- Requests/sec and p99 latency comparing `Connection: close` vs. keep-alive reuse under `wrk`/`hey`.
- Streaming throughput and heap profile on 100 MiB chunked upload/download.
- HTTP/1.1 multi-connection vs. HTTP/2 single-connection multiplexed concurrency under artificial RTT latency.

#### 14. Failure scenarios
- Request smuggling attempts (`Content-Length` + `Transfer-Encoding: chunked`, duplicate mismatched `Content-Length`).
- Slowloris client dripping 1 header byte per second to exhaust worker/socket capacity.
- Client closes connection mid-response stream or mid-chunked upload.
- Stale keep-alive connection in client pool receives `EOF` immediately after write (idempotent vs. non-idempotent retry safety).

#### 15. Completion criteria
- Interoperates cleanly with `curl --http1.1` across GET/POST/chunked/keep-alive/TLS.
- Fuzz suite runs cleanly for millions of inputs with zero crashes and rejects all smuggling test vectors.
- Benchmarks quantify keep-alive reuse gain and streaming constant-memory behavior.

#### 16. Related curriculum topics
- `NET-01`, `NET-02`, `NET-05`, `NET-06`, `NET-07`

#### 17. Senior-level interview questions
- How do `CL.TE` and `TE.CL` HTTP request smuggling attacks work, and how should an RFC 9112 parser prevent them?
- Why is HTTP/1.1 pipelining largely disabled in practice, and how does HTTP/2 multiplexing still suffer from TCP head-of-line blocking?
- When a pooled keep-alive connection returns `EOF` on the first read, when is it safe for an HTTP client to automatically retry?
- How do HTTP/2 connection-level and stream-level flow control windows interact to prevent one slow stream from stalling others?

---

### 1.3 DNS Resolver

#### 1. Project description
A standalone iterative/recursive DNS resolver built directly over UDP and TCP sockets, implementing RFC 1035 binary wire encoding/decoding, label compression, root-to-authoritative delegation traversal, TTL-aware positive/negative caching, and UDP-to-TCP truncation fallback.

#### 2. Learning objectives
- Understand the exact binary wire layout of DNS messages, including pointer-based name compression and loop hazards.
- Trace real internet resolution from root servers through TLD referrals and glue records to authoritative answers.
- Design TTL-compliant positive and negative caches with singleflight query coalescing.

#### 3. Repository location
`01-networking/dns-resolver/`

#### 4. Prerequisites
- [Network Toolkit](#11-network-toolkit).
- Study `NET-03`, `NET-08` in [CURRICULUM.md](CURRICULUM.md).

#### 5. Recommended programming language
**Go** or **Rust** (byte-level binary parsing and concurrent UDP/TCP socket management).

#### 6. Difficulty level
Intermediate

#### 7. Internal components
- **DNS Wire Codec**: Binary encoder/decoder for headers, questions, resource records (`A`, `AAAA`, `CNAME`, `NS`, `MX`, `TXT`, `SOA`, `PTR`), EDNS(0) OPT records, and cycle-safe label pointer decompression.
- **Iterative Resolution Engine**: Root hints bootstrap, referral follower, glue record extraction, glue-less NS sub-resolution, and CNAME chain resolution with hop caps.
- **Transport Manager**: UDP client with per-attempt timeout/retry, random TXID + source-port validation, and automatic TCP fallback on `TC=1` truncation.
- **TTL & Negative Cache**: Thread-safe cache respecting minimum/maximum TTL bounds, `NXDOMAIN`/`NODATA` SOA negative caching, and in-flight query deduplication.
- **Local Stub Server**: UDP/TCP DNS listener answering `dig @127.0.0.1 -p <port>` queries.

#### 8. Functional requirements
- Parse and serialize RFC 1035 DNS packets including compressed domain names and EDNS(0) payloads.
- Resolve real domains iteratively from root hints without forwarding to `8.8.8.8` or `1.1.1.1`.
- Handle `CNAME` chains, glue-less `NS` delegations, `NXDOMAIN`, `SERVFAIL`, and `TC=1` TCP fallback.
- Cache positive and negative responses with accurate remaining TTL decrement on cached hits.

#### 9. Non-functional requirements
- Enforce hard limits on compression pointer jumps, CNAME chain depth, and sub-query fanout (preventing resolution amplification).
- Validate response TXID, question tuple, and bailiwick rules to defend against cache poisoning.
- Coalesce concurrent identical cache-miss queries so only one upstream resolution runs.

#### 10. Implementation milestones
1. Wire codec tested against captured real DNS packets (`A`, `AAAA`, `CNAME`, `NS`, `TXT`, `SOA`) + fuzzing.
2. Iterative CLI resolver resolving domains directly from root hints with full trace output.
3. TCP fallback on `TC=1`, EDNS(0) support, and glue-less nameserver resolution.
4. Local caching recursive server tested interactively with `dig`.

#### 11. Related production technologies
- Unbound, CoreDNS, BIND, systemd-resolved, Cloudflare 1.1.1.1 resolver.

#### 12. Testing strategy
- Deterministic unit tests using mock authoritative/TLD/root servers over loopback UDP/TCP sockets.
- Adversarial wire packet tests (compression pointer self-loop, out-of-bounds offset, truncated RDATA, mismatched TXID).
- End-to-end validation against real domains via `dig` with trace inspection.

#### 13. Benchmarking scenarios
- Queries/sec and p99 latency on hot-cache hits via `dnsperf`-style load generator.
- Upstream query reduction under 1,000 concurrent cache-miss requests for the same domain (singleflight verification).
- Wire codec decode/encode allocations per packet.

#### 14. Failure scenarios
- Malicious packet with cyclic DNS compression pointers (`0xC0 0x0C` pointing to itself).
- Unreachable or timing-out authoritative nameserver in an NS set (failover to next NS).
- Out-of-bailiwick forged additional records attempting cache poisoning.
- Circular `CNAME` loop (`a.example -> b.example -> a.example`) or excessive referral depth.

#### 15. Completion criteria
- Successfully resolves live domains (including CNAME chains, glue-less delegations, and large TXT records requiring TCP fallback) from root hints.
- Passes all adversarial compression/bailiwick/loop tests and fuzzing without panics.
- Answers `dig` queries with accurate decrementing TTLs and negative caching.

#### 16. Related curriculum topics
- `NET-01`, `NET-03`, `NET-08`

#### 17. Senior-level interview questions
- How does DNS name compression work on the wire, and what attack vectors must a decoder guard against?
- What is a glue record, when is it mandatory, and how do bailiwick checks stop cache poisoning?
- Why does DNS normally use UDP, when does it switch to TCP, and how does EDNS(0) change payload limits?
- How does RFC 2308 negative caching work, and what breaks if a resolver caches `NXDOMAIN` indefinitely?

---

## Phase 2 — Concurrency

### 2.1 Concurrency Toolkit

#### 1. Project description
A cohesive library of core concurrency and coordination primitives—structured concurrency groups, bounded channels/ring buffers, cancellation trees, weighted semaphores, singleflight coalescers, and barrier/latch utilities—designed to expose synchronization semantics and race-free composition.

#### 2. Learning objectives
- Implement core synchronization and coordination abstractions from lower-level primitives instead of treating them as magic.
- Master structured concurrency, deterministic cancellation propagation, and leak-free lifecycle guarantees.
- Diagnose data races, deadlocks, lock contention, and starvation using race detectors and stress tests.

#### 3. Repository location
`02-concurrency/concurrency-toolkit/`

#### 4. Prerequisites
- Study `CON-01`, `CON-03`, `CON-05`, `CON-06` in [CURRICULUM.md](CURRICULUM.md).

#### 5. Recommended programming language
**Go** (primary; built-in `-race` detector, goroutines, `sync/atomic`, `context` comparisons) or **Rust**.

#### 6. Difficulty level
Intermediate

#### 7. Internal components
- **Bounded Ring Queue**: Blocking and non-blocking MPMC ring buffer with backpressure and graceful close semantics.
- **Weighted Semaphore**: FIFO-fair weighted permit acquisition supporting context cancellation without starvation of large waiters.
- **Structured Task Group**: Scoped parent-child task runner with fail-fast cancellation, concurrency cap, and guaranteed join before return.
- **Singleflight Coalescer**: Keyed deduplication group with cancellation-safe waiter detachment and panic propagation.
- **Phased Barrier & Countdown Latch**: Reusable barrier and one-shot latch primitives for coordinating concurrent stages.

#### 8. Functional requirements
- Support context/deadline cancellation on every blocking acquire, enqueue, dequeue, or join operation.
- Prevent large-weight starvation in the weighted semaphore via strict FIFO waiter queueing.
- Guarantee zero leaked background workers when a structured task group exits via success, error, panic, or parent cancellation.
- Support detaching a single canceled waiter from singleflight without aborting other live waiters unless all waiters cancel.

#### 9. Non-functional requirements
- Clean `-race` runs under heavy contention (100+ concurrent actors across randomized timings).
- Zero lock-order inversions across composed primitives.
- Low allocation overhead on uncontended fast paths.

#### 10. Implementation milestones
1. Bounded ring queue and weighted FIFO semaphore with cancellation tests.
2. Structured task group with fail-fast error handling, panic recovery, and concurrency cap.
3. Cancellation-aware singleflight coalescer and reusable barrier.
4. Contention benchmarks and deliberate deadlock/race regression suite.

#### 11. Related production technologies
- Go `golang.org/x/sync` (`errgroup`, `semaphore`, `singleflight`), Java `java.util.concurrent`, Rust `tokio::sync`.

#### 12. Testing strategy
- Deterministic state-transition unit tests for every primitive (empty/full boundaries, exact permit counts, cancellation before/during wait).
- High-contention stress tests run under `-race` with randomized sleeps and cancellations.
- Goroutine leak detector (`goleak` or runtime count assertions) enforced in every test.

#### 13. Benchmarking scenarios
- Weighted semaphore acquire/release throughput at 1, 8, and 64 contending workers.
- Bounded ring queue throughput vs. language built-in channels across varying buffer sizes.
- Singleflight hot-key coalescing latency under 500 concurrent callers.

#### 14. Failure scenarios
- A task inside a structured group panics while sibling tasks are blocked on I/O.
- Waiter acquires weight-8 permit while continuous stream of weight-1 requests arrives (starvation test).
- First caller in singleflight cancels its context while 10 other callers still await the result.
- Producer attempts to send on a closed bounded queue while consumers are draining remaining items.

#### 15. Completion criteria
- All 5 internal components pass stress tests under `-race` with zero goroutine leaks.
- FIFO fairness of weighted semaphore is proven by deterministic test.
- Benchmarks document fast-path vs. contended scaling behavior.

#### 16. Related curriculum topics
- `CON-01`, `CON-03`, `CON-05`, `CON-06`

#### 17. Senior-level interview questions
- Why can a naive weighted semaphore starve large permit requests, and how does FIFO queueing fix it?
- What problem does structured concurrency solve that fire-and-forget goroutines/threads cannot?
- In a singleflight implementation, what happens if the original caller cancels its context—should the in-flight call abort?
- How do you guarantee that closing a concurrent queue never drops already-enqueued items or wakes up lost waiters?

---

### 2.2 Execution Engine

#### 1. Project description
A programmable concurrent task execution and scheduling engine supporting bounded worker pools, priority/DAG task execution, work-stealing dispatch, backpressure rejection policies, and graceful drain.

#### 2. Learning objectives
- Understand how centralized queues bottleneck under high task rates and why work-stealing improves cache locality and throughput.
- Implement explicit admission control, queue bounds, priority scheduling, and DAG dependency resolution.
- Measure how queueing discipline (FIFO vs. LIFO vs. priority) shapes p99 tail latency under overload.

#### 3. Repository location
`02-concurrency/execution-engine/`

#### 4. Prerequisites
- [Concurrency Toolkit](#21-concurrency-toolkit).
- Study `CON-06`, `CON-07`, `CON-08` in [CURRICULUM.md](CURRICULUM.md).

#### 5. Recommended programming language
**Go** or **Rust** (strong scheduling abstractions and clean benchmark harnesses).

#### 6. Difficulty level
Intermediate to Advanced

#### 7. Internal components
- **Bounded Scheduler & Rejection Policies**: Configurable admission controller (`Block`, `FailFast`, `CallerRuns`, `DropOldest`).
- **Work-Stealing Dispatcher**: Per-worker local deques with randomized stealing and global overflow queue to reduce contention.
- **DAG & Priority Task Graph Runner**: Dependency-ordered task execution with cycle detection and priority tiers.
- **Graceful Shutdown & Drain Controller**: Two-phase shutdown rejecting new submissions while draining accepted tasks within a deadline.
- **Queue Telemetry Collector**: Tracks queue depth, wait time, execution time, steal count, and rejection rate.

#### 8. Functional requirements
- Submit sync/async tasks returning futures/promises with cancellation support before and during execution.
- Execute directed acyclic task graphs respecting topological dependencies and concurrency limits.
- Enforce hard queue capacity with selectable overload rejection policies.
- Drain in-flight work cleanly on shutdown and force-cancel remaining tasks once the drain timeout expires.

#### 9. Non-functional requirements
- Sub-microsecond local submission overhead on uncontended worker paths.
- Stable memory footprint under sustained overload (no unbounded queue growth).
- Fair progress across priority tiers (preventing low-priority starvation via aging).

#### 10. Implementation milestones
1. Bounded fixed-worker executor with futures, rejection policies, and graceful drain.
2. Work-stealing per-worker deque scheduler benchmarked against a single global queue.
3. Priority queue with aging and DAG workflow runner with cycle detection.
4. Load-shedding and tail-latency experiment harness comparing FIFO vs. LIFO queue order.

#### 11. Related production technologies
- Java `ForkJoinPool` / `ThreadPoolExecutor`, Tokio multi-threaded runtime, Go GMP scheduler, Rayon.

#### 12. Testing strategy
- Deterministic unit tests for DAG cycles, priority ordering/aging, rejection policies, and shutdown timeout behavior.
- Concurrent fuzz/stress tests verifying every submitted task either executes once, is cleanly rejected, or is canceled—never silently lost.
- Race detector runs across work-stealing handoffs.

#### 13. Benchmarking scenarios
- Centralized global queue vs. work-stealing deques at 1M fine-grained tasks across 2, 4, 8, and 16 workers.
- p50/p95/p99 wait-time latency under 120% sustained overload comparing FIFO vs. LIFO + timeout shedding.
- DAG fan-out/fan-in scheduling overhead on 10,000-node graphs.

#### 14. Failure scenarios
- Task panics mid-execution (worker must survive and propagate failure to caller future).
- Cyclic DAG submitted by caller (must fail fast at validation, never deadlock).
- Sustained 3x arrival rate exceeding worker capacity (queue must shed cleanly without OOM).
- Task ignores cancellation during graceful shutdown (drain deadline must enforce bounded exit).

#### 15. Completion criteria
- Work-stealing scheduler demonstrates measurable throughput scaling over centralized queue on fine-grained workloads.
- Zero lost tasks, zero leaked workers, and clean `-race` verification under stress.
- Written benchmark analysis contrasting FIFO vs. LIFO tail latency under overload.

#### 16. Related curriculum topics
- `CON-05`, `CON-06`, `CON-07`, `CON-08`

#### 17. Senior-level interview questions
- Why does a LIFO queue often produce lower tail latency than FIFO during temporary overload?
- How does a work-stealing deque minimize contention between the owner thread and thief threads?
- How do you apply Little's Law ($L = \lambda W$) to size a worker pool and queue bound?
- Why is `CallerRuns` a useful backpressure mechanism, and when can it accidentally freeze an event loop?

---

### 2.3 Resource Manager

#### 1. Project description
A generic, high-concurrency resource and connection pool manager supporting bounded resource leases, idle/max-lifetime eviction, background health validation, dynamic concurrency limits (AIMD), and leak detection.

#### 2. Learning objectives
- Understand every subtle edge case of production connection pools (stale leases, broken resources, wait-queue fairness, thundering reconnects).
- Implement lease-based ownership with automatic leak detection and safe disposal.
- Build adaptive concurrency limiting based on observed latency and error feedback.

#### 3. Repository location
`02-concurrency/resource-manager/`

#### 4. Prerequisites
- [Concurrency Toolkit](#21-concurrency-toolkit).
- Study `CON-05`, `CON-06`, `CON-08` in [CURRICULUM.md](CURRICULUM.md).

#### 5. Recommended programming language
**Go** or **Rust**.

#### 6. Difficulty level
Intermediate

#### 7. Internal components
- **Bounded Lease Pool**: Generic pool (`Acquire(ctx)` → `Lease[T]` with `Release()`/`Discard()`) supporting min/max capacity and FIFO/LIFO reuse.
- **Lifecycle & Health Validator**: Max lifetime jitter, idle timeout reaper, and on-borrow/background health checks.
- **Leak Detector**: Tracks checkout stack traces and lease age, alerting or reclaiming leaked resources past threshold.
- **Adaptive Concurrency Limiter**: Dynamic in-flight limit controller (AIMD / Vegas-style RTT-based window) feeding admission control.
- **Pool Metrics Snapshot**: Real-time counts of active, idle, waiting, created, discarded, timed-out, and leaked leases.

#### 8. Functional requirements
- Enforce hard maximum resource count even under concurrent creation bursts (no creation races exceeding `MaxOpen`).
- Respect caller context deadlines while waiting for a resource; immediately return canceled waiters without leaking permits.
- Automatically discard unhealthy or max-lifetime-expired resources without handing broken connections to callers.
- Detect and report unreturned leases with acquisition metadata.

#### 9. Non-functional requirements
- Never hold the pool mutex while invoking slow factory `Create()`, `HealthCheck()`, or `Close()` callbacks.
- Prevent synchronized reconnect storms by applying jitter to `MaxLifetime`.
- Zero resource leaks on pool shutdown (gracefully closes idle resources and disposes active ones upon return).

#### 10. Implementation milestones
1. Core bounded pool with safe concurrent creation, waiter queue, and context-canceled acquire.
2. Idle reaper, jittered max-lifetime eviction, and non-blocking health checks outside the lock.
3. Leak detector with stack capture and double-release protection on `Lease[T]`.
4. Adaptive concurrency limiter (AIMD/Vegas) verified against synthetic degrading backend latencies.

#### 11. Related production technologies
- HikariCP, Go `database/sql` pool, `pgxpool`, Envoy upstream connection pool, Netflix Concurrency Limits.

#### 12. Testing strategy
- Unit tests with fake clock and fault-injecting resource factory (slow create, failing create, intermittent health check failures).
- Concurrency invariant tests verifying `active + idle + creating <= MaxOpen` across 200 concurrent goroutines under `-race`.
- Double-release and post-shutdown release safety tests.

#### 13. Benchmarking scenarios
- Pool acquire/release latency (ns/op) under low vs. high contention (8 to 256 concurrent callers).
- Throughput and tail latency with static pool size vs. AIMD adaptive concurrency limiter when downstream latency spikes 10x.

#### 14. Failure scenarios
- Resource factory hangs for 30 seconds during `Create()` (must not block other callers releasing or acquiring idle resources).
- Caller calls `Release()` twice on the same lease (must be idempotent, never corrupting pool accounting or handing the same resource to two callers).
- Backend restarts and invalidates all idle connections simultaneously (must detect, discard, and recreate cleanly without storming).
- Caller forgets to release a lease (leak detector must flag the checkout site).

#### 15. Completion criteria
- Pool invariant (`active + idle + creating <= MaxOpen`) holds across 100% of stress runs under `-race`.
- Slow factory and health checks never block unrelated pool operations.
- Adaptive limiter demonstrably protects tail latency in simulated overload benchmark.

#### 16. Related curriculum topics
- `CON-03`, `CON-05`, `CON-06`, `CON-08`, `DB-08`

#### 17. Senior-level interview questions
- Why is calling a connection factory or `Close()` while holding the pool mutex a critical production bug?
- Why does HikariCP argue that a smaller connection pool often yields higher database throughput than a large one?
- How does `MaxLifetime` jitter prevent a synchronized thundering herd of reconnects?
- Why can double-releasing a pooled resource cause silent data corruption across unrelated requests?

---

### 2.4 Native Thread Pool

#### 1. Project description
A low-level OS thread pool and synchronization lab built directly on POSIX threads (`pthreads`) or Rust `std::thread` + raw atomics/futexes, exposing kernel scheduling, cache-line false sharing, memory ordering (`Acquire`/`Release`/`SeqCst`), and lock-free ring buffers without a garbage-collected runtime hiding the mechanics.

#### 2. Learning objectives
- Experience OS thread creation, stack sizing, mutexes, condition variables (including spurious wakeups), and futex parking directly.
- Measure CPU cache-line false sharing and verify cache-line padding (`alignas(64)`) empirically.
- Implement a lock-free SPSC/MPMC ring buffer and Chase-Lev work-stealing deque with explicit atomic memory orderings.

#### 3. Repository location
`02-concurrency/native-thread-pool/`

#### 4. Prerequisites
- [Execution Engine](#22-execution-engine).
- Study `CON-01`, `CON-02`, `CON-03`, `CON-04`, `CON-05` in [CURRICULUM.md](CURRICULUM.md).

#### 5. Recommended programming language
**Rust** (primary; `std::sync::atomic`, `loom` model checking, `crossbeam`-style internals) or **C11** (`pthread`, `<stdatomic.h>`, ThreadSanitizer/AddressSanitizer).

#### 6. Difficulty level
Advanced

#### 7. Internal components
- **OS Thread Worker Lifecycle**: Fixed-size OS thread pool with optional CPU affinity pinning, clean join, and panic/error containment.
- **Custom Sync Primitives Lab**: Spinlock (TTAS with backoff), futex/condvar parking mutex, and read-write lock benchmarked against OS mutexes.
- **Lock-Free Ring Buffer (SPSC & MPMC)**: Bounded Vyukov-style MPMC queue with explicit `Acquire`/`Release` memory fences and cache-line-padded head/tail cursors.
- **Work-Stealing Deque**: Chase-Lev lock-free deque supporting owner LIFO push/pop and thief FIFO steal.
- **False-Sharing Microbenchmark Harness**: Side-by-side padded vs. unpadded atomic counters demonstrating MESI cache-line ping-pong.

#### 8. Functional requirements
- Spawn configurable OS worker threads, execute submitted closures/tasks, and shut down cleanly without losing accepted tasks or leaking memory.
- Implement both a mutex+condvar queue backend and a lock-free MPMC/work-stealing backend behind a shared pool interface.
- Provide explicit memory-ordering annotations with written justification for every atomic operation.
- Expose reproducible microbenchmarks isolating false sharing and spin-vs-park lock costs.

#### 9. Non-functional requirements
- Zero undefined behavior, data races, or memory leaks under AddressSanitizer (ASan), ThreadSanitizer (TSan), or Miri/Loom.
- Cache-line alignment (64-byte / `CachePadded`) applied to contended atomic counters and queue cursors.
- Graceful idle thread parking so idle CPU utilization drops near 0%.

#### 10. Implementation milestones
1. `pthread`/OS-thread pool with mutex + condition variable queue and predicate-loop spurious-wakeup handling.
2. False-sharing experiment and custom spinlock/parking-mutex comparison benchmark.
3. Lock-free SPSC and bounded MPMC ring buffer verified with TSan / Loom.
4. Chase-Lev work-stealing deque integrated into the native thread pool with shutdown parking protocol.

#### 11. Related production technologies
- Linux kernel `futex`, `parking_lot` (Rust), `crossbeam-deque`, Intel TBB, C++ `folly::CPUThreadPoolExecutor`.

#### 12. Testing strategy
- Exhaustive concurrency model checking (Loom in Rust) or ThreadSanitizer + AddressSanitizer stress loops (in C11/C++).
- High-iteration randomized producer/consumer linearizability checks verifying exact conservation of submitted items (no duplicates, no drops).
- Shutdown race tests repeatedly creating, flooding, and destroying the pool 1,000+ times.

#### 13. Benchmarking scenarios
- Unpadded vs. 64-byte-padded atomic counter increments across 1, 2, 4, and 8 cores (quantifying false sharing).
- Mutex+condvar queue vs. lock-free MPMC queue vs. work-stealing deque latency and throughput.
- Spinlock vs. OS mutex under 2 threads vs. oversubscribed (4x core count) threads.

#### 14. Failure scenarios
- Lost wakeup during worker parking transition (producer enqueues right as last worker decides to sleep).
- Spurious wakeup from `pthread_cond_wait` without rechecking queue predicate in a `while` loop.
- Oversubscribed spinlock causing live-lock / scheduler priority inversion when lock holder is preempted.
- Weak memory ordering bug (`Relaxed` where `Release`/`Acquire` is required) on ARM64 (Apple Silicon!).

#### 15. Completion criteria
- Passes TSan + ASan (or Miri + Loom) with zero warnings across all concurrency tests.
- Empirically demonstrates false sharing slowdown and recovery via cache-line padding on host hardware (especially ARM64/x86_64).
- Correctly handles lost-wakeup edge cases across 1,000+ pool create/flood/destroy cycles.

#### 16. Related curriculum topics
- `CON-01`, `CON-02`, `CON-03`, `CON-04`, `CON-05`, `CON-07`

#### 17. Senior-level interview questions
- Why does Apple Silicon (ARM64) expose weak memory-ordering bugs that appear to "work" on x86_64?
- What is false sharing at the MESI cache-coherence level, and why does `alignas(64)` fix it?
- Why must condition variable waits always sit inside a `while` predicate loop rather than an `if` check?
- Why are user-space spinlocks dangerous under thread oversubscription compared to futex-backed mutexes?

---

## Phase 3 — Caching

### 3.1 Cache Engine

#### 1. Project description
A high-concurrency, bounded in-memory cache engine (embeddable library + optional RESP/TCP server interface) implementing pluggable eviction policies (LRU, SIEVE, W-TinyLFU), passive + active TTL expiration, sharded concurrency control, and built-in stampede protection.

#### 2. Learning objectives
- Understand why textbook LRU suffers from both lock contention on reads and poor scan resistance, and how SIEVE and W-TinyLFU improve hit ratios.
- Implement accurate memory-byte accounting, monotonic TTL expiration (passive + active sampling / timing wheel), and stampede mitigation.
- Measure hit ratio, throughput, and tail latency under Zipfian and scan-heavy workloads.

#### 3. Repository location
`03-caching/cache-engine/`

#### 4. Prerequisites
- [Concurrency Toolkit](#21-concurrency-toolkit), [Network Toolkit](#11-network-toolkit) (if exposing network server).
- Study `CAC-01` through `CAC-06` in [CURRICULUM.md](CURRICULUM.md).

#### 5. Recommended programming language
**Go** (primary; compare directly against Ristretto/BigCache) or **Rust**.

#### 6. Difficulty level
Intermediate to Advanced

#### 7. Internal components
- **Sharded Storage Engine**: Power-of-two sharded hash buckets with byte-budget accounting (not just item count).
- **Pluggable Eviction Policies**: Textbook LRU, SIEVE (lazy visited-bit eviction), and W-TinyLFU (4-bit Count-Min Sketch frequency admission + segmented LRU).
- **Expiration Manager**: Monotonic-clock per-entry TTL, passive read-time eviction, and randomized active background sweeper (or timing wheel) with optional TTL jitter.
- **Stampede & Penetration Guard**: Built-in singleflight loader, stale-while-revalidate support, negative-result caching, and optional probabilistic early expiration (XFetch).
- **Network Protocol Facade (Optional Milestone)**: Minimal Redis-like RESP wire server (`GET`, `SET`, `DEL`, `EXPIRE`, `STATS`) over TCP.

#### 8. Functional requirements
- Support `Get`, `Set(key, value, ttl, cost)`, `Delete`, `GetOrLoad(ctx, key, loader)` with strict memory/cost cap enforcement.
- Switch eviction policies (`LRU`, `SIEVE`, `W-TinyLFU`) via configuration and expose live hit ratio, eviction count, and byte usage metrics.
- Expire entries accurately without returning stale values past hard TTL (unless explicitly configured for stale-while-revalidate).
- Coalesce concurrent cache misses on the same key via singleflight.

#### 9. Non-functional requirements
- Strict upper bound on retained byte cost (never grows unbounded under adversarial key churn).
- High multi-core read scalability (millions of read ops/sec across 8+ threads on Zipfian keys).
- Zero goroutine leaks and deterministic eviction behavior under fake-clock unit tests.

#### 10. Implementation milestones
1. Sharded LRU cache with byte-cost bounding, monotonic TTL, and passive + active expiration.
2. SIEVE and W-TinyLFU (Count-Min Sketch + admission filter) eviction implementations with trace-driven hit-ratio benchmark harness.
3. Stampede mitigation (`GetOrLoad` singleflight + stale-while-revalidate + negative caching).
4. Optional RESP/TCP server facade enabling live inspection via `redis-cli` or custom client.

#### 11. Related production technologies
- Redis, Memcached, Caffeine (Java), Ristretto / Otter (Go), Moka (Rust).

#### 12. Testing strategy
- Deterministic fake-clock tests for TTL boundary, active sweeper cleanup, and stale-while-revalidate transitions.
- Trace replay tests (Zipfian, looping-scan, shifting-hotset distributions) asserting W-TinyLFU/SIEVE outperform naive LRU on scan workloads.
- Concurrency stress tests under `-race` mixing reads, writes, deletes, expirations, and `GetOrLoad` misses.

#### 13. Benchmarking scenarios
- Hit ratio comparison across LRU, SIEVE, and W-TinyLFU on Zipf ($\alpha = 0.99$) and scan-polluted workloads.
- Multi-core throughput (ops/sec) at 95% read / 5% write across 1, 4, 8, and 16 goroutines comparing global lock vs. 64-way sharding vs. SIEVE read-fast-path.
- Backend load reduction during a simulated 500-caller cache stampede on an expiring hot key.

#### 14. Failure scenarios
- Single-item cost exceeds total cache capacity (must reject cleanly without evicting the entire cache).
- Cache stampede when a hot key expires while 500 concurrent requests arrive simultaneously.
- Full-table scan injects millions of one-hit-wonder keys (must not flush the hot working set under W-TinyLFU/SIEVE).
- Wall-clock NTP jump backward or forward (monotonic clock prevents premature or infinite TTL bugs).

#### 15. Completion criteria
- All three eviction policies pass correctness, byte-bound, and `-race` stress suites.
- Empirical benchmark report compares hit ratio and multi-core throughput across LRU, SIEVE, and W-TinyLFU.
- Stampede test proves only 1 backend load executes for 500 concurrent misses.

#### 16. Related curriculum topics
- `CAC-01`, `CAC-02`, `CAC-03`, `CAC-04`, `CAC-05`, `CAC-06`

#### 17. Senior-level interview questions
- Why does a classic LRU cache scale poorly across CPU cores even on read-only workloads?
- How does TinyLFU's Count-Min Sketch prevent one-hit-wonder scans from polluting a hot working set?
- Why should TTL expiration rely on monotonic clocks rather than wall-clock timestamps?
- Compare singleflight, probabilistic early expiration (XFetch), and stale-while-revalidate for preventing cache stampedes.

---

## Phase 4 — Backend Components

### 4.1 Application Runtime

#### 1. Project description
A clean, zero-framework backend service runtime kernel that coordinates typed configuration loading, dependency lifecycle orchestration, composable middleware pipelines, health/readiness probes, structured logging, and deterministic graceful shutdown on POSIX signals.

#### 2. Learning objectives
- Understand what production web/service frameworks actually manage under the hood (startup graphs, readiness gating, signal draining, request context propagation).
- Design composable middleware and structured error boundaries without reflection magic or hidden global state.
- Implement deterministic two-phase shutdown so load balancers stop routing before in-flight requests are terminated.

#### 3. Repository location
`04-backend/application-runtime/`

#### 4. Prerequisites
- [HTTP Engine](#12-http-engine), [Concurrency Toolkit](#21-concurrency-toolkit).
- Study `BKD-01`, `BKD-02`, `CON-06` in [CURRICULUM.md](CURRICULUM.md).

#### 5. Recommended programming language
**Go** (primary) or **Rust** / **TypeScript**.

#### 6. Difficulty level
Beginner to Intermediate

#### 7. Internal components
- **Typed Config Loader**: Layered env/file/flag configuration parser with strict schema validation and secret redaction on dump.
- **Lifecycle & Dependency Orchestrator**: Topological startup and reverse-order teardown of registered services (`Start(ctx)`, `Stop(ctx)`).
- **Middleware Pipeline**: Composable interceptor chain (request ID, deadline injection, panic recovery, structured access log, RFC 9457 Problem Details error mapper).
- **Health & Readiness Coordinator**: Separate `/healthz` (liveness) and `/readyz` (readiness) endpoints tied to dependency health and shutdown state.
- **Signal & Graceful Drain Controller**: `SIGINT`/`SIGTERM` handler flipping readiness false, waiting a pre-stop grace period, draining in-flight requests, then closing resources in reverse order.

#### 8. Functional requirements
- Fail fast at boot with explicit validation errors if required config is missing or malformed.
- Start registered subsystems in dependency order and shut them down in strict reverse order with per-component timeouts.
- Propagate request IDs, caller deadlines, and structured fields through every log entry in a request lifecycle.
- Flip `/readyz` to `503` immediately on `SIGTERM` while allowing in-flight requests to complete within the drain budget.

#### 9. Non-functional requirements
- Zero secret values printed in logs or config diagnostics.
- Predictable shutdown latency strictly bounded by configured drain timeout.
- Minimal hot-path allocation overhead in request middleware.

#### 10. Implementation milestones
1. Typed config loader with redaction + dependency lifecycle orchestrator with reverse teardown.
2. Middleware pipeline (request ID, panic recovery, structured JSON logging, RFC 9457 error formatting).
3. Health/readiness probe controller + `SIGTERM` two-phase drain verified with live in-flight HTTP requests.

#### 11. Related production technologies
- Uber `fx`, Go `http.Server.Shutdown`, Tower (Rust), Spring Boot Actuator lifecycle, ASP.NET Core Generic Host.

#### 12. Testing strategy
- Unit tests for config validation/redaction, startup partial-failure rollback, and reverse teardown ordering.
- Integration tests sending `SIGTERM` while slow HTTP requests are in flight, asserting `/readyz` flips to `503` immediately and active requests still return `200`.
- Panic-injection tests confirming panics convert to structured `500` responses without crashing the process.

#### 13. Benchmarking scenarios
- Middleware stack latency and allocations per request (empty handler vs. full 5-layer middleware chain).
- Structured logger throughput under concurrent request load.

#### 14. Failure scenarios
- Third subsystem fails during startup after first two already started (must roll back/stop the first two cleanly).
- Downstream dependency hangs during `Stop()` (shutdown timeout must bound teardown rather than hanging until `SIGKILL`).
- Handler panics after partially writing response headers.
- Secret env var accidentally logged during startup error reporting.

#### 15. Completion criteria
- Full lifecycle (boot, partial-boot rollback, live request handling, graceful `SIGTERM` drain, forced timeout exit) verified by automated tests.
- Zero leaked goroutines or open listeners after shutdown.

#### 16. Related curriculum topics
- `BKD-01`, `BKD-02`, `CON-06`

#### 17. Senior-level interview questions
- Why must liveness (`/healthz`) and readiness (`/readyz`) probes be separated, and what outage happens if liveness checks downstream DB health?
- Why does zero-downtime deployment require a short pause between flipping readiness to `503` and closing the listening socket?
- What happens if a handler panics after calling `WriteHeader(200)` and streaming half a response body?

---

### 4.2 Resilience Toolkit

#### 1. Project description
A composable fault-tolerance and overload-protection library grouping timeouts, exponential backoff with jitter, retry budgets, circuit breakers, bulkheads, multiple rate-limiting algorithms, and adaptive load shedding into one cohesive toolkit.

#### 2. Learning objectives
- Understand why naive retries amplify outages and how jitter + retry budgets stop retry storms.
- Implement exact state machines and mathematical mechanics for circuit breakers, bulkheads, token bucket, sliding window, and GCRA rate limiters.
- Reason about composition order (timeout → retry → circuit breaker → bulkhead → rate limiter).

#### 3. Repository location
`04-backend/resilience-toolkit/`

#### 4. Prerequisites
- [Concurrency Toolkit](#21-concurrency-toolkit), [Resource Manager](#23-resource-manager).
- Study `BKD-03`, `BKD-04`, `CON-08` in [CURRICULUM.md](CURRICULUM.md).

#### 5. Recommended programming language
**Go** or **Rust**.

#### 6. Difficulty level
Intermediate

#### 7. Internal components
- **Deadline & Retry Policy**: Configurable exponential backoff with full/decorrelated jitter, retryable-error classifier, and sliding-window retry budget (capping retries to e.g. 10% of total requests).
- **Circuit Breaker**: Sliding-window failure-rate & slow-call-rate detector transitioning `Closed -> Open -> Half-Open` with bounded probe concurrency.
- **Bulkhead**: Concurrency-isolated execution compartments (semaphore-based and queue-bounded) preventing one slow dependency from exhausting all capacity.
- **Rate Limiters**: Token Bucket, Sliding Window Counter, and GCRA (Generic Cell Rate Algorithm) supporting per-key sharded state and `Retry-After` headers.
- **Hedged Request & Load Shedder**: Hedged-request dispatcher for idempotent reads and CoDel-style queue-delay load shedder.

#### 8. Functional requirements
- Compose policies cleanly via a decorator/pipeline interface with explicit, documented ordering.
- Support deterministic clock injection across every time-dependent primitive (backoff, circuit open duration, GCRA arrival times).
- Emit structured transition callbacks/events (circuit opened, request shed, rate limit rejected, retry budget exhausted).
- Protect against concurrent half-open probe stampedes in the circuit breaker.

#### 9. Non-functional requirements
- Lock-free or low-contention atomic fast paths for GCRA and token bucket rate limiters.
- Zero unbounded per-key memory growth in per-tenant rate limiters (bounded eviction of idle buckets).
- Deterministic, flaky-free tests via injectable monotonic clocks and seeded RNGs.

#### 10. Implementation milestones
1. Retry engine with full/decorrelated jitter + sliding-window retry budget + timeout budget enforcement.
2. Circuit breaker (`Closed`/`Open`/`Half-Open`) with sliding failure/slow-call window and single/bounded probe gating.
3. Token Bucket, Sliding Window, and GCRA rate limiters with idle-key cleanup and `Retry-After` calculation.
4. Bulkhead + CoDel load shedder + hedged request simulator proving p99 tail latency reduction.

#### 11. Related production technologies
- Resilience4j, Polly (.NET), Envoy circuit breaking & outlier detection, Go `x/time/rate`, Stripe GCRA rate limiter.

#### 12. Testing strategy
- Fake-clock deterministic state machine tests covering every edge transition in circuit breaker, GCRA, and retry budgets.
- Discrete-event or synthetic load simulator demonstrating cascading failure without protections vs. stability with retry budgets + circuit breaker + load shedding.
- Race detector runs across all concurrent limiters.

#### 13. Benchmarking scenarios
- Rate limiter ops/sec and allocations comparing Token Bucket vs. Sliding Window vs. atomic CAS GCRA.
- Simulated brownout (downstream latency 20x + 40% errors): compare throughput, error rate, and downstream QPS with naive retries vs. jitter + retry budget + circuit breaker.

#### 14. Failure scenarios
- Metastable retry storm: 3x retries across 3 service hops produce 27x amplification unless retry budgets cap amplification.
- Half-open thundering herd: 1,000 requests hit a circuit the instant its open timer expires (only N probes may pass).
- Non-idempotent POST retried after client timeout while server actually committed the write.
- Per-key rate limiter attacked with millions of random unique keys (memory exhaustion unless buckets expire).

#### 15. Completion criteria
- Every resilience primitive passes deterministic fake-clock tests and `-race` stress tests.
- Brownout simulation quantitatively demonstrates prevention of retry amplification and fast recovery once downstream heals.

#### 16. Related curriculum topics
- `BKD-03`, `BKD-04`, `CON-08`

#### 17. Senior-level interview questions
- Why can retries actually prevent a degraded system from recovering (metastable failure), and how do retry budgets fix it?
- What is the correct nesting order between per-attempt timeout, overall deadline, retries, and circuit breaker—and why?
- How does GCRA achieve smooth burst-controlled rate limiting using only a single timestamp per key?
- Why should hedged requests only be issued for idempotent operations, and what budget must cap them?

---

### 4.3 Identity & Access Management

#### 1. Project description
A self-contained authentication and authorization engine implementing memory-hard password hashing, opaque sessions, asymmetric JWT signing/verification with JWKS key rotation, refresh-token rotation with reuse detection, OAuth 2.1 Authorization Code + PKCE flow, and an RBAC/ABAC policy evaluator.

#### 2. Learning objectives
- Understand cryptographic authentication mechanics (Argon2id, constant-time checks, asymmetric JWS/JWKS rotation, PKCE) from first principles.
- Implement refresh-token family tracking and automatic theft/reuse revocation.
- Design deny-by-default RBAC/ABAC authorization with strict multi-tenant isolation.

#### 3. Repository location
`04-backend/identity-access-management/`

#### 4. Prerequisites
- [Application Runtime](#41-application-runtime).
- Study `BKD-05`, `BKD-06` in [CURRICULUM.md](CURRICULUM.md).

#### 5. Recommended programming language
**Go** or **TypeScript** (using standard cryptographic primitives—no high-level auth SaaS wrappers).

#### 6. Difficulty level
Intermediate to Advanced

#### 7. Internal components
- **Credential & Password Vault**: Argon2id parameter-versioned hashing, constant-time verification, automatic rehash-on-login upgrade, and brute-force lockout/rate limiting.
- **Session & Token Engine**: Opaque server-side sessions (CSPRNG tokens hashed at rest) and short-lived Ed25519/RS256 JWTs with `kid`-based key rotation and `/.well-known/jwks.json`.
- **Refresh Token Family Manager**: Rotating refresh tokens tracking token lineage; detecting replay of an already-rotated token revokes the entire family.
- **OAuth 2.1 + PKCE Flow Engine**: Authorization code issuance, single-use code redemption, `S256` PKCE verifier validation, exact `redirect_uri` matching, and `state` CSRF enforcement.
- **Authorization Policy Engine**: Deny-by-default RBAC + attribute-condition evaluator (tenant ownership, resource scope, action checks) and immutable audit log sink.

#### 8. Functional requirements
- Register/authenticate users with Argon2id, support both cookie-backed opaque sessions and short-lived JWT + rotating refresh tokens.
- Rotate signing keys seamlessly with zero downtime (sign with active key, verify against active + previous keys published via JWKS).
- Execute a complete OAuth 2.1 Authorization Code + PKCE (`S256`) flow end-to-end.
- Evaluate RBAC + tenant-scoped ABAC policies with explicit audit records for auth and permission decisions.

#### 9. Non-functional requirements
- Constant-time comparison on all secret/hash/MAC verifications; never store raw session IDs or refresh tokens in persistence (store SHA-256 hashes).
- Reject `alg: none`, algorithm confusion (RS256 vs. HS256), expired/nbf-invalid tokens, and mismatched `aud`/`iss` claims.
- Protect password hashing concurrency so Argon2id memory usage cannot OOM the server under login floods.

#### 10. Implementation milestones
1. Argon2id credential store + opaque session lifecycle + constant-time checks.
2. Asymmetric JWT issuer/verifier + JWKS key rotation + refresh-token family reuse detection.
3. OAuth 2.1 Authorization Code + PKCE (`S256`) server endpoints.
4. RBAC/ABAC policy evaluator + multi-tenant isolation & security regression suite.

#### 11. Related production technologies
- Keycloak, Ory Hydra / Kratos / Keto, Auth0, Open Policy Agent (OPA), AWS IAM.

#### 12. Testing strategy
- Security attack test suite: JWT `alg: none`, key confusion, expired/tampered claims, refresh-token replay triggering family revocation, PKCE mismatch, `redirect_uri` prefix bypass, cross-tenant IDOR attempts.
- Concurrency tests verifying single-use authorization codes and single-use rotating refresh tokens under simultaneous parallel redemption.

#### 13. Benchmarking scenarios
- Argon2id hash verification latency and peak RSS memory under concurrent login burst (validating bulkhead cap).
- JWT verification vs. opaque session lookup throughput (ops/sec) and p99 latency.
- Policy evaluator latency across 1,000 role/attribute rules.

#### 14. Failure scenarios
- Two concurrent requests attempt to redeem the same rotating refresh token (race vs. theft handling grace window or strict family revocation).
- Attacker submits a stolen previously-used refresh token (must immediately revoke the entire session family).
- Signing key rotation occurs while clients still hold valid access tokens signed by the previous key.
- Login flood attempts to exhaust RAM via parallel Argon2id derivations.

#### 15. Completion criteria
- Every security attack test vector passes (all invalid/forged/replayed inputs rejected).
- Zero-downtime key rotation and full OAuth 2.1 + PKCE flow work end-to-end.
- All secret tokens are hashed at rest and never appear in logs.

#### 16. Related curriculum topics
- `BKD-05`, `BKD-06`, `BKD-04`

#### 17. Senior-level interview questions
- Why are stateless JWTs difficult to revoke immediately, and what hybrid patterns balance scalability with instant logout/ban?
- How does refresh token reuse detection work, and what happens if a legitimate mobile client retries a refresh call after a network drop?
- Why does OAuth 2.1 mandate PKCE even for confidential clients, and how does `S256` stop authorization code interception?
- How does JWT algorithm confusion (`RS256` downgraded to `HS256` using the public key) happen, and how do you eliminate it structurally?

---

### 4.4 Webhook Service

#### 1. Project description
A reliable outbound webhook delivery service supporting durable event ingestion, idempotency keys, HMAC-SHA256 payload signing with replay timestamps, SSRF-hardened HTTP dispatch, per-endpoint rate/concurrency isolation, exponential retry scheduling, circuit breaking, and dead-letter replay.

#### 2. Learning objectives
- Understand why outbound webhook delivery is a hostile distributed systems problem (untrusted target URLs, slow/broken customer endpoints, retry storms, duplicate deliveries).
- Implement SSRF defenses at the DNS/socket dial layer (not naive URL string checks).
- Build durable delivery scheduling, per-endpoint bulkhead isolation, and dead-letter replay workflows.

#### 3. Repository location
`04-backend/webhook-service/`

#### 4. Prerequisites
- [HTTP Engine](#12-http-engine), [Resilience Toolkit](#42-resilience-toolkit), [Application Runtime](#41-application-runtime).
- Study `BKD-03`, `BKD-04`, `BKD-07` in [CURRICULUM.md](CURRICULUM.md).

#### 5. Recommended programming language
**Go** (primary; clean custom `net.Dialer` `Control` hook for SSRF IP blocking + worker scheduling) or **Rust**.

#### 6. Difficulty level
Intermediate to Advanced

#### 7. Internal components
- **Event Ingestion & Subscription Registry**: Endpoint management (URL, subscribed event types, active/rotating signing secrets) and idempotent event intake.
- **Durable Delivery Queue & Scheduler**: Persistent attempt storage (SQLite/Postgres or local WAL) with scheduled `next_attempt_at` polling and lease claiming.
- **Signer & Verification SDK**: Standard Webhooks-style `HMAC-SHA256(id.timestamp.body)` signing, dual-secret rotation support, and receiver verification helper with replay window check.
- **SSRF-Safe Dispatcher**: Custom dialer resolving DNS and blocking private/loopback/link-local/metadata IP ranges (`127.0.0.0/8`, `10.0.0.0/8`, `169.254.169.254`, `::1`, etc.) right before `connect()` to defeat DNS rebinding, plus redirect disabling.
- **Per-Endpoint Isolation & DLQ Manager**: Per-endpoint concurrency caps, exponential backoff with jitter, auto-pause/circuit-break on persistently dead endpoints, and manual/batch DLQ replay.

#### 8. Functional requirements
- Accept events with idempotency keys and fan out delivery attempts to all matching subscribed endpoints.
- Sign every outbound request with `Webhook-Id`, `Webhook-Timestamp`, and `Webhook-Signature` (supporting dual secrets during secret rotation).
- Retry `5xx`, `429` (honoring `Retry-After`), and network timeouts on an exponential backoff schedule; treat non-429 `4xx` as permanent failure (configurable).
- Move exhausted attempts to a dead-letter state with full attempt audit history and support targeted replay.

#### 9. Non-functional requirements
- One slow or unresponsive customer endpoint must never starve deliveries to healthy endpoints (per-endpoint bulkhead).
- Bound response body reads from customer endpoints (for example, max 4 KiB diagnostic snippet) so a malicious receiver cannot OOM the dispatcher.
- Survive service restart without losing pending or scheduled retries.

#### 10. Implementation milestones
1. Subscription registry, idempotent event ingestion, durable delivery store, and HMAC signer/verifier.
2. SSRF-hardened HTTP dispatcher blocking private CIDRs at connect time and bounding response reads/timeouts.
3. Exponential retry scheduler, per-endpoint concurrency isolation, and `429 Retry-After` handling.
4. Endpoint auto-disable/circuit breaker and DLQ inspection + replay workflow.

#### 11. Related production technologies
- Svix, Convoy, Stripe Webhooks delivery infrastructure, Hookdeck.

#### 12. Testing strategy
- Mock receiver farm simulating healthy endpoints, 10s slow endpoints, `500`/`429` intermittent failures, giant 50 MiB response bodies, and redirect traps to `127.0.0.1`.
- SSRF & DNS-rebinding tests verifying private IPv4/IPv6 ranges and redirects are blocked at the socket dial layer.
- Crash-recovery tests terminating the worker mid-dispatch and verifying lease expiration + redelivery.

#### 13. Benchmarking scenarios
- Sustained fan-out deliveries/sec across 100 endpoints when 10 endpoints are intentionally tarpitted (proving healthy endpoints maintain low p99 delivery latency).
- Scheduler lease-claim throughput under 10,000 pending retry rows.

#### 14. Failure scenarios
- Malicious customer registers a URL resolving to `169.254.169.254` or uses DNS rebinding (first lookup public IP, second lookup `127.0.0.1`).
- Customer endpoint accepts TCP connection and sends 100 MiB response body or hangs for 60 seconds.
- Same webhook event is submitted twice with the same idempotency key.
- Customer endpoint returns `200 OK` after client timeout expired (at-least-once duplicate delivery—receiver must deduplicate using `Webhook-Id`).

#### 15. Completion criteria
- All SSRF, tarpit isolation, crash recovery, secret rotation, and DLQ replay tests pass.
- Benchmark proves tarpitted endpoints do not degrade healthy endpoint delivery latency.

#### 16. Related curriculum topics
- `BKD-03`, `BKD-04`, `BKD-07`, `NET-06`

#### 17. Senior-level interview questions
- Why is validating a webhook URL's IP address before calling an HTTP client vulnerable to DNS rebinding, and where must the check actually run?
- How do you guarantee a single slow customer endpoint cannot starve webhook deliveries to thousands of healthy tenants?
- How do HMAC signatures with timestamps prevent replay attacks, and how do you rotate signing secrets without breaking receivers?
- Why can a webhook system only guarantee at-least-once delivery, and what contract must receivers implement?

---

### 4.5 Reverse Proxy

#### 1. Project description
A high-performance L7 HTTP reverse proxy built directly over TCP/HTTP primitives, handling route matching, hop-by-hop header sanitization, `Forwarded`/`X-Forwarded-*` rewriting, upstream connection pooling, full-duplex streaming (including WebSockets/SSE), TLS termination, and request/response timeouts.

#### 2. Learning objectives
- Understand exact RFC 9110 proxy semantics (hop-by-hop vs. end-to-end headers, `Via`, `Forwarded`, `Host` preservation/rewriting).
- Implement full-duplex streaming forwarding without buffering entire payloads in memory.
- Handle asymmetric client/upstream speeds (slow clients, slow upstreams, disconnects, idle connection reuse).

#### 3. Repository location
`04-backend/reverse-proxy/`

#### 4. Prerequisites
- [HTTP Engine](#12-http-engine), [Resilience Toolkit](#42-resilience-toolkit).
- Study `BKD-08`, `NET-05`, `NET-06` in [CURRICULUM.md](CURRICULUM.md).

#### 5. Recommended programming language
**Go** or **Rust**.

#### 6. Difficulty level
Intermediate to Advanced

#### 7. Internal components
- **Route & Match Engine**: Host-based, path-prefix, and header routing with path rewriting and per-route timeout/limit policies.
- **Header & Protocol Sanitizer**: Strips hop-by-hop headers (`Connection`, `Keep-Alive`, `Proxy-Authenticate`, `TE`, `Trailers`, `Transfer-Encoding`, `Upgrade` unless upgrading) and appends `Forwarded` / `X-Forwarded-For` safely (preventing client spoofing at untrusted edges).
- **Upstream Transport & Pool**: Persistent upstream HTTP connection pool with dial/header/idle timeouts and TLS origination.
- **Streaming & Upgrade Forwarder**: Chunked/SSE immediate-flush forwarding and `101 Switching Protocols` raw bidirectional TCP tunnel (WebSocket passthrough).
- **TLS Termination & Reload**: TLS 1.3 frontend listener with hot certificate reload and structured access logging.

#### 8. Functional requirements
- Proxy HTTP/1.1 requests across configured host/path routes with streaming request and response bodies.
- Properly handle hop-by-hop headers, `X-Forwarded-For`/`X-Forwarded-Proto`/`Forwarded`, and `Via`.
- Support Server-Sent Events (immediate flush per chunk) and WebSocket `Upgrade` bidirectional tunneling.
- Enforce distinct client-read, upstream-connect, upstream-response-header, and idle timeouts, plus graceful connection draining on reload/shutdown.

#### 9. Non-functional requirements
- Constant memory per proxied stream regardless of payload size (verified on 200 MiB transfers).
- Zero leaked upstream sockets when downstream clients abort mid-response.
- Hot configuration reload without dropping active in-flight connections.

#### 10. Implementation milestones
1. Core HTTP/1.1 forwarding proxy with route matching, header sanitization, and upstream connection pooling.
2. Streaming body & SSE immediate-flush support + client abort propagation to upstream context.
3. `101 Switching Protocols` bidirectional TCP tunnel (WebSocket test) + TLS termination with certificate reload.
4. Per-route timeouts, request body limits, and graceful drain benchmarks.

#### 11. Related production technologies
- NGINX, Envoy, Caddy, HAProxy, Traefik, Cloudflare Pingora.

#### 12. Testing strategy
- End-to-end tests against echo, streaming SSE, WebSocket, and slow-trickle upstream servers.
- Security tests verifying untrusted `X-Forwarded-For` spoofing handling, hop-by-hop header stripping (including custom headers named in `Connection: X-Internal-Auth`), and path-traversal normalization.
- Leak tests verifying upstream cancellation and socket cleanup on sudden downstream disconnects.

#### 13. Benchmarking scenarios
- Direct upstream vs. through reverse proxy throughput (req/s) and added p50/p99 latency overhead.
- Memory profile during 100 concurrent 50 MiB streaming downloads.
- Upstream connection pool hit rate vs. fresh TCP connections.

#### 14. Failure scenarios
- Attacker sends `Connection: X-Auth-User` trying to trick the proxy into stripping a security header set by another component.
- Downstream client disconnects abruptly during a large slow upstream stream (must cancel upstream read without leaking sockets/goroutines).
- Upstream sends response headers slowly or stalls mid-body (upstream header/read timeouts must return `504 Gateway Timeout`).
- Upstream returns malformed HTTP response or closes connection abruptly (`502 Bad Gateway`).

#### 15. Completion criteria
- Proxies standard HTTP, chunked uploads, SSE streams, and WebSocket upgrades cleanly.
- Passes hop-by-hop security, client-abort cleanup, `502`/`504` timeout mapping, and constant-memory streaming checks.

#### 16. Related curriculum topics
- `BKD-08`, `NET-02`, `NET-05`, `NET-06`

#### 17. Senior-level interview questions
- How can a malicious client abuse the `Connection` hop-by-hop header to strip internal headers in a reverse proxy?
- When should a reverse proxy buffer a slow client's request body vs. stream it directly to the upstream?
- How does `X-Forwarded-For` spoofing work, and how should a proxy compute the real client IP behind trusted vs. untrusted hops?
- What is the exact difference between returning `502 Bad Gateway`, `503 Service Unavailable`, and `504 Gateway Timeout`?

---

### 4.6 Load Balancer

#### 1. Project description
A configurable L4 (TCP) and L7 (HTTP) load balancer implementing multiple selection algorithms (Weighted Round-Robin, Least Connections, Power of Two Choices, Bounded-Load Consistent Hashing), active and passive health checking, panic-mode safety, and zero-downtime backend draining.

#### 2. Learning objectives
- Contrast L4 TCP passthrough load balancing with L7 HTTP-aware routing and connection multiplexing.
- Empirically compare load-balancing algorithms under heterogeneous backend speeds and bursty concurrency.
- Understand active health checks vs. passive outlier ejection, panic thresholds, and graceful backend draining.

#### 3. Repository location
`04-backend/load-balancer/`

#### 4. Prerequisites
- [Reverse Proxy](#45-reverse-proxy), [Resilience Toolkit](#42-resilience-toolkit).
- Study `BKD-09`, `BKD-08`, `NET-02` in [CURRICULUM.md](CURRICULUM.md).

#### 5. Recommended programming language
**Go** or **Rust**.

#### 6. Difficulty level
Advanced

#### 7. Internal components
- **L4 TCP Forwarder**: Full-duplex TCP splice/proxy forwarding arbitrary protocols without L7 inspection.
- **L7 HTTP Balancer**: Integrates HTTP route pools, sticky/consistent-hash key extraction, and safe idempotent-only retries on connect failure.
- **Selection Strategy Engine**: Smooth Weighted Round-Robin, Least Connections, Power of Two Choices (P2C) with EWMA latency weighting, and Consistent Hashing with bounded loads.
- **Active & Passive Health Checker**: Periodic TCP/HTTP active probes with consecutive rise/fall hysteresis plus passive outlier ejection on consecutive `5xx`/timeouts.
- **Control Plane & Draining Manager**: Dynamic backend add/remove/drain API with panic-threshold guard (stops ejecting when healthy ratio drops below threshold).

#### 8. Functional requirements
- Run in both L4 TCP mode and L7 HTTP mode with hot backend pool updates.
- Support switching between Smooth Weighted Round-Robin, Least Connections, P2C (EWMA), and Consistent Hashing per pool.
- Automatically eject failing backends via active probes or passive outlier detection and re-admit them with slow-start ramp-up upon recovery.
- Drain a backend gracefully (zero new requests, existing connections complete cleanly) before removal.

#### 9. Non-functional requirements
- Lock-free / atomic read-side backend table snapshots so selection never blocks on health-check updates.
- Minimal key remapping (< $1/N$ disruption) when adding/removing a backend under consistent hashing.
- Prevent cascade collapse via configurable panic threshold (for example, if < 50% backends are healthy, route to all).

#### 10. Implementation milestones
1. L4 TCP load balancer with Smooth Weighted Round-Robin and active TCP health checks.
2. L7 HTTP load balancer adding Least Connections, P2C with EWMA latency tracking, and passive outlier ejection.
3. Bounded-load consistent hashing (for cache-affinity workloads) + key-redistribution verification.
4. Dynamic backend draining, slow-start recovery, panic threshold, and heterogeneous-backend benchmark suite.

#### 11. Related production technologies
- HAProxy, Envoy, NGINX Plus, Maglev, Katran, AWS NLB/ALB.

#### 12. Testing strategy
- Simulated backend cluster with controlled latency injection (e.g., 1 slow degraded node among 5 healthy nodes), crash/restart injection, and flapping health checks.
- Statistical distribution tests verifying weighted ratios, consistent-hash minimal movement on node change, and P2C load skew bounds.
- Race detector tests mutating backend sets concurrently while forwarding heavy traffic.

#### 13. Benchmarking scenarios
- Compare p99 latency across Round-Robin, Least Connections, and P2C+EWMA when 1 of 5 backends is 5x slower (gray failure).
- Measure key migration percentage when removing 1 of 10 backends in modulo hashing vs. consistent hashing.
- L4 vs. L7 throughput and CPU utilization per 10k req/s.

#### 14. Failure scenarios
- Gray failure: a backend still passes `/healthz` (`200 OK`) but takes 500 ms on real requests (passive EWMA/outlier detection must shift traffic away).
- Flapping backend oscillating up/down every second (rise/fall hysteresis and slow start prevent oscillation storms).
- Transient network blip marks 80% of backends unhealthy simultaneously (panic threshold prevents routing 100% traffic to the remaining 20% and killing them).
- Backend removed while long-lived HTTP/TCP streams are still active (draining must preserve in-flight connections).

#### 15. Completion criteria
- Both L4 and L7 modes pass functional, failover, draining, and `-race` tests.
- Benchmark quantitatively shows P2C+EWMA outperforming Round-Robin under heterogeneous/gray-failure backends.
- Panic threshold and bounded-load consistent hashing invariants are verified automatically.

#### 16. Related curriculum topics
- `BKD-09`, `BKD-08`, `BKD-04`, `NET-02`

#### 17. Senior-level interview questions
- Why does Power of Two Choices (P2C) often beat both Round-Robin and global Least Connections in distributed multi-instance load balancers?
- What is a gray failure, why do active health checks miss it, and how does passive outlier detection catch it?
- What is a load balancer panic threshold, and why is routing to "unhealthy" hosts sometimes safer than strict ejection?
- Why can L4 load balancing fail to distribute load evenly for HTTP/2 or gRPC connections?

---

## Phase 5 — Database Engineering

### 5.1 Database Internals Lab

#### 1. Project description
A reproducible, code-driven experimental laboratory running against real PostgreSQL (via Docker Compose) to observe, measure, and prove relational database internals: query planner cost decisions, index selectivity, join algorithms, MVCC tuple visibility, isolation anomalies (including write skew), lock queues, HOT updates, table bloat, `VACUUM`, and checkpoint/WAL behavior.

#### 2. Learning objectives
- Read `EXPLAIN (ANALYZE, BUFFERS)` plans fluently and predict when the optimizer switches among sequential scan, index scan, bitmap scan, and index-only scan.
- Reproduce every major transaction anomaly (non-repeatable read, phantom read, lost update, write skew) live under `READ COMMITTED`, `REPEATABLE READ`, and `SERIALIZABLE`.
- Inspect raw PostgreSQL heap pages, `xmin`/`xmax` tuple headers (`pageinspect`), visibility maps, dead tuples, autovacuum, and WAL generation empirically.

#### 3. Repository location
`05-databases/database-internals-lab/`

#### 4. Prerequisites
- [Resource Manager](#23-resource-manager).
- Study `DB-01` through `DB-05`, `DB-08` in [CURRICULUM.md](CURRICULUM.md).

#### 5. Recommended programming language
**SQL + Go** (automated Go experiment runner + `compose.yaml` running pinned PostgreSQL with `pageinspect` & `pg_stat_statements`).

#### 6. Difficulty level
Intermediate

#### 7. Internal components
- **Dataset & Skew Generator**: Deterministic seed generator creating multi-million-row tables with controlled cardinality, correlation, and skewed distributions.
- **Query Plan & Index Lab**: Automated experiments comparing B-Tree composite key order, covering (`INCLUDE`) index-only scans, partial indexes, and hash/merge/nested-loop joins with `EXPLAIN (ANALYZE, BUFFERS)` capture.
- **Isolation & Anomaly Reproducer**: Synchronized dual-session transaction harness deterministically reproducing dirty/non-repeatable/phantom reads, lost updates, write skew, and deadlocks across isolation levels.
- **MVCC, Bloat & Vacuum Inspector**: Uses `pageinspect` and `pgstattuple` to inspect `xmin`/`xmax`, `ctid` chains, HOT vs. non-HOT updates, dead tuple accumulation, and `VACUUM` vs. `VACUUM FULL` behavior.
- **Lock Queue & Pool Sizing Harness**: Reproduces DDL `ACCESS EXCLUSIVE` lock-queue pileups and benchmarks connection pool sizing (small pool vs. oversized pool).

#### 8. Functional requirements
- Run each experiment via a single reproducible command against a disposable Dockerized PostgreSQL instance.
- Capture structured before/after metrics (buffer hits/reads, execution time, dead tuple ratio, lock wait graph, WAL bytes generated).
- Deterministically trigger and assert every transaction anomaly and its fix (`SELECT FOR UPDATE`, `REPEATABLE READ`, `SERIALIZABLE` SSI).

#### 9. Non-functional requirements
- 100% reproducible results from a clean container startup with pinned PostgreSQL major version and explicit config parameters (`work_mem`, `shared_buffers`, `autovacuum`).
- Clear documented takeaways for each lab experiment linking observed numbers back to PostgreSQL internals.

#### 10. Implementation milestones
1. Docker Compose PostgreSQL environment + deterministic multi-million-row dataset generator.
2. Indexing, selectivity, `EXPLAIN (ANALYZE, BUFFERS)`, and join algorithm lab suite.
3. Synchronized dual-transaction anomaly lab (`READ COMMITTED` vs. `REPEATABLE READ` vs. `SERIALIZABLE` + deadlocks).
4. `pageinspect` MVCC/HOT/bloat/VACUUM lab + DDL lock-queue & connection-pool sizing benchmarks.

#### 11. Related production technologies
- PostgreSQL, MySQL InnoDB, PgBouncer, `pg_stat_statements`, `pageinspect`, HypoPG.

#### 12. Testing strategy
- Automated assertions verifying each experiment produces the exact expected anomaly, plan node, serialization failure (`SQLSTATE 40001`), or deadlock error (`SQLSTATE 40P01`).
- CI-friendly small-scale smoke mode alongside full multi-million-row benchmark mode.

#### 13. Benchmarking scenarios
- Index scan vs. bitmap heap scan vs. sequential scan crossover point across 0.1%, 1%, 5%, 15%, and 50% selectivity.
- Heap fetches before and after `VACUUM` on an Index-Only Scan (Visibility Map effect).
- Throughput (TPS) and p99 latency at 10, 50, 200, and 500 concurrent DB connections with and without pooling.

#### 14. Failure scenarios
- Long-running idle-in-transaction session preventing `VACUUM` from reclaiming dead tuples (bloat cascade).
- Unbounded `ALTER TABLE ... ADD COLUMN ...` queued behind a slow reporting query blocking all subsequent `SELECT`s via lock queue amplification.
- Write skew in a doctor on-call / double-spend scenario under `REPEATABLE READ` Snapshot Isolation.
- Stale `pg_statistic` after bulk load causing catastrophic nested-loop join plan over millions of rows.

#### 15. Completion criteria
- Every lab module runs reproducibly from scratch via `compose.yaml` and asserts expected database internals behavior.
- Written lab report captures real `EXPLAIN (ANALYZE, BUFFERS)` plans, `pageinspect` tuple outputs, and pool-sizing curves.

#### 16. Related curriculum topics
- `DB-01`, `DB-02`, `DB-03`, `DB-04`, `DB-05`, `DB-08`

#### 17. Senior-level interview questions
- Why does PostgreSQL `REPEATABLE READ` prevent phantom reads yet still allow write skew, and how does Serializable Snapshot Isolation (SSI) detect it?
- Why can an Index-Only Scan still perform expensive heap fetches, and what role does the Visibility Map play?
- How can a single blocked `ALTER TABLE` waiting for a slow `SELECT` take down an entire production service?
- What is a HOT (Heap-Only Tuple) update in PostgreSQL, and what breaks it?

---

### 5.2 Migration Engine

#### 1. Project description
A production-grade relational schema migration CLI and library supporting versioned up/down migrations, checksum tamper detection, distributed advisory locking, safe zero-downtime DDL linting, `lock_timeout`/`statement_timeout` guardrails, transactional vs. non-transactional execution (`CREATE INDEX CONCURRENTLY`), and schema drift detection.

#### 2. Learning objectives
- Understand why naive schema migrations cause production outages (DDL lock queues, table rewrites, half-applied non-transactional statements, concurrent runner races).
- Implement PostgreSQL advisory locking, migration checksums, dirty-state recovery, and static SQL DDL safety linting.
- Design schema snapshot and drift detection comparing live catalog metadata against expected migration state.

#### 3. Repository location
`05-databases/migration-engine/`

#### 4. Prerequisites
- [Database Internals Lab](#51-database-internals-lab).
- Study `DB-05`, `DB-06` in [CURRICULUM.md](CURRICULUM.md).

#### 5. Recommended programming language
**Go** (primary; clean CLI, `pgx` driver, SQL parser integration) or **Rust**.

#### 6. Difficulty level
Intermediate

#### 7. Internal components
- **Migration Loader & Checksum Verifier**: Parses ordered SQL migration files (with metadata directives such as `-- no-transaction`), computes SHA-256 checksums, and detects modified history.
- **Advisory Lock & State Coordinator**: Acquires a database advisory lock (`pg_advisory_lock`) before mutating `schema_migrations`, tracking version, checksum, duration, and dirty flag.
- **Safe Execution Engine**: Applies configurable `lock_timeout` and `statement_timeout`, retries lock acquisition with backoff, and handles transactional vs. non-transactional DDL safely.
- **Zero-Downtime DDL Linter**: Flags hazardous operations (`CREATE INDEX` without `CONCURRENTLY`, `ADD COLUMN ... NOT NULL` without safe default/check pattern, column type rewrites, `DROP COLUMN` without expand-contract warning).
- **Catalog Introspector & Drift Detector**: Queries `information_schema`/`pg_catalog` to snapshot tables/indexes/constraints and diff live schema against clean replayed migrations.

#### 8. Functional requirements
- Support `up`, `down`, `status`, `lint`, `verify`, `force-resolve`, and `drift` CLI commands.
- Prevent two concurrent migration runners from executing simultaneously via advisory locks.
- Fail fast if an already-applied migration file was edited (checksum mismatch) or if the previous run left the schema in a dirty state.
- Execute non-transactional migrations (e.g., `CREATE INDEX CONCURRENTLY`) outside `BEGIN/COMMIT` when explicitly marked.

#### 9. Non-functional requirements
- Never hang indefinitely waiting for a table lock (always enforce `lock_timeout` with bounded retry/backoff).
- Clear, actionable CLI diagnostics showing exact offending SQL statement, lock mode hazard, and safe expand-contract alternative.
- Clean recovery path when a non-transactional migration fails mid-file.

#### 10. Implementation milestones
1. Versioned migration loader, SHA-256 checksum tracking, `schema_migrations` ledger, and `up`/`down`/`status` commands.
2. Distributed advisory locking + `lock_timeout`/`statement_timeout` retry wrapper + non-transactional DDL mode.
3. Static zero-downtime DDL linter catching lock/rewrite hazards.
4. `pg_catalog` schema snapshotter and drift detector verified against real PostgreSQL.

#### 11. Related production technologies
- Flyway, Liquibase, Goose, Atlas, `golang-migrate`, Squawk (Postgres migration linter).

#### 12. Testing strategy
- Integration tests against live PostgreSQL verifying concurrent runner serialization (10 simultaneous `up` invocations), checksum tamper rejection, and dirty-state handling.
- Lock-contention tests holding an open `SELECT` transaction while running a migration to verify `lock_timeout` aborts cleanly instead of blocking traffic.
- Unit tests for every DDL lint rule and catalog drift scenario.

#### 13. Benchmarking scenarios
- End-to-end replay time for 100 sequential migrations and catalog drift diff time on a 200-table schema.
- Lock wait time impact on concurrent OLTP queries comparing unsafe DDL vs. `lock_timeout` + `CREATE INDEX CONCURRENTLY`.

#### 14. Failure scenarios
- Two deployment pods run migrations at the exact same millisecond (advisory lock must serialize cleanly).
- Non-transactional `CREATE INDEX CONCURRENTLY` fails halfway leaving an `INVALID` index in `pg_index` (must detect and surface invalid index recovery).
- Developer edits an already-deployed migration file (checksum verifier must halt before applying).
- Process killed mid-migration (dirty flag + transaction rollback or explicit recovery workflow).

#### 15. Completion criteria
- All CLI commands (`up`, `down`, `status`, `lint`, `verify`, `drift`) pass integration tests against real PostgreSQL.
- Concurrent runner race test, lock-timeout test, and invalid-index detection test all pass deterministically.

#### 16. Related curriculum topics
- `DB-05`, `DB-06`, `DB-04`

#### 17. Senior-level interview questions
- How do you rename a column or add a `NOT NULL` constraint on a 500M-row PostgreSQL table with zero downtime?
- Why can't `CREATE INDEX CONCURRENTLY` run inside a transaction block, and what happens if it fails halfway?
- How do database advisory locks prevent race conditions during rolling deployments, and what happens if the runner crashes while holding one?
- Why is automated down-migration rollback often dangerous in production compared to forward-only expand-contract migrations?

---

### 5.3 ORM Engine

#### 1. Project description
A clean, inspectable Data Mapper ORM engine built from first principles—implementing schema metadata mapping, a typed query AST compiling to parameterized SQL, an Identity Map and Unit of Work with dirty checking, eager/batch relation loading (eliminating N+1 queries), and transaction/savepoint management.

#### 2. Learning objectives
- Understand how ORMs map domain objects to relational rows, track mutations, order flushes, and compile composable query trees into safe parameterized SQL.
- Experience the exact architectural trade-offs between Data Mapper (Unit of Work + Identity Map) and Active Record.
- Solve N+1 queries structurally via batch relation loaders and observe generated SQL and query counts directly.

#### 3. Repository location
`05-databases/orm-engine/`

#### 4. Prerequisites
- [Database Internals Lab](#51-database-internals-lab), [Migration Engine](#52-migration-engine).
- Study `DB-07`, `DB-08`, `DB-01`, `DB-04` in [CURRICULUM.md](CURRICULUM.md).

#### 5. Recommended programming language
**TypeScript** (primary; rich static schema/query typing and clean AST/Data Mapper ergonomics) or **Go**.

#### 6. Difficulty level
Advanced

#### 7. Internal components
- **Schema Metadata Registry**: Declarative entity-to-table mapping (columns, primary keys, foreign keys, `hasMany`/`belongsTo` relations, optimistic locking version column).
- **Typed Query Builder & SQL AST Compiler**: Composable AST (`Select`, `Where`, `Join`, `OrderBy`, `Limit`, `GroupBy`) compiling exclusively to bound positional parameters (`$1, $2, ...`) with dialect-safe identifier quoting.
- **Identity Map**: Per-session primary-key cache guaranteeing that loading the same row twice within a session returns the exact same object instance.
- **Unit of Work & Change Tracker**: Snapshots original loaded state, computes minimal dirty-column `UPDATE` diffs, topologically sorts `INSERT`/`UPDATE`/`DELETE` operations by foreign-key dependency order, and flushes atomically in one transaction.
- **Relation Hydrator & Batch Loader**: Supports explicit eager loading (`JOIN` hydration or batched `WHERE fk IN (...)` loading) and detects accidental N+1 query bursts in dev/test mode.

#### 8. Functional requirements
- Define entities and relations declaratively and execute type-safe CRUD and filtered/joined queries against PostgreSQL.
- Track new, modified, and removed entities in a Unit of Work and flush minimal parameterized SQL statements in foreign-key-safe order inside a transaction.
- Support nested transactions via SQL `SAVEPOINT`s and optimistic concurrency checks (`WHERE id = $1 AND version = $2`).
- Provide eager relation loading (`Include(...)`) using batched `IN` queries (avoiding Cartesian row explosion) and expose a query inspector hook logging exact SQL + execution count.

#### 9. Non-functional requirements
- Structurally impossible to introduce SQL injection through query builder values (all user values strictly bound as driver parameters; identifiers validated against registered schema metadata).
- Zero silent lazy-loading network I/O hidden inside property getters.
- Clear distinction between raw SQL escape hatch and mapped entity queries.

#### 10. Implementation milestones
1. Schema registry, SQL AST compiler with strict parameter binding, and row-to-entity hydrator.
2. Session Identity Map + Unit of Work dirty checking + topological flush ordering inside transactions/savepoints.
3. `belongsTo` / `hasMany` relation loading via batched `IN` loader + N+1 query count detector.
4. Optimistic locking conflict handling + benchmark comparing ORM overhead vs. raw driver queries.

#### 11. Related production technologies
- Hibernate, SQLAlchemy, Entity Framework Core, Drizzle ORM, MikroORM, Ent (Go).

#### 12. Testing strategy
- Unit tests asserting exact compiled SQL and bound parameter arrays for complex nested predicates, joins, and dirty-only updates (including SQL injection payloads).
- Integration tests against PostgreSQL verifying Identity Map object identity, topological FK flush order (parent insert before child, child delete before parent), savepoint rollback, and optimistic version conflicts.
- Query-count assertions proving loading 100 parents with 500 children executes exactly 2 SQL queries (not 101).

#### 13. Benchmarking scenarios
- Overhead comparison (latency + allocations) of raw SQL driver vs. ORM AST compilation + hydration across 1,000-row result sets.
- N+1 naive loading (101 queries) vs. `JOIN` hydration vs. batched `IN` loading (2 queries) across 100 parents × 20 children.

#### 14. Failure scenarios
- Malicious string `'; DROP TABLE users; --` passed in filter values or sort field names (values bound safely; unknown sort columns rejected against schema metadata).
- Two concurrent sessions modify the same entity simultaneously (optimistic lock detects 0 rows affected and raises conflict error).
- Flush fails on the 4th SQL statement inside a Unit of Work (entire transaction rolls back and session state does not silently corrupt).
- Circular foreign-key references during Unit of Work flush ordering (detected cleanly rather than infinite recursion).

#### 15. Completion criteria
- Query AST compiler, Identity Map, Unit of Work topological flush, batched relation loading, and optimistic locking all pass integration tests against PostgreSQL.
- Automated test suite enforces exact query count (2 queries for parent+children batch load) and rejects SQL injection attempts.

#### 16. Related curriculum topics
- `DB-07`, `DB-08`, `DB-01`, `DB-04`

#### 17. Senior-level interview questions
- What are the exact roles of an Identity Map and a Unit of Work, and what bugs occur when an ORM lacks an Identity Map?
- Why does eager loading multiple `hasMany` relations with SQL `JOIN`s cause a Cartesian product explosion, and how does batched `IN` loading solve it?
- Why is implicit lazy loading inside property getters considered an architectural anti-pattern in backend services?
- How does optimistic locking (`version` column) compare to pessimistic `SELECT ... FOR UPDATE` under low vs. high contention?

---

## Phase 6 — Storage Engine Internals

### 6.1 Storage Toolkit

#### 1. Project description
A foundational disk-storage and durability primitives library providing fixed-size page I/O, binary varint/order-preserving codecs, hardware-accelerated CRC32C checksums, slotted-page layouts, an LRU-K/CLOCK buffer pool manager, and a crash-safe Write-Ahead Log (WAL) with torn-write detection and group commit.

#### 2. Learning objectives
- Master OS durability semantics (`pread`/`pwrite`, `fsync`/`fdatasync`, directory `fsync` after atomic rename, page cache vs. durable media).
- Implement slotted pages, buffer pool frame pinning/unpinning, dirty page tracking, and WAL-before-data ordering (`pageLSN <= flushedLSN`).
- Build a crash-recoverable WAL capable of detecting corrupted frames and truncating torn tail writes safely.

#### 3. Repository location
`06-storage/storage-toolkit/`

#### 4. Prerequisites
- [Native Thread Pool](#24-native-thread-pool), [Cache Engine](#31-cache-engine).
- Study `STO-01`, `STO-02`, `STO-03`, `STO-04` in [CURRICULUM.md](CURRICULUM.md).

#### 5. Recommended programming language
**Rust** (primary; explicit byte slices, zero-GC page frames, safe RAII pin guards) or **C** / **Go**.

#### 6. Difficulty level
Advanced

#### 7. Internal components
- **Disk & File Manager**: Fixed 4 KiB / 8 KiB page allocator (`pread`/`pwrite`), free-page list, atomic file replace (write temp → `fsync` file → `rename` → `fsync` parent dir), and fault-injecting mock disk.
- **Binary & Checksum Codec**: Little-endian fixed encoders, LEB128 varints, order-preserving key encoding, and CRC32C frame/page verification.
- **Slotted Page Layout**: Fixed page header (`pageID`, `pageLSN`, `slotCount`, `freeSpaceOffset`, `checksum`), downward-growing slot directory, upward-growing variable-length tuples, and in-page compaction.
- **Buffer Pool Manager**: Fixed frame array, page table, pin counts, dirty flags, CLOCK/LRU-K replacer, and WAL-before-eviction flush invariant.
- **Write-Ahead Log (WAL) & Group Commit**: Segmented append-only log with monotonic `LSN`, CRC32C framing, group-commit `fdatasync` batching, and recovery scanner handling torn tail records.

#### 8. Functional requirements
- Allocate, read, write, and verify checksummed fixed-size pages through the buffer pool with strict pin/unpin safety.
- Insert, lookup, update, delete, and compact variable-length records inside slotted pages without external fragmentation leakage.
- Append records to the WAL with monotonic LSNs, flush via group commit, and recover cleanly after simulated crash with truncated/corrupted tail bytes.
- Enforce the WAL-before-data rule so no dirty buffer pool page is ever flushed to disk before its `pageLSN` is durable in the WAL.

#### 9. Non-functional requirements
- Zero unaligned/UB memory access; deterministic binary format readable across restarts.
- Constant-size buffer pool memory footprint strictly honoring configured frame capacity.
- Verified durability behavior under simulated crash/power-loss fault injection.

#### 10. Implementation milestones
1. Binary/varint/CRC32C codec + page-oriented Disk Manager with fault-injecting disk wrapper.
2. Slotted page implementation (insert/get/delete/compact) with randomized property tests.
3. Buffer pool manager with CLOCK/LRU-K eviction, RAII pin guards, and dirty page flush.
4. Segmented WAL with group commit, torn-write recovery, and WAL-before-data integration test.

#### 11. Related production technologies
- SQLite pager, PostgreSQL `bufmgr` & `xlog`, RocksDB WAL, WiredTiger block manager, BoltDB/LMDB.

#### 12. Testing strategy
- Property-based tests for slotted pages (thousands of random insert/update/delete/compact ops compared against an in-memory reference model).
- Crash-injection tests truncating WAL files at every possible byte offset in the final record, flipping random bits to verify CRC32C detection, and replaying recovery.
- Buffer pool exhaustion tests verifying graceful error when all frames are pinned.

#### 13. Benchmarking scenarios
- WAL append throughput (ops/sec & MB/s) comparing per-write `fsync`, group commit (1 ms / batch 64), and buffered non-fsync writes.
- Buffer pool hit/miss latency across 99% hit vs. 50% hit workloads.
- Slotted page insert + compaction overhead across varying tuple sizes.

#### 14. Failure scenarios
- Power loss leaves the last WAL record half-written (torn write—recovery must detect bad length/CRC and truncate cleanly to last valid LSN).
- Silent bit-rot flips 1 bit inside a stored page on disk (CRC32C must catch it on read instead of returning corrupted data).
- All buffer pool frames are simultaneously pinned when a new page fetch arrives (must return explicit pool-exhausted error, never evict a pinned frame).
- New file renamed over old file without `fsync`ing the parent directory (power loss reverts directory entry).

#### 15. Completion criteria
- Slotted page, buffer pool, and WAL pass property tests and byte-offset crash-truncation fuzzing.
- Benchmarks quantify the exact latency/throughput impact of `fdatasync` and group commit on local NVMe/SSD.

#### 16. Related curriculum topics
- `STO-01`, `STO-02`, `STO-03`, `STO-04`

#### 17. Senior-level interview questions
- Why is `fsync`ing a newly created and renamed file insufficient without also `fsync`ing the parent directory?
- What is the WAL-before-data rule (`pageLSN <= flushedLSN`), and what corruption happens if a dirty page is evicted before its WAL record hits disk?
- How does group commit achieve 10x–100x higher durable write throughput without sacrificing ACID durability?
- Why did CIDR 2022 (*Are You Sure You Want to Use MMAP in Your DBMS?*) argue against using `mmap` for database storage engines?

---

### 6.2 B+ Tree Storage Engine

#### 1. Project description
A persistent, disk-backed, transactional B+ Tree key-value storage engine built on top of fixed-size slotted pages, a buffer pool, latch crabbing concurrency control, and Write-Ahead Logging with ARIES-style crash recovery.

#### 2. Learning objectives
- Implement real disk-paged B+ Tree splits, merges/redistribution, root growth/shrink, and linked-leaf range scans directly on fixed 4 KiB pages.
- Implement concurrent B+ Tree page latching (latch crabbing/coupling) without deadlocks or corrupt traversals.
- Combine B+ Tree page mutations with WAL + checkpoints so committed writes survive arbitrary process crashes.

#### 3. Repository location
`06-storage/bplus-tree-storage-engine/`

#### 4. Prerequisites
- [Storage Toolkit](#61-storage-toolkit).
- Study `STO-03`, `STO-04`, `STO-05` in [CURRICULUM.md](CURRICULUM.md).

#### 5. Recommended programming language
**Rust** (primary; explicit page layout, safe latch guards, zero-GC predictability) or **C++** / **Go**.

#### 6. Difficulty level
Advanced

#### 7. Internal components
- **B+ Tree Page Codec**: Internal node pages (separator keys + child `PageID`s) and leaf node pages (sorted key/value pairs + `prevPageID`/`nextPageID` sibling pointers) stored on fixed 4 KiB pages.
- **Tree Mutation Engine**: Point lookup, insert with recursive bottom-up splits and root creation, delete with underflow borrowing/merging, and forward/reverse leaf-chain range iterators.
- **Concurrent Latch Crabbing Manager**: Per-page reader/writer latches implementing top-down latch coupling (releasing safe parent latches early) and optimistic leaf-latch fast path.
- **WAL & Crash Recovery Engine**: Physical/physiological page-operation logging with LSNs, fuzzy checkpoints, and redo/undo recovery upon reopen.
- **Tree Integrity Verifier**: Offline/test validator asserting B+ Tree invariants across the entire disk file (sorted keys, key-range bounds, balanced depth, sibling pointer symmetry, zero orphan pages).

#### 8. Functional requirements
- Support durable `Get`, `Put`, `Delete`, `RangeScan(start, end)`, and atomic multi-key write transactions (`Begin`/`Commit`/`Abort`).
- Maintain strict B+ Tree structural invariants across arbitrary sequences of inserts, overwrites, and deletes (including emptying and refilling the tree).
- Support concurrent readers and writers safely via page latch crabbing.
- Recover to exact committed state after abrupt process termination (`SIGKILL`) during active writes and splits.

#### 9. Non-functional requirements
- Bounded memory usage governed strictly by buffer pool size even when dataset size exceeds buffer pool capacity by 10x.
- High node fanout (hundreds of keys per 4 KiB internal page) minimizing tree height (3–4 levels for millions of keys).
- Deterministic page integrity verified by the tree invariant checker after every stress/crash test.

#### 10. Implementation milestones
1. Single-threaded disk-backed B+ Tree (`Get`, `Put` with splits, `RangeScan` over leaf sibling pointers) + full tree invariant verifier.
2. Deletion with sibling redistribution/merging and root collapse + randomized model-checking test suite.
3. Concurrent page latch crabbing (pessimistic + optimistic read/write fast path) under multi-threaded stress.
4. WAL + checkpointing + `SIGKILL` crash-recovery verification harness.

#### 11. Related production technologies
- PostgreSQL B-Tree (`nbtree`), MySQL InnoDB clustered B+ Tree, SQLite B-Tree, BoltDB/bbolt, LMDB.

#### 12. Testing strategy
- Differential model-checking tests executing 100,000+ random `Put`/`Delete`/`Scan` operations against an in-memory `BTreeMap` oracle and running the disk-level tree invariant verifier after every batch.
- Small-page stress mode (for example, 128-byte pages / order 4) to force extreme split/merge/root-change cascades in milliseconds.
- Real subprocess `SIGKILL` crash-loop tests killing the engine mid-transaction and validating zero lost committed keys and zero torn pages on reopen.

#### 13. Benchmarking scenarios
- Random vs. sequential insert throughput (ops/sec) when dataset fits in buffer pool vs. 5x larger than buffer pool.
- Point lookup and 1,000-key range scan latency (p50/p99) across 1M keys.
- Concurrent reader/writer scalability across 1, 2, 4, and 8 threads (pessimistic vs. optimistic latch crabbing).

#### 14. Failure scenarios
- Process receives `SIGKILL` halfway through a multi-page B+ Tree split (half-written child + un-updated parent).
- Concurrent thread splits a child node while a range scanner follows leaf sibling pointers.
- Heavy sequential deletes leave 90% empty pages without merging/reclaiming free pages (space leak).
- Buffer pool smaller than tree height + split path causes pin exhaustion if latches/pins aren't released properly.

#### 15. Completion criteria
- Passes 100k-op randomized differential tests (including small-page order-4 torture mode) and invariant verification with zero failures.
- Survives 50+ consecutive `SIGKILL` crash-recovery cycles with zero committed data loss or corruption.
- Benchmarks document read/write/scan performance and latch-crabbing scaling.

#### 16. Related curriculum topics
- `STO-01`, `STO-02`, `STO-03`, `STO-04`, `STO-05`

#### 17. Senior-level interview questions
- Why do database indexes use B+ Trees (values only in leaves, linked leaves) instead of classic B-Trees or binary search trees?
- How does latch crabbing (coupling) determine when a parent node is "safe" to release during an insert or delete?
- Why is optimistic latch crabbing (read-latching down to the leaf, falling back to write-latching only when a split/merge is needed) dramatically faster than pessimistic write-latching?
- Why do B+ Trees suffer from higher write amplification on random writes than LSM Trees, and when do B+ Trees still win?

---

### 6.3 LSM Storage Engine

#### 1. Project description
A persistent, high-write-throughput Log-Structured Merge-Tree (LSM) key-value storage engine built from scratch—implementing WAL + concurrent MemTable (SkipList), immutable MemTable flushing, block-structured SSTables with sparse indexes and Bloom filters, multi-way merge iterators, MVCC snapshots, and background leveled/tiered compaction.

#### 2. Learning objectives
- Understand why LSM Trees convert random writes into sequential disk appends and where the cost moves (compaction write amplification, read amplification, tombstones, write stalls).
- Design binary SSTable formats (data blocks, prefix-compressed keys, index blocks, Bloom filter blocks, footer) and atomic `MANIFEST` version tracking.
- Implement leveled compaction, tombstone garbage collection, and snapshot-consistent multi-source range iteration.

#### 3. Repository location
`06-storage/lsm-storage-engine/`

#### 4. Prerequisites
- [Storage Toolkit](#61-storage-toolkit), [B+ Tree Storage Engine](#62-b-tree-storage-engine) (for direct empirical comparison).
- Study `STO-01`, `STO-02`, `STO-03`, `STO-06`, `STO-07` in [CURRICULUM.md](CURRICULUM.md).

#### 5. Recommended programming language
**Rust** (primary; compare directly against `mini-lsm` / RocksDB concepts) or **Go**.

#### 6. Difficulty level
Advanced

#### 7. Internal components
- **Write Path (WAL + MemTable)**: Append-only WAL paired with an ordered concurrent SkipList MemTable; freezes to immutable MemTable upon crossing size threshold (e.g., 4–64 MiB).
- **SSTable Builder & Reader**: Immutable sorted table files divided into 4 KiB data blocks with key prefix compression, CRC32C block checksums, block cache, sparse index block, per-SSTable Bloom filter, and fixed-size footer.
- **Manifest & Version Set**: Atomic version ledger (`MANIFEST` + `CURRENT`) recording active SSTable files per level so crashes during flush or compaction never leave partial/dangling state.
- **Compaction Engine**: Background L0→L1 and leveled compaction (plus configurable size-tiered mode for comparison), merging sorted runs, dropping overwritten keys, and reclaiming tombstones only at the bottommost level without active older snapshots.
- **Snapshot & Merge Iterator**: Sequence-number-based MVCC point-in-time reads (`(userKey, seqNum)`) using a min-heap merging iterator across active MemTable, immutable MemTables, overlapping L0 SSTables, and L1..Ln SSTables.

#### 8. Functional requirements
- Support durable `Put`, `Delete` (tombstone), `Get`, `Scan(start, end)`, `WriteBatch`, and consistent read `Snapshot`s.
- Flush frozen MemTables asynchronously to L0 SSTables and compact levels automatically in the background with write-stall backpressure if L0 grows too deep.
- Skip irrelevant SSTables during point lookups via key-range fence pointers and Bloom filters.
- Recover full committed state cleanly from `MANIFEST` + active WALs after crash, cleaning up orphaned temp SSTable files.

#### 9. Non-functional requirements
- Measurably track Write Amplification (WA), Read Amplification (RA), and Space Amplification (SA) during workloads.
- Zero lost keys or resurrected deleted keys across flushes, compactions, and snapshots.
- Bounded read latency via Bloom filters (< 1% false-positive rate) and block caching.

#### 10. Implementation milestones
1. WAL + SkipList MemTable + SSTable builder/reader (4 KiB blocks, sparse index, CRC32C, footer) + single-level flush.
2. Bloom filters, block cache, `MANIFEST` recovery, and multi-way merge iterator across MemTables + multiple SSTables.
3. Background Leveled Compaction with safe tombstone dropping and write-stall throttling.
4. MVCC sequence-number snapshots + side-by-side benchmark against your [B+ Tree Storage Engine](#62-b-tree-storage-engine).

#### 11. Related production technologies
- RocksDB, LevelDB, Pebble (CockroachDB), Apache Cassandra storage engine, BadgerDB, ScyllaDB.

#### 12. Testing strategy
- Differential model-checking tests across tens of thousands of random puts, overwrites, deletes, range scans, and open snapshots while background flushes and compactions run continuously.
- Subprocess `SIGKILL` crash tests interrupting active MemTable flushes and compactions to prove `MANIFEST` atomicity and zero tombstone resurrection.
- Bloom filter false-positive rate verification and SSTable bit-rot checksum tests.

#### 13. Benchmarking scenarios
- Random write throughput, point lookup (present vs. absent keys with and without Bloom filters), and range scan throughput compared directly against your [B+ Tree Storage Engine](#62-b-tree-storage-engine).
- Measured Write Amplification, Read Amplification, and Space Amplification comparing Tiered vs. Leveled compaction over 10x dataset overwrite.

#### 14. Failure scenarios
- Tombstone dropped prematurely during L1→L2 compaction while an older version of the key still lives in L3 (deleted key resurrects!).
- Crash occurs halfway through writing a compacted SSTable (orphan `.tmp` file must be ignored/cleaned up; old SSTables remain intact until `MANIFEST` commits).
- Fast writers outpace compaction causing L0 file explosion and unbounded read amplification (write-stall backpressure must kick in).
- Long-lived open read snapshot pins old versions so compaction must retain older sequence numbers until the snapshot closes.

#### 15. Completion criteria
- Passes randomized differential tests with active concurrent compaction, snapshots, and `SIGKILL` crash recovery.
- Bloom filter benchmark proves drastic I/O reduction on non-existent key lookups.
- Comparative report contrasts B+ Tree vs. LSM performance and WA/RA/SA trade-offs using your own engines.

#### 16. Related curriculum topics
- `STO-01`, `STO-02`, `STO-03`, `STO-06`, `STO-07`

#### 17. Senior-level interview questions
- Why can dropping a deletion tombstone during non-bottommost compaction cause deleted data to silently resurrect?
- How do Bloom filters optimize negative point lookups in an LSM Tree, and why can't standard Bloom filters help arbitrary range scans?
- Compare Size-Tiered vs. Leveled compaction across Write Amplification, Read Amplification, and Space Amplification.
- What causes LSM write stalls, and how do production engines like RocksDB mitigate sudden latency cliffs?

---

### 6.4 Full-Text Index Engine

#### 1. Project description
A disk-backed full-text search and inverted-index engine implementing a configurable text analysis pipeline, delta/varint-compressed postings lists with skip pointers, Okapi BM25 ranking, Boolean and positional phrase queries, WAND/Block-Max pruning, and Lucene-style immutable segments with background merging.

#### 2. Learning objectives
- Understand how search engines transform raw text into compact, disk-friendly inverted indexes and evaluate ranked queries in milliseconds.
- Implement delta-encoded variable-byte postings compression, positional intersections for phrase queries, and Okapi BM25 scoring.
- Understand Lucene's immutable segment architecture, live-doc deletion bitsets, and near-real-time (NRT) segment refresh/merging.

#### 3. Repository location
`06-storage/full-text-index-engine/`

#### 4. Prerequisites
- [Storage Toolkit](#61-storage-toolkit), [LSM Storage Engine](#63-lsm-storage-engine) (shares immutable-segment merging concepts).
- Study `STO-02`, `STO-08`, `STO-09` in [CURRICULUM.md](CURRICULUM.md).

#### 5. Recommended programming language
**Rust** (primary; tight bit/byte compression loops and fast posting intersection) or **Go**.

#### 6. Difficulty level
Advanced

#### 7. Internal components
- **Text Analysis Pipeline**: Unicode-aware tokenizer, lowercasing/ASCII folding, configurable stop-word filter, and Porter/Snowball stemmer preserving token positions.
- **Compressed Inverted Index Codec**: Term dictionary (sorted prefix table or FST) pointing to delta-encoded varint postings lists (`docID`, term frequency `tf`, and positional offsets) with skip lists for fast `advance(targetDocID)`.
- **Segment Writer & Merger**: In-memory indexing buffer flushing immutable disk segments, per-segment deletion bitsets (supporting updates as delete + insert), and tiered background segment merger.
- **Query Parser & Executor**: Boolean (`AND`/`OR`/`NOT`), exact/sloppy phrase queries (using positional postings), prefix queries, and top-K Document-at-a-Time (DAAT) execution.
- **BM25 Scorer & WAND Pruner**: Okapi BM25 ($k_1$, $b$, average field length, IDF) with max-score metadata enabling WAND / Block-Max WAND early termination on top-K queries.

#### 8. Functional requirements
- Index, update, delete, and search multi-field JSON/text documents persisted across immutable disk segments.
- Support Boolean (`AND`/`OR`/`NOT`), phrase (`"exact phrase"` and slop distance), and prefix queries returning top-K BM25-ranked results with field-length normalization.
- Reflect updates and deletes immediately after near-real-time segment refresh while compacting deleted docs during background segment merges.
- Persist indexes cleanly to disk and reopen them without re-indexing.

#### 9. Non-functional requirements
- Postings compression ratio meaningfully smaller than raw 32-bit docID arrays (measured and verified).
- Top-K disjunction queries over 100k+ real text documents execute in low single-digit milliseconds using WAND/Block-Max pruning.
- Deterministic identical top-K scoring between exhaustive DAAT evaluation and WAND-pruned evaluation.

#### 10. Implementation milestones
1. Text analyzer + in-memory inverted index + Okapi BM25 scorer tested against reference test corpus.
2. Immutable disk segment format with delta+varint postings compression, skip pointers, and deletion bitsets.
3. Boolean + positional phrase query evaluator + WAND / Block-Max WAND top-K pruning verified for exact score equivalence against exhaustive evaluation.
4. Background tiered segment merging + real-world corpus benchmark (e.g., Wikipedia abstract dump / 100k+ documents).

#### 11. Related production technologies
- Apache Lucene, Elasticsearch, OpenSearch, Tantivy (Rust), Bleve (Go), Meilisearch.

#### 12. Testing strategy
- Equivalence oracle tests verifying WAND-pruned top-K results match exhaustive BM25 scoring 100% across hundreds of random multi-term queries.
- Unit tests for analyzer edge cases (Unicode, punctuation, stemming, position gaps), varint/delta round-trips, skip-pointer advancement, and phrase slop matching.
- Concurrent indexing + segment refresh + merge + search stress tests ensuring deleted documents never leak into search results.

#### 13. Benchmarking scenarios
- Index size on disk (raw JSON vs. uncompressed postings vs. delta+varint compressed segments) on 100k+ real documents.
- Query latency (p50/p99) for 2-word and 5-word `OR`/`AND`/phrase queries comparing exhaustive DAAT vs. WAND / Block-Max WAND.
- Indexing throughput (docs/sec and MB/sec) across varying flush buffer sizes.

#### 14. Failure scenarios
- Indexing process crashes mid-segment-merge (old segments remain active in commit manifest; incomplete merged segment cleaned up).
- High-frequency single-document updates create excessive tiny segments and tombstone bloat (tiered merger must coalesce and bound segment count).
- Very common stopword/high-frequency term in a multi-word `AND` or `OR` query (skip pointers and WAND must avoid scanning millions of postings needlessly).
- Empty query, single-character prefix explosion, or malformed query syntax (graceful validation with bounded expansion).

#### 15. Completion criteria
- Indexes 100k+ real text documents into persistent compressed segments and serves ranked Boolean + phrase queries accurately.
- WAND pruning passes 100% equivalence checks against exhaustive BM25 and demonstrates measurable latency speedup in benchmarks.
- Deletion bitsets, segment refresh, and crash-safe segment merging pass all tests.

#### 16. Related curriculum topics
- `STO-02`, `STO-08`, `STO-09`, `STO-01`

#### 17. Senior-level interview questions
- Why do Lucene and Tantivy use immutable segments with deletion bitsets instead of updating postings lists in place?
- How does delta encoding combined with varint/bit-packing compress postings lists, and why do skip lists pair naturally with it?
- Explain the intuition behind BM25's term-frequency saturation ($k_1$) and document-length normalization ($b$) compared to raw TF-IDF.
- How does Block-Max WAND skip entire blocks of postings without missing any true top-K document?

---

## Phase 7 — Messaging Systems

### 7.1 Message Broker

#### 1. Project description
A standalone networked queue and pub/sub message broker implementing topic/wildcard routing, durable message storage, consumer prefetch/credit flow control, explicit ACK/NACK with visibility/lease timeouts, redelivery backoff, and dead-letter queues (DLQ).

#### 2. Learning objectives
- Understand push vs. pull delivery mechanics, consumer prefetch windows, and broker-side backpressure.
- Implement at-least-once delivery with visibility timeouts, duplicate-tolerant redelivery, poison-pill detection, and dead-letter routing.
- Handle slow consumers, abrupt client disconnects, and broker restart durability cleanly over a custom binary TCP protocol.

#### 3. Repository location
`07-messaging/message-broker/`

#### 4. Prerequisites
- [Network Toolkit](#11-network-toolkit), [Concurrency Toolkit](#21-concurrency-toolkit), [Storage Toolkit](#61-storage-toolkit).
- Study `MSG-01`, `MSG-02`, `MSG-03` in [CURRICULUM.md](CURRICULUM.md).

#### 5. Recommended programming language
**Go** (primary; clean TCP protocol multiplexing, concurrent queue dispatchers, durable WAL) or **Rust**.

#### 6. Difficulty level
Advanced

#### 7. Internal components
- **Framed TCP Wire Protocol**: Multiplexed binary client/broker protocol (`PUBLISH`, `SUBSCRIBE`, `PULL`, `ACK`, `NACK`, `HEARTBEAT`, `CREDIT`).
- **Exchange & Topic Router**: Direct queue bindings and hierarchical wildcard topic matching (`orders.*`, `orders.#`) fanning out to bound queues.
- **Durable Queue Store**: Append-only segmented WAL + compaction/checkpointing ensuring persistent messages survive broker restart.
- **In-Flight Lease & Visibility Manager**: Tracks unacknowledged messages per consumer with prefetch/credit caps, lease expiration timer wheel, and immediate requeue on consumer disconnect.
- **Retry & Dead-Letter Controller**: Tracks `deliveryCount`, routes NACKed/expired messages through delayed retry queues, and moves poison pills exceeding `maxDeliveries` to a configured DLQ.

#### 8. Functional requirements
- Publish messages to queues or topic exchanges with optional durable persistence (`fsync` / group-commit ACK to producer).
- Dispatch to competing consumers with per-consumer prefetch limits and explicit `ACK`/`NACK`/`EXTEND_LEASE`.
- Requeue unacknowledged messages automatically upon visibility timeout or consumer TCP disconnect.
- Route repeatedly failing poison-pill messages to a Dead-Letter Queue with failure metadata and support DLQ replay.

#### 9. Non-functional requirements
- Bounded memory under slow consumers (prefetch credit caps + spill/read-from-disk queue storage).
- Zero message loss for producer-acknowledged durable messages across broker restarts.
- Fair round-robin/credit-based dispatch across competing consumers so one fast consumer doesn't starve or one slow consumer doesn't stall a queue.

#### 10. Implementation milestones
1. Binary TCP broker protocol + in-memory queues + topic wildcard exchange routing + competing consumer dispatch.
2. Consumer prefetch credits, explicit ACK/NACK, visibility timeout redelivery, and disconnect requeue.
3. Durable WAL-backed queue persistence with crash recovery and producer confirm ACKs.
4. Delayed retry backoff + Dead-Letter Queue routing + end-to-end fault/throughput benchmarks.

#### 11. Related production technologies
- RabbitMQ, NATS JetStream, Amazon SQS, NSQ, ActiveMQ Artemis.

#### 12. Testing strategy
- End-to-end multi-client tests covering topic wildcard fanout, competing consumers, prefetch enforcement, consumer crash mid-processing (requeue), and poison-pill DLQ routing.
- Subprocess broker `SIGKILL` crash tests verifying every producer-ACKed durable message is recovered and delivered at least once after restart.
- Race detector runs under heavy concurrent publishers and consumers.

#### 13. Benchmarking scenarios
- End-to-end publish → deliver → ACK throughput (msgs/sec) and p99 latency comparing transient vs. durable group-commit persistence.
- Slow-consumer isolation test verifying one stalled consumer on Queue A does not degrade throughput on Queue B.

#### 14. Failure scenarios
- Consumer crashes (`SIGKILL` / TCP `RST`) while holding 50 unacknowledged prefetched messages (all 50 must promptly requeue for healthy consumers).
- Poison-pill message crashes every consumer that receives it (without `maxDeliveries` + DLQ, it infinite-loops and halts the queue).
- Consumer takes longer than visibility timeout to finish a valid job, then sends a stale `ACK` after redelivery already occurred (broker must reject/ignore stale delivery token).
- Producer floods a queue whose consumers are offline (broker must persist to disk without OOMing).

#### 15. Completion criteria
- All protocol, routing, visibility-timeout, poison-pill DLQ, and broker-crash durability tests pass cleanly under `-race`.
- Benchmarks document transient vs. durable throughput and latency percentiles.

#### 16. Related curriculum topics
- `MSG-01`, `MSG-02`, `MSG-03`, `NET-01`, `STO-03`

#### 17. Senior-level interview questions
- Why is a consumer prefetch count too small harmful to throughput, and too large harmful to fairness and tail latency?
- How do visibility timeouts interact with long-running jobs, and how do delivery tokens prevent a slow consumer from ACKing another consumer's redelivery?
- Why is true "exactly-once delivery" impossible over an unreliable network, and what must producers and consumers do to achieve effectively-once processing?
- How does a traditional queue broker (RabbitMQ/SQS) differ structurally from an append-only log broker (Kafka)?

---

### 7.2 Event Persistence Engine

#### 1. Project description
A Kafka/EventStore-inspired durable, partitioned, append-only commit log and event store supporting segmented log files, sparse offset and timestamp indexes, zero-copy reads, consumer groups with offset tracking and replay, stream-level optimistic concurrency for event sourcing, and size/time retention plus key-based log compaction.

#### 2. Learning objectives
- Master the internals of partitioned append-only logs: rolling segments, sparse `.index`/`.timeindex` binary search, and sequential disk I/O efficiency.
- Implement both Kafka-style partitioned topic consumption (consumer groups, partition assignment, offset commits, replay) and EventStore-style entity stream optimistic concurrency (`ExpectedVersion`).
- Implement background retention pruning and key-based log compaction without blocking active appends or readers.

#### 3. Repository location
`07-messaging/event-persistence-engine/`

#### 4. Prerequisites
- [Storage Toolkit](#61-storage-toolkit), [Message Broker](#71-message-broker).
- Study `MSG-04`, `MSG-05`, `MSG-06`, `STO-01`, `STO-02` in [CURRICULUM.md](CURRICULUM.md).

#### 5. Recommended programming language
**Go** or **Rust** (direct file offsets, `sendfile`/zero-copy reads, binary index codecs, concurrent partition actors).

#### 6. Difficulty level
Advanced

#### 7. Internal components
- **Partitioned Segmented Log**: Per-partition rolling `.log` segment files with monotonic offsets, batch record framing (CRC32C, timestamp, key, value, headers), and active segment rolling by size/age.
- **Sparse Offset & Time Indexes**: Memory-mapped or binary-searched `.index` (`relativeOffset -> bytePos`) and `.timeindex` (`timestamp -> relativeOffset`) files enabling O(log N) seek to any historical offset or timestamp.
- **Consumer Group & Offset Coordinator**: Tracks group memberships, sticky/range partition assignment, committed offsets (stored in an internal compacted `__consumer_offsets` topic), consumer lag calculation, and offset seek/replay.
- **Event-Sourcing Stream Layer**: Entity-stream optimistic concurrency check (`Any`, `NoStream`, `Exact(version)`), global ordered catch-up subscriptions, and snapshot markers.
- **Retention & Log Compaction Worker**: Deletes expired closed segments by age/size and compacts keyed topics by retaining only the latest record per key (and cleaning tombstones after grace period).

#### 8. Functional requirements
- Append single records and record batches to partitioned topics with durable offset assignment and CRC32C integrity.
- Read sequentially from any offset or seek by timestamp using sparse indexes, supporting multiple independent consumer groups at different offsets (including full historical replay).
- Enforce optimistic concurrency (`ExpectedVersion`) on entity-stream appends so conflicting concurrent writers fail cleanly.
- Run time/size retention cleanup and key-based log compaction cleanly on closed segments while readers and writers stay online.

#### 9. Non-functional requirements
- Sequential append and sequential read throughput approaching disk/OS page cache limits via batched writes and zero-copy reads where applicable.
- O(log N) seek latency to arbitrary offsets in multi-gigabyte partitioned logs.
- Crash-safe recovery rebuilding truncated active segment tails and missing/corrupted `.index` files directly from `.log` files.

#### 10. Implementation milestones
1. Segmented append-only log + sparse `.index` and `.timeindex` + CRC32C batch framing + crash tail truncation and index rebuild.
2. Partitioned topics + networked producer/consumer protocol + independent consumer offset replay.
3. Consumer group coordinator (heartbeat, partition assignment, rebalancing, committed offsets, lag metrics).
4. Event-sourcing optimistic concurrency (`ExpectedVersion`) + background retention and key-based log compaction.

#### 11. Related production technologies
- Apache Kafka, Redpanda, Apache BookKeeper, EventStoreDB (Kurrent), NATS JetStream Streams.

#### 12. Testing strategy
- Crash-recovery tests truncating active `.log` segments and deleting `.index` files mid-write, asserting automatic clean index reconstruction and exact offset continuity on reopen.
- Concurrency tests verifying optimistic concurrency (`ExpectedVersion`) under 50 competing writers to the same entity stream (exactly one wins per version).
- Consumer group rebalance tests adding/removing/killing consumers while asserting every partition remains assigned to exactly one member and zero offsets are skipped.
- Log compaction correctness tests verifying latest value per key and tombstone removal semantics.

#### 13. Benchmarking scenarios
- Batched append throughput (MB/s and records/sec) across batch sizes (1, 16, 128, 1024 records) and fsync policies.
- Historical offset seek latency and sequential catch-up replay throughput over a 1 GiB multi-segment partition.
- Impact of active background log compaction on live producer p99 latency.

#### 14. Failure scenarios
- Crash leaves an unindexed or partially written batch at the tail of the active `.log` segment (recovery must validate CRC, truncate partial tail, and rebuild sparse index).
- Slow consumer tries to read an offset whose segment was already deleted by retention (`OffsetOutOfRange` handled cleanly with configurable reset policy).
- Consumer dies mid-batch before committing offsets; group rebalances partition to another member (at-least-once replay from last committed offset).
- Concurrent appends to the same event-sourced aggregate pass the same `ExpectedVersion` (must reject stale writer deterministically).

#### 15. Completion criteria
- Multi-segment log, sparse offset/time indexes, consumer groups, optimistic stream concurrency, retention, and log compaction all pass automated and crash-recovery tests.
- Index rebuild from raw `.log` files works cleanly after deleting all `.index` files.
- Benchmarks document append throughput, replay throughput, and compaction overhead.

#### 16. Related curriculum topics
- `MSG-02`, `MSG-04`, `MSG-05`, `MSG-06`, `STO-01`, `STO-02`

#### 17. Senior-level interview questions
- How do sparse offset indexes let Kafka seek to an arbitrary offset in a multi-gigabyte log without keeping every record offset in RAM?
- Why does Kafka achieve high throughput even with spinning disks or commodity SSDs (sequential I/O, batching, OS page cache, `sendfile` zero-copy)?
- How does incremental cooperative rebalancing avoid stop-the-world pauses in consumer groups?
- How does key-based log compaction work, and why must tombstones stay in the log for a grace window before deletion?

---

### 7.3 Stream Processor

#### 1. Project description
A stateful, event-time stream processing engine consuming partitioned streams from [Event Persistence Engine](#72-event-persistence-engine) (or pluggable sources), implementing DAG operator pipelines (`map`, `filter`, `keyBy`, `aggregate`, `join`), event-time watermarks, tumbling/sliding/session windows, late-data handling, embedded local state stores, Chandy-Lamport-style checkpoint barriers, and backpressure.

#### 2. Learning objectives
- Understand why processing time fails on out-of-order and replayed streams, and how event time + watermarks + allowed lateness solve it.
- Implement windowed stateful aggregations (tumbling, sliding, session) backed by persistent local state stores (reusing concepts from Phase 6).
- Implement asynchronous checkpoint barriers coordinating source offsets and local operator state for fault-tolerant recovery.

#### 3. Repository location
`07-messaging/stream-processor/`

#### 4. Prerequisites
- [Event Persistence Engine](#72-event-persistence-engine), [Execution Engine](#22-execution-engine), [LSM Storage Engine](#63-lsm-storage-engine) (for embedded state concepts).
- Study `MSG-07`, `MSG-08`, `MSG-02`, `CON-08` in [CURRICULUM.md](CURRICULUM.md).

#### 5. Recommended programming language
**Go** or **Rust** (bounded channel backpressure, clean operator traits/interfaces, embedded persistent state).

#### 6. Difficulty level
Advanced

#### 7. Internal components
- **Stream Topology & Operator Runtime**: Composable DAG of stateless (`Map`, `Filter`, `FlatMap`) and keyed stateful (`KeyBy`, `Reduce`, `WindowAggregate`, `WindowJoin`) operators connected by bounded backpressured channels.
- **Event-Time & Watermark Engine**: Per-partition watermark generators (bounded-out-of-orderness heuristic), multi-input watermark alignment (`min` across upstream partitions), and idle-partition handling.
- **Window Assigner & Trigger Engine**: Tumbling, sliding/hopping, and gap-based session windows with dynamic session merging, watermark-driven triggers, allowed lateness updates, and late-event side output.
- **Partitioned Local State Store**: Keyed value/window state backed by an in-memory + disk-persisted snapshotable store (checkpointed to durable storage).
- **Checkpoint Barrier Coordinator**: Injects periodic checkpoint barriers into sources, aligns barriers across multi-input operators (Chandy-Lamport style), snapshots operator state + source offsets atomically, and restores cleanly on crash.

#### 8. Functional requirements
- Execute a multi-stage keyed stream pipeline consuming partitioned event streams and emitting windowed aggregates to output sinks.
- Correctly compute tumbling, sliding, and merging session windows strictly by **event time**, even when events arrive out of order or during historical backfill replay.
- Emit late events past `watermark - allowedLateness` to a dedicated side output without corrupting finalized windows.
- Recover from operator/process crash by restoring the latest complete checkpoint (source offsets + local operator state) and replaying without state corruption.

#### 9. Non-functional requirements
- Credit/bounded-channel backpressure propagating smoothly from slow sinks back to sources without unbounded memory growth.
- Bounded window state memory via deterministic state expiration after `windowEnd + allowedLateness`.
- Deterministic output on identical out-of-order event sequences regardless of wall-clock replay speed.

#### 10. Implementation milestones
1. Bounded-channel operator DAG runtime (`Source -> Map/Filter -> KeyBy -> Sink`) with backpressure verification.
2. Event-time watermarks, tumbling/sliding/session windows (including out-of-order session merging), and late-data side outputs.
3. Persistent keyed local state store + windowed stream-stream join.
4. Chandy-Lamport barrier checkpointing + crash/restore verification proving exact state recovery across restarts.

#### 11. Related production technologies
- Apache Flink, Kafka Streams, RisingWave, Arroyo, Bytewax, Apache Beam / Google Dataflow.

#### 12. Testing strategy
- Deterministic virtual-time unit tests feeding crafted out-of-order event sequences, idle partitions, session-merge bridges, and late events, asserting exact window emissions and side outputs.
- Replay determinism test: run the same historical partitioned log at 1x real-time vs. 100x backfill speed and assert byte-identical windowed outputs.
- Fault-injection crash test killing the processor mid-stream, restarting from the latest checkpoint, and asserting exact final aggregate equivalence against a non-crashing reference run.

#### 13. Benchmarking scenarios
- Sustained events/sec and end-to-end event-to-emit latency across stateless vs. keyed tumbling-window aggregation.
- Checkpoint duration and latency impact under growing local state size (10k, 100k, 1M active keys).
- Backpressure behavior when sink throughput drops 10x (memory must remain flat while source consumption throttles).

#### 14. Failure scenarios
- One upstream partition goes completely idle while other partitions advance (without idle-source watermark handling, global watermark freezes forever and no windows fire).
- Out-of-order event arrives bridging two separate session windows into one merged session before the watermark passes.
- Process crashes after checkpoint #4 succeeded while checkpoint #5 is half-written (recovery must cleanly load checkpoint #4 and rewind source offsets).
- Extremely skewed hot key routes 80% of events to one operator shard (backpressure + skew telemetry visibility).

#### 15. Completion criteria
- Tumbling, sliding, session (with merging), watermarks, allowed lateness, and side outputs pass all deterministic out-of-order tests.
- Crash-recovery checkpoint test reproduces identical final aggregates compared to an uninterrupted baseline run.
- Replay determinism test proves identical results at real-time vs. fast backfill speeds.

#### 16. Related curriculum topics
- `MSG-02`, `MSG-05`, `MSG-07`, `MSG-08`, `CON-08`, `STO-06`

#### 17. Senior-level interview questions
- Why does using wall-clock processing time break historical stream replay, and how do event-time watermarks solve it?
- What happens to a multi-input operator's watermark if one upstream partition stops receiving events, and how do engines handle idle partitions?
- Explain how Chandy-Lamport / Flink asynchronous checkpoint barriers capture a consistent global snapshot without stopping the entire pipeline.
- What is the trade-off between aligned vs. unaligned checkpoints under heavy backpressure?

---

## Future Phases (To Be Designed Later)

Phases beyond Phase 7 will be specified in detail once core single-node and foundational infrastructure mastery is established:

- **Phase 8 — Observability**: Metrics TSDB engine, structured log aggregation pipeline, distributed tracing collector, and profiling instrumentation.
- **Phase 9 — Distributed Systems**: Raft consensus engine, replicated key-value store, SWIM gossip failure detector, distributed lock/lease coordinator, and linearizability checker.
- **Phase 10 — Scheduling & Workflow Engines**: Distributed cron/timer service, durable DAG workflow orchestrator, and lease-based job queue.
- **Phase 11 — Orchestration & Isolation**: Linux namespace/cgroup container runtime lab, service discovery control plane, and declarative reconciliation loop.
- **Phase 12 — Complete Backend Applications (`Complete Systems`)**: Production-grade end-to-end applications integrating multiple **Independent Projects** from earlier Phases across Networking, Concurrency, Caching, Backend Components, Databases, Storage, Messaging, and Observability.

