# SPEC-OBJECT-005: Object Contract

## Status

Draft.

## Purpose

Define the engineering contract for Object contracts in Creative OS.

This specification defines WHAT an Object contract is, WHAT it must declare, WHAT `contract_ref` resolution means for Object validity, and WHAT rules govern contract evolution and extension. It does not define a schema language, a validation engine implementation, a registry storage design, or an API.

## Source Authority

This specification follows, in order of precedence:

- ADR-001: Object-Oriented Specification Kernel (locked)
- SPEC-001: Creative OS Kernel Specification (locked)
- SPEC-OBJECT-001: Kernel Object Specification (locked)
- SPEC-OBJECT-002: Object Identity and Namespace
- SPEC-OBJECT-003: Object Versioning
- SPEC-OBJECT-004: Object Metadata

The locked documents are constitutional. This specification MUST NOT reinterpret, weaken, or redesign them. Where this specification is ambiguous, the locked documents take precedence.

SPEC-001 defines the Contract Registry module and §Kernel Contracts. This specification details the Object contract as consumed through `contract_ref`. It does not redefine the Contract Registry, and it does not cover RelationshipEdge contracts, renderer contracts, or extension contracts beyond their interaction with Object contracts.

## Scope

This specification covers:

- Object contract identity and versioning obligations
- required contract declarations
- `contract_ref` resolution semantics and Object validity
- contract evolution: compatible and incompatible change
- contract extension boundaries for Products and Plugins

This specification does not cover:

- schema language selection or grammar
- Validation Engine execution (future SPEC-VALIDATION-001)
- RelationshipEdge contract internals (future SPEC-GRAPH-001)
- renderer contract internals (future SPEC-RENDER-001)
- Contract Registry storage or API design

## Contract Position in the Object Model

A contract is the governed definition of what makes an Object of a kind valid: schema, invariants, required fields, allowed fields, relationship permissions, validation rules, lifecycle rules, and compatibility claims (ADR-001 §Kernel Primitives).

An Object never inlines its contract. It references the governing contract through `contract_ref` (SPEC-OBJECT-001). This separation is what allows the Kernel to version, validate, migrate, and evolve rules consistently across 100,000+ Objects without touching each Object.

A contract may itself be a Kernel primitive, a Kernel record, or a Kernel Object, depending on Object admission criteria (SPEC-OBJECT-001 §Adjacent Primitive and Object Boundary). This specification's rules apply in all three classifications.

## Contract Identity and Versioning

### Identity

Every contract MUST have a stable identity under SPEC-OBJECT-002 identity rules. Contract identities belong to the reserved `contract` namespace.

Contract identity MUST NOT encode version; a versioned contract reference combines contract identity with an explicit version selection (SPEC-OBJECT-002 §Whole-ID Rules).

### Versioning Obligations

Contracts are versioned in the Contract Version domain (SPEC-001 §Version Model). Contract versions MUST:

- be registered through the Contract Registry before use
- preserve version lineage: parent, supersedes, replaced_by, compatibility lineage — the same lineage concepts as SPEC-OBJECT-003, applied within the Contract Version domain
- be immutable once registered: a registered contract version never changes; changes create new contract versions
- declare compatibility with prior versions where applicable
- require migration metadata for incompatible changes (SPEC-001 Contract Registry failure conditions)

## Required Contract Declarations

Every Object contract MUST declare the following. This list restates SPEC-001 §Object Contract and binds it to the Object model:

### Governed Kinds

The Object kinds this contract governs. Every governed kind MUST be registered or part of the same approved registration batch (SPEC-001 registerObjectKind preconditions).

### Required Primitive Fields

Which of the Object's conceptual fields (SPEC-OBJECT-001 §Kernel Object Required Fields) carry kind-specific requirements beyond the universal floor. The contract MUST NOT remove or weaken any universally required field.

### Required and Allowed Metadata

Which metadata values are required and allowed for the kind, building on the SPEC-OBJECT-004 floor:

- constraints on the ten required metadata fields
- which optional governance metadata fields are allowed
- allowed value sets for `status`, `domain`, `visibility`, and governance labels

### Allowed Field Structure

The kind-specific content structure of the Object beyond the universal fields: what fields exist, which are required, which are optional, and their value constraints. Expressed as engineering requirements; the schema language is an implementation concern.

### Invariants

Rules that must always hold for a valid Object of the kind. Invariants MUST be non-contradictory; the Contract Registry rejects contracts with contradictory invariants (SPEC-001).

### Lifecycle Rules

- required lifecycle states for the kind
- allowed lifecycle transitions
- which transitions require authority, evidence, and approval records beyond the Kernel-wide floor

Lifecycle rules in a contract reference lifecycle policy; the Lifecycle Manager remains the enforcement authority (SPEC-001).

### Relationship Permissions

- which relationship types Objects of the kind may participate in
- as source, as target, or both
- cardinality expectations where the kind requires them

