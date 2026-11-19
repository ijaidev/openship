# Watch

## Roles

- **author** — only writer; fixes findings, pushes, merges only with a `ship` grant.
- **reviewer** — read-only; re-reviews new heads.

One watcher per role per PR. Role is set when the skill loads; never guess.

## Labels

Issues and PRs share state labels:

`os:triage` → `os:needs-info` | `os:ready` → `os:in-progress` → `os:in-review` → `os:changes` → `os:in-review` → `os:ready-human` → `os:done`.

`os:blocked` and `os:wontfix` are terminal until a human changes them.

## Markers

```
<!-- os:review head=<sha> verdict=approve|changes|blocked -->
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
3. Act once per event; never re-act on the same key in a session.
4. Update the cursor comment.
5. Quiet PR → do nothing, keep watching. Not a stop.

## Event order

1. **Conflicts** — report; rebase only if safe; never force-push a shared branch.
2. **Review threads** — fix or decline each ID.
3. **CI** — fix only the diff's failures; flake earns one rerun; unrelated → report.

## Merge gate

- Required checks green on the latest head.
- Reviewer `APPROVE` on the latest head.
- No open blocker/should.
- No human change request.
- Mergeable; branch current.
- No gate weakening.
- Repo merge method; never `--admin`; never merge `BEHIND` or `DIRTY`.

## Stop

Merged, closed, user says stop, 3 review rounds, 3 fix attempts on one failure, or a human decision needed.

## Limits

- Native watcher if available; else one bounded poll per turn. No `sleep` loops.
- GitHub GraphQL is separate from REST; fall back on exhaustion.
- Never claim to watch after the process ends. Leave the cursor.
