# CR-PHR-CAT-02: UNSPSC Goods Corpus (2,137 Candidates)

| Field | Value |
|---|---|
| CR id | CR-PHR-CAT-02 |
| Owner | Emmanuel A. Otchere |
| Author | Emmanuel A. Otchere |
| **Reviewer** | Emmanuel A. Otchere |
| Status | Proposed |
| Date | 2026-12-06 |
| Scope | dea-catalog-physical-resources (entities/, CATALOG.yaml, scripts/) |
| Metamodel | dea-metamodel (`dea:PhysicalResource`, OpenDEAM v0.8.0 pin) |
| Related | CR-PHR-CAT-01 (foundation), CR-PHR-CAT-03 (canonical admission, companion), CR-MET-024 (storage layout), CR-CATALOG-STRUCT-06a (index regenerator) |

## Objective

Stand up the evidence-backed candidate corpus for the physical-resources
catalog: 2,137 candidate records — one per goods class of the UNSPSC v24
code tree (segments 10–56), each grounded in a published-document citation
and carrying the owner's classification rule: cross-industry basis first,
industry extension with the sub-classification denoted.

## Corpus

| Property | Value |
|---|---|
| Source | UNSPSC v24 code tree (57 segments / 465 families / 5,313 classes), United Nations Standard Products and Services Code (https://unspsc.org); retrieved from the public Oklahoma State UNSPSC codes dataset |
| Selection | Goods segments 10–56 (tangible physical resources); services segments 70–95 and the food/drug stock segments 50–51 excluded |
| Size | 2,137 classes — honest-to-source |
| Records | `entities/v1-alpha/<shard>/<id>/candidates/<id>.yaml` + per-record README (candidate state by subtree placement; the kit lifecycle enum has no candidate value) |
| Ids | `dea:physical-resource-<class-slug>-c<8-digit-code>` — id-derived paths (layout §5); shard = slug first letter, max shard 253 entries (< 800 CST-017 trigger) |
| Classification | `metadata.industries: [cross-industry, <segment industry>]`; `metadata.sub_classification` denoted per record (UNSPSC segment/family); `metadata.unspsc` carries the full hierarchy; `external_references` carries the code |
| Evidence | published-document per record: the class entry in the UNSPSC v24 tree with segment/family context + rationale |

## Tooling

- `tools/gen_phr_corpus.py` (workspace driver) — deterministic emitter; rerun
  is byte-stable.
- Shard-aware `check_catalog_index.py` + `regenerate_catalog.py` re-vendored
  from dea-catalog-intangible-resources (the population programme's
  shard-aware toolchain re-vendor; PHR's vendored copies predated the shard
  layout and skipped letter shards).

## Acceptance criteria

1. `check_parse`, `check_pointer`, `check_record_posture`, `check_schema`,
   `check_record_documentation`, `check_authorship` all green.
2. `regenerate_catalog.py --check` green (CATALOG.yaml fresh;
   `counts: {candidates: 2137, canonical: 0, entities: 2137}`).
3. `check_catalog_index.py --strict` green (no orphans; candidate state
   indexed).
4. Spot check: a record carries the UNSPSC hierarchy, industries pair and
   sub-classification; its README carries the five required sections and
   the relationship-deferral line.

## NOT-List

- Does NOT admit anything to canonical: records stay candidate-state;
  admission is CR-PHR-CAT-03.
- Does NOT include services segments, food/drug stock classes, or any
  invented class — the corpus is exactly the published goods tree.
- Does NOT add stored relationship edges (deferral stated per README;
  0..* deferral conformant).
- Does NOT alter schemas, pointers, or the authorship registry.
