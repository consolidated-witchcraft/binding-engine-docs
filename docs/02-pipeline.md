# Semantic Pipeline

BindingEngine processes authored markdown through a layered semantic pipeline.

Each layer has:
- a narrowly scoped responsibility
- explicit inputs and outputs
- deterministic behaviour
- preserved provenance

The pipeline is intentionally compositional.

```text
Markdown
↓
Parser
↓
Vocabulary Validation
↓
Assertions
↓
Entity and Relationship Projection
↓
Optional Relationship Cardinality Checks
↓
Dataset Construction
↓
Portable Dataset JSON (schema 1.0)
↓
Consumer Applications
```

---

## Design Goals

The semantic pipeline is designed to prioritise:

- provenance preservation
- deterministic transformation
- explicit semantics
- application neutrality
- layered responsibility separation

The pipeline intentionally avoids:
- hidden inference
- implicit canonicalisation
- silent mutation
- storage-specific assumptions
- application-specific truth models

---

## Layer 1 — Markdown

The pipeline begins with authored markdown documents.

Example:

```markdown
@person[jane-austen](Jane Austen) was an English writer.

@relationship[type: born_in, subject: jane-austen, object: steventon-hampshire](born in Steventon, Hampshire)
```

Semantic bindings are intended to coexist naturally with prose.

Documents should remain:
- readable by humans
- expressive
- author-friendly

while exposing machine-readable semantic structure.

---

## Layer 2 — Parser

The parser transforms markdown into structured AST representations.

The parser answers:

> “What syntactically exists in this document?”

The parser is responsible for:
- binding recognition
- payload parsing
- source span tracking
- AST construction
- syntax diagnostics

The parser is NOT responsible for:
- semantic meaning
- validation against vocabularies
- inference
- canonicalisation

Example conceptual output:

```text
DocumentNode
├── BindingNode
│   ├── bindingType: person
│   ├── payloadShape: shorthand
│   ├── shorthandValue: jane-austen
│   ├── label: Jane Austen
│   └── sourceSpan: [0, 33)
├── TextNode
└── BindingNode
```

The parser preserves exact source locations for provenance tracking.

---

## Layer 3 — Vocabulary Validation

The vocabulary layer validates semantic meaning against a defined vocabulary.

The vocabulary layer answers:

> “Is this binding semantically valid under this vocabulary?”

Vocabularies define:
- binding types
- payload shapes
- attribute definitions
- value types
- attribute roles
- required attributes
- semantic constraints

Example:

```json
{
  "identifier": "relationship",
  "allowedPayloadShapes": ["attribute_list"],
  "attributes": [
    {
      "identifier": "subject",
      "valueType": "identifier",
      "required": true,
      "role": "semantic"
    }
  ]
}
```

Validation produces diagnostics for:
- unknown binding types
- missing required attributes
- invalid payload shapes
- invalid value types
- malformed semantic structures

Validation is deterministic and vocabulary-specific.

---

## Layer 4 — Assertions

The assertions layer extracts provenance-aware semantic claims from validated documents.

The assertions layer answers:

> “What claims does this document make?”

Assertions preserve:
- source spans
- source identifiers
- revision identifiers
- vocabulary identifiers
- vocabulary versions
- authored semantic structure

Example conceptual assertion:

```text
Assertion
├── bindingType: relationship
├── attributes:
│   ├── type = parent_of
│   ├── subject = george-austen
│   └── object = jane-austen
├── sourceDocumentId: biography.md
├── sourceRevisionId: rev-123
├── vocabulary: worldbook@0.2.0
└── sourceSpan: [140, 262)
```

Assertions represent:
> authored semantic claims

not:
> canonical truth

Multiple conflicting assertions may coexist.

---

## Layer 5 — Projection

The projection layer transforms assertions into deterministic semantic structures.

The projection layer answers:

> “What semantic structures do these claims describe?”

Projection is intended to support:
- graph construction
- indexing
- traversal
- semantic processing
- downstream inference systems

Projection preserves:
- provenance
- semantic identity
- deterministic ordering
- originating assertions

Example conceptual projection:

```text
RelationshipProjection
├── projectionKey:
│   relationship:parent_of:george-austen:jane-austen
├── relationshipType: parent_of
├── subject: george-austen
├── object: jane-austen
└── originatingAssertion: (...)
```

Projection does NOT:
- infer hidden meaning
- resolve conflicts
- canonicalise entities
- merge competing structures

Projection remains deterministic and storage-neutral.

---

## Layer 6 — Optional conflict detection

Relationship cardinality rules detect competing objects for one subject or
competing subjects for one object. A conflict records the semantic slot and
the candidates while preserving each projection and its evidence.

## Layer 7 — Portable Dataset

Dataset builds an ordered collection of claim occurrences, groups, conflicts and
optional resolution records. Each claim embeds its originating assertion.
[Schema 1.0 and the runnable Demo](09-dataset.md) show the JSON and how to trace an
individual claim back to its source.

## Consumer application boundary

Applications such as Worldbook decide how to persist and reify claims, run
editorial review, and select or publish a canonical view. They can supply a
resolution record to Dataset while retaining every candidate. Inference remains
future work.

## Provenance Through The Pipeline

A core architectural principle of BindingEngine is:

> provenance must survive every transformation layer.

Downstream systems should always be able to answer:

> “Where did this semantic structure originate?”

This includes:
- source document identifiers
- revision identifiers
- vocabulary versions
- source spans
- originating assertions

Loss of provenance is considered a serious architectural failure.

---

## Determinism

Each layer of the pipeline is intended to be deterministic.

Given identical:
- source documents
- vocabularies
- library versions

the same semantic structures should always be produced.

This property is important for:
- reproducibility
- caching
- indexing
- synchronization
- debugging
- provenance traceability

---

## Visibility Metadata

BindingEngine distinguishes between:
- semantic meaning
- visibility metadata
- editorial metadata
- system metadata

Example:

```markdown
@event[
    type: battle,
    occurred-at: 139578122,
    revealed-at: 2026-07-18
](Battle of Thornbridge Holt)
```

In this example:
- `occurred-at` contributes to semantic chronology
- `revealed-at` controls user visibility

Visibility metadata may survive the pipeline without contributing to semantic identity or graph structure.

This enables:
- spoiler systems
- publication scheduling
- campaign reveal workflows
- access control layers

without contaminating semantic meaning.

---

## Pipeline Boundaries

Each layer should remain narrowly scoped.

Avoid:
- parser-level inference
- projection-level canonicalisation
- validation-level graph construction
- serialization-level mutation

Maintaining clear architectural boundaries is critical to preserving:
- determinism
- provenance
- maintainability
- application neutrality
