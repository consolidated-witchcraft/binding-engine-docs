# Conflicts and Portable Dataset

BindingEngine treats Markdown bindings as authored claims. Dataset v0.1.0
exports those claims with their evidence and any supplied disagreements or
resolution records.

## Run the Demo

Use PHP 8.4 with current patch updates or PHP 8.5, plus Composer. Run these
commands from the Demo checkout containing the Dataset integration.

```sh
composer install
php bin/console binding:project examples/conflicting-document.md examples/vocabulary.json examples/conflict-rules.json > dataset.json
```

The bundled files contain a vocabulary, two competing birthplace claims and
the rule that relates them. The command uses released Dataset v0.1.0, Conflicts
v0.2.0 and Projection v0.1.1. It writes JSON to stdout and progress to stderr.
Run without the rule file to skip conflict detection. Use `--legacy` for the
earlier interactive projection walkthrough.

With jq installed, trace each candidate value to its original binding and span.

```sh
jq '. as $dataset | .conflicts[].candidates[] as $candidate
    | $dataset.claims[] | select(.id == $candidate.claimId)
    | {value, evidence: (.projection.originatingAssertion | {raw, sourceContext, sourceSpan})}' dataset.json
```

The result includes `steventon-hampshire` and `bath`, both from
`conflicting-document.md`.

## Cardinality rules

The Conflicts package supports the `relationship_cardinality` rule type.
Configure a relationship type such as `born_in`, a severity and one direction.

| Direction | Conflict condition |
|---|---|
| `unique_object_per_subject` | A subject has multiple distinct objects for the relationship type |
| `unique_subject_per_object` | An object has multiple distinct subjects for the relationship type |

Repeated evidence for one value remains available and does not itself create a
conflict. If a rule detects disagreement, every contributing occurrence can be
traced through the candidates.

## Dataset schema 1.0

| JSON field | Contents |
|---|---|
| `schemaVersion` | The string `"1.0"` |
| `claims` | Records with `id`, `key`, `value` and the serialized `projection` |
| `claimGroups` | Records with a group `key` and `claimIds` |
| `conflicts` | Records with `id`, `type`, `severity`, `subjectKey`, `field`, `groupKey` and `candidates` containing `claimId` and `value` |
| `resolutions` | Records with `conflictId`, `decision`, nullable `selectedCandidateValue` and nullable `note` |

A projection key is the upstream projection identifier. The Dataset claim
`key` encodes an entity type and identifier or a relationship type, subject and
object. A claim `id` is the SHA-256 digest of its key, value and canonical
projection evidence. Identical semantics can therefore appear as different
occurrences when source, revision, location or authored evidence differs.

Every claim embeds its originating assertion, including the raw binding,
label, shorthand or attributes, half-open byte offsets and source, document,
revision and vocabulary context. Exact duplicate evidence yields a duplicate
occurrence ID and fails construction. Dataset accepts entity and relationship
projections.

Supplied conflicts group candidates by semantic slot, identified by the
conflict's subject key and field. One claim can belong to overlapping slots.
Occurrences outside those slots group by semantic claim key. Without conflict
input, different relationship objects remain in separate groups. The conflict
ID is a digest of the conflict type, severity, slot and sorted candidates.
Equivalent inputs produce the same serialization regardless of projection or
conflict order. Authored order within evidence lists is preserved.

## Recorded resolutions

Applications can supply a Conflicts `ConflictResolutionSet` as the third
argument to `DatasetBuilder::build($projections, $conflicts, $resolutions)`.
The builder validates that each resolution references a supplied conflict and
that any selected value appears among its candidates. The supported decisions
are `accepted_candidate`, `deferred` and `manual_review_required`.
All candidates and their evidence remain in the dataset after a decision.

Calling `DatasetArraySerializer::serialize($dataset)` returns the portable
array. Calling `toJson($dataset)` returns compact JSON. Consumers such as
Worldbook own canonical views, entity reification, persistence and editorial
workflow.
