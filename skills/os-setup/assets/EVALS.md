# Evals

Measure the workflow, not the vibes. Run evals only when changing the pack; they are not part of delivery.

## Metrics

| Metric | Definition | Direction |
|---|---|---|
| Merge rate | Merged PRs / tickets attempted | Up |
| Defects | Blocker + should findings per merged PR | Down |
| Escaped defects | Post-merge bugs traced to the change | Down |
| Cycle time | Ticket start → merge | Down |
| Cost | Tokens + CI per merged PR | Down |
| Gate integrity | PRs that weakened a gate without sign-off | Zero |

## Tasks

Use 6–10 small, real tasks spanning bugfix, feature, refactor, and docs. Each task needs a known-good outcome and a verification command. Keep them in a private repo; do not tune them to the pack.

## Protocol

1. Run each task on the same base commit, with a fresh session and the same model.
2. Record: merged?, review findings, escaped defects, cycle time, cost, and every human intervention.
3. Review blind: a different model or a human sees the diff without the author's report.
4. Compare against the repo's baseline, not against another pack's marketing.
5. Change one variable per run. A pack change ships only if it does not regress merge rate or gate integrity.

## Honesty

- A metric you did not observe is not a metric.
- Small samples are anecdotes. Say so.
- Do not optimize for review volume. Optimize for merged, correct changes.
