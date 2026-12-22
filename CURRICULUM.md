# Engineering Curriculum

This curriculum organizes the **Theoretical Subjects** studied in Ground Zero. Every topic here is conceptual—covering protocols, kernel interfaces, hardware realities, invariants, and primary sources—and carries a stable ID referenced by the **Independent Projects** in [ROADMAP.md](ROADMAP.md).

> **Scope note**: General computer science foundations and classic algorithms are studied in a separate repository. Only systems-specific data structures and mechanisms (such as slotted pages, B+ Tree latch coupling, LSM compaction, and inverted postings compression) appear here.

---

## Domain 1 — Networking (`NET`)

### `NET-01`: OS Socket API, File Descriptors, and Kernel Network Stack
- **Core concepts**: Berkeley sockets (`socket`, `bind`, `listen`, `accept`, `connect`, `read`/`write`, `shutdown`, `close`), `SYN` and `accept` listen backlogs, kernel send/receive buffers (`SO_SNDBUF`, `SO_RCVBUF`), `SO_REUSEADDR`/`SO_REUSEPORT`, `TIME_WAIT`, and zero-copy transfers (`sendfile`, `splice`).
- **Primary sources**: W. Richard Stevens, *UNIX Network Programming, Vol. 1*; Linux man pages (`socket(7)`, `tcp(7)`, `ip(7)`).

### `NET-02`: TCP State Machine, Flow Control, Congestion Control, and Head-of-Line Blocking
- **Core concepts**: 3-way handshake, sequence/ACK numbers, sliding receive window, Nagle's algorithm vs. delayed ACK (`TCP_NODELAY`), slow start, congestion avoidance, fast retransmit/recovery (Reno, CUBIC, BBR), graceful half-close vs. `RST`, keepalive probes, and transport-level head-of-line blocking.
- **Primary sources**: RFC 9293 (*Transmission Control Protocol*), RFC 5681 (*TCP Congestion Control*).

### `NET-03`: UDP, Datagram Framing, MTU, Path MTU Discovery, and Fragmentation
- **Core concepts**: Connectionless datagrams, message boundary preservation, IPv4/IPv6 MTU limits, fragmentation hazards, Path MTU Discovery (PMTUD), UDP checksums, and building custom reliability/timeouts above UDP.
- **Primary sources**: RFC 768 (*User Datagram Protocol*), RFC 8085 (*UDP Usage Guidelines*).

### `NET-04`: I/O Multiplexing (`epoll`, `kqueue`, `io_uring`) and Event-Driven Network Loops
- **Core concepts**: Blocking vs. non-blocking sockets (`O_NONBLOCK`, `EAGAIN`/`EWOULDBLOCK`), level-triggered vs. edge-triggered readiness notifications, `select`/`poll` scaling limits, `epoll` and `kqueue` internals, completion-based I/O (`io_uring`), and Reactor vs. Proactor architectures.
- **Primary sources**: Linux `epoll(7)` and `io_uring(7)` man pages; FreeBSD `kqueue(2)` man page.

### `NET-05`: TLS 1.3 Handshake, Record Layer, Certificates, and ALPN
- **Core concepts**: Symmetric vs. asymmetric cryptography in TLS, ECDHE key exchange, 1-RTT handshake, AEAD ciphers, X.509 certificate chains, SNI, ALPN protocol negotiation, session resumption, and TLS termination trade-offs.
- **Primary sources**: RFC 8446 (*The Transport Layer Security Protocol Version 1.3*), RFC 7301 (*ALPN*).

### `NET-06`: HTTP/1.1 Wire Protocol, Persistent Connections, Chunked Encoding, and Request Smuggling
- **Core concepts**: Request/status line parsing, header canonicalization, `Content-Length` vs. `Transfer-Encoding: chunked`, trailers, keep-alive connection reuse, pipelining hazards, streaming bodies, and `CL.TE` / `TE.CL` request smuggling defenses.
- **Primary sources**: RFC 9110 (*HTTP Semantics*), RFC 9112 (*HTTP/1.1*).

### `NET-07`: HTTP/2 Binary Framing, Stream Multiplexing, HPACK, and Flow Control
- **Core concepts**: Binary frames (`HEADERS`, `DATA`, `SETTINGS`, `WINDOW_UPDATE`, `RST_STREAM`, `GOAWAY`), stream state machine, multiplexing over one TCP connection, HPACK header compression and dynamic table bounds, per-stream and connection flow control, and HTTP/2 rapid reset / flood defenses.
- **Primary sources**: RFC 9113 (*HTTP/2*), RFC 7541 (*HPACK*).

