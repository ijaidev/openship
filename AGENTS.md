# AGENTS.md

OpenShip is a pack of independent agent workflows for shipping software. This file governs work **on the pack**, not work in a repo that installs it.

## Layout

- `skills/<name>/SKILL.md` — runtime instructions. The product.
- `skills/os-setup/assets/` — the single source for installed content: `CONTRACT.md`, `ARTIFACTS.md`, `REVIEW.md`, `WATCH.md`, `DEBUG.md`, the `AGENTS.block.md` pointer, `config.default.json`, `labels.tsv`, `VERSION`.
- `README.md` — human-facing install and usage.
- `EVALS.md` — pack evaluation protocol and field-run results. Not installed.
- `T3-SCHEDULE-SETUP-PROMPT.md` — optional external T3 recipe. Not installed; ships no runtime.
- `T3-SPEC-ORCHESTRATOR-PROMPT.md` — optional external T3 spec orchestrator recipe. Not installed; ships no runtime.

## Rules

- Skills are imperative and terse. Target ≤100 lines; no preamble, persona, or duplicated templates.
- Every description starts with `Manual.` or `Automatic.`, then names the exact trigger.
- Templates live only in `skills/os-setup/assets/ARTIFACTS.md`.
- The always-loaded pointer is `skills/os-setup/assets/AGENTS.block.md`; keep it ≤10 lines. The contract is `skills/os-setup/assets/CONTRACT.md`; keep it near 50 lines.
- One behavior source: spec. Scope: ticket. Handoff: brief. Do not add a second copy of any of them.
- One owner per fact: labels in `labels.tsv`, transitions and claims in `WATCH.md`, review method in `REVIEW.md`, formats in `ARTIFACTS.md`, config defaults in `config.default.json`. Skills reference those owners; they do not restate them.
- No in-repo runtime, scheduler, queue, dispatcher, claims service, WIP limit, or GitHub Action. External schedulers may invoke skills; they are recipes, not part of the pack.
- Evidence over claims. Every workflow must be runnable alone.
- Manual skills are user-invoked. `os-pr-watch` is the only automatic skill.
- Do not add `disable-model-invocation` to workflow skills; it blocks prerequisite chaining. Manual is enforced by the description prefix and this file.
- Skill format follows the Agent Skills spec (https://agentskills.io/specification) and the installed `skills` CLI. A skill is `skills/<name>/SKILL.md` with `name` + `description` frontmatter; add another spec field only when it carries a fact no other file owns.
- Test discovery before committing:

```bash
npx skills add . --list
```

- Test install in a scratch repo:

```bash
npx skills add <path-to-this-repo> --skill '*' -a opencode -y
/os-setup
```

## Change discipline

- Changing a template changes every workflow. Update `ARTIFACTS.md`, then grep for duplicated text.
- Changing the contract changes every skill. Update `CONTRACT.md`, then re-run `os-setup` in a scratch repo.
- Changing a label updates `labels.tsv` and the transition in `WATCH.md`; never invent a label in a skill.
- Changing installed content under `skills/os-setup/assets/` bumps `VERSION`; the version is the install stamp.
- Do not commit generated installs, `node_modules/`, or a target repo's `.openship/`.
