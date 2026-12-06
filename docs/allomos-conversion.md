# Allomos taskbag conversion (allomos/4 → allomos/9)

Date: 2026-12-06. Source: the old taskbag, last committed at `.allomos/taskbag/` in commit
`c5f3f86814812d6e8a29b8aa7449b373d0df7e76` (its events and handoff files are still readable
there, e.g. `git show c5f3f86:.allomos/taskbag/handoffs/2026-10-18-0452-claude-plaza.md`).
Target: `.allomos/taskbag/`, written only with `alm`.

## Card files

None. No description had a `Card:` link, no task folder held a `card.md`, and no file in the project
is named after a task ID. Nothing moved, nothing left over.

## Tasks (23 of 23, same IDs, titles, areas, descriptions)

| ID | Iteration | State | Label | Holder |
|---|---|---|---|---|
| A01-01 | – | waiting | – | – |
| A01-02 | I01 | done (without human check) | locally verified | claude/tosstoss-goal |
| A01-03 | I02 | done (without human check) | locally verified | claude/tosstoss-goal |
| A02-01 | I01 | done (without human check) | locally verified | claude/tosstoss-goal |
| A02-02 | I02 | done (without human check) | locally verified | claude/tosstoss-goal |
| A02-03 | – | waiting (使用者) | locally verified | claude-cloudflare |
| A02-04 | – | waiting (使用者) | locally verified | claude-cloudflare |
| A02-05 | – | waiting (使用者) | locally verified | claude-cloudflare |
| A02-06 | – | waiting (使用者) | locally verified | claude-plaza |
| A02-07 | – | waiting | locally verified | claude-paused |
| A02-08 | – | waiting | locally verified | claude-paused |
| A03-01 | I01 | done (without human check) | locally verified | claude/tosstoss-goal |
| A03-02 | I02 | done (without human check) | locally verified | claude/tosstoss-goal |
| A03-03 | – | waiting (使用者) | locally verified | claude-cloudflare |
| A03-04 | – | waiting (使用者) | locally verified | claude-cloudflare |
| A03-05 | – | waiting (使用者) | locally verified | – |
| A03-06 | – | waiting (使用者) | locally verified | – |
| A03-07 | – | waiting (使用者) | locally verified | claude-plaza |
| A03-08 | – | waiting (使用者) | locally verified | claude-plaza |
| A04-01 | I01 | done (without human check) | locally verified | claude/tosstoss-goal |
| A04-02 | I02 | done (without human check) | locally verified | claude/tosstoss-goal |
| A04-03 | – | waiting (使用者) | locally verified | claude-cloudflare |
| A04-04 | – | waiting (使用者) | locally verified | claude-direct-hint |

Waiting texts, `without_human_check` reasons ("Goal run, quiet mode") and human-check steps were
copied verbatim. Old `handoff_note`s went in with `alm note` (A02-07, A02-08, A03-05, A03-06, A04-03).

Label ladder kept as the project's own, in order: implemented → locally verified → deployed and
verified → human verified (added beside Allomos's built-in labels). Areas A01–A04 and iterations
I01 (v0.1), I02 (v0.2) keep their IDs and names; the old files had no iteration dates.

## Handoffs

- `handoffs/2026-10-17-1504-claude-tosstoss-goal.md` (A01-01, A01-03) → A01-01's handoff note
  (A01-03 is done). Lines 21–22 ("Nothing running … No Git remote") are marked as out of date.
- `handoffs/2026-10-18-0452-claude-plaza.md` (A02-06) → A02-06's handoff note; the deploy of both
  Workers on 2026-10-18 is recorded under its **Evidence**. Line 16 (**Next**: merge and deploy) was
  left out: the task's waiting note says both versions were deployed on 2026-10-18.
- `handoff-template.md`: not moved (Allomos has its own handoff format).
- Project notes moved into the new `project-notes.md`, plus a Repositories line and a History line.

## Values alm could not copy as they were

- **Dates.** The old events (claims, labels, finish dates, mostly 2026-10-17 to 2026-10-19) were
  not copied; in the new history every change is dated 2026-12-06. The originals are in commit
  c5f3f86 (`.allomos/taskbag/events/`).
- **Working branches.** The old `task.json` files record none. Claims record `main` as the
  working branch, except A02-06 (`claude/plaza`, from its handoff, line 10 "on branch `claude/plaza`").
  Unknown for the other held tasks (e.g. `tasks/A02-03/task.json:3`, `tasks/A04-04/task.json:3`).
- **Who a task waits on, when the old file named nobody** (`tasks/A01-01/task.json:4`,
  `tasks/A02-07/task.json:7`, `tasks/A02-08/task.json:7`): `alm wait` without `--who` shows
  "the approver".
- **Iterations.** `alm add task` put every new task in I01; the 15 tasks the old taskbag left
  unplanned were taken back out with `alm plan <id>`.
- **Difficulty, dependencies, priorities, approvals:** none were recorded in the old files.

## Check

`alm list --json`: `issues: []`, no warnings, `cards_outside: []`.

## Also changed

- AGENTS.md: the old "Tasks: Allomos (v15)" section was replaced by `alm brief` (v47). CLAUDE.md
  already imports AGENTS.md: unchanged.
- The old folder `.allomos/taskbag-allomos-4/` (identical to commit c5f3f86's `.allomos/taskbag/`,
  apart from an empty `.lock`) was deleted.