### `NET-08`: DNS Wire Format, Recursive vs. Iterative Resolution, Caching/TTL, DNSSEC, and Name Compression
- **Core concepts**: 12-byte DNS header, question/answer/authority/additional sections, label encoding and pointer compression (including cycle attacks), record types (`A`, `AAAA`, `CNAME`, `NS`, `MX`, `TXT`, `SOA`, `SRV`), root hints, glue records, iterative resolution, negative caching (`NXDOMAIN` / SOA minimum TTL), UDP truncation (`TC`) and TCP fallback, and DNSSEC chain of trust.
- **Primary sources**: RFC 1034, RFC 1035 (*Domain Names*), RFC 2308 (*Negative Caching*), RFC 6891 (*EDNS(0)*).

---

## Domain 2 — Concurrency (`CON`)

### `CON-01`: OS Threads, Processes, Context Switching, and Kernel Schedulers
- **Core concepts**: Address spaces vs. threads of execution, kernel vs. user stacks, thread control blocks, context switch costs (registers, TLB, cache pollution), preemptive scheduling (Linux CFS/EEVDF), thread affinity, and signal handling in multithreaded processes.
- **Primary sources**: Remzi & Andrea Arpaci-Dusseau, *Operating Systems: Three Easy Pieces* (Concurrency chapters); POSIX `pthreads(7)`.

### `CON-02`: Memory Models, CPU Caches, Cache Coherence (MESI), False Sharing, and Memory Ordering
- **Core concepts**: L1/L2/L3 cache hierarchy, cache lines (64 bytes), MESI/MOESI coherence protocols, store buffers, invalidation queues, false sharing and padding, compiler vs. hardware reordering, and memory ordering guarantees (`Relaxed`, `Acquire`/`Release`, `SeqCst`).
- **Primary sources**: Ulrich Drepper, *What Every Programmer Should Know About Memory*; Mara Bos, *Rust Atomics and Locks*; C11/C++11 Memory Model specification.

### `CON-03`: Synchronization Primitives: Mutexes, Futexes, Spinlocks, Read-Write Locks, Condition Variables, and Semaphores
- **Core concepts**: User-space fast paths vs. kernel sleep/wake (`futex`), spinning vs. parking, spurious wakeups and predicate loops in condition variables, reader/writer starvation, fair (ticket/MCS) locks, barriers, and counting semaphores.
- **Primary sources**: Ulrich Drepper, *Futexes Are Tricky*; Arpaci-Dusseau, *OSTEP* (Locks & Condition Variables).

### `CON-04`: Lock-Free Programming, Atomic CAS/LL-SC, ABA Problem, and Memory Reclamation
- **Core concepts**: Lock-free vs. wait-free progress guarantees, Compare-And-Swap (`CAS`) loops, Fetch-And-Add, ring buffers (SPSC/MPMC), the ABA problem (tagged pointers), and safe memory reclamation (epoch-based reclamation, hazard pointers).
- **Primary sources**: Maurice Herlihy & Nir Shavit, *The Art of Multiprocessor Programming*; Mara Bos, *Rust Atomics and Locks*.

### `CON-05`: Concurrency Hazards: Deadlocks, Livelocks, Priority Inversion, Starvation, and Data Races
- **Core concepts**: Coffman's four deadlock conditions, lock-ordering hierarchies, livelock under aggressive backoff, priority inversion and priority inheritance, fairness/starvation, and race detection tooling (`-race`, ThreadSanitizer, Loom).
- **Primary sources**: *OSTEP* (Common Concurrency Problems); Go Memory Model & Race Detector documentation.

### `CON-06`: Structured Concurrency, Cancellation Propagation, Context Trees, and Graceful Shutdown
- **Core concepts**: Scoped task lifetimes, cancellation trees, deadline propagation, cooperative cancellation, draining in-flight work on shutdown signals, and preventing goroutine/thread leaks.
- **Primary sources**: Nathaniel J. Smith, *Notes on Structured Concurrency*; Go `context` package design docs.

