---
name: gs-update
description: "Update the installed goodstack skills and write the project's goodstack settings in .goodstack.toml, such as preferred models, the gs-review second-opinion order, and pull request drafts. Use when the user asks to update goodstack or its skills, to change or show goodstack settings or config, to set which models the skills use, runs /gs-update, or names gs-update. Only when the user asks for it."
disable-model-invocation: true
---

# gs-update

Update the goodstack skills this machine has installed, then write the project's goodstack settings to `.goodstack.toml` at the repository root. Other goodstack skills read the keys they use from that file. Without the file, or without a key, each skill keeps its own default.

## What to do

Take the job from the user's request:

- A request to update goodstack, or no detail at all: update the skills, then show the settings and ask which to change.
- A request to change or show settings only: skip the update.
- A request to update only: skip the settings.

Find the repository root with `git rev-parse --show-toplevel`. When the command fails, update the skills and say that the settings need a git repository.

## Update the skills

The skills CLI needs Node.js 22.20 or later. Find where goodstack is installed:

```bash
npx skills list --json
npx skills list -g --json
```

A scope has goodstack when an entry has `"source": "agoodway/goodstack"`. Run the update once for each scope that has it, as its own shell call:

```bash
npx skills update -p -y --source agoodway/goodstack
npx skills update -g -y --source agoodway/goodstack
```

Report what each run updated. When the CLI says new goodstack skills are available, tell the user that `npx skills update -p --discover` installs them, and do not run it. When neither scope has goodstack, the skills were copied by hand or come from a local checkout. Say so and give the install command from the root README, `npx skills add agoodway/goodstack --skill '<name>'`.

When the update changed `gs-update` itself, read the new installed `SKILL.md` from the path in the list output and follow its settings section instead of this one, since the format may have changed.

## The settings file

`.goodstack.toml` is a TOML file at the repository root. It belongs to the project, so commit it and share it with the team. Every key is optional.

```toml
# goodstack settings. Written by gs-update.
version = 1

[models]
# Strongest first. Skills that pick "the strongest model the harness reaches" use the first one the harness can reach.
strong = ["claude-opus-5-5", "gpt-6-astra", "gemini-4-carbon"]
# For explorers and investigators that want a fast, capable model.
fast = ["claude-sonnet-5-5"]

[review]
# Second-opinion providers in order. Replaces the host's row. Values: grok, claude, amp-thread, claude-subagent.
providers = ["grok", "claude"]
# true lets the Amp thread second opinion spend Amp credits when no subscription or key of yours serves another vendor's model.
amp_credits = false

[openspec-implement-tickets]
# Most children that run at once in thread mode.
parallel = 3

[prototype]
# UI variants to build, from 2 to 5.
variants = 3

[pull-request]
# false opens ready pull requests instead of drafts.
draft = true
# true also publishes evidence as GitHub pull request artifacts, a GitHub.com public preview.
artifacts = false
```

| Key | Default | Read by |
|---|---|---|
| `models.strong` | The strongest model the harness reaches | `gs-arena`, `gs-council`, `gs-find-bad-comments`, `gs-find-bad-tests`, `gs-how`, `gs-no-comments`, `gs-openspec-review-change`, `gs-prune-tests`, `gs-reflect`, `gs-why` |
| `models.fast` | A fast, capable model the harness reaches | `gs-how`, `gs-why` |
| `review.providers` | The host's row in `gs-review` | `gs-review` |
| `review.amp_credits` | `false` | `gs-review` |
| `openspec-implement-tickets.parallel` | 3 | `gs-openspec-implement-tickets` |
| `prototype.variants` | 3 | `gs-prototype` |
| `pull-request.draft` | `true` | `gs-pull-request` |
| `pull-request.artifacts` | `false` | `gs-pr-comment`, `gs-pull-request`, `gs-qa-scenarios`, `gs-review-pr-reply` |

Rules for the values:

- `version` is 1. Write it in every file.
- A model entry is a name the harness uses for the model, such as `claude-opus-5-5`, `anthropic/claude-opus-5-5`, or `opus`. A skill skips an entry it cannot match to a model the harness reaches. A model the user names in a request always wins over the file.
- `review.providers` holds only `grok`, `claude`, `amp-thread`, and `claude-subagent`. `gs-review` still skips the provider that is the host and any provider that is not usable.
- `amp_credits` is `true` or `false`. `gs-review` reads it from the file as it is at the review's base: `HEAD` for uncommitted changes, and the merge-base for a review of a branch against a ref. A branch review such as `/gs-review main` also reads it at the tip of `main` and spends only when both say `true`. Tell the user it applies to reviews of uncommitted work once committed, that turning it off on the base branch applies to branch reviews at once, and that turning it on reaches a branch cut earlier only after the branch rebases onto or merges that commit. Credits it allows pay for inference; the child's orb is billed on its own.
- `artifacts` is `true` or `false`. With `true`, the skills that read it publish their evidence as a GitHub pull request artifact as well as in the description or comment, which still carries the evidence. Tell the user that artifacts are a GitHub.com public preview each reviewer turns on under Feature preview, and that publishing needs the `github/gh-pr-artifact` extension for `gh`, which those skills ask before installing.
- `parallel` is a whole number of at least 1, and `variants` is a whole number from 2 to 5.

## Write the settings

1. Read `.goodstack.toml` when it exists. When its `version` is above 1, stop and tell the user to update the skills first. When it does not parse as TOML, show the error and stop.
2. Show the user a table of every key, with its value in the file or its default.
3. Take the changes from the request. When the request names none, ask which to change. For models, list the models the harness reaches when it can list them, so the user picks names the harness uses.
4. Check each value against the rules above. Reject an invalid value and say why, instead of writing it.
5. Write the file with the harness's file tools. Change only the keys the user set, and keep every other key, comment, and section, including ones this skill does not know. Leave out a key the user did not set, so the skill's default applies and can change with an update. When the user asks to reset a key, remove it.
6. Show the diff with `git diff -- .goodstack.toml`, or the whole file when it is new.

Do not commit, push, or stage the file. Tell the user to commit it so the settings apply to everyone on the project.
