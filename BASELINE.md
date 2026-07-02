# Creative OS Baseline — v0.1.0

This document tells you what you can rely on, what is experimental, what may change, and what it takes to change the foundations. Read this first; then read ADR-001 and ADR-002 in full before any implementation work.

## What Is Guaranteed Stable

The Constitution Layer — the nine locked documents in RELEASE_MANIFEST.yaml — is the permanent baseline. Specifically stable, designed for a 5-10 year horizon:

- **The Object model.** Objects as aggregates of the nine Kernel primitives; the ten required conceptual fields; the seven admission criteria.
- **Identity.** Version-free canonical ids, registered namespaces, reserved namespace set, tombstone permanence, fail-closed collisions.
- **Versioning.** Immutable admitted versions, preserved lineage, explicit compatibility classification, mandatory migration metadata for incompatible change.
- **Canonicality rules.** Structured Object definitions are canonical; Markdown and all generated artifacts are rendered views; Products never own reusable knowledge; relationships are RelationshipEdges.
- **Governance.** One lifecycle vocabulary, one authority model, one approval model, impact classes, the automation envelope, the audit tuple, lock semantics. No alternative approval processes exist or ever will.
- **Kernel boundaries.** What the Kernel owns and what it never owns (SPEC-001 §Kernel Responsibilities, §Non Goals, §Kernel Invariants).

Every future document, epic, Product, Plugin, and implementation MUST be consistent with these. When in doubt, locked documents win, in this precedence: ADR-001 > SPEC-001 > SPEC-OBJECT-001 > SPEC-OBJECT-002…006 > ADR-002-governed practice.

## What Is Experimental

Nothing in the constitution is experimental — that is the point of locking it. Experimental status applies to everything not yet specified:

- All capability-layer designs (Graph, API, Store, Validation, Rendering, Events) — unwritten; any sketches, notes, or assumptions about them carry zero guarantees.
- Governance operationalization details (delegation record shapes, review windows, board composition) — constitutionally constrained by ADR-002 but not yet designed.
- The milestone documents and release records — accurate history, not normative rules.

## What May Change

- **Capability layer** (future SPECs): freely designable within constitutional constraints; drafts may be revised or rejected without ceremony until accepted.
- **Product layer**: entirely open; Products own their operational state and internal processes for product-private data.
- **Project state files** (`PROJECT_STATE.yaml`, `ENGINEERING_CONTEXT.md`, `ARCHITECTURE_INDEX.md`, `INDEX.md`, `CURRENT_STATUS.md`): living documents, updated per epic.
- **Rendered/derived artifacts**: disposable by definition; no stability guarantees ever.
- **Reserved namespace set**: extensible (never shrinkable for namespaces with admitted identities) through Kernel governance.
- **This baseline's surrounding tooling** (repo layout, file organization): may evolve — file paths are not identity (ADR-001).

## What Requires Constitutional Amendment

Any content change to a locked document. Per ADR-002, that means a Class C transition:

- Chief Architect plus at least one Domain Architect approval plus independent review
- full audit tuple (actor, timestamp, reason, evidence, previous state, new state)
- change lands as a governed amendment or a successor document that supersedes the old one — history is never rewritten
- at minimum a MINOR release of the constitution

Concretely, amendment is required to:

- add, remove, or redefine lifecycle states, Kernel primitives, authority roles, or impact classes
- change admission criteria, identity grammar rules, version immutability, or canonicality rules
- change what the Kernel owns or does not own
- change the governance model itself, including the automation envelope
- unreserve a namespace or weaken fail-closed behavior anywhere

If a future design feels blocked by the constitution, the answer is a proposed amendment through governance — never a local workaround, never a Product-level reinterpretation, never a silent divergence.
