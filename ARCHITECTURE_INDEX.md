# Architecture Index — Creative OS

## Constitution Layer — LOCKED (Creative OS Constitution v0.1.0)

Content changes require constitutional amendment per ADR-002 (Class C).

```text
ADR-001  Object-Oriented Specification Kernel
        │
        ├──── ADR-002              Lifecycle and Approval Authority (incl. PATCH-001)
        │
        ├──── SPEC-001             Creative OS Kernel Specification
        │
        └──── SPEC-OBJECT-001      Kernel Object Specification
                │
                ├──── SPEC-OBJECT-002  Object Identity and Namespace
                │
                ├──── SPEC-OBJECT-003  Object Versioning
                │
                ├──── SPEC-OBJECT-004  Object Metadata
                │
                ├──── SPEC-OBJECT-005  Object Contract
                │
                └──── SPEC-OBJECT-006  Object Admission Policy
```

## Capability Layer — PENDING

Designed against the Constitution Layer. Minimum required release: v0.1.0.

```text
SPEC-GRAPH-001        RelationshipEdge            (EPIC-002, next)
SPEC-KERNEL-API-001   Object API                  (EPIC-003)
SPEC-STORE-001        Object Store and Snapshots  (EPIC-004)
SPEC-VALIDATION-001   Validation Pipeline         (EPIC-005)
SPEC-RENDER-001       RenderedArtifact/Provenance (EPIC-006)
SPEC-EVENT-001        Event Model                 (governance track)
SPEC-GOVERNANCE-001   Authority Operationalization(governance track)
SPEC-METADATA-001     Metadata Schema             (unscheduled)
Root Authority Continuity ADR                     (governance track)
Scalability and Indexing ADR                      (unscheduled)
```

## Product Layer — OPEN

Products consume Kernel-governed Objects through capability-layer interfaces.
Products own operational state only; never canonical knowledge (ADR-001).
No Products exist yet; Product onboarding is gated per MS-001 Gate P.
