# SPEC-OBJECT-002: Object Identity and Namespace

## Status

Draft.

## Purpose

Define the engineering contract for Kernel Object identity and namespaces in Creative OS.

This specification defines WHAT a canonical Object identity is, WHAT rules govern namespaces, aliases, slugs, deprecated identities, cross-product references, and collisions. It does not define storage encoding, database keys, URL schemes, or API signatures.

## Source Authority

This specification follows, in order of precedence:

- ADR-001: Object-Oriented Specification Kernel (locked)
- SPEC-001: Creative OS Kernel Specification (locked)
- SPEC-OBJECT-001: Kernel Object Specification (locked)

These documents are constitutional. This specification MUST NOT reinterpret, weaken, or redesign them. Where this specification is ambiguous, the locked documents take precedence.

SPEC-OBJECT-001 §Required Follow-Up Specification mandates that SPEC-OBJECT-002 define: canonical ID grammar, namespace hierarchy, alias resolution order, reserved namespaces, deprecated ID tombstones, cross-product references, and collision handling. This specification fulfills that mandate.

## Scope

This specification covers:

- canonical ID grammar
- namespace hierarchy
- namespace registration and reservation
- reserved namespaces
- alias and slug semantics
- alias resolution order
- deprecated ID tombstones
- cross-product references
- collision detection and handling

This specification does not cover:

- storage key encoding
- database indexing
- URL or URI design
- API endpoint design
- graph traversal semantics (future SPEC-GRAPH-001)
- version identity internals (SPEC-OBJECT-003)

## Identity Model

Identity is the stable address of a Kernel-governed entity, as defined by ADR-001 and SPEC-001.

Every Kernel Object has exactly one immutable canonical `id`. All other identifiers — aliases, slugs, deprecated ids — are resolution paths to that canonical `id`, never parallel identities.

Identity is a Kernel responsibility. The Kernel assigns, validates, resolves, and preserves identities. No Product, Plugin, renderer, or storage backend may assign or reassign canonical identity outside Kernel governance.

## Canonical ID Grammar

### Conceptual Structure

A canonical Object `id` MUST be composed of three ordered logical segments:

1. `namespace` — the identity domain the Object belongs to.
2. `kind-segment` — the registered Object kind, in its registered form.
3. `local-id` — the identifier that is unique within the namespace and kind-segment pair.

Conceptually: `<namespace> : <kind-segment> : <local-id>`.

The colon-separated form above is a conceptual notation used throughout Creative OS specifications. The Kernel MUST define one canonical textual form for identity comparison. Alternate encodings for storage or transport are implementation concerns and are out of scope, but every encoding MUST be losslessly convertible to the canonical form.

### Segment Rules

Each segment MUST:

- be non-empty
- be case-stable: the canonical form has exactly one casing, and identity comparison uses the canonical casing only
- use a restricted, deterministic character set defined by Kernel identity rules; the character set MUST exclude path separators, whitespace, and characters that create ambiguity with the segment delimiter
- have a bounded length defined by Kernel identity rules, so identity is usable in indexes, snapshots, provenance records, and RelationshipEdge references at the scale constraints named in ADR-001 (100,000+ Objects, millions of edges)

Each segment MUST NOT:

- encode a file path or folder location
- encode a storage backend detail
- encode a rendered artifact location
- encode a Product-private meaning that changes the identity's interpretation

### local-id Rules

The `local-id` MUST:

- be unique within its `namespace` + `kind-segment` scope
- be assigned at Object admission
- remain immutable after admission

The `local-id` MAY be human-meaningful (for example `adr-001`) or opaque (for example a generated identifier). Human meaning is a convenience; it carries no semantic authority. The Kernel MUST NOT infer kind, lifecycle, version, or relationships from the content of a `local-id`.

### Whole-ID Rules

The full canonical `id` MUST:

- identify exactly one Kernel Object
- be globally unique within Creative OS identity rules
- remain stable across versions, storage backends, rendered artifacts, snapshots, Products, and graph traversal
- be usable as `source_id` or `target_id` in RelationshipEdges

The full canonical `id` MUST NOT:

- contain version information; version identity belongs to `version_ref` (SPEC-OBJECT-003)
- be confused with a versioned reference: a versioned reference combines a canonical `id` with an explicit version selection (for example `contract:adr:1` in SPEC-001 examples, meaning contract `adr` at version `1`). A versioned reference is a reference form used by `contract_ref`, snapshots, and provenance; it is not itself a canonical Object `id`
- contain lifecycle information; lifecycle belongs to `lifecycle_ref`
- be derived solely from a folder path, Markdown heading, or rendered artifact location
- be silently reassigned or reused

