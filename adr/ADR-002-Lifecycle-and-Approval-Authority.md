# ADR-002: Lifecycle and Approval Authority

## Status

Draft.

Amended by ADR-002-PATCH-001 (constitutional patch, post-Architecture-Audit): superseded lifecycle exits, Impact Class Reclassification, Kernel as System Actor, Root Authority Continuity requirement. Architecture direction unchanged.

## Source Authority

This ADR follows and extends, in order of precedence:

- ADR-001: Object-Oriented Specification Kernel (locked)
- SPEC-001: Creative OS Kernel Specification (locked)
- SPEC-OBJECT-001: Kernel Object Specification (locked)
- SPEC-OBJECT-002 … SPEC-OBJECT-006 (MS-001 Object Foundation drafts)

ADR-001 §Lifecycle Authority explicitly defers the lifecycle authority design to this ADR. This ADR MUST NOT reinterpret, weaken, or redesign the locked documents. Where this ADR is ambiguous, the locked documents take precedence.

## Context

ADR-001 made Creative OS object-centric. MS-001 completed the canonical Object model: identity, versioning, metadata, contracts, and admission are specified. Every one of those specifications requires authority — for lifecycle transitions, approvals, locks, namespace registration, tombstone reactivation, contract registration, and admission — and every one defers the question of WHO holds that authority.

Without a governance model, Products, Agents, Plugins, and Automation cannot safely modify canonical knowledge. Every actor would either be blocked or would invent its own approval process, which ADR-001 prohibits by principle: the Kernel is the single authority over object semantics.

This ADR establishes exactly one governance model for Creative OS.

## Problem

The system has Objects but no authority. Specifically unresolved:

- Who may create, modify, approve, reject, lock, supersede, deprecate, archive, restore, and migrate Objects.
- What separates a human decision from an automated one, and when automation may act alone.
- How approvals scale from a single reviewer to quorum decisions without inventing per-Product processes.
- How locked state can ever be corrected without breaking the "no silent mutation" invariant.
- How audit evidence is preserved so every state of every Object is explainable years later.

If each Product, Plugin, or AI agent answers these questions locally, canonical knowledge fragments into incompatible authority regimes — the exact failure ADR-001 exists to prevent.

## Decision

Creative OS SHALL use a single, Kernel-governed Lifecycle and Approval Authority model, defined by this ADR.

All lifecycle transitions, approvals, locks, and migrations for all Kernel-governed subjects (Objects, RelationshipEdges, contracts, kinds, namespaces, renderers, extensions, plugins) flow through this one model. No Product, Plugin, Agent, or Automation may define an alternative approval process for canonical knowledge.

## Governed Terms Mapping

This ADR uses the lifecycle vocabulary already established by the locked documents. Common governance terms map as follows and MUST NOT be introduced as separate states:

- "Review" = `proposed` state
- "Approved" = `accepted` state
- "Archived" = `retired` state
- "Locked" = the immutable lock property (see §Locking), not a lifecycle state
- "Restore" = a governed transition out of `deprecated` or `retired` (see §State Transitions)

## Authority Model

### Authority Principles

1. **Authority is granted, recorded, and validatable.** Every authority an actor holds traces to a governance record. The Kernel validates authority at transition time; it never infers authority from actor type alone.
2. **Authority is scoped.** Authority is granted per domain, per namespace, per kind, or globally — never implicitly across all of Creative OS.
3. **Separation of duties.** No actor may approve a change they authored, and no actor may be the sole approver of changes to their own authority.
4. **Accountability is human.** Every automated action operates under a delegation from an accountable human role. Automation extends human authority; it never originates authority.
5. **Fail closed.** Missing, expired, ambiguous, or disputed authority means the transition is rejected.

### Authority Roles

#### Chief Architect

The root governance authority for Creative OS architecture.

- May perform or approve every governed transition, globally.
- Sole authority for: constitutional locks (ADR/SPEC acceptance locks), administrative override, emergency recovery, changes to the governance model itself, reserved namespace allocation, tombstone reactivation.
- May delegate scoped authority to Domain Architects and define delegation policy.
- Accountable for the integrity of the governance model.

#### Domain Architect

Delegated architecture authority within one or more domains (for example `architecture`, `narrative`, `kernel-adjacent tooling`) or namespaces.

