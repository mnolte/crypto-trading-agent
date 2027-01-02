---
item: 045
type: fix
title: Universe e2e fold
status: merged
issue: 119
kickoff: —
spec_prs: []
build_prs: [120]
---

# 045 · fix · Universe e2e fold

`frontend/e2e/universe.spec.ts` expected the BTC-EUR row in the unfiltered
market table. The active group shows failing markets first, then sorts by
30-day volume, and folds after 6 rows. The simulated market follows the real
clock, so the volumes change per day: with three failing markets on top, BTC
was row 6 on 28 December and row 7, folded, on 31 December. From then on the
`e2e` check failed on `main` and on every pull request.

## 2027-01-02 · build PR #120

The test searches for BTC before it looks for the row, like the other tests in
the file, so the volume rank no longer matters. Test only: no app behaviour,
config or prompt change.
