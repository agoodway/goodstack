---
name: gs-orchestrate
description: "Keep one long-lived session coordinating many jobs across subagents, Amp orbs, T3 Code threads, cloud agents, or other machines: a Markdown ledger on disk, self-contained worker briefs with terse reports, a loop that reconciles every open job against live branches, pull requests, and threads, a plan's waves run through an integration branch, work branches kept local or moved between Amp orbs as Git bundles instead of pushed to GitHub, recovery after compaction or a restart, and a handoff to a fresh session, with every cleanup asked first. Use when the user asks to orchestrate, run this session as the orchestrator or coordinator, keep track of many agents or threads, dispatch and monitor work across workers, run an implementation plan's waves or phases in parallel, pick up an orchestration after compaction, hand the orchestration to a new session, or names gs-orchestrate. Only when the user asks for it."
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

The session's machine may not last as long as the session. Amp, for one,
replaces an orb when it is idle for 7 days or when someone changes its size or
provider, and restores only the thread's Git changes and `.amp/in/orb-backup/`,
so a gitignored or temp file is gone. When the harness offers a document that outlives the machine, such as an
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
Branches shared by: <local, bundles, origin (Amp-hosted), or origin> | Durable copy: <bundle path, origin, or none>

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
between waves. Still bring `needs input` questions and blockers to the user.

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
pushed to GitHub or the team's code host stays there until someone deletes
it, so share them another way. Never create another repository or project to
hold them. Before you start the first job, choose one way by where the
workers run, record it in the ledger header as `Branches shared by`, and tell
the user:

1. **Workers on the coordinator's machine**, such as subagents, worktree
   subagents, or tmux sessions on the same machine. Keep every branch local
   and push nothing. Worktrees of one repository share its branches, so the
   coordinator sees a worker's commit as soon as it lands. Record `local`.
2. **Workers in Amp orbs** (Amp only, optional). Start each worker as a
   thread in the project this session runs in. Which way to share depends on
   where that project's repository lives. Run `git remote get-url origin`:
   - A URL that starts with `https://ampcode.com/@` means Amp hosts the
     repository, so `origin` is not GitHub or the team's code host. Workers
     push their job branches to `origin`, and you push the integration
     branch there. No bundles are needed. Record `origin (Amp-hosted)`.
   - Any other URL, such as `https://github.com/...`, means `origin` is the
     code host. Keep branches local on each orb and move commits between
     orbs as Git bundles, as in **Move commits as bundles**. Record
     `bundles`.
3. **Workers that reach only `origin`**, such as cloud agents or other
   machines outside Amp. Tell the user before the first push that job
   branches will go to `origin`, which ones, and why. Record that in the
   decisions log, record `origin` as the way branches are shared, and offer
   to run those jobs locally or in orbs instead.

When workers run in more than one kind of place, use the first way in this
list that all of them reach.

Sharing by `origin` means either `origin (Amp-hosted)` or `origin` in the
ledger, here and below. Unless the ledger shares branches by `origin`, push to
`origin` only when the user asks, such as for the finished integration branch or for a pull request.
Record each request in the decisions log. A pull request needs its branch on
`origin`, so brief a job to open one only when the user asked for it.

### Move commits as bundles

Amp's thread file transfer tools move files between two threads'
workspaces: `upload_thread_file` sends one file of up to 4 MiB, and
`download_thread_file` fetches one. A Git bundle carries commits in one
file. Leave out the commits both sides already have, so the bundle stays
small: name them after `--not`.

- **A worker's result.** The worker commits on its job branch and pushes
  nothing. It writes `git bundle create <file> <job branch> --not <base SHA>`
  and uploads the file into your workspace, such as
  `.amp/in/orb-backup/<job>.bundle`. Its report names that path and the head
  SHA. You run `git bundle verify <file>`, then
  `git fetch <file> <job branch>:<job branch>`, and check that
  `git rev-parse <job branch>` matches the reported SHA.
- **A base or integration branch for a worker.** When the worker's base is
  already on `origin`, such as the default branch, the worker fetches it from
  there. Otherwise, write `git bundle create <file> <branch> --not
  origin/<default> <commits the worker already has>`, start the worker with a
  brief that says to wait for it, upload the file into the worker's
  workspace, and message the worker the path and the head SHA. The worker
  runs `git bundle verify` and `git fetch` the same way and checks the SHA.
- When `git bundle verify` reports a missing commit, the receiver lacks a
  commit the bundle leaves out. Write a new bundle that leaves out fewer
  commits.
- When a bundle is over 4 MiB, first leave out more commits both sides have,
  such as the worker's base or the last integration head it fetched. When it
  is still too big, tell the user and offer the choices that exist: run that
  job on the coordinator's machine, where it needs no transfer, or approve a
  push of that branch to `origin`.

### Keep a copy that outlives the coordinator's machine

The coordinator's machine may be replaced before the session ends. Amp, for
one, replaces an orb after 7 days without use, and also when someone changes
its size or provider. Its docs say the new orb gets back the thread's Git
changes, with unpushed commits returned as uncommitted edits, and, on Amp's
built-in orbs, the files in `.amp/in/orb-backup/`. It never stores that folder
from a self-hosted orb. Local branches may come back too, but do not count on
it: after a replacement, check which branches exist before you use them.

- When the ledger shares branches by `origin`, including
  `origin (Amp-hosted)`, `origin` already holds them.
- Otherwise, after each merge into the integration branch and each job marked
  `done`, write `git bundle create <folder>/<short-goal>.bundle <integration
  branch> <done job branches> --not origin/<default>`. In Amp, the folder is
  `.amp/in/orb-backup/`. Elsewhere, it is the folder the harness restores
  after a restart. When there is no such folder, such as on a self-hosted
  orb, tell the user that the branches live only on this machine.
