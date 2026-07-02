# SPEC-OBJECT-001: Kernel Object Specification

## Status

Draft.

## Purpose

Define the canonical Kernel Object model used by Creative OS.

This specification defines WHAT a Kernel Object is, what conceptual fields it must expose, what rules govern those fields, and what must not be treated as a Kernel Object by default.

## Source Authority

This specification follows ADR-001: Object-Oriented Specification Kernel.

ADR-001 is locked. This specification MUST NOT reinterpret or redesign ADR-001. Where this specification is ambiguous, ADR-001 takes precedence.

## Scope

This specification covers:

- Kernel Object definition
- Object identity
- object kind
- metadata
- contract reference
- lifecycle reference
- version reference
- relationship references
- validation references
- rendered artifact references
- event references
- object admission criteria

This specification does not cover:

- storage implementation
- CRUD API
- graph query API
- renderer implementation
- product behavior
- runtime execution state

## Kernel Object Definition

A Kernel Object is a durable, addressable, versionable, reusable, contract-bearing, graph-relatable, independently governable aggregate managed by the Creative OS Kernel.

A Kernel Object is not the lowest-level Kernel primitive. It is an aggregate composed from Kernel-governed primitives and references:

- Identity
- Kind
- Contract
- Version
- LifecycleState
- RelationshipEdge
- ValidationResult
- RenderedArtifact
- Event
- metadata

An entity that does not satisfy Object admission criteria MUST NOT be admitted as a Kernel Object.

## Adjacent Primitive and Object Boundary

Contract, LifecyclePolicy, VersionModel, ValidationResult, RenderedArtifact, and Event may be:

- Kernel primitives
- Kernel records
- Kernel Objects

Their classification depends on whether they meet Object Admission Criteria and are admitted through registered Kernel rules.

This specification does not force all primitives or records to be Objects. A primitive or record becomes a Kernel Object only when it is durable, addressable, versionable, reusable, contract-bearing, graph-relatable, and independently governable.

## Kernel Object Required Fields

Every Kernel Object MUST expose the following conceptual fields:

- `id`
- `kind`
- `metadata`
- `contract_ref`
- `lifecycle_ref`
- `version_ref`
- `relationship_refs`
- `validation_refs`
- `rendered_artifact_refs`
- `event_refs`

These are conceptual fields. This specification does not require a specific serialization format, database schema, file format, field order, or API shape.

`snapshot_refs` are NOT required canonical Object fields in SPEC-OBJECT-001. Snapshots are external immutable version selections produced by the Object Store / Snapshot Model. Objects reference versions; snapshot construction belongs to future SPEC-STORE-001 Object Store and Snapshot Model.

## Field Semantics

### id

`id` is the immutable canonical identity of the Kernel Object.

The `id` field MUST:

- identify exactly one Kernel Object
- be globally unique within Creative OS identity rules
- remain stable across object versions
- remain stable across storage backends
- remain stable across rendered artifacts
- remain stable across Products
- be suitable for RelationshipEdge source and target references

The `id` field MUST NOT:

- be derived solely from a folder path
- be derived solely from a Markdown heading
- change because a rendered artifact moves
- change because a Product consumes the Object
- be reused for a different Object after deprecation

### kind

`kind` identifies the registered Object kind.

The `kind` field MUST:

- reference a kind registered through Kernel rules
- determine applicable contract requirements
- determine applicable lifecycle policy
- determine allowed relationship participation
- determine validation expectations
- determine renderer eligibility where rendering is requested

The `kind` field MUST NOT:

- be an unregistered free-form label
- be Product-private when the Object represents reusable Creative OS knowledge
- change in place to mean a different Object category

### metadata

`metadata` contains descriptive and operational metadata for the Object.

Metadata MUST include:

- `title`
- `description`
- `owners`
- `tags`
- `created_at`
- `updated_at`
- `status`
- `domain`
- `visibility`
- `provenance`

