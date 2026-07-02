# SPEC-OBJECT-003: Object Versioning

## Status

Draft.

## Purpose

Define the engineering contract for Kernel Object versioning in Creative OS.

This specification defines WHAT an Object version is, WHAT lineage it must preserve, WHAT immutability rules apply to admitted versions, and WHAT compatibility classifications govern version changes. It does not define version identifier encoding, storage of version history, diffing algorithms, or migration tooling.

## Source Authority

This specification follows, in order of precedence:

- ADR-001: Object-Oriented Specification Kernel (locked)
- SPEC-001: Creative OS Kernel Specification (locked)
- SPEC-OBJECT-001: Kernel Object Specification (locked)
- SPEC-OBJECT-002: Object Identity and Namespace

The locked documents are constitutional. This specification MUST NOT reinterpret, weaken, or redesign them. Where this specification is ambiguous, the locked documents take precedence.

SPEC-001 defines the Version Manager module and the Version Model (Kernel Version, Object Version, Contract Version, Renderer Version). This specification details the Object version domain within that model. It does not redefine the Version Manager.

## Scope

This specification covers:

- the Object version domain
- version comparability rules
- version lineage: parent, supersedes, replaced_by, compatibility lineage
- immutability of admitted Object versions
- compatibility classification of version changes
- the relationship between Object versions and contract versions
- version participation in snapshots and rendered artifact provenance

This specification does not cover:

- version identifier encoding or numbering scheme selection
- storage or retention of version history (future SPEC-STORE-001)
- contract version internals (SPEC-OBJECT-005)
- RelationshipEdge versioning internals (future SPEC-GRAPH-001)
- migration execution tooling

## Object Version Domain

### Definition

The Object version domain is the version domain, in the SPEC-001 Version Manager sense, that governs revisions of Kernel Objects.

Every Object revision MUST carry exactly one Object version. An Object version identifies one immutable revision of one Object identity.

An Object version is meaningful only in combination with a canonical Object `id` (SPEC-OBJECT-002). The pair (`id`, Object version) identifies exactly one immutable Object revision.

### Domain Boundaries

Object versions MUST NOT be compared directly with versions from other domains:

- Kernel Version
- Contract Version
- Renderer Version
- RelationshipEdge version

Cross-domain relationships (for example, which contract version governs which Object version) are expressed through explicit references and compatibility validation, never through direct version comparison.

### Comparability

Within the Object version domain, for a single Object identity, versions MUST be comparable:

- The Kernel MUST be able to determine, for any two versions of the same Object, their lineage relationship: ancestor, descendant, same, or divergent.
- Comparison MUST be deterministic for the same version records.
- Comparison is lineage-based, not merely ordinal. Two versions on divergent lineage branches are comparable as divergent even if neither precedes the other.

Versions of two different Object identities are not comparable, even within the Object version domain. Relationships between different Objects are RelationshipEdges, not version lineage.

## Version Lineage

### Lineage Fields

The Object `version_ref` (SPEC-OBJECT-001) MUST support the following lineage concepts:

- `object version` — the identity of this revision within the Object version domain.
- `contract version` — the contract version selection governing this revision.
- `parent version` — the version this revision was derived from, if any. The initial admitted version has no parent.
- `supersedes` — the version or Object identity this revision supersedes, where a governed supersession exists.
- `replaced_by` — the version or Object identity that replaces this revision, where a governed replacement exists.
- `compatibility lineage` — the record of which prior versions this revision is compatible with, per the compatibility classification below.

### Lineage Rules

Version lineage MUST:

- form a connected history for each Object identity, rooted at the initial admitted version
- be preserved across migration, deprecation, replacement, and supersession, as required by SPEC-OBJECT-001
- record supersession and replacement only through governed lifecycle transitions with authority, evidence, and approval per SPEC-001 lifecycle rules
- survive storage backend changes and snapshots

Version lineage MUST NOT:

- be inferred from timestamps, file modification times, folder contents, or rendered artifact state
- be rewritten to hide or reorder history; corrections are new lineage records, not history edits
- cross Object identities except through explicit `supersedes` / `replaced_by` references created by governed transitions

### Divergent Lineage

Divergent lineage (two revisions sharing a parent) MAY exist only where the governing contract and lifecycle policy allow it. When divergence exists:

- each branch preserves its own lineage
- convergence, if any, is an explicit governed operation recorded in lineage
- the Kernel MUST be able to report divergence in validation and impact analysis

This specification does not define branching workflows. It requires only that lineage represent divergence honestly when policy allows it.

## Immutability of Admitted Versions

An admitted Object version is immutable.

