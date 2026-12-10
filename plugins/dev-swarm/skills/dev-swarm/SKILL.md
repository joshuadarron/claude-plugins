---
name: dev-swarm
description: Use when a development task might benefit from parallel agents: decides whether to fan out, then plans, runs worktree workers, gates, reviews and integrates through a file-based ledger.
---

# Dev Swarm

An on-demand development swarm that runs inside one Claude Code session. The session is the lead. It decides how much parallelism a task deserves, spins workers up for that task only, and tears them down when the task is done.

The ledger format in this skill is a contract. A future hosted runner will read and write the same files, so keep the schema stable and never store state anywhere else.

## Core rules

1. Most tasks should not fan out. Parallelism is earned, never assumed.
2. Workers never talk to each other. All coordination goes through the lead and the ledger.
3. Every file belongs to exactly one worker per wave.
4. Every task has a pass/fail check that a command can run. No check, no task.
5. No agent merges to the default branch. The run ends at an integration branch and a PR for a human.
6. Verification is the bottleneck. When unsure, spend effort on checks, not on more workers.
7. All state lives in `.swarm/` on disk. If it is not in the ledger, it did not happen.

## Phase 0: Route

Pick the lowest tier that fits. State the tier and the one-line reason before doing anything else.

| Tier | When | What runs |
|------|------|-----------|
| 0. Single agent | Default. Coupled changes, one area of the code, unclear spec, or under ~5 files | The lead does the work itself. Skip the rest of this skill except review (Phase 5) if the change is risky |
| 1. Read fan-out | Exploration, impact analysis, audits, multi-area review | Read-only subagents in parallel. No worktrees, no ledger tasks that write code |
| 2. Write fan-out | Work splits into 2+ tasks with disjoint files, each with a runnable check | Worktree workers, full phases 1 to 7 |
| 3. Hosted handoff | Expected to run for many hours or days, or needs more than 5 concurrent workers | Do phases 1 and 2, write the ledger, set `status: handoff`, and stop |

Signals against tier 2: the spec is vague, tasks would touch shared files (schemas, configs, lockfiles, shared types), or the work is a single debugging thread. Shared-file work goes into one task or into a serial "foundation" wave before the parallel wave.

## Phase 1: Preflight

Run these checks and record results in `run.json` under `preflight`. Any failure blocks tier 2 and drops the run to tier 0 or 1 unless the user says otherwise.

- Working tree is clean and on a known base commit.
- A test command exists and runs. Record it in `commands.test`. Also record `commands.lint` and `commands.build` if present.
- The baseline passes. Run the suite twice. If results differ between runs, list the flaky tests and stop: flaky tests block every worker at once, so fixing or quarantining them comes first.
- Git worktrees work in this repo (gitignored files such as `.env` may need copying into each worktree).
- Note the repo's own guidance files (CLAUDE.md, AGENTS.md, CONTRIBUTING.md). If the `code-taste` skill is installed, workers must follow it, and spec.md should say so.

If the repo has no usable tests, offer a tier 0 "write the tests first" pass instead of a swarm.

## Phase 2: Plan

The lead writes the plan. Workers never plan beyond their own task.

1. Restate the goal and acceptance criteria for the whole run in `spec.md`. Capture decisions already made in conversation, with the reason for each. Workers read this file, so write it for an agent with no context.
2. Break the work into tasks. Each task gets:
   - `id`, `title`, `goal` (one or two sentences)
   - `owns`: files or globs this task may change
   - `reads`: files it may read for context
   - `check`: the command that proves it is done, plus the expected result
   - `depends_on`: task ids
   - `wave`: tasks in the same wave run in parallel
3. Validate the plan before showing it:
   - No file appears in two tasks' `owns` within one wave.
   - Every task has a runnable `check`.
   - Wave size is 3 by default, 5 at most.
   - Dependencies only point to earlier waves.
