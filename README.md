# C++ & Computer Science: 0→Elite Curriculum

This repository contains a **world-class, mastery-based curriculum** designed to take a complete beginner to an engineer who outperforms most CS graduates in practical and theoretical capability.

> Goal: Build someone who is stronger than 99% of graduates in C++, systems thinking, algorithmic reasoning, and engineering execution.

---

## 1) Program Outcomes (What “Elite” Means)

By the end of this program, you will be able to:

1. Design and implement production-grade C++ systems with modern C++17/20/23 idioms.
2. Reason formally about performance (asymptotics + cache behavior + constant factors).
3. Build concurrent, networked, and persistent systems from first principles.
4. Read standards docs, compiler diagnostics, and undefined behavior reports fluently.
5. Use data structures and algorithms as tools, not interview trivia.
6. Move from specification → architecture → implementation → verification → profiling.
7. Contribute to serious open-source C++ codebases.
8. Pass both research-style CS rigor and industry-level execution.

---

## 2) Program Structure

- **Duration:** 18–24 months (full mastery pace), or 12–15 months (intense pace).
- **Weekly load:** 12–20 hours.
- **Pedagogy:** Learn → Implement → Prove/Analyze → Benchmark → Refactor → Teach.
- **Assessment model:**
  - 40% projects
  - 25% mastery exams
  - 20% code reviews/oral defenses
  - 15% writing (design docs + postmortems)

Each unit below includes:
- Core topics
- Required outputs
- Mastery checks
- Exercises/projects

---

## 3) Foundation Phase (Units 0–4)

### Unit 0 — Setup, Learning Method, and C++ Toolchain (1 week)
**Topics**
- Compilers (GCC/Clang/MSVC), standard library implementations
- Build systems: CMake + Ninja
- Debuggers: lldb/gdb
- Sanitizers: ASan/UBSan/TSan
- Formatting/linting: clang-format, clang-tidy
- Git workflow + code review hygiene

**Required outputs**
- Local dev environment from scratch
- Reproducible CMake template project

**Mastery check**
- Explain difference between compile, link, and runtime errors with examples.

**Exercises**
1. Build a minimal CMake C++20 project with tests.
2. Trigger and fix one ASan and one UBSan bug intentionally.

---

### Unit 1 — Programming Fundamentals in C++ (3 weeks)
**Topics**
- Types, variables, references, pointers
- Control flow, functions, scope/lifetime
- Arrays, vectors, strings
- Input/output and error handling basics
- Basic complexity analysis

**Required outputs**
- 40+ short programming drills
- 1 mini project (CLI gradebook or banking ledger)

**Mastery check**
- Given a small buggy program, identify lifetime and bounds mistakes quickly.

**Exercises**
1. Implement: palindrome checks, matrix ops, histogram, top-k frequency.
2. Project: CLI personal finance tracker (CSV import/export).

---

### Unit 2 — Core CS Math for Programmers (3 weeks)
**Topics**
- Logic, proof techniques (induction, contradiction)
- Sets, functions, relations
- Discrete probability essentials
- Recurrences and growth rates
- Bitwise reasoning

**Required outputs**
- 20 proof/problem writeups

**Mastery check**
- Prove correctness and runtime of recursive and iterative algorithms.

**Exercises**
1. Solve and prove 10 recurrence relations.
2. Implement fast exponentiation and modular arithmetic toolkit.

---

### Unit 3 — Object-Oriented + Generic Programming (3 weeks)
**Topics**
- Classes, RAII, constructors/destructors
- Rule of 0/3/5
- Inheritance vs composition
- Templates, type deduction, concepts basics
- Operator overloading done right

**Required outputs**
- 1 reusable library with API docs

**Mastery check**
- Defend design choices for ownership and polymorphism tradeoffs.

**Exercises**
1. Implement a small linear algebra template library.
2. Build a shape rendering core (runtime + compile-time polymorphism variants).

---

### Unit 4 — Data Structures I (4 weeks)
**Topics**
- Arrays, linked lists, stacks, queues, deques
- Hash tables, BST basics, heaps, priority queues
- Complexity and memory overhead tradeoffs

**Required outputs**
- 8 DS implementations from scratch (with tests + benchmarks)

**Mastery check**
- Compare theoretical and empirical performance curves.

**Project**
- Build an in-memory key-value store supporting custom allocators and benchmarking.