- Once a revision is admitted at a version, the canonical content of that (`id`, version) pair MUST NOT change.
- Any change to an Object produces a new version with a `parent version` reference.
- This rule aligns with SPEC-001 lock semantics: locked accepted state cannot be silently mutated. Version immutability extends that principle to every admitted revision, so snapshots, rendered artifact provenance, validation results, and approval records remain trustworthy.

The following are NOT mutations of an admitted version:

- adding new ValidationResults, Events, RenderedArtifact references, or RelationshipEdges that reference the version
- lifecycle transitions of the Object recorded through `lifecycle_ref`
- adding lineage records (`replaced_by`) created by later governed operations

These are governed records that accumulate around an immutable revision; they do not alter the revision's canonical content.

## Compatibility Classification

Every version change from a parent version to a new version MUST carry exactly one compatibility classification:

### compatible

The new version preserves the contract expectations that existing consumers rely on. Existing valid references to the Object remain valid. Examples of compatible evolution are defined in SPEC-OBJECT-001 §Compatibility (adding optional metadata allowed by contract, adding aliases, adding RelationshipEdges, moving to a compatible contract version).

A compatible version change requires no migration metadata.

### incompatible-with-migration

The new version breaks expectations that existing consumers may rely on. An incompatible change MUST include migration metadata as defined by SPEC-001 §Migration:

- source version
- target version
- affected kinds or primitives
- compatibility classification
- authority
- evidence
- approval where required
- validation requirements
- rollback or supersession metadata where applicable

The Kernel MUST reject an incompatible version change that lacks required migration metadata.

### superseding

The new revision replaces the old version or Object as the governed successor. Supersession is a lifecycle-governed operation:

- `supersedes` is recorded on the successor
- `replaced_by` is recorded on the superseded version or Object
- deprecation or retirement of the superseded subject follows lifecycle rules and produces tombstone behavior per SPEC-OBJECT-002 where identity changes

Supersession MAY also be compatible or incompatible in its consumer-facing effect; the classification records both facts where applicable.

### Classification Rules

- Classification is validated by the Validation Engine against the governing contract's compatibility rules (SPEC-001 §Compatibility Validation).
- Classification MUST be explicit. The Kernel MUST NOT infer compatibility from the size or shape of a change.
- Misclassification discovered later is corrected by a new governed record, not by rewriting the original classification.

## Object Version and Contract Version

Every admitted Object version MUST reference exactly one governing contract version selection (SPEC-OBJECT-001 `contract_ref`).

Rules:

- The Kernel MUST be able to determine, for any Object revision, which contract version governed it at admission.
- Validation of a revision uses the referenced contract version, not the latest contract version, unless a validation request explicitly selects otherwise.
- When a contract evolves compatibly, existing Object versions remain governed by their recorded contract version and remain valid per compatibility rules.
- When a contract evolves incompatibly, existing Object versions remain valid under their recorded contract version; adopting the new contract version requires a new Object version with the appropriate compatibility classification and migration metadata where required.
- A deprecated contract version leaves the Object valid only where compatibility rules allow, per SPEC-OBJECT-001 §Contract Reference.

## Snapshots and Provenance

Restating SPEC-001 obligations as they bind Object versions; this specification does not redesign snapshots or rendering:

- Every snapshot MUST record the exact Object versions it includes.
- Every RenderedArtifact MUST record the source Object versions and source contract versions in provenance.
- Version selection for snapshots and render requests MUST reference immutable admitted versions or explicit version selections, never "current state" without version resolution.
- Because admitted versions are immutable, a snapshot or provenance record referencing (`id`, version) remains accurate permanently.

Snapshot construction, identity, manifests, and retention belong to future SPEC-STORE-001, per SPEC-OBJECT-001 §Snapshot References.

## Versioning Invariants

The following rules MUST never be violated:

- Every Object revision has exactly one Object version.
- (`id`, Object version) identifies exactly one immutable revision.
- Admitted Object versions are immutable; changes create new versions.
- Version lineage is preserved across migration, deprecation, replacement, and supersession.
- Lineage is never inferred from timestamps, folders, or rendered artifacts.
- History is never rewritten; corrections are new records.
- Versions are compared only within their version domain.
- Versions of different Object identities are never compared as lineage.
- Every version change carries an explicit compatibility classification.
- Incompatible changes without migration metadata are rejected.
- Supersession and replacement occur only through governed lifecycle transitions.
- Every Object version records its governing contract version.
- Snapshots and rendered artifact provenance record exact Object versions.
- Canonical Object `id` never encodes version (SPEC-OBJECT-002).

## Engineering Examples

These examples are conceptual. They are not storage schemas, API payloads, or implementation requirements.

### Example: Compatible Revision

