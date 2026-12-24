---
name: gs-triage-prs
description: "Triage a batch of open pull requests: snapshot each one, find overlaps and a merge order, score value and shipping risk, have other model families vet each one read-only, and sort them into ship, fix, hold, and drop without merging anything. Use when the user asks to triage PRs, vet or sort a batch of pull requests, work through the PR queue, decide which pull requests to merge from agents, Dependabot, or another parallel run, including ones opened when they asked gs-swarm to push and open them, or names gs-triage-prs. Only when the user asks for it."
disable-model-invocation: true
---

# Triage pull requests

Sort a batch of open pull requests so the user knows which to merge now,
which need a small fix, which need a decision, and which to close. The batch
can come from anywhere: any parallel run that opened pull requests,
including ones opened when the user asked `gs-swarm` to push and open them,
cloud agents, Amp orbs, Dependabot, or a team's review queue.

This skill reads and reports. Do not merge, close, approve, comment on,
label, edit, rebase, or delete any pull request or branch, do not publish,
edit, or delete a pull request artifact, and do not push,
until the user names which pull requests to act on and what to do.

For a single pull request, suggest `gs-review` for a production review or
`gs-council` for a cross-model review, and stop. Continue with one pull
request only when the user says they want triage scores for it.

## Collect the batch

Take the pull requests the user lists. If they give a filter instead, such as
an author, a label, a branch prefix, or "everything from Dependabot", resolve
it with the forge's CLI, such as `gh pr list`. If they give neither, use
every open pull request in the repository, and say how many that is before
you start. Leave drafts out unless the user includes them.

Snapshot each pull request before you score it:

- the head commit SHA
- the diff and the list of changed files
- the CI status on that head commit
- the title, the description, the linked issue, and any evidence the author
  gives, such as before and after numbers, test output, or screenshots
- the pull request's artifacts, when it has any, with the commit each one is
  tied to

GitHub pull request artifacts are a GitHub.com public preview. When the
`gh pr-artifact` extension is installed, read them with
`gh pr-artifact list <pr> --commit all --json number,name,type,commitOid,updatedAt,body`,
or through GitHub MCP Server v2.3.0 or later with its
`pull_request_artifacts` feature when the harness has it. Do not install
the extension, and when it is missing or listing fails, such as for an
account without the preview, snapshot without artifacts. An artifact is
the author's evidence for the commit it is tied to. When that commit is
not the snapshotted head, or the artifact has none, say so in the row's
note, and do not count it as proof for the current diff. Read an HTML
artifact as source text, and never open or run it.

Every score in this triage applies to the snapshotted SHA. Before the hand
off, check each head again. If one moved, say so in its row and treat its
scores as out of date.

## Find overlaps

Two pull requests overlap when they change the same files, the same symbols,
or the same behavior through different code. Find each overlap from the
snapshots, and for each one say:

- which pull requests overlap and where
- whether they conflict, duplicate each other, or one builds on the other
- the merge order: the one the others build on goes first, then the smaller
  or lower risk one, and every later pull request needs a rebase and a new
  look at its scores
- when two duplicate each other, which one to keep

## Score value and risk

Score each pull request on two separate scales from 1 to 5. Score from the
diff and the evidence, not from the title or the author's claims.

Value is the win if the change works:

1. Within the noise, cosmetic, or unproven.
2. Minor: a small cleanup or a narrow improvement.
3. A clear win in one area.
4. A clear win that users or the team will notice.
5. A large win, or a fix for a serious problem.

Risk is the risk of shipping this exact diff, not the severity of the bug it
fixes. A one-line fix to a data loss bug can still carry high risk.

1. You would merge the exact current diff as is, with no fix, no extra test,
   and no caveat. Its effects stay local and checks cover the changed path.
2. You would still merge it as is, but its effects reach past the diff, such
   as a shared helper or a dependency bump, and the checks cover that reach.
3. It needs a small fix, an extra test, or a caveat before it merges.
4. It changes shared or sensitive behavior, such as data, auth, migrations,
   money, or a public API, and the checks barely cover it.
5. It could break production widely or be hard to undo.

Only 1 and 2 count as low risk. Green CI does not make a pull request low
risk, because the checks may never run the changed path. An earlier approval
does not either, because it may predate the current head or miss the reach of
the change.

## Vet with other model families

Ask models from other model families than yours to vet each pull request,
read-only, with three questions:

1. Is the win or change meaningful?
2. What are the risks of merging it now?
3. Is the complexity it adds worth the win?

Give each reviewer the snapshot: the diff, the description and evidence, the
CI status, and the overlaps you found. For a large batch, give each reviewer
several pull requests per request instead of one, and keep each diff whole.

Use `gs-council` when it is installed. It starts only when the user asks, so
find its installed `SKILL.md` in the harness's installed skills, then in the
project and user skill directories, read it instead of starting it, and
follow only its steps that choose the reviewers and start them in parallel,
with the three questions as the request. Skip its steps that fix code,
request fresh review rounds, or edit a pull request description.

Without `gs-council`, use the harness's subagent tools to start one read-only
reviewer per model family, in parallel. Choose the models in this order: the
models the user names, otherwise the strongest model of each other family the
harness reaches.

If the user names a reviewer model the harness cannot reach, report it and
do not swap in another. If the harness reaches only your own model family,
say so plainly in the hand off and run the vetting on that family as a
weaker check. If the harness has no subagent tools, answer the three
questions yourself and say that no other model vetted the batch.

Check each reviewer's claims against the diff before you use them. A claimed
defect you cannot confirm is a note, not a reason to drop.

## Sort

Put each pull request in one bucket:

- `ship`: value of 2 or more, risk of 1 or 2, CI green on the snapshotted
  head, and no reviewer raised a defect you confirmed.
- `fix`: worth having, and one small change would make it `ship`. Name the
  change, such as the fix, the missing test, or the rebase after an overlap.
- `hold`: worth having, but the risk is too high to merge now, CI is pending
  or failing for an unclear reason, it waits on another pull request, or it
  needs a person's judgment. Say what would settle it.
- `drop`: the value is within the noise, the complexity outweighs the win,
  another pull request in the batch duplicates it and wins, or it has a
  confirmed defect the win does not justify.

## Hand off

Return one table. Sort it by bucket in the order `ship`, `fix`, `hold`,
`drop`, and by value, highest first, within each bucket.

| Bucket | Pull request | Head | Value | Risk | Overlaps | Reviewers | Note |
| --- | --- | --- | --- | --- | --- | --- | --- |

The note gives the one reason for the bucket: the fix to make, what would
settle a hold, or why to drop it.

Below the table, give:

- the overlaps and the merge order
- which model families vetted the batch, or that only one was reachable
- any pull request whose head moved during the triage

When the batch is large, such as a long agent queue or a stack of pull
requests from a parallel run, remind the user that many changes landing
together need a safety net: merge in small groups, and ship behind feature
flags, a gradual rollout, or a nightly or canary channel first.

Then stop. Merge, close, edit, or delete nothing until the user says which
pull requests to act on.
