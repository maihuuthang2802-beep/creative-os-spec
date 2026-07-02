# SPEC-OBJECT-006: Object Admission Policy

## Status

Draft.

## Purpose

Define the engineering contract for Object admission in Creative OS.

This specification defines WHAT the admission decision is, WHAT evidence satisfies each admission criterion, WHAT ordering governs admission preconditions, WHAT rejection means, and WHAT the promotion path is for entities that are not Objects by default. It does not define an admission API, admission tooling, approval workflow UI, or storage of admission records.

## Source Authority

This specification follows, in order of precedence:

- ADR-001: Object-Oriented Specification Kernel (locked)
- SPEC-001: Creative OS Kernel Specification (locked)
- SPEC-OBJECT-001: Kernel Object Specification (locked)
- SPEC-OBJECT-002: Object Identity and Namespace
- SPEC-OBJECT-003: Object Versioning
- SPEC-OBJECT-004: Object Metadata
- SPEC-OBJECT-005: Object Contract

The locked documents are constitutional. This specification MUST NOT reinterpret, weaken, or redesign them. Where this specification is ambiguous, the locked documents take precedence.

The seven admission criteria are established by ADR-001 and restated in SPEC-001 and SPEC-OBJECT-001. This specification does not add, remove, or weaken criteria. It defines how they are evaluated as a governed policy.

## Scope

This specification covers:

- admission as a governed decision: inputs, outputs, decision semantics
- per-criterion evaluation contracts for the seven admission criteria
- precondition ordering
- fail-closed rejection semantics and rejection records
- re-application after rejection
- the promotion path for non-Objects

This specification does not cover:

- admission API design (future SPEC-KERNEL-API-001)
- approval authority design (deferred to the Lifecycle and Approval Authority ADR named in ADR-001)
- storage of admission and rejection records (future SPEC-STORE-001)
- validation execution internals (future SPEC-VALIDATION-001)

## Admission as a Governed Decision

Admission is the governed decision that turns a candidate entity into a Kernel Object. Before admission there is no Object: no canonical identity is assigned, no Object version exists, no RelationshipEdges may use the candidate as an endpoint.

### Inputs

An admission decision MUST receive:

- the candidate Object definition: kind reference, requested canonical identity (or identity assignment request), metadata, kind-specific content, and initial version request
- the registered kind (SPEC-001 Object Registry)
- the resolvable governing contract version (SPEC-OBJECT-005)
- admission criteria evidence, where the governing contract requires explicit evidence
- provenance for the candidate
- requesting actor or process identity

### Outputs

An admission decision MUST produce:

- an admission record (admitted or rejected) with the evaluated inputs identified
- a ValidationResult for the admission evaluation (SPEC-001 §ValidationResult)
- an Event recording the decision (SPEC-001: all mutations of Kernel-governed state produce Events)
- on admission: the admitted Object at its initial version, with canonical identity assigned per SPEC-OBJECT-002 and lineage rooted per SPEC-OBJECT-003
- on rejection: a rejection record per the rules below, and no canonical identity assignment

### Decision Semantics

- Admission is atomic: the candidate is either fully admitted as an Object at an initial version, or not admitted at all. There is no partially admitted Object.
- Admission is explicit: the Kernel MUST NOT admit Objects through implicit file discovery, folder scanning, rendered artifact parsing, or import side effects (SPEC-001 §Registration: registration is explicit).
- Admission is deterministic for the same candidate, registry state, and contract versions.

## Precondition Ordering

Admission evaluation MUST verify preconditions in an order that fails fast and never assigns identity to an inadmissible candidate:

1. **Kind registered.** The candidate's kind is registered through the Object Registry. Unregistered kind: reject without evaluating further.
2. **Contract resolvable.** The governing contract version resolves through the Contract Registry (SPEC-OBJECT-005). Unresolvable contract: reject.
3. **Identity valid and collision-free.** The requested canonical identity satisfies SPEC-OBJECT-002 grammar and namespace rules, the namespace is registered and permitted, and collision detection passes against active, deprecated, retired, and reserved identities. Violation or collision: reject, fail closed.
4. **Admission criteria satisfied.** All seven criteria evaluate as satisfied under the per-criterion contracts below.
5. **Contract validation passes.** The candidate validates against the governing contract for the admission scope: required fields, metadata floor (SPEC-OBJECT-004), kind-specific structure, invariants, initial lifecycle state allowed by the lifecycle profile.
6. **Admission.** Identity is assigned, the initial immutable version is recorded, and admission outputs are produced.