## Namespace Hierarchy

### Namespace as Identity Domain

A namespace is an identity domain, not a folder, not a storage path, not a Product boundary, and not an access control system.

Every Object identity MUST belong to exactly one namespace.

### Hierarchy

Namespaces MAY be hierarchical. A hierarchical namespace is an ordered sequence of namespace segments, each governed by the same segment rules as canonical ID segments.

Hierarchy semantics:

- A child namespace is a distinct identity domain. It does not inherit Objects from its parent.
- Uniqueness of a `local-id` is scoped to its exact namespace plus kind-segment, not to the namespace subtree.
- Delegation: the registrant of a namespace MAY be granted authority to register child namespaces under it, subject to Kernel registration rules and reserved-namespace rules.
- Hierarchy is for organization and delegation of identity domains. It MUST NOT encode canonical relationships between Objects; those are RelationshipEdges.

### Namespace Registration

Namespaces MUST be registered through Kernel rules before any Object identity is admitted in them.

Namespace registration MUST record:

- namespace identity
- registrant identity (actor, team, Product, or Plugin)
- provenance
- registration Event

Namespace registration MUST fail when:

- the namespace collides with a registered or reserved namespace
- the namespace violates segment rules
- the registrant lacks authority under Kernel registration rules
- the registration attempts to claim ownership of reusable Creative OS knowledge for a Product

Registering a namespace does not grant ownership of the Objects within it. Products and Plugins may register namespaces to organize identity, but canonical knowledge remains Kernel-governed per ADR-001.

## Reserved Namespaces

### Reservation Semantics

A reserved namespace is a namespace whose registration and identity admission are restricted to the Kernel or to explicitly authorized Kernel governance processes.

The following namespaces are reserved for Kernel governance:

- `kernel` — Kernel self-description records
- `contract` — registered contracts
- `edge` — RelationshipEdge identities
- `event` — Event identities
- `render` — RenderedArtifact identities
- `snapshot` — snapshot identities (future SPEC-STORE-001)
- `system` — Kernel-internal governed records
- `core` — shared core Object kinds and shared canonical concepts

This list establishes the initial reservation set. Future specifications MAY extend the reserved set through Kernel governance. They MUST NOT unreserve a namespace that has admitted identities.

### Reservation Rules

- Products and Plugins MUST NOT register namespaces inside the reserved set.
- The Kernel MUST reject identity admission in a reserved namespace unless the request comes through the authorized governance path for that namespace.
- Use of an unregistered namespace MUST fail closed: the Kernel rejects the identity rather than implicitly creating the namespace.

## Slugs

An Object MAY have a human-readable slug, as established in SPEC-OBJECT-001.

Slugs MUST:

- be aliases, never canonical identity
- be unique within their configured slug scope (a namespace, a namespace + kind pair, or another registered scope)
- be changeable through alias rules without changing canonical identity
- resolve to exactly one canonical `id` within their scope

Slugs MUST NOT:

- be the only stable identifier for a Kernel Object
- be used as `source_id` or `target_id` in canonical RelationshipEdges
- be used in snapshot manifests or rendered artifact provenance as the identity of record

## Aliases

An alias is a registered alternate name that resolves to one canonical `id`.

Aliases MUST:

- resolve to exactly one canonical `id`
- be validatable
- preserve provenance, including whether the alias was created by rename, migration, import, or convenience registration
- be registered through Kernel rules, producing an Event

Aliases MUST NOT:

- create additional canonical Objects
- form alias chains as canonical resolution: alias resolution MUST terminate at a canonical `id` in one governed resolution, even if the Kernel internally flattens historical chains
- be ambiguous: a single alias value within one scope MUST NOT resolve to more than one canonical `id`

## Alias Resolution Order

When the Kernel resolves an identifier string to an Object identity, resolution MUST follow this order:

1. **Canonical id match.** If the identifier is a valid canonical `id` that resolves to an active, deprecated, or retired Object, resolution stops here.
2. **Registered alias match.** If the identifier exactly matches a registered alias in the applicable scope, it resolves to that alias's canonical `id`.
3. **Slug match.** If the identifier matches a slug within the applicable slug scope, it resolves to that slug's canonical `id`.
4. **Tombstone match.** If the identifier matches a deprecated or retired identity's tombstone, resolution returns the tombstone's resolution target per the tombstone rules below.
5. **Failure.** Otherwise resolution fails with a structured failure record. Resolution MUST NOT fall back to fuzzy matching, path guessing, or Markdown-link interpretation.