Relationship permissions reference registered relationship types or valid pending registrations (SPEC-001 §Contract Validation). Edge-side rules belong to RelationshipEdge contracts; the Object contract declares participation permissions only.

### Validation Rules

References to the validation checks required for the kind: syntax, semantic, contract, lifecycle, relationship, and compatibility validation scopes (SPEC-OBJECT-001 §Validation). The contract declares WHICH checks apply; the Validation Engine executes them.

### Renderer Eligibility

Which renderer targets may consume Objects of the kind. Eligibility declaration only; renderer capability and compatibility remain governed by the Renderer Interface (SPEC-001).

### Compatibility Rules

Explicit rules for what constitutes compatible evolution of Objects of the kind and of the contract itself:

- which Object changes are compatible (SPEC-OBJECT-003 classification input)
- which contract version transitions are compatible for existing Objects
- migration and deprecation metadata requirements for incompatible change

Compatibility rules MUST be explicit. Absence of compatibility rules is a contract validation failure, not an implicit "everything is compatible."

## contract_ref Resolution Semantics

`contract_ref` is the Object's reference to its governing contract and version selection (SPEC-OBJECT-001 §contract_ref).

Resolution rules:

- `contract_ref` MUST resolve to a registered contract version through the Contract Registry.
- If `contract_ref` cannot be resolved, the Object MUST be invalid (SPEC-OBJECT-001). This is unconditional: no fallback contract, no best-effort validation.
- Every admitted Object version records the contract version that governed it (SPEC-OBJECT-003 §Object Version and Contract Version). Validation of a revision uses that recorded contract version unless a validation request explicitly selects otherwise.
- If the referenced contract version is deprecated, the Object MAY remain valid only where the contract's compatibility rules allow it (SPEC-OBJECT-001). Deprecated contracts remain resolvable until retired (SPEC-001 §Deprecation).
- If the referenced contract version is retired, resolution follows lifecycle and compatibility rules; Objects still referencing a retired contract version are invalid for scopes requiring an effective contract, unless an approved migration path applies.

## Contract Evolution

### Compatible Evolution

A new contract version is compatible when every Object valid under the prior version remains valid under the new version, per the contract's own compatibility rules.

Compatible evolution MAY include:

- adding optional fields
- adding allowed metadata values
- adding relationship permissions
- adding renderer eligibility
- adding validation rules classified as warnings
- relaxing a constraint in a way that keeps all previously valid Objects valid

Existing Objects remain governed by their recorded contract version. Adopting a newer compatible contract version is a compatible Object revision (SPEC-OBJECT-003).

### Incompatible Evolution

A new contract version is incompatible when a previously valid Object could become invalid: removing fields, adding required fields, narrowing allowed values, tightening invariants, removing relationship permissions or lifecycle states.

Incompatible contract evolution MUST:

- carry migration metadata (SPEC-001 §Migration): source version, target version, affected kinds, classification, authority, evidence, approval where required, validation requirements, rollback or supersession metadata where applicable
- be rejected by the Contract Registry when migration metadata is missing (SPEC-001 Contract Registry failure conditions)
- leave existing Object versions valid under their recorded contract version; migration of Objects to the new contract version follows SPEC-OBJECT-003 `incompatible-with-migration` rules

### Contradiction and Rejection

The Contract Registry MUST reject a contract version when:

- invariants are contradictory
- governed kinds are unknown and not part of the same approved batch
- relationship permissions reference unknown relationship types without valid pending registration
- compatibility rules are absent or incomplete
- the version claims compatibility that compatibility validation disproves

## Extension Boundaries

Contracts are extended by registration, never by mutation.

- Products and Plugins introduce contracts only through the extension paths in SPEC-001 (§Adding Products, §Adding Plugins, §Adding Object Types): register new contracts or new compatible contract versions through the Contract Registry.
- A registered contract version is immutable. No Product, Plugin, renderer, or Application may modify it in place, extend it by side effect, or override its rules for their own consumption.
- A Plugin-declared contract routes through the Contract Registry (SPEC-001 Plugin Registry) and is Kernel-governed from that point; the Plugin does not retain override authority.
- A Product needing different rules registers a new kind with a new contract, or proposes a compatible contract version — it MUST NOT fork contract semantics into Product-private validation.
- Contract extension MUST NOT weaken Kernel invariants, Object admission criteria, or the universal Object field floor (SPEC-OBJECT-001).

## Contract Invariants

The following rules MUST never be violated:

- Every Object references its governing contract through `contract_ref`; contract rules are never inlined per-Object.
- Contracts are registered and versioned before use.
- Contract identities live in the reserved `contract` namespace and never encode version.
- Registered contract versions are immutable.
- Unresolvable `contract_ref` makes the Object invalid, unconditionally.
- Every admitted Object version records its governing contract version.
- Compatibility rules are explicit; their absence is a contract validation failure.
- Incompatible contract change without migration metadata is rejected.
- Contradictory invariants are rejected at registration.
- Contracts are extended by registration, never by mutation or Product-private override.
- Contract extension never weakens Kernel invariants, admission criteria, or the universal Object field floor.
- Deprecated contract versions remain resolvable until retired.

