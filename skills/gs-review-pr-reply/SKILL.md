---
name: gs-review-pr-reply
description: "Post a gs-review report to a pull request as an overview comment and inline comments. Use when the user asks to post a gs-review report or its findings to a pull request, runs /gs-review-pr-reply, or names gs-review-pr-reply. Only when the user asks for it."
disable-model-invocation: true
---

# gs-review-pr-reply

Post a `/gs-review` report to the current branch's pull request as one review: an overview comment, plus an inline comment on the changed line for each finding. The report's lists of tests and comments to remove go in the overview. The user approves the draft before anything reaches GitHub.

## Arguments

```text
/gs-review-pr-reply [selection prompt]
```

The selection prompt is free text that says which findings to post, such as `blockers only`, `1 and 3`, `skip the test coverage one`, or `only what the second model confirmed`. With no prompt, post every finding. The prompt may also ask for a `review-summary` artifact, such as `blockers only, and publish an artifact`, which Step 6 handles.

## Step 1: Find the report and the pull request

The report is the most recent `/gs-review` report in this conversation, or one the user pasted. With no report, stop and tell the user to run `/gs-review [base ref]` first.

Run these as separate shell calls:

```bash
gh pr view --json number,url,headRefOid,baseRefName
gh api user --jq .login
git rev-parse HEAD
git status --porcelain
gh pr diff [number]
gh api "repos/{owner}/{repo}/pulls/[number]/comments" --paginate
```

Stop and tell the user if the branch has no pull request or a command fails.

The report is **stale** when `HEAD` differs from `headRefOid` or the working tree has changes, because `/gs-review` then read code the pull request does not contain. A stale report still posts. Step 3 decides each finding against the pull request's own diff, and the draft in Step 5 says the report is stale.

## Step 2: Select findings

Sort every numbered finding in the report into posted or skipped by applying the selection prompt. Give each skipped finding a reason of a few words. When the prompt does not settle a finding, post it and flag it as undecided in the draft.

Keep the report's finding numbers, so the user can match a comment to the report.

Skip a finding that already has a comment on the pull request from an earlier run: same path, same line, and a body that opens with the attribution callout.

If the prompt selects nothing, stop and list the findings by number and title.

### Tests and comments to remove

A report may also have a Tests to remove section and a Comments to remove section. Their rows are not findings. They have no numbers, they get no inline comments, and they never change the verdict.

Post both lists unless the selection prompt leaves one out, such as `skip the comments list` or `findings only`. A prompt that selects findings by number or severity says nothing about the lists, so they still post. A prompt may ask for the lists alone, such as `only the tests to remove`. Then no finding is posted, and the stop above does not apply.

Drop a row when the pull request head no longer has that test or that comment in the file it names. Count the dropped rows and give the count in the draft. Leave out a list that the report omits, that reads `None.`, or that has no rows left.

Take the verdict from the posted findings and the report's Evidence section: `Don't ship` for a confirmed Blocker or a check this change broke, `Fix first` for any other finding, `Ship` for none.

## Step 3: Place each finding

A finding gets an inline comment when both hold:

- Its `file:line` is a line on the right side of `gh pr diff`: an added line, or a context line inside a hunk.
- The pull request head has the code the finding describes at that line.

Every other finding goes in the overview, with its failure view and fix below the table. GitHub rejects the whole review when one inline comment names a line outside the diff, so check each line against the hunk ranges.

## Step 4: Draft

Every comment follows the `gs-pr-comment` skill: its attribution callout, its writing rules, its views, and its checks before posting. Read that skill now when it is installed. When it is not, use **Without gs-pr-comment** below. `[login]` is the GitHub login from Step 1.

Overview:

````markdown
> [!NOTE]
> 🤖 **[model] responding on behalf of [login]**

**[Ship | Fix first | Don't ship].** [One sentence giving the reason.]

```diff
[finding map]
```

| # | Finding | Severity | Where |
|---|---|---|---|
| [n] | [title] | [Blocker or Should fix] | `[file:line]` |

[For each finding without an inline comment: its number and title, then its failure view and fix.]

## Requested vs delivered

Source: [ticket key, OpenSpec change, or PR body]

| Requested | Status | Where |
|---|---|---|
| [item] | [delivered, missing, changed, or can't tell] | `[file:line]` |

## Tests to remove

| File | Test | Category | Why |
|---|---|---|---|
| `[file]` | [test name] | [past, nothing, or duplicate] | [one sentence] |

[N] more need a rewrite, and [M] are unsure.

## Comments to remove

| Where | Comment | Why |
|---|---|---|
| `[file:line]` | [first words of the comment] | [one sentence naming the symbol to reshape] |

<details>
<summary>[N] more comments to delete</summary>

| Where | Comment | Why |
|---|---|---|
| `[file:line]` | [first words of the comment] | [one sentence] |

[M] more are not listed.

</details>

## Evidence

- `[command]`: [pass and fail counts]

## Merge danger

**Door:** [one-way or two-way]. [Why.]

**Blast radius:** [one word]. [What a failure could reach.]
````

Inline comment:

````markdown
> [!NOTE]
> 🤖 **[model] responding on behalf of [login]**

**[Blocker or Should fix].** [What breaks, and for whom, in one sentence.]

[failure view]

```suggestion
[replacement for the anchored lines]
```

[Confirmed or Plausible] by [provider]. [For plausible: what the reviewer could not verify.]
````

The **finding map** is the report's What changed sketch with each posted finding's number and severity on the line of the sketch it hits, so the reader sees where the findings land before reading any of them:

```diff
 pay_invoice
   load_invoice
