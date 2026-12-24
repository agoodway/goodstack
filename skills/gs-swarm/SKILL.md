---
name: gs-swarm
description: "Run many small, independent changes in parallel, one worker per item in its own branch and worktree, whether the items come from a hunt through the codebase or from a known list, and stop when each worker has proved its change and committed it on a local branch. Use when the user says 'swarm this', asks for a swarm, wants many parallel agents to hunt for wins such as speedups, size cuts, flaky tests, dead exports, or lint debt, wants a list of independent migrations or file-level fixes done in parallel, runs /gs-swarm, or names gs-swarm. Only when the user asks for a swarm."
disable-model-invocation: true
---

# Swarm

Run many small changes that do not depend on each other, all at once. The
items come from a hunt through the codebase or from a list the user gives.
Start one worker per item, let each worker prove its own change and commit
it on its own local branch, and stop there. Track the phases (Frame,
Readiness, Queue, Run, Hand off) in the harness's task list if it has one.

The orchestrator is you. You find or queue the items, start workers, keep the
ledger, and report the results. Workers change code. You do not.

## Refuse work that is not a swarm

A swarm pays off only when the work splits into pieces that each stand alone
and each prove themselves. A known list of such items qualifies, such as a
dozen independent API migrations, lint cleanups, or fixes that each touch
their own files. Stop and say why, naming the better path, when the request
is any of these:

- One big feature or one hard bug. Work on it directly, or use `gs-arena`
  when it is installed to compare several attempts at the same task.
- Planning or design. A swarm needs a check that says yes or no, and a plan
  has none.
- Tightly coupled work, where items share files, build on each other, or
  only work together. Work through it in order, or use
  `gs-openspec-implement-tickets` when it is installed and the items are
  OpenSpec changes.
- A repository where a worker cannot validate its own change, because the
  build, the tests, or the proof command does not run, or needs a person to
  judge.
- A harness with no subagent tools. Workers started in one session share one
  context, so they are not independent.

## Frame

Write three things down before you queue any item, and show them to the
user:

1. The goal, in one sentence, such as "cut cold start time", "remove dead
   exports", or "move every caller off the v1 client".
2. The proof, with the command that produces it. A proof is one of two kinds:
   - A measurable metric, such as run time, bundle size, or memory. The
     command prints a number, and a change wins when it moves the number by
     more than the noise you record in readiness.
   - A deterministic check, such as a lint rule, a dead export finder, a
     flaky test rerun, an API migration search, or a type check. The command
     fails, warns, or reports a count before the change, and passes or
     reports a lower count after it.
   Every proof also keeps the existing checks green.
3. The stop condition: the end of the user's list, a number of wins, a time
   box, a budget, or the point where a hunt stops turning up new items.

If the user's request leaves any of the three open, choose a reasonable value,
say what you chose, and continue.

## Check readiness

Prove that a worker could validate its own change before you start any.

1. Find the default branch with `git symbolic-ref --short
   refs/remotes/origin/HEAD`, or with `git remote show origin` when that
   fails, or use `main` when both fail.
2. Create a fresh worktree from the latest default branch with `git worktree
   add`, outside the main checkout.
3. In it, install dependencies, build, run the existing checks, and run the
   proof command. Each must finish without a person judging the result.
4. For a measurable metric, run the proof command twice and record the
   baseline and how far it moves between the runs. A change smaller than that
   noise is not a win. For a deterministic check, record its failures,
   warnings, or count, and confirm that it gives the same result on a second
   run.
5. Remove the worktree.

If the build, the checks, or the proof command fail to run or need a person,
stop and tell the user what to fix first. Do not start workers against a red
baseline. A deterministic check that fails is fine when its failures are the
work itself, such as the lint warnings a swarm will clear.

## Queue the items

For a hunt, search the code for items that fit the goal: profile, read,
grep, run the linter, or read the proof command's report. For a known list,
take the user's items as given. Write each item as one sentence naming the
files it touches and the result you expect from the proof. Drop or split an
item that overlaps another one's files, and tell the user when an item from
their list cannot stand alone.

