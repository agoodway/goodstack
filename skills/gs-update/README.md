# gs-update

This skill updates the goodstack skills you have installed and writes the project's goodstack settings. The settings live in `.goodstack.toml` at the repository root, and other goodstack skills read the keys they use from it.

This skill is original to this repo.

## Use cases

- You want the goodstack skills in this project, or in your user skill directory, brought up to the latest version.
- You want the skills to run their subagents on the models your team prefers, instead of whatever the harness picks.
- You want to change a project default, such as the order of `gs-review`'s second-opinion providers or whether `gs-pull-request` opens drafts.

## Install

The source is `agoodway/goodstack`. From a local checkout, pass that directory instead of `agoodway/goodstack`.

List the skills in this repo.

```bash
npx skills add agoodway/goodstack --list
```

Install this skill into the current project.

```bash
npx skills add agoodway/goodstack --skill gs-update
```

To install every skill in this repo, see [Install](https://github.com/agoodway/goodstack#install) in the root README.

A local checkout uses the directory as the source.

```bash
npx skills add /path/to/goodstack --list
npx skills add /path/to/goodstack --skill gs-update
```

Add `-g` to install into your user skill directory instead of the current project.

## Usage

```
/gs-update                              # update the skills, then show and change the settings
/gs-update the skills only              # update without touching the settings
/gs-update use gpt-6-astra for reviews  # change one setting without updating
```

The update runs `npx skills update` for goodstack skills only, in each scope where they are installed. It does not install skills you have not added.

The skill shows every setting with its current value, writes only the keys you change, and shows the diff. It does not commit the file. Commit it so the settings apply to everyone on the project.

## Settings

Every key is optional. A skill uses its own default for a key the file leaves out, so a project without `.goodstack.toml` works as before.

```toml
version = 1

[models]
strong = ["claude-opus-5-5", "gpt-6-astra", "gemini-4-carbon"]
fast = ["claude-sonnet-5-5"]

[review]
providers = ["grok", "claude"]
amp_credits = false

[openspec-implement-tickets]
parallel = 3

[prototype]
variants = 3

[pull-request]
draft = true
artifacts = false
```

| Key | What it sets |
|---|---|
| `models.strong` | The models that skills use where they would pick the strongest model the harness reaches, strongest first. A skill skips a model the harness does not reach. |
| `models.fast` | The models that the explorers in `gs-how` and the investigators in `gs-why` use. |
| `review.providers` | The second-opinion providers `gs-review` tries, in order: `grok`, `claude`, `amp-thread`, and `claude-subagent`. |
| `review.amp_credits` | `true` lets `gs-review`'s Amp thread spend Amp credits on inference when none of your subscriptions or API keys serves another vendor's model. The child thread's orb is billed on its own either way. By default it skips to the next provider instead. `gs-review` reads the committed value: at `HEAD` for uncommitted work, and for `/gs-review main` both at the branch's merge-base and on `main` now, spending only when both allow it. Turning it off on `main` applies at once, and turning it on reaches an older branch after it rebases or merges. A subscription at its usage limit, or an Enterprise fee on your own connections, can still draw Amp credits. |
| `openspec-implement-tickets.parallel` | The default for `--parallel` in thread mode. |
| `prototype.variants` | How many UI variants a prototype builds, from 2 to 5. |
| `pull-request.draft` | `false` opens ready pull requests instead of drafts. |
| `pull-request.artifacts` | `true` makes `gs-pull-request`, `gs-qa-scenarios`, and `gs-review-pr-reply` also publish their evidence as a GitHub pull request artifact, a GitHub.com public preview. The description or comment still carries the evidence for reviewers without the preview. |

A model or setting you name in a request always wins over the file.
