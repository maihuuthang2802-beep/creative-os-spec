# SPEC-001: Creative OS Kernel Specification

## Status

Draft implementation specification.

## Source Authority

This specification derives from ADR-001: Object-Oriented Specification Kernel.

ADR-001 is locked. This specification MUST NOT reinterpret, weaken, or redesign ADR-001. Where this specification appears ambiguous, ADR-001 takes precedence.

## Purpose

SPEC-001 defines the implementation-grade contract for the Creative OS Kernel.

This document answers WHAT the Kernel must expose, own, reject, validate, and preserve. It does not explain WHY the architecture is object-centric. ADR-001 already establishes that decision.

## Scope

The Kernel is the stable control plane for Creative OS object semantics.

The Kernel manages:

- object semantics
- object registry
- identity
- lifecycle rules
- contract validation
- relationship semantics
- versioning rules
- renderer interfaces
- compatibility rules

The Kernel exposes logical contracts for modules and APIs. This specification does not prescribe programming language, storage backend, database technology, web framework, runtime, package layout, process model, or deployment topology.

## Kernel Responsibilities

### Inside the Kernel

The Kernel MUST own the following responsibilities.

#### Object Semantics

The Kernel MUST define what an Object is, what primitives compose it, and what criteria an entity must satisfy before it is admitted as an Object.

An Object MUST be treated as an aggregate composed from Kernel primitives:

- Identity
- Kind
- Contract
- Version
- LifecycleState
- RelationshipEdge
- ValidationResult
- RenderedArtifact
- Event

#### Object Registry

The Kernel MUST provide a registry of Object kinds. The registry MUST know which kinds are available, which contracts govern them, which lifecycle states are allowed, which relationship types they may participate in, and which renderers may consume them.

#### Identity

The Kernel MUST assign, validate, resolve, and preserve stable object identities. Identity MUST remain stable across storage, rendering, Product boundaries, snapshots, validation, and graph traversal.

#### Lifecycle Rules

The Kernel MUST define lifecycle states and valid lifecycle transitions. Lifecycle transitions MUST require authority, evidence, approval records, and immutable lock semantics.

#### Contract Validation

The Kernel MUST validate Objects, contracts, relationships, versions, lifecycle transitions, renderer requests, and compatibility claims against registered contracts.

#### Relationship Semantics

The Kernel MUST define RelationshipEdge semantics. RelationshipEdges MUST be typed, directional, versioned, metadata-bearing, and validatable.

#### Versioning Rules

The Kernel MUST define versioning rules for Kernel capabilities, Objects, contracts, renderers, and RelationshipEdges.

#### Renderer Interfaces

The Kernel MUST define renderer interfaces. Renderers consume immutable Object snapshots or explicit version selections and produce RenderedArtifacts.

#### Compatibility Rules

The Kernel MUST define compatibility rules for Kernel versions, Object versions, contract versions, renderer versions, migrations, and deprecations.

### Outside the Kernel

The Kernel MUST NOT own the following responsibilities.

#### Product Behavior

The Kernel MUST NOT define Product-specific workflows, screens, business rules, runtime policies, or output packages.

#### Renderer Implementation

The Kernel MUST NOT implement rendering engines. It defines renderer interfaces and validates renderer registration, input selection, provenance, and artifact metadata.

#### UI State

The Kernel MUST NOT own UI state, view state, session state, form state, or temporary interaction state.

#### Storage Backend Internals

The Kernel MUST NOT require a specific database, file layout, indexing engine, graph database, content-addressing system, or persistence mechanism.

#### Product-Specific Runtime Logic

The Kernel MUST NOT execute Product-private runtime logic. Products may own operational state, temporary runtime state, and product-private execution data.

#### Rendering Layout

The Kernel MUST NOT define page layout, visual design, documentation theme, SDK formatting style, website routing, or prompt prose style.

#### Cache Execution

The Kernel MUST NOT treat cache entries, transient execution runs, or temporary computation records as canonical Objects by default.

## Kernel Primitives

### Identity

Identity is the stable address of a Kernel-governed entity.

Identity MUST:

- uniquely identify one Object or first-class Kernel primitive within its namespace
- remain stable across versions unless explicitly migrated
- be resolvable by Kernel APIs
- be validatable
- be usable as the source or target of RelationshipEdges where allowed

Identity MUST NOT:

- depend on file path alone
- depend on Product ownership
- depend on rendered artifact location
- be silently reassigned

### Kind

Kind is the registered Object type or primitive category.

Kind MUST:

- be registered before Objects of that kind are admitted
- reference one or more contracts
- define allowed lifecycle states
- define allowed relationship participation
- define compatibility expectations
- declare extension points

### Contract

Contract defines schema, invariants, required fields, allowed fields, relationship permissions, validation rules, lifecycle rules, and compatibility claims.

Contract MUST:

- be registered and versioned
- be validated before use
- identify the Object kinds or primitives it governs
- declare required validation checks
- declare compatibility rules for compatible evolution

### Version

Version is the compatibility lineage and revision identity of a Kernel, Object, contract, renderer, or RelationshipEdge.

Version MUST:

- be explicit
- be comparable within its version domain
- be included in snapshots
- be included in rendered artifact provenance
- participate in compatibility validation

### LifecycleState

LifecycleState is the governed state of an Object or RelationshipEdge.

LifecycleState MUST:

- be registered for the relevant kind or edge type
- transition only through allowed transitions
- preserve transition evidence
- preserve approval records
- respect immutable lock semantics

### RelationshipEdge

RelationshipEdge is a typed, directional, versioned, metadata-bearing, validatable connection between Objects.

Each RelationshipEdge MUST include:

- `edge_id`
- `source_id`
- `target_id`
- `relationship_type`
- `contract`
- `created_by`
- `created_at`
- `valid_from`
- `valid_until`
- `version`
- `provenance`
- `status`
- `confidence`

### ValidationResult

ValidationResult is the structured result of validating an Object, contract, relationship, lifecycle transition, version, renderer request, or compatibility claim.

ValidationResult MUST include:

- validation subject
- validation type
- status
- messages
- failed rule identifiers, if any
- warnings, if any
- evaluated contract versions
- evaluated object or edge versions, if any
- timestamp or evaluation context

ValidationResult status MUST be one of:

- `valid`
- `invalid`
- `warning`
- `not_applicable`
- `not_evaluated`

### RenderedArtifact

RenderedArtifact is a generated projection from immutable Object snapshots or explicit version selections.

RenderedArtifact MUST include:

- artifact identity or reference
- renderer identity
- renderer version
- source Object identities
- source Object versions
- source contract versions
- render target
- render timestamp or render context
- provenance

RenderedArtifact MUST NOT be canonical source data.

### Event

Event is a record of a meaningful occurrence in the Kernel or Product boundary.

Events MAY record:

- registration
- validation
- lifecycle transition
- approval
- lock
- deprecation
- snapshot
- render request
- render completion
- migration

Events are NOT Objects by default. An Event becomes an Object only if it meets Object admission criteria and is governed by an Object contract.

## Object Admission Criteria

An entity becomes a Creative OS Object only if it is:

- durable
- addressable
- versionable
- reusable
- contract-bearing
- graph-relatable
- independently governable

The Kernel MUST reject Object admission when any criterion is not satisfied.

The following are NOT Objects by default:

- transient execution runs
- temporary UI state
- cache entries
- telemetry events
- Product-private execution data
- renderer intermediate buffers
- generated Markdown files
- generated websites
- generated SDK files
- generated prompts
- generated schemas
- generated agent context

These entities MAY be referenced by Events, operational state, Product-private records, or RenderedArtifacts. They MUST NOT become Kernel-governed Objects unless a registered Object kind and contract explicitly admit them.

## Kernel Modules

### Module Contract Format

Every Kernel module MUST expose:

- Inputs
- Outputs
- Responsibilities
- Failure Conditions
- Extension Points

Each module MUST return structured ValidationResults or failure records where applicable. Modules MUST NOT communicate architectural decisions through unstructured prose errors only.

## Object Registry

### Inputs

- Object kind registration requests
- Object kind update requests
- Object kind lookup requests
- Contract references
- Lifecycle state references
- Relationship permissions
- Renderer eligibility declarations
- Extension metadata

### Outputs

- registered Object kind records
- Object kind lookup results
- kind compatibility results
- kind registration ValidationResults
- rejection records for invalid kinds

### Responsibilities

The Object Registry MUST:

- register Object kinds
- validate that each kind has required contracts
- preserve kind identity and version lineage
- expose kind metadata to other Kernel modules
- reject duplicate or incompatible kind registrations
- declare which relationship types may use the kind as source or target
- declare which lifecycle states apply to the kind
- declare which renderer targets may consume the kind

### Failure Conditions

The Object Registry MUST fail when:

- kind identity is missing or invalid
- kind identity conflicts with an existing incompatible kind
- required contract references are missing
- referenced contracts are not registered
- lifecycle rules are missing or invalid
- relationship permissions reference unknown relationship types
- compatibility rules are invalid
- registration would break existing compatible Objects

### Extension Points

The Object Registry MUST support extension by:

- registering new Object kinds
- registering compatible kind versions
- registering kind-specific lifecycle profiles
- registering kind-specific relationship permissions
- registering kind-specific renderer eligibility

Extensions MUST NOT require Kernel redesign.

## Contract Registry

### Inputs

- contract registration requests
- contract version updates
- schema definitions
- invariant definitions
- relationship permission definitions
- lifecycle rule definitions
- compatibility rule definitions
- validation rule references

### Outputs

- registered contract records
- contract lookup results
- contract compatibility results
- contract validation results
- rejection records for invalid contracts

### Responsibilities

The Contract Registry MUST:

- register contracts
- version contracts
- validate contract structure
- expose contracts to the Validation Engine
- expose relationship permissions to the Relationship Engine
- expose lifecycle rules to the Lifecycle Manager
- expose compatibility rules to the Version Manager
- preserve contract provenance

### Failure Conditions

The Contract Registry MUST fail when:

- contract identity is missing or invalid
- contract version is missing or invalid
- contract schema is malformed
- contract invariants are contradictory
- contract references unknown Object kinds or relationship types
- contract compatibility rules are incomplete
- contract update is incompatible without migration or deprecation metadata

### Extension Points

The Contract Registry MUST support:

- new contract registration
- compatible contract evolution
- contract deprecation
- contract migration metadata
- contract-specific validation rules
- contract-specific relationship constraints

## Lifecycle Manager

### Inputs

- lifecycle transition requests
- Object identities and versions
- RelationshipEdge identities and versions
- current LifecycleState
- target LifecycleState
- authority record
- evidence record
- approval record
- lock request
- deprecation request

### Outputs

- lifecycle transition records
- updated lifecycle state
- approval records
- lock records
- lifecycle ValidationResults
- rejection records for invalid transitions

### Responsibilities

The Lifecycle Manager MUST:

- define allowed lifecycle transitions
- validate transition authority
- validate transition evidence
- validate approval records
- enforce immutable lock semantics
- record lifecycle Events
- prevent silent mutation of locked accepted state
- support deprecation and retirement

