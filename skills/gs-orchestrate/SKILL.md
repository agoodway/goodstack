---
name: gs-orchestrate
description: "Keep one long-lived session coordinating many jobs across subagents, Amp orbs, T3 Code threads, cloud agents, or other machines: a Markdown ledger on disk, self-contained worker briefs with terse reports, a loop that reconciles every open job against live branches, pull requests, and threads, a plan's waves run through an integration branch, work branches kept local or in an Amp-hosted repository instead of pushed to GitHub, recovery after compaction or a restart, and a handoff to a fresh session, with every cleanup asked first. Use when the user asks to orchestrate, run this session as the orchestrator or coordinator, keep track of many agents or threads, dispatch and monitor work across workers, run an implementation plan's waves or phases in parallel, pick up an orchestration after compaction, hand the orchestration to a new session, or names gs-orchestrate. Only when the user asks for it."
disable-model-invocation: true
---

# Orchestrate

Run this session as the coordinator for many jobs over hours. The session
dispatches jobs to workers, tracks them in a ledger on disk, checks every
result against live state, and reports to the user. Workers change code. The
coordinating session does not edit application code, and it keeps long logs
and full diffs out of its own context.

This skill keeps the session in order. It does not plan or break down the
goal. When a job needs a plan or a specialized run, hand it to the skill that
owns that work (see **Hand jobs to other skills**). Track the steps below in
the harness's task list if it has one.

## Open the ledger

The ledger is one plain Markdown file. It outlives the context window, so the
session can always rebuild its state from it. Only the coordinating session
writes the ledger. Workers never write it.

The session's machine may not last as long as the session. Amp, for one, can
delete an idle orb and restore only the thread's Git changes and
`.amp/in/orb-backup/` on the next message, so a gitignored or temp file is
gone. When the harness offers a document that outlives the machine, such as an
Amp artifact, keep the ledger there and keep a local copy for shell tools.
People can edit such a document, so read it before each update and pass the
revision you read, so that you never overwrite the user's edits. Otherwise,
when the harness names a folder it restores after a restart, write the ledger
there. Only when it offers neither, pick the path this way:

1. If the user names a path, use it.
2. Otherwise, inside a Git repository, check that the ledger would be
   ignored before you write it:
   `git check-ignore -q .scratch/orchestrate/ledger.md`. When that succeeds,
   create `.scratch/orchestrate/` and use
   `.scratch/orchestrate/<YYYY-MM-DD>-<short-goal>.md`.
3. When the check fails, do not edit `.gitignore` yourself. Write the ledger
   to the system temp directory, such as
   `${TMPDIR:-/tmp}/gs-orchestrate/<repo>-<YYYY-MM-DD>-<short-goal>.md`. Tell
   the user that adding `.scratch/` to `.gitignore`, or running `gs-scratch`
   bootstrap when it is installed, would keep later ledgers in the repository.
4. Outside a repository, use the temp directory path.

Tell the user the exact ledger location, an absolute path or the document's
link, and repeat it in every handoff.
Never stage or commit the ledger.

When a ledger already exists for this goal, resume from it as in **Recover
after compaction or a restart**.

Start the ledger with this shape:

```markdown
# Orchestration: <goal in a few words>

Ledger: <absolute path or document link>
Started: <ISO time> | Repository: <owner/repo or path> | Default branch: <branch>
Integration branch: <branch and head SHA, or none> | Current wave: <number, or none>
Branches shared at: <local, the share remote's name and URL, or origin> | Created for this run: <Amp-hosted project, bundle path, or none>

## Goal and stop condition

- Goal: <one sentence>
- Stop when: <the condition that ends the session>

## Jobs

| Job | Wave | Depends on | Worker ID | Host and harness | Branch | Worktree | Pull request | Status | Last verified |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

## Decisions and standing instructions

- <ISO time> <what the user decided or asked to always or never do>

## Next steps

1. <the next action>
```

