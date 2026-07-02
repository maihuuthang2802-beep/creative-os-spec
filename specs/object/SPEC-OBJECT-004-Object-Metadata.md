# SPEC-OBJECT-004: Object Metadata

## Status

Draft.

## Purpose

Define the engineering contract for Kernel Object metadata in Creative OS.

This specification defines WHAT each required metadata field means, WHAT constraints govern its values, WHAT the optional governance metadata block provides, and WHAT boundaries separate metadata from identity, contracts, lifecycle, and relationships. It does not define serialization formats, field encodings, search indexing, or storage schemas.

## Source Authority

This specification follows, in order of precedence:

- ADR-001: Object-Oriented Specification Kernel (locked)
- SPEC-001: Creative OS Kernel Specification (locked)
- SPEC-OBJECT-001: Kernel Object Specification (locked)
- SPEC-OBJECT-002: Object Identity and Namespace
- SPEC-OBJECT-003: Object Versioning

The locked documents are constitutional. This specification MUST NOT reinterpret, weaken, or redesign them. Where this specification is ambiguous, the locked documents take precedence.

SPEC-OBJECT-001 §Metadata establishes the required metadata fields and the optional governance metadata block. This specification details their value contracts. It does not add or remove required fields.

## Scope

This specification covers:

- value contracts for required metadata fields: `title`, `description`, `owners`, `tags`, `created_at`, `updated_at`, `status`, `domain`, `visibility`, `provenance`
- value contracts for optional governance metadata: `steward`, `reviewers`, `authority_policy_ref`, `sensitivity`, `classification`, `retention_policy_ref`, `source_trust_level`, `tenant_or_jurisdiction_boundary`
- metadata boundary invariants
- metadata evolution and versioning interaction

This specification does not cover:

- the full cross-kind metadata schema (future SPEC-METADATA-001)
- serialization or storage of metadata
- search and discovery implementation
- access control enforcement
- contract structure (SPEC-OBJECT-005)

## Metadata Position in the Object Model

Metadata is descriptive and operational context. It is one conceptual field of the Kernel Object aggregate (SPEC-OBJECT-001).

Metadata is governed by the Object's contract: the contract referenced by `contract_ref` defines which metadata values are valid for the kind, which optional fields are allowed, and which constraints apply. Metadata rules in this specification are the kind-independent floor; contracts may constrain further, but may not relax the rules here.

Metadata participates in versioning: metadata is part of the canonical content of an Object revision. Changing metadata produces a new Object version per SPEC-OBJECT-003. Compatibility classification of a metadata change follows the governing contract's compatibility rules.

## Required Metadata Fields

### title

`title` is the human-readable name of the Object.

`title` MUST:

- be non-empty
- be suitable for display, search, and rendered artifacts
- be understandable without resolving other Objects

`title` MUST NOT:

- serve as canonical identity or as a resolution key (identity is SPEC-OBJECT-002)
- be required to be unique; uniqueness belongs to identity, aliases, and slugs
- embed lifecycle or version markers as authoritative signals (for example "FINAL", "v2 — APPROVED" carry no governed meaning)

### description

`description` summarizes the Object's purpose or content scope.

`description` MUST:

- describe what the Object is and why it exists, sufficient for discovery and triage
- be intelligible standalone in query results and rendered views

`description` MUST NOT:

- contain canonical relationship definitions; relationships are RelationshipEdges
- be the authoritative source of contract rules, lifecycle state, or version lineage

### owners

`owners` identifies accountable actors, teams, systems, or roles.

`owners` MUST:

- contain at least one accountable entry for an admitted Object, unless the governing contract explicitly allows unowned Objects
- reference identifiable actors, teams, systems, or roles in a form the Kernel can validate against governance rules
- support change through governed Object revision

`owners` MUST NOT:

- grant a Product ownership of reusable Creative OS knowledge (per ADR-001, ownership metadata is accountability, not data ownership)
- substitute for lifecycle authority; owning an Object does not itself grant lifecycle transition authority

### tags

`tags` support discovery and grouping.

`tags` MUST:

- be a possibly-empty collection of labels
- carry only discovery and grouping semantics

`tags` MUST NOT:

- replace Object kind, contract references, or RelationshipEdges
- be interpreted by the Kernel as canonical relationships, lifecycle signals, or validation inputs
- be namespaced identity: a tag is a label, never an id

### created_at

`created_at` records Object creation time or creation context.

`created_at` MUST:

- be set at Object admission
- remain stable for the Object identity across versions
- use a time or context representation the Kernel can order and validate

### updated_at

`updated_at` records the latest governed Object update time or update context.

`updated_at` MUST:

- reflect the admission of the latest Object version
- never imply mutation of an admitted immutable version (SPEC-OBJECT-003); it describes when the newest version was admitted, not that an old version changed

### status

`status` is a metadata-level descriptive label.

`status` MUST:

- be descriptive and search metadata only
- be allowed and constrained by the governing contract

`status` MUST NOT:

