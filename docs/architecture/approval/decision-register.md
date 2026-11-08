# Architecture Decision Register

All entries are proposals. Approval status remains **PENDING** until named
decision owners record an explicit decision. See the [ADR index](../adr/README.md).

| Decision ID | Decision statement / recommended direction | Alternatives | Accountable owner | Required approvers | Blocking ADRs | Status | Outstanding question |
|---|---|---|---|---|---|---|---|
| D-001 | Use positive 64-bit monotonic versions; do not reuse aggregate IDs, or define explicit incarnation. | 32-bit; timestamps; reuse/reset; incarnation | Catalog domain owner (TBD) | Catalog, Search, architecture | ADR-001 | PENDING | Is same-ID recreation required? |
| D-002 | Persist minimal versioned tombstones and filter them from all Search results. | Physical delete; full retained row; minimal tombstone | Catalog domain + privacy owner (TBD) | Catalog, Search, privacy/legal | ADR-002 | PENDING | What may be retained and for how long? |
| D-003 | Rebuild into isolated generation from explicit Kafka offset vector plus repeatable-read Catalog snapshot, under conditional writes. Initial acceptance requires fail-closed continuity checks; approved recovery objectives are required before claiming production recovery guarantees. | Quiesced rebuild; full replay; snapshot-only | Search/platform architecture owner (TBD) | Catalog, Search, database, Kafka | ADR-003 | PENDING | What proves connector/topic continuity? |
| D-004 | Use protected external monotonic recovery authority; GitOps is a mirror, not authority. | GitOps-only; external record; recovery service | Platform recovery owner (TBD) | Platform, Security, Catalog, Search | ADR-004 | PENDING | Which record and independent audit source? |
| D-005 | Use strict external versions and identity/fingerprint comparison; use tombstone documents. Core conditional-write semantics are Phase 1; generation fencing is a rebuild-specific prerequisite, not a Phase 1 core-write gate. | Inbox-only; read-then-write; external_gte; physical delete | Search owner (TBD) | Search, Catalog, platform | ADR-005 | PENDING | Verify server/client semantics and fingerprint format. |
| D-006 | Define at-least-once processing, explicit commit behavior, and normal DLT publication/failure semantics. Phase 1 covers normal acknowledgment/DLT semantics. Epoch-aware replay is recovery/rebuild-specific. Phase for DLT inspection/visibility and operator-authorized re-drive/replay without epoch-aware recovery remains UNRESOLVED. | Auto-commit; transactions; automatic replay | Search/Kafka owner (TBD) | Search, platform, operations | ADR-006 | PENDING | Which listener groups are required? Is operator-authorized DLT re-drive/replay without epoch-aware recovery permitted in an earlier phase? |
| D-007 | Set retention, WAL thresholds, and RPO/RTO only from measurements and owner decisions. | Indefinite; fixed defaults; measured horizons | Service/business + DB owners (TBD) | Product, platform, security | ADR-007 | PENDING | What recovery horizons are required? |
| D-008 | Assign telemetry to source owners and define a shared operational backend only when approved. Operational-readiness gates apply to relevant packages before production operation; there is no blanket ADR acceptance or implementation gate. | Logs only; immediate centralized stack; staged shared backend | Operations/observability owner (TBD) | All service/platform owners | ADR-008 | PENDING | Who owns `platform-observability` and alerts? |
| D-009 | Canonical cross-system ADRs live in ai-native-engineering; owner repos link rather than duplicate. | Per-repo duplicates; central project repo; no ADRs | Architecture governance owner (TBD) | All repository owners | All | PENDING | Who maintains canonical records and approvals? |
| D-010 | Keep an epoch monotonic across Catalog PITR and fail closed on missing/mismatched authority. | Roll back with Catalog; infer from Git; external record | Recovery owner (TBD) | Security, platform, Catalog, Search | ADR-004 | PENDING | What is the break-glass quorum? |
| D-011 | Treat schema compatibility as an explicit coordinated rollout policy with CI contract gates. | Strict coordinated deploy; backward-compatible evolution; Schema Registry | Catalog/Search owners (TBD) | Service owners | ADR-001, ADR-006 | PENDING | Which producer/consumer skew must be supported? |
| D-012 | Establish named implementation, operational, and approval owners per repository. | Shared/unassigned ownership; single central team | Engineering leadership (TBD) | All repository owners | ADR-008 | PENDING | Who is accountable for incidents and changes? |

