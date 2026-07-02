# Release Notes — Creative OS Constitution v0.1.0

Release date: 2026-07-02
Release name: Creative OS Constitution
Epic completed: EPIC-001 Creative OS Kernel

## Purpose

This is the first official engineering release of the Creative OS Engineering Specification. It establishes the permanent architectural baseline — the constitution — that every future epic, capability, specification, Product, Plugin, and implementation depends on.

A new engineer or AI agent should be able to clone this repository, read this release, and continue development with no prior conversation. Start with BASELINE.md, then read ADR-001 and ADR-002 in full. That is mandatory before any implementation work.

## Architecture Summary

Creative OS is object-centric. The system's canonical knowledge is a set of structured Objects governed by a small, stable Kernel:

```text
Creative OS Kernel
  -> Object Store        (persists canonical Objects; future epic)
  -> Object Graph Engine (relationships as first-class edges; future epic)
  -> Renderers           (generate disposable views; future epic)
  -> Applications        (Products consume, never own)
```

Markdown, websites, SDKs, prompts, schemas, and agent context are rendered artifacts — disposable projections, never sources of truth. Relationships are typed, directional, versioned RelationshipEdges, never links or file paths. Products own operational state only; reusable knowledge is always Kernel-governed.

## Kernel Constitution

Three documents define the Kernel:

- **ADR-001 — Object-Oriented Specification Kernel.** The founding decision: Objects as the single architectural aggregate, built from nine Kernel primitives (Identity, Kind, Contract, Version, LifecycleState, RelationshipEdge, ValidationResult, RenderedArtifact, Event). Admission criteria, Kernel responsibilities and non-responsibilities, invariants, scale constraints.
- **SPEC-001 — Creative OS Kernel Specification.** The implementation-grade contract: Kernel modules (Object Registry, Contract Registry, Lifecycle Manager, Validation Engine, Relationship Engine, Version Manager, Renderer Interface, Extension Registry, Plugin Registry), logical APIs, validation model, version model, compatibility rules, Kernel invariants.
- **SPEC-OBJECT-001 — Kernel Object Specification.** The Object aggregate: ten required conceptual fields (`id`, `kind`, `metadata`, `contract_ref`, `lifecycle_ref`, `version_ref`, `relationship_refs`, `validation_refs`, `rendered_artifact_refs`, `event_refs`), field semantics, admission criteria, invariants.

## Governance

**ADR-002 — Lifecycle and Approval Authority** establishes exactly one governance model:

- Lifecycle: `draft → proposed → accepted → superseded/deprecated → retired`, plus `rejected`. Lock is an orthogonal immutable property, not a state.
- Authority roles: Chief Architect, Domain Architect, Product Owner, Reviewer, Human Contributor, Automation Agent, Runtime Agent, Plugin, External System — plus the Kernel as System Actor (execution authority only: validates, auto-rejects on failed validation, records evidence; never approves or modifies).
- Four impact classes (Constitutional, Shared, Product-scoped, Operational) drive approval requirements; impact class reclassification is itself a governed transition.
- Automation operates only under expiring human delegation with separation of duties. AI may draft, recommend, and approve Class O only; never Class C/S/P, never its own work.
- Every transition records actor, timestamp, reason, evidence, previous state, new state.
- Root Authority Continuity is a constitutional requirement; its mechanism is deferred to a future ADR.

No Product may invent its own approval process. No agent may invent its own authority.

## Object Foundation

MS-001 delivered five specifications completing the Object model:

| Spec | Guarantees |
|---|---|
| SPEC-OBJECT-002 Identity and Namespace | Version-free 3-segment canonical ids; registered namespace domains; 8 reserved namespaces; deterministic 5-step alias resolution; permanent tombstones; fail-closed collisions |
| SPEC-OBJECT-003 Versioning | Immutable admitted versions; lineage (parent/supersedes/replaced_by); explicit compatibility classification; contract-version binding; snapshot/provenance pinning |
| SPEC-OBJECT-004 Metadata | Value contracts for 10 required + 8 governance fields; metadata never overrides lifecycle; tags never replace edges |
| SPEC-OBJECT-005 Contract | Required contract declarations; immutable registered contract versions; unresolvable `contract_ref` ⇒ invalid; extension by registration, never mutation |
| SPEC-OBJECT-006 Admission | Atomic explicit admission; 6 ordered gates; 7 evaluated criteria; fail-closed structured rejection; governed promotion path for non-Objects |

Milestone closure record: `milestones/MS-001-Object-Foundation-Summary.md`.

## Engineering Scope

This release is specification only. It defines WHAT, never HOW:

- engineering contracts, invariants, and governance rules
- logical module and API contracts (purpose, inputs, outputs, failure conditions)
- no code, no serialization formats, no schema language, no storage design, no transport, no deployment

Implementation belongs to future engineering epics, which MUST implement against these contracts.

## Not Included

- RelationshipEdge specification (SPEC-GRAPH-001)
- Object API (SPEC-KERNEL-API-001)
- Object Store and snapshots (SPEC-STORE-001)
- Validation pipeline (SPEC-VALIDATION-001)
- Rendering and provenance (SPEC-RENDER-001)
- Event model (SPEC-EVENT-001)
- Governance operationalization (SPEC-GOVERNANCE-001)
- Root Authority Continuity mechanism (future ADR)
- Scalability and indexing design (future ADR)
- Any implementation, authentication, UI, or Product logic

## Future Roadmap

1. **EPIC-002 Knowledge Graph** — next capability. SPEC-GRAPH-001 plus relationship taxonomy. Unblocked by this release (Gate G cleared at constitution lock).
2. **EPIC-003 Kernel API** — gated on v0.1.0 (SPEC-OBJECT-002 approval was the hard gate; satisfied by this release).
3. **EPIC-004 Object Store** — same gate; enables promotion of these bootstrap documents into governed Objects.
4. **EPIC-005 Validation Pipeline**, **EPIC-006 Rendering** — follow API/Store.
5. **Governance track** in parallel: SPEC-GOVERNANCE-001, Root Authority Continuity ADR, SPEC-EVENT-001.

All future epics MUST declare `minimum_required_release: v0.1.0` and MUST NOT contradict the locked constitution. Amendments to locked documents follow ADR-002 Class C rules only.