Steps 1–3 are hard gates; the Kernel MUST NOT proceed past a failed gate. Steps 4–5 MAY be evaluated together, but the ValidationResult MUST distinguish criteria failures from contract validation failures.

## Per-Criterion Evaluation Contracts

An entity becomes a Kernel Object only if it is durable, addressable, versionable, reusable, contract-bearing, graph-relatable, and independently governable. Evaluation of each criterion follows these contracts. Where judgment is required, the governing contract and kind registration define the kind-specific evidence expectations; this specification defines the kind-independent floor.

### durable

Satisfied when the candidate has lasting value beyond a transient operation, temporary session, cache entry, or runtime execution.

- Evidence: the candidate represents a concept intended to outlive the process that created it, demonstrated by kind purpose, provenance, or contract declaration.
- Fails when: the candidate is scoped to a session, a cache lifetime, a single execution run, or exists only to serve a transient computation.

### addressable

Satisfied when the candidate can be assigned a stable identity and resolved independently.

- Evidence: a valid identity request under SPEC-OBJECT-002 that does not depend on file path, folder placement, rendered artifact location, or Product context for its meaning.
- Fails when: the only available identity is positional (path, index, offset), context-dependent, or unstable across storage and rendering.

### versionable

Satisfied when the candidate can preserve version lineage, compatibility, parentage, supersession, and replacement metadata.

- Evidence: the candidate has definable revision boundaries compatible with SPEC-OBJECT-003 immutable versions.
- Fails when: the candidate mutates continuously without meaningful revision boundaries (for example a live counter, a stream position, mutable session state).

### reusable

Satisfied when the candidate can be consumed by more than one Product, renderer, workflow, validation process, or Kernel-governed context.

- Evidence: at least one plausible consumer beyond the creating context, or a kind whose registered purpose is shared consumption. Actual second consumers are not required at admission; the capability is.
- Fails when: the candidate is meaningful only inside one Product's private runtime and its contract forbids external consumption — that is Product-private execution data, not an Object.

### contract-bearing

Satisfied when the candidate can be governed by a registered contract.

- Evidence: a resolvable governing contract version whose declarations the candidate can satisfy (SPEC-OBJECT-005).
- Fails when: no registered contract governs the kind, or the candidate's structure cannot be expressed under any registered contract for the kind.

### graph-relatable

Satisfied when the candidate can participate in graph-native RelationshipEdges.

- Evidence: the kind's contract declares relationship permissions (possibly empty participation at admission — an Object may have zero edges, per SPEC-OBJECT-001), and the candidate's identity is usable as an edge endpoint.
- Fails when: the candidate's identity cannot serve as a stable edge endpoint, or the candidate's semantics are inherently un-relatable (pure transient computation state).

### independently governable

Satisfied when the candidate can have lifecycle, validation, authority, approval, deprecation, and compatibility state independent of Product-private runtime state.

- Evidence: the kind's lifecycle profile applies to the candidate, and governance of the candidate does not require control over any Product's runtime.
- Fails when: the candidate's state is inseparable from a Product's runtime (its lifecycle would just mirror process state), or governance would require the Kernel to own Product behavior — which SPEC-001 prohibits.

## Fail-Closed Rejection

### Rejection Semantics

When any precondition or criterion fails, the Kernel MUST reject admission:

- No canonical identity is assigned. A rejected candidate reserves nothing (unlike deprecation tombstones, which apply only to admitted identities).
- No partial admission state persists: no Object, no version, no lineage root.
- The ValidationResult status is `invalid` and identifies every evaluated failure, not just the first, for gates 4–5. Gates 1–3 may fail fast individually.
- The rejection produces an Event.

### Rejection Records

A rejection record MUST identify:

- the candidate definition reference or fingerprint sufficient to correlate a re-application
- the requested identity, if any
- the failed gates, unmet criteria, and failed contract rules
- the evaluated kind version and contract version
- the requesting actor or process
- timestamp or evaluation context
- provenance

Rejection records are Kernel records, not Objects by default. They MAY be promoted per the promotion path below only if they meet admission criteria under a registered contract.

