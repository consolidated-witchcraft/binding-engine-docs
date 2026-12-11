# Roadmap

This document describes the planned architectural direction of the BindingEngine ecosystem.

The roadmap is intentionally:
- architectural
- conceptual
- direction-focused

rather than:
- deadline-driven
- release-date-driven
- feature-checklist-oriented

BindingEngine is intended to evolve carefully with strong emphasis on:
- provenance preservation
- deterministic behaviour
- semantic clarity
- explicit architecture
- long-term maintainability

---

## Architectural Priorities

The long-term direction of BindingEngine prioritises:

- deterministic semantic processing
- provenance-aware transformation
- layered architecture
- explicit semantic modelling
- application neutrality
- graph-oriented interoperability

The ecosystem intentionally avoids:
- hidden inference
- magical behaviour
- implicit canonicalisation
- tightly coupled application logic
- storage-specific assumptions

---

## Implemented

- Markdown parsing, JSON vocabulary loading, validation and provenance-aware assertion extraction.
- Entity and relationship projection.
- Relationship-cardinality conflict detection with competing evidence.
- Recorded decisions to accept a candidate value, defer or request manual review.
- Portable Dataset schema 1.0 with claims, groups, conflicts and resolutions.

See the [package inventory](../README.md#ecosystem-packages) and
[Dataset contract](09-dataset.md).

## Stabilization

The Demo integration exercises the released libraries together. Projection
coverage diagnostics require a new tagged Projection release before downstream
installations can depend on them.

## Further semantic coverage

Future work includes event, attribute, reference and temporal projections, and
conflict checks for incompatible classifications, attribute values and event
dates. A future inference layer could derive additional claims while preserving
derivation provenance. Reification, canonical source selection, editorial
workflows and application persistence are responsibilities of consumers.

## Visibility Systems

Planned capabilities include:
- reveal workflows
- spoiler systems
- publication scheduling
- audience segmentation
- role-based visibility
- provenance-aware access filtering

Example:

```markdown
@event[
    occurred-at: reckoning:348-ashmoon-03,
    revealed-at: 2026-07-18
](Battle of Thornbridge Holt)
```

The semantic structure may exist immediately while remaining hidden from certain users.

Visibility semantics should remain separated from semantic identity.

---

## Temporal Systems

Future temporal support may include:
- multiple calendar systems
- relative chronology
- semantic timelines
- uncertain chronology
- temporal conflict detection
- chronology-aware projection

The architecture intentionally avoids assuming:
- Gregorian calendars
- real-world chronology
- universal timestamp systems

---

## Vocabulary Expansion

Planned vocabulary capabilities may include:
- richer value types
- vocabulary composition
- vocabulary inheritance
- typed references
- semantic constraints
- validation plugins
- vocabulary migration tooling

Vocabulary evolution should remain:
- explicit
- versioned
- provenance-aware

---

## Provenance Expansion

Future provenance systems may include:
- provenance graphs
- derivation lineage
- semantic ancestry tracking
- assertion signatures
- trust metadata
- transformation audit chains

Provenance preservation will remain a foundational architectural principle.

---

## Serialization Expansion

Future serialization support may include:
- JSON-LD
- graph export formats
- RDF interoperability
- semantic snapshots
- streaming serialization
- semantic diff formats

Serialization should remain:
- deterministic
- provenance-preserving
- transport-safe

---

## Tooling and Editor Support

Planned tooling may include:
- language server support
- editor diagnostics
- syntax highlighting
- semantic autocomplete
- provenance-aware editing tools
- semantic visualisation systems

Tooling should preserve:
- deterministic semantics
- source traceability
- authored structure

---

## Graph and Query Systems

Future systems may include:
- semantic traversal APIs
- graph query interfaces
- semantic indexing systems
- provenance-aware querying
- temporal graph querying
- semantic search systems

BindingEngine itself intends to remain:
- graph-oriented
- storage-neutral

rather than tightly coupled to:
- specific graph databases
- query engines
- persistence layers

---

## Ecosystem Philosophy

BindingEngine is intended to become:
- infrastructure-grade
- provenance-safe
- deterministic
- semantically explicit
- application-neutral

The ecosystem prioritises:
- correctness
- traceability
- maintainability
- semantic clarity

over:
- hidden abstraction
- magical behaviour
- convenience-driven shortcuts
- premature optimisation

---

## Stability Goals

Before `1.0.0`, the focus is:
- architectural stabilisation
- semantic clarity
- provenance guarantees
- deterministic behaviour
- package boundary refinement

The ecosystem should reach `1.0.0` only once:
- package responsibilities are stable
- semantic boundaries are clear
- provenance guarantees are reliable
- deterministic behaviour is well established

---

## Long-Term Vision

The long-term vision of BindingEngine is:

> a deterministic, provenance-aware semantic infrastructure ecosystem for authored semantic knowledge systems.

The ecosystem is intended to support:
- worldbuilding systems
- collaborative fiction
- semantic archives
- campaign management
- graph-oriented publishing
- historical modelling
- semantic knowledge systems

while remaining:
- application-neutral
- provenance-preserving
- semantically explicit
- human-author-friendly
