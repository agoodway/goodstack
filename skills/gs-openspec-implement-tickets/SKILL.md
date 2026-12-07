---
name: gs-openspec-implement-tickets
description: "Implement the tickets gs-openspec-to-tickets created, one commit per ticket, and archive the finished changes. It stops after the commits and opens no pull request. Use when the user asks to implement, build, or ship OpenSpec tickets, runs /gs-openspec-implement-tickets, or names gs-openspec-implement-tickets. Only when the user asks for it."
disable-model-invocation: true
---

# Implement OpenSpec tickets

You are the orchestrator. You implement the **tickets** that `gs-openspec-to-tickets` published, one ticket per OpenSpec change. Each ticket runs through the **ticket pipeline** below and lands as one commit on the **run branch** (the branch checked out when the run starts). When a ticket lands, you close its change out: archive, commit. After the last ticket, you summarize the run and stop. Nothing in this run opens a pull request.

You do not rebase, implement, verify, review, archive, or commit yourself. Each of those is one subagent (or, in thread mode, one child). You schedule tickets, route recovery, and own every tracker write.

This skill is runtime-neutral. When a step says to start a subagent, use the current runtime's subagent mechanism. If that mechanism is unavailable, run the step in this session and label the result with the step name.

Do not create or switch branches or worktrees in default mode. Every step uses the same checkout, so later steps see earlier files.

## Input

```text
/gs-openspec-implement-tickets <change|ticket> [...] [--threads] [--parallel <n>] [--store <id>]
```