- override `lifecycle_ref`; LifecycleState is authoritative (SPEC-OBJECT-001 invariant)
- be used by the Kernel, Products, renderers, or validators to make lifecycle, validation, or compatibility decisions

### domain

`domain` identifies the conceptual or operational domain for discovery and governance.

`domain` MUST:

- describe subject-matter or operational grouping (for example `architecture`, `narrative`, `marketing`)

`domain` MUST NOT:

- substitute for namespace (identity domain, SPEC-OBJECT-002)
- substitute for kind (registered type)
- carry access semantics; that is `visibility` and governance policy

### visibility

`visibility` identifies access or publication expectations at the metadata level.

`visibility` MUST:

- express intent (for example internal, shared, publishable) that governance and rendering policy can consume
- be validated against the governing contract's allowed values

`visibility` MUST NOT:

- define or enforce storage backend permissions (out of Kernel scope per SPEC-001)
- be the enforcement mechanism for access control; it is declared intent, consumed by policy defined in future SPEC-GOVERNANCE-001

### provenance

`provenance` records origin, source, authorship, import, migration, or generation context.

`provenance` MUST:

- be sufficient for later validation, compatibility review, and rendered artifact traceability where required by contract
- identify how the Object came to exist: authored, imported, migrated, generated, or promoted from non-Object records
- be preserved across versions; each version's provenance records that revision's origin

`provenance` MUST NOT:

- be discarded on migration or supersession
- claim canonical authority for external sources: an imported source is context, not a competing source of truth

## Optional Governance Metadata

The governance metadata block is optional and contract-gated: each field is allowed only when the governing contract permits it (SPEC-OBJECT-001 §metadata).

Governance metadata supports discovery, review, policy routing, and stewardship. It never replaces `lifecycle_ref` or `contract_ref`.

### steward

Identifies the actor or role responsible for the Object's ongoing curation. Stewardship is accountability for quality and upkeep; it grants no lifecycle authority by itself.

### reviewers

Identifies actors or roles expected to review changes. Reviewer lists route review; approval records remain governed by lifecycle rules (SPEC-001 Lifecycle Manager).

### authority_policy_ref

References the authority policy applicable to this Object. The reference MUST resolve under governance rules; the policy content belongs to future SPEC-GOVERNANCE-001 and the Lifecycle and Approval Authority ADR named in ADR-001.

### sensitivity

Declares content sensitivity for policy routing (for example public, internal, restricted). Declared intent only; enforcement is a governance and Product concern.

### classification

Declares a governance classification label from a contract-allowed set. Classification supports policy routing and MUST NOT be interpreted as kind, domain, or lifecycle.

### retention_policy_ref

References the retention policy applicable to the Object's records. Retention execution belongs to the Object Store and governance layers, not to metadata.

### source_trust_level

Declares the trust level of the Object's source (for example authored, verified-import, unverified-import, machine-generated). Consumers MAY use trust level for confidence decisions; it does not affect validity, which is determined by contract validation.

### tenant_or_jurisdiction_boundary

Declares a tenancy or jurisdiction boundary relevant to the Object. It informs policy routing and MUST NOT be used as an identity namespace or access enforcement mechanism.

## Metadata Boundary Invariants

These boundaries restate and sharpen SPEC-OBJECT-001 rules. They MUST hold for every Object of every kind:

- `metadata.status` never overrides `lifecycle_ref`. LifecycleState is authoritative.
- Tags never replace RelationshipEdges, kind, or contract.
- Metadata never holds canonical relationships. Every canonical relationship is a RelationshipEdge.
- `title` and slugs are display and resolution conveniences, never canonical identity.
- `domain` is not namespace and not kind.
- `visibility` and governance metadata declare intent; they do not enforce access and do not replace lifecycle or contract references.
- Metadata never inlines contract rules. Contracts are referenced through `contract_ref`.
- Metadata is contract-validated: values outside the governing contract's allowed set make the Object invalid for the validated scope.
- `updated_at` never implies mutation of an admitted immutable version.
- Provenance is preserved, never discarded.

## Metadata Evolution

Metadata changes are Object revisions (SPEC-OBJECT-003). Their compatibility classification follows the governing contract:

Compatible metadata evolution MAY include:

- adding optional metadata fields the contract allows
- adding tags
- updating `description`, `title`, `owners`, `steward`, or `reviewers` within contract constraints
- updating `updated_at` as a consequence of a new admitted version

Changes that MUST follow the governed path for potentially incompatible evolution include:

- changing `visibility`, `sensitivity`, `classification`, or `tenant_or_jurisdiction_boundary` in a direction that widens exposure; the governing contract and governance policy define required authority and evidence
- removing or renaming metadata fields consumers rely on, where the contract classifies the change as incompatible
- any metadata change the governing contract's compatibility rules classify as incompatible, which then requires migration metadata per SPEC-OBJECT-003

Contracts define which metadata fields exist and their allowed values; therefore metadata shape evolution is ultimately contract evolution, governed by SPEC-OBJECT-005 and the Contract Registry rules in SPEC-001.