A worker ID is whatever lets you find the worker again: a subagent ID, a
thread URL, an orb ID, a cloud agent run URL, or a machine name with a tmux
session. A job's status is one of `queued`, `running`, `reported`, `done`,
`blocked`, `needs input`, `stalled`, or `cleaned`. `reported` means the worker
says it finished and you have not checked yet. `done` means you checked.

## Frame the session

Write the goal and the stop condition in the ledger and show them to the
user. A stop condition is the end of a list of jobs, a number of merged-ready
pull requests, a time box, or a budget. If the request leaves either open,
choose a reasonable value, say what you chose, and continue.

When the user gives a plan that splits the work into waves or phases, copy
each job into the ledger with its wave and the jobs it depends on, in the
plan's order. Giving that plan counts as approval to create an integration
branch, merge verified job branches into it, share it as in **Share branches
without pushing to the code host**, and start each next wave, as in **Run the
plan in waves**. Tell the user the integration branch name, record it in the
ledger, and start without asking for approval. Do not ask for approval
between waves. Still bring `needs input` questions and
blockers to the user.

If the user says not to use an integration branch, follow that, record it as
a standing decision, and stop after each wave and ask how to combine its
branches. If the user asks to approve each wave, follow that, record it as a
standing decision, and wait for that approval before you start each wave.

Record every standing instruction the user gives in the decisions log with a
timestamp as soon as they give it, such as "never touch the billing module" or
"use Opus for workers". Reread the log before you dispatch each job.

Find the default branch with `git symbolic-ref --short
refs/remotes/origin/HEAD`, then `git remote show origin`, then `main`, and
record it in the ledger header.

## Share branches without pushing to the code host

Job branches and the integration branch are working state. Every branch
pushed to `origin` stays on GitHub or the team's code host until someone
deletes it, so share them somewhere else. Before you start the first job,
choose one place by where the workers run, record it in the ledger header as
`Branches shared at`, and tell the user:

1. **Workers on the coordinator's machine**, such as subagents, worktree
   subagents, or tmux sessions on the same machine. Keep every branch local
   and push nothing. Worktrees of one repository share its branches, so the
   coordinator sees a worker's commit as soon as it lands. Record `local`.
2. **Workers in Amp orbs** (Amp only, optional). Share branches through an
   Amp-hosted Git repository created for this run. Create it with Amp's
   project tools, such as `manage_amp` with topic `projects`, operation
   `create`, owner `workspace`, repository mode `amp-hosted`, and a name that
   says it is temporary, such as `orchestrate-<repo>-<short-goal>`. That asks
   the user to approve it. Add it as a remote named `share` with
   `git remote add share <repository URL>`, and record the remote and the
   project under `Created for this run`. Workers still start in the
   repository's own project and add the same remote. Amp's Git credential
   helper signs orbs in to it, so a brief carries no token.
3. **Workers that can reach neither**, such as cloud agents or other machines
   with only `origin` in common. Tell the user before the first push that
   job branches will go to `origin`, which ones, and why. Record that in the
   decisions log, record `origin` as the sharing place, and offer to run
   those jobs locally or in orbs instead.

When workers run in more than one kind of place, use the first place in this
list that all of them reach.

Unless the ledger records `origin` as the sharing place, push to `origin` only
when the user asks, such as for the finished integration branch or for a pull
request. Record each request in the decisions log. A pull request needs its
branch on `origin`, so brief a job to open one only when the user asked for
it.

When the coordinator's machine may be deleted before the session ends, such
as an idle Amp orb, local branches and worktrees go with it. Keep a copy that
outlives it:

- In Amp, push the integration branch and each `done` job branch to the
  `share` remote as soon as they change, even when every worker is local.
  Create the Amp-hosted repository as in the second case when the run has
  none.