### Failure Conditions

The Lifecycle Manager MUST fail when:

- requested transition is not allowed
- authority is missing or insufficient
- evidence is missing where required
- approval record is missing where required
- subject version does not match the transition request
- subject is locked against the requested transition
- transition would violate compatibility rules

### Extension Points

The Lifecycle Manager MUST support:

- Object-kind-specific lifecycle profiles
- relationship-type-specific lifecycle profiles
- approval policy extensions
- evidence policy extensions
- lock policy extensions

## Validation Engine

### Inputs

- Object validation requests
- RelationshipEdge validation requests
- contract validation requests
- lifecycle validation requests
- version validation requests
- compatibility validation requests
- renderer request validation requests
- snapshots or explicit version selections

### Outputs

- ValidationResults
- validation summaries
- failed rule records
- warning records
- compatibility results

### Responsibilities

The Validation Engine MUST:

- validate Objects against contracts
- validate RelationshipEdges against edge contracts
- validate contracts against Kernel contract rules
- validate lifecycle transitions
- validate versions and version compatibility
- validate renderer requests
- validate compatibility claims
- provide deterministic validation results for the same inputs

### Failure Conditions

The Validation Engine MUST fail when:

- validation subject is missing
- required contract cannot be resolved
- required version cannot be resolved
- subject violates a required contract rule
- relationship violates source or target permissions
- lifecycle transition is not allowed
- compatibility cannot be established
- validation request is ambiguous

### Extension Points

The Validation Engine MUST support:

- new validation rule registration
- contract-specific validators
- kind-specific validators
- relationship-type-specific validators
- compatibility validators
- renderer request validators

## Relationship Engine

### Inputs

- RelationshipEdge creation requests
- RelationshipEdge update requests
- RelationshipEdge lookup requests
- graph traversal requests
- relationship resolution requests
- source Object identities
- target Object identities
- relationship types
- edge contracts
- version selections

### Outputs

- RelationshipEdge records
- relationship query results
- traversal results
- impact analysis inputs
- relationship ValidationResults
- rejection records for invalid edges

### Responsibilities

The Relationship Engine MUST:

- create and resolve RelationshipEdges
- enforce typed directional relationships
- validate edge metadata
- validate source and target identities
- validate relationship contracts
- preserve edge version lineage
- support inbound and outbound traversal
- support reverse lookup
- support edge status and confidence
- expose graph-native relationships to query and validation flows

### Failure Conditions

The Relationship Engine MUST fail when:

- `edge_id` is missing or invalid
- source Object cannot be resolved
- target Object cannot be resolved
- relationship type is unregistered
- edge contract is missing or invalid
- source kind is not allowed for relationship type
- target kind is not allowed for relationship type
- edge version is invalid
- edge validity range is contradictory
- edge status violates lifecycle rules

### Extension Points

The Relationship Engine MUST support:

- new relationship types
- relationship-type-specific contracts
- relationship-type-specific validation
- relationship-type-specific lifecycle profiles
- relationship metadata extensions
- traversal and query extensions

## Version Manager

### Inputs

- Kernel version metadata
- Object version metadata
- contract version metadata
- renderer version metadata
- RelationshipEdge version metadata
- compatibility requests
- migration metadata
- deprecation metadata

### Outputs

- version records
- version comparison results
- compatibility results
- migration requirements
- deprecation records
- version ValidationResults

### Responsibilities

The Version Manager MUST:

- define version domains
- compare versions within a version domain
- validate version identifiers
- validate version compatibility
- coordinate migration metadata
- coordinate deprecation metadata
- ensure snapshots include all relevant versions
- ensure rendered artifact provenance includes source versions

### Failure Conditions

The Version Manager MUST fail when:

- version is missing
- version format is invalid for its domain
- versions from different domains are compared directly
- compatibility cannot be established
- migration metadata is required but missing
- deprecation metadata is required but missing
- requested version is unavailable

### Extension Points

The Version Manager MUST support:

- new version domains
- compatible version policies
- migration policy extensions
- deprecation policy extensions
- renderer compatibility policies

## Renderer Interface

### Inputs

- renderer registration requests
- render requests
- immutable Object snapshots
- explicit Object version selections
- renderer target
- renderer version
- render options
- provenance requirements

### Outputs

- renderer registration records
- RenderedArtifact records
- render ValidationResults
- provenance records
- rejection records for invalid render requests

### Responsibilities

The Renderer Interface MUST:

- register renderer capabilities
- validate renderer compatibility
- validate render requests
- require immutable Object snapshots or explicit version selections
- pass canonical Object data to renderer implementations through stable interfaces
- require RenderedArtifact provenance
- prevent rendered artifacts from becoming canonical source data

### Failure Conditions

The Renderer Interface MUST fail when:

- renderer identity is missing or invalid
- renderer version is missing or invalid
- renderer target is unsupported
- requested Object kind is not renderable by the renderer
- Object snapshot or version selection is missing
- renderer compatibility cannot be established
- required provenance cannot be produced

### Extension Points

The Renderer Interface MUST support:

- new renderer registration
- new render targets
- renderer version evolution
- Product-specific renderer packages
- renderer-specific validation rules

The Kernel defines the interface only. Renderer implementation and rendering layout are outside the Kernel.

## Extension Registry

### Inputs

- extension registration requests
- extension identity
- extension type
- extension version
- declared capabilities
- required Kernel version
- required contracts
- compatibility metadata

### Outputs

- extension registration records
- extension lookup results
- extension compatibility results
- rejection records for invalid extensions

### Responsibilities

The Extension Registry MUST:

- register Kernel extensions
- classify extensions by type
- validate extension compatibility
- expose extension capabilities to Kernel modules
- prevent extensions from overriding Kernel invariants
- preserve extension version and provenance

### Failure Conditions

The Extension Registry MUST fail when:

- extension identity is missing or invalid
- extension type is unsupported
- extension version is missing or invalid
- declared capability conflicts with Kernel invariants
- required Kernel version is incompatible
- required contracts are unavailable
- extension attempts to own canonical reusable knowledge outside Kernel governance

### Extension Points

The Extension Registry MUST support extension types for:

- Product
- Renderer
- Plugin
- Object Type
- validation rule
- lifecycle policy
- compatibility policy

## Plugin Registry

### Inputs

- plugin registration requests
- plugin identity
- plugin version
- declared Object kinds
- declared contracts
- declared renderers
- declared validation rules
- declared lifecycle policies
- declared dependencies

### Outputs

- plugin registration records
- plugin capability records
- plugin compatibility results
- plugin dependency results
- rejection records for invalid plugins

### Responsibilities

The Plugin Registry MUST:

- register Plugins as Kernel-governed extension providers
- validate plugin metadata
- validate plugin compatibility
- register plugin-declared Object kinds through the Object Registry
- register plugin-declared contracts through the Contract Registry
- register plugin-declared renderers through the Renderer Interface
- register plugin-declared validation rules through the Validation Engine
- prevent plugins from bypassing Kernel validation

### Failure Conditions

The Plugin Registry MUST fail when:

- plugin identity is missing or invalid
- plugin version is missing or invalid
- plugin dependencies cannot be resolved
- declared Object kinds are invalid
- declared contracts are invalid
- declared renderers are invalid
- plugin capabilities conflict with Kernel invariants
- plugin attempts to mutate locked canonical data without lifecycle authority

### Extension Points

The Plugin Registry MUST support:

- new plugin registration
- plugin version evolution
- plugin deprecation
- plugin-provided Object kinds
- plugin-provided renderers
- plugin-provided validation rules
- plugin-provided lifecycle policies

## Kernel APIs

### API Contract Rules

Kernel APIs are logical contracts. This specification does not define function signatures, transport protocols, class names, package names, endpoint paths, or serialization formats.

Each Kernel API MUST define:

- purpose
- inputs
- outputs
- preconditions
- postconditions
- failure conditions
- authorization requirements where applicable

All APIs that mutate Kernel-governed state MUST produce an Event.

All APIs that validate state MUST produce a ValidationResult or validation summary.

All APIs that operate on canonical data MUST use Object identities, RelationshipEdge identities, snapshots, or explicit version selections. They MUST NOT use rendered artifact paths as canonical selectors.

### registerObjectKind()

Purpose: register a new Object kind or compatible kind version.

Inputs:

- kind identity
- kind version
- contract references
- lifecycle profile
- relationship permissions
- renderer eligibility
- compatibility metadata
- provenance

Outputs:

- registered kind record
- registration ValidationResult
- registration Event

Preconditions:

- referenced contracts are registered or included in the same approved registration batch
- kind identity is valid
- compatibility metadata is present

Postconditions:

- kind is discoverable
- kind can be referenced by Object admission and validation
- kind version lineage is recorded

Failure Conditions:

- duplicate incompatible kind
- missing contract
- invalid lifecycle profile
- invalid relationship permissions
- incompatible version update

### registerContract()

Purpose: register a contract or compatible contract version.

Inputs:

- contract identity
- contract version
- governed kinds or primitives
- schema definition
- invariants
- relationship rules
- lifecycle rules
- compatibility rules
- provenance

Outputs:

- registered contract record
- contract ValidationResult
- registration Event

Preconditions:

- contract identity is valid
- contract version is valid
- contract structure is well formed

Postconditions:

- contract is available to the Validation Engine
- contract version lineage is recorded

Failure Conditions:

- malformed schema
- contradictory invariants
- unknown governed kind
- incompatible contract update without migration metadata

### validateObject()

Purpose: validate an Object against its kind, contract, lifecycle, version, relationships, and compatibility rules.

Inputs:

- Object identity or candidate Object definition
- Object version or candidate version
- validation scope
- contract version selection
- relationship validation mode

Outputs:

- ValidationResult
- failed rule records
- warning records

Preconditions:

- Object kind is registered
- required contracts are resolvable

Postconditions:

- Object validity is known for the requested scope
- no canonical state changes unless validation Event recording is enabled

Failure Conditions:

- unknown Object kind
- missing required field
- invalid identity
- contract violation
- lifecycle violation
- version incompatibility
- invalid relationship participation

### resolveRelationships()

Purpose: resolve graph-native relationships for an Object or set of Objects.

Inputs:

- source Object identity or target Object identity
- relationship type filter
- direction
- version selection
- lifecycle status filter
- validity time or version
- traversal depth

Outputs:

- RelationshipEdge records
- related Object identities
- traversal metadata
- relationship ValidationResults where requested

Preconditions:

- supplied Object identities are valid
- requested relationship types are registered

Postconditions:

- relationship results are returned according to requested filters
- canonical state is unchanged

Failure Conditions:

- unknown Object identity
- unknown relationship type
- invalid direction
- invalid version selection
- ambiguous traversal request

### render()

Purpose: request a rendered artifact from immutable Object snapshots or explicit version selections.

Inputs:

- renderer identity
- renderer version
- render target
- Object snapshot references or explicit version selections
- render options
- provenance requirements

Outputs:

- RenderedArtifact record
- render ValidationResult
- provenance record
- render Event

Preconditions:

- renderer is registered
- renderer version is compatible
- selected Objects are valid for render scope
- source snapshots or explicit versions are immutable for the render request

