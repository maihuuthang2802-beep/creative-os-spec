# MS-001: Object Foundation — Milestone Summary

Epic: EPIC-001 Creative OS Kernel
Milestone: MS-001 Object Foundation
Status: Specification set complete — all documents Draft, pending approval through lifecycle authority.

## 1. Milestone Summary

MS-001 completes the specification layer of the Kernel Object model. Building on the locked constitutional documents (ADR-001, SPEC-001, SPEC-OBJECT-001), five specifications were authored:

### SPEC-OBJECT-002: Object Identity and Namespace

Locks down the identity surface: three-segment canonical ID grammar (`namespace : kind-segment : local-id`), namespace hierarchy as identity domains (never folders), namespace registration and delegation, the reserved namespace set (`kernel`, `contract`, `edge`, `event`, `render`, `snapshot`, `system`, `core`), slug and alias semantics, a five-step deterministic alias resolution order, deprecated ID tombstones with permanent reservation, cross-product reference rules, and fail-closed collision handling with four permitted resolutions. Fulfills the mandatory follow-up list in SPEC-OBJECT-001 §Required Follow-Up Specification.

### SPEC-OBJECT-003: Object Versioning

Locks down the Object version domain: (`id`, version) identifies one immutable revision; lineage fields (parent, supersedes, replaced_by, compatibility lineage) with preservation rules; admitted versions are immutable — changes mint new versions; explicit compatibility classification of every version change (compatible / incompatible-with-migration / superseding); binding between Object versions and their recorded governing contract version; version pinning obligations for snapshots and rendered artifact provenance.

### SPEC-OBJECT-004: Object Metadata

Locks down value contracts for the ten required metadata fields and the eight optional governance metadata fields from SPEC-OBJECT-001, plus the boundary invariants: `metadata.status` never overrides `lifecycle_ref`; tags never replace RelationshipEdges; metadata never holds canonical relationships; domain ≠ namespace ≠ kind; visibility declares intent but enforces nothing. Metadata changes are versioned Object revisions; metadata shape is contract-gated.

### SPEC-OBJECT-005: Object Contract

Locks down what a contract must declare (governed kinds, field structure, metadata constraints, invariants, lifecycle rules, relationship permissions, validation rules, renderer eligibility, explicit compatibility rules), contract identity in the reserved `contract` namespace, immutable registered contract versions, `contract_ref` resolution semantics (unresolvable ⇒ invalid, no fallback), compatible vs incompatible contract evolution with mandatory migration metadata, and extension-by-registration-never-mutation boundaries for Products and Plugins.

### SPEC-OBJECT-006: Object Admission Policy

Locks down admission as an atomic, explicit, deterministic governed decision: six-step precondition ordering (kind → contract → identity → criteria → contract validation → admission), per-criterion evaluation contracts for all seven admission criteria, fail-closed rejection with structured rejection records, re-application rules, and the four-step promotion path for non-Objects. Authority design is explicitly deferred to the Lifecycle and Approval Authority ADR.

### Consistency Review Outcome

Each specification was reviewed against the locked documents and its predecessors after authoring. No contradictions with ADR-001, SPEC-001, or SPEC-OBJECT-001. One clarification was added during review: SPEC-OBJECT-002 distinguishes canonical ids (version-free) from versioned references (id + version selection, the form used in SPEC-001 examples such as `contract:adr:1`), preventing an apparent conflict. Responsibilities of SPEC-001 Kernel modules (Object Registry, Contract Registry, Lifecycle Manager, Validation Engine, Version Manager) are restated where needed but never re-owned.

## 2. Dependency Graph

```text
ADR-001 (locked)
  └── SPEC-001 (locked)
        └── SPEC-OBJECT-001 (locked)
              ├── SPEC-OBJECT-002 Identity & Namespace   [draft]
              │     ├── SPEC-OBJECT-003 Versioning       [draft]
              │     ├── SPEC-OBJECT-005 Contract         [draft]  (contract namespace, versioned refs)
              │     └── SPEC-OBJECT-006 Admission        [draft]  (identity gate, collision rules)
              ├── SPEC-OBJECT-003 Versioning             [draft]
              │     ├── SPEC-OBJECT-004 Metadata         [draft]  (metadata changes are revisions)
              │     ├── SPEC-OBJECT-005 Contract         [draft]  (contract version domain, classification)
              │     └── SPEC-OBJECT-006 Admission        [draft]  (initial version, lineage root)
              ├── SPEC-OBJECT-004 Metadata               [draft]
              │     └── SPEC-OBJECT-006 Admission        [draft]  (metadata floor at gate 5)
              └── SPEC-OBJECT-005 Contract               [draft]
                    └── SPEC-OBJECT-006 Admission        [draft]  (contract gate, contract validation)

Outward edges (pending, unblocked by this milestone):
  SPEC-OBJECT-002 ──► SPEC-GRAPH-001, SPEC-KERNEL-API-001, SPEC-STORE-001, SPEC-GOVERNANCE-001
  SPEC-OBJECT-003 ──► SPEC-GRAPH-001, SPEC-KERNEL-API-001, SPEC-STORE-001, SPEC-VALIDATION-001, SPEC-RENDER-001
  SPEC-OBJECT-004 ──► SPEC-METADATA-001, SPEC-GOVERNANCE-001, SPEC-RENDER-001
  SPEC-OBJECT-005 ──► SPEC-VALIDATION-001, SPEC-GRAPH-001, SPEC-RENDER-001
  SPEC-OBJECT-006 ──► SPEC-KERNEL-API-001, SPEC-VALIDATION-001, SPEC-EVENT-001, SPEC-GOVERNANCE-001
```

## 3. Remaining Risks