### `CON-07`: Work Scheduling Models: Thread-per-Request, Fixed Thread Pools, Work-Stealing Queues, and M:N Runtime Schedulers
- **Core concepts**: Queue contention in centralized pools, Chase-Lev work-stealing deques, local vs. global run queues, M:N cooperative/preemptive schedulers (Go GMP model, Tokio work-stealing runtime), blocking-syscall handoff, and tail-latency impact of queueing discipline (FIFO vs. LIFO).
- **Primary sources**: Chase & Lev (2005), *Dynamic Circular Work-Stealing Deque*; Go runtime scheduler design document.

### `CON-08`: Resource Pooling, Backpressure, Bounded Queues, Admission Control, and Lease Management
- **Core concepts**: Bounded queues vs. unbounded memory growth, Little's Law ($L = \lambda W$), connection/object pool lifecycle (acquire, health-check, idle eviction, max lifetime, leak detection), backpressure propagation, and concurrency limiters (AIMD/Vegas).
- **Primary sources**: Marc Brooker, *Queues Don't Fix Overload*; Netflix Concurrency Limits design notes.

---

## Domain 3 — Caching (`CAC`)

### `CAC-01`: Cache Hierarchies, Temporal/Spatial Locality, and Working Set Analysis
- **Core concepts**: Hit ratio vs. byte hit ratio, Zipfian access distributions, working set cliffs, memory overhead per entry (metadata, pointers, allocator fragmentation), and when caching hurts latency.
- **Primary sources**: Denning (1968), *The Working Set Model for Program Behavior*; Brian Gregg, *Systems Performance*.

### `CAC-02`: Eviction Policies: LRU, LFU, CLOCK/SIEVE, TinyLFU / W-TinyLFU, and Scan Resistance
- **Core concepts**: Doubly-linked-list + hash-map LRU, lock contention on LRU reads, scan resistance failures of pure LRU, frequency sketches (Count-Min Sketch), admission filters (TinyLFU / W-TinyLFU), CLOCK, and SIEVE.
- **Primary sources**: Gil Einziger et al., *TinyLFU: A Highly Efficient Cache Admission Policy*; Yazhuo Zhang et al. (NSDI 2024), *SIEVE is Simpler than LRU*.

### `CAC-03`: Expiration Strategies: Passive vs. Active TTL, Timing Wheels, and Lazy Sweeps
- **Core concepts**: Per-entry expiration timestamps, passive expiration on read, randomized active sampling (Redis-style), hierarchical timing wheels, monotonic vs. wall-clock time, and TTL jitter to avoid synchronized expiry.
- **Primary sources**: George Varghese & Anthony Lauck, *Hashed and Hierarchical Timing Wheels*; Redis `EXPIRE` internals.

### `CAC-04`: Concurrency Control in In-Memory Caches: Sharded Locks, Read-Mostly Access, and Singleflight
- **Core concepts**: Striped/sharded maps, lock-free reads vs. batched metadata updates (ring buffers for access promotion as in Caffeine/Ristretto), request coalescing (`singleflight`), and avoiding lock convoys on hot keys.
- **Primary sources**: Ben Manes, *Design of a Modern Cache* (Caffeine); Dgraph Ristretto architecture notes.

### `CAC-05`: Cache Failure Modes: Stampede (Thundering Herd), Penetration, Avalanche, and Hot Keys
- **Core concepts**: Cache stampede mitigation (singleflight, probabilistic early expiration / XFetch, stale-while-revalidate), cache penetration (negative caching, Bloom filters), avalanche (TTL jitter, circuit breaking), and hot-key skew.
- **Primary sources**: Vattani, Chierichetti & Lowenstein (VLDB 2015), *Optimal Probabilistic Cache Stampede Prevention*.

### `CAC-06`: Cache Consistency Patterns: Cache-Aside, Read/Write-Through, Write-Behind, and Invalidation Trade-offs
- **Core concepts**: Read/write ordering races between DB and cache, delete-vs-update invalidation, versioned keys, write-behind durability hazards, and lease tokens (Facebook Memcache leases).
- **Primary sources**: Rajesh Nishtala et al. (NSDI 2013), *Scaling Memcache at Facebook*.

---

## Domain 4 — Backend Components (`BKD`)