Postconditions:

- RenderedArtifact is produced or a failure is recorded
- rendered output is marked non-canonical
- source Object versions are recorded in provenance

Failure Conditions:

- renderer unavailable
- incompatible renderer version
- unsupported render target
- missing source snapshot
- source Object validation failure
- missing provenance

### query()

Purpose: query Kernel-governed Object and relationship metadata.

Inputs:

- query scope
- Object kind filters
- identity filters
- contract filters
- lifecycle filters
- version filters
- relationship filters
- pagination or result bounds

Outputs:

- Object records or references
- RelationshipEdge records or references
- query metadata
- query ValidationResult where applicable

Preconditions:

- query scope is valid
- filters reference registered kinds, contracts, lifecycle states, or relationship types

Postconditions:

- canonical state is unchanged

Failure Conditions:

- invalid query scope
- unknown filter reference
- ambiguous query
- result bounds exceeded according to policy

### snapshot()

Purpose: produce an immutable selection of Object and RelationshipEdge versions for validation, rendering, migration, or impact analysis.

Inputs:

- snapshot scope
- Object identities or query selection
- relationship inclusion rules
- version selection rules
- lifecycle filters
- provenance requirements

Outputs:

- snapshot identity or reference
- snapshot manifest
- included Object versions
- included RelationshipEdge versions
- snapshot Event

Preconditions:

- selected Objects and edges are resolvable
- version rules are valid

Postconditions:

- snapshot selection is immutable
- snapshot provenance is recorded

Failure Conditions:

- unresolved Object identity
- unresolved edge identity
- invalid version selection
- contradictory inclusion rules
- snapshot scope too broad for configured policy

### lock()

Purpose: apply immutable lock semantics to an Object, RelationshipEdge, contract, or snapshot.

Inputs:

- subject identity
- subject type
- subject version
- lock reason
- authority record
- evidence record
- approval record where required

Outputs:

- lock record
- lifecycle ValidationResult
- lock Event

Preconditions:

- subject is resolvable
- subject version matches requested lock target
- actor or process has authority

Postconditions:

- locked subject cannot be silently mutated
- future changes require allowed lifecycle or versioning path

Failure Conditions:

- missing authority
- missing evidence
- subject already locked under incompatible semantics
- subject version mismatch
- lock would violate lifecycle rules

### approve()

Purpose: record approval for a lifecycle transition, contract registration, kind registration, migration, or deprecation.

Inputs:

- approval subject identity
- approval subject version
- approval type
- approver authority
- evidence
- approval decision
- effective time or version

Outputs:

- approval record
- approval ValidationResult
- approval Event

Preconditions:

- subject is resolvable
- approver authority is valid
- required evidence is present

Postconditions:

- approval is recorded immutably
- approved transition or registration may proceed if all other validation passes

Failure Conditions:

- invalid authority
- missing evidence
- subject version mismatch
- approval type not allowed for subject
- approval conflicts with existing lock or lifecycle state

### deprecate()

Purpose: mark an Object, Object kind, contract, renderer, plugin, or RelationshipEdge as deprecated.

Inputs:

- subject identity
- subject version
- deprecation reason
- replacement reference, if any
- migration guidance, if any
- authority record
- evidence record
- effective time or version

Outputs:

- deprecation record
- lifecycle ValidationResult
- deprecation Event

Preconditions:

- subject is resolvable
- deprecation transition is allowed
- authority and evidence are valid

Postconditions:

- subject lifecycle state reflects deprecation
- compatibility behavior is updated according to policy
- replacement or migration metadata is discoverable where supplied

Failure Conditions:

- subject not found
- transition not allowed
- missing authority
- missing evidence
- incompatible replacement reference

### registerRenderer()

Purpose: register a renderer capability with the Kernel interface.

Inputs:

- renderer identity
- renderer version
- supported render targets
- supported Object kinds
- required contract versions
- provenance capabilities
- compatibility metadata

Outputs:

- renderer registration record
- renderer ValidationResult
- registration Event

Failure Conditions:

- invalid renderer identity
- unsupported target declaration
- incompatible contract requirement
- insufficient provenance capability

### registerExtension()

Purpose: register a Product, Renderer, Plugin, Object Type, validation rule, lifecycle policy, or compatibility policy extension.

Inputs:

- extension identity
- extension type
- extension version
- declared capabilities
- required Kernel version
- required contracts
- compatibility metadata
- provenance

Outputs:

- extension registration record
- extension ValidationResult
- registration Event

Failure Conditions:

- invalid extension identity
- unsupported extension type
- incompatible Kernel version
- capability conflicts with Kernel invariants

### registerPlugin()

Purpose: register a Plugin and route its declared capabilities through the appropriate Kernel registries.

Inputs:

- plugin identity
- plugin version
- dependencies
- declared Object kinds
- declared contracts
- declared renderers
- declared validation rules
- declared lifecycle policies
- compatibility metadata

Outputs:

- plugin registration record
- registered capability records
- plugin ValidationResult
- registration Event

Failure Conditions:

- unresolved dependency
- invalid declared capability
- incompatible Kernel version
- plugin attempts to bypass Kernel governance

## Kernel Lifecycle

### Startup

During startup, the Kernel MUST:

- initialize module boundaries
- load Kernel version metadata
- load registered Object kinds
- load registered contracts
- load lifecycle rules
- load relationship types and edge contracts
- load renderer interface registrations
- load extension and plugin registrations
- validate registry consistency
- reject startup if core registries are inconsistent

Startup MUST NOT:

- execute Product behavior
- render artifacts by default
- mutate canonical Objects without explicit migration authority
- infer new Object kinds without registration