Metadata MUST satisfy the Object contract referenced by `contract_ref`.

Metadata MUST NOT contain canonical relationships that should be RelationshipEdges. Metadata MAY contain labels, grouping hints, and discovery information when allowed by contract.

Metadata MAY include optional governance metadata when allowed by contract:

- `steward`
- `reviewers`
- `authority_policy_ref`
- `sensitivity`
- `classification`
- `retention_policy_ref`
- `source_trust_level`
- `tenant_or_jurisdiction_boundary`

Governance metadata supports discovery, review, policy routing, and stewardship. These fields do not replace `lifecycle_ref` or `contract_ref`.

### contract_ref

`contract_ref` references the Contract Object or Contract Definition that governs the Object.

The Object MUST NOT inline all contract rules. The Object MUST reference the governing contract so contract versioning, validation, compatibility, and migration can be managed consistently by the Kernel.

The `contract_ref` field MUST:

- resolve to a registered contract
- identify the applicable contract version or version selection
- be used during Object validation
- be included in snapshots and rendered artifact provenance where applicable

### lifecycle_ref

`lifecycle_ref` references the Object lifecycle state and lifecycle policy.

The Object MUST NOT own lifecycle rules. Lifecycle rules are governed by the Kernel through lifecycle policy.

The `lifecycle_ref` field MUST:

- identify the current LifecycleState
- reference the applicable lifecycle policy
- support validation of lifecycle transitions
- support authority, evidence, approval records, and immutable lock semantics

### version_ref

`version_ref` references the Object version model.

The version reference MUST support:

- object version
- contract version
- compatibility lineage
- parent version
- supersedes
- replaced_by

The `version_ref` field MUST:

- allow the Kernel to compare Object versions within the Object version domain
- allow compatibility validation
- allow snapshot selection
- allow rendered artifact provenance
- preserve version lineage across migration and deprecation

### relationship_refs

`relationship_refs` point to RelationshipEdges involving the Object.

Relationships are not Markdown links. Relationships are not file paths. Relationships are not prose references. Canonical relationships MUST be RelationshipEdges.

The `relationship_refs` field MUST:

- reference graph-native RelationshipEdges
- support inbound and outbound relationships
- preserve typed and directional relationship semantics
- support relationship validation
- support versioned relationship traversal

The Object MAY contain relationship references as indexes or manifests, but the RelationshipEdge remains the canonical relationship primitive.

The `relationship_refs` field MUST exist conceptually, but it MAY be an empty collection. An admitted Object may have zero relationships during early lifecycle states or when no graph-native relationships have been created.

### validation_refs

`validation_refs` point to ValidationResults associated with the Object.

Validation MUST support:

- syntax validation
- semantic validation
- contract validation
- lifecycle validation
- relationship validation
- compatibility validation

The `validation_refs` field MUST:

- identify validation outcomes relevant to the Object
- preserve validation scope
- preserve evaluated contract and Object versions
- distinguish valid, invalid, warning, not applicable, and not evaluated outcomes

Validation references MUST NOT replace contract rules. They record validation outcomes.

The `validation_refs` field MUST exist conceptually, but it MAY be an empty collection. An admitted Object may have no resolved ValidationResults during early lifecycle states. The absence of ValidationResults is not the same as successful validation.

### rendered_artifact_refs

`rendered_artifact_refs` point to RenderedArtifacts derived from the Object.

Rendered artifacts are derived. They are never canonical.

The `rendered_artifact_refs` field MAY reference generated artifacts such as:

- Markdown
- website documentation
- SDK output
- prompts
- JSON Schema
- agent context

Rendered artifact references MUST preserve provenance to the source Object identity, Object version, contract version, renderer identity, and renderer version where available. RenderedArtifact provenance MUST point to Object versions or Object snapshots.

The `rendered_artifact_refs` field MUST exist conceptually, but it MAY be an empty collection. An admitted Object may have zero rendered artifacts.

### event_refs