- May approve acceptance, supersession, deprecation, and migration within scope.
- May lock Objects within scope, except constitutional documents.
- May delegate review authority to Reviewers within scope.
- May not override locks outside scope, approve changes to governance policy, or expand their own scope.

#### Product Owner

Accountable authority for one Product's relationship to canonical knowledge.

- May request Object creation (admission requests), request changes, and propose drafts for kinds the Product consumes or introduces via extension.
- May approve transitions only for Objects whose governing contract explicitly assigns product-scope approval (low-impact classes; see §Approval Model), and never for shared `core` knowledge.
- Accountable for the Product respecting the Product boundary (see §Product Boundary).

#### Reviewer

Scoped evaluation authority.

- May review proposed Objects: record structured review outcomes (approve-recommendation, reject-recommendation, change-request) as evidence.
- A Reviewer's approval-recommendation is evidence toward an approval; it is not itself the approval unless the applicable approval policy names Reviewer as the approving role for that transition class.
- May not lock, supersede, migrate, or override.

#### Human Contributor

Default human authority.

- May create drafts, edit drafts they own or are invited to, submit drafts to review, and withdraw their own drafts.
- May not approve, reject on behalf of governance, lock, supersede, deprecate, restore, or migrate.

#### Automation Agent

An AI or scripted agent acting asynchronously under explicit delegation (for example: spec generators, consistency checkers, migration executors).

- May do what its delegation record grants, within §Automation limits.
- Every action records both the agent identity and the delegating human role.

#### Runtime Agent

An agent embedded in Product runtime (for example: a story-generation pipeline).

- May read canonical Objects and produce Product-private state and candidate drafts.
- May never perform lifecycle transitions directly, regardless of delegation. Runtime output enters governance only as a draft or admission request attributed to the Product Owner's delegation.

#### Plugin

A registered Kernel extension provider (SPEC-001 Plugin Registry).

- May register kinds, contracts, renderers, validation rules, and lifecycle policies through Kernel registries — each registration is itself a governed transition requiring approval per this model.
- Holds no approval authority. A plugin-declared lifecycle policy defines states and requirements; it never grants the plugin authority over transitions.

#### External System

Any system outside Creative OS governance (import sources, third-party services).

- Holds no authority. External input enters as provenance-tagged draft candidates (`source_trust_level` per SPEC-OBJECT-004) submitted under an accountable role's delegation.
- May never trigger transitions directly.

#### Kernel (System Actor)

The Kernel itself is a first-class audit actor: the constitutional actor for automatic, rule-bound enforcement. Validation failures and their consequences are attributed to the Kernel, not to an anonymous "system" or to whichever human happened to submit.

The Kernel MAY perform only:

- automatic validation (executing registered contracts and validation rules per SPEC-001)
- automatic rejection of a transition due to failed required validation
- recording validation evidence (ValidationResults)
- recording audit events (Events and audit tuples)

The Kernel MUST NOT:

- approve any transition
- modify canonical knowledge
- change governance policy, delegations, or impact classes
- override any authority

**Execution authority vs governance authority.** The Kernel is an execution authority: it mechanically enforces rules that governance authorities registered (contracts, validation rules, lifecycle policies). It exercises no judgment and holds no discretion — a Kernel rejection is the registered contract speaking, not a decision. Governance authority (the power to decide, approve, and change rules) belongs exclusively to the human roles and their delegations defined above. The Kernel therefore sits outside the authority precedence chain: it can block anything invalid, and it can permit nothing by itself.

### Authority Precedence

Chief Architect > Domain Architect (in scope) > Product Owner (in product scope) > Reviewer (in review scope) > Human Contributor > Automation Agent (within delegation) > Runtime Agent / Plugin / External System (no transition authority).

Higher authority may perform any transition a lower authority may perform within the same scope, subject to separation of duties.

The Kernel (System Actor) sits outside this chain: execution authority only, no governance rank.

### Root Authority Continuity

The Creative OS Governance Model SHALL support Root Authority Continuity: the Chief Architect authority MUST remain exercisable and transferable across loss, unavailability, or compromise of its current holder, without breaking the audit chain or the fail-closed principle.

