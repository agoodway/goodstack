---
name: gs-pr-comment
description: "Write and post a pull request or issue comment on GitHub on the user's behalf, with the agent attribution note, plain language, and the smallest picture that shows the point. Use whenever leaving a pull request or issue comment on GitHub for the user, or when the user names gs-pr-comment."
---

# PR comment

Write and post a GitHub comment on the user's behalf. Every such comment says an agent wrote it, reads like one engineer talking to another, and shows its point instead of describing it where a small picture is clearer.

## Attribution

Open every agent-authored comment with this GitHub note callout:

```md
> [!NOTE]
> 🤖 **<model> responding on behalf of <user>**

The comment starts here.
```

- `<model>` is the verified public name of the model that wrote the comment. If the harness does not expose a model name, use the harness name. Do not guess.
- `<user>` is the user's name or GitHub login.
- Keep the attribution inside the note and the comment outside it. The line starts with the robot emoji. It is the only emoji in the comment.
- Do not add a horizontal rule, a Setext underline, a heading, a signature footer, or a second attribution.

Apply this to top-level pull request and issue comments, inline review comments, replies to bots or reviewers, and written explanations posted before resolving or dismissing feedback. Do not add it to pull request descriptions, commit messages, or text the user asked to post verbatim without attribution.

## Writing

The reader knows the code and has not seen your reasoning.

Run the draft through the `gs-unslop` skill before posting. The rules below are the ones that matter most in a comment, and they are the whole standard when `gs-unslop` is not installed.

- Lead with the conclusion. End at the fix or the next step.
- Cite the code, behavior, check, or reproduction the point rests on. Write code references as `file:line` and put identifiers in backticks.
- State a verified fact as fact. State a judgment as a judgment, and say what you did not verify.
- Write whole sentences with their articles and verbs. Name the actor: "the retry runs `charge_card` twice", not "the charge is run twice".
- Use the plain word: "use", "because", "if". Give a number or a named mechanism in place of an adverb.
- Separate clauses with periods and commas. Do not use em dashes.
- Leave out greetings, thanks, sign-offs, filler, and narration of what you did to get here.
- Cut a sentence that would still be true of any other pull request.
- Bold at most the one word or phrase that opens the comment, such as a severity.

## Show it

When a picture makes the point faster than a sentence, add one. Pick the smallest view that fits, and put it directly under the sentence it supports. One view per comment is usually enough. A point that fits in a sentence needs no picture.

Use the `gs-show-me` skill to choose and draw the view. It starts only when the user asks, so read its `SKILL.md` instead of starting it. Look in the harness's installed skills, then the project skills directories, such as `.cursor/skills/`, `.claude/skills/`, and `.agents/skills/`, then the user skill directories. The views below are the ones GitHub renders well in a comment, and they are the whole list when `gs-show-me` is not installed. Do not write an HTML file for a comment.

- A `suggestion` block when the fix replaces exactly the lines the comment is anchored to. Anchor the comment to that whole range so the author can apply it in one click.

````md
```suggestion
rate = cart.empty? ? 0 : discount / item_count
```
````

- A `diff` block when the fix touches other lines or another file.
- A trace tree when one cause leads to the failure. One step per line, each nested under the step that causes it:

```text
the client retries POST /invoices/:id/pay
  charge_card runs a second time
    the customer pays twice
```

- Pseudocode with the missing case marked when a branch, boundary, or empty input is handled wrongly:

```text
on(apply_discount)
  if cart is empty      <- not handled, divides by zero
  rate = discount / item_count
```

- A Mermaid sequence diagram when the point depends on the order of events between two actors, such as a race or a retry. GitHub renders Mermaid in comments.
- A shallow file tree or call tree when the point is where something lives or what calls it.

Keep only the lines, calls, and states the reader needs to see the point.

When the point is what a screen shows, such as proof from a verification run, the picture is the screenshot or the recording itself. Attach it as the next section says.

## Attach images and video

`gh pr comment` and `gh issue comment` upload each file passed with `--attach` and embed it in the comment. Use this for a screenshot or a screen recording on disk, such as the evidence a verification run saved under `.verify/`.

