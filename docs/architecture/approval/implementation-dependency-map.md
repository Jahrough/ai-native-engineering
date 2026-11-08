# Implementation Dependency Map

This is a proposed decision and implementation dependency map, not authorization
to implement. Evidence discovery and proposal drafting may proceed with owners
unassigned. ADR acceptance is decision-specific: each decision is reviewed
independently by its named owner and required approvers. Implementation
authorization is package-specific: only accepted ADRs applicable to a package
and its dependencies are prerequisites for that package. Unrelated ADRs do not
block it. Every package still requires explicit human implementation
authorization, with applicable evidence, verification criteria, ownership,
rollback, and other gates in force. Accepting an ADR alone does not authorize
implementation. Arrows show semantic dependencies, not a requirement to
serialize independent evidence gathering.

```mermaid
flowchart TD
  subgraph discovery["Evidence discovery and proposal drafting; owner may be unassigned"]
    A["D-001 / D-011: identity, version, schema"]
    C["D-006: inbox and subscriber semantics"]
    D["D-003: CDC continuity"]
    J["D-007: recovery objectives and capacity evidence"]
    Ia["D-007: retention and cleanup discovery"]
    F["Search API findings; no ADR by default"]
    H4["D-004: recovery authority and security evidence"]
    H8["D-008: observability and operational ownership evidence"]
  end

  A --> B["D-002 / D-005: deletion and core conditional-write semantics"]
  C --> B
  D --> Ib["D-007: retention policy decision"]
  J --> Ib
  Ia --> Ib
  A --> E["D-003: snapshot/rebuild protocol"]
  B --> E
  D --> E
  Ib --> E
  J --> E
  H4 --> R["D-004 / D-010: recovery authority and epoch"]
  R --> E
  B --> G["D-006: DLT recovery"]
  C --> G
  Ib --> G

  subgraph packages["Example implementation packages; authorize each independently"]
    P1["Phase 1 decision scope: minimum viable correctness<br/>Applicable ADRs: 001, 002, 005 core conditional writes, 006 normal acknowledgment/DLT; schema compatibility D-011<br/>Separate decisions; no directional acceptance order implied"]
    P2["Phase 2: recovery authority<br/>Applicable ADR: 004"]
    P3["Phase 3: projection rebuild<br/>ADR-003 protocol; ADR-005 generation fencing is a rebuild prerequisite<br/>ADR-004 authority and ADR-006 epoch-aware replay as applicable to the selected capability<br/>Fail-closed continuity for initial acceptance; approved objectives before production recovery guarantees"]
    P4["Operational readiness for each production package<br/>Apply relevant ADR-008 signals/owners and ADR-007 retention objectives only where applicable"]
    P5["Phase 5: performance/capacity<br/>Applicable prior phases and targets for the tested scope"]
  end

  A --> P1
  B --> P1
  C --> P1
  R --> P2
  E --> P3
  R -. "if recovery authority is in package scope" .-> P3
  D --> P3
  G -. "if replay is in package scope" .-> P3
  Ib -. "where cleanup/recovery policy is used" .-> P3
  J -. "for production recovery guarantees" .-> P3
  H8 --> P4
  Ib -. "where retention applies" .-> P4
  J -. "where recovery objectives are claimed" .-> P4
  P1 --> P5
  P2 --> P5
  P3 --> P5
  P4 --> P5

  P1 --> A1["Explicit human implementation authorization"]
  P2 --> A2["Explicit human implementation authorization"]
  P3 --> A3["Explicit human implementation authorization"]
  P4 --> A4["Explicit human implementation authorization"]
  P5 --> A5["Explicit human implementation authorization"]
```

The Phase 1 box identifies a decision scope, not an acceptance sequence or
implementation authorization. Each applicable ADR has its own human acceptance
decision; compatible event rollout approval is a separate, pending gate and is
not implied by this map. The arrows into implementation packages identify
applicable package prerequisites only. An unresolved relationship declaration
does not itself establish a prerequisite; resolve its scope before relying on
the capability it concerns.

## Repository sequence

| Order | Repository | Prerequisite | Coordinated release boundary |
|---|---|---|---|
| 0 | All repositories | Gather evidence and draft proposals; owners may remain unassigned during this work | Accept each ADR through its own decision process. For each implementation package, accept only applicable ADRs and dependencies, then separately authorize that package's scope and implementation/operational owners; unrelated ADRs do not block it |
| 1A | product-catalog | ADR-001/002 and schema rollout policy | Expand schema/model, persist tombstones, emit compatible versioned events |
| 1B | platform-infrastructure | ADR-004 for packages using recovery authority; ADR-007 retention objectives for the specific cleanup/recovery capability or production guarantee | Provision only the approved protected record and applicable observability/CDC prerequisites |
| 1C | platform-gitops | ADR-004 approved state machine and platform outputs | Add desired-state mirror/pre-sync guard; cannot independently advance authority |
| 2 | product-search | Compatible Catalog event contract plus accepted ADR-005/006 decisions applicable to the package | Core conditional writes and normal acknowledgment/DLT behavior; generation fencing is a rebuild-specific capability |
| 3 | platform-infrastructure + platform-gitops | Search implementation interfaces; ADR-003 protocol and ADR-005 generation fencing; ADR-004/006 decisions as applicable | Stable topic metadata and fail-closed CDC continuity for initial rebuild acceptance; approved recovery objectives before production recovery guarantees |
| 4 | platform-observability and source repos | Package-specific ADR-008 signals, owners, and operational-readiness gates; ADR-007 only for applicable retention/recovery objectives | Component metrics, shared dashboards/alerts, operational runbooks |
| 5 | All six | All previous phases; controlled environment approval | Failure-injection/recovery exercises, evidence review, production readiness gate |

Catalog event-contract, CDC-continuity, API, security, and capacity evidence
gathering can proceed in parallel; none requires a named decision owner merely
to begin. Retention discovery is separate from the D-007 policy decision.
Search must not rely on new fields until Catalog compatibility is deployed.
Initial rebuild acceptance requires snapshot export, conditional projection
writes, offset behavior, and fail-closed continuity. Approved recovery
objectives are additionally required before claiming production recovery
guarantees. Observability instrumentation can proceed per source owner; only
the signals, ownership, and readiness gates relevant to a package apply to
that package, and a shared backend still requires separate approval.

## Cross-repository release gates

1. Agree and test an expand/contract event schema rollout before changing the
   producer.
2. Deploy readers that understand the new identity/version/tombstone fields
   before emitting them.
3. Configure and verify the external recovery authority before enforcing
   epoch mismatch failures.
4. Establish strict projection version semantics before enabling
   recovery/rebuild replay or rebuild promotion.
5. Validate Kafka offset/ack/DLT behavior before claiming source progress.
6. Establish measured retention and restore procedures before cleanup.
7. Perform controlled end-to-end failure tests before enabling production
   recovery automation.