`event_refs` point to Events that record meaningful changes or boundary occurrences associated with the Object.

Events may record:

- creation
- registration
- validation
- lifecycle transition
- approval
- lock
- deprecation
- migration
- rendering
- snapshot inclusion

Events are not Objects by default unless promoted by contract. An Event MUST satisfy Object admission criteria before it can become a Kernel Object.

The `event_refs` field MUST exist conceptually, but it MAY be an empty collection. An admitted Object may have zero events referenced by the Object model, depending on lifecycle stage and event retention policy.

## Identity

Identity is the stable address of a Kernel Object.

### Global Uniqueness

Every Kernel Object MUST have one immutable canonical `id` that is globally unique within Creative OS identity rules.

The Kernel MUST reject Object admission when the requested canonical `id` collides with an existing active, deprecated, retired, or reserved Object identity unless an explicit migration policy allows the reference.

### Namespace

Every Object identity MUST belong to a namespace.

The namespace MUST:

- identify the identity domain
- support collision detection
- support extension by Products, Plugins, and Object Type registrations
- avoid Product ownership of reusable Creative OS knowledge

Namespaces MUST NOT be treated as storage paths. A namespace is an identity domain, not a folder.

### Human-Readable Slug

An Object MAY have a human-readable slug.

The slug MUST:

- be treated as an alias, not the immutable canonical id
- be unique within its configured namespace or slug scope
- support change through alias rules without changing canonical identity

The slug MUST NOT be the only stable identifier for a Kernel Object.

### Immutable Canonical ID

The canonical `id` MUST be immutable after Object admission.

If an Object needs a new identity, the Kernel MUST represent that through migration, supersession, replacement, aliasing, or deprecation metadata. The original `id` MUST remain resolvable according to compatibility and lifecycle rules.

### Aliases

Aliases MAY refer to an Object identity.

Aliases MUST:

- resolve to one canonical `id`
- be validatable
- preserve provenance where created through migration or rename
- avoid ambiguity

Aliases MUST NOT create additional canonical Objects.

### Deprecated IDs

Deprecated ids MUST remain reserved.

A deprecated id MAY resolve to:

- the original Object
- a replacement Object
- a deprecation record
- a migration record
- a tombstone record

A deprecated id MUST NOT be silently reused for an unrelated Object.

### Collision Policy

Identity collision MUST fail closed.

When an identity collision is detected, the Kernel MUST reject Object admission until one of the following is supplied:

- a different canonical id
- an approved alias mapping
- an approved migration record
- an approved replacement or supersession record

The Kernel MUST NOT resolve collisions by overwriting existing identity records.

### Required Follow-Up Specification

SPEC-OBJECT-002 Object Identity and Namespace is a required follow-up before Object API or Object Store implementation.

SPEC-OBJECT-002 MUST define:

- canonical ID grammar
- namespace hierarchy
- alias resolution order
- reserved namespaces
- deprecated ID tombstones
- cross-product references
- collision handling

## Kind

Kind is the registered Object type.

Examples include:

- `ADR`
- `RFC`
- `SPEC`
- `Product`
- `Workflow`
- `Character`
- `Scene`
- `Dialogue`
- `Asset`
- `Provider`
- `Renderer`
- `Plugin`

Kinds are registered through Kernel rules.

Products may introduce new kinds only through extension contracts. A Product-introduced kind MUST be registered before any Object of that kind is admitted. Product introduction of a kind does not give the Product ownership over reusable Creative OS knowledge.

Kind registration MUST define:

- kind identity
- kind version
- governing contract reference
- lifecycle policy reference
- relationship permissions
- validation requirements
- renderer eligibility
- compatibility expectations

## Metadata

Metadata provides required descriptive and operational context for the Object.

### Required Metadata Fields

#### title

`title` is the human-readable name of the Object.

`title` MUST be suitable for display, search, and rendered artifacts. It MUST NOT serve as canonical identity.

#### description

`description` summarizes the Object.