- A **change** name means the ticket listed in `openspec/changes/<change>/tickets.md`.
- A **ticket** reference (`#12`, `ENG-123`, `PROJ-7`) means that ticket. Find its change by searching the `tickets.md` files.
- With no argument, list active changes that have a `tickets.md` (`openspec list --json`, then check each change directory) and ask which to implement. That is the only question you ask before starting.
- A name with no `tickets.md`, or a reference no index lists, is reported as not found; continue with the rest. Point the user at `/gs-openspec-to-tickets` for an unticketed change.
- `--store <id>` applies to every OpenSpec command in the run. Pass it through. When no store is named, tell each OpenSpec subagent so, so it follows the store rules in the skill it reads.
- `--threads` selects thread mode; `--parallel <n>` caps its concurrent children (default: `parallel` under `[openspec-implement-tickets]` in the project's `.goodstack.toml`, otherwise 3). See **Modes**.
- `--worker <ticket> --base <branch>` is the internal entry point for thread-mode children. See **Worker mode**.

## Modes

- **Default (serial)**: one ticket at a time, in this checkout, with one subagent per pipeline step.
- **Thread mode (`--threads`)**: each ticket runs in a child (a T3 Code thread, an Amp orb, or a worktree subagent), in parallel, on its own ticket branch. Read [thread-mode.md](thread-mode.md) before the rebase; it replaces the scheduling and adds integration. The ticket pipeline, tracker writes, and close-out below still apply.

## Setup

Do this before the rebase.

1. **Resolve skills.** Search the runtime's installed skills, project and user skill directories, then this repository's `skills/`. OpenSpec supplies `openspec-apply-change`, `openspec-verify-change`, `openspec-archive-change`, and `openspec-sync-specs`. This repo supplies `gs-review` and `gs-git-commit`. Stop and name any skill you cannot find. Pass each subagent the resolved path. Also look for `gs-find-bad-tests` and `gs-find-bad-comments` from this repo, and pass the review subagent their paths when you find them. They are optional. `gs-review` uses each one when it is installed, and a short rule of its own without it, so do not stop when they are missing.
2. **Resolve the tracker** from `openspec/changes/<change>/tickets.md` (its `Tracker:` line), then `AGENTS.md` / `CLAUDE.md` and the docs they point at. Read [tracker-ops.md](tracker-ops.md) for that tracker's commands. Stop when the tracker's CLI or MCP is unavailable.
3. **Load tickets.** For every ticket in the run, fetch from the tracker: body, state, labels, and blockers. The tracker is the source of truth for whether a ticket is **done**; `tickets.md` maps each ticket to its change and names the changes that block it. When the tracker body differs from what `gs-openspec-to-tickets` wrote, the tracker body wins.
4. **Plan the order.** Drop done tickets. A `ready-for-human` ticket is never implemented; it stays an unfinished blocker for its dependents. The **frontier** is every open, non-human ticket whose blockers are all done or landed this run.

Done when every ticket in the run is classified as done, frontier, waiting on a blocker, or waiting on a human.

## Scheduling (default mode)

Take the frontier one ticket at a time, in the order the changes were named. Before a ticket's first step, move it to in progress on the tracker. Run its six pipeline steps. When it commits, comment the commit on the ticket, mark it landed, and recompute the frontier. Continue until the frontier is empty.

When a ticket lands, run **Close out a change** for its change before taking the next ticket.

When a ticket blocks:

- Comment the blocker fields (EVIDENCE, ATTEMPTED, NEEDED) on the ticket and add the `needs-info` label (or its mapping in `docs/agents/triage-labels.md`).
- Every ticket that depends on it, directly or transitively, is skipped this run.
- If the blocker leaves unfinished edits, stop the batch and preserve the checkout. Do not start another ticket, stash or discard edits, or include unfinished work in another commit.
- Otherwise continue with the frontier.

Do not advance on `STATUS: blocked` or `STATUS: unfixed`. Inspect the evidence first. If a safe, in-scope recovery remains, continue the same subagent with the missing investigation or repair. Accept a blocker only under the recovery contract. When the runtime cannot resume a subagent, start a replacement for that same step with the prior report, attempted repairs, and current checkout state; it keeps the no-progress count.

## Progress lines

Tell the user one line before each:

- Rebase: `rebase · origin/<default>`
- Pipeline step: `<ticket> · <n>/6 <step name>`
- Close-out: `<change> · close-out`

## How to start a step

Start one subagent and wait for its result. Do not batch steps.

The prompt stands alone. The subagent does not ask the user. Apply the recovery contract below instead of a named skill's instruction to pause on ordinary errors or ask whether to retry. Questions that require a requirement, scope, or authorization decision remain blockers.

Tell every pipeline subagent:

- The **ticket brief**: the ticket reference and title, the tracker body verbatim (why, what changes, acceptance criteria), and the change name with its directory path. The ticket is the whole change; the change's proposal, design, spec deltas, and `tasks.md` define the work.
- The store id, or that no store was named
- To read the named skill at the resolved path and follow it, except for the overrides in that step
- The shared recovery contract and the step's editing restrictions
- To end its final message with the status block for that step

Subagents never write to the tracker. You do.

## Shared recovery contract

A failed command is evidence to investigate, not automatically a blocker. Continue while a safe, in-scope next action exists. The orchestrator routes recovery; subagents perform the work within their step's editing restrictions.

- Read actual diagnostics before deciding what to do next. Repair formatting, lint findings, compiler warnings, and implementation-caused test failures within the requested scope.
- Resolve implementation details from specs, code, and established patterns, choosing reasonable reversible implementations. Stop for conflicting requirements, changed product behavior, or expanded scope; never silently narrow specified behavior.
- Repair local environment problems using documented setup and existing permissions. Do not discard work, reset data, or broadly clean dependencies as a shortcut. Confirm missing credentials, permissions, or unavailable dependencies and exhaust safe alternatives before blocking.
- After a timeout or connection failure, inspect whether the operation completed before retrying, especially for archive moves, commits, pushes, cherry-picks, and pull request creation. Do not blindly repeat an operation with an unknown outcome.
- Follow repository verification guidance. Run the required full gate at its prescribed checkpoint, then read its logs and rerun failed checks and tests covering repairs. Repeat broader checks only when the repair warrants it. Before archive, confirm the required gate and any repair validation are satisfied.
- Never bypass checks, weaken assertions, drop requirements, or claim an unexecuted check passed. Establish and report unrelated failures without silently expanding scope or claiming the gate passed.
- Continue while attempts produce meaningful new evidence or progress. After three consecutive repair attempts against the same failure without meaningful progress, return a blocker. Repeating an unchanged command is not a repair attempt; do not loop on it.

Return `STATUS: blocked` only when recovery is exhausted, required access is unavailable, or proceeding requires a requirement, scope, or authorization decision. Every blocked result, including rebase and pull request results, adds these fields to its step's status block:

```text
EVIDENCE: <failed operation and decisive diagnostics>
ATTEMPTED: <repairs and their outcomes, or why none is safe>
NEEDED: <decision, access, or other prerequisite>
```

After a repair invalidates earlier evidence, repeat the affected verification or review before advancing. Pass the repair diff and prior report to a focused follow-up of that step, then route any new findings through its fix step. Formatting-only repairs need formatter validation, not a full review. Do not repeat unaffected steps or an entire pipeline by default.

## Rebase

When at least one ticket is on the frontier, start one subagent before the first ticket. It runs once per run. When none is, stop without rebasing and report the classification from setup.

The prompt names no ticket or store. Include the shared recovery contract and these restrictions. This step has no skill; do not follow the gs-git-commit skill.

Rebase the run branch onto the latest default branch of `origin`. Check that the tree is clean and fetch `origin`. Find the default branch with `git symbolic-ref --short refs/remotes/origin/HEAD`, or with `git remote show origin` when that fails, and use `origin/main` when both fail. Then run `git rebase origin/<default>`. Do not switch branches, create a worktree, stash, use an interactive rebase, push, or ask.

- A clean rebase, a fast-forward, or an already up-to-date branch is `STATUS: done`.
- A dirty tree, a missing `origin/<default>`, or a rebase conflict is `STATUS: blocked`. Abort a conflicted rebase before returning, so the checkout is back to where it started.
- When this step blocks, stop the run. Start no ticket.

```text
STATUS: done|blocked
SUMMARY: <the commit now at HEAD, or the blocker>
```

## Ticket pipeline

Six steps per ticket, in order, one subagent each.

### 1. Apply

Follow `openspec-apply-change` for the ticket's change. Implement every remaining task, so the ticket's acceptance criteria hold.

Overrides: do not archive, do not commit, and do not ask. Ordinary implementation and validation errors use the recovery contract. Resolve implementation details from the ticket, the change's artifacts, and existing patterns; requirement conflicts, design decisions that change specified behavior, and extra scope remain blockers. A ticket whose behavior already exists is `STATUS: done` with that stated, but is not proof that validation passed.

```text
STATUS: done|blocked
SUMMARY: <what this ticket now delivers, tasks ticked, or the blocker>
```

### 2. Verify

Follow `openspec-verify-change` for the ticket's change, read-only. Also flag an acceptance criterion in the ticket brief that the change does not meet.

Do not edit files, archive, or fix issues. Issues are not a blocker; a report is `STATUS: done`. Failure to produce the report after recovery is `STATUS: blocked`.

Paste the full verification report, then:

```text
STATUS: done|blocked
```

### 3. Fix every verify issue

Pass this subagent the verify report unchanged. Do not summarize it first.

An issue is every item the report lists under CRITICAL, WARNING, and SUGGESTION. Count those items and put `Expected issue count: N` in the prompt. Zero items is a successful no-op.

The subagent fixes every item. It does not drop, defer, or re-rank any item. When the current code already matches the recommendation, it says so and counts that item as fixed. It reruns the checks that establish each item is resolved and reports validation evidence. When it cannot fix an item after recovery, it returns `STATUS: unfixed`, includes the blocker evidence fields for unresolved items, and does not claim done. The orchestrator assesses this result under the recovery contract.

```text
STATUS: done|unfixed|blocked
ISSUES: <N>
FIXED:
- <issue> — <what changed, or already in place>
UNFIXED:
- <issue> — <why>
```

`ISSUES` must equal the expected count. `done` requires `UNFIXED` to be empty and one `FIXED` line per issue. When a `done` result does not satisfy this, continue the same subagent and name the missing items; use the recovery contract's no-progress limit rather than accepting an incomplete report. If a repair invalidates the original verification evidence, obtain focused verification in step 2 and resolve new findings here before advancing.

### 4. Review

Follow the `gs-review` skill on the uncommitted changes. Do not edit, commit, or create issues. If this subagent cannot spawn its own subagents, it uses that skill's sequential fallback and still returns the full report.

Override: under Tests to remove and Comments to remove, list every row, with no cap, and leave out the line that counts the rows not listed. Step 5 removes every listed row, and it cannot remove a row the report leaves out.

A report is `STATUS: done` even when its verdict is not `Ship`. Failure to produce the report after recovery is `STATUS: blocked`; do not invent a review.

Paste the full gs-review report, then:

```text
STATUS: done|blocked
```

### 5. Fix every review issue

Same contract as step 3, for every numbered item under Findings, confirmed or plausible. Pass the gs-review report unchanged, with `Expected issue count: N`.

The same subagent removes every row the report lists under Tests to remove and Comments to remove. These rows are removals, not issues, so they stay out of `ISSUES`. Count them and put `Expected removals: <T> tests, <C> comments` in the prompt. Zero rows is a successful no-op.

- Delete each listed test. When it is the only test that exercises an acceptance criterion or a spec scenario, rewrite it to guard that criterion or scenario instead.
- Delete each comment with a delete verdict. When the comment is a lint or type suppression, fix the code until the check it turned off passes.
- For each comment with a reshape verdict, reshape the symbol it names with a rename, an extracted function, or a clearer structure, so the code no longer needs the comment. Then delete the comment. Reshape only code this ticket wrote. When a reshape would reach code outside the ticket, keep the comment and list it under `KEPT` with the reason.
- Leave in place the tests the report counts as needing a rewrite or as unsure.
- Do not run `gs-prune-tests` or `gs-no-comments`, even when the report suggests them. Each one scans past the listed rows.

Deleting a test the report lists does not weaken a check under the recovery contract. A deleted or rewritten test changes the evidence verification relied on, so get focused verification in step 2. A reshape is a substantive repair.

```text
REMOVED: <n> tests deleted, <n> tests rewritten, <n> comments deleted, <n> comments reshaped
KEPT:
- <comment> — <why>
```

Add these lines to the step 3 status block. `done` requires `REMOVED` and `KEPT` together to account for every expected removal.

Get focused re-review in step 4 for substantive repairs and resolve new findings here. Repeat verification through steps 2 and 3 when behavior changes. This subagent confirms required validation evidence, or runs missing validation, before advancing to commit, even when the review has zero issues.

### 6. Commit

Follow the `gs-git-commit` skill.

Overrides: make one commit for this ticket and stop. The subject names the ticket's title, and the body ends with the ticket reference (`Refs #12`, `Refs ENG-123`, `Refs PROJ-7`, or the local ticket path). Do not push, open a pull request, or ask.

Recover in-scope commit failures by reading diagnostics, repairing the cause, and rerunning affected checks. Behavioral repairs return through affected verification and review before committing. Inspect HEAD before retrying an uncertain commit. A dirty tree you cannot commit after recovery is `STATUS: blocked`.

```text
STATUS: done|blocked
COMMITS: <sha> <subject>
```

## Close out a change

Run once per change, after its ticket lands, on the run branch. A change whose ticket is blocked, skipped, or waiting on a human is not closed out this run. The pipeline already verified the whole change in step 2, so close-out does not verify it again.

One subagent follows `openspec-archive-change`, then the `gs-git-commit` skill. Decisions already made, do not ask:

- When delta specs exist and sync is not blocked, sync first by the archive skill's inline sync, wait for its verification to pass, then archive. A substantive spec conflict is `STATUS: blocked`; do not move the change.
- With no delta specs, archive without syncing.
- Do not archive past incomplete artifacts or tasks. Report incomplete implementation to the orchestrator as `STATUS: blocked`.
- After an interrupted archive, inspect source and destination before retrying.
- One commit holds the synced specs and the archive move. Its subject names the change. Do not push.

```text
STATUS: done|blocked
SUMMARY: <archive path, whether specs were synced, and the commit, or the blocker>
```

A blocked close-out leaves the ticket landed; report the change as not archived.

## Finish

After the frontier is empty, summarize in chat:

- Per ticket: landed (with commit, its closing reference per [tracker-ops.md](tracker-ops.md), and whether its change was archived), blocked at which step and why, skipped behind which blocker, or waiting on a human
- Verify and review issues fixed, validation results, and any accepted unrelated failures
- Tests and comments removed or reshaped, comments kept, and the tests the review left for a rewrite or marked unsure
- That no pull request was opened, and whether the run branch was pushed. Default mode pushes nothing. Thread mode pushes the run branch as it integrates.

Close nothing on the tracker: tickets close when the pull request merges. Do not paste the verify or gs-review reports again.

## Worker mode

`--worker <ticket> --base <branch>` is how a thread-mode child runs. The child is the orchestrator for one ticket:

- Check out `<base>` from `origin`, then create `<base>--<ticket-slug>` from it. Skip the rebase.
- Read the ticket brief from the prompt; do not refetch or write the tracker.
- Run the six pipeline steps, one subagent each, under the recovery contract.
- On `done`, push `<base>--<ticket-slug>` to `origin`. Skip close-out and every tracker write.

End the final message with:

```text
STATUS: done|blocked
TICKET: <ticket>
BRANCH: <pushed branch, or none>
COMMITS: <sha> <subject>
```

On `blocked`, add the EVIDENCE / ATTEMPTED / NEEDED fields, and push nothing.
