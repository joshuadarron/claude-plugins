# dev-swarm

An on-demand development swarm for Claude Code. One session acts as the lead: it decides how much parallelism a task deserves, spins up workers in isolated git worktrees for that task only, gates and reviews their output, and integrates it onto a branch for a human to merge.

Most tasks never fan out. The skill routes each request to the lowest tier that fits:

| Tier | What runs |
|------|-----------|
| 0. Single agent | The lead does the work itself |
| 1. Read fan-out | Read-only subagents for exploration, impact analysis, audits |
| 2. Write fan-out | Worktree workers with disjoint file ownership, gates, review, integration |
| 3. Hosted handoff | Plan and ledger only, then stop for a hosted runner |

No agent ever merges to the default branch. Runs end at an integration branch and a PR.

## Install in Claude Code

```
npx skills add <this repo> --skill dev-swarm -a claude-code -g
```

Or add this repo as a plugin marketplace and install `dev-swarm`.

Works best alongside the `dev-standards` plugin: workers follow `code-taste` and the reviewer applies `pr-review` when they are installed.

## Prerequisites in the target repo

- A runnable test command with a passing, non-flaky baseline. Without one, the skill will not run tier 2.
- Git worktrees available. Gitignored files workers need (such as `.env`) must be copied into each worktree.
- Optional: `gh` for opening the final PR.

## How a run works

1. **Route**: pick tier 0 to 3 and say why.
2. **Preflight**: clean tree, test command found, baseline run twice to catch flaky tests.
3. **Plan**: tasks with owned files, a check command, dependencies and waves. Approved by you in `approve` mode.
4. **Fan out**: up to 3 workers per wave (5 max), each in its own worktree and branch.
5. **Gate**: the lead re-runs every check itself. Failures go back to the worker, up to 3 attempts.
6. **Review and triage**: a read-only reviewer approves or requests changes, with one round of rebuttal, and flags anything that needs a human.
7. **Integrate and judge**: merge in dependency order with the full suite after each merge, then continue, replan, finish or stop.

## The ledger

All run state lives in `.swarm/<run-id>/` on the integration branch:

```
run.json          run state, the source of truth (schema_version 1)
spec.md           goal, acceptance criteria, decisions with reasons
progress.md       human-readable log
tasks/<id>.md     task brief plus worker report
logs/<id>-<n>.log full check output per attempt
report.md         final summary
```

The ledger is the contract with the future hosted swarm. Any breaking change to `run.json` bumps `schema_version`.

## Modes

- `approve` (default): you approve the plan, any replan and the final PR.
- `auto`: no approval stops, still ends at a PR.

## Releasing changes

Edit the skill, bump `version` in `.claude-plugin/plugin.json`, and open a PR. CI validates the skill and fails the PR if the version wasn't bumped. Merging to master publishes a `dev-swarm-v<version>` release with the ZIP attached.
