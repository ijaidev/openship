# Review

## Scope

Review the head SHA, not the author's report. Read, in order: spec → ticket → brief → comments newer than `brief.at` → diff → checks.

## Two axes

1. **Spec compliance** — every `R#` and `S#`: pass, fail, or not verifiable.
2. **Quality** — correctness, security, tests, scope, operability.

## Severity

- **blocker** — wrong behavior, security, data loss, broken gate, spec violation. Must fix.
- **should** — real bug or regression in the intended case. Fix before merge.
- **nit** — style, naming, preference. Never blocks; omit unless it hides a defect.

## Quality checks

- Tests fail before the fix and pass after; they assert behavior, not implementation. A snapshot or assertion-free test is not proof.
- Security: trust boundaries, authorization, injection, secrets, and data exposure.
- Operability: failure modes, retries, timeouts, logs, migrations, rollback.

## Evidence

- A finding survives only when a run proves it. A spec violation is proved by quoting the spec.
- A finding needs a concrete failure, a spec violation, or a plausible exploit path.
- Do not trust the PR body; spot-check its claimed commands.
- Run focused tests when reading is insufficient. Do not re-run the full suite by reflex.
- "Should work" is not evidence. "No findings" is valid; do not invent.

## Gate integrity

Any diff that weakens a test, skip, timeout, tolerance, snapshot, CI step, or suppression is a blocker until a human signs off.

## Verdict

- **APPROVE** — no blocker/should; evidence covers the diff; head SHA recorded.
- **CHANGES** — at least one blocker/should with a required fix.
- **BLOCKED** — cannot verify the claim, missing artifact, or conflicting spec.

## Loop

- Max 3 rounds. Stop when a round returns only nits.
- Re-review the delta and open IDs, not the whole PR.
- Author answers every ID: `fixed` or `declined` + reason.
- A declined blocker is escalated, not ignored.
- After 3 rounds without convergence: `os:blocked`, stop.

## Rules

- Never edit, push, or resolve threads. Merge only when the brief names you merger, and only the head you approved.
- No scope expansion; follow-ups go to the issue.
- Cross-provider review is optional; say when unavailable.
- Review the code, not the author.
