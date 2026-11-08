# Distributed Product Platform ADRs

These are cross-repository proposals for the Product Catalog -> Debezium ->
Kafka -> Product Search system. They are governance documents, not evidence
that proposed capabilities exist.

## Lifecycle and approval

All records in this package are `PROPOSED`. No approval is inferred from this
package, prior discussion, silence, or the previous implementation-readiness
verdict. The designated decision owners must record an explicit approval in the
decision register before an ADR is changed to `ACCEPTED`.

Status vocabulary:

- `PROPOSED`: drafted; no decision or implementation authority.
- `IN REVIEW`: evidence and alternatives are ready for review; not approved.
- `ACCEPTED`: explicitly approved by the named decision owner and required
  human approvers.
- `REJECTED`: an authorized human decision not to adopt the proposal.
- `DEFERRED`: intentionally postponed with a recorded blocker and revisit
  trigger.
- `SUPERSEDED`: replaced by a later accepted ADR.
- `DEPRECATED`: no longer applicable and not replaced by another ADR.

Evidence gathering and proposal drafting may proceed while the decision owner
is `Unassigned`. A named decision owner and required approvers are required
before acceptance, not before discovery or drafting. Implementation ownership
is assigned separately through implementation authorization.

### Allowed transitions

```text
PROPOSED -> IN REVIEW
IN REVIEW -> PROPOSED | ACCEPTED | REJECTED | DEFERRED
DEFERRED -> IN REVIEW
REJECTED -> IN REVIEW (exceptional reopening only)
ACCEPTED -> SUPERSEDED | DEPRECATED
```

- Return `IN REVIEW` to `PROPOSED` when substantive revisions are needed;
  preserve review history.
- Reopen `REJECTED` only when material new evidence or scope is recorded and
  the required human decision authority explicitly authorizes reopening.
  Append the reopening to the same record; do not erase the rejection.
- Mark an ADR `SUPERSEDED` only after its replacement is `ACCEPTED`; link both
  records. Use `DEPRECATED` only when there is no replacement and record the
  impact, effective date, and any migration status.
- Do not transition an accepted decision directly to `REJECTED` or `DEFERRED`.
  If it becomes unviable, preserve it and propose a replacement or deprecation.
- Authors and agents may propose status changes. Required human approvers make
  the decision; an ADR maintainer updates the status after the approval record
  is complete. An agent cannot approve an ADR or authorize implementation.
- Track implementation separately as `Not authorized`, `Authorized`,
  `In progress`, `Verified`, `Closed`, or `Abandoned`. `ACCEPTED` does not mean
  implemented or verified.

### Evidence and review

Every ADR must classify evidence in six categories: source code, automated
tests, infrastructure configuration, deployment, runtime, and operations.
Each category must contain evidence or be explicitly marked `UNKNOWN`,
`NOT FOUND IN INSPECTED SCOPE`, or `NOT APPLICABLE`. Configuration is not
deployment evidence; test results apply only to the tested environment and
versions. Use the [ADR template](TEMPLATE.md) and its evidence labels.

Re-review an ADR when a material dependency changes, a security boundary or
deployment architecture changes, new recovery or operational evidence emerges,
or a material decision assumption changes. Record the review trigger and
outcome; a trigger alone does not change the ADR status or authorize work.

## Decision records

Dependency declarations describe relationships; they do not establish ADR
acceptance order. `ADR ACCEPTANCE` means a specifically approved prior ADR is
required before another ADR may be accepted. `PACKAGE PREREQUISITE` applies
only to the named implementation capability. `PRODUCTION READINESS` applies
only before the affected capability is operated in production.
`COORDINATION/CONTEXT` does not itself create a gate. `UNRESOLVED` means the
relationship type or blocking scope has not been decided and is not a gate by
inference. Phase 1 membership identifies package decision scope, not a
directional order among its ADRs.

