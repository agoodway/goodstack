# gs-reflect

This skill reviews a finished session and turns what it learned into changes to the agent's environment. Four reviewers read the session in parallel, a synthesizer keeps the findings that will still be true in six months, and each one is routed to the cheapest fix: an automated check, a coding standard, review guidance in `REVIEW.md`, a skill edit, or a pointer in a steering file. Nothing is applied until you approve it.

## Use cases

- A session went wrong or took longer than it should have, and you want the lessons turned into checks, coding standards, `REVIEW.md` entries, or skill edits.
- You want a retrospective on a session where every proposed change waits for your approval.

## Install

The source is `agoodway/goodstack`. From a local checkout, pass that directory instead of `agoodway/goodstack`.

List the skills in this repo.

```bash
npx skills add agoodway/goodstack --list
```

Install this skill into the current project.

```bash
npx skills add agoodway/goodstack --skill gs-reflect
```

To install every skill in this repo, see [Install](https://github.com/agoodway/goodstack#install) in the root README.

A local checkout uses the directory as the source.

```bash
npx skills add /path/to/goodstack --list
npx skills add /path/to/goodstack --skill gs-reflect
```

Add `-g` to install into your user skill directory instead of the current project.

## Usage

```
/gs-reflect
```

Run it at the end of a session that went wrong somewhere, or that took longer than it should have. It reviews the current conversation unless you name another session.

## Source

It combines two skills, both taken from [themusicman's grabbag](https://github.com/themusicman/grabbag).

- `reflect`, by Lauren Tan. The original source is the pstack plugin in the [Cursor plugins repository](https://github.com/cursor/plugins/tree/7054003c3723e82d099fb7620e3bc8d7d63eebc6/pstack/skills/reflect), path `pstack/skills/reflect`, commit `7054003c3723e82d099fb7620e3bc8d7d63eebc6`. It supplies the pipeline: three reviewers with different lenses, a synthesizer, an approval step, and edits routed to skills.
- `retro`, by Matt Pocock. The original source is [mattpocock/skills](https://github.com/mattpocock/skills/tree/4ae2317ddb22b046e26455e4f9c9b3aaaf62212d/skills/engineering/retro), path `skills/engineering/retro`, commit `4ae2317ddb22b046e26455e4f9c9b3aaaf62212d`. It supplies the environment categories and the rule that a mechanical mistake gets a check, not a paragraph.

Both are MIT licensed. Copyright 2026 Lauren Tan and copyright 2026 Matt Pocock. The full notice is `LICENSE` in this directory.

These parts differ from the sources:

- `retro` becomes a fourth reviewer, the environment lens, in `references/environment-reviewer.md`. Its text is Matt Pocock's categories and reference notes, put into the same prompt shape as the other three.
- A finding can be routed to a check, a coding standard, review guidance in `REVIEW.md`, a pointer or doc, a removal, or wider access to information, as well as to a skill. In `reflect` a rule that a tool could enforce went to the backlog. Here it becomes a check to build.
- A review-time lesson can go in `REVIEW.md`. A project-specific failure mode a reviewer should look for goes under `Look for`, and an issue the project has accepted goes under `Below the bar`. `gs-review` reads those entries into later reviews. A rule that humans and reviewers share stays a coding standard. When the project has no `REVIEW.md`, the skill creates one at the repository root with the entry under the right heading. When one exists, the skill adds to it without removing entries. The idea comes from Andrew Finch's talk [Building a Safe Software Factory](https://www.youtube.com/watch?v=c3Zw3I_aowU) at AI Engineer. The wording here is new, and no text is taken from the talk.
- The environment and judgment reviewers also look for instructions that cost the session something without helping, such as extra self-checks, fixed step order, required delegation, and effort boosters. A removal can delete such an instruction, loosen it to a goal with completion criteria, or make a delegation optional. The idea comes from Lance Martin's post [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) on claude.dev. The wording here is new, and no text is taken from the post.
- Following the same post, every proposed prose rule states the goal, the reason, and when it applies, and the synthesizer rejects rules that are `hobbling` (cost without a better outcome) or `prescriptive` (how instead of what). A proposed check that only repeats work stays in review or goes to the backlog. The reviewers also pick up problems the agent reported, such as a missing file or a failed credential.
- Models are chosen in prose. The skill does not read `pstack-models.mdc` or name model slugs.
- Cursor Task tool fields, the Cursor transcript layout, and the references to `create-skill`, `poteto-mode`, and `writing-for-agents` are replaced by instructions any harness can follow.
- Backlog items are listed for you. `reflect` filed them to a tracker without waiting.
- The three original reviewer prompts change in one sentence each, which says what counts as a skill the session used. The judgment reviewer's friction item also names the instructions described above. The synthesizer prompt takes four inputs and has the wider routing table.
- The `agents/openai.yaml` from `retro` is not included.
- The description says what the skill does, then when to use it in plain phrases and by name, so a harness that routes on the description alone, such as Amp, can find it. It ends by saying to run only when the user asks for it.
- When the user names no model, the skill takes the first model in `models.strong` of the project's `.goodstack.toml` that the harness reaches, before the strongest model the harness reaches. `gs-update` writes that file. The original had no settings file.