- Elsewhere, after each change, write a Git bundle of those branches to the
  folder the harness restores after a restart, with `git bundle create
  <folder>/<short-goal>.bundle <integration branch> <job branches>`. Record
  the bundle path in the ledger. To restore, run
  `git fetch <bundle path> 'refs/heads/*:refs/heads/*'`.

## Hand jobs to other skills

Give a job to the skill that owns that kind of work when it is installed, and
follow that skill's rules instead of these for the job's inner steps. The
ledger gets one row per job and links to any ledger or report that skill
keeps.

**Settle and clean up only when asked** still binds every delegated run and
every worker it starts, even where that skill's own rules say to merge,
close, delete, or remove something. Tell the run to list those items in its
report and leave them in place. The one exception is a scratch worktree the
run created for its own readiness check, which holds no commits.
**Share branches without pushing to the code host** binds them the same way:
name the sharing place in the run's brief, even where that skill's own rules
say to push.

- Many small, independent changes that each prove themselves: `gs-swarm`.
- A batch of open pull requests to sort for merging: `gs-triage-prs`.
- A production review of one change: `gs-review`.
- A cross-model review or a second opinion: `gs-council`.
- OpenSpec tickets: `gs-openspec-implement-tickets`.
- A status summary for the user: `gs-status-report`.

These skills start only when the user asks for them, so do not start them
yourself. Find each skill's installed `SKILL.md` in the harness's installed
skills, then in the project and user skill directories, and read it instead of
starting it. Run it in a worker when it can run alone, and name the skill in
the worker's brief. When a skill is not installed, treat the job as an
ordinary worker job.

## Brief each worker

Start each worker with the harness's subagent tools. A worker can be a
subagent, a worktree subagent, an Amp orb, a T3 Code thread, a cloud agent, or
a session on another machine, whichever the harness reaches. Use the models
the user names for workers, otherwise the strongest the harness reaches,
otherwise the session's model.

Give every worker its own branch and its own worktree or machine. Never let
two workers share a working tree. Some subagent tools, such as Amp's, run in
the coordinator's own checkout. Use those only for read-only jobs, or for one
writer at a time. Give jobs that change code in parallel their own checkout: a
separate thread on its own machine, such as an Amp orb, or a worktree.

A worker on another machine sees none of the coordinator's local commits or
branches. Push its base branch to the sharing place first, or name a base that
already exists there, such as the default branch on `origin`.

A worker has not seen this session, so each brief stands alone:

- The goal of the job in one sentence, and why it matters.
- Its scope: the files, modules, or pull requests it may touch, and what it
  must leave alone, including the standing instructions that apply.
- The base branch, which is the integration branch in a wave plan, and where
  to get it: the local branch, or the commands to fetch it, such as
  `git remote add share <URL>` and `git fetch share <base>`.
- The job's own branch, and where to put the result: commit it locally and
  push nothing, or push the branch to the sharing place, such as `share`.
- Whether to open a pull request. Say yes only when the user asked for one,
  and tell it to pass the body to `gh` from a file outside the repository.
- The checks that prove the job is done.
- That it must never merge, close, or delete anything, never push to the
  default branch or the integration branch, and never push anywhere its brief
  does not name.
- The report contract below, and where to send the report when the harness
  does not return it automatically, such as this thread's ID.

Every worker ends with a report of at most six lines. The first line is one
status: `DONE`, `BLOCKED`, or `NEEDS INPUT`. The other lines give links and
numbers only: the branch, the head commit SHA, the pull request URL, the checks
it ran with pass and fail counts, the artifact paths, and what it could not
verify. A `BLOCKED` or `NEEDS INPUT` line names the one thing in the way. No
worker pastes logs or diffs into its report. It names the file or the link
that holds them.

Add each job to the ledger as `running` with its worker ID before you
continue.

## Monitor and reconcile