- Record the bundle path in the ledger header as `Durable copy`.

To restore, use only the bundle at the ledger's `Durable copy` path, never an
older per-job bundle in the same folder. Run `git fetch origin <default>` and
`git bundle verify <bundle>`, then list its branches with
`git bundle list-heads <bundle>`. For each branch it lists, compare it with
`git rev-parse --verify --quiet refs/heads/<branch>`:

- Missing locally: restore that branch alone, with
  `git fetch <bundle> refs/heads/<branch>:refs/heads/<branch>`.
- The same SHA: leave it.
- A different SHA: never force over it. Fetch the bundle's copy aside with
  `git fetch <bundle> refs/heads/<branch>:refs/restore/<branch>`, compare with
  `git log --oneline --left-right <branch>...refs/restore/<branch>`, and check
  the head SHA in the ledger. When only the local side has commits, keep the
  local branch. When only the bundle has commits, fast-forward it with
  `git fetch <bundle> refs/heads/<branch>:refs/heads/<branch>`, which
  refuses anything but a fast-forward. When both sides have commits, the
  branches have diverged, so ask the user. Delete the aside copy afterwards
  with `git update-ref -d refs/restore/<branch>`.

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
name the way branches are shared in the run's brief, even where that skill's
own rules say to push.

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
branches. Name a base that already exists on `origin`, such as the default
branch, or send the worker its base as in **Move commits as bundles**.

A worker has not seen this session, so each brief stands alone:

- The goal of the job in one sentence, and why it matters.
- Its scope: the files, modules, or pull requests it may touch, and what it
  must leave alone, including the standing instructions that apply.
- The base branch, which is the integration branch in a wave plan, and where
  to get it: the local branch, `git fetch origin <base>`, or the bundle you
  will upload into its workspace, with the path and head SHA.
- The job's own branch, and where to put the result: commit it locally and
  push nothing, push it to `origin` when the ledger shares branches by
  `origin`, or write a bundle of it and upload it into your workspace, as in
  **Move commits as bundles**, with your thread ID.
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

- The branch, the way the ledger's `Branches shared by` says. For a local
  branch, or one fetched from a worker's bundle, `git rev-parse <branch>`
  gives the head SHA and `git log --oneline <default>..<branch>` its commits.
  A job shared by bundles has nothing to check until its bundle arrives, so
  check the worker instead. For `origin`, use `git ls-remote origin <branch>`,
  then `git fetch origin <branch>` and
  `git log --oneline <default>..origin/<branch>`. Also check `origin` for a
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
  of its branch where the brief put it: the local branch, the branch fetched
  from its bundle after `git bundle verify` passed, or the branch on
  `origin`.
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
2. Share the integration branch the way the ledger names: keep it local,
   send each worker a bundle of it as the worker starts, or push it to
   `origin` when the ledger shares branches by `origin`, including
   `origin (Amp-hosted)`. Push it to `origin`
   otherwise only when the user asked. Record its head SHA in the ledger. A
   worker on another machine sees only what you shared.
3. Start each job in the current wave whose dependencies are all `done`, from
   the integration branch's head. Leave every other job `queued`. Never start
   a job whose dependency is only `reported`.
4. When every job in the wave is `done`, fetch the job branches from
   `origin` or from their bundles when they are not local, then merge
   each one into the integration branch with `git merge --no-ff`, in the
   plan's order. Run the repository's checks on the result, and read only
   their summary.
5. When a merge conflicts, run `git merge --abort`. When a check fails, leave
   the merges in place. Either way, you write no code yourself. Start a fix job
   in the same wave, based on the integration branch, with the conflict or the
   failing check in its brief, and merge its branch when it is `done`.
6. When the checks pass, share the integration branch as in step 2, update
   the durable copy, record the wave as finished with the new head SHA, and
   start the next wave without asking for approval. If the user asked to approve each wave, wait for that approval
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

Cleanup includes the shared copies: job and integration branches on
`origin`, the bundles in your workspace and in each worker's, and the durable
copy the ledger records. Never delete any of them on your own. List them with
the rest, and ask.

When jobs are `done`, list what is ready to settle in one table, and ask the
user which items to act on and how:

| Job | Pull request | Branch | Shared by | Worktree | Worker | Ready to |
| --- | --- | --- | --- | --- | --- | --- |

Add a row for the durable copy when the ledger records a bundle.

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
3. Read `Branches shared by` and `Durable copy`. When the machine may have
   been replaced, check which local branches exist. Restore only the missing
   ones from the `Durable copy` bundle, and settle any branch at a different
   SHA, as in **Keep a copy that outlives the coordinator's machine**, or
   fetch them from `origin` when the ledger shares branches there.
4. Reconcile every job that is not `done` or `cleaned` against live state,
   the way the ledger names. In a wave plan, also check that the integration
   branch's head matches the ledger, and finish or abort any merge left in
   progress.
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
   `<ledger location>`. Branches are shared by <way>, with the durable copy
   at <path or origin>. Open jobs: <job> on <worker ID>. Next: <step>." A new
   session on another machine sees no local branches, so update the durable
   copy and, in Amp, upload it into the new session's workspace, or name the
   branches on `origin` when the ledger shares them there.
5. Workers still send reports to this session. Once the new session exists,
   send each open worker its ID as the new reply address and, when branches
   are shared by bundles, as the thread to upload bundles to. Record the
   change in the ledger. The new session reconciles any worker that could not
   be reached from live state.