4. In `approve` mode, show the plan as a short table and wait for approval. In `auto` mode, log the plan and continue.

Architecture, public API shape and scope changes stay with the human in both modes. If a task would need one of those decisions, stop and ask.

## Ledger

Create a run id like `2026-12-09-auth-refresh` and an integration branch `swarm/<run-id>` off the base commit. The ledger lives in `.swarm/<run-id>/` and is committed on the integration branch so a run can resume in a new session or on another machine.

```
.swarm/<run-id>/
  run.json          run state, the source of truth
  spec.md           goal, acceptance criteria, decisions with reasons
  progress.md       human-readable log, appended by the lead after every event
  tasks/<id>.md     task brief plus the worker's final report
  logs/<id>-<n>.log full check output per attempt
  report.md         final summary written in Phase 7
```

`run.json` schema (version 1):

```json
{
  "schema_version": 1,
  "run_id": "2026-12-09-auth-refresh",
  "status": "planning | running | integrating | review | done | stopped | handoff",
  "tier": 2,
  "mode": "approve | auto",
  "base_commit": "abc123",
  "integration_branch": "swarm/2026-12-09-auth-refresh",
  "commands": { "test": "pnpm test", "lint": "pnpm lint", "build": "pnpm build" },
  "preflight": { "baseline_passed": true, "flaky": [] },
  "limits": { "max_concurrent": 3, "max_attempts": 3, "max_waves": 4 },
  "tasks": [
    {
      "id": "t1",
      "title": "Add token refresh endpoint",
      "wave": 1,
      "owns": ["src/auth/refresh.ts", "tests/auth/refresh.test.ts"],
      "reads": ["src/auth/session.ts"],
      "check": "pnpm test tests/auth/refresh.test.ts",
      "depends_on": [],
      "status": "pending | claimed | running | gate_failed | review | approved | changes_requested | integrated | failed | blocked",
      "branch": "swarm/2026-12-09-auth-refresh/t1",
      "attempts": 0,
      "review": { "verdict": null, "needs_human": null }
    }
  ]
}
```

Only the lead writes `run.json`. Workers write only inside their own worktree and their own `tasks/<id>.md` report section.

## Phase 3: Fan out

For each task in the current wave whose dependencies are `integrated`, mark it `claimed`, then spawn one worker subagent with worktree isolation on its own branch. Launch the whole wave in a single message so the workers run in parallel.

Worker brief (write it to `tasks/<id>.md`, pass the same text as the prompt):

```
You are a worker on swarm run <run-id>, task <id>.

Goal: <goal>
You may change only: <owns>
You may read: <reads> plus anything needed to understand them
Do not change any other file. If the task needs one, stop and report "blocked" with the reason.

Context: read .swarm/<run-id>/spec.md first. Decisions in it are final.
<paste the specific decisions and prior task outcomes this task depends on, in full, not summarized>

Done means: `<check>` passes, and `<commands.test>` still passes.
Follow the repo's CLAUDE.md / AGENTS.md and any code-style guidance listed in spec.md.

When you run tests, keep only the last 30 lines in your context and write the full output to a log file.
If the same approach fails twice, stop, write down why it failed, and try a different approach once. Then report.

Finish with this report:
status: done | blocked | failed
branch: <branch>
files changed: <list>
decisions made: <any choice not dictated by the brief, with the reason>
check output: <last 30 lines>
```

Give the worker the full context it needs for its decisions. A one-line summary of the task is the main way swarms produce pieces that do not fit together.

## Phase 4: Gate

When a worker reports, the lead re-runs the task's `check`, then `commands.test`, `commands.lint` and `commands.build` in that worker's worktree. Do not trust the worker's report alone.

- Pass: set `status: review`.
- Fail: set `gate_failed`, increment `attempts`, save the full output to `logs/<id>-<n>.log`, and send the worker back with the last 30 lines and the log path.
- After `max_attempts`, set `failed` and return the task to the lead. The lead either splits it, folds it into a tier 0 pass, or stops and asks.
- A worker reporting `blocked` goes straight back to the lead. Usually this means the plan put a shared file in the wrong task.

