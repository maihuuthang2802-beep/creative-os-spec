# Creative OS Engineering Context

## Baseline

Creative OS Constitution v0.1.0 is now the baseline.

The bootstrap phase is over. This repository is an engineering platform governed by a locked constitution, not a working scratchpad. All future development — every epic, specification, Product, Plugin, and implementation — depends on Creative OS Constitution v0.1.0 and MUST declare it as its minimum required release.

## Mandatory Reading

Future engineers and AI agents MUST read, in order, before any implementation work:

1. BASELINE.md — what is stable, what may change, what requires amendment
2. ADR-001 — Object-Oriented Specification Kernel
3. ADR-002 — Lifecycle and Approval Authority

Then, as relevant to the task: SPEC-001 and SPEC-OBJECT-001 … 006 (all locked), RELEASE_NOTES_v0.1.0.md, and RELEASE_MANIFEST.yaml.

## Current Epic

EPIC-002 — Knowledge Graph

## Current Task

SPEC-GRAPH-001 RelationshipEdge

## Architecture Rules

- Specification First
- Object-Centric
- Machine-readable Canonical Source
- Markdown is Generated
- Products never own canonical knowledge.
- Kernel Objects are the only reusable canonical entities.
- Exactly one governance model exists (ADR-002). No local approval processes. No self-granted authority.
- Locked documents change only by constitutional amendment (Class C, per ADR-002).

## Workflow

ADR
↓

SPEC
↓

ENG
↓

TEST

Do not redesign architecture.

Follow locked documents only.