Drain results as they arrive. For each report, update the job's row to
`reported`, `blocked`, or `needs input` right away, then verify it as in
**Verify before you mark a job done**. Bring each `needs input` question to the
user, and record the answer in the decisions log before you send it back.

Workers finish without reporting, stop partway, or lose their reply. So
reconcile every open job against live state:

- after each batch of results you drain,
- before every report to the user,
- before a handoff,
- right after compaction or a restart,
- and when a job stays quiet longer than its work should take.

To reconcile a job, check what actually exists, with short commands:

- The branch, in the place the ledger records as `Branches shared at`. For a
  local branch, `git rev-parse <branch>` gives the head SHA and
  `git log --oneline <default>..<branch>` its commits. For a remote, use
  `git ls-remote <remote> <branch>`, then `git fetch <remote> <branch>` and
  `git log --oneline <default>..<remote>/<branch>`. Also check `origin` for a
  branch the user asked to push there.
- The pull request: `gh pr view <number> --json
  state,headRefOid,isDraft,mergeable,statusCheckRollup` or the host's
  equivalent.
- The worker: its status in the harness's subagent, thread, orb, or cloud
  agent tools, or its tmux session or process on another machine.

Update the job's status and set its `Last verified` time. A job whose branch
moved or whose pull request opened without a report becomes `reported`. A job
with no new commit and no worker activity for twice its expected time becomes
`stalled`. Read its latest output and branch before you decide what to do,
then retry it once with what went wrong added to the brief, or ask the user.

Prefer the harness's event subscriptions or wait tools to polling. When it can
schedule a later check, schedule the next reconcile instead of sleeping in a
loop.

## Verify before you mark a job done

A worker's word is a claim. Mark a job `done` only after you see, in live
state, each deliverable its brief asked for. Check only what the brief asked
for, and never ask a worker for a commit or pull request its brief did not
call for.

- When the brief asked for a commit, the SHA the worker reported is the head
  of its branch in the place the brief named: the local branch, or the branch
  on that remote.
- When the brief asked for a pull request, it exists, is open or in the state
  the brief asked for, and its head SHA matches that commit.
- The checks the brief named have passed on that commit, or the worker's
  report links to where they ran.
- Every artifact or report the worker named exists at its path or link, such
  as a review, a triage table, or another skill's ledger.

When any of these fails, keep the job `reported`, write down what is missing,
and ask the worker to fix it or tell the user.

## Run the plan in waves

When the user gives a plan with waves, run it through an integration branch
unless the user said not to. Each wave builds on the one before it:

1. Create the integration branch, such as `orchestrate/<short-goal>`, from the
   default branch, unless the user names one. Never use the default branch.
   Tell the user the integration branch name, and record it in the ledger.
2. Share the integration branch in the place the ledger names: keep it local,
   or push it to the remote the ledger names. Push it to `origin` only when
   the ledger records `origin` as the sharing place or the user asked. Record
   its head SHA in the ledger. A worker on another machine sees only what you
   shared.
3. Start each job in the current wave whose dependencies are all `done`, from
   the integration branch's head. Leave every other job `queued`. Never start
   a job whose dependency is only `reported`.
4. When every job in the wave is `done`, fetch the job branches from the
   sharing place when they are not local, then merge
   each one into the integration branch with `git merge --no-ff`, in the
   plan's order. Run the repository's checks on the result, and read only
   their summary.
5. When a merge conflicts, run `git merge --abort`. When a check fails, leave
   the merges in place. Either way, you write no code yourself. Start a fix job
   in the same wave, based on the integration branch, with the conflict or the
   failing check in its brief, and merge its branch when it is `done`.
6. When the checks pass, share the integration branch as in step 2, update
   the bundle when the ledger records one, record the wave as
   finished with the new head SHA, and start the next wave without asking for
   approval. If the user asked to approve each wave, wait for that approval
   before the next wave.

After the last wave, the integration branch holds the whole plan. Report it
with its checks, and offer it to settle as in **Settle and clean up only when
asked**, such as pushing it to `origin` or opening a pull request from it.