## Engineering Examples

These examples are conceptual. They are not storage schemas, API payloads, or implementation requirements.

### Example: ADR Contract Declarations

Contract `contract` namespace identity: `contract:adr`, version `1`.

Declares:

- governed kind: `ADR`
- metadata constraints: `domain` must be `architecture`; `status` allowed values mirror ADR lifecycle labels descriptively
- field structure: decision statement required; alternatives-considered required; consequences required
- invariants: an accepted ADR must record a decision statement
- lifecycle rules: draft, proposed, accepted, deprecated, retired, superseded; accepted requires approval record
- relationship permissions: may relate to RFC, SPEC, Product, Renderer, Plugin, and other ADR Objects
- validation rules: syntax, contract, lifecycle, relationship, compatibility scopes
- renderer eligibility: markdown, website docs
- compatibility rules: adding optional fields compatible; removing required fields incompatible

Expected Kernel behavior: registration validates structure, invariants, references, and compatibility rules; kind `ADR` admission then requires `contract_ref` resolving to `contract:adr` version `1`.

### Example: Unresolvable contract_ref

Input:

- Object `core:scene:opening` references `contract:scene` version `3`
- `contract:scene` version `3` is not registered

Expected Kernel behavior:

- Resolution fails; the Object is invalid for every validated scope.
- ValidationResult status `invalid`, failed rule identifies the unresolvable contract reference.
- No fallback to version `2` occurs.

### Example: Compatible Contract Evolution

Input:

- `contract:character` version `2` adds an optional metadata field and a new renderer eligibility

Expected Kernel behavior:

- Contract Registry validates version `2` as compatible per its declared compatibility rules.
- Existing Character Objects remain governed by version `1` and remain valid.
- A Character Object adopting version `2` does so through a compatible Object revision (SPEC-OBJECT-003).

### Example: Incompatible Contract Change Without Migration

Input:

- proposed `contract:workflow` version `2` makes a previously optional field required
- no migration metadata supplied

Expected Kernel behavior:

- Contract Registry rejects registration: incompatible update without migration or deprecation metadata (SPEC-001 failure condition).
- With approved migration metadata, version `2` registers; existing Workflow Objects remain valid under version `1`; adopting version `2` requires `incompatible-with-migration` Object revisions.

### Example: Product Attempting Contract Override

Input:

- a Product consumes Scene Objects but wants to treat a required field as optional, implementing its own relaxed validation

Expected Kernel behavior:

- Prohibited. Product-private validation cannot override the registered contract; Objects failing contract validation are invalid regardless of Product opinion.
- Correct paths: propose a compatible contract version, propose an incompatible version with migration metadata, or register a new kind with its own contract.

## Anti-patterns

The following are prohibited:

- inlining contract rules into Objects
- mutating a registered contract version in place
- Product-private validation overriding registered contracts
- contracts without explicit compatibility rules
- treating absence of compatibility rules as "everything compatible"
- incompatible contract changes without migration metadata
- contracts governing unregistered kinds outside an approved registration batch
- relationship permissions referencing unregistered relationship types without valid pending registration
- encoding contract version inside contract identity
- weakening the universal Object field floor or admission criteria through kind contracts
- validating an Object revision against "latest contract" implicitly instead of its recorded contract version
- fallback contract resolution when `contract_ref` fails

## Compatibility

Contracts are the compatibility instrument for the whole Object model; their own evolution discipline is therefore strict.

Compatible evolution of this specification's model MAY include:

- new declaration categories added to contracts as optional declarations, provided existing contracts remain valid
- finer-grained compatibility rule vocabularies, provided existing rules keep their meaning

Incompatible changes MUST require migration records, compatibility validation, authority, evidence, and approval, including:

- changing the meaning of an existing required declaration
- changing `contract_ref` resolution semantics
- any change that would invalidate registered contracts or admitted Objects retroactively

Products, renderers, and validators MUST consume contract declarations through Kernel resolution and MUST tolerate compatible contract evolution. They MUST NOT cache contract rules in a way that survives contract version deprecation without revalidation.

## Future Dependencies

The following future specifications depend on this document and MUST preserve its rules:

- SPEC-OBJECT-006 Object Admission Policy — admission requires resolvable governing contract.
- SPEC-VALIDATION-001 Validation Pipeline — executes the validation rules contracts declare.
- SPEC-GRAPH-001 RelationshipEdge — edge contracts complement Object relationship permissions.
- SPEC-KERNEL-API-001 Object API — registerContract and validateObject logical operations bind to these semantics.
- SPEC-STORE-001 Object Store and Snapshot Model — persistence of immutable contract versions and lineage.
- SPEC-RENDER-001 RenderedArtifact and Provenance — renderer eligibility consumption and contract version provenance.
- Object Contract Schema ADR (named in ADR-001 Future Work) — schema language and structure decisions.
