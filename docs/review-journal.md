# Review Journal

I treated `notion-rel-failover-dock` as a project where the smallest useful behavior should still be inspectable.

The local checks classify each case as `ship`, `watch`, or `hold`. That gives the project a small review vocabulary that matches its reliability focus without claiming live deployment or external usage.

## Cases

- `baseline`: `budget pressure`, score 108, lane `watch`
- `stress`: `failure width`, score 163, lane `ship`
- `edge`: `recovery gap`, score 190, lane `ship`
- `recovery`: `runbook drift`, score 223, lane `ship`
- `stale`: `budget pressure`, score 198, lane `ship`

## Note

The useful failure mode here is a wrong decision on a named case, not a vague style disagreement.
