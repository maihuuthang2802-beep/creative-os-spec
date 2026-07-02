# ADR-001: Object-Oriented Specification Kernel

## Status

Accepted.

## Context

Creative OS is no longer document-centric or product-centric. The system must treat every durable concept as an Object with identity, kind, metadata, contract, lifecycle, version, relationships, validation rules, and renderable views.

This applies to all first-class Creative OS concepts, including RFCs, ADRs, Products, Workflows, Characters, Scenes, Dialogue, Assets, TimelineEvents, Relationships, Providers, Renderers, and Plugins.

The current ENG-003 scaffold establishes folders and generated artifacts, but folders and Markdown files are not a sufficient canonical model for a long-lived operating system. They are convenient views over information, not the information itself. Creative OS needs a stable kernel that can support new Products and object kinds over the next 5-10 years without requiring each Product to invent its own data ownership model.

This Markdown ADR is a bootstrap artifact. Once the Kernel exists, ADRs themselves must be represented as Objects and Markdown must become a rendered view.

## Problem

If Creative OS treats Markdown documents, product folders, or generated files as canonical, the system will accumulate incompatible sources of truth.

That would create several long-term failures:

- RFCs and ADRs would be handled as prose files instead of governed architectural Objects.
- Products would own canonical data, making reuse and cross-product composition fragile.
- Relationships between concepts would be encoded as links, paths, or duplicated references instead of graph-native edges.
- Rendered outputs such as Markdown, JSON Schema, SDKs, prompts, website docs, and agent context would drift from one another.
- Future Products would need to change core structures whenever they introduce new concepts.

Creative OS therefore needs one stable architectural aggregate: the Object.

## Decision

Creative OS SHALL use an Object-Oriented Specification Kernel.

The canonical representation of Creative OS is a set of structured Objects managed by the Kernel. Markdown is not canonical. Files are not canonical. Products are not canonical owners of data. YAML or equivalent structured object definitions are canonical object declarations, and all rendered artifacts are derived from those declarations.

RFCs and ADRs are Objects, not documents. Products consume Objects through Kernel APIs, object queries, graph traversal, and renderer outputs. A Product may define views, workflows, interfaces, or rendered packages, but it may not own canonical data.

Future Products must extend Object Types and contracts through the Kernel rather than changing the Kernel itself.

## Architecture

Creative OS follows this architecture:

```text
Creative OS Kernel
  -> Object Store
  -> Object Graph Engine
  -> Renderers
  -> Applications
```

The Kernel is the stable control plane. It defines the rules for object identity, type contracts, lifecycle, versioning, relationships, validation, and rendering coordination.

The Object Store persists canonical structured Objects. The Object Graph Engine manages relationships as first-class graph edges. Renderers generate useful projections from Objects. Applications and Products consume Objects and rendered views, but do not become sources of truth.

## Kernel Primitives

Object is an aggregate built from smaller Kernel primitives. These primitives define the irreducible concepts the Kernel must govern consistently across Products, stores, graph traversal, validation, and rendering.

The Kernel primitives are:

- `Identity`: the stable address of a Kernel-governed entity.
- `Kind`: the registered Object type or primitive category.
- `Contract`: the schema, invariants, allowed fields, and allowed relationships.
- `Version`: the compatibility lineage and revision identity of a primitive or Object.
- `LifecycleState`: the governed state of an Object or edge, such as draft, accepted, deprecated, retired, or superseded.
- `RelationshipEdge`: a typed, directional, versioned, metadata-bearing, validatable connection between Objects.
- `ValidationResult`: the structured result of validating an Object, primitive, relationship, or rendered artifact against its contract.
- `RenderedArtifact`: a generated projection from one or more immutable Object snapshots or explicit version selections.
- `Event`: a record of a meaningful occurrence in the Kernel or Product boundary.

Object is not the lowest-level primitive. Object is the aggregate that combines Identity, Kind, Contract, Version, LifecycleState, RelationshipEdges, ValidationResults, RenderedArtifacts, Events, and metadata into a durable Creative OS concept.

## Object Model

Every Object in Creative OS MUST include the following conceptual fields:

- `id`: stable object identity.
- `kind`: object type, such as `ADR`, `RFC`, `Product`, `Workflow`, `Character`, `Scene`, `Asset`, `Renderer`, or `Plugin`.
- `metadata`: descriptive and operational metadata, including title, owners, tags, timestamps, and status.
- `contract`: the schema, invariants, required fields, and allowed relationships for the Object kind.
- `lifecycle`: state transitions such as draft, proposed, accepted, deprecated, retired, or superseded.
- `version`: object version and compatibility lineage.
- `relationships`: graph-native links to other Objects.
- `validation`: rules that determine whether the Object is internally valid and valid within the graph.
- `rendering`: supported renderer targets and rendering hints.

Object definitions SHOULD be expressed in YAML or another structured format suitable for deterministic parsing, validation, diffing, and rendering. Markdown MAY be generated from Objects, but Markdown MUST NOT be treated as the canonical Object state.

## Object Admission Criteria

An entity becomes a Creative OS Object only if it is:

- durable
- addressable
- versionable
- reusable
- contract-bearing
- graph-relatable
- independently governable

Entities that do not meet these criteria SHOULD remain outside the canonical Object model.

Transient execution runs, temporary UI state, cache entries, and telemetry events are NOT Objects by default. They may be represented as Events, operational records, Product-private execution data, or rendered artifacts when appropriate. They become Objects only if a future contract explicitly promotes them because they are durable, addressable, versionable, reusable, graph-relatable, and independently governable.

## Kernel Responsibilities

The Creative OS Kernel is responsible for the stable semantics of the system.

The Kernel owns:

- object semantics
- object registry
- identity
- lifecycle rules
- contract validation
- relationship semantics
- versioning rules
- renderer interfaces
- compatibility rules

The Kernel does NOT own:

- product behavior
- renderer implementation
- UI state
- storage backend internals
- product-specific runtime logic
- rendering layout
- cache execution

The Kernel MUST remain small and stable. It should change only when the fundamental semantics of Objects change, not when a Product introduces a new content domain.

## Object Store Responsibilities

The Object Store is responsible for canonical persistence.

It MUST:

- Store structured Object definitions as canonical data.
- Preserve Object versions and history.
- Support deterministic loading and validation.
- Support object lookup by identity, kind, metadata, and contract.
- Avoid Product-specific ownership of canonical records.
- Keep rendered artifacts separate from canonical object definitions.

The Object Store MAY use files, databases, content-addressed storage, or other persistence mechanisms. Those mechanisms are implementation details. The architectural requirement is that canonical data belongs to Objects in the Object Store, not to Products or generated outputs.

## Graph Engine Responsibilities

The Object Graph Engine is responsible for relationship semantics.

It MUST:

- Represent relationships as graph-native edges.
- Validate whether relationships are allowed by Object contracts.
- Support traversal, dependency analysis, impact analysis, and reverse lookup.
- Represent relationships between any Object kinds, including ADR-to-RFC, Product-to-Workflow, Scene-to-Character, Plugin-to-Provider, and Renderer-to-ObjectType.
- Prevent relationships from being reduced to unvalidated Markdown links or file paths.

Graph relationships are part of the canonical system model. They are not secondary documentation.

## RelationshipEdge Model

`RelationshipEdge` is a first-class Kernel primitive.

Each edge MUST include:

- `edge_id`: stable identity for the relationship.
- `source_id`: identity of the source Object.
- `target_id`: identity of the target Object.
- `relationship_type`: registered type of relationship.
- `contract`: rules that define valid use of the relationship.
- `created_by`: actor or system that created the edge.
- `created_at`: creation timestamp.
- `valid_from`: time or version from which the edge is valid.
- `valid_until`: optional time or version at which the edge stops being valid.
- `version`: edge version.
- `provenance`: evidence or source context for the relationship.
- `status`: lifecycle status of the edge.
- `confidence`: confidence level for inferred, imported, or uncertain relationships.

Edges MUST be typed, directional, versioned, metadata-bearing, and validatable. Relationship semantics belong to the Kernel and Object Graph Engine, not to Markdown links, folder placement, or Product-private references.

## Renderer Responsibilities

Renderers are responsible for projections from canonical Objects into target formats.

Renderers MUST:

- Consume immutable Object snapshots or explicit version selections, not arbitrary files.
- Generate Markdown, website docs, SDKs, prompts, JSON Schema, agent context, and other target views as rendered artifacts.
- Treat rendered artifacts as disposable and reproducible.
- Include enough provenance for a generated artifact to identify the source Objects and versions.
- Avoid storing canonical decisions inside rendered output.

Markdown, websites, SDKs, prompts, schemas, and agent context are rendered artifacts. They are disposable views, never canonical sources.

Renderers MAY provide Product-specific views, layouts, and packages, but those views remain derived artifacts. The Kernel defines renderer interfaces; renderer implementations and rendering layout belong outside the Kernel.

## Product/Application Responsibilities

Products and Applications are consumers of the Object system.

Products may own:

- operational state
- temporary runtime state
- product-private execution data

They MUST:

- Consume Objects through Kernel APIs, object queries, graph traversal, or renderer outputs.
- Define Product behavior in terms of Object kinds, contracts, relationships, and views.
- Extend Creative OS by introducing or consuming Object Types.
- Keep Product-specific state separate from canonical Creative OS data.

They MUST NOT:

- Own canonical data.
- Treat files, Markdown pages, generated docs, or UI state as the source of truth.
- Duplicate reusable concepts instead of promoting them to Objects.
- Bypass Kernel validation.

No Product may own reusable Creative OS knowledge. Reusable concepts must be promoted into Kernel-governed Objects.

## Lifecycle Authority

Lifecycle transitions require authority, evidence, approval records, and immutable lock semantics.

An Object or RelationshipEdge changing state from draft to accepted, accepted to deprecated, deprecated to retired, or any equivalent governed transition MUST be traceable to an authorized actor or process. The transition must record the evidence used, the approval record, the effective version, and any lock semantics that prevent silent mutation of accepted state.

ADR-001 does not fully design the lifecycle authority system. That design is deferred to a future Lifecycle and Approval Authority ADR.

## Scalability Constraints

The Kernel must be designed with the expectation that Creative OS may manage:

- 500+ Products
- 100,000+ Objects
- millions of RelationshipEdges

This scale requires indexing, snapshots, reverse indexes, incremental validation, and impact analysis. These are architectural constraints on future Kernel, Object Store, Graph Engine, and renderer designs.

ADR-001 does not implement or fully specify these mechanisms. That design is deferred to a future Scalability and Indexing ADR.

## Consequences

This decision makes Creative OS object-centric rather than document-centric or product-centric.

Positive consequences:

- Creative OS gains one stable aggregate for all durable concepts, built from explicit Kernel primitives.
- Markdown, schemas, SDKs, prompts, docs, and agent context can be generated consistently from the same source.
- Products can compose shared Objects without duplicating canonical data.
- Relationships become queryable, validatable, and reusable.
- Future Products can extend the system through Object Types instead of Kernel rewrites.
- ADRs and RFCs become governed system records rather than static prose.

Costs and trade-offs:

- The Kernel must be designed carefully because it becomes a long-lived foundation.
- Object contracts require more discipline than free-form Markdown.
- Renderers must be deterministic enough to make generated artifacts trustworthy.
- Migration from file-centric scaffolds requires explicit mapping from documents and folders to Objects.
- Product teams must accept that they consume canonical data rather than own it.
- Kernel-adjacent systems must be designed for high object and edge counts from the beginning.

## Alternatives Considered

### Markdown as Canonical

Creative OS could treat Markdown as the source of truth and derive structured data from frontmatter and prose.

Rejected. Markdown is valuable as a human-readable rendered view, but it is too ambiguous to serve as the canonical representation for contracts, lifecycle rules, graph-native relationships, validation, and multi-target rendering.

### Product-Owned Data Models

Each Product could define and own its own canonical data model.

Rejected. This would make Products fast to start but expensive to compose. Shared concepts such as Characters, Assets, Providers, Workflows, and ADRs would fragment across Products, creating drift and duplicated authority.

### File-System-Centric Specification

Creative OS could make folder structure and file paths the primary architecture.

Rejected. File paths are useful organization and distribution mechanisms, but they are not stable object identity, contract, lifecycle, or graph semantics.