### Registration

During registration, the Kernel MUST:

- accept registration requests for kinds, contracts, renderers, extensions, plugins, validation rules, lifecycle policies, and compatibility policies
- validate each registration request
- route registration to the responsible module
- record registration Events
- reject invalid or incompatible registrations

Registration MUST be explicit. The Kernel MUST NOT admit new Object kinds, contracts, renderers, or plugins through implicit file discovery alone.

### Discovery

During discovery, the Kernel MUST:

- expose registered Object kinds
- expose registered contracts
- expose registered relationship types
- expose registered renderers
- expose registered extensions
- expose registered plugins
- expose compatibility metadata

Discovery MUST NOT treat rendered artifacts as canonical sources.

### Validation

During validation, the Kernel MUST:

- resolve the subject identity, kind, contract, and version
- select applicable validation rules
- validate Object structure
- validate relationships
- validate lifecycle state
- validate version compatibility
- validate renderer eligibility where applicable
- produce ValidationResults

Validation MUST be deterministic for the same inputs, registered contracts, and version selections.

### Rendering

During rendering, the Kernel MUST:

- require immutable Object snapshots or explicit version selections
- validate renderer compatibility
- validate source Object eligibility
- pass source data to renderer implementation through the Renderer Interface
- require RenderedArtifact provenance
- mark rendered artifacts as non-canonical

Rendering MUST NOT mutate canonical Object state.

### Shutdown

During shutdown, the Kernel MUST:

- finish or reject in-flight Kernel-governed registrations and lifecycle transitions according to policy
- preserve completed Events
- preserve completed approval, lock, migration, deprecation, and validation records
- avoid partial canonical mutations

Shutdown MUST NOT rely on rendered artifacts to restore canonical state.

## Kernel Contracts

### Object Contract

An Object contract MUST define:

- required primitive fields
- required metadata
- allowed field structure
- required lifecycle states
- allowed lifecycle transitions
- allowed relationship types
- versioning rules
- validation rules
- renderer eligibility
- compatibility rules

### RelationshipEdge Contract

A RelationshipEdge contract MUST define:

- allowed source kinds
- allowed target kinds
- relationship type
- required edge metadata
- allowed lifecycle states
- versioning rules
- validity range rules
- confidence rules
- provenance requirements
- validation rules

### Renderer Contract

A renderer contract MUST define:

- renderer identity
- renderer version
- supported render targets
- supported Object kinds
- required source snapshot rules
- required provenance fields
- compatibility rules
- failure reporting rules

### Extension Contract

An extension contract MUST define:

- extension identity
- extension type
- extension version
- declared capabilities
- required Kernel version
- required contracts
- compatibility rules
- prohibited behaviors

## Validation Model

### Object Validation

Object validation MUST verify:

- identity is valid and stable
- kind is registered
- Object admission criteria are satisfied
- required fields are present
- metadata satisfies contract rules
- contract references are resolvable
- lifecycle state is allowed
- version is valid
- relationship participation is allowed
- renderer eligibility is declared where rendering is requested

### Relationship Validation

Relationship validation MUST verify:

- `edge_id` is valid
- `source_id` resolves to an Object
- `target_id` resolves to an Object
- `relationship_type` is registered
- edge contract is resolvable
- source kind is allowed
- target kind is allowed
- edge is directional
- edge version is valid
- validity range is coherent
- status is allowed
- provenance requirements are satisfied
- confidence value satisfies contract rules

### Contract Validation

Contract validation MUST verify:

- contract identity is valid
- contract version is valid
- schema structure is valid
- invariants are not contradictory
- governed kinds or primitives are resolvable
- relationship rules reference registered types or valid pending registrations
- lifecycle rules are coherent
- compatibility rules are explicit
- migration or deprecation metadata exists when required

### Lifecycle Validation

Lifecycle validation MUST verify:

- current state is known
- target state is known
- transition is allowed
- authority is present
- evidence is present
- approval record is present where required
- lock rules are satisfied
- subject version matches the transition request
- transition preserves compatibility constraints

### Version Validation

Version validation MUST verify:

- version is present
- version belongs to the correct version domain
- version is comparable within its domain
- version lineage is known where required
- requested version exists
- snapshot version selection is coherent

### Compatibility Validation

Compatibility validation MUST verify:

- Kernel version supports requested capability
- Object version is compatible with selected contract version
- contract version is compatible with registered kind version
- renderer version is compatible with source Object and contract versions
- RelationshipEdge version is compatible with source and target Object versions
- migration metadata exists for incompatible changes
- deprecation metadata exists for deprecated subjects

## Version Model

### Kernel Version

Kernel Version identifies the capabilities, invariants, registry rules, lifecycle rules, renderer interface rules, and compatibility rules supported by the Kernel.

Kernel Version MUST be checked when registering extensions, plugins, renderers, contracts, and Object kinds.

### Object Version

Object Version identifies a revision of a Kernel-governed Object.

Object Version MUST:

- be included in snapshots
- be included in rendered artifact provenance
- be validated against the Object contract version
- participate in lifecycle transitions
- preserve compatibility lineage

### Contract Version

Contract Version identifies a revision of a contract.

Contract Version MUST:

- be registered before use
- be associated with governed kinds or primitives
- declare compatibility with prior versions where applicable
- require migration metadata for incompatible changes
- be included in validation and render provenance

### Renderer Version

Renderer Version identifies a renderer interface capability set and renderer implementation compatibility claim.

Renderer Version MUST:

- be registered before render requests use it
- declare supported targets and Object kinds
- declare compatible contract versions
- produce provenance in RenderedArtifacts
- be validated before rendering

