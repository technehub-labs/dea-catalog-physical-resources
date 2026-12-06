# Contributing to dea-catalog-physical-resources

## Change control

Every change lands through a change request (CR) in `change-requests/`
carried by a pull request against `main`. CR format follows the house
pattern (metadata table, numbered sections, out-of-scope list, verifiable
acceptance criteria); every CR registers a row in `change-requests/README.md`.

## Workflow

1. Branch: `feat/CR-PHR-CAT-NN-short-title`.
2. Implement; regenerate the index when entity content changes.
3. Run the gates locally (README §Local validation). All must print `Findings: 0`.
4. Open a pull request; CI runs the same gates plus the allocation
   validator and the authorship gate.
5. Verify checks are green before merge.

## Authorship

Any contributor - human or AI agent/tool - may be recorded in any
authorship-bearing field of this repository. There is no allowlist and
no denylist of contributor identities; attribution is required
(`AUT-001`).

Emmanuel A. Otchere is the maintainer and reviewer of all
contributions: no contribution is published without his recorded
review (`AUT-002`); the `**Reviewer**` field on CR documents records it.

This rule is enforced by gate [32] (`scripts/check_authorship.py`,
blocking). It is data-driven from
`reconciliation/authorship-fields.yaml`. The full rule statement lives
in `docs/governance/cardinal-rules.md`.

If your contribution introduces a new authorship-bearing field, extend
the registry in the same PR; the gate will block the change otherwise.
## Pointer and index discipline

`metamodel-pointer.yaml` allocation changes go through the root model.
`CATALOG.yaml` is machine-generated; regenerate, never hand-edit.