+  charge_card        # 1 Blocker
+  mark_paid          # 3 Should fix
   send_receipt
```

Keep only the lines needed to place the findings. With no posted findings, show the sketch without marks.

The **failure view** is the finding's failure scenario drawn in the smallest view that shows it. Pick one per finding and put it directly under the sentence it supports: a trace tree when one cause leads to the failure, a Mermaid sequence diagram when the failure depends on the order of events between two actors, or pseudocode with the missing case marked when a branch, boundary, or empty input is handled wrongly.

Show the fix as a `suggestion` block when it replaces exactly the anchored lines, a `diff` block when it touches other lines or another file, or one sentence when it is longer than a few lines. One failure view and one fix per comment.

Carry the Evidence and Merge danger sections over from the report. With no posted findings, the overview has the verdict line, Requested vs delivered when the report has it, the two lists when they have rows, Evidence, and Merge danger, and the review has no inline comments.

Carry Requested vs delivered over when the report has the section with a table, with its source line, its rows, and any line under the table. Leave it out when the report omits it or gives only the one line saying no ticket or spec is linked. Its rows are not findings: they get no inline comments, and they never change the verdict.

Carry the rows of Tests to remove and Comments to remove over as the report gives them, with the line under the tests table when the report has it. Open each section with one sentence saying these are suggestions that do not change the verdict. When Tests to remove has more than ten rows, put its table inside a `<details>` block whose summary gives the row count, so the overview stays short. Comments to remove keeps the report's shape: the reshape rows in view, and the delete rows inside the `<details>` block. When you drop rows from that block, lower the count in its summary to match.

### Writing

The reader is the pull request's author, who knows the change and has not seen the report. State a confirmed finding as fact. State a plausible finding as a judgment and name what is unverified. Bold only the severity or verdict that opens the comment.

### Without gs-pr-comment

- Open each comment with the callout in the templates above. `[model]` is the verified public name of the model writing the comment, or the name of the tool you are running in when it does not expose one.
- Start at the conclusion and end at the fix. Write whole sentences in plain words, name the actor, and leave out greetings, thanks, and sign-offs.
- Cite code as `file:line` and quote identifiers in backticks.
- Draw a trace tree one step per line, each step nested under the step that causes it. GitHub renders Mermaid in comments.
- Before the draft is final, read every comment, including quoted code and command output, for secrets, tokens, absolute local paths, and private details, and remove them.

## Step 5: Approve and post

Print the draft in chat:

- The overview as it will render
- Each inline comment under its `path:line`
- The skipped findings with their reasons, and the undecided ones flagged
- Each list that was left out, with the reason, and the count of rows dropped from each list
- A line saying the report is stale, when it is
- The `review-summary` artifact body, when Step 6 will run

Ask the user to approve. Apply any edits they ask for and show the changed comments again. Post only after the user approves.

Post one review. Write the payload to a file outside the repository and pass it with `--input`, so comment text never becomes shell syntax:

```bash
gh api --method POST "repos/{owner}/{repo}/pulls/[number]/reviews" --input [payload file]
```

```json
{
  "commit_id": "[headRefOid]",
  "event": "COMMENT",
  "body": "[overview]",
  "comments": [
    {
      "path": "[file]",
      "line": 42,
      "side": "RIGHT",
      "body": "[inline comment]"
    }
  ]
}
```

For a range, add `"start_line"` and `"start_side": "RIGHT"`, with `line` as the last line of the range.

The event is always `COMMENT`. Approving, requesting changes, resolving threads, and pushing fixes stay with the user.

If GitHub rejects the review because of a line, move that finding into the overview and post once more. Done when GitHub returns the review's `html_url`; print it with the count of inline comments posted.

## Step 6: Publish the overview as an artifact

GitHub pull request artifacts are a GitHub.com public preview that each reviewer turns on for their own account. Run this step only when the user asks for an artifact, in the selection prompt or later, or when the project's `.goodstack.toml` sets `artifacts = true` under `[pull-request]`. Otherwise stop after Step 5.

The review stays as Step 5 posted it, with the same overview and the same inline comments, so reviewers without the preview see everything. The artifact adds a copy of the overview to the Artifacts tab.

Follow the "Publish a pull request artifact" rules in the `gs-pr-comment` skill when it is installed. Without it, keep to these rules: publish with `gh pr-artifact publish`, ask the user before you run `gh extension install github/gh-pr-artifact` when the extension is missing, check the body for secrets, tokens, absolute local paths, and private details, and never delete an artifact.

- The body is the posted overview, followed by one line that links the review's `html_url`.
- Publish under the name `review-summary` every time, so a later run updates the artifact in place.
- Tie it to `headRefOid` with `--commit`, the commit the review was posted against. When the report is stale, the body's first line after the callout says so, as the draft did.
- Show the artifact body with the draft in Step 5, so one approval covers both.
- When the artifact cannot be published, say why in one line. The posted review already carries everything.