## Extension Model

### Adding Products

Products are added as extensions or applications that consume Kernel-governed Objects.

A Product MAY own:

- operational state
- temporary runtime state
- product-private execution data

A Product MUST NOT own reusable Creative OS knowledge.

To add a Product without modifying the Kernel:

1. Register Product extension metadata.
2. Declare required Object kinds and contracts.
3. Register any new Object kinds through the Object Registry.
4. Register any new contracts through the Contract Registry.
5. Register any Product renderers through the Renderer Interface.
6. Validate compatibility with the Kernel Version.
7. Consume Objects through Kernel APIs, queries, snapshots, graph traversal, or RenderedArtifacts.

### Adding Renderers

Renderers are added through the Renderer Interface.

To add a renderer without modifying the Kernel:

1. Register renderer identity and version.
2. Declare supported render targets.
3. Declare supported Object kinds.
4. Declare required contract versions.
5. Declare provenance support.
6. Validate renderer compatibility.
7. Render only from immutable snapshots or explicit version selections.

### Adding Plugins

Plugins are added through the Plugin Registry.

To add a Plugin without modifying the Kernel:

1. Register plugin identity and version.
2. Declare dependencies.
3. Declare Object kinds, contracts, renderers, validation rules, lifecycle policies, and compatibility policies.
4. Route declared capabilities through the relevant Kernel registries.
5. Validate plugin compatibility.
6. Reject any plugin capability that violates Kernel invariants.

### Adding Object Types

Object Types are added through the Object Registry and Contract Registry.

To add an Object Type without modifying the Kernel:

1. Define Object admission criteria satisfaction.
2. Register kind identity and version.
3. Register governing contract.
4. Define lifecycle profile.
5. Define relationship permissions.
6. Define validation rules.
7. Define renderer eligibility.
8. Validate compatibility.

## Compatibility Rules

### Backward Compatibility

Backward compatibility means existing valid Objects, contracts, RelationshipEdges, snapshots, lifecycle records, approval records, and RenderedArtifact provenance remain valid under a newer compatible Kernel or contract version.

The Kernel MUST preserve backward compatibility unless an explicit incompatible migration is registered and approved.

### Forward Compatibility

Forward compatibility means older consumers can detect newer versions, reject unsupported capabilities safely, and avoid corrupting canonical data.

The Kernel MUST provide version metadata sufficient for consumers to determine whether they can safely read, validate, render, or ignore newer records.

### Migration

Migration is an explicit governed change from one version or contract shape to another.

Migration MUST include:

- source version
- target version
- affected kinds or primitives
- compatibility classification
- authority
- evidence
- approval where required
- validation requirements
- rollback or supersession metadata where applicable

Migration MUST NOT be implicit file rewriting.

### Deprecation

Deprecation marks a subject as discouraged or scheduled for retirement while preserving identity, history, and compatibility metadata.

Deprecation MUST include:

- subject identity
- subject version
- deprecation reason
- authority
- evidence
- effective time or version
- replacement reference where applicable
- migration guidance where applicable

Deprecated subjects MUST remain resolvable unless retired through an approved lifecycle transition.

## Kernel Invariants

The following rules MUST NEVER be violated:

- Markdown is not canonical.
- RenderedArtifacts are not canonical.
- Products do not own reusable Creative OS knowledge.
- Object identity is stable.
- Object kinds are registered before use.
- Contracts are registered and versioned before use.
- Objects satisfy admission criteria before becoming Objects.
- RelationshipEdges are first-class Kernel primitives.
- RelationshipEdges are typed, directional, versioned, metadata-bearing, and validatable.
- Lifecycle transitions require authority, evidence, approval records where required, and immutable lock semantics.
- Locked accepted state cannot be silently mutated.
- Renderers consume immutable Object snapshots or explicit version selections.
- Renderer implementation and rendering layout are outside the Kernel.
- UI state is outside the Kernel.
- Storage backend internals are outside the Kernel.
- Product-specific runtime logic is outside the Kernel.
- Cache execution is outside the Kernel.
- Future Products extend Object Types, contracts, renderers, plugins, or applications without changing Kernel semantics.
- Kernel compatibility rules preserve existing Objects whenever possible.

## Non Goals

The Kernel never does the following:

- implement Product behavior
- implement renderer internals
- define rendering layout
- own UI state
- own temporary runtime state
- own product-private execution data
- own cache entries as canonical Objects by default
- treat telemetry events as Objects by default
- treat Markdown as canonical
- treat generated websites as canonical
- treat generated SDKs as canonical
- treat generated prompts as canonical
- treat generated schemas as canonical
- treat generated agent context as canonical
- select a storage backend
- select a graph database
- select an indexing engine
- define deployment topology
- define business workflows
- bypass lifecycle authority
- mutate locked accepted state silently

## Engineering Examples

### Example: Registering an Object Kind

Input:

- kind identity: `ADR`
- kind version: `1`
- contract reference: `contract:adr:1`
- lifecycle profile: draft, proposed, accepted, deprecated, retired, superseded
- relationship permissions: may relate to RFC, Product, Renderer, Plugin, and other ADR Objects

Expected Kernel behavior:

- Object Registry validates kind identity and version.
- Contract Registry resolves `contract:adr:1`.
- Lifecycle Manager validates lifecycle profile.
- Relationship Engine validates relationship permissions.
- Version Manager validates kind version.
- Kernel records registration Event.
- Kind becomes discoverable.

### Example: Rejecting a Temporary Execution Run as an Object

Input:

- candidate kind: `ExecutionRun`
- durable: false
- addressable: false
- reusable: false
- contract-bearing: false