### Re-application

A rejected candidate MAY re-apply:

- Re-application is a new admission evaluation against current registry state; there is no penalty state, but there is also no shortcut — all gates re-evaluate.
- The Kernel MUST NOT auto-admit a previously rejected candidate because registry state changed; admission remains an explicit request.
- Correlated rejection records SHOULD be referenced in the new evaluation's provenance where available, so repeated failure patterns are visible to governance.

## Promotion Path for Non-Objects

The following are not Objects by default (ADR-001, SPEC-001, SPEC-OBJECT-001): transient execution runs, temporary UI state, cache entries, telemetry events, Product-private execution data, renderer intermediate buffers, and all generated artifacts (Markdown, websites, SDKs, prompts, schemas, agent context).

Promotion is the explicit path by which such an entity — or knowledge derived from it — becomes an Object:

1. **Motivation.** A durable, reusable concept is identified inside non-Object records (for example, a recurring telemetry pattern worth governing as an operational-record Object; reusable knowledge extracted from Product-private data, which ADR-001 requires to be promoted).
2. **Kind and contract.** A registered Object kind and contract MUST explicitly admit the promoted concept (SPEC-001: "They MUST NOT become Kernel-governed Objects unless a registered Object kind and contract explicitly admit them"). If no kind exists, one is registered first through the extension paths in SPEC-001.
3. **Candidate construction.** A candidate Object definition is constructed from the source records, with provenance identifying the source (SPEC-OBJECT-004 provenance rules). The source records themselves remain non-canonical; promotion copies knowledge into a governed Object, it does not reclassify the source in place.
4. **Standard admission.** The candidate passes the same admission evaluation as any other candidate — all gates, all seven criteria. Promotion grants no exemption.

Promotion MUST NOT be used to smuggle transient state into the Object model: a promoted Object must genuinely satisfy every criterion on its own merits. An Event, for example, becomes an Object only when it meets Object admission criteria and a contract governs it (SPEC-OBJECT-001 §Events).

## Deferred Authority Design

Admission decisions require a requesting actor or process, and rejection and admission records preserve that identity. WHICH actors hold admission authority, delegation rules, and approval escalation are governance design deferred to the Lifecycle and Approval Authority ADR named in ADR-001 Future Work, and to future SPEC-GOVERNANCE-001.

This specification requires only that:

- admission and rejection records identify the requesting actor or process
- where the governing contract or lifecycle policy requires approval for admission, the approval record requirements of SPEC-001 apply

## Admission Invariants

The following rules MUST never be violated:

- No entity becomes an Object without passing all seven admission criteria.
- Admission is atomic: full admission or no admission.
- Admission is explicit: never by file discovery, folder scanning, or import side effect.
- Kind registration and contract resolvability precede identity assignment.
- Identity is never assigned to a rejected candidate.
- Identity collisions fail closed (SPEC-OBJECT-002).
- Rejection identifies unmet criteria and failed rules in a structured record.
- Rejection produces an Event; admission produces an Event.
- Re-application re-evaluates all gates; nothing is auto-admitted.
- Promotion requires a registered kind and contract that explicitly admit the concept.
- Promotion grants no exemption from any gate or criterion.
- Generated artifacts, transient state, caches, and telemetry are never Objects by default.
- Admission evaluation is deterministic for the same candidate, registry state, and contract versions.

## Engineering Examples

These examples are conceptual. They are not storage schemas, API payloads, or implementation requirements.

### Example: Successful Admission of a Character Object

Input:

- candidate kind: `Character` (registered)
- governing contract: `contract:character` version `1` (resolvable)
- requested identity: `novel-studio:character:mai-lan` (namespace registered, no collision)
- criteria evidence: durable creative concept; identity valid; revision boundaries clear; consumable by scenes, dialogue, prompts; contract-governed; relatable to Scene and Dialogue kinds; lifecycle profile applies

Expected Kernel behavior:

- Gates 1–3 pass; criteria evaluate satisfied; contract validation passes.
- Object admitted at initial version with lineage root; admission record, ValidationResult `valid`, and admission Event produced.
- `relationship_refs`, `validation_refs`, `rendered_artifact_refs`, `event_refs` may start empty (SPEC-OBJECT-001).

### Example: Rejection — Transient Execution Run

Input:

- candidate kind: `ExecutionRun`
- durable: false; addressable: false; reusable: false; contract-bearing: false

Expected Kernel behavior (mirrors the SPEC-001 example):

- If `ExecutionRun` is not a registered kind, gate 1 rejects immediately.
- If registered experimentally, criteria evaluation fails `durable`, `addressable`, `reusable`, `contract-bearing`; ValidationResult `invalid` identifies all unmet criteria.
- No identity assigned. Candidate may remain Product-private runtime state.

### Example: Rejection — Identity Collision

Input:

- valid candidate for kind `ADR`, requested identity `core:adr:adr-001`
- `core:adr:adr-001` exists (retired, tombstoned)

Expected Kernel behavior:

- Gates 1–2 pass; gate 3 fails closed on collision with a tombstoned identity.
- Rejection record identifies the collision and the tombstone's resolution target.
- Criteria and contract validation are not reached; no identity assigned.
- Re-application requires a different id or an approved migration/supersession record (SPEC-OBJECT-002).

### Example: Promotion — Telemetry Summary to Operational Record Object

Input:

- recurring telemetry pattern summarized into a governed operational record concept
- new kind `OperationalRecord` registered with contract `contract:operational-record` version `1` that explicitly admits governed telemetry summaries

Expected Kernel behavior:

- Candidate constructed from telemetry sources with provenance `source_trust_level: machine-generated` and source references.
- Standard admission evaluation runs; raw telemetry events themselves remain non-Objects.
- On admission, the Object governs the summary knowledge; the telemetry stream remains operational data.

### Example: Rejected Promotion — Rendered Markdown as Object

Input:

- request to admit a generated Markdown file as an Object "because it is important"

Expected Kernel behavior:

- Rejected. Generated Markdown is a RenderedArtifact; it is derived, not canonical (Kernel invariant).
- The important knowledge inside it, if not already governed, is promoted by constructing a candidate Object of an appropriate kind from the canonical source — not by admitting the rendered file.

## Anti-patterns

The following are prohibited:

- admitting Objects by scanning folders, files, or rendered artifacts
- assigning identity before gates pass
- partial admission or provisional Objects outside the lifecycle model
- treating draft lifecycle state as a substitute for admission (draft Objects are admitted Objects)
- admitting entities that fail any criterion "temporarily, to fix later"
- promotion that reclassifies transient records in place instead of constructing governed candidates
- promotion without a registered kind and contract that explicitly admit the concept
- auto-admission on registry change without an explicit request
- swallowing rejection reasons in unstructured errors (SPEC-001: modules must not communicate decisions through unstructured prose errors only)
- rejection records that omit unmet criteria
- Product-side admission caches acting as admission authority
- exempting Kernel- or governance-internal records from criteria when admitting them as Objects

## Compatibility

Admission policy guards the long-term integrity of the Object model; its evolution must not grandfather in violations.

Compatible evolution MAY include:

- kind-specific evidence expectations added through contracts, provided the kind-independent floor here is not weakened
- richer rejection record content
- additional admission Events and audit detail

Incompatible changes MUST require migration records, compatibility validation, authority, evidence, and approval, including:

- changing the meaning of any criterion
- reordering or removing precondition gates
- weakening fail-closed rejection

Already-admitted Objects are never retroactively un-admitted by admission policy evolution; removal from the Object model happens only through governed lifecycle transitions (deprecation, retirement) with tombstone behavior per SPEC-OBJECT-002.

## Future Dependencies

The following future specifications depend on this document and MUST preserve its rules:

- SPEC-KERNEL-API-001 Object API — the logical admission operation, its inputs, outputs, and failure conditions.
- SPEC-VALIDATION-001 Validation Pipeline — execution of admission-scope validation and criteria evaluation.
- SPEC-STORE-001 Object Store and Snapshot Model — persistence of admission, rejection, and lineage records.
- SPEC-GOVERNANCE-001 Authority, Ownership, and Policy — WHO may request and approve admission; delegation and escalation.
- SPEC-EVENT-001 Event Model — admission and rejection Event structure.
- Lifecycle and Approval Authority ADR (named in ADR-001 Future Work) — approval authority semantics referenced but not designed here.
- Event, Runtime State, and Telemetry Boundary ADR (named in ADR-001 Future Work) — the boundary this policy's promotion path crosses.
