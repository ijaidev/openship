---
name: os-pr-watch
description: "Automatic. Load after opening a PR unless the user explicitly said not to watch. Keep watching until merged, closed, or the user says stop."
---

# PR Watch

One role per PR. The author is the only writer; the reviewer is read-only except a granted merge.

## Load

1. Read the `## OpenShip` block in `AGENTS.md`; absent → stop: `/os-setup` first.
2. Read `.openship/WATCH.md` and the PR's `Issue` / `Spec` / `Brief`.
3. Set the role:
   - You opened the PR or hold its branch → **author**.
   - The user explicitly asked you to watch as reviewer → **reviewer**.
   - Ambiguous → ask once.
4. Confirm your lock: author → the branch; reviewer → no live `os:in-review` you did not post.
5. Announce: `Watching PR #N as <role> until merged, closed, or stopped.`
6. Find your cursor by marker: `<!-- os:watch role=<role> ... -->`. Create it if absent.
7. If the user says another watcher has your role, stop and report. A cursor alone is not proof of an active watcher.

## Each cycle

1. Fetch events newer than the cursor. Ignore your own actions and processed keys.
2. Act once per event, in this order:
   - **Conflicts**: the author reports and rebases only if safe; the reviewer reports only. Never force-push a shared branch.
   - **Author, new review**: treat each finding as a claim, not truth. Check it against the spec; `fixed` with evidence, or `declined` with a reason. Never silently comply. Push, clear `os:changes`, add `os:needs-review`, post `OS-FIX`. Issue stays `os:in-progress`.
   - **Reviewer, new head**: replace `os:needs-review` with `os:in-review`, re-review the delta and open IDs, post `OS-REVIEW` and its verdict label. Stop after the verdict unless the user asked to keep watching. Never edit, push, or resolve threads.
   - **CI**: the author fixes failures caused by the diff; one rerun for a flake. The reviewer reports. Unrelated failure → report.
3. Update the cursor comment. Only the event handler changes labels; do not touch issue state.
4. Quiet PR → do nothing. Quiet is not a stop. Do not post "still watching".

## Merge gate

The `ship` grant is per task and names the merger: `author` (default) or `reviewer`. A config default of `ship` is not a merge grant. The named merger checks the gate every cycle, not only on an event.

All must hold:

- required checks green on the latest head;
- `APPROVE` on that head by a reviewer who is not the author;
- no open blocker/should;
- no human change request;
- mergeable and current;
- no gate weakening.

If green with a grant: use the repo's merge method. Never `--admin`; never merge `BEHIND` or `DIRTY`.
If green without a grant: label the PR `os:ready-human`, comment once, keep watching.
If not green: report exactly what is missing.

## Stop

Merged, closed, user says stop, 3 review rounds, 3 fix attempts on one failure, a security-sensitive or irreversible change, a gate weakening, or `os:blocked`. The reviewer stops after a verdict unless it is the named merger waiting on checks; the author watches through `os:ready-human`.

On merge: run the post-merge order in `WATCH.md` — ticket `os:done`, next frontier promoted, spec closed only when every `R#` is covered. On stop without merge: say what remains and who must act.

## Limits

- Use the harness's native watch if it has one. Otherwise poll once per turn and say: `Watching only while this session is active; re-invoke /os-pr-watch #N to continue.`
- At most one event per cycle; honor a ≥60s cooldown when the harness supports it. No `sleep` loops, no `gh --watch`, no subagents.
- GitHub GraphQL is separate from REST; fall back on rate-limit exhaustion.
- Never claim to watch after the process ends. Leave the cursor.