## Audit backlog reconciliation

The temporary DEC labels below organize the audit backlog; they do not create
new decision IDs or alter any D-001–D-012 status, owner, approver, or approval
record. Technical discovery and proposal drafting may proceed with owners
unassigned. Named decision owners and required approvers must be recorded
before an ADR is accepted.

| Temporary label | Existing decision record(s) | Reconciliation |
|---|---|---|
| DEC-A — aggregate identity/version | D-001, D-011 | Keep version, identity, and schema compatibility questions within these existing records. |
| DEC-B — projection fencing/deletion | D-002, D-005 | Treat durable deletion and write fencing as related parts of the existing records. |
| DEC-C — inbox/subscriber semantics | D-006; ownership aspect in D-012 | Clarify listener responsibilities and idempotency boundaries without creating another consumer decision. |
| DEC-D — CDC continuity | D-003, D-006, D-007 | Reconcile source transactions, Connect offsets, slots/WAL, and recovery evidence across these records. Initial rebuild acceptance uses fail-closed continuity checks; approved recovery objectives gate production recovery guarantees. |
| DEC-E — snapshot/rebuild | D-003, D-004, D-010 | Keep rebuild protocol and recovery authority/epoch semantics linked. Initial rebuild acceptance and production recovery guarantees are distinct; acceptance ordering for epoch-aware replay remains unresolved. |
| DEC-F — Search API filters/outage response | No existing D record | Track confirmed API findings as Search backlog items by default. Create no ADR/register entry unless an owner determines a lasting API contract decision is required. |
| DEC-G — DLT recovery | D-006 | Retain operator replay, authorization, and verification requirements in D-006. Epoch-aware replay is recovery/rebuild-specific; the phase for DLT inspection/visibility and operator-authorized re-drive/replay without epoch-aware recovery remains unresolved. |
| DEC-H — security/GitOps governance | D-004, D-008 | Keep recovery authority, security boundaries, deployment controls, and operational ownership linked. |
| DEC-Ia — retention/cleanup discovery | D-007 | Inventory internal and external cleanup/retention evidence; make no policy decision in discovery. |
| DEC-Ib — retention-policy decision | D-007 | Decide only after recovery/replay requirements and measurements are available. |
| DEC-J — capacity and recovery objectives | D-007 | Keep RPO/RTO and capacity targets evidence-based and owner-approved. Approved recovery objectives are required before claiming production recovery guarantees, not as a blanket initial-rebuild-acceptance gate. |
| DEC-K — canonical ADR ownership | D-009 | Reuse the existing source-of-truth decision. |
| DEC-L — named owners | D-012 | Reuse the existing ownership decision; do not assign owners in this register change. |

DEC-Ia is a P2 discovery activity. DEC-Ib has no fixed priority until the
replay and recovery horizons are established: it becomes P1 if evidence shows
retention prevents an approved recovery objective; otherwise prioritize it
from measured growth and operational requirements. Absence of cleanup in
inspected source is not proof that no external cleanup process exists.

## Dependency clarification questions

These are clarification questions, not new decision IDs or approvals. No
decision owner is assigned here; an accountable human owner is TBD for each
question. An unresolved relationship is not a gate by itself.