### Renderer-First Architecture

Creative OS could define renderers first and allow each renderer to infer its input model.

Rejected. Renderers must project canonical Objects. If renderers define the model, each output target becomes a competing authority.

## Anti-patterns

The following patterns are explicitly disallowed:

- Treating Markdown as canonical.
- Treating generated artifacts as canonical.
- Letting a Product own canonical Creative OS data.
- Letting a Product own reusable Creative OS knowledge.
- Encoding important relationships only as Markdown links or file paths.
- Creating reusable concepts as local Product fields instead of Objects.
- Adding Product-specific behavior to the Kernel when an Object Type extension is sufficient.
- Storing architectural decisions only in prose files instead of ADR Objects.
- Allowing renderer output to mutate canonical Object state.
- Treating validation as a Product concern rather than a Kernel and Object contract concern.
- Treating transient execution runs, temporary UI state, cache entries, or telemetry events as Objects without meeting Object admission criteria.
- Treating RelationshipEdges as untyped references, backlinks, tags, or comments instead of first-class Kernel primitives.

## Migration from Current ENG-003 Scaffold

The current ENG-003 scaffold should be treated as an early file and output layout, not as the canonical architecture.

Migration should proceed as follows:

1. Identify scaffolded concepts that represent durable Creative OS concepts.
2. Promote those concepts into structured Object definitions.
3. Assign stable Object identities and kinds.
4. Define contracts for initial Object kinds, including `ADR`, `RFC`, `Product`, `Workflow`, `Provider`, `Renderer`, and `Plugin`.
5. Move relationships out of implicit folder placement and Markdown links into graph-native relationship definitions.
6. Regenerate Markdown and other artifacts from Objects.
7. Mark scaffold Markdown files and generated files as rendered views.
8. Prevent Products from treating scaffold folders as canonical ownership boundaries.

This Markdown ADR is a bootstrap artifact. ADR-001 itself should ultimately be represented as an `ADR` Object whose Markdown file is a rendered artifact. Until the Kernel exists, this Markdown ADR records the architectural decision for human review and migration.

## Compatibility

The Kernel must be stable for 5-10 years.

Compatibility requirements:

- Object identity must remain stable across storage, rendering, and Product boundaries.
- Object kind contracts must support versioning and migration.
- Rendered artifacts must identify their source Object versions.
- Products must tolerate compatible Object contract evolution.
- Kernel changes must preserve existing Objects whenever possible.
- New Products must extend Object Types, contracts, renderers, or Application views rather than changing Kernel semantics.
- RelationshipEdges must remain compatible across graph traversal, validation, snapshotting, and rendering.
- Lifecycle transitions must preserve approval and evidence records across versions.

Backward compatibility applies to canonical Objects and Kernel behavior. It does not require generated Markdown or other rendered artifacts to remain byte-for-byte stable.

## Future Work

Future ADRs or RFCs should define:

- Object Identity and Namespace ADR
- Object Contract Schema ADR
- Relationship Taxonomy and Edge Metadata ADR
- Lifecycle and Approval Authority ADR
- Object Versioning and Migration ADR
- Renderer Interface and Provenance ADR
- Object Store and Snapshot Model ADR
- Validation Pipeline ADR
- Product Consumption API ADR
- Event, Runtime State, and Telemetry Boundary ADR
- Scalability and Indexing ADR

Future migration work should also define the bootstrap migration plan for existing scaffold files.

These future decisions must preserve the principle established here: Creative OS is object-centric, and rendered outputs are derived views.

## Final Decision

Creative OS SHALL use an Object-Oriented Specification Kernel.

All durable and reusable concepts in Creative OS are Objects when they meet Object admission criteria. Object is an aggregate built from Kernel primitives: Identity, Kind, Contract, Version, LifecycleState, RelationshipEdge, ValidationResult, RenderedArtifact, and Event. YAML or equivalent structured object definitions are canonical. Markdown is only a rendered view. RFCs and ADRs are Objects, not documents. Products consume Objects and generated views, but may not own reusable Creative OS knowledge. Object relationships are graph-native first-class RelationshipEdges. The Kernel provides stable object semantics for the next 5-10 years, while future Products extend Object Types rather than changing the Kernel.
