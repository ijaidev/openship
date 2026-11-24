# OpenShip

**Agent workflows that ship.** Independent skills for the full loop — grill, spec, tickets, implement, review, watch — sharing artifacts and labels, not a runtime.

No orchestrator in the pack. No queue. No scheduler. You own the trigger.

## Install

One command, from the repo you want to change:

```bash
npx --yes skills add ijaidev/openship --skill '*' -a opencode -y
```

Requires Node.js 22.20+. Use `-a claude-code`, `-a codex`, or another supported agent. The CLI writes `skills-lock.json`, pinned to the source commit and content hash; commit it so installs are reproducible. If your harness does not map skill names to slash commands, ask for the skill by name.

## Setup

One command, once per repo:

```text
/os-setup
```

`/os-setup` is idempotent. It writes the `## OpenShip` pointer into `AGENTS.md`, installs the contract and references into `.openship/`, creates labels, and prints the next command. Verification commands come from the repo itself — CI, docs, scripts, task targets — never from the pack. It never creates issues, workflows, or a runner.

## The loop

```text
grill → spec → tickets → implement → review → watch → merge
```

| Skill | Role |
|---|---|
| `/os-setup` | Install or refresh the pack in a repo |
| `/os-grill` | Interrogate a fuzzy idea before writing anything |
| `/os-spec` | Turn a clear intent into a behavior spec issue |
| `/os-tickets` | Break a spec into tracer tickets |
| `/os-triage` | Classify an incoming issue and route it |
| `/os-implement` | Build a ready ticket, verify, open a PR |
| `/os-review` | Review a PR against its spec |
| `/os-pr-watch` | Watch a PR; role from the caller |

Each skill stands alone. Missing prerequisites are built on demand per `.openship/CONTRACT.md` § Preflight.

Targets GitHub; `gh` is the only forge dependency.

## The contract

The installed contract is `.openship/CONTRACT.md`; every workflow skill loads it. It owns authority, modes, autonomy, claims, right-size, questions, and gate integrity.

Formats and templates: `.openship/ARTIFACTS.md`. Review method: `.openship/REVIEW.md`. Transitions and merge gate: `.openship/WATCH.md`. Debug loop: `.openship/DEBUG.md`.

## Artifacts

Formats, provenance, and per-artifact rules: `.openship/ARTIFACTS.md`.

## Labels

Label vocabulary and transitions: `.openship/WATCH.md` § Labels. Registry: `.openship/labels.tsv`.

## Repo layout

```text
skills/
  os-setup/
    SKILL.md
    assets/          # pointer, contract, templates, references, labels, defaults, version
  os-grill/SKILL.md
  os-spec/SKILL.md
  os-tickets/SKILL.md
  os-triage/SKILL.md
  os-implement/SKILL.md
  os-review/SKILL.md
  os-pr-watch/SKILL.md
AGENTS.md            # instructions for working on this pack
EVALS.md             # pack eval protocol and field runs
T3-SCHEDULE-SETUP-PROMPT.md  # optional external T3 recipe; not installed
T3-SPEC-ORCHESTRATOR-PROMPT.md  # optional external T3 spec orchestrator; not installed
```

## Update

```bash
npx --yes skills check
npx --yes skills update
```

Then invoke `/os-setup` in the agent. `npx skills check` shows whether the source has moved since the lock was written; `npx skills update` applies it. `/os-setup` refreshes the installed contract and references and the `AGENTS.md` pointer. It never overwrites a locally edited reference without a diff and a yes. Versioning and partial updates: the `/os-setup` skill.

## License

MIT.
