---
name: os-implement
description: "Manual. Implement a ready ticket on its own branch, verify, and open a PR. Run when the user asks to implement a ticket or open a PR, for example /os-implement."
---

# Implement

Author mode. One ticket, one branch, one PR. Never merge unless the brief names you merger.

## Preflight

1. Read `.openship/CONTRACT.md`; absent → stop: `/os-setup` first.
2. Read `.openship/ARTIFACTS.md`, `.openship/DEBUG.md`, and `.openship/config.json`.
3. Resolve the ticket: `gh issue view N`.
   - Spec, not ticket → chain to `/os-tickets` (one hop; it may create the spec, two total). If the work is still fuzzy, stop and ask for `/os-grill`. Announce each hop.
   - Existing `os/<issue>-*` branch or PR for this issue → resume it only if you are the writer; otherwise stop and report. Never open a second.
   - `os:in-progress` with no branch or PR → live claim if `updatedAt` is within 30 minutes; stop and report. Older → stale; restore `os:ready`.
   - Ticket not `os:ready` → `os:blocked`, `os:wontfix`, or `os:done` → stop. Otherwise check dependencies. Open blocker → stop and name it.
4. **Claim first.** Unless the user asked to analyze only or `config.autonomy` is `advise`, replace `os:ready` with `os:in-progress` before reading the spec, touching code, or creating the branch. Use the REST pattern in `WATCH.md`. Keep it until merge. If you set the claim and the brief sets `advise`, or you stop before Work, restore `os:ready`.
5. Read spec, ticket, brief, and comments newer than `brief.at`. Quote the `R#` and `S#` you will satisfy; with no spec, quote the ticket's acceptance criteria. Ticket without a brief → small and self-contained: draft the brief and confirm once. Otherwise: spec exists → chain to `/os-tickets`; no spec → stop and ask.
6. Spec vs ticket/comment conflict → stop and ask. Never pick silently.

## Autonomy

Read the brief, then `.openship/config.json`, then `deliver`. Precedence: explicit user instruction > brief > config. A merge still needs a per-task `ship` grant.

| Level | May |
|---|---|
| `advise` | Analyze only |
| `build` | Branch + commits |
| `deliver` | Push, open PR, fix findings |
| `ship` | Merge when the gate in `WATCH.md` is green and the grant is per task |

`advise` stops before Work. `build` stops after commits: no push, no PR.

## Work

1. `git fetch`; resume any `os/<issue>-*` branch. Otherwise create and push `os/<issue>-<slug>` from the default branch. A rejected push means another writer owns the issue; stop.
2. Reproduce the bug or write the failing test first. For a feature, test the smallest behavior.
3. Implement the smallest diff that satisfies every requirement. No drive-by edits. Every changed line should trace directly to the ticket and the spec.
4. Run test, lint, and build. For behavior, drive the real surface. Classify: `verified` (observed), `best-effort` (tests only; say why), or `reverted`.
5. Commit in logical units: `<type>(<scope>): <what> (#N)`.
6. Push and open a ready PR from the template. Include `Issue`, `Spec (read at)`, `Brief`, `Decisions`, `Requirements`, `Evidence`, `Scope`, `Merge danger`.
7. Label the PR `os:needs-review`; keep the issue `os:in-progress`.
8. Load `/os-pr-watch as author` unless `config.watch = manual` or the user said not to watch.

## Stops

- 3 failed attempts on one failure → `<!-- os:blocked reason=... -->`, label `os:blocked`, report.
- Stale claim: `os:in-progress` with no branch or PR and no issue activity for 30 minutes → restore `os:ready` and restart; report it.
- Branch with no PR and no commit newer than the claim → delete it and restart; report it.
- Missing credential, ambiguous behavior, or a gate you must weaken → stop and ask.
- A review finding is a claim. If it is wrong, reply with evidence and decline; do not change code to satisfy it.
- Proof is evidence you observed yourself in this session. No completion claims without fresh verification evidence.

## Rules

- The label reserves the issue; the branch is the lock. One writer per issue; any `os/<issue>-*` branch is the same claim. Do not force-push a shared branch.
- Never weaken a test, skip, timeout, snapshot, CI step, or suppression.
- Do not fix unrelated findings; file them.
- Do not merge unless the brief names you merger; do not approve or resolve review threads.
- No subagents unless the user asks.
