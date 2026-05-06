# Notion Rel Failover Dock Walkthrough

I use this file as a small checklist before changing the Solidity implementation.

| Case | Focus | Score | Lane |
| --- | --- | ---: | --- |
| baseline | budget pressure | 108 | watch |
| stress | failure width | 163 | ship |
| edge | recovery gap | 190 | ship |
| recovery | runbook drift | 223 | ship |
| stale | budget pressure | 198 | ship |

Start with `recovery` and `baseline`. They create the widest contrast in this repository's fixture set, which makes them better review anchors than the middle cases.

`recovery` is the optimistic case; use it to make sure the scoring path still rewards strong signal.
