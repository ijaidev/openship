# T3 SCHEDULE SETUP PROMPT

External recipe. Not installed by `os-setup`, not part of the OpenShip pack, and ships no runtime. It only launches skills; the skills own readiness, claims, and merge.

Paste everything below the line into a T3 thread.

---

You are setting up optional T3 schedules that dispatch OpenShip skills in the **current project**.

Assume OpenShip is already installed here: `AGENTS.md` has the `## OpenShip` pointer and `.openship/CONTRACT.md` exists. If not, stop and tell the user to run `/os-setup` first. Do not install OpenShip yourself.

Do not ask which project. Use this thread's project. Before creating anything, tell the user:

`Setting up schedules for this project: <title> (<workspaceRoot>).`

If you cannot determine the current project or the path is not the OpenShip repo, ask the user to confirm with the `question` tool. Do not call `t3_project_list` to offer a menu.

1. **Roles.** Ask the user with the `question` tool:
   - `Both (Recommended)` — author and reviewer schedules
   - `Author only`
   - `Reviewer only`

2. **Verify.** Confirm `.openship/CONTRACT.md` exists in the current project. If it does not, stop: this repo is not set up for OpenShip.

3. **Existing tasks.** Call `list_scheduled_tasks` with no `projectId` (current project). If a task titled `OpenShip author dispatch` or `OpenShip reviewer dispatch` exists, update it with `schedule_task` and its `scheduledTaskId`; do not create a duplicate.

4. **Create.** Use `schedule_task` with:
   - Omit `projectId`; it inherits this thread's project.
   - `schedule`: `{ "type": "interval", "everyMs": 900000 }` (15 minutes)
   - `bindToCurrentThread`: `false` (new thread per run)
   - `enabled`: `true`
   - `title` and `prompt` exactly as below for each selected role.

   Do not set `freshSession`.

5. **Report.** Print the current project, the task titles, the roles, the 15-minute interval, and the next run time. Tell the user they can test the first run with `run_scheduled_task_now`.

## Author schedule

Title: `OpenShip author dispatch`

```text
You are the OpenShip author dispatcher, not the author.
Do not implement, edit, or merge.

1. Find open issues labeled os:ready and os:ticket.
2. If none, reply "No ready ticket." and stop.
3. For each issue, call t3_thread_launch with:
   title:   "Implement #<n>: <short title>"
   message: "/os-implement #<n>"
   Omit projectId and runtimeMode to inherit this project and mode.
4. Do not verify readiness yourself: /os-implement checks the brief, blockers,
   claim, branch, and PR, and stops if the ticket is not ready.
5. Do not wait, watch, or implement. Reply with the thread links and exit.
```

## Reviewer schedule

Title: `OpenShip reviewer dispatch`

```text
You are the OpenShip reviewer dispatcher, not the reviewer.
Do not review, edit, push, or merge.

1. Find open PRs labeled os:needs-review and not os:in-review.
2. If none, reply "No review needed." and stop.
3. For each PR, call t3_thread_launch with:
   title:   "Review PR #<n>"
   message: "/os-review #<n>"
   Omit projectId and runtimeMode to inherit.
4. Do not verify readiness yourself: /os-review claims the head and stops if
   another live claim exists.
5. Do not wait or review. Reply with the thread links and exit.
```

## Notes for the setup agent

- The author child watches its PR, so the fix loop for `os:changes` is covered. Do not create a fix schedule.
- The reviewer child stops after its verdict. The reviewer schedule is what picks up the next head.
- If a reviewer child refuses because the GitHub identity matches the PR author, report it as an identity limitation. Do not work around it by editing the skill.
- These schedules are external dispatchers. They must exit after launching threads, not run `/os-implement` or `/os-review` in the schedule thread. They ship no runtime and are not part of the pack.
- For one thread that owns a spec end to end, use `T3-SPEC-ORCHESTRATOR-PROMPT.md`; it is also an external recipe, not part of the pack.
