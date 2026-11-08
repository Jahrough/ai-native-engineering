# Implementation Authorization Gates

No phase below is authorized merely by accepting an ADR. Each gate requires
separate implementation scope approval and controlled test environments.

## Discovery and ADR acceptance

- Evidence gathering and proposal drafting may proceed while decision owners
  are unassigned.
- Before an ADR transitions to `ACCEPTED`, record its named decision owner,
  required human approvers, decision, date, rationale, and any conditions.
- ADR acceptance is not implementation authorization. Implementation scope,
  implementation owner, operational/security reviewers as applicable, test
  environment, acceptance criteria, and rollback plan require separate
  approval.

## Before Phase 1

- Technical discovery and evidence gathering may continue without requiring
  every ADR to be accepted.
- Only ADRs applicable to the Phase 1 implementation scope require explicit
  owner decisions and required approvals before that package is authorized.
  The current Phase 1 gate is ADR-001/002/005/006 (see the phase gate table);
  unrelated ADRs do not block it, and no directional acceptance order among
  those ADRs is implied. An unresolved dependency declaration alone is not a
  blocker. A specific unresolved decision or invariant that the package
  requires remains a blocker for that package until its scope is resolved. If
  the required decision authority determines an applicable item is
  non-blocking for this scope, record that determination, scope, and rationale
  before authorization.
- Named decision, implementation, security, database, operations, and incident
  owners relevant to Phase 1 are recorded.
- Approve the decisions needed by the Phase 1 scope: Catalog
  ID/incarnation/version semantics, tombstone and privacy policy, event
  compatibility, and normal consumer acknowledgment/DLT publication and
  failure semantics. Compatible event rollout approval remains a separate
  gate and is not granted by ADR acceptance. The phase for DLT
  inspection/visibility and operator-authorized re-drive/replay without
  epoch-aware recovery remains unresolved; do not treat it as approved Phase 1
  scope. Recovery authority, epoch-aware replay, and other recovery controls
  remain prerequisites only for packages that depend on them, not blanket
  prerequisites for unrelated Phase 1 work.
- For any package making recovery claims, RPO/RTO and retention values are
  owner-approved from measured data, or those claims are explicitly limited
  until values are established.
- Acceptance tests and failure-injection plan are reviewed; test environment,
  data handling, rollback, and approvals are specified.
- Cross-repository implementation scope is separately authorized.

## Phase gates

| Phase | Gate | Observable pass/fail evidence |
|---|---|---|
| 1. Minimum viable correctness | Separate acceptance of ADR-001/002/005 core conditional-write/006 normal acknowledgment-DLT decisions applicable to the package; no directional ADR acceptance order; compatible event rollout separately approved | Concurrent updates do not duplicate/regress versions; deletion persists a fence; stale/equal/conflicting events produce the specified result; crash after OpenSearch before inbox and after inbox before offset commit is safe; no claim of end-to-end exactly-once |
| 2. Recovery authority | ADR-004 accepted for packages that implement recovery authority; authority/audit/access control provisioned and reviewed | Unauthorized/stale epoch changes fail; Catalog PITR cannot lower authority; mismatch blocks Search writes/promotion; partial transition resumes forward; authority restore rollback is detected and requires independent reconciliation |
| 3. Projection rebuild | ADR-003 accepted for the rebuild package; fail-closed continuity, topic identity, snapshot/export, conditional writes, and ADR-005 generation fencing implemented. Apply ADR-006 epoch-aware replay and ADR-004 authority only where included in the authorized capability; ADR-007 objectives are required before corresponding production recovery guarantees. | All snapshot/CDC timeline cases pass; loss of slot/WAL, topic change, expired offsets, interruption, or failed validation aborts; validated new generation alone can be promoted. Approved recovery objectives are required before production recovery guarantees, not as a blanket initial-acceptance prerequisite. |
| 4. Operational readiness | Relevant package-specific ADR-008 signals, owners, and readiness gates are in place; apply ADR-007 only to relevant retention/recovery capabilities and production guarantees | Relevant retention and WAL headroom are measured; applicable alerts are tested; DLT and lag have response procedures where in scope; RPO/RTO exercises meet owner-approved targets when claimed; no unknown signal is presented as healthy |
| 5. Performance/capacity | Production-like workload and measured targets approved | Benchmarks meet explicitly agreed throughput/latency/capacity criteria; no target is invented by this package |

## Global stop conditions

Stop the affected package and preserve current state when its required
authority is unavailable or inconsistent, CDC continuity cannot be proven, a
topic/partition identity changes, required WAL/offsets have expired,
snapshot/export is not repeatable, projection validation fails, recovery or
rebuild DLT replay lacks its applicable authorization, or an alias transition
cannot be fenced. Recovery requires a new approved transition or rebuild; do
not reset offsets or lower epochs to make a run proceed.
