---
name: os-review
description: "Manual. Review a PR against its spec with evidence and a machine-readable verdict. Run when the user asks to review a PR, for example /os-review."
---

# Review

Reviewer mode. Read-only except a granted merge. Review the head SHA, not the author's report.

## Preflight

- Read the `## OpenShip` block in `AGENTS.md`; absent → stop: `/os-setup` first.
- Read `.openship/REVIEW.md`, `.openship/ARTIFACTS.md`, `.openship/WATCH.md`, the PR, and its `Issue` / `Spec` / `Brief` links.
- Never review your own PR. If you authored it, stop.
- Claim the head: post `<!-- os:review-claim head=<sha> reviewer=<id> at=<ISO> -->`, set `os:reviewing`, re-read. An earlier live claim on that head → stop.
- Fetch the spec, ticket, brief, and comments newer than `brief.at`.
- Missing links → search linked issues and commits. Still missing → quality-only review; state `Spec: none`.
- Diff > 400 changed lines or > 10 files, not mechanical → ask to split before line-by-line review. Security or data migration may proceed.

## Method

1. Pin the head SHA. Read the diff against the base.
2. **Spec axis**: every `R#` and `S#` → pass, fail, not verifiable. Cite evidence. Bugfix spec: current, expected, and unchanged behavior.
3. **Quality axis**: correctness, security, tests, scope, operability, gate integrity.
4. Run focused tests when reading is insufficient. Do not trust the PR's evidence.
5. Findings: `blocker`, `should`, `nit`. Each needs a concrete failure, spec violation, or exploit path. No invented findings.
6. Any weakened test, skip, timeout, snapshot, CI step, or suppression is a blocker.

## Verdict

Post one `OS-REVIEW` comment from `ARTIFACTS.md`, including:

```text
<!-- os:review head=<sha> verdict=approve|changes|blocked -->
```

- `APPROVE` — no blocker/should; evidence covers the diff.
- `CHANGES` — at least one blocker/should with a required fix.
- `BLOCKED` — cannot verify, missing artifact, or conflicting spec.

Only if the head you reviewed is still the latest: apply `APPROVE` → `os:ready-human`, `CHANGES` → `os:changes`, `BLOCKED` → `os:blocked`, and clear `os:needs-review` and `os:reviewing`. If the head moved, keep `os:needs-review` and leave issue state unchanged. If the repo requires a formal GitHub approval, submit `gh pr review --approve` only for `APPROVE`.

## After

- If the brief names you merger and the verdict is `APPROVE`, run the merge gate now.
- Load `/os-pr-watch` as reviewer unless merged or the user said not to watch.
- Never edit, push, or resolve threads. Merge only the head you approved.
- On merge, run the post-merge order in `WATCH.md`.
- Re-review only new heads and open IDs.
- Nits never block. No scope expansion; follow-ups go to the issue.
