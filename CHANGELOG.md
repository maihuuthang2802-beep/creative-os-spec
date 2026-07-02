# Changelog

All notable changes to the Creative OS Engineering Specification are documented in this file.

Versioning: release versions follow `vMAJOR.MINOR.PATCH`. Constitutional changes (locked ADRs/SPECs) require at minimum a MINOR release and a governed amendment per ADR-002.

## v0.1.0 — Creative OS Constitution — 2026-07-02

First official engineering release. Establishes the permanent architectural baseline for all future Creative OS development.

### Summary

EPIC-001 (Creative OS Kernel) specification phase complete. This release locks the constitutional layer: the object-centric kernel architecture, the canonical Kernel Object model (identity, versioning, metadata, contracts, admission), and the single governance model for all lifecycle and approval authority.

### Major Architectural Decisions

- **Object-Centric Kernel (ADR-001).** Every durable concept is an Object; YAML/structured definitions are canonical; Markdown and all generated artifacts are rendered views, never sources of truth. Products consume Objects and never own reusable knowledge. Relationships are graph-native RelationshipEdges.
- **Kernel Object Model (SPEC-OBJECT-001 … 006).** Objects are aggregates of Kernel primitives with ten required conceptual fields. Identity: three-segment version-free canonical ids, registered namespaces, fail-closed collisions, permanent tombstones. Versioning: immutable admitted versions, explicit lineage, mandatory compatibility classification. Metadata: ten required fields plus contract-gated governance block; metadata never overrides lifecycle. Contracts: registered, versioned, immutable; unresolvable contract ⇒ invalid Object. Admission: atomic, explicit, seven criteria, six ordered gates.
- **Single Governance Model (ADR-002).** One lifecycle (`draft → proposed → accepted → superseded/deprecated → retired`, plus `rejected`), lock as orthogonal immutable property, nine authority roles plus the Kernel as execution-only System Actor, four impact classes with reclassification rules, delegation with separation of duties, bounded automation envelope, full audit tuple on every transition. Amended in-release by ADR-002-PATCH-001 (superseded exits, impact class reclassification, Kernel system actor, root authority continuity requirement).

### Locked Documents

| Document | Title |
|---|---|
| ADR-001 | Object-Oriented Specification Kernel |
| ADR-002 | Lifecycle and Approval Authority (incl. PATCH-001) |
| SPEC-001 | Creative OS Kernel Specification |
| SPEC-OBJECT-001 | Kernel Object Specification |
| SPEC-OBJECT-002 | Object Identity and Namespace |
| SPEC-OBJECT-003 | Object Versioning |
| SPEC-OBJECT-004 | Object Metadata |
| SPEC-OBJECT-005 | Object Contract |
| SPEC-OBJECT-006 | Object Admission Policy |

Locked means: content changes only through constitutional amendment per ADR-002 (Class C transition, supersession by successor document). See BASELINE.md.

### Known Limitations

- No implementation exists. This release is specification only (`implementation: false`).
- Graph, API, Storage, Validation, Renderer, and Event models are unspecified (pending capability epics).
- Root Authority Continuity mechanism is a stated constitutional requirement with the design deferred to a future ADR.
- SPEC-GOVERNANCE-001 (delegation records, boards, review windows, scope grammar) not yet authored; ADR-002 roles are constitutionally defined but not operationalized.
- Scalability and indexing mechanisms for the stated scale targets (500+ Products, 100,000+ Objects, millions of edges) are deferred to a future ADR.
- The constitution documents themselves are hand-authored Markdown bootstrap artifacts; their promotion into Kernel Objects awaits Object Store implementation (ADR-001 §Migration).

### Future Epics

- **EPIC-002 — Knowledge Graph.** SPEC-GRAPH-001 RelationshipEdge, relationship taxonomy, traversal semantics.
- **EPIC-003 — Kernel API.** SPEC-KERNEL-API-001 logical Object API (gated on this release per SPEC-OBJECT-001).
- **EPIC-004 — Object Store.** SPEC-STORE-001 persistence and snapshot model.
- **EPIC-005 — Validation Pipeline.** SPEC-VALIDATION-001.
- **EPIC-006 — Rendering.** SPEC-RENDER-001 RenderedArtifact and provenance.
- **Governance track.** SPEC-GOVERNANCE-001, Root Authority Continuity ADR, SPEC-EVENT-001.