### `BKD-01`: Application Lifecycle, Configuration Loading, Dependency Wiring, Health/Readiness Probes, and Signal Handling
- **Core concepts**: 12-factor typed configuration, fail-fast startup validation, dependency graph initialization and reverse-order teardown, `SIGINT`/`SIGTERM` handling, liveness vs. readiness vs. startup probes, and drain windows.
- **Primary sources**: POSIX signal handling docs; Kubernetes probe lifecycle semantics.

### `BKD-02`: Middleware Pipelines, Request Contexts, Structured Logging, and Error Propagation
- **Core concepts**: Composable HTTP/RPC interceptor chains, request IDs and correlation propagation, structured JSON logging without hot-path allocation spikes, panic recovery, and error taxonomy (domain vs. transport vs. transient errors).
- **Primary sources**: Go `net/http` / Tower service abstraction design notes; RFC 9457 (*Problem Details for HTTP APIs*).

### `BKD-03`: Resilience Primitives: Timeouts, Retries with Exponential Backoff & Jitter, Retry Budgets, and Hedged Requests
- **Core concepts**: End-to-end deadline budgets, connect vs. read vs. total timeouts, retry amplification storms, full/decorrelated jitter, idempotency prerequisites for retries, retry budgets, and hedged requests for tail latency.
- **Primary sources**: Marc Brooker, *Timeouts, Retries, and Backoff with Jitter* (AWS Builders' Library); Jeffrey Dean & Luiz André Barroso (2013), *The Tail at Scale*.

### `BKD-04`: Overload Protection: Circuit Breakers, Bulkheads, Rate Limiting (Token Bucket, Leaky Bucket, Sliding Window, GCRA), and Adaptive Load Shedding
- **Core concepts**: Closed/Open/Half-Open circuit state machines, thread/semaphore bulkheads, burst vs. sustained rate limits, Generic Cell Rate Algorithm (GCRA), CoDel/LIFO queue shedding, and priority-based load shedding.
- **Primary sources**: Michael Nygard, *Release It!* (Stability Patterns); Kathleen Nichols & Van Jacobson, *Controlling Queue Delay (CoDel)*.

### `BKD-05`: Authentication & Cryptography: Password Hashing (Argon2id/scrypt), Sessions vs. JWT/PASETO, Key Rotation (JWKS), and OAuth 2.1 / OIDC Flows
- **Core concepts**: Memory-hard password hashing, constant-time comparison, opaque server-side sessions vs. stateless signed tokens, refresh token rotation and reuse detection, asymmetric key rotation (`kid` / JWKS), PKCE, and OAuth 2.1 / OpenID Connect security boundaries.
- **Primary sources**: RFC 9106 (*Argon2*), RFC 7519 (*JWT*), RFC 7636 (*PKCE*), RFC 9700 (*OAuth 2.0 Security Best Current Practice*).

### `BKD-06`: Authorization Models: RBAC, ABAC, Policy Evaluation, Capability Tokens, and Tenant Isolation
- **Core concepts**: Roles, permissions, scopes, attribute-based policies, deny-by-default evaluation, multi-tenant isolation invariants, and avoiding confused-deputy / IDOR vulnerabilities.
- **Primary sources**: NIST RBAC standard; OWASP Authorization Cheat Sheet.

### `BKD-07`: Reliable Webhook Delivery: HMAC Signatures, Replay Protection, Idempotency Keys, Outbox/Retry Scheduling, and Dead-Lettering
- **Core concepts**: Signed payload verification (`HMAC-SHA256` with timestamp tolerance), SSRF defenses when dispatching to customer URLs (private IP blocking, DNS rebinding protection), per-endpoint concurrency caps, exponential retry schedules, circuit-breaking dead endpoints, and dead-letter inspection/replay.
- **Primary sources**: Standard Webhooks specification; OWASP SSRF Prevention Cheat Sheet.

### `BKD-08`: Reverse Proxying: Connection Pooling, Hop-by-Hop vs. End-to-End Headers, Streaming, Timeouts, and TLS Termination
- **Core concepts**: `Connection`, `Keep-Alive`, `TE`, `Upgrade`, `Forwarded`/`X-Forwarded-*` header handling, upstream connection pool sizing, streaming request/response bodies without full buffering, slow-client buffering (`slowloris` defense), and WebSocket/HTTP upgrade forwarding.
- **Primary sources**: RFC 9110 (Section 7.6 Hop-by-Hop Headers); Envoy & NGINX proxy architecture docs.

### `BKD-09`: Load Balancing: L4 vs. L7 Routing, Selection Algorithms (Round-Robin, Least Connections, Power of Two Choices, Consistent Hashing), Active/Passive Health Checks, and Connection Draining
- **Core concepts**: TCP L4 passthrough vs. HTTP L7 routing, weighted round-robin, least connections, Power of Two Choices (P2C), bounded-load consistent hashing (Maglev/Rendezvous), active probes vs. passive outlier ejection, panic thresholds, and zero-downtime backend draining.
- **Primary sources**: Michael Mitzenmacher, *The Power of Two Choices in Randomized Load Balancing*; Google Maglev paper (NSDI 2016).

---

## Domain 5 — Database Engineering (`DB`)

### `DB-01`: Relational Execution Architecture: Parser, Binder, Logical/Physical Planner, Cost-Based Optimizer, and Executor
- **Core concepts**: SQL parsing into AST, catalog binding, relational algebra rewrites (predicate pushdown, projection pruning, join reordering), selectivity histograms, cost models (I/O vs. CPU), and volcano/iterator vs. vectorized execution.
- **Primary sources**: Joseph Hellerstein, Michael Stonebraker & James Hamilton, *Architecture of a Database System*; CMU 15-445 Database Systems lectures.

### `DB-02`: Indexing Internals: B-Tree Indexes, Composite/Covering Indexes, Selectivity, Cardinality Estimation, and Index-Only Scans
- **Core concepts**: Leftmost-prefix rule in composite keys, covering indexes (`INCLUDE`), heap fetches vs. index-only scans, partial/expression indexes, bitmap index scans, write amplification from excessive indexes, and stale planner statistics (`ANALYZE`).
- **Primary sources**: Markus Winand, *Use The Index, Luke*; PostgreSQL Index Internals documentation.

### `DB-03`: Query Execution Operators: Sequential/Index Scans, Nested-Loop/Hash/Sort-Merge Joins, Aggregation, and `EXPLAIN ANALYZE` Reading
- **Core concepts**: When sequential scan beats index scan, hash join build/probe phases and disk spill (`work_mem`), sort-merge joins on pre-sorted inputs, hash vs. group aggregation, correlated subquery flattening, and diagnosing `EXPLAIN (ANALYZE, BUFFERS)` plans.
- **Primary sources**: PostgreSQL Query Planning & `EXPLAIN` documentation; *Architecture of a Database System*.

### `DB-04`: Transactions, ACID Guarantees, Isolation Levels, Anomalies (Dirty/Non-Repeatable/Phantom Reads, Write Skew), and Locking vs. MVCC
- **Core concepts**: Read Uncommitted, Read Committed, Repeatable Read, Snapshot Isolation, Serializable (2PL vs. SSI), write skew and phantom anomalies, lock granularity (row/table/predicate locks), and deadlock detection.
- **Primary sources**: Hal Berenson et al. (1995), *A Critique of ANSI SQL Isolation Levels*; Martin Kleppmann, *Designing Data-Intensive Applications* (Chapter 7).

### `DB-05`: PostgreSQL Internals: Tuple Visibility (`xmin`/`xmax`), Visibility Maps, HOT Updates, `VACUUM`/Bloat, WAL, and Checkpoints
- **Core concepts**: Heap page structure, tuple headers (`xmin`, `xmax`, `ctid`), transaction ID wraparound, Heap-Only Tuples (HOT), dead tuples and autovacuum tuning, `shared_buffers` vs. OS page cache, WAL full-page writes, and checkpoint I/O spikes.
- **Primary sources**: Egor Rogov, *PostgreSQL 14 Internals*; official PostgreSQL documentation (`src/backend/storage/`).

### `DB-06`: Schema Evolution & Zero-Downtime Migrations: Expand-Contract, Lock Queues (`ACCESS EXCLUSIVE`), Concurrent Index Builds, and Drift Detection
- **Core concepts**: DDL lock modes and lock-queue amplification (a blocked `ALTER TABLE` blocking all subsequent reads), `lock_timeout` / `statement_timeout`, `CREATE INDEX CONCURRENTLY`, safe NOT NULL / column rename / type change via expand-contract, checksum verification, transactional vs. non-transactional DDL, and schema drift detection.
- **Primary sources**: PostgreSQL Explicit Locking documentation; Braintree / GoCardless zero-downtime Postgres migration guides.

### `DB-07`: Data Mapping & ORM Internals: Metadata Reflection, Unit of Work, Identity Map, Change Tracking, and Query AST Compilation
- **Core concepts**: Active Record vs. Data Mapper patterns, struct/schema metadata mapping, Identity Map preventing duplicate in-memory entities, Unit of Work dirty checking and topological flush ordering, typed query AST → parameterized SQL compilation (preventing SQL injection structurally), and relation hydration.
- **Primary sources**: Martin Fowler, *Patterns of Enterprise Application Architecture* (Data Source & Object-Relational patterns).

### `DB-08`: Relational Performance Anti-Patterns: N+1 Queries, Eager vs. Lazy Loading, Connection Pool Sizing, and Prepared Statement Caching
- **Core concepts**: Detecting and eliminating N+1 queries (batch `IN` loading vs. `JOIN` row multiplication), transaction-mode vs. session-mode connection pooling (PgBouncer semantics), why oversized connection pools degrade throughput, and prepared statement lifecycle.
- **Primary sources**: HikariCP Pool Sizing analysis; PgBouncer documentation.

---

## Domain 6 — Storage Engine Internals (`STO`)

### `STO-01`: Storage Hardware & OS I/O: SSD/NVMe Geometry, Page Cache, `read`/`write`/`pread`/`pwrite`, `O_DIRECT`, `mmap`, and `fsync`/`fdatasync` Durability Guarantees
- **Core concepts**: 4 KiB blocks/pages, sequential vs. random I/O on NVMe, SSD write amplification and FTL wear leveling, OS page cache dirty writeback, `fsync` vs. `fdatasync` vs. parent-directory `fsync` on file creation/rename, `O_DIRECT` alignment, and why `mmap` is hazardous for DBMS storage engines.
- **Primary sources**: Andrew Crotty et al. (CIDR 2022), *Are You Sure You Want to Use MMAP in Your Database Management System?*; Alex Petrov, *Database Internals* (Part I).

### `STO-02`: Binary Encoding, Endianness, Alignment, Varints, Checksums (CRC32C), and Framing Formats
- **Core concepts**: Little-endian vs. big-endian wire/disk formats, fixed vs. length-prefixed encoding, LEB128 varints, order-preserving key encoding, CRC32C hardware-accelerated checksums for bit-rot/torn-write detection, and versioned file headers/magic bytes.
- **Primary sources**: Alex Petrov, *Database Internals*; RocksDB / SQLite file format specifications.

### `STO-03`: Write-Ahead Logging (WAL), ARIES Recovery (Analysis/Redo/Undo), Log Sequence Numbers (LSNs), and Torn-Write Protection
- **Core concepts**: Force vs. Steal buffer policies, WAL record structure (`LSN`, `prevLSN`, transaction ID, payload, CRC), group commit batching, fuzzy checkpoints, ARIES three-phase recovery (Analysis, Redo, Undo), Compensation Log Records (CLRs), and detecting/truncating torn tail records after power loss.
- **Primary sources**: C. Mohan et al. (1992), *ARIES: A Transaction Recovery Method Supporting Fine-Granularity Locking and Partial Rollbacks Using Write-Ahead Logging*.

### `STO-04`: Slotted Pages, Buffer Pool Management, Pin Counts, Page Latches, and Dirty-Page Flushing
- **Core concepts**: Fixed-size page headers, line-pointer/slot arrays growing downward and variable-length records growing upward, intra-page compaction, page table (`PageID -> FrameID`), frame pin counts, dirty flags, replacement policies (LRU-K, CLOCK), background flusher threads, and WAL-before-data rule (`pageLSN <= flushedLSN`).
- **Primary sources**: CMU 15-445 Buffer Pool & Storage lectures; SQLite B-tree page format spec.

### `STO-05`: Disk-Based B+ Trees: Node Splits/Merges, Sibling Pointers, Latch Crabbing/Coupling, and Prefix Compression
- **Core concepts**: High fanout internal nodes vs. linked leaf pages for range scans, split/merge/redistribution invariants, root splits, B-link trees (Lehman-Yao high keys), latch crabbing (pessimistic vs. optimistic), and key prefix compression.
- **Primary sources**: Goetz Graefe, *Modern B-Tree Techniques*; Philip L. Lehman & S. Bing Yao (1981), *Efficient Locking for Concurrent Operations on B-Trees*.

### `STO-06`: Log-Structured Merge-Trees (LSM): MemTables, Immutable MemTables, SSTable Formats, Sparse Indexes, and Fence Pointers
- **Core concepts**: Sequential write path (WAL + ordered MemTable such as SkipList), freezing MemTables into immutable flushes, SSTable data blocks, index blocks, metadata/filter blocks, footer layout, manifest files (`CURRENT` / `MANIFEST`), and multi-way merge iterators for range scans.
- **Primary sources**: Patrick O'Neil et al. (1996), *The Log-Structured Merge-Tree*; Fay Chang et al. (OSDI 2006), *Bigtable*; LevelDB/RocksDB table format docs.

### `STO-07`: LSM Compaction & Read Amplification: Leveled vs. Tiered Compaction, Tombstones, Write/Read/Space Amplification, and Bloom Filters
- **Core concepts**: RUM conjecture (Read, Update/Write, Memory/Space amplification), Size-Tiered vs. Leveled compaction, L0 overlapping key ranges, deletion tombstones and delayed space reclamation, write stalls under compaction lag, and per-SSTable/per-block Bloom filters.
- **Primary sources**: Siying Dong et al. (FAST 2017 / ACM TOS), *RocksDB: Evolution of Development Priorities in a Key-Value Store Serving Large-Scale Applications*.

### `STO-08`: Text Analysis & Inverted Indexes: Tokenization, Normalization, Stemming, Postings Lists, Delta/Varint Compression, and Skip Lists
- **Core concepts**: Character filters, tokenizers, lowercasing, stop words, Porter/Snowball stemming, dictionary/term index (FST / prefix tree), docID-sorted postings lists, term frequencies and positions, delta encoding + variable-byte / PForDelta compression, and skip pointers for fast intersection.
- **Primary sources**: Christopher D. Manning, Prabhakar Raghavan & Hinrich Schütze, *Introduction to Information Retrieval*.

### `STO-09`: Full-Text Ranking & Query Evaluation: TF-IDF, BM25, Boolean/Phrase Queries, WAND/Block-Max Pruning, and Segmented Index Merging
- **Core concepts**: Okapi BM25 scoring ($k_1$, $b$, IDF, field length normalization), Document-at-a-Time (DAAT) vs. Term-at-a-Time (TAAT) evaluation, phrase queries via positional postings, WAND / Block-Max WAND early termination, immutable Lucene-style segments, deletion bitsets, and near-real-time (NRT) segment refresh/merging.
- **Primary sources**: Stephen Robertson & Hugo Zaragoza, *The Probabilistic Relevance Framework: BM25 and Beyond*; Andrei Broder et al., *Efficient Query Evaluation using a Two-Level Retrieval Process (WAND)*; Apache Lucene codec docs.

---

## Domain 7 — Messaging Systems (`MSG`)

### `MSG-01`: Messaging Topologies: Queues vs. Pub/Sub Topics, Point-to-Point vs. Fan-Out, and Routing Keys
- **Core concepts**: Competing consumers on a work queue vs. broadcast fan-out across subscribers, topic/exchange routing (direct, wildcard/topic patterns), message envelopes vs. opaque payloads, and ordering guarantees (global vs. per-key/partition).
- **Primary sources**: Gregor Hohpe & Bobby Woolf, *Enterprise Integration Patterns*; AMQP 0-9-1 / NATS JetStream architecture docs.

### `MSG-02`: Delivery Semantics: At-Most-Once, At-Least-Once, Idempotent Consumers, and the Reality of Effectively-Once Processing
- **Core concepts**: Why true exactly-once delivery across unreliable networks is impossible without end-to-end coordination, producer sequence numbers and deduplication windows, idempotent consumer design, transactional outbox, and two-phase vs. atomic-log approaches.
- **Primary sources**: Martin Kleppmann, *Designing Data-Intensive Applications* (Chapter 11); Kafka Idempotent Producer & Transactional Messaging design docs (KIP-98).

### `MSG-03`: Broker Flow Control: Prefetch Windows, Consumer ACKs/NACKs, Visibility Timeouts, Redelivery, and Dead-Letter Queues
- **Core concepts**: Push vs. pull consumption, consumer prefetch/credit limits, explicit ACK/NACK/reject, lease/visibility timeouts, poison-pill detection (`maxDeliveryCount`), delayed retry queues, and dead-letter queue routing and replay.
- **Primary sources**: RabbitMQ Consumer Acknowledgements & Prefetch docs; Amazon SQS visibility timeout semantics.

### `MSG-04`: Append-Only Partitioned Logs: Segmented Log Files, Offset Indexing, Time Indexing, Retention, and Log Compaction
- **Core concepts**: Monotonically increasing per-partition offsets, rolling active segments by size/time, sparse `.index` (offset → byte position) and `.timeindex` (timestamp → offset) files, zero-copy `sendfile` reads, size/time-based retention pruning, and key-based log compaction.
- **Primary sources**: Jay Kreps, *The Log: What every software engineer should know about real-time data's unifying abstraction*; Apache Kafka Storage Internals.

### `MSG-05`: Consumer Groups, Partition Assignment, Offset Commits, Rebalancing, and Replay Semantics
- **Core concepts**: Partition ownership exclusivity within a consumer group, range/round-robin/sticky/cooperative partition assignment, committed vs. fetched offsets, eager vs. incremental cooperative rebalancing, consumer lag measurement, and historical offset seeking/replay.
- **Primary sources**: Apache Kafka Consumer Group Protocol & KIP-429 (*Incremental Rebalance Protocol*).

### `MSG-06`: Event Sourcing & Event Store Design: Stream Versioning, Optimistic Concurrency, Projections, and Snapshots
- **Core concepts**: Entity streams vs. global `$all` log, expected-version optimistic concurrency checks (`Any`, `NoStream`, `Exact(n)`), catch-up subscriptions, idempotent projection checkpoints, snapshot frequency trade-offs, and event schema upcasting.
- **Primary sources**: Greg Young, *Versioning in an Event Sourced System*; EventStoreDB / Kurrent architecture docs.

### `MSG-07`: Stream Processing Fundamentals: Event Time vs. Processing Time, Watermarks, Late Data, and Windowing (Tumbling, Sliding, Session)
- **Core concepts**: Out-of-order event streams, event-time vs. ingestion-time vs. processing-time semantics, heuristic watermarks, allowed lateness and side outputs, tumbling/hopping/sliding/session windows, and incremental window aggregation.
- **Primary sources**: Tyler Akidau et al. (VLDB 2015), *The Dataflow Model: A Practical Approach to Balancing Correctness, Latency, and Cost in Massive-Scale, Unbounded, Out-of-Order Data Processing*.

### `MSG-08`: Stateful Stream Operators: Local State Stores, Checkpointing (Chandy-Lamport / Barrier Alignment), Joins, and Backpressure
- **Core concepts**: Partitioned local state (in-memory or embedded LSM), changelog-backed state recovery, asynchronous barrier snapshotting (Chandy-Lamport / Flink ABS), stream-stream windowed joins vs. stream-table joins, and credit-based operator backpressure.
- **Primary sources**: Paris Carbone et al. (2015), *Lightweight Asynchronous Snapshots for Distributed Dataflows* (Apache Flink); Chandy & Lamport (1985), *Distributed Snapshots*.

---

## Future Curriculum Phases (Planned — To Be Detailed Later)

The following Domains are intentionally scoped for later design after Phases 1–7 are mastered:

- **Phase 8 (Planned) — Observability**: Structured logging pipelines, high-cardinality metrics storage (TSDB/Gorilla compression), distributed tracing (W3C Trace Context, spans, tail-based sampling), continuous profiling, and eBPF kernel telemetry.
- **Phase 9 (Planned) — Distributed Systems**: Logical clocks (Lamport, Vector, HLC), failure detectors (SWIM, Phi Accrual), leader election and consensus (Raft, Multi-Paxos), replication protocols, consistent hashing, distributed transactions (2PC, Sagas), and Jepsen-style linearizability testing.
- **Phase 10 (Planned) — Scheduling & Workflow Engines**: Distributed cron/timer wheels, durable execution engines, DAG schedulers, lease-based task claiming, and work-queue fairness.
- **Phase 11 (Planned) — Orchestration & Isolation**: Linux namespaces, cgroups v2, overlay filesystems, OCI container runtime internals, service discovery, and control-loop reconciliation.
- **Phase 12 (Planned) — Complete Backend Applications (`Complete Systems`)**: End-to-end production-style systems integrating multiple Independent Projects across Networking, Storage, Caching, Messaging, Resilience, IAM, and Observability.
