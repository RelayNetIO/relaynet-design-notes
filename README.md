# relaynet-design-notes

Engineering design notes and architecture decision records for RelayNet.

## Purpose

This repository serves as the living documentation of RelayNet's engineering decisions. It captures:

- Why specific technologies were chosen
- Trade-offs considered
- Lessons learned in production
- Evolution of architectural thinking

**Target audience**: Senior engineers, architects, technical leads evaluating RelayNet for adoption.

## Navigation

### By Topic

| Area | Description |
|------|-------------|
| [storage-engine](storage-engine/) | Persistence layer design |
| [networking](networking/) | Protocol and transport decisions |
| [consensus](consensus/) | Distributed consensus implementation |
| [performance](performance/) | Optimization strategies |
| [security](security/) | Threat model and mitigations |

### By Decision Maturity

- **ADRs**: Formal architecture decision records
- **RFCs**: Proposals under discussion
- **Retro**: Post-implementation analysis
- **Notes**: Informal technical exploration

## Recent Decisions

### ADR-018: Storage Engine Rewrite (2024-02)

**Status**: Accepted

**Context**: Original LSM-tree implementation showed compaction stalls under heavy write load.

**Decision**: Hybrid B+-tree + Log-structured approach

**Consequences**:
- (+) Predictable latency under load
- (+) Better read performance
- (-) Increased memory usage
- (-) More complex recovery

See: [storage-engine/adr-018-hybrid-storage.md](storage-engine/adr-018-hybrid-storage.md)

---

### ADR-017: gRPC over HTTP/2 (2024-01)

**Status**: Accepted

**Context**: Custom binary protocol becoming maintenance burden.

**Decision**: Migrate to gRPC with custom extensions

**Trade-offs**:
- (+) Generated client libraries
- (+) Streaming support
- (-) Header overhead
- (-) HTTP/2 complexity

See: [networking/adr-017-grpc-adoption.md](networking/adr-017-grpc-adoption.md)

---

### RFC-005: WASM Plugin System (Under Review)

**Proposal**: Allow custom message transforms via WebAssembly

**Motivation**: User requests for custom serialization without core changes

**Open Questions**:
- Sandbox security boundaries
- Performance overhead
- Debugging experience

See: [performance/rfc-005-wasm-plugins.md](performance/rfc-005-wasm-plugins.md)

---

## Storage Engine Deep Dive

### Original Design (v1.0)

```
┌─────────────────────────────────────────┐
│           Write Path                    │
│  MemTable ──► WAL ──► L0 ──► L1..Ln    │
│  (In-Memory)   (Disk)   (Sorted)       │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│           Read Path                     │
│  Bloom Filter ──► L0 ──► L1..Ln        │
│  (Check)         (Search)               │
└─────────────────────────────────────────┘
```

**Problems identified**:
- L0→L1 compaction caused latency spikes
- Bloom filter false positives under memory pressure
- Read amplification in scan operations

### Current Design (v2.0)

```
┌─────────────────────────────────────────┐
│           Write Path                    │
│  Ring Buffer ──► WAL ──► B+-Tree        │
│  (Buffered)     (Disk)   (Sorted)      │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│           Read Path                     │
│  Block Cache ──► B+-Tree Leaf           │
│  (Hot Data)      (Direct Access)        │
└─────────────────────────────────────────┘
```

**Improvements**:
- Eliminated compaction stalls
- Predictable read latency
- Better memory efficiency

See: [storage-engine/v1-to-v2-migration.md](storage-engine/v1-to-v2-migration.md)

## Performance Lessons

### Lesson 1: Allocators Matter

**Discovery**: Default Go allocator caused GC pauses >10ms at scale.

**Solution**: Object pooling + arena allocation for hot paths.

**Impact**: P99 latency reduced from 45ms to 12ms.

See: [performance/lesson-1-allocators.md](performance/lesson-1-allocators.md)

### Lesson 2: Syscall Overhead

**Discovery**: sync.Pool.Get() + syscall.Read() interaction caused thread thrashing.

**Solution**: Batch syscalls, use io_uring on Linux.

**Impact**: 40% CPU reduction under load.

See: [performance/lesson-2-syscall-batching.md](performance/lesson-2-syscall-batching.md)

### Lesson 3: False Sharing

**Discovery**: Multiple goroutines updating adjacent cache lines caused 300% slowdown.

**Solution**: Cache-line padding for hot structures.

**Impact**: 15% throughput increase.

See: [performance/lesson-3-false-sharing.md](performance/lesson-3-false-sharing.md)

## Security Architecture

### Threat Model

```
┌─────────────────────────────────────────────────────────┐
│                      Threat Actors                       │
├─────────────────────────────────────────────────────────┤
│ External Attacker ──► Network interception              │
│ Compromised Client ──► Malformed messages               │
│ Insider Threat ──► Privilege escalation                 │
│ Supply Chain ──► Dependency compromise                  │
└─────────────────────────────────────────────────────────┘
```

### Defense in Depth

1. **Transport**: TLS 1.3, mutual authentication
2. **Message**: Schema validation, size limits
3. **Access**: RBAC, audit logging
4. **Infrastructure**: Network policies, seccomp

See: [security/threat-model.md](security/threat-model.md)

## Consensus Algorithm

### Why Raft over Paxos

| Factor | Raft | Paxos |
|--------|------|-------|
| Understandability | High | Low |
| Implementation complexity | Medium | High |
| Performance | Comparable | Comparable |
| Community tooling | Excellent | Limited |

**Decision**: Raft for leader election, custom for log replication.

See: [consensus/raft-implementation.md](consensus/raft-implementation.md)

## Contributing

Found an issue? Want to add an ADR?

1. Open issue for discussion
2. Follow [ADR template](templates/adr-template.md)
3. Include: Context, Decision, Consequences
4. Submit PR

## Reading Order

**For new engineers**:
1. [storage-engine/overview.md](storage-engine/overview.md)
2. [networking/protocol-design.md](networking/protocol-design.md)
3. [consensus/leader-election.md](consensus/leader-election.md)

**For architects**:
1. [performance/latency-analysis.md](performance/latency-analysis.md)
2. [security/threat-model.md](security/threat-model.md)
3. [storage-engine/v1-to-v2-migration.md](storage-engine/v1-to-v2-migration.md)

## Resources

- [Architecture Demo](https://github.com/RelayNetIO/relaynet-architecture-demo)
- [Deployment Models](https://github.com/RelayNetIO/relaynet-deployment-model)
- [Main Documentation](https://relaynet.io/docs)

## License

Content: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
Code: Apache 2.0