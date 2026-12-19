---
name: gs-swarm
description: "Run an open-ended hunt for many small, independent improvements with one worker per candidate, each proving its win and opening its own pull request, then score, vet, and sort the pull requests into ship, fix, hold, and drop. Use when the user says 'swarm this', asks for a swarm, wants many parallel agents to hunt for wins such as speedups, size cuts, flaky tests, or lint debt, wants a batch of agent pull requests triaged, runs /gs-swarm, or names gs-swarm. Only when the user asks for a swarm."
disable-model-invocation: true
---

# Swarm

Hunt a codebase for many small wins that do not depend on each other. Start
one worker per candidate, let each worker prove its own win and open its own
pull request, then sweep the pull requests and sort them for the user. Track
the phases (Frame, Readiness, Hunt, Run, Sweep, Hand off) in the harness's
task list if it has one.

The orchestrator is you. You find candidates, start workers, keep the ledger,
and sort the results. Workers change code. You do not.

When the user hands you pull requests that already exist, such as a batch
from an earlier swarm, and asks only to triage them, skip Frame, Readiness,
Hunt, and Run. Treat each pull request the user names as `DONE`, read its
description for the claimed win and numbers, and go straight to Sweep and
Hand off.

## Refuse work that is not a swarm

A swarm pays off only when the work splits into many pieces that each stand
alone and each prove themselves. Stop and say why, naming the better path,
when the request is any of these:

- One big feature or one hard bug. Work on it directly, or use `gs-arena`
  when it is installed to compare several attempts at the same task.
- Planning or design. A swarm needs a check that says yes or no, and a plan
  has none.
- A known list of tickets. Use `gs-openspec-implement-tickets` when it is
  installed, or work through the list in order.
- A repository where a worker cannot validate its own change, because the
  build, the tests, or the metric does not run, or needs a person to judge.
- A harness with no subagent tools. Workers started in one session share one
  context, so they are not independent.

## Frame

Write three things down before you look for candidates, and show them to the
user:

1. The goal of the hunt, in one sentence, such as "cut cold start time" or
   "remove dead exports".
2. The metric or check that proves a win, and the command that measures it.
   A win is a change that moves the metric and keeps every existing check
   green.
3. The stop condition: a number of wins, a time box, a budget, or the point
   where new candidates stop turning up.

If the user's request leaves any of the three open, choose a reasonable value,
say what you chose, and continue.

## Check readiness

Prove that a worker could validate its own work before you start any.

1. Find the default branch with `git symbolic-ref --short
   refs/remotes/origin/HEAD`, or with `git remote show origin` when that
   fails, or use `main` when both fail.
2. Create a fresh worktree from the latest default branch with `git worktree
   add`, outside the main checkout.
3. In it, install dependencies, build, run the checks, and run the metric
   command twice. Record the baseline and how far it moves between the two
   runs. A win smaller than that noise is not a win.
4. Remove the worktree.

If the build, the checks, or the metric fail or need a person, stop and tell
the user what to fix first. Do not start workers against a red baseline.

## Hunt

Search the code for candidates that fit the goal: profile, read, grep, run the
linter, or read the metric's report. Write each candidate as one sentence
naming the files it touches and the win you expect. Drop a candidate that
overlaps another one's files unless you can split the edits cleanly.

Do not pick a worker count up front. The number of candidates sets it, and
the machine limits how many run at once. Before you start each batch, check
free CPU cores and memory, and keep enough headroom that the builds and
metric runs in each worker stay fast and stable. When a worker finishes,
start the next candidate. Keep hunting while workers run, and add new
candidates to the queue until the stop condition holds.

## Run the workers

Start each worker with the harness's subagent tools. Each worker runs in one
of these, whichever the harness offers:

- a worktree subagent the harness creates,
- an Amp orb, or a T3 Code thread,
- or a subagent you point at a worktree you created with `git worktree add`.

Every worker runs on the same model family as you, so the vetting models in
the sweep stay independent of the authors. Give each worker its own branch
and its own worktree, and isolate everything the workers could collide on:
dev server ports, build caches, test databases, and temp directories. Never
let two workers share a working tree.

Give each worker this brief, filled in:

- The goal, the metric command, the baseline and its noise, and the checks
  to keep green.