## Settle and clean up only when asked

Never merge or close a pull request, delete a branch, remove a worktree,
archive an orb, or stop or close a thread or agent on your own, even after you
verify the work is shared. The one exception is a wave plan's integration
branch: merge `done` job branches into it and share it, as in **Run the plan
in waves**, unless the user said not to use one. Never merge it into the
default branch, push it to `origin` only as step 2 of that section allows,
and never delete the job branches after merging them.

Cleanup includes the shared copies: job and integration branches on the
`share` remote or on `origin`, the Amp-hosted project created for the run, and
any bundle the ledger records. Never delete or archive any of them on your
own. List them with the rest, and ask.

When jobs are `done`, list what is ready to settle in one table, and ask the
user which items to act on and how:

| Job | Pull request | Branch | Shared at | Worktree | Worker | Ready to |
| --- | --- | --- | --- | --- | --- | --- |

Add a row for each thing the run created to share branches, such as the
Amp-hosted project or a bundle.

To decide which pull requests to merge and in what order, point the user to
`gs-triage-prs` when it is installed. Act only on the items the user names,
only with the action they name. Record the approval in the decisions log, and
mark each item `cleaned` when it is done.

## Keep the context lean

The coordinating session's context has to last for hours. Keep it for
decisions and state.

- Read summaries: `git diff --stat`, `gh pr checks`, and the last lines of a
  log with `tail -n 40`. Do not read full diffs or full logs.
- When a question needs a long read, hand it to a worker or subagent with the
  exact question, and ask for the answer with file paths and line numbers.
- Write state to the ledger as soon as it changes, and keep links in the
  ledger instead of pasted text.

When the harness has no subagent tools, run jobs one at a time in this
session. Tell the user that jobs will not run in parallel. Send each job's long
output to a file and read only its summary.

## Recover after compaction or a restart

Right after compaction, a restart, or a new session resuming this work, take
no other action until these steps are done:

1. Read the ledger. If you lost its location, look in the harness's durable
   documents, in the folder it restores after a restart, in
   `.scratch/orchestrate/`, and in `${TMPDIR:-/tmp}/gs-orchestrate/`. Ask the
   user when more than one ledger could match.
2. Reread the goal, the stop condition, and the decisions log.
3. Read `Branches shared at` and `Created for this run`. When the machine
   was replaced and local branches are gone, fetch them back from the `share`
   remote or the bundle the ledger records.
4. Reconcile every job that is not `done` or `cleaned` against live state, in
   the place the ledger names. In a wave plan, also check that the
   integration branch's head there matches the ledger, and finish or abort
   any merge left in progress.
5. Tell the user in a few lines what changed since the ledger's last update,
   then continue from the ledger's next steps.

## Hand off to a fresh session

Rotate to a fresh session when the context runs long, when the user asks, or
when the session must end before the stop condition holds.

1. Reconcile every open job.
2. Rewrite the ledger's next steps so a new session could act on the first one
   without reading this conversation.
3. Give the user a status summary. When `gs-status-report` is installed, read
   its `SKILL.md` and follow it. Without it, write a short text diagram of the
   jobs and their states, then what remains and what is blocked.
4. Give the user a handoff note to start the next session with. It names the
   skill, the ledger location, where branches are shared, the open jobs with
   their worker IDs, the standing decisions that still apply, and the next
   step. For example: "Use `gs-orchestrate` and resume from
   `<ledger location>`. Branches are shared at <local or remote URL>. Open
   jobs: <job> on <worker ID>. Next: <step>." A new session on another
   machine sees no local branches, so push them to `share`, or write the
   bundle, before you hand off.
5. Workers still send reports to this session. Once the new session exists,
   send each open worker its ID as the new reply address, and record the
   change in the ledger. The new session reconciles any worker that could not
   be reached from live state.
