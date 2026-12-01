# atto-distributed-fs.atto

Distributed file metadata, handles, block allocation, replication and recovery.

## Proof of concept

Lose a storage worker during a file operation and verify metadata and content consistency.

## Status

This repository currently documents the proposed scope.

<!-- atto-poc-roadmap-v1 -->
## Implementation roadmap

Proposed work, not verified functionality. Preserve existing evidence and holds.

**First executable demo:** Write a file across simulated nodes and recover a missing replica.

### Architecture
- metadata service
- block store
- replica manager
- client

Use typed operations, explicit state ownership, bounded queues and replaceable I/O adapters.

### Milestones
1. Define state, operations, errors, package entry point and deterministic reference fixture.
2. Implement the components above and compare the demo against the reference.
3. Add applicable concurrency, cancellation, backpressure, resource bounds and negative tests.
4. Add applicable persistence and networking; exercise interruption, duplication and recovery.
5. Check domain invariants through property tests and bounded model checking or SMT where appropriate; record assumptions and counterexamples.
6. Qualify real guest execution and benchmark throughput, p50/p95/p99 latency, peak memory and allocations on pinned workloads.

### Acceptance
- No lost committed blocks within declared failure model.
- Distinguish planned, implemented, executed, host-only, unsupported and NOT_EXECUTED; zero-step CI is not evidence.
- Test applicable Java, Rust, LLVM, Forge, Cranelift, .NET, WASM and JS independently. AOT/zero guest GC are targets where supported; pin source/compiler SHAs and runner receipts.
- Keep reproducible fixtures and report compiler/runtime/library gaps upstream.

Layout: `src/` domain/adapters, `tests/` fixtures, `formal/` models, `bench/` workloads, `docs/` evidence. See [spec](https://github.com/atto-lang/atto-spec) and [POC conformance](https://github.com/atto-poc/atto-poc-conformance).
<!-- /atto-poc-roadmap-v1 -->

<!-- atto-poc-implementation-v2 -->
## Detailed implementation design (proposed)

**Components:** Metadata coordinator, block actors, replica catalog, file handle. Use explicit state owners and bounded typed messages.

### Algorithm and implementation order
Start with bounded files and fixed blocks, assign checksummed replicas; publish file manifest only after required replica acknowledgments. Recover missing blocks and validate generation.

### Executable acceptance workload
Write/read multiple synthetic files, remove a replica, repair and compare digests; reject stale handles and incomplete manifests.

### Formal obligations
No committed manifest points to insufficient acknowledged replicas under specified fault model; snapshot consistency. Document assumptions, model bounds and counterexamples; model evidence does not certify guest execution.

### Benchmark
Read/write bandwidth, repair time, metadata memory. Pin workload, compiler/source SHAs, environment and actual runner; record raw measurements.

### Delivery gates
- Deterministic Atto fixture with independent oracle and negative tests.
- Real guest integration and bounded-resource/failure tests, when authorized.
- Formal checks and applicable backend parity; AOT/zero-guest-GC require measured evidence. Host-only and zero-step CI are not guest evidence.
<!-- /atto-poc-implementation-v2 -->
