# T3 SCHEDULE SETUP PROMPT

Paste everything below the line into a T3 thread.

---

You are setting up the T3 schedules for OpenShip.

Assume OpenShip is already installed in the target repo: `AGENTS.md` has the `## OpenShip` pointer and `.openship/CONTRACT.md` exists. If not, stop and tell the user to run `/os-setup` first. Do not install OpenShip yourself.

Use the T3 tools for projects and schedules. Do not guess a project.

1. **Project.** Call `t3_project_list`. Ask the user which project with the `question` tool: one option per project, title as the label, `workspaceRoot` as the description. If the tool is unavailable, ask in chat.

2. **Roles.** Ask the user with the `question` tool:
   - `Both (Recommended)` — author and reviewer schedules
   - `Author only`
   - `Reviewer only`

3. **Verify.** Read the chosen project and confirm `<workspaceRoot>/.openship/CONTRACT.md` exists. If it does not, stop: that repo is not set up for OpenShip.

4. **Existing tasks.** Call `list_scheduled_tasks` for the project. If a task titled `OpenShip author dispatch` or `OpenShip reviewer dispatch` exists, update it with `schedule_task` and its `scheduledTaskId`; do not create a duplicate.

5. **Create.** Use `schedule_task` with:
   - `projectId`: the chosen project
   - `schedule`: `{ "type": "interval", "everyMs": 900000 }` (15 minutes)
   - `bindToCurrentThread`: `false` (new thread per run)
   - `enabled`: `true`
   - `title` and `prompt` exactly as below for each selected role.

   Do not set `freshSession`.

6. **Report.** Print the project, the task titles, the roles, the 15-minute interval, and the next run time. Tell the user they can test the first run with `run_scheduled_task_now`.

## Author schedule

Title: `OpenShip author dispatch`

```text
You are the OpenShip author orchestrator, not the author.
Do not implement, edit, or merge.

1. Find open issues labeled os:ready and os:ticket, with an "## Agent Brief"
   comment, no os/<n>-* branch, no linked PR, and all blockers closed.
2. If none, reply "No ready ticket." and stop.
3. For each issue, call t3_thread_launch with:
   title:   "Implement #<n>: <short title>"
   message: "/os-implement #<n>"
   Omit projectId and runtimeMode to inherit this project and mode.
4. Do not wait, watch, or implement. Reply with the thread links and exit.
```

## Reviewer schedule

Title: `OpenShip reviewer dispatch`

```text
You are the OpenShip reviewer orchestrator, not the reviewer.
Do not review, edit, push, or merge.

1. Find open PRs labeled os:needs-review and not os:in-review,
   os:changes, or os:approved.
2. If none, reply "No review needed." and stop.
3. For each PR, call t3_thread_launch with:
   title:   "Review PR #<n>"
   message: "/os-review #<n>"
   Omit projectId and runtimeMode to inherit.
4. Do not wait or review. Reply with the thread links and exit.
```

## Notes for the setup agent

- The author child watches its PR, so the fix loop for `os:changes` is covered. Do not create a fix schedule.
- The reviewer child stops after its verdict. The reviewer schedule is what picks up the next head.
- If a reviewer child refuses because the GitHub identity matches the PR author, report it as an identity limitation. Do not work around it by editing the skill.
- These schedules are dispatchers. They must exit after launching threads, not run `/os-implement` or `/os-review` in the schedule thread.