`description` MUST describe the Object's purpose or content scope. It MUST NOT contain canonical relationship definitions.

#### owners

`owners` identifies accountable actors, teams, systems, or roles.

Ownership metadata does not grant a Product ownership of reusable Creative OS knowledge.

#### tags

`tags` support discovery and grouping.

Tags MUST NOT replace Object kind, contract, or RelationshipEdges.

#### created_at

`created_at` records Object creation time or creation context.

#### updated_at

`updated_at` records the latest governed Object update time or update context.

For immutable locked versions, `updated_at` MUST NOT imply mutation of locked canonical state.

#### status

`status` provides a metadata-level status label when allowed by contract.

`metadata.status` is descriptive and search metadata only. LifecycleState is authoritative. Lifecycle authority remains governed through `lifecycle_ref`. `metadata.status` MUST never override `lifecycle_ref`.

#### domain

`domain` identifies the conceptual or operational domain for discovery and governance.

Domain MUST NOT be used as a substitute for namespace or kind.

#### visibility

`visibility` identifies access or publication expectations at the metadata level.

Visibility MUST NOT define storage backend permissions in this specification.

#### provenance

`provenance` records origin, source, authorship, import, migration, or generation context.

Provenance MUST be sufficient for later validation, compatibility review, and rendered artifact traceability where required by contract.

## Contract Reference

A Kernel Object does not inline all contract rules. It references a Contract Object or Contract Definition.

The contract reference MUST:

- identify the governing contract
- identify the contract version or version selection
- be resolvable by the Kernel
- be used for validation
- be used for compatibility checks
- be preserved in snapshots
- be included in rendered artifact provenance where applicable

If the contract reference cannot be resolved, the Object MUST be invalid.

If the contract version is deprecated, the Object MAY remain valid only when compatibility rules allow it.

## Lifecycle Reference

A Kernel Object does not own lifecycle rules. It references LifecycleState and lifecycle policy.

The lifecycle reference MUST:

- identify current LifecycleState
- identify governing lifecycle policy
- support transition validation
- support approval records
- support evidence records
- support authority records
- support immutable lock semantics

Lifecycle transitions MUST NOT be inferred from Markdown status, folder location, branch name, Product state, or rendered artifact state.

## Version Reference

Object versioning MUST support:

- object version
- contract version
- compatibility lineage
- parent version
- supersedes
- replaced_by

The version reference MUST allow the Kernel to determine:

- which Object revision is being validated
- which contract version governs the Object revision
- whether the Object is compatible with a requested consumer
- whether the Object supersedes another version
- whether the Object has been replaced
- whether migration metadata is required

Version lineage MUST be preserved across deprecation, replacement, migration, and supersession.

## Snapshot References

`snapshot_refs` are NOT required canonical Object fields in SPEC-OBJECT-001.

Snapshots are external immutable version selections produced by the Object Store / Snapshot Model. A snapshot may include one or more Object versions and RelationshipEdge versions, but snapshot construction does not belong to the Kernel Object model.

Kernel Objects reference versions through `version_ref`. Snapshot construction, snapshot identity, snapshot manifests, snapshot retention, and snapshot lookup belong to future SPEC-STORE-001 Object Store and Snapshot Model.

RenderedArtifact provenance MUST point to Object versions or Object snapshots. A RenderedArtifact MAY reference a snapshot as the source selection used for rendering, but the source Object does not need a canonical `snapshot_refs` field.

## Relationships

Object `relationship_refs` point to RelationshipEdges.

Relationships are not Markdown links. Relationships are not file paths. Relationships are not folder adjacency. Relationships are not prose references.

Every canonical relationship MUST be represented as a RelationshipEdge.

Relationship references MUST support:

- edge identity
- source Object identity
- target Object identity
- relationship type
- edge contract
- edge version
- edge lifecycle status
- edge provenance
- edge confidence
- validity range