This ADR intentionally does not design the continuity mechanism. Boards, multi-party control, succession rules, and recovery-of-root procedures are deferred to a future Root Authority Continuity ADR (see §Future Work). Until that ADR is accepted, the requirement stands as a constitutional obligation on the governance model, and no interim continuity practice may contradict this ADR.

## Lifecycle

### Canonical States

The canonical lifecycle for governed subjects:

```text
          ┌─────────────────────────────────────────────┐
          │                                             │
draft ──► proposed ──► accepted ──► deprecated ──► retired
  ▲          │            │  ▲           ▲   │       ▲
  │          ▼            │  │ (restore) │   │       │
  └────── rejected        │  └───────────┼───┘       │
  (rework as new          ▼              │           │
   draft revision)    superseded ────────┴───────────┘
                      (exits: superseded ──► deprecated,
                              superseded ──► retired)
```

- `draft` — mutable working state. New versions accumulate freely under SPEC-OBJECT-003 rules.
- `proposed` — submitted for review. Content frozen at the proposed version; changes return it to `draft`.
- `rejected` — review outcome refusing acceptance. Terminal for the proposed version; rework continues as new draft revisions.
- `accepted` — approved canonical state. Acceptance applies the immutable lock property (§Locking) to the accepted version.
- `superseded` — replaced by a governed successor (SPEC-OBJECT-003 supersession, SPEC-OBJECT-002 tombstones where identity changes). Superseded is not terminal: every superseded subject exits through `deprecated` (transition period while consumers migrate to the successor) or directly to `retired` (no remaining consumers). Per-transition rules in the table below.
- `deprecated` — discouraged, scheduled for retirement, still resolvable (SPEC-001 §Deprecation).
- `retired` — archived. Resolvable through tombstones only; excluded from active consumption.