| ADR | Title | Status | Primary implementation owners | Declared dependencies |
|---|---|---|---|---|
| [ADR-001](ADR-001-aggregate-identity-and-versioning.md) | Aggregate Identity and Versioning | PROPOSED | product-catalog, product-search | ADR-002, ADR-003, ADR-005, ADR-006, ADR-007 |
| [ADR-002](ADR-002-durable-deletion-and-tombstones.md) | Durable Deletion and Tombstones | PROPOSED | product-catalog, product-search | ADR-001, ADR-003, ADR-005, ADR-007 |
| [ADR-003](ADR-003-snapshot-and-cdc-rebuild-protocol.md) | Snapshot and CDC Projection Rebuild Protocol | PROPOSED | product-search, platform-infrastructure, platform-gitops | ADR-001, ADR-002, ADR-004, ADR-005, ADR-006, ADR-007, ADR-008 |
| [ADR-004](ADR-004-recovery-epoch-and-authority.md) | Recovery Epoch and Disaster-Recovery Authority | PROPOSED | platform-infrastructure, platform-gitops, product-catalog, product-search | ADR-003, ADR-005, ADR-006, ADR-007, ADR-008 |
| [ADR-005](ADR-005-search-projection-consistency.md) | Search Projection Consistency and Conditional Writes | PROPOSED | product-search | ADR-001, ADR-002, ADR-003, ADR-004, ADR-006, ADR-007 |
| [ADR-006](ADR-006-kafka-consumer-and-dlt-semantics.md) | Kafka Consumer Acknowledgment and DLT Semantics | PROPOSED | product-search, platform-infrastructure | ADR-001, ADR-003, ADR-004, ADR-005, ADR-007, ADR-008 |
| [ADR-007](ADR-007-retention-wal-and-recovery-objectives.md) | Retention, WAL Capacity, and Recovery Objectives | PROPOSED | platform-infrastructure, product-catalog, product-search | ADR-002, ADR-003, ADR-004, ADR-006, ADR-008 |
| [ADR-008](ADR-008-observability-and-operational-ownership.md) | Distributed-System Observability and Operational Ownership | PROPOSED | all service/platform repositories | ADR-003, ADR-004, ADR-005, ADR-006, ADR-007 |

## Dependency classification