## Relationship to SPEC-METADATA-001

This specification is the Object-scoped metadata contract: the kind-independent floor for the ten required fields and the governance block established in SPEC-OBJECT-001.

Future SPEC-METADATA-001 Metadata Schema will define the full metadata schema system: kind-specific metadata extensions, allowed value vocabularies, validation rule registration for metadata, and cross-kind metadata consistency. SPEC-METADATA-001 MUST preserve the field semantics and boundary invariants defined here and MUST NOT demote any required field.

## Engineering Examples

These examples are conceptual. They are not storage schemas, API payloads, or implementation requirements.

### Example: Valid ADR Object Metadata

- `title`: "Object-Oriented Specification Kernel"
- `description`: "Architectural decision establishing the object-centric Kernel for Creative OS."
- `owners`: architecture team role reference
- `tags`: `kernel`, `architecture`
- `created_at`: admission time
- `updated_at`: latest version admission time
- `status`: "accepted" (descriptive echo; authority remains `lifecycle_ref`)
- `domain`: `architecture`
- `visibility`: internal
- `provenance`: authored; bootstrap migration from Markdown ADR noted

Expected Kernel behavior: metadata validates against the ADR contract; `status` is ignored for lifecycle decisions; lifecycle reads come from `lifecycle_ref` only.

### Example: metadata.status Conflict

Input:

- `metadata.status`: "accepted"
- `lifecycle_ref` LifecycleState: `draft`

Expected Kernel behavior:

- LifecycleState `draft` is authoritative everywhere: validation, rendering eligibility, lifecycle transitions.
- The conflict MAY surface as a validation warning per contract rules, but `metadata.status` never upgrades the Object's governed state.

### Example: Tags Misused as Relationships

Input:

- Scene Object tagged `character:mai-lan` to "link" a character

Expected Kernel behavior:

- The tag is a label with no relationship semantics. Graph traversal will not find the character from the tag.
- Correct path: create a RelationshipEdge from the Scene Object to `novel-studio:character:mai-lan` with a registered relationship type.
- A contract MAY reject tags that mimic identity syntax to prevent this anti-pattern.

### Example: Visibility Widening

Input:

- Character Object `visibility` changes from internal to publishable

Expected Kernel behavior:

- Change produces a new Object version.
- Governing contract and governance policy determine whether widening requires authority and evidence; where required, the revision is rejected without them.
- Rendering policy may consume the new visibility from the new version; the prior version's declared visibility remains in history.

### Example: Governance Block on a Product Object

- `steward`: platform team role
- `reviewers`: architecture review role
- `authority_policy_ref`: reference to product-governance policy
- `sensitivity`: internal
- `source_trust_level`: authored

Expected Kernel behavior: fields validate against the Product contract's allowed governance metadata; none of them alter `lifecycle_ref`, `contract_ref`, or relationship semantics.

## Anti-patterns

The following are prohibited:

- using `metadata.status` to drive lifecycle, validation, rendering eligibility, or compatibility decisions
- encoding relationships in tags, descriptions, or titles
- using `title` or slug as canonical identity
- using `domain` as a namespace or kind substitute
- treating `visibility` as access control enforcement
- inlining contract rules into metadata
- discarding provenance on migration, import, or supersession
- mutating metadata of an admitted version in place instead of creating a new version
- unaccountable Objects: empty `owners` where the contract does not explicitly allow it
- free-form governance labels outside contract-allowed values
- interpreting `updated_at` as evidence that an old version changed
- Product-private metadata conventions that carry canonical meaning invisible to the Kernel

## Compatibility

Metadata must evolve without breaking Products, renderers, or validators.

Compatible evolution MAY include:

- contracts allowing new optional metadata fields
- new allowed values for existing fields where consumers tolerate unknown values
- new governance metadata fields added to the optional block through contract evolution

Incompatible changes MUST require contract migration metadata, compatibility validation, authority, evidence, and approval, including:

- removing or redefining a required metadata field
- changing the meaning of an existing field's values
- promoting a metadata field to carry identity, lifecycle, or relationship semantics (prohibited outright, not just incompatible)

Consumers MUST tolerate unknown optional metadata fields allowed by newer compatible contract versions, and MUST NOT parse semantics out of free-text fields (`title`, `description`) as if they were governed data.

## Future Dependencies

The following future specifications depend on this document and MUST preserve its rules:

- SPEC-METADATA-001 Metadata Schema — full schema system built on this floor.
- SPEC-OBJECT-005 Object Contract — contracts gate metadata fields and values.
- SPEC-GOVERNANCE-001 Authority, Ownership, and Policy — consumes `owners`, governance block, and visibility intent; defines enforcement.
- SPEC-VALIDATION-001 Validation Pipeline — executes metadata validation as part of contract validation.
- SPEC-RENDER-001 RenderedArtifact and Provenance — renders titles, descriptions, and metadata views; consumes visibility intent.
- Event, Runtime State, and Telemetry Boundary ADR (named in ADR-001) — boundary between operational annotations and canonical metadata.
