# OpenShip

**Agent workflows that ship.** Independent skills for the full loop — grill, spec, tickets, implement, review, watch — sharing artifacts and labels, not a runtime.

No orchestrator. No queue. No scheduler. You own the trigger.

## Install

One command, from the repo you want to change:

```bash
npx skills add ijaidev/openship --skill '*' -a opencode -y
```

Use `-a claude-code`, `-a codex`, or another supported agent. The CLI writes `skills-lock.json`; commit it so the team shares the version. If your harness does not map skill names to slash commands, ask for the skill by name.

## Setup

One command, once per repo:

```text
/os-setup
```

`/os-setup` is idempotent. It writes the `## OpenShip` pointer into `AGENTS.md`, vendors the contract and references into `.openship/`, detects test/lint/build commands, creates labels, and prints the next command. It never creates issues, workflows, or a runner.

## The loop

```text
grill → spec → tickets → implement → review → watch → merge
```

| Skill | Type | Use when |
|---|---|---|
| `/os-setup` | manual | Install or refresh the pack in a repo |
| `/os-grill` | manual | The idea is fuzzy; interrogate it before writing anything |
| `/os-spec` | manual | Turn a clear intent into a behavior spec issue |
| `/os-tickets` | manual | Slice a spec into tracer tickets with briefs |
| `/os-triage` | manual | Classify an incoming issue and route it |
| `/os-implement` | manual | Build a ready ticket, verify, open a PR |
| `/os-review` | manual | Review a PR against its spec |
| `/os-pr-watch` | automatic | Watch a PR; role from the caller |

Each skill stands alone. Invoking a downstream skill builds a missing prerequisite on demand — at most two hops — and never skips the producer's checkpoint.

v1 targets GitHub. The skills are harness-agnostic; `gh` is the only forge dependency.

## The rules that matter

- **One behavior source.** The spec issue states behavior. The ticket narrows scope. The brief is a comment that points at the spec and records decisions. A comment that changes behavior edits the spec first. A one-line fix may have no spec; the ticket is then the only artifact.
- **Evidence before claims.** A command and its observed output, from this session. "Should work" is not evidence.
- **Right-size.** A typo gets a ticket. New behavior or 3+ files gets a spec.
- **One writer.** The author claims the issue `os:in-progress` before any work, then owns the branch `os/<issue>-<slug>`. The reviewer reviews one head and stops; the author watches through merge. Only the author writes code.
- **Review is a claim.** The spec is authoritative. The author answers each finding with `fixed` or `declined` + evidence; silent compliance is a defect.
- **Merge is a grant.** Default autonomy is `deliver`: open and fix the PR, never merge. `ship` is explicit, per task, and names the merger. The merger closes the spec only when every requirement is covered.
- **Gate integrity.** Weakening a test, skip, timeout, snapshot, CI step, or suppression is a blocker until a human signs off.

## Artifacts

| Artifact | Home |
|---|---|
| Spec | Issue labeled `os:spec` — sole source of behavior |
| Ticket | Issue labeled `os:ticket` — scope + acceptance |
| Brief | Issue comment `## Agent Brief` — handoff memo |
| PR | `Issue: #N`, `Spec: #N (read at <ISO>)`, `Brief: <link>` |
| Review | PR comment `OS-REVIEW` with head SHA + verdict |
| Fix | PR comment `OS-FIX` with finding IDs + evidence |

## Status vocabulary

Issue: `os:triage` → `os:needs-info` | `os:ready` → `os:in-progress` → `os:done`

PR: `os:needs-review` → `os:in-review` → `os:changes` → `os:needs-review` → `os:in-review` → `os:approved`

`os:blocked` and `os:wontfix` stop the flow until a human acts. The issue is claimed before work and stays `os:in-progress` from claim to merge; review state lives on the PR. The branch locks authorship; PR `os:in-review` locks review.

## Repo layout

```text
skills/
  os-setup/
    SKILL.md
    assets/          # pointer, contract, templates, references, labels, version
  os-grill/SKILL.md
  os-spec/SKILL.md
  os-tickets/SKILL.md
  os-triage/SKILL.md
  os-implement/SKILL.md
  os-review/SKILL.md
  os-pr-watch/SKILL.md
AGENTS.md            # instructions for working on this pack
EVALS.md             # pack eval protocol and field runs
T3-SCHEDULE-SETUP-PROMPT.md  # prompt to set up T3 dispatcher schedules
```

## Update

```bash
npx skills update
/os-setup
```

`/os-setup` refreshes the vendored contract and references, and the `AGENTS.md` pointer. It never overwrites a locally modified reference without a diff and a yes. The `VERSION` stamp makes a stale install visible.

## License

MIT.
