# Change Requests: dea-catalog-physical-resources

This index tracks every change request that lands on this repository.

| CR | Title | Status | Notes |
|----|-------|--------|-------|
| [CR-PHR-CAT-01](CR-PHR-CAT-01-catalogue-foundation.md) | Catalogue foundation (kit bring-up) | Landed (this PR) | Standard kit: pointer, dependencies, schema projection, gates 1-6, workflows, FOUNDATIONS, record standard. No records admitted. |
| CR-PHR-CAT-02 | Initial population | Planned | Evidence-gated seed population per FOUNDATIONS §7. |

## Numbering

Series tag `CR-PHR-CAT-NN`, sequential. Cross-repo CRs that touch this
repository are recorded here with their home-repo identifier.
| [CR-PHR-CAT-02](CR-PHR-CAT-02-unspsc-corpus.md) | UNSPSC Goods Corpus (2,137 candidates) | **Landed (this PR)** | UNSPSC v24 goods segments 10-56 as candidate-state records (candidates/ subtrees); per-record published-document evidence, cross-industry + segment-industry pair, sub-classification denoted; shard-aware toolchain re-vendored; canonical admission = CR-PHR-CAT-03. |
| [CR-PHR-CAT-03](CR-PHR-CAT-03-canonical-admission.md) | Canonical Admission Wave (2,137 Physical Resources) | **Landed (this PR)** | INR-shape admission: ladder passage completed per record, governance approved, records moved candidates/→root (ids/paths untouched), counts canonical 2137 / candidates 0; all gates green. |