The table below classifies each of the 43 source declarations. `PHASE 1
SCOPE` does not imply an edge order. Only explicitly named capabilities carry
package or production gates. All other relationships remain `UNRESOLVED`;
the [decision register](../approval/decision-register.md#dependency-clarification-questions)
records the questions that require human clarification.

| Source ADR | Declares relationship to | Classification and scope |
|---|---|---|
| ADR-001 | ADR-002 | UNRESOLVED; both are in Phase 1 scope, with no directional acceptance order established. |
| ADR-001 | ADR-003 | UNRESOLVED; rebuild ordering. |
| ADR-001 | ADR-005 | UNRESOLVED; both are in Phase 1 scope; core conditional writes are Phase 1, but this edge creates no acceptance order. |
| ADR-001 | ADR-006 | UNRESOLVED; normal acknowledgment is Phase 1, while replay is later recovery/rebuild scope. |
| ADR-001 | ADR-007 | UNRESOLVED; retention. |
| ADR-002 | ADR-001 | UNRESOLVED; both are in Phase 1 scope, with no directional acceptance order established. |
| ADR-002 | ADR-003 | UNRESOLVED; rebuild source. |
| ADR-002 | ADR-005 | UNRESOLVED; both are in Phase 1 scope, with no directional acceptance order established. |
| ADR-002 | ADR-007 | Operational condition for physical tombstone purge only; does not gate initial tombstone behavior. ADR acceptance ordering remains UNRESOLVED. |
| ADR-003 | ADR-001 | UNRESOLVED; identity/version prerequisite classification for rebuild. |
| ADR-003 | ADR-002 | UNRESOLVED; deletion-state prerequisite classification for rebuild. |
| ADR-003 | ADR-004 | UNRESOLVED; epoch/authority acceptance ordering for rebuild. |
| ADR-003 | ADR-005 | PACKAGE PREREQUISITE: generation fencing for rebuild. It does not gate Phase 1 core conditional writes; ADR acceptance ordering remains UNRESOLVED. |
| ADR-003 | ADR-006 | UNRESOLVED; normal offset semantics versus recovery/rebuild replay scope. |
| ADR-003 | ADR-007 | Approved recovery objectives are required before claiming production recovery guarantees, not for initial rebuild acceptance when continuity checks fail closed. |
| ADR-003 | ADR-008 | COORDINATION/CONTEXT: rebuild signals are identified; this edge does not itself gate initial acceptance or require ADR-008 acceptance. |
| ADR-004 | ADR-003 | UNRESOLVED; recovery-authority/rebuild acceptance ordering. |
| ADR-004 | ADR-005 | UNRESOLVED; epoch enforcement ordering for rebuild-specific fencing. |
| ADR-004 | ADR-006 | UNRESOLVED; authority acceptance ordering for epoch-aware replay. |
| ADR-004 | ADR-007 | UNRESOLVED; recovery objectives. |
| ADR-004 | ADR-008 | COORDINATION/CONTEXT: alert ownership is relevant; no ADR-008 acceptance gate is stated. |
| ADR-005 | ADR-001 | UNRESOLVED; both are in Phase 1 scope, with no directional acceptance order established. |
| ADR-005 | ADR-002 | UNRESOLVED; both are in Phase 1 scope, with no directional acceptance order established. |
| ADR-005 | ADR-003 | PACKAGE PREREQUISITE: generation fencing for rebuild. It does not gate Phase 1 core conditional writes; ADR acceptance ordering remains UNRESOLVED. |
| ADR-005 | ADR-004 | UNRESOLVED; whether ADR-004 acceptance gates rebuild epoch fencing. |
| ADR-005 | ADR-006 | UNRESOLVED; both are in Phase 1 scope, but no directional acceptance order is established; replay remains later scope. |
| ADR-005 | ADR-007 | UNRESOLVED; inbox/tombstone retention scope. |
| ADR-006 | ADR-001 | UNRESOLVED; both are in Phase 1 scope, with no directional acceptance order established. |
| ADR-006 | ADR-003 | UNRESOLVED; epoch-aware replay is recovery/rebuild-specific, but acceptance ordering is not established. |
| ADR-006 | ADR-004 | UNRESOLVED; epoch-aware replay is recovery/rebuild-specific, but acceptance ordering is not established. |
| ADR-006 | ADR-005 | UNRESOLVED; both are in Phase 1 scope, with no directional acceptance order established. |
| ADR-006 | ADR-007 | UNRESOLVED; DLT/source retention scope. |
| ADR-006 | ADR-008 | COORDINATION/CONTEXT: alerting/ownership is relevant; it does not gate Phase 1 acknowledgment/DLT semantics. |
| ADR-007 | ADR-002 | Operational condition for physical tombstone purge; whether ADR-007 acceptance itself is required remains UNRESOLVED. |
| ADR-007 | ADR-003 | UNRESOLVED; rebuild duration and recovery-objective acceptance ordering. |
| ADR-007 | ADR-004 | UNRESOLVED; recovery epoch/retention relationship. |
| ADR-007 | ADR-006 | UNRESOLVED; DLT/replay retention relationship. |
| ADR-007 | ADR-008 | Operational-readiness requirement for the retention/WAL package where its capacity alarms apply; this does not imply ADR-008 acceptance. |
| ADR-008 | ADR-003 | PRODUCTION READINESS for observability of a rebuild capability, only when that capability is operated in production. |
| ADR-008 | ADR-004 | PRODUCTION READINESS for observability of recovery-authority operation, only when operated in production. |
| ADR-008 | ADR-005 | PRODUCTION READINESS for observability of production projection conflicts; not an ADR-005 acceptance prerequisite. |
| ADR-008 | ADR-006 | PRODUCTION READINESS for applicable production retry/DLT signals; not a Phase 1 processing or ADR acceptance prerequisite. |
| ADR-008 | ADR-007 | PRODUCTION READINESS for retention/capacity operation where those signals are required; not an ADR-007 acceptance prerequisite. |

The `COORDINATION/CONTEXT` and `PRODUCTION READINESS` classifications above
are limited to the evidence and capability named in each row. They do not
create a general gate for every edge involving observability.

## Phase 1 decision and authorization boundary

Phase 1 architectural decision scope comprises ADR-001, ADR-002, ADR-005
core conditional-write semantics, and ADR-006 normal acknowledgment/DLT
semantics. Each ADR must independently complete its human acceptance process;
these decisions have no implied acceptance sequence. Package implementation
requires separate explicit human authorization. Compatible event rollout
approval is a separate required gate and is not granted by this index.
Generation fencing and epoch-aware replay remain recovery/rebuild-specific.
DLT inspection/visibility and operator-authorized DLT re-drive/replay without
epoch-aware recovery remain UNRESOLVED as to phase.

## Evidence baseline

The proposals were grounded in static inspection of these local `main` HEADs
on 2026-11-05. No fetch was performed. The two service branches were behind
their locally recorded upstream tracking refs, so this is not a claim about
the latest remote state.

| Repository | Branch and inspected HEAD | Inspection limitation |
|---|---|---|
| ai-native-engineering | main, `fd63b976a670486289deaa428bed1a44e5508bbc` | Clean |
| product-catalog | main, `63b19ade9356d0a0d759243d2a51c5299dff12ba` | Two commits behind recorded origin/main; dirty worktree preserved |
| product-search | main, `42164291379c8962b336d5b52403541541806e79` | Three commits behind recorded origin/main; dirty worktree preserved; secondary worktrees excluded |
| platform-infrastructure | main, `0d91ef93ab9cdf608c203aeeaeb58094abe88a81` | Dirty worktree preserved |
| platform-gitops | main, `577420e6225c8f315925699ba56bdad87acc26a1` | Dirty worktree preserved |
| platform-observability | main, `de9c90e20c88ae4e639450eb15777d39835bb7c3` | README-only repository |

## Evidence baseline — 2026-11-08

This supplemental baseline was captured read-only before the governance
documentation edits. It records local checkout state only; no fetch was
performed, so `origin` comparisons reflect locally recorded tracking refs.
The historical 2026-11-05 baseline above is preserved unchanged.

| Repository | Branch and local HEAD | Working tree / tracking state | Stashes |
|---|---|---|---|
| ai-native-engineering | main, `4af3668077f4b061319f0f490d1ea106798cef76` | Pre-existing unstaged modification to `docs/architecture/adr/ADR-001-aggregate-identity-and-versioning.md`; no staged changes | None |
| product-catalog | main, `3f7b7785bb53115ff71a198bb55e1d036e89d06b` | Clean; ahead 1 / behind 2 | `stash@{0}: On main: Auto-stash: Save uncommitted changes before migration` |
| product-search | main, `738ac5b98095c9ab3751b5698a1b01107a5b5771` | Clean; ahead 1 | None |
| platform-infrastructure | main, `c1c891b96059875d2d50ffae096a6eef3c313617` | Clean | None |
| platform-gitops | main, `577420e6225c8f315925699ba56bdad87acc26a1` | Clean | None |
| platform-observability | main, `2154bcaf1514f3adba06cac887c6407685d64ade` | Clean | None |

Product Search linked worktrees captured in the same read-only inventory:

| Worktree branch | HEAD | Working-tree state |
|---|---|---|
| `copilot/worktree-2026-10-25T01-53-12-4985652d-e93f-4c7b-9e29-a43390a411d2` | `110899edbfd96b7c3d3c59d5b6c0e5b75f6dcfd7` | Clean |
| `copilot/worktree-2026-10-27T10-09-27-0443f6df-3565-43a2-b9d5-2f548ca233e5` | `3ca97c128d9e3f86e1854680b92f9ec53f18ace5` | Modified README, build files/wrapper, consumer, repository, and tests; untracked V3 migration and integration test |
| `copilot/worktree-2026-10-27T21-50-20-37345b51-8950-49ac-b841-65fedcd1ceac` | `155c8bfd6a4d24a6e4de0bd3d05819aeeb63eec9` | Clean |
| `copilot/worktree-2026-10-27T21-50-57-a3bf01c2-1a5a-4acf-bd4a-2233e142599c` | `f623ceddaed7bdffb56e98671c11fd97a31b85a0` | Modified `KafkaDlqIntegrationTest.java` |
| `copilot/worktree-2026-10-28T22-18-21-aef402d3-4191-43a4-831e-30d9ec29b7dd` | `96785eeb1a8c7f21c12d6210f8adf7100b3b1d78` | Clean |
| `copilot/worktree-2026-10-29T07-59-01-b4dd642b-f3a8-4a4e-9505-44fc8df88df0` | `96785eeb1a8c7f21c12d6210f8adf7100b3b1d78` | Clean |

Evidence labels used in the ADRs:

- **CONFIRMED**: directly visible in the inspected source/configuration.
- **PARTIALLY CONFIRMED**: some source evidence exists but material details are
  unresolved.
- **UNVERIFIED**: requires runtime, dependency-resolution, or operations
  evidence; no such evidence is claimed here.
- **INFERRED**: a conclusion supported by evidence but not directly verified.
- **UNKNOWN**: not established by the available evidence.
- **PROPOSED**: a future decision or capability.
- **APPROVED**: explicitly accepted by an authorized human and recorded with
  approver identity and date.
- **NOT IMPLEMENTED IN INSPECTED SOURCE**: not found in the cited application
  or configuration paths; this is not proof that no external process exists.

All source references identify the owning repository and a relative path.
They refer to the HEAD listed above unless a later evidence baseline is
explicitly recorded. Tests, builds, failure injection, databases, cloud
resources, and production behavior were not exercised for this package.

## Approval workflow

1. **Discovery:** inspect affected repositories and collect evidence by
   category. Discovery may proceed while owners are unassigned.
2. **Decision proposal:** draft an ADR with alternatives, trade-offs,
   dependencies, assumptions, and unknowns. Keep it `PROPOSED`.
3. **Technical review:** check evidence, contradictions, impacts, and
   unresolved questions; update review history.
4. **Human decision:** the named decision owner and required approvers accept,
   reject, or defer. Owner assignment is required before acceptance, not before
   discovery or drafting.
5. **Decision recording:** record outcome, approvers, date, rationale, and
   conditions before changing ADR status.
6. **Implementation authorization:** obtain separate human approval of scope,
   repositories, owners, test environment, acceptance criteria, and rollback.
7. **Verification:** validate against the accepted decision; record commands,
   environment/version details, results, and remaining gaps.
8. **Closure:** link findings to decisions, implementation PRs/commits, and
   verification evidence. Keep implementation status separate from ADR status.

Rejections, deferrals, reopening, supersession, and deprecation follow the
transition rules above. If implementation invalidates an accepted decision,
pause affected work as appropriate and propose a replacement; do not rewrite
the historical approval.
