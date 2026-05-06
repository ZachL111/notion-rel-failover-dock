# notion-rel-failover-dock

`notion-rel-failover-dock` keeps a focused Solidity implementation around reliability. The project goal is to develop a Solidity command-oriented project for failover scenarios with layout fixtures, stable geometry snapshots, and bounded memory input sets.

## Why This Exists

The project exists to keep a narrow engineering decision visible and testable. For this repo, that decision is how budget pressure and recovery gap should influence a review result.

## Notion Rel Failover Dock Review Notes

`recovery` and `baseline` are the cases worth reading first. They show the optimistic and cautious ends of the fixture.

## Capabilities

- `fixtures/domain_review.csv` adds cases for budget pressure and failure width.
- `metadata/domain-review.json` records the same cases in structured form.
- `config/review-profile.json` captures the read order and the two review questions.
- `examples/notion-rel-failover-walkthrough.md` walks through the case spread.
- The Solidity code includes a review path for `runbook drift` and `budget pressure`.
- `docs/field-notes.md` explains the strongest and weakest cases.

## Implementation Shape

The fixture data drives the tests. The code stays thin, while `metadata/domain-review.json` and `config/review-profile.json` explain what each case is meant to protect.

The Solidity checks add a pure review lens and Foundry coverage.

## Local Usage

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/verify.ps1
```

## Verification

The verifier is intentionally local. It should fail if the fixture score math, lane assignment, or language-specific test drifts.

## Roadmap

The repository is intentionally scoped to local checks. I would expand it by adding adversarial fixtures before adding features.
