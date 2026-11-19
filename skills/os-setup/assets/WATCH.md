# Watch

## Roles

- **author** — only writer; fixes findings, pushes, merges when the grant names it.
- **reviewer** — read-only except a granted merge; re-reviews new heads.

One watcher per role per PR. Role is set when the skill loads; never guess.

## Labels

Issues use these state labels:

`os:triage` → `os:needs-info` | `os:ready` → `os:in-progress` → `os:in-review` → `os:changes` → `os:in-review` → `os:ready-human` → `os:done`.

`os:blocked` and `os:wontfix` are terminal until a human changes them.

PRs carry two operational labels, separate from issue state: `os:needs-review` (latest head awaits review) and `os:reviewing` (a reviewer claimed it). `os:in-review` on the issue still means "PR open".

## Claims

- Author: push `os/<issue>-<slug>` before work. A rejected push means another writer owns it; stop. Set `os:in-progress` only after the push. A branch with no PR is still a claim.
- Reviewer: take a head with `os:needs-review` (or an explicit user request) and no live `os:reviewing`. Post the claim marker, re-read; an earlier claim for the same head wins. Then set `os:reviewing`, review that head, post `OS-REVIEW`. Clear both labels only if the reviewed head is still latest; if it moved, keep `os:needs-review`.
- Stale: `os:reviewing` with no claim activity for 30 minutes and no verdict on that head may be taken over. Delete a claim branch only when it has no PR and no commit newer than the claim.
- Labels are indexes; the branch ref and the `head=<sha>` markers are truth.

## Markers

```
<!-- os:review head=<sha> verdict=approve|changes|blocked -->
<!-- os:review-claim head=<sha> reviewer=<id> at=<ISO-8601> -->
<!-- os:fix head=<sha> review=<id> -->
<!-- os:watch role=author|reviewer last=<event-id|sha|iso> -->
<!-- os:blocked reason=<short> -->
```

## Dedupe

- review: `pr:<n>:review:<head>`
- fix: `pr:<n>:fix:<head>:<review-id>`
- watch: `pr:<n>:watch:<role>`
- merge: `pr:<n>:merge:<head>`

## Loop

1. Read your cursor. Fetch events newer than it.
2. Ignore your own actions and processed keys.
3. Act once per event by role: the author fixes or declines and pushes; the reviewer re-reviews new heads and posts a verdict. Never re-act on the same key in a session.
4. Update the cursor comment.
5. Quiet PR → do nothing, keep watching. Not a stop.

## Event order

1. **Conflicts** — the author reports and rebases only if safe; the reviewer reports only; never force-push a shared branch.
2. **Review threads** — the author fixes or declines each ID; the reviewer verifies the response.
3. **CI** — the author fixes only the diff's failures; flake earns one rerun; unrelated → report. The reviewer reports.

## Merge gate

The `ship` grant is per task and names the merger: `author` (default) or `reviewer`. A config default of `ship` is not a grant. The named merger checks the gate every cycle, not only on an event.

- Required checks green on the latest head.
- `APPROVE` on that head by a reviewer who is not the author.
- No open blocker/should.
- No human change request.
- Mergeable; branch current.
- No gate weakening.

Green with a grant: use the repo's merge method; never `--admin`; never merge `BEHIND` or `DIRTY`.
Green without a grant: label `os:ready-human` and stop. After a human merge, run the post-merge order.
Not green: report what is missing.

## Post-merge

The merger, in order:

1. Replace the ticket's state label with `os:done`; close it as completed.
2. Promote the frontier: open `os:ticket` children of the spec with a brief, all blockers closed, and no state label get `os:ready`.
3. Close the spec only when every `R#` (or bugfix requirement) maps to a merged PR's `Requirements` section and every child ticket is closed. Set `Status: shipped`, bump `Updated:`, close it. Otherwise leave it open and comment what is missing.
4. Delete the branch if the repo does.

Never close a spec with an open child or an uncovered `R#`.

## Stop

Merged, closed, user says stop, 3 review rounds, 3 fix attempts on one failure, a security-sensitive or irreversible change, a gate weakening, or a human decision needed.

## Limits

- Native watcher if available; else one bounded poll per turn. At most one event per cycle; honor a ≥60s cooldown when the harness supports it. No `sleep` loops.
- GitHub GraphQL is separate from REST; fall back on exhaustion.
- Never claim to watch after the process ends. Leave the cursor.