An Object MUST NOT embed canonical relationship semantics in metadata, Markdown, rendered output, or Product-private fields.

## Validation

Object `validation_refs` point to ValidationResults.

Validation MUST support:

- syntax validation
- semantic validation
- contract validation
- lifecycle validation
- relationship validation
- compatibility validation

ValidationResults MUST identify:

- validation subject
- validation type
- validation status
- evaluated Object version
- evaluated contract version
- failed rules, if any
- warnings, if any
- validation context

An Object with unresolved required validation references MAY be incomplete or not evaluated according to contract. An Object with failed required validation MUST be invalid for the validated scope.

## Rendered Artifacts

Rendered artifacts are derived views. They are never canonical.

Rendered artifact references MAY point to generated:

- Markdown
- website docs
- SDKs
- prompts
- schemas
- agent context
- other renderer outputs

Rendered artifacts MUST:

- identify source Object ids
- identify source Object versions
- identify source contract versions
- identify renderer identity
- identify renderer version
- identify render target
- preserve provenance

Rendered artifacts MUST NOT:

- define canonical Object state
- define canonical relationships
- mutate canonical Objects
- replace structured Object definitions

## Events

Events record meaningful changes or boundary occurrences.

Events MAY be associated with:

- Object creation
- Object admission
- validation
- lifecycle transition
- approval
- lock
- deprecation
- replacement
- migration
- relationship creation
- rendered artifact generation
- snapshot inclusion

Events are not Objects by default unless promoted by contract.

An Event may become an Object only when it satisfies Object admission criteria and a registered Object kind and contract govern it.

## Object Admission Criteria

An entity becomes a Kernel Object only if it is:

- durable
- addressable
- versionable
- reusable
- contract-bearing
- graph-relatable
- independently governable

The Kernel MUST reject Object admission if any criterion is not met.

### durable

The entity has lasting value beyond a transient operation, temporary session, cache entry, or runtime execution.

### addressable

The entity can be assigned a stable identity and resolved independently.

### versionable

The entity can preserve version lineage, compatibility, parentage, supersession, and replacement metadata.

### reusable

The entity can be consumed by more than one Product, renderer, workflow, validation process, or Kernel-governed context.

### contract-bearing

The entity can be governed by a registered contract.

### graph-relatable

The entity can participate in graph-native RelationshipEdges.

### independently governable

The entity can have lifecycle, validation, authority, approval, deprecation, and compatibility state independent of Product-private runtime state.

## Non-Object Examples

### Temporary UI State

Temporary UI state is not an Object by default because it is session-local, not independently governable, and not reusable Creative OS knowledge.

### Cache Entries

Cache entries are not Objects by default because they are derived, temporary, and controlled by cache execution policy rather than Kernel lifecycle authority.

### Transient Execution Runs

Transient execution runs are not Objects by default because they describe temporary runtime activity. They may produce Events or Product-private execution data, but they are not canonical Objects unless promoted by contract.

### Raw Telemetry Events

Raw telemetry events are not Objects by default because they are operational observations, not durable contract-bearing Creative OS knowledge. A telemetry summary or governed operational record may become an Object only through explicit contract promotion.

### Renderer Layout Cache

Renderer layout cache is not an Object by default because renderer implementation and rendering layout are outside the Kernel. Cache records are disposable and not canonical.

### Product-Private Runtime Data

Product-private runtime data is not an Object by default because Products may own temporary runtime state and product-private execution data. Reusable Creative OS knowledge extracted from Product-private data must be promoted into Kernel-governed Objects.

## Object Invariants

The following rules MUST never be violated:

- Every Object has stable identity.
- Every Object has one immutable canonical id.
- Every Object has a registered kind.
- Every Object references a contract.
- Every Object references lifecycle state and lifecycle policy.
- Every Object has version lineage.
- Every Object satisfies Object admission criteria.
- Every canonical relationship is a RelationshipEdge.
- RelationshipEdges are not Markdown links.
- RelationshipEdges are not file paths.
- Validation outcomes are ValidationResults.
- Rendered artifacts are derived and never canonical.
- Markdown is never canonical state.
- Folder paths are never canonical identity.
- Product-private reusable knowledge is not allowed.
- Products may introduce new kinds only through extension contracts.
- Events are not Objects by default.
- Deprecated ids are not silently reused.
- Identity collisions fail closed.
- Lifecycle metadata does not override LifecycleState.
- Metadata does not replace contracts.
- Tags do not replace RelationshipEdges.
- Rendered artifact references do not replace Object state.
- `snapshot_refs` are not required canonical Object fields.
- Snapshot construction belongs to the Object Store / Snapshot Model.
- `metadata.status` is descriptive/search metadata only.
- `metadata.status` must never override `lifecycle_ref`.
- Governance metadata does not replace lifecycle or contract references.

## Engineering Examples

These examples are conceptual object-shape examples. They are not storage schemas, API payloads, or implementation requirements.

### ADR Object

An ADR Object represents an architectural decision as a Kernel Object rather than as a canonical Markdown document.

Required conceptual shape:

- `id`: immutable ADR identity
- `kind`: `ADR`
- `metadata`: title, description, owners, tags, timestamps, status, domain, visibility, provenance
- `contract_ref`: ADR contract reference
- `lifecycle_ref`: ADR LifecycleState and policy reference
- `version_ref`: ADR version lineage
- `relationship_refs`: RelationshipEdges to related RFCs, SPECs, Products, Renderers, or Plugins
- `validation_refs`: ValidationResults for syntax, contract, lifecycle, relationship, and compatibility validation
- `rendered_artifact_refs`: generated Markdown or website documentation references
- `event_refs`: creation, approval, lock, deprecation, migration, and render Events

The ADR Markdown file is a RenderedArtifact, not canonical state.

An early draft ADR Object may have empty `relationship_refs`, `validation_refs`, `rendered_artifact_refs`, or `event_refs` collections. Empty `validation_refs` means no ValidationResult has been resolved for that scope; it does not mean the ADR Object is valid.

### Character Object

A Character Object represents a reusable creative concept governed by the Kernel.

Required conceptual shape:

- `id`: immutable Character identity
- `kind`: `Character`
- `metadata`: title, description, owners, tags, timestamps, status, domain, visibility, provenance
- `contract_ref`: Character contract reference
- `lifecycle_ref`: Character LifecycleState and policy reference
- `version_ref`: Character version lineage
- `relationship_refs`: RelationshipEdges to Scenes, Dialogue, Assets, Products, or Workflows
- `validation_refs`: ValidationResults for contract, relationship, lifecycle, and compatibility validation
- `rendered_artifact_refs`: generated documentation, prompt context, or SDK references
- `event_refs`: creation, validation, approval, versioning, and rendering Events

A Product may use the Character Object, but may not own it as Product-private reusable knowledge.

A Character Object may exist before any renderer has produced documentation or prompt context. In that case `rendered_artifact_refs` is empty until a RenderedArtifact is produced from Object versions or an Object snapshot.

### Scene Object

A Scene Object represents a reusable scene concept governed by the Kernel.

Required conceptual shape:

- `id`: immutable Scene identity
- `kind`: `Scene`
- `metadata`: title, description, owners, tags, timestamps, status, domain, visibility, provenance
- `contract_ref`: Scene contract reference
- `lifecycle_ref`: Scene LifecycleState and policy reference
- `version_ref`: Scene version lineage
- `relationship_refs`: RelationshipEdges to Characters, Dialogue, Assets, TimelineEvents, Products, or Workflows
- `validation_refs`: ValidationResults for syntax, semantic, contract, lifecycle, relationship, and compatibility validation
- `rendered_artifact_refs`: generated prompt context, website docs, or structured export references
- `event_refs`: creation, update, validation, approval, and render Events

Scene relationships must be graph-native RelationshipEdges, not prose links inside rendered scene text.