- Its one candidate, and the files it may touch.
- Measure before the change and after it on the same machine, the same way,
  and keep both numbers.
- Keep the change as small as the win allows. Add no unrelated cleanup.
- Commit, push the branch, and open a pull request against the default branch
  that is ready to merge, not a draft. Its description states the win with
  the before and after numbers, the checks that ran, and what could break.
  Pass the description to `gh` from a file outside the repository.
- Never merge, never close another pull request, and never push to the
  default branch.
- End with one status line: `DONE` with the pull request URL and the numbers,
  `NO WIN` with what it tried and the measurements, or `BLOCKED` with what
  stopped it.

When the harness has no way to open a pull request for a worker, have the
worker push its branch and report the branch name in place of the URL.

## Keep the ledger

Keep a ledger file outside the repository, such as in the system temp
directory, and write it yourself. Workers never write it. Give each candidate
one row: the candidate, the worker, its branch and worktree, its ports, its
status, the pull request URL, and the before and after numbers.

- Drain results as they arrive. Update the row, then start the next
  candidate, so the machine stays busy.
- Check on a worker that goes quiet for longer than a build and a metric run
  should take. Read its output and its branch before you decide it is stuck.
- When a worker fails or reports `BLOCKED`, look at its branch for commits it
  already pushed. Retry it once, from that work when it is sound, with what
  went wrong added to the brief. After a second failure, mark it `BLOCKED`
  and move on.
- When two pull requests edit the same lines or the same behavior, mark both
  in the ledger. Consolidate them into one pull request when the wins stack,
  or keep the stronger one and flag the other for the sweep.
- Remove each worktree once its worker has pushed and reported.

## Sweep the pull requests

When the stop condition holds and the last worker has reported, review every
`DONE` pull request.

Score two things separately for each one, on a scale of 1 to 5:

- Win size: how much the metric moved, compared with the noise, and how much
  a user or the team would notice.
- Shipping risk: what the change touches, how far its effects reach outside
  the diff, and how well the checks cover that path. Green CI alone does not
  make a pull request low risk, because the checks may never run the changed
  path.

Then ask models from other model families than yours to vet each pull
request with three questions:

1. Is the win meaningful?
2. What are the risks of merging it now?
3. Is the complexity it adds worth the win?

Use `gs-council` when it is installed. It starts only when the user asks, so
find its installed `SKILL.md` in the harness's installed skills, then in the
project and user skill directories, read it, and follow it to choose and
start the reviewers, with these three questions as the request. Use only its
review: keep the reviewers read-only, and skip its steps that fix code,
request fresh rounds, or edit the pull request description, because a sweep
reports changes in the `fix` bucket and makes none. Without it, use the harness's subagent tools to
start one read-only reviewer per model family directly, in parallel, with the
pull request's diff, its description, and the three questions. Choose the
models in this order: the models the user names, otherwise the strongest
model of each other family the harness reaches. If the user names a reviewer
model the harness cannot reach, report it and do not swap in another. If the
harness reaches only your own model family, say so in the results, and run
the vetting on that family as a weaker check.

Sort each pull request into one bucket:

- `ship`: a real win, low risk, and the reviewers agree.
- `fix`: a real win with a problem a small change would solve. Name the
  change.
- `hold`: a real win with risk too high to merge now, or one that needs a
  person's judgment. Say what would settle it.
- `drop`: the win is within the noise, the complexity outweighs it, or a
  reviewer found a defect the win does not justify.

Flag every pull request that overlaps another, and say which to merge first.

## Hand off

Return one table, sorted by bucket in the order ship, fix, hold, drop, and by
win size within each bucket:

| Bucket | Pull request | Win | Win size | Risk | Overlaps | Reviewers | Note |
| --- | --- | --- | --- | --- | --- | --- | --- |

Below it, list the `NO WIN` and `BLOCKED` candidates in one line each, and
say which model families vetted the pull requests, or that only one was
reachable.

Remind the user that a swarm lands many changes at once, so the changes
should go out behind a safety net: feature flags, a gradual rollout, or a
nightly or canary channel first.

Merge, close, or delete nothing, including pull requests, branches, and
worktrees with unpushed work, until the user names which ones to act on.

Then offer one optional next step: a fresh pass led by a different model
family, which finds the wins this family missed.