1. **Lifecycle authority is undesigned.** ADR-001 defers the Lifecycle and Approval Authority ADR. SPEC-OBJECT-002 (tombstone reactivation, namespace registration authority), SPEC-OBJECT-005 (contract approval), and SPEC-OBJECT-006 (admission authority) all reference authority they cannot yet resolve. Until that ADR exists, no lifecycle transition, approval, or admission authority can be implemented — only specified.
2. **Snapshot model is undefined.** SPEC-OBJECT-003 pins versions into snapshots, but snapshot identity, manifests, and retention belong to SPEC-STORE-001, which does not exist. Rendering and impact-analysis design remain blocked on it.
3. **Scalability mechanisms unspecified.** ADR-001 names 500+ Products / 100,000+ Objects / millions of edges and defers indexing, reverse indexes, and incremental validation to a Scalability and Indexing ADR. Identity grammar bounds (SPEC-OBJECT-002) anticipate this but cannot validate against it.
4. **Divergent lineage policy is permissive but shallow.** SPEC-OBJECT-003 allows contract-gated divergence without defining branching/convergence workflows. If creative-domain kinds (Scene, Dialogue) need heavy branching, a dedicated versioning-workflow spec will be required before those contracts are authored.
5. **Criterion evaluation involves judgment.** SPEC-OBJECT-006 defines evidence floors for `durable` and `reusable`, but kind contracts must sharpen them; weak contracts could admit marginal Objects. Mitigated by contract review gates, not eliminated.
6. **No machine-readable canonical source yet.** Architecture rule says "Markdown is Generated," but all documents in this repo are hand-authored Markdown bootstrap artifacts. The migration moment (promoting these documents into Objects) has no defined trigger or plan beyond ADR-001 §Migration.

## 4. Future Specifications Required

Consolidated from the Future Dependencies sections of all five specs and the locked documents:

| Specification | Purpose | Blocked by |
|---|---|---|
| SPEC-GRAPH-001 RelationshipEdge | Edge model, taxonomy, traversal semantics | MS-001 approval |
| SPEC-KERNEL-API-001 Object API | Logical Object API incl. admission, resolution, versioning ops | SPEC-OBJECT-002 approval (hard gate per SPEC-OBJECT-001) |
| SPEC-STORE-001 Object Store and Snapshot Model | Persistence, snapshot identity/manifests/retention | SPEC-OBJECT-002 approval (hard gate per SPEC-OBJECT-001) |
| SPEC-VALIDATION-001 Validation Pipeline | Validation execution model | MS-001 approval |
| SPEC-RENDER-001 RenderedArtifact and Provenance | Renderer provenance and artifact model | SPEC-OBJECT-003 approval |
| SPEC-METADATA-001 Metadata Schema | Full kind-specific metadata schema system | SPEC-OBJECT-004 approval |
| SPEC-GOVERNANCE-001 Authority, Ownership, and Policy | Authority, delegation, policy enforcement | Lifecycle and Approval Authority ADR |
| SPEC-EVENT-001 Event Model | Event structure and retention | MS-001 approval |
| Lifecycle and Approval Authority ADR | Constitutional authority design | none — highest priority ADR |
| Object Contract Schema ADR | Schema language decision | SPEC-OBJECT-005 approval |
| Object Versioning and Migration ADR | Governance-level migration policy | SPEC-OBJECT-003 approval |
| Relationship Taxonomy and Edge Metadata ADR | Edge type taxonomy | SPEC-GRAPH-001 drafting |
| Renderer Interface and Provenance ADR | Renderer governance decisions | SPEC-RENDER-001 drafting |
| Event, Runtime State, and Telemetry Boundary ADR | Non-Object boundary decisions | SPEC-EVENT-001 drafting |
| Scalability and Indexing ADR | Scale mechanisms | SPEC-STORE-001 drafting |
| Product Consumption API ADR | Product-facing consumption decisions | SPEC-KERNEL-API-001 drafting |

## 5. Recommended Architecture Gates

Gates the project SHOULD enforce before downstream tracks begin. Gate 0 is already mandated by locked SPEC-OBJECT-001; the rest follow from this milestone's dependency structure.

- **Gate 0 — API/Store freeze (mandated).** No SPEC-KERNEL-API-001 or SPEC-STORE-001 implementation work before SPEC-OBJECT-002 is approved (SPEC-OBJECT-001 §Required Follow-Up Specification).
- **Gate G (Graph).** No SPEC-GRAPH-001 drafting past outline before SPEC-OBJECT-002 and SPEC-OBJECT-003 are approved — edge endpoints and validity ranges depend on both.
- **Gate A (API).** No Object API design before SPEC-OBJECT-006 is approved — admission is the API's most consequential operation.
- **Gate S (Storage).** No store design before SPEC-OBJECT-003 is approved — immutable versions and lineage are the store's core obligations.
- **Gate V (Validation).** No validation pipeline design before SPEC-OBJECT-005 is approved — the pipeline executes what contracts declare.
- **Gate R (Renderer).** No renderer spec beyond SPEC-001's interface obligations before SPEC-OBJECT-003 and SPEC-OBJECT-004 are approved — provenance and visibility intent are inputs.
- **Gate P (Product).** No Product onboarding before Gate 0, Gate A, and the Lifecycle and Approval Authority ADR are cleared — Products must arrive after identity, admission, and authority are stable.
- **Gate L (Authority).** The Lifecycle and Approval Authority ADR SHOULD be the next document authored: three of five MS-001 specs defer to it, and every approval in the system is provisional until it exists.

## Milestone Exit Criterion

The Object Foundation is stable when the five specifications are approved through lifecycle authority. At that point Graph, API, Storage, Validation, Renderer, and Product tracks can be designed independently against a fixed Object model, as required by the milestone's success definition.