These states match ADR-001 and SPEC-001 vocabulary exactly, adding only `rejected` (a review outcome ADR-001 implies but does not name) and `proposed` (already named in ADR-001's object model example). Kind-specific lifecycle profiles (SPEC-001) may add sub-states via contract, but MUST map every sub-state into exactly one canonical state and MUST NOT bypass any transition requirement below.

### Why "Locked" Is Not a State

ADR-001 and SPEC-001 define lock as *semantics* — "immutable lock semantics" applied by the `lock()` operation to Objects, edges, contracts, and snapshots — orthogonal to lifecycle. A locked draft snapshot and a locked accepted spec both exist. Making Locked a lifecycle state would fork the locked documents' model. This ADR therefore governs locking as a property (§Locking) and keeps the state machine as above.

## State Transitions

Every transition MUST record the full audit tuple (§Audit) and produce an Event (SPEC-001). Table defines minimums; kind contracts may strengthen, never weaken.

| Transition | Who may perform | Required approvals | Evidence | Validation | Rollback policy |
|---|---|---|---|---|---|
| (create) → `draft` | Human Contributor, Product Owner, Automation Agent (delegated); via admission per SPEC-OBJECT-006 | None beyond admission gates | Provenance, source trust level | Full admission evaluation (SPEC-OBJECT-006) | Delete of draft allowed by author or higher; identity of admitted draft still tombstones if withdrawn after any external reference |
| `draft` → `draft` (revise) | Draft author, invited contributors, delegated Automation Agent | None | Revision provenance | Contract validation per SPEC-OBJECT-003/005 | New version supersedes prior draft version; lineage preserved |
| `draft` → `proposed` | Draft author or Product Owner | None (submission, not approval) | Complete candidate, self-review checklist per contract | Full contract validation MUST pass before submission is accepted | Author may withdraw back to `draft` at any time before decision |
| `proposed` → `rejected` | Reviewer (recommendation) + approving role per policy; Domain Architect; Chief Architect. Kernel (System Actor) auto-rejects on failed required validation | Per approval policy for the subject's impact class; none for Kernel auto-rejection (validation is the decision) | Structured review findings; failed ValidationResults where applicable | Rejection reasons recorded as structured records, never prose-only (SPEC-001) | Rework as new draft revision; no erasure of rejection record |
| `proposed` → `accepted` | Approving role per approval policy (§Approval Model) | Single / multi / quorum per impact class | Review recommendations, passing ValidationResults, impact analysis for shared kinds | Full validation incl. relationship and compatibility scopes | Only via `superseded` or `deprecated`; acceptance is never silently undone |
| `accepted` → `superseded` | Domain Architect (in scope), Chief Architect | Same approval class as acceptance of the successor | Successor reference, supersession rationale, migration metadata where incompatible | SPEC-OBJECT-003 supersession + SPEC-OBJECT-002 tombstone rules | Reversal only by superseding the successor; history never rewritten |
| `superseded` → `deprecated` | Domain Architect (in scope), Chief Architect | Per impact class | Successor acceptance record, deprecation reason, migration guidance for remaining consumers (SPEC-001 §Deprecation) | Compatibility validation of remaining consumers; successor resolvability check | Restore path below applies from `deprecated`; supersession record never erased |
| `superseded` → `retired` | Domain Architect (in scope), Chief Architect | Per impact class; retention policy consulted (SPEC-OBJECT-004) | Successor acceptance record; impact analysis confirming no active consumers, or explicit acceptance of breakage with migration metadata | Tombstone creation validated (SPEC-OBJECT-002); successor resolvability check | Restore only via `retired` → `deprecated` (exceptional, Chief Architect); forward transitions only |
| `accepted` → `deprecated` | Domain Architect (in scope), Chief Architect; Product Owner only for product-scoped kinds per contract | Per impact class | Deprecation reason, replacement reference and migration guidance where applicable (SPEC-001 §Deprecation) | Compatibility validation of consumers | Restore path below |
| `deprecated` → `retired` | Domain Architect (in scope), Chief Architect | Per impact class; retention policy consulted (SPEC-OBJECT-004) | Confirmation no active consumers per impact analysis, or explicit acceptance of breakage with migration metadata | Tombstone creation validated (SPEC-OBJECT-002) | Restore path below (exceptional) |
| `deprecated` → `accepted` (restore) | Domain Architect (in scope), Chief Architect | Same class as original acceptance | Restoration rationale, re-validation results | Full re-validation against current contract versions | Restoration is a forward transition with full audit; never an erasure of the deprecation record |
| `retired` → `deprecated` (restore, exceptional) | Chief Architect only | Multi-approval minimum | Restoration rationale, tombstone review, re-validation | Full re-validation; identity continuity check (SPEC-OBJECT-002 tombstone reactivation) | Forward transition only; tombstone history preserved |
| (migrate) any version change classified `incompatible-with-migration` | Domain Architect (in scope) or Chief Architect authorizes; delegated Automation Agent may execute | Per impact class; migration metadata mandatory (SPEC-001 §Migration) | Source/target versions, affected kinds, rollback or supersession metadata | Compatibility validation; post-migration validation required | Rollback per the migration's own recorded rollback metadata; a failed migration never leaves partial canonical state |

Cross-cutting rules:

- Separation of duties applies to every approval: author ≠ approver.
- A transition without the required audit tuple is invalid and MUST be rejected by the Lifecycle Manager (SPEC-001).
- No transition may skip states except where the table defines the edge (for example there is no `draft` → `accepted`).

## Approval Model

### Impact Classes

Every governed subject has an impact class, assigned by its kind contract:

- **Class C — Constitutional.** ADRs, kernel SPECs, governance policy, reserved namespace changes, contract versions governing `core` kinds.
- **Class S — Shared.** `core` and cross-product Objects, kinds, contracts, relationship types.
- **Class P — Product-scoped.** Objects in product/plugin namespaces consumed within one Product boundary.
- **Class O — Operational.** Governed operational records, low-impact metadata-only revisions explicitly listed by contract.

### Approval Requirements per Class

- **Class C:** multi-approval — Chief Architect plus at least one Domain Architect of the affected domain, plus at least one independent Reviewer recommendation. Quorum where a governance policy defines a board.
- **Class S:** Domain Architect approval plus at least one Reviewer recommendation.
- **Class P:** single approval by Product Owner or Domain Architect; Reviewer recommendation per contract.
- **Class O:** single approval; MAY be delegated to an Automation Agent within §Automation limits.

### Impact Class Reclassification

An Object's impact class may need to change as reuse grows: a Character created for one novel (Class P) later consumed by a comic Product and a marketing Product carries shared risk (Class S). The classification MUST follow the actual blast radius, not the original intent.

Reclassification rules:

- **Reclassification is a governed transition.** It changes governance behavior of a canonical subject and therefore requires the full transition machinery: authority, evidence, validation, and the complete audit tuple (§Audit). It produces an Event.
- **Authority.** Upward reclassification (P → S, O → P, any → C): Domain Architect in scope for targets up to Class S; Chief Architect for any reclassification to Class C. Downward reclassification (S → P, P → O): Chief Architect only — reducing scrutiny on shared knowledge is higher-risk than increasing it.
- **Evidence.** Consumer and impact analysis showing which Products, Plugins, workflows, and renderers consume the subject; rationale tying the target class to actual reuse; for downward moves, evidence that prior consumers no longer exist or have migrated.
- **Validation.** The Validation Engine validates that the target class's approval requirements are satisfiable for the subject's kind contract, and that no pending transition on the subject is in flight.
- **Highest class governs the transition.** The reclassification transition itself is approved under the requirements of the HIGHER of the current and target class. Moving P → S requires Class S approval; moving S → P also requires Class S approval (and Chief Architect authority per the downward rule).
- **History preserved.** Prior classifications, their effective periods, and the reclassification records are permanent audit history. Approvals granted under an earlier class remain valid for the versions they approved; reclassification never retroactively invalidates past decisions, it changes requirements for future transitions.
- **No redesign.** Reclassification moves subjects between the four existing classes (C, S, P, O). It never creates new classes or per-Product class variants.

Kind contracts MAY define automatic reclassification *triggers* (for example: first cross-product RelationshipEdge to a Class P subject flags it for review), but the trigger only opens a governed reclassification request — the transition itself always follows the rules above. No automatic silent reclassification.

### Quorum

Where a governance policy defines an approval board for a scope, quorum = majority of board members, and MUST include the highest-ranked role the class requires. Quorum records identify every voter and vote.

### Escalation

- Any Reviewer or approver may escalate a decision one authority level with a recorded reason.
- Rejected escalations are recorded; repeated escalation of the same subject goes to Chief Architect.
- Deadlocks (no decision within the policy-defined review window) auto-escalate one level. Escalation never auto-approves.

### Delegation

- Delegation is a governed record: delegator, delegate, scope, granted transitions, impact-class ceiling, expiry, revocation conditions.
- Delegation is always narrower than the delegator's own authority and never includes the right to re-delegate unless explicitly granted.
- Delegations to Automation Agents additionally carry §Automation constraints.
- Expired or revoked delegation fails closed.

### Conflict Resolution

- Two conflicting decisions on the same subject: the higher authority prevails; equal authority conflicts escalate.
- Conflict between an approval and a failing required ValidationResult: validation prevails; no authority may approve past a failing required validation (approval never bypasses Kernel validation — ADR-001 anti-pattern).
- Conflict between this model and any Product/Plugin process: this model prevails, categorically.

## Locking

### Immutable Lock Property

Lock is an orthogonal property applied by the `lock()` operation (SPEC-001) with authority, evidence, and approval:

- Acceptance of Class C and Class S subjects MUST apply the lock to the accepted version.
- A locked version can never be mutated. Change happens only through new versions, supersession, deprecation, or migration — each fully governed.
- Locks survive snapshots, rendering, and storage changes.

### Constitutional Locks

ADRs and kernel SPECs, once accepted, carry a constitutional lock: only Chief Architect may authorize supersession, and only through a successor document. ADR-001, SPEC-001, and SPEC-OBJECT-001 hold this lock now.

### Temporary Locks

A scoped, expiring lock may freeze a subject during review, migration, or dispute:

- Applied by Domain Architect (in scope) or Chief Architect, with reason and expiry.
- Blocks all transitions and new versions for the duration except the lock holder's release.
- Expiry auto-releases; expired temporary locks never linger as implicit authority.

### Administrative Override

Chief Architect only. Override may force-release a temporary lock or force a transition — but MUST:

- record the full audit tuple plus an override justification
- never mutate a locked version's content (even override respects version immutability; override redirects governance, it does not rewrite history)
- be reviewed after the fact by the governance board where one exists

### Emergency Recovery

For canonical-state corruption or a compromised authority:

- Chief Architect declares recovery with a recorded scope and reason.
- Recovery may suspend delegations, freeze transitions in scope (blanket temporary lock), and authorize restorative migrations.
- Every recovery action is audited identically to normal operations; recovery grants speed, never silence.
- Post-recovery review is mandatory and its findings are recorded as evidence.

## Audit

Every lifecycle change, approval, rejection, lock, override, delegation, and recovery action MUST record:

- **Actor** — the acting identity; for automation, both agent identity and delegating human role; for automatic validation, rejection, and evidence recording, the Kernel (System Actor).
- **Timestamp** — or governed evaluation context.
- **Reason** — structured rationale; never prose-only (SPEC-001 module rules).
- **Evidence** — review records, ValidationResults, impact analysis, migration metadata, as the transition requires.
- **Previous state** — state and subject version before the change.
- **New state** — state and subject version after the change.

Audit records are Kernel-governed records, immutable once written, preserved across snapshots, migration, and storage changes (SPEC-001 §Shutdown, §Compatibility). They are not Objects by default; promotion follows SPEC-OBJECT-006. Every audit-relevant action also produces an Event; SPEC-EVENT-001 will define Event structure and MUST carry this tuple.

## Automation

### What AI and Automation May Do

Under a valid delegation record:

- **Create:** draft Objects, candidate revisions, admission requests. Always allowed within delegation scope; everything lands in `draft`.
- **Modify:** draft versions only. Never accepted, deprecated, or retired subjects.
- **Reject:** automated rejection is allowed in exactly one form — a failing required ValidationResult auto-rejects a `proposed` transition. That rejection is attributed to the Kernel (System Actor), not to any agent: it is the Kernel enforcing contracts, not agent judgment. Judgment-based rejection requires a human role or an explicit Class O delegation.
- **Approve:** only Class O subjects, only under an explicit delegation naming the subject scope, and never for anything the same agent (or same agent lineage) authored — separation of duties applies to automation identically.
- **Recommend:** for all classes, agents may produce review recommendations as evidence. Recommendations carry `source_trust_level: machine-generated` provenance.
- **Execute migrations:** mechanically execute a human-authorized migration; authorization itself is never automated.

### What AI and Automation May Never Do

- Approve Class C, S, or P transitions.
- Approve or reject its own work.
- Lock, override, restore, or perform emergency recovery.
- Originate authority, expand its delegation, or delegate onward.
- Act without a resolvable, unexpired delegation record — fail closed.

### Rationale

Automation multiplies throughput on draft production, validation, and evidence gathering — the volume work at 100,000+ Objects scale. Judgment over canonical shared knowledge stays human because accountability stays human (§Authority Principles).

## Product Boundary

- **Can Products modify Objects?** Not directly. A Product never mutates canonical state. It submits change requests or draft revisions through governance under Product Owner authority.
- **Can Products create Objects?** Yes, via admission requests (SPEC-OBJECT-006) in registered product namespaces, under Product Owner or delegated authority. Shared (`core`) Object creation additionally requires Domain Architect approval at acceptance.
- **Can Products request changes?** Yes — change requests are first-class governed inputs: recorded, triaged under this model, and auditable. A Product may also propose promotion of product-private knowledge to canonical Objects, which ADR-001 requires when knowledge becomes reusable.

A Product embedding its own approval flow for canonical knowledge violates this ADR. Product-internal approval of product-private state remains the Product's own business (ADR-001: Products own operational state).

## Plugin Boundary

- **Can Plugins modify Objects?** No. Same rule as Products.
- **Can Plugins register Objects?** Plugins register kinds, contracts, renderers, validation rules, and lifecycle policies through Kernel registries (SPEC-001); each registration is a governed transition approved per this model (Class S by default). Objects of plugin-registered kinds are created through normal admission by authorized actors.
- **Can Plugins approve?** Never. A plugin-declared lifecycle policy shapes state requirements for its kinds; it grants the plugin no seat in any approval.

## Non Goals

This ADR does not define:

- APIs (SPEC-KERNEL-API-001)
- storage of governance records (SPEC-STORE-001)
- authentication or identity-proofing of actors
- UI or review tooling
- Product-internal processes for product-private state
- Event structure (SPEC-EVENT-001)

## Consequences

Positive:

- Every MS-001 authority reference now resolves: admission authority (SPEC-OBJECT-006), tombstone reactivation and namespace registration (SPEC-OBJECT-002), contract approval (SPEC-OBJECT-005), supersession and migration authority (SPEC-OBJECT-003).
- Exactly one governance model exists; Products, Plugins, and Agents cannot invent authority.
- Automation gets a safe, explicit operating envelope instead of an implicit ban or implicit trust.
- Locked state is correctable without silent mutation: supersession, restoration, and override all leave full history.

Costs and trade-offs:

- Governance overhead on every canonical change; Class O and delegation exist precisely to keep low-impact throughput cheap.
- Chief Architect is a single point of authority; §Root Authority Continuity makes continuity a constitutional requirement, with the mechanism deferred to a future Root Authority Continuity ADR.
- Impact-class assignment adds a design duty to every kind contract.

## Alternatives Considered

### Per-Product Approval Processes

Each Product governs the Objects it cares about. Rejected: recreates product-owned canonical authority, which ADR-001 prohibits; shared knowledge would fragment into incompatible regimes.

### Flat Two-Role Model (Admin / Contributor)

Simpler, but cannot express domain delegation, product-scoped approval, automation envelopes, or separation of duties at 500-Product scale. Rejected as under-specified for the stated scale constraints.

### Locked as a Lifecycle State

Matches some intuition but contradicts ADR-001/SPEC-001, where lock is an orthogonal semantics applied also to drafts' snapshots, edges, and contracts. Rejected for consistency.

### Full Automation Parity (AI approves everything under thresholds)

Rejected: accountability must remain human for shared canonical knowledge; validation-based auto-rejection plus Class O delegation captures the safe subset.

## Anti-patterns

The following are prohibited:

- any approval process for canonical knowledge outside this model
- approving one's own work, human or automated
- authority inferred from actor type, tool access, or repository permissions instead of governance records
- approvals that bypass failing required validation
- silent mutation of locked or accepted versions, including by override
- automation acting on expired, revoked, or absent delegation
- runtime agents performing lifecycle transitions
- plugins or external systems holding approval authority
- prose-only audit trails
- erasing rejection, deprecation, or override history
- treating `metadata.status` or rendered artifacts as lifecycle authority (SPEC-OBJECT-004 invariant)

## Compatibility

- All lifecycle vocabulary matches ADR-001/SPEC-001; `proposed` and `rejected` are additive and map cleanly onto existing transition rules.
- Existing MS-001 draft specifications require no changes: their deferred authority references bind to this model.
- Kind-specific lifecycle profiles (SPEC-001) remain valid as contract-defined refinements mapping into canonical states.
- Future changes to this governance model are Class C transitions governed by this model itself.

## Future Work

- SPEC-GOVERNANCE-001 Authority, Ownership, and Policy — operationalizes roles: delegation record structure, board composition, review windows, scope grammar.
- Root Authority Continuity ADR — the concrete continuity mechanism required by §Root Authority Continuity (succession, multi-party control, recovery of root). Deferred by design.
- SPEC-EVENT-001 Event Model — Event structure carrying the audit tuple.
- SPEC-VALIDATION-001 Validation Pipeline — execution of transition validation.
- SPEC-KERNEL-API-001 Object API — logical operations for transitions, approvals, locks, and delegations.
- Scalability and Indexing ADR — audit record volume at millions of transitions.

## Final Decision

Creative OS SHALL have exactly one Lifecycle and Approval Authority model, defined here. Lifecycle states are `draft`, `proposed`, `rejected`, `accepted`, `superseded`, `deprecated`, `retired`; lock is an orthogonal immutable property. Authority belongs to recorded, scoped, expiring grants held by Chief Architect, Domain Architects, Product Owners, Reviewers, and Human Contributors; Automation Agents act only under human delegation with separation of duties; Runtime Agents, Plugins, and External Systems hold no transition authority; the Kernel (System Actor) holds execution authority only — it validates, auto-rejects on failed validation, and records evidence, but never approves, modifies, or overrides. Every transition requires recorded actor, timestamp, reason, evidence, previous state, and new state, validated by the Kernel, failing closed. No Product invents approval. No Agent invents authority.