Expected Kernel behavior:

- Object admission fails.
- ValidationResult status is `invalid`.
- Failure identifies unmet admission criteria.
- Candidate may remain Product-private runtime state.
- Kernel does not assign canonical Object identity.

### Example: Creating a RelationshipEdge

Input:

- `edge_id`: `edge:adr-001:governs:contract-kernel`
- `source_id`: `adr:001`
- `target_id`: `contract:kernel:1`
- `relationship_type`: `governs`
- `contract`: `contract:relationship:governs:1`
- `created_by`: authorized actor or process
- `created_at`: creation timestamp
- `valid_from`: source Object version or timestamp
- `valid_until`: empty
- `version`: `1`
- `provenance`: approval or source reference
- `status`: `accepted`
- `confidence`: `1.0`

Expected Kernel behavior:

- Relationship Engine resolves source and target Objects.
- Relationship Engine verifies relationship type.
- Validation Engine validates edge contract.
- Lifecycle Manager validates edge status.
- Version Manager validates edge version.
- Edge becomes queryable in outbound and inbound traversal.

### Example: Rendering Markdown

Input:

- renderer identity: `renderer:markdown`
- renderer version: `1`
- render target: `markdown`
- source snapshot: immutable snapshot containing `adr:001` version `1`

Expected Kernel behavior:

- Renderer Interface validates renderer registration.
- Validation Engine validates source snapshot.
- Version Manager validates renderer compatibility.
- Renderer implementation receives snapshot through the interface.
- RenderedArtifact record includes source Object identity, Object version, contract version, renderer identity, renderer version, and provenance.
- Markdown output is marked non-canonical.

### Example: Deprecating a Contract

Input:

- subject identity: `contract:workflow:1`
- subject version: `1`
- deprecation reason: replaced by `contract:workflow:2`
- authority record
- evidence record
- effective version

Expected Kernel behavior:

- Lifecycle Manager validates deprecation transition.
- Version Manager validates replacement compatibility or migration metadata.
- Contract Registry records deprecation metadata.
- Kernel records deprecation Event.
- Deprecated contract remains resolvable until retired.

### Example: Plugin Registration

Input:

- plugin identity: `plugin:renderer-pack`
- plugin version: `1`
- declared renderer: `renderer:json-schema`
- declared supported kinds: `ADR`, `RFC`, `Product`
- required Kernel version: compatible with current Kernel Version

Expected Kernel behavior:

- Plugin Registry validates plugin identity, version, and dependencies.
- Extension Registry validates extension compatibility.
- Renderer Interface validates renderer declaration.
- Object Registry resolves supported kinds.
- Contract Registry resolves required contracts.
- Kernel rejects the plugin if any capability violates Kernel invariants.

## Glossary

### Kernel

The stable Creative OS control plane that owns object semantics, registry rules, identity, lifecycle rules, contract validation, relationship semantics, versioning rules, renderer interfaces, and compatibility rules.

### Object

A durable, addressable, versionable, reusable, contract-bearing, graph-relatable, independently governable aggregate built from Kernel primitives.

### Kernel Primitive

An irreducible concept governed by the Kernel, including Identity, Kind, Contract, Version, LifecycleState, RelationshipEdge, ValidationResult, RenderedArtifact, and Event.

### Identity

The stable address of a Kernel-governed entity.

### Kind

The registered Object type or primitive category.

### Contract

The schema, invariants, allowed fields, allowed relationships, lifecycle rules, validation rules, version rules, and compatibility rules governing an Object, primitive, renderer, extension, or relationship.

### Version

The compatibility lineage and revision identity of a Kernel, Object, contract, renderer, or RelationshipEdge.

### LifecycleState

The governed state of an Object or RelationshipEdge.

### RelationshipEdge

A typed, directional, versioned, metadata-bearing, validatable connection between Objects.

### ValidationResult

The structured result of validating an Object, primitive, relationship, lifecycle transition, version, renderer request, or compatibility claim.

### RenderedArtifact

A generated projection from immutable Object snapshots or explicit version selections. RenderedArtifacts are disposable views and never canonical sources.

### Event

A record of a meaningful occurrence in the Kernel or Product boundary. Events are not Objects by default.

### Object Registry

The Kernel module that registers and resolves Object kinds.

### Contract Registry

The Kernel module that registers, versions, validates, and resolves contracts.

### Lifecycle Manager

The Kernel module that governs lifecycle states, transitions, authority, evidence, approval records, locks, deprecations, and retirements.

### Validation Engine

The Kernel module that evaluates Objects, contracts, relationships, lifecycle transitions, versions, renderer requests, and compatibility claims.

### Relationship Engine

The Kernel module that creates, validates, resolves, traverses, and queries RelationshipEdges.

### Version Manager

The Kernel module that validates version domains, compares versions, checks compatibility, and coordinates migration and deprecation metadata.

### Renderer Interface

The Kernel module that registers renderer capabilities and governs render requests from immutable Object snapshots or explicit version selections.

### Extension Registry

The Kernel module that registers extension capabilities without modifying Kernel semantics.

### Plugin Registry

The Kernel module that registers Plugins and routes plugin-declared capabilities through the appropriate Kernel registries.

### Snapshot

An immutable selection of Object and RelationshipEdge versions used for validation, rendering, migration, or impact analysis.

### Canonical Data

Kernel-governed structured Object data and graph relationships. Rendered artifacts, Markdown files, websites, SDKs, prompts, schemas, and agent context are not canonical data.

### Product

An Application or extension that consumes Kernel-governed Objects and may own operational state, temporary runtime state, and product-private execution data, but not reusable Creative OS knowledge.