Do not pick a worker count up front. The number of items sets it, and the
machine limits how many run at once. Before you start each batch, check free
CPU cores and memory, and keep enough headroom that the builds and proof runs
in each worker stay fast and stable. When a worker finishes, start the next
item. During a hunt, keep searching while workers run, and add new items to
the queue until the stop condition holds.

## Run the workers

Start each worker with the harness's subagent tools. Each worker runs in one
of these, whichever the harness offers:

- a worktree subagent the harness creates,
- an Amp orb, or a T3 Code thread,
- or a subagent you point at a worktree you created with `git worktree add`.

Every worker runs on the same model family as you, so a later review by other
model families stays independent of the authors. Give each worker its own
branch and its own worktree, and isolate everything the workers could collide
on: dev server ports, build caches, test databases, and temp directories.
Never let two workers share a working tree.

Give each worker this brief, filled in:

- The goal, the proof command and its kind, the baseline (and its noise for a
  metric), and the existing checks to keep green.
- Its one item, and the files it may touch.
- Run the proof before the change and after it, on the same machine and the
  same way, and keep both results: two numbers for a metric, or the failing
  output or count and then the clean run for a deterministic check.
- Keep the change as small as the item allows. Add no unrelated cleanup.
- Commit the change locally on its own branch. Do not push the branch, and
  do not open a pull request.
- Never merge, and never push.
- End with one status line: `DONE` with the branch name, the commit SHA, the
  worktree path, and the proof, `NO WIN` with what it tried and the results,
  or `BLOCKED` with what stopped it.

## Keep the ledger

Keep a ledger file outside the repository, such as in the system temp
directory, and write it yourself. Workers never write it. Give each item one
row: the item, the worker, its branch, commit SHA, and worktree, its ports,
its status, and the before and after proof.

- Drain results as they arrive. Update the row, then start the next item, so
  the machine stays busy.
- Check on a worker that goes quiet for longer than a build and a proof run
  should take. Read its output and its branch before you decide it is stuck.
- When a worker fails or reports `BLOCKED`, look at its branch for commits it
  already made. Retry it once, from that work when it is sound, with what
  went wrong added to the brief. After a second failure, mark it `BLOCKED`
  and move on.
- When two branches edit the same lines or the same behavior, mark both in
  the ledger as overlapping, and say which one to merge first.
- Keep each worktree until the user chooses what to do with that branch.
  The `DONE` report names the worktree path so the user can inspect the
  change there.

## Hand off

When the stop condition holds and the last worker has reported, return one
table of the `DONE` branches, in the order you would merge them:

| Branch | Commit | Worktree | Item | Proof before | Proof after | Checks | Overlaps |
| --- | --- | --- | --- | --- | --- | --- | --- |

Below it, list the `NO WIN` and `BLOCKED` items in one line each, with the
reason.

Then offer these next steps, and wait for the user to choose:

- Merge the selected worker branches locally into an integration branch.
  Create that branch from the default branch when it does not exist, or
  update it when the user names an existing one. After the merges, re-run
  the repository's verification checks and report the result.
- Push the selected branches and open pull requests only when the user
  explicitly asks. Pass each pull request description to `gh` from a file
  outside the repository, and put the worker's before and after proof in
  it. Mention that the same proof can also go in a `verification-report`
  GitHub pull request artifact on each pull request, tied to the worker's
  commit, and publish one only when the user asks for it. Artifacts are a
  GitHub.com public preview, so the description keeps the proof either
  way. Follow the artifact rules in `gs-pr-comment` when it is installed.
  Without it, ask before you install `github/gh-pr-artifact`, and never
  delete an artifact. If they later want to triage that batch of pull
  requests, point them to `gs-triage-prs` when it is installed.
- Leave the branches and worktrees as they are, or clean up the ones the
  user no longer wants. Ask before you delete any unmerged work.

Remind the user that a swarm lands many changes at once, so the changes
should go out behind a safety net: feature flags, a gradual rollout, or a
nightly or canary channel first.

Merge, push, close, or delete nothing, including branches and worktrees,
until the user names which ones to act on.

Then offer one optional next step: a fresh pass led by a different model
family, which finds what this family missed.