Resolution ambiguity at any step MUST fail closed. If an identifier could match at two steps with different results in the same scope, the Kernel MUST report the ambiguity rather than pick one.

Resolution MUST be deterministic: the same identifier, scope, and registry state always produce the same result.

## Deprecated ID Tombstones

### Tombstone Semantics

When an Object identity is deprecated or retired, the Kernel MUST create a tombstone record for that identity.

A tombstone MUST record:

- the deprecated canonical `id`
- the lifecycle state at tombstone creation (deprecated, retired, superseded)
- the resolution target
- authority, evidence, and approval references per lifecycle rules
- effective time or version
- provenance

### Resolution Targets

A tombstone's resolution target MUST be one of:

- the original Object (still resolvable per compatibility rules)
- a replacement Object identity
- a deprecation record
- a migration record
- the tombstone record itself (a terminal tombstone with no replacement)

### Reservation

A deprecated or retired `id` MUST remain reserved permanently.

- The Kernel MUST NOT admit a new, unrelated Object under a tombstoned `id`.
- A tombstoned `id` MAY be reactivated only through an explicit approved migration or supersession record that preserves the identity's original meaning.
- Tombstones MUST survive snapshots, migration, and storage backend changes.

## Cross-Product References

Products consume Objects; they do not own identity.

Cross-product reference rules:

- A Product MUST reference Kernel Objects by canonical `id`, or by an identifier that the Kernel resolves through the alias resolution order above.
- A Product MUST NOT maintain a product-local remapping table that assigns its own canonical identities to Kernel Objects. Product-private lookup caches are operational state and MUST NOT become a competing identity authority.
- A Product referencing an Object in another Product's registered namespace requires no special permission from that Product: namespaces are identity domains, not ownership boundaries. Access and visibility policy is metadata and governance concern, not identity concern.
- Canonical relationships between Objects referenced across Products MUST be RelationshipEdges, not embedded id lists in Product data.
- Rendered artifacts consumed by Products MUST carry provenance identifying source canonical ids; a Product MUST NOT re-derive identity from rendered artifact paths.

## Collision Detection and Handling

### Detection Scope

Identity collision detection MUST cover, at minimum:

- active Object identities
- deprecated Object identities
- retired Object identities
- reserved identities and reserved namespaces
- registered aliases and slugs within their scopes

A requested canonical `id` collides when it equals any identity in the detection scope under canonical-form comparison.

### Fail-Closed Policy

Identity collision MUST fail closed, as required by SPEC-OBJECT-001.

When a collision is detected during Object admission, alias registration, or namespace registration, the Kernel MUST reject the request and produce a structured failure record identifying the colliding identity and its state.

The Kernel MUST NOT resolve collisions by:

- overwriting the existing identity record
- silently generating a variant identity
- reusing a tombstoned identity
- demoting the existing identity to an alias

### Permitted Resolutions

A rejected request may proceed only when one of the following is supplied:

- a different canonical `id`
- an approved alias mapping that makes the requested identifier an alias of the existing Object
- an approved migration record
- an approved replacement or supersession record

Each permitted resolution requires the authority, evidence, and approval records that lifecycle rules demand, and MUST produce an Event.

## Identity Invariants

The following rules MUST never be violated:

- Every Kernel Object has exactly one immutable canonical `id`.
- Canonical ids are globally unique within Creative OS identity rules.
- Canonical ids contain no version or lifecycle information.
- Namespaces are identity domains, never storage paths or folders.
- Namespaces are registered before use; unregistered namespace use fails closed.
- Reserved namespaces admit identities only through authorized governance paths.
- Slugs and aliases are resolution paths, never canonical identity.
- Alias resolution is deterministic and fails closed on ambiguity.
- Deprecated ids are tombstoned and permanently reserved.
- Tombstoned ids are never reused for unrelated Objects.
- Identity collisions fail closed.
- Products reference Objects by canonical id; product-local identity authorities are prohibited.
- Identity assignment, resolution, and reservation are Kernel responsibilities.

## Engineering Examples

These examples are conceptual. They are not storage schemas, API payloads, or implementation requirements.

### Example: Canonical ID for an ADR Object

- namespace: `core`
- kind-segment: `adr`
- local-id: `adr-001`
- conceptual canonical id: `core:adr:adr-001`

The Markdown file `adr/ADR-001-Object-Oriented-Specification-Kernel.md` is a RenderedArtifact location. It is not the identity. Moving or regenerating the file changes nothing about `core:adr:adr-001`.

