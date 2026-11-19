---
name: os-pr-watch
description: "Automatic. Load after opening a PR or posting a review unless the user explicitly said not to watch. Keep watching until merged, closed, or the user says stop."
---

# PR Watch

One role per PR. The author is the only writer; the reviewer is read-only.

## Load

1. Read the `## OpenShip` block in `AGENTS.md`; absent → stop: `/os-setup` first.
2. Read `.openship/WATCH.md` and the PR's `Issue` / `Spec` / `Brief`.
3. Set the role:
   - You opened the PR or hold its branch → **author**.
   - You posted the `OS-REVIEW` → **reviewer**.
   - Ambiguous → ask once.
4. Announce: `Watching PR #N as <role> until merged, closed, or stopped.`
5. Find your cursor by marker: `<!-- os:watch role=<role> ... -->`. Create it if absent.
6. If another **author** watcher is active, stop and report. One author and one reviewer are fine.

## Each cycle

1. Fetch events newer than the cursor. Ignore your own actions and processed keys.
2. Act once per event, in this order:
   - **Conflicts**: report; rebase only if safe; never force-push a shared branch.
   - **Review**: answer every finding ID — `fixed` with evidence, or `declined` with a reason. Push, then post `OS-FIX`.
   - **CI**: fix failures caused by the diff. One rerun for a flake. Unrelated failure → report.
3. Update the cursor comment in place and set the state label.
4. Quiet PR → do nothing. Quiet is not a stop. Do not post "still watching".

## Merge gate

Author only, and only with a `ship` grant: brief autonomy `ship`, config autonomy `ship`, or an explicit user instruction in this session. All must hold:

- required checks green on the latest head;
- reviewer `APPROVE` on that head;
- no open blocker/should;
- no human change request;
- mergeable and current;
- no gate weakening.

Then use the repo's merge method. Never `--admin`; never merge `BEHIND` or `DIRTY`. Otherwise report exactly what is missing.

## Stop

Merged, closed, user says stop, 3 review rounds, 3 fix attempts on one failure, or a human decision needed.

On merge: label `os:done`, close the issue as completed, delete the branch if the repo does. On stop without merge: say what remains and who must act.

## Limits

- Use the harness's native watch if it has one. Otherwise poll once per turn and say: `Watching only while this session is active; re-invoke /os-pr-watch #N to continue.`
- No `sleep` loops, no `gh --watch`, no subagents.
- GitHub GraphQL is separate from REST; fall back on rate-limit exhaustion.
- Never claim to watch after the process ends. Leave the cursor.