- Look at every image before you attach it. Leave out or crop one that shows a secret, a token, a real person's data, or another private detail. A screenshot can leak what the text does not.
- Put each file in the body directly under the sentence it proves, as a Markdown image whose path is relative to the repository root: `![The banner reads "Order cancelled"](.verify/web/20261119T143000Z-a1b2c3d/03-cancel.png)`. Pass the same path with `--attach`. `gh` uploads the file and rewrites the path to the uploaded copy. A file that is attached but not referenced lands at the end of the comment, away from its point.
- Write alt text that says what the image proves, not the file name. A video renders as a player and takes no alt text, so the sentence above it says what it shows.
- Attach the files that prove a point, not every file in a folder. One command takes at most 50.
- Run `gh` from the repository root. It reads image paths relative to the body file's directory first, then relative to the working directory.
- Never stage or commit the files. `--attach` uploads a copy to GitHub, and the originals stay where they were.

Reviews and inline review comments go through `gh api`, which uploads nothing. Put images in a top-level comment.

When `gh pr comment --help` does not list `--attach`, replace each image with its path in backticks, post the comment, and tell the user which files to drag into it on GitHub, or to upgrade `gh`. When `gh` exits non-zero after printing the comment URL, some uploads failed. Do not post the comment again. Tell the user which files are missing, so they can add them by hand.

## Post

1. Read the whole comment, including quoted text, command output, and attachments, for secrets, tokens, absolute local paths, and private details. Remove them.
2. Preview the final Markdown, so the callout, quoting, and blank lines render as intended. List the files you will attach under the preview.
3. Write the body to a file outside the repository and pass that file to the command, so comment text never becomes shell syntax. For example, `gh pr comment <number> --body-file <file> --attach <path>`, or `gh api ... --input <file>` for a review or an inline comment.
4. Confirm GitHub returned the comment or review URL.
5. Resolve a review thread only after its response was posted successfully.

## Publish a pull request artifact

A GitHub pull request artifact is a Markdown or HTML document in the pull request's **Artifacts** tab, tied to the commit it describes. Artifacts are a public preview on GitHub.com only, and each person turns them on under **Feature preview**, so a reviewer who has not turned them on sees no Artifacts tab. Skills such as `gs-pull-request`, `gs-qa-scenarios`, and `gs-review-pr-reply` follow these rules when they publish evidence as an artifact.

- Publish only when the user asks, or when the project's `.goodstack.toml` sets `artifacts = true` under `[pull-request]`. Otherwise post the description or comment alone, as before.
- The description or comment stays the default, and it stays the fallback. Keep the evidence there, or a short summary with its result, so a reviewer without the preview still sees it. When the user asks for an artifact in place of a comment, say once that reviewers without the preview will not see it.
- Publish with the `gh pr-artifact` extension. Check for it with `gh pr-artifact --help`. When it is missing, ask the user before you run `gh extension install github/gh-pr-artifact`, and never install it without a yes. A harness connected to GitHub MCP Server v2.3.0 or later with its `pull_request_artifacts` feature turned on can publish through that server instead. The REST endpoint is `PUT /repos/{owner}/{repo}/pulls/{pr_number}/artifacts/{name}`.
- Give each kind of artifact one stable name, such as `verification-report`, `qa-results`, or `review-summary`, so a rerun updates your artifact in place instead of adding another. Publishing under a name you already used saves a new version of your own artifact and never touches anyone else's.
- Tie the artifact to the full 40-character SHA of the commit its evidence describes, with `--commit <sha>`. Without the flag, `gh pr-artifact` ties it to the pull request's current head, which may be newer than the evidence. Never pass `--commit ''`.
- Open the body with the note from Attribution, and write it by the rules in Writing.
- Check the body and every file you attach for secrets, tokens, absolute local paths, a real person's data, and other private details, as Post and Attach images and video say. Look at every image first.
- Never delete an artifact, yours or anyone else's. To correct one, publish it again under the same name. Removing one is the user's call.

Write the body to a file outside the repository, and run the command from the repository root, so image paths resolve the same way they do for `gh pr comment`:

```bash
gh pr-artifact publish <pr> --name <name> --body-file <file> --commit <sha> --attach <path> --attach <path>
```

Each `--attach` uploads one image or video that the body references by path, up to 50 per command. When the output says `created` or `updated` with no reason, the artifact is saved. A saved artifact with a reason and a non-zero exit lost some attachments: name the missing files to the user, and do not publish again in a loop. When `gh pr-artifact` fails for any other reason, such as a pull request outside GitHub.com or an account without the preview, say why in one line and keep the description or comment as the only copy of the evidence.