A Scene Object with no linked Characters yet may still be admitted if it satisfies Object Admission Criteria and its contract allows empty `relationship_refs`.

### Product Object

A Product Object represents a Product as a Kernel-governed concept.

Required conceptual shape:

- `id`: immutable Product identity
- `kind`: `Product`
- `metadata`: title, description, owners, tags, timestamps, status, domain, visibility, provenance
- `contract_ref`: Product contract reference
- `lifecycle_ref`: Product LifecycleState and policy reference
- `version_ref`: Product version lineage
- `relationship_refs`: RelationshipEdges to Workflows, Renderers, Plugins, Providers, ADRs, RFCs, SPECs, and other Objects
- `validation_refs`: ValidationResults for contract, lifecycle, relationship, version, and compatibility validation
- `rendered_artifact_refs`: generated docs, SDKs, prompts, schemas, or agent context
- `event_refs`: registration, validation, approval, deprecation, migration, and render Events

A Product Object may describe a Product. The Product implementation may own operational state, temporary runtime state, and product-private execution data. It may not own reusable Creative OS knowledge.

Product Object governance metadata may identify a steward, reviewers, authority policy, sensitivity, classification, retention policy, source trust level, or tenant/jurisdiction boundary when allowed by contract. That metadata does not replace `contract_ref` or `lifecycle_ref`.

## Anti-patterns

The following are prohibited:

- storing canonical data in Markdown
- treating folders as identity
- embedding relationships as prose links
- creating product-private reusable knowledge
- creating Objects for transient runtime state
- using rendered artifact paths as canonical ids
- using tags instead of RelationshipEdges
- using metadata status instead of LifecycleState
- inlining all contract rules into every Object
- treating Events as Objects by default
- reusing deprecated ids for unrelated Objects
- admitting an Object without a registered kind
- admitting an Object without a contract reference
- admitting an Object that fails admission criteria

## Compatibility

Kernel Objects must evolve without breaking Products.

Object evolution MUST preserve:

- immutable canonical id
- namespace continuity
- alias resolution
- deprecated id reservation
- kind registration history
- contract version history
- lifecycle history
- version lineage
- relationship references
- validation history
- rendered artifact provenance
- event history

Compatible Object evolution MAY include:

- adding optional metadata allowed by contract
- adding new aliases
- adding new RelationshipEdges
- adding new rendered artifact references
- adding new validation references
- adding new event references
- moving to a compatible contract version
- deprecating an Object with replacement metadata

Incompatible Object evolution MUST require:

- migration metadata
- compatibility validation
- authority where required
- evidence where required
- approval where required
- lifecycle transition where required
- preservation of old identity resolution behavior

Products MUST consume Object identities, contracts, versions, RelationshipEdges, snapshots, and rendered artifacts in ways that tolerate compatible Object evolution. Products MUST NOT depend on Markdown paths, folder layouts, rendered artifact byte stability, or Product-private copies of reusable Creative OS knowledge.

## Future Specs

Future specifications should define the details intentionally left out of SPEC-OBJECT-001:

- SPEC-OBJECT-002 Object Identity and Namespace
- SPEC-OBJECT-003 Object Versioning
- SPEC-GRAPH-001 RelationshipEdge
- SPEC-KERNEL-API-001 Object API
- SPEC-VALIDATION-001 Validation Pipeline
- SPEC-STORE-001 Object Store and Snapshot Model
- SPEC-GOVERNANCE-001 Authority, Ownership, and Policy
- SPEC-METADATA-001 Metadata Schema
- SPEC-RENDER-001 RenderedArtifact and Provenance
- SPEC-EVENT-001 Event Model

These future specs MUST preserve the Object model defined here.

SPEC-OBJECT-002 Object Identity and Namespace MUST be completed before SPEC-KERNEL-API-001 Object API or SPEC-STORE-001 Object Store and Snapshot Model implementation work begins.
