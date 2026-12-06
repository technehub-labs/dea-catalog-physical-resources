# CR-PHR-CAT-03: Canonical Admission Wave (2,137 Physical Resources)

| Field | Value |
|---|---|
| CR id | CR-PHR-CAT-03 |
| Owner | Emmanuel A. Otchere |
| Author | Emmanuel A. Otchere |
| **Reviewer** | Emmanuel A. Otchere |
| Status | Proposed |
| Date | 2026-12-06 |
| Scope | dea-catalog-physical-resources (entities/, CATALOG.yaml) |
| Metamodel | dea-metamodel (`dea:PhysicalResource`, OpenDEAM v0.8.0 pin) |
| Related | CR-PHR-CAT-02 (corpus), CR-INR-CAT-05 (admission precedent mirrored), CR-MET-024 (storage layout), CR-CATALOG-STRUCT-06a (index regenerator) |

## Objective

Admit the full UNSPSC goods corpus to the canonical state, mirroring the
CR-INR-CAT-05 admission shape: every candidate record graduates to the
canonical slot with its ladder passage completed and governance approval
recorded. Counts move to `canonical: 2137, candidates: 0`.

## Admission transform (per record)

- `lifecycle_status`: `proposed` → `active`.
- `provenance.ladder_passage` completed: candidate → corroborated →
  reviewed → canonical (dated 2026-12-06, actor Emmanuel A. Otchere).
- `governance` block: functional_owner / steward Emmanuel A. Otchere,
  `approval_status: approved`, `source_and_evidence` ("Candidate corpus
  admission; evidence sources cited per record"), `review_date`.
- `metadata.status: active`; `metadata.admission` records the CR, date,
  actor and basis (evidence cited per record).
- Record + README move from `candidates/` to the subtree root — ids and
  id-derived paths untouched; the emptied `candidates/` directories are
  removed.
- Per-record README updated to the admitted lifecycle and admission CR.
- `CATALOG.yaml` regenerated (canonical 2137).

## Evidence basis

Each record's evidence is its CR-PHR-CAT-02 citation (the UNSPSC v24
class entry with segment/family context — a published-document source).
The ladder passage records the completion of the corpus admission; no
new evidence is invented.

## Acceptance criteria

1. `counts: {candidates: 0, canonical: 2137, entities: 2137}` in
   CATALOG.yaml; no `candidates/` directories remain under entities/.
2. All gates green: check_parse, check_pointer, check_record_posture,
   check_schema, check_record_documentation, check_authorship,
   check_catalog_index --strict, regenerate_catalog --check.
3. Spot check: a record at its subtree root carries the 4-stage ladder
   passage, the approved governance block and `lifecycle_status: active`.

## NOT-List

- Does NOT change ids, paths, descriptions, classification or evidence —
  ids are assignment-once and the layout is id-derived.
- Does NOT add stored relationship edges (the classification-only
  posture carries; 0..* deferral conformant).
- Does NOT widen vocabularies: `active`/`approved` are the kit enums'
  own values.