Also check that the diff touches only files in `owns`. Out-of-scope changes fail the gate.

## Phase 5: Review and triage

Spawn one read-only reviewer per wave. Give it a different prompt from the workers and, if the harness allows choosing a model, a different model. Reviewers with different blind spots catch different bugs.

The reviewer gets: spec.md, the task brief, the diff, and the check output. It returns per task:

```
verdict: approve | changes_requested
findings: <ordered, most severe first, each with file and line>
needs_human: yes | no, with the reason
```

If the `pr-review` skill is installed, the reviewer applies its criteria, and `code-taste` if it is installed. Their verdicts feed this phase only; nothing here merges. Set `needs_human: yes` for anything touching auth, payments, data migrations, public APIs, security boundaries or deleted tests.

On `changes_requested`, the worker may answer once, either fixing the findings or disputing a finding with evidence. The reviewer then decides. One round only, because longer debate tends to end in agreement rather than correctness.

The reviewer never merges and never edits code.

## Phase 6: Integrate

Merge approved task branches into the integration branch one at a time, in dependency order. After each merge, run the full test suite. If a merge breaks the suite, revert that merge, mark the task `changes_requested` with the failure, and continue with the others.

Then move to the next wave. Start each wave with a fresh look at the integration branch, not with assumptions from the last wave.

## Phase 7: Judge and close

After each wave, the lead acts as judge and records one of these in `progress.md`:

- `continue`: more waves are needed and the plan still holds.
- `replan`: results changed the picture. Go back to Phase 2 (in `approve` mode, show the revised plan).
- `done`: acceptance criteria in spec.md are met.
- `stop`: limits hit, repeated failures, or a decision the human must make.

On `done` or `stop`:

1. Write `report.md`: what shipped, what failed and why, decisions made by workers, items flagged `needs_human`, and the final test result.
2. Commit the ledger on the integration branch.
3. Open a PR from the integration branch to the base branch, or hand the branch to the user if PRs are not available. List `needs_human` items at the top of the PR description.
4. Remove the task worktrees.

## Modes

- `approve` (default): the human approves the plan, any replan, and the final PR. Workers run without per-action approval.
- `auto`: no approval stops. The run still ends at a PR and never merges to the default branch.

The user can switch modes at any point. Record the change in `progress.md`.

## Stop rules

Stop and report when any of these happen:

- A task hits `max_attempts`, or two tasks in one wave fail.
- The run reaches `max_waves`.
- The baseline test suite starts failing on the integration branch and one revert does not fix it.
- A worker or reviewer surfaces an architecture, API or scope question.
- The plan needs a file in two tasks' `owns` within one wave.

## Resuming

If `.swarm/<run-id>/run.json` exists, read it and `progress.md` before doing anything. Tasks left `claimed` or `running` from a dead session go back to `pending`, and their worktrees are removed and recreated.

## Hosted handoff (tier 3, and the path forward)

This skill is the interactive front end of a future dynamic swarm. For tier 3, do Phases 0 to 2, write the full ledger with `status: handoff`, commit it, and stop. A hosted runner picks it up from there using the same schema.

To keep that path open:

- Never add state outside `.swarm/`.
- Bump `schema_version` for any breaking change to `run.json`.
- Keep task briefs self-contained, since a hosted worker will not have this session's context.

## Anti-patterns

- Fanning out a task that a single agent could finish in one pass.
- Workers that plan, re-scope or coordinate with each other.
- Passing a task title instead of the decisions behind it.
- Letting a worker edit a file it does not own "just this once".
- Starting a wave on a red or flaky baseline.
- Treating a passing check as proof of correctness without the review phase.
- Letting any agent merge to the default branch.
