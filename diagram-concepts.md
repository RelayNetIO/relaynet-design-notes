# Architecture Diagram Concepts

## Diagram Style Guide

- **Format**: SVG (scalable, dark mode compatible)
- **Colors**: Neutral palette (grays, blues for emphasis)
- **Typography**: Monospace for technical elements
- **Layout**: Left-to-right flow, clear hierarchy

## Repository-Specific Diagrams

### relaynet-architecture-demo

#### 1. Multi-Region Replication Flow
```
[Client] ──► [us-east-1 Leader]
                 │
                 ├──► [us-west-2 Follower] ◄──┐
                 │                              │
                 └──► [eu-west-1 Follower] ─────┘
                          ▲
                          │
                    [Conflict Resolution]
```

**Focus**: Data flow, consensus protocol, failover mechanism

#### 2. Backpressure Visualization
```
Ingress ──► [Queue: ████████░░] ──► Processor ──► Storage
                ▲                           │
                └─── Load Shedder ◄─────────┘
```

**Focus**: Buffer states, shedding thresholds, flow control

#### 3. Exactly-Once Sequence
```
Producer ──► [ID: 001] ──► Deduplication ──► Consumer
                │              (Store)            │
                └──────── Retry ◄─────────────────┘
```

**Focus**: Idempotency, deduplication store, retry logic

---

### relaynet-deployment-model

#### 1. Single-Region Topology
```
┌──────────────────────────────────────────┐
│           Kubernetes Cluster              │
│  ┌─────┐  ┌─────┐  ┌─────┐             │
│  │Node1│──│Node2│──│Node3│  StatefulSet │
│  └─────┘  └─────┘  └─────┘             │
│      └──────┬──────┘                     │
│        LoadBalancer                      │
└──────────────────────────────────────────┘
```

#### 2. Multi-Region Active-Active
```
        DNS
         │
    ┌────┼────┐
    ▼    ▼    ▼
 [us] [eu] [ap]
   \   |   /
    \  |  /
   Replication Mesh
```

#### 3. Network Security Zones
```
[Internet] ──► [DMZ: Ingress] ──► [Internal: RelayNet]
                     │                    │
                     └──► [Audit: Logs] ◄──┘
```

---

### relaynet-design-notes

#### 1. Storage Engine Evolution
```
v1.0: MemTable ──► LSM-Tree
         │
         ▼
v2.0: Ring Buffer ──► B+-Tree
```

#### 2. Performance Optimization Pipeline
```
Profiling ──► Bottleneck ID ──► Hypothesis ──► Implementation ──► Validation
     ▲                                                             │
     └────────────────── Lessons Learned ◄─────────────────────────┘
```

#### 3. Security Layers
```
Layer 1: TLS/mTLS
Layer 2: Message Validation
Layer 3: RBAC
Layer 4: Network Policies
Layer 5: Audit Logging
```

## Recommended Diagram Tools

1. **diagrams.net** (draw.io): Free, GitHub integration
2. **Excalidraw**: Hand-drawn style
3. **Mermaid**: Markdown-native
4. **PlantUML**: Text-based, version control friendly

## Implementation

Use Mermaid for README integration:

```markdown
```mermaid
graph LR
    A[Client] --> B[Ingress]
    B --> C[RelayNet]
    C --> D[Storage]
```
```