---

## 4) Core Phase (Units 5–12)

### Unit 5 — Algorithms I: Sorting, Searching, and Analysis (3 weeks)
**Topics**
- Sorting family, stability, in-place vs out-of-place
- Binary search patterns
- Loop invariants, lower bounds
- Intro amortized analysis

**Exercises**
1. Implement 8 sorting algorithms with instrumentation.
2. Derive best/avg/worst case and verify experimentally.

**Challenge project**
- Adaptive sorting toolkit selecting strategy by data distribution.

---

### Unit 6 — Memory, Undefined Behavior, and Performance (4 weeks)
**Topics**
- Stack/heap/data/text segments
- Alignment, padding, object model
- UB taxonomy and prevention
- Move semantics and copy elision
- Cache locality, branch prediction basics

**Exercises**
1. Write experiments demonstrating cache misses and false sharing.
2. Refactor unsafe code into sanitizer-clean, exception-safe code.

**Project**
- Custom arena allocator + benchmark vs `new/delete` and `std::pmr`.

---

### Unit 7 — Algorithms II: Graphs, DP, and Greedy (5 weeks)
**Topics**
- Graph representations and traversals
- Shortest paths, MST, flow matching overview
- Dynamic programming design patterns
- Greedy proofs and counterexamples

**Exercises**
1. Solve 50 curated medium/hard algorithmic problems with full writeups.
2. Implement Dijkstra, A*, Bellman-Ford, Floyd-Warshall, Kruskal, Prim.

**Project**
- Route planner engine with interchangeable graph storage and heuristic modules.

---

### Unit 8 — Testing, Verification, and Reliability (3 weeks)
**Topics**
- Unit, integration, property-based, fuzz testing
- Boundary testing and mutation testing
- Contracts/assertions
- Debugging methodology

**Exercises**
1. Add fuzz harnesses to DS/algorithm libraries.
2. Create failure postmortems for 5 seeded bugs.

**Project**
- Reliability hardening sprint for previous projects (SLO + bug budget).

---

### Unit 9 — Systems Programming (5 weeks)
**Topics**
- Processes, threads, virtual memory
- Syscalls, filesystems, sockets
- Serialization formats
- Event loops and asynchronous architecture

**Exercises**
1. Implement process pipeline executor (mini-shell core).
2. Build non-blocking TCP echo server and load-test it.

**Project**
- Multi-client chat server with persistence and protocol versioning.

---

### Unit 10 — Databases & Storage Fundamentals (4 weeks)
**Topics**
- Storage engines, indexing, B+ trees
- WAL, transactions, isolation levels
- Query planning fundamentals
- LSM vs B-tree tradeoffs

**Exercises**
1. Implement append-only log and compaction.
2. Build B+ tree pages with serialization.

**Project**
- Embedded key-value database with crash recovery.

---

### Unit 11 — Concurrency & Parallelism (5 weeks)
**Topics**
- C++ memory model
- Atomics, lock-free basics, ABA problem
- Mutexes/condition variables/semaphores
- Task-based parallelism and thread pools
- Contention profiling

**Exercises**
1. Implement bounded MPMC queue.
2. Build deterministic replay tests for race conditions.

**Project**
- Parallel job scheduler with work stealing.

---

### Unit 12 — Networking & Distributed Systems Basics (4 weeks)
**Topics**
- RPC, retries, timeouts, idempotency
- Consistency and consensus intuition
- Replication, partitioning, CAP tradeoffs
- Observability (logs, metrics, tracing)

**Exercises**
1. Build RPC framework (request/response over TCP).
2. Add heartbeat + leader election simulation.

**Project**
- Distributed cache with replication and failover simulation.

---

## 5) Advanced Phase (Units 13–18)

### Unit 13 — Modern C++ Deep Dive (4 weeks)
**Topics**
- Advanced templates, TMP, constexpr
- Concepts and constraints
- Coroutines
- Ranges and views
- Modules (where available)

**Project**
- High-performance parsing library with compile-time parser combinators.

---

### Unit 14 — Compilers & Language Internals (5 weeks)
**Topics**
- Lexing, parsing, AST, semantic analysis
- IR basics, optimization passes
- Code generation and linking model

**Project**
- Mini language compiler to bytecode + VM.

---

### Unit 15 — Operating Systems Internals (5 weeks)
**Topics**
- Scheduling, synchronization internals
- Memory management internals
- Filesystem internals

**Project**
- User-space thread library + cooperative scheduler.

---

### Unit 16 — Security Engineering for C++ (4 weeks)
**Topics**
- Memory corruption classes
- Threat modeling
- Secure coding standards
- Crypto hygiene and misuse patterns

**Project**
- Harden a network service using secure coding checklist + fuzzing.

---

### Unit 17 — High-Performance Computing & Optimization (4 weeks)
**Topics**
- Profiling methodology
- SIMD/vectorization
- Cache-oblivious design
- NUMA awareness

**Project**
- Matrix/tensor kernel optimized to hardware with benchmark report.

---

### Unit 18 — Machine Learning Systems in C++ (optional, 4 weeks)
**Topics**
- Numeric kernels
- Inference pipeline optimization
- Model serving basics

**Project**
- Inference runtime for small models with batching + latency SLA.

---

## 6) Capstone Ladder (Must Complete All)

### Capstone A (Intermediate)
**Build:** Git-like content tracker with object store + diff/merge basics.

### Capstone B (Advanced)
**Build:** Queryable time-series database (ingest, compression, query engine).

### Capstone C (Elite)
Pick one:
1. Low-latency order matching engine simulator
2. Distributed build system prototype
3. C++ static analyzer plugin/tooling extension

**Capstone rubric (strict):**
- Design doc quality (20%)
- Correctness and testing rigor (25%)
- Performance evidence (20%)
- Reliability/observability (15%)
- Code quality and maintainability (20%)

---

## 7) Mastery Gates (You Cannot Skip)

At end of each phase, pass all:
1. **Written exam** (theory + tradeoffs)
2. **Live coding** (90 minutes)
3. **Debugging gauntlet** (unknown bug set)
4. **Performance challenge** (optimize constrained workload)
5. **Oral defense** (architecture and complexity reasoning)

Failure in any gate requires targeted remediation and retest.

---

## 8) Weekly Operating System (How to Study)

Every week follows this loop:
1. **Learn** (lectures/readings): 20%
2. **Implement** (labs): 35%
3. **Analyze** (proofs/perf): 20%
4. **Review** (code reviews): 15%
5. **Teach** (notes/video/blog): 10%

This forces deep retention and communication ability.

---

## 9) Reading List (Tiered)

### C++ Core
- *A Tour of C++* (Stroustrup)
- *Effective Modern C++* (Meyers)
- *C++ Concurrency in Action* (Williams)
- C++ Core Guidelines

### Algorithms & CS Theory
- *CLRS* (Cormen et al.)
- *Algorithm Design* (Kleinberg & Tardos)
- *Concrete Mathematics* (Knuth et al.)

### Systems
- *Computer Systems: A Programmer’s Perspective* (Bryant/O’Hallaron)
- *Operating Systems: Three Easy Pieces*
- *Designing Data-Intensive Applications* (Kleppmann)

### Performance
- *Systems Performance* (Gregg)
- *Computer Architecture: A Quantitative Approach* (Hennessy & Patterson)

---

## 10) Tooling Standards (Required)

All projects must include:
- CMake build
- Tests + coverage report
- Sanitizer CI jobs
- Benchmark suite with reproducible scripts
- Static analysis (`clang-tidy`, include-what-you-use where practical)
- Documentation: README + design doc + known limitations

---

## 11) Benchmark for “Top 1% Outcome”

A learner is “program complete” only if they can:
1. Build and ship 3+ substantial systems projects.
2. Explain tradeoffs among multiple valid architectures.
3. Diagnose memory/concurrency/performance defects systematically.
4. Produce measurable speedups with evidence.
5. Teach complex C++/CS topics clearly to advanced peers.

---

## 12) Example 24-Month Schedule (Compressed View)

- Months 1–4: Units 0–4 (foundations)
- Months 5–10: Units 5–12 (core systems + algorithms)
- Months 11–16: Units 13–17 (+ Unit 18 optional)
- Months 17–24: Capstones + open-source contributions + interview/research prep

---

## 13) Final Advice

If you want this to be truly world-class, treat the curriculum like athletic training:
- high volume,
- high feedback,
- strict standards,
- measurable progress,
- relentless iteration.

The difference between “good” and “elite” is not content exposure; it is **mastery under constraint**.
