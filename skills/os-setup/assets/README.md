# OpenShip

Independent agent workflows that share artifacts and labels. No runner, queue, or scheduler. You own the trigger.

## Loop

```
grill → spec → tickets → implement → review → watch → merge
```

Each skill stands alone. Invoking a downstream skill builds a missing prerequisite on demand, at most two hops, and never skips the producer's checkpoint.

## Artifacts

| Artifact | Home | Role |
|---|---|---|
| Intent | `docs/intent/<slug>.md` | Optional; decisions before a spec |
| Spec | Issue `os:spec` | **Sole source of behavior** |
| Ticket | Issue `os:ticket` | Scope + acceptance; one context window |
| Brief | Issue comment `## Agent Brief` | Handoff memo; points at the spec |
| PR | Branch `os/<issue>-<slug>` | Smallest reviewable change + evidence |
| Review | PR comment `OS-REVIEW` | Head SHA + verdict + findings |
| Fix | PR comment `OS-FIX` | Finding IDs + evidence |

One behavior source. A comment that changes behavior edits the spec first. A one-line fix may have no spec; the ticket is then the only artifact. Review is a claim, not authority: the author answers `fixed` or `declined` + evidence.

## State

Issue: `os:triage` → `os:needs-info` | `os:ready` → `os:in-progress` → `os:done`
PR: `os:needs-review` → `os:in-review` → `os:changes` → `os:needs-review` → `os:in-review` → `os:ready-human`

`os:blocked` and `os:wontfix` stop the flow until a human acts. The issue stays `os:in-progress` from claim to merge; review state is on the PR. The branch locks authorship; PR `os:in-review` locks review.

## Autonomy

| Level | Author may |
|---|---|
| `advise` | Analyze only |
| `build` | Branch + commits |
| `deliver` | Push, open PR, fix findings |
| `ship` | Merge when the gate is green; the brief names the merger |

Default `deliver`. Merge is a per-task grant, not a default. The merger runs the post-merge order: ticket done, frontier promoted, spec closed only when every `R#` is covered.

The reviewer posts a verdict and stops. The author watches through `os:ready-human` until merged or closed.

## Files

- `AGENTS.md` — the contract, written between `<!-- os:begin -->` and `<!-- os:end -->`.
- `.openship/ARTIFACTS.md` — spec, bugfix, brief, ticket, PR, review, fix templates.
- `.openship/REVIEW.md` — review axes, severity, verdict, loop limits.
- `.openship/WATCH.md` — roles, markers, dedupe, event order, merge gate.
- `.openship/DEBUG.md` — tight debugging loop.
- `.openship/EVALS.md` — metrics and eval protocol.
- `.openship/config.json` — labels, autonomy, commands, spec home.

## Skills

| Skill | Manual | Purpose |
|---|---|---|
| `/os-setup` | yes | Install or refresh this repo |
| `/os-grill` | yes | Interrogate a fuzzy idea |
| `/os-spec` | yes | Write the behavior spec |
| `/os-tickets` | yes | Slice into tracer tickets + briefs |
| `/os-triage` | yes | Classify and route an issue |
| `/os-implement` | yes | Build a ticket, verify, open a PR |
| `/os-review` | yes | Review a PR against its spec |
| `/os-pr-watch` | auto | Watch a PR as author; reviewer only on request |

## Update

```bash
npx skills update
/os-setup
```

`/os-setup` is idempotent. It never overwrites a modified reference without a diff. Re-run it after every update; the `VERSION` stamp makes a stale install visible.
