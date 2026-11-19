# AGENTS.md

OpenShip is a pack of independent agent workflows for shipping software. This file governs work **on the pack**, not work in a repo that installs it.

## Layout

- `skills/<name>/SKILL.md` — runtime instructions. The product.
- `skills/os-setup/assets/` — files `os-setup` vendors into a target repo. The single source for templates and references.
- `docs/agentic-stack-report.md` — design rationale and research. Load only when changing the design.
- `README.md` — human-facing install and usage.

## Rules

- Skills are imperative and terse. Target ≤100 lines; no preamble, persona, or duplicated templates.
- Every description starts with `Manual.` or `Automatic.`, then names the exact trigger.
- Templates live only in `skills/os-setup/assets/ARTIFACTS.md`.
- The always-loaded contract is `skills/os-setup/assets/AGENTS.block.md`. Keep it near 50 lines.
- One behavior source: spec. Scope: ticket. Handoff: brief. Do not add a second copy of any of them.
- No runtime, scheduler, queue, dispatcher, claims service, WIP limit, or GitHub Action.
- Evidence over claims. Every workflow must be runnable alone.
- Manual skills are user-invoked. `os-pr-watch` is the only automatic skill.
- Do not add `disable-model-invocation` to workflow skills; it blocks prerequisite chaining. Manual is enforced by the description prefix and the `AGENTS.md` rule.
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
- Changing the contract changes every skill. Update `AGENTS.block.md`, then re-run `os-setup` in a scratch repo.
- Do not commit generated installs, `node_modules/`, or a target repo's `.openship/`.