Input:

- Object: `core:character:mai-lan`, version `1`, contract `contract:character` version `1`
- change: add optional metadata tags allowed by the contract

Expected Kernel behavior:

- New version `2` admitted with `parent version` = `1`.
- Compatibility classification: `compatible`. No migration metadata required.
- Version `1` remains immutable and resolvable; snapshots referencing version `1` are unaffected.
- Validation Engine validates version `2` against contract `contract:character` version `1`.

### Example: Incompatible Change With Migration

Input:

- Object: `core:workflow:publish`, version `3`
- change: restructures required fields under a new contract version `contract:workflow` version `2`

Expected Kernel behavior:

- Version Manager requires migration metadata: source version `3`, target version `4`, affected kind `Workflow`, classification `incompatible-with-migration`, authority, evidence, approval, validation requirements.
- Without migration metadata, admission of version `4` is rejected.
- With approved migration metadata, version `4` is admitted; lineage records parent `3` and the migration reference.
- Version `3` remains valid under contract version `1` per compatibility rules.

### Example: Supersession Across Object Identities

Input:

- `core:workflow:publish-v1` is superseded by new Object `core:workflow:publish-v2`

Expected Kernel behavior:

- Lifecycle Manager validates the supersession transition with authority, evidence, and approval.
- Successor records `supersedes: core:workflow:publish-v1`.
- Superseded Object records `replaced_by: core:workflow:publish-v2`.
- Identity tombstone behavior follows SPEC-OBJECT-002.
- Both lineages remain resolvable; neither history is rewritten.

### Example: Rejected History Rewrite

Input:

- request to edit the canonical content of `core:adr:adr-001` version `1` "in place" to fix a typo

Expected Kernel behavior:

- Request rejected: admitted versions are immutable.
- Correct path: admit version `2` with `parent version` = `1`, classification `compatible` (if the contract treats the change as compatible).
- Rendered Markdown regenerates from version `2`; provenance shows version `2`.

### Example: Snapshot Version Pinning

Input:

- snapshot request including `core:adr:adr-001` at version `1` and `core:spec:spec-001` at version `2`

Expected Kernel behavior:

- Snapshot manifest records both (`id`, version) pairs exactly.
- Later admission of new versions of either Object does not change the snapshot.
- A render from this snapshot produces RenderedArtifact provenance naming these exact versions and their contract versions.

## Anti-patterns

The following are prohibited:

- mutating an admitted Object version in place
- deleting or rewriting version history
- inferring version order from timestamps, file modification times, or folder contents
- encoding version into the canonical Object `id`
- comparing versions across version domains
- comparing versions of different Object identities as lineage
- implicit compatibility: treating a change as compatible because it "looks small"
- incompatible changes without migration metadata
- supersession or replacement without lifecycle authority, evidence, and approval
- treating the latest version as implicitly canonical for snapshots or rendering without explicit version resolution
- using rendered artifact regeneration as a versioning mechanism
- product-private version counters acting as version authority

## Compatibility

Object versioning is the mechanism by which everything else stays compatible. Per ADR-001, the Kernel must preserve existing Objects whenever possible for 5-10 years.

Compatible evolution of this versioning model MAY include:

- adding new lineage metadata fields that do not alter existing lineage meaning
- adding new compatibility classifications for finer-grained policy, provided existing classifications keep their meaning
- extending divergence and convergence policy through contracts and lifecycle policies

Incompatible changes to this versioning model MUST require migration records, compatibility validation, authority, evidence, and approval, including:

- changing the meaning of an existing compatibility classification
- changing lineage semantics in a way that reinterprets existing lineage records
- any change that breaks the resolvability or immutability of existing (`id`, version) pairs

Consumers — Products, renderers, validators, the graph engine — MUST tolerate compatible Object version evolution and MUST NOT depend on version identifier formats beyond what the Version Manager exposes for comparison.

## Future Dependencies

The following future specifications depend on this document and MUST preserve its rules:

- SPEC-GRAPH-001 RelationshipEdge — edge `valid_from` / `valid_until` may reference Object versions; edge versioning is a separate domain following the same lineage principles.
- SPEC-KERNEL-API-001 Object API — version selection inputs for validate, query, snapshot, and render operations.
- SPEC-STORE-001 Object Store and Snapshot Model — persistence of immutable versions, lineage records, and snapshot manifests.
- SPEC-VALIDATION-001 Validation Pipeline — version validation and compatibility validation execution.
- SPEC-RENDER-001 RenderedArtifact and Provenance — provenance recording of source Object and contract versions.
- Object Versioning and Migration ADR (named in ADR-001 Future Work) — governance-level migration policy.