### Example: Namespace Registration by a Plugin

Input:

- namespace: `novel-studio`
- registrant: `plugin:novel-studio`
- provenance: plugin registration record

Expected Kernel behavior:

- Kernel validates segment rules and checks collisions against registered and reserved namespaces.
- `novel-studio` does not collide; registration succeeds and produces an Event.
- The plugin may now request admission of Objects such as `novel-studio:character:mai-lan`.
- The plugin does not own `novel-studio:character:mai-lan` as product-private knowledge; the Object is Kernel-governed.

### Example: Alias Resolution

Registry state:

- canonical id: `core:spec:spec-object-001`
- registered alias: `spec-object-1` (import provenance)
- slug: `kernel-object-specification` (scope: `core` + `spec`)

Resolution requests:

- `core:spec:spec-object-001` → step 1 canonical match.
- `spec-object-1` → step 2 alias match → `core:spec:spec-object-001`.
- `kernel-object-specification` → step 3 slug match → `core:spec:spec-object-001`.
- `spec-object-99` → no match at any step → structured resolution failure.

### Example: Collision Fails Closed

Input:

- admission request for canonical id `core:adr:adr-001`
- existing Object `core:adr:adr-001` is retired with a tombstone

Expected Kernel behavior:

- Collision detected against a tombstoned identity.
- Admission rejected; failure record identifies the tombstone and its resolution target.
- Requester must supply a different canonical id, or an approved migration or supersession record that legitimately continues the original identity.

### Example: Tombstone with Replacement

Input:

- `core:workflow:publish-v1` is superseded by `core:workflow:publish-v2`

Expected Kernel behavior:

- Lifecycle transition records supersession with authority, evidence, and approval.
- Tombstone created for `core:workflow:publish-v1` with resolution target `core:workflow:publish-v2`.
- Resolution of `core:workflow:publish-v1` returns the tombstone resolution target per compatibility rules.
- `core:workflow:publish-v1` remains permanently reserved.

## Anti-patterns

The following are prohibited:

- deriving identity from folder paths, file names, Markdown headings, or rendered artifact locations
- embedding version, lifecycle state, or storage hints inside canonical ids
- treating namespaces as folders, mount points, or access control lists
- creating Objects in unregistered namespaces
- Products or Plugins registering inside reserved namespaces
- using slugs as canonical identity or as RelationshipEdge endpoints
- alias chains presented as canonical resolution
- fuzzy, heuristic, or path-based identity resolution fallbacks
- reusing deprecated or retired ids for unrelated Objects
- resolving collisions by overwriting or silently renaming
- product-local identity remapping tables acting as identity authorities
- assigning identity outside Kernel governance

## Compatibility

Identity is the most compatibility-critical surface in Creative OS. Per ADR-001, identity must remain stable across storage, rendering, and Product boundaries for 5-10 years.

Compatible evolution MAY include:

- registering new namespaces
- registering new aliases and slugs for existing Objects
- extending the reserved namespace set through Kernel governance
- tightening segment character or length rules for future identities, provided existing admitted identities remain valid and resolvable

Incompatible changes MUST require migration records, compatibility validation, authority, evidence, and approval, including:

- changing the canonical form rules in a way that alters comparison of existing identities
- renaming a namespace containing admitted identities
- any change that would break resolution of an existing canonical id, alias, slug, or tombstone

Snapshots, rendered artifact provenance, RelationshipEdges, approval records, and Events all reference canonical ids. Any identity evolution MUST preserve the resolvability of every id those records contain.

## Future Dependencies

The following future specifications depend on this document and MUST preserve its rules:

- SPEC-OBJECT-003 Object Versioning — version identity within the Object version domain; canonical id remains version-free.
- SPEC-GRAPH-001 RelationshipEdge — edge endpoints are canonical ids; `edge` namespace identities.
- SPEC-KERNEL-API-001 Object API — resolution requests implement the alias resolution order defined here.
- SPEC-STORE-001 Object Store and Snapshot Model — storage keys and snapshot manifests must round-trip canonical ids losslessly; `snapshot` namespace identities.
- SPEC-GOVERNANCE-001 Authority, Ownership, and Policy — authority rules for namespace registration, reserved namespace allocation, and tombstone reactivation.
- SPEC-METADATA-001 Metadata Schema — slug scope configuration metadata.

Per SPEC-OBJECT-001, this specification MUST be completed and approved before SPEC-KERNEL-API-001 Object API or SPEC-STORE-001 Object Store and Snapshot Model implementation work begins.