| Question | Relationships | Established evidence | Human clarification required | Scope and effect while unresolved |
|---|---|---|---|---|
| 1 | ADR-001→ADR-002/005/006; ADR-002→ADR-001/005; ADR-005→ADR-001/002/006; ADR-006→ADR-001/005 | ADR-001/002/ADR-005 core/ADR-006 normal acknowledgment-DLT are all in Phase 1 package scope. | Do these individual links mean architectural coordination only, or is any directional ADR acceptance order intended? If so, which exact edge and why? | Phase 1 remains the four-ADR scope; no sequence is inferred. Any finer package ordering remains undecided. |
| 2 | ADR-001→ADR-003; ADR-002→ADR-003; ADR-003→ADR-001/002 | ADR-003 needs identity/version and deletion-state behavior for the rebuild design; its continuity requirements are fail-closed for initial acceptance. | Must initial rebuild acceptance require ADR-001 and ADR-002 acceptance, or only specific identity/deletion invariants? Identify those invariants if the latter. | Initial rebuild package only; no effect on evidence gathering or Phase 1 scope. The affected rebuild capability cannot claim its prerequisite is met until clarified. |
| 3 | ADR-003→ADR-004; ADR-004→ADR-003/005; ADR-005→ADR-003/004 | ADR-005 generation fencing is rebuild-specific; ADR-003 records an epoch; ADR-004 defines recovery authority. | Is ADR-004 acceptance required before initial rebuild generation/epoch fencing, or can that capability remain disabled/fail-closed until a later authorized phase? Does ADR-003 acceptance require ADR-005's generation-fencing decision first? | Rebuild generation/epoch capability only. Does not add ADR-004 or ADR-003 to Phase 1 core-write gates. |
| 4 | ADR-003→ADR-006; ADR-006→ADR-003 | ADR-006 normal acknowledgment/DLT is Phase 1; epoch-aware replay is recovery/rebuild-specific. | Does initial rebuild acceptance require ADR-006 replay semantics, or can replay remain disabled/fail-closed? Does ADR-006 acceptance gate the rebuild replay capability? | Initial rebuild and replay package. Normal Phase 1 processing remains in scope; replay capability stays unresolved. |
| 5 | ADR-004→ADR-006; ADR-006→ADR-004 | Epoch-aware replay is recovery/rebuild-specific; ADR-004 specifies authority and epoch validation. | Must ADR-004 acceptance precede epoch-aware replay, or can replay remain disabled/fail-closed until the applicable package is authorized? | Recovery/rebuild replay only; no Phase 1 normal-acknowledgment gate. |
| 6 | ADR-001→ADR-007; ADR-005→ADR-007; ADR-006→ADR-007; ADR-007→ADR-003/006 | Retention, replay, and rebuild-duration subjects are declared; ADR-003's initial acceptance can fail closed, while production recovery guarantees require approved objectives. | For each relationship, is ADR-007 acceptance required, or is a measured retention horizon required only for a named capability? Identify the capability and horizon. | Retention/recovery capability and production guarantees; no blanket initial-rebuild gate. |
| 7 | ADR-002→ADR-007; ADR-007→ADR-002 | ADR-002 explicitly conditions physical purge on recovery/replay horizons and a fence. | Does physical purge require ADR-007 acceptance specifically, or only a separately approved horizon/fence for that purge operation? | Physical purge only; initial tombstone behavior is unaffected. |
| 8 | ADR-004→ADR-007; ADR-007→ADR-004 | Both declarations connect recovery authority/epochs and recovery objectives. | Is either ADR acceptance a prerequisite for the other, or do these decisions only need compatible recovery-policy constraints? | Recovery-policy packages; no ordering is inferred. |
| 9 | ADR-003/004/006/007→ADR-008 and ADR-008→ADR-003/004/005/006/007 | Source ADRs identify telemetry, alerts, or operational ownership; ADR-008 requires signals and responders for critical failure scenarios. | Which exact signal, owner, alert, and runbook are required for each production package? Which links are contextual rather than readiness requirements? | Package-specific production readiness only. No global ADR-008 gate; unresolved signal details do not imply an ADR acceptance order. |
| 10 | ADR-006 DLT inspection/visibility and operator-authorized DLT re-drive/replay | ADR-006 §9 describes DLT inspection/metrics and authorized replay; D-006 and DEC-G refer to operator-controlled replay. None assigns inspection or non-epoch-aware re-drive to Phase 1. | Is operator-authorized DLT re-drive or replay without epoch-aware recovery permitted in an earlier implementation phase, or must it remain deferred until recovery/rebuild controls are established? Is inspection/visibility included in Phase 1? | Normal acknowledgment and DLT publication/failure semantics remain Phase 1. Inspection and re-drive/replay phase remains unresolved; no additional capability is authorized here. |

## Approval record

Record decision ID, outcome, approver(s), date, rationale, and any conditions.
An ADR status changes only after the required owners have approved it.
