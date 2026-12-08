# gs-show-me

This skill explains the current topic visually. It picks the smallest view that makes the point: pseudocode, a call tree, a component tree, a file tree, a Mermaid diagram, a diff, or one focused HTML file.

## Use cases

- A prose explanation of some code is not landing, and you want a call tree, a diagram, or a diff instead.
- You want a sketch of how the parts of a feature connect before you change it.

## Install

The source is `agoodway/goodstack`. From a local checkout, pass that directory instead of `agoodway/goodstack`.

List the skills in this repo.

```bash
npx skills add agoodway/goodstack --list
```

Install this skill into the current project.

```bash
npx skills add agoodway/goodstack --skill gs-show-me
```

To install every skill in this repo, see [Install](https://github.com/agoodway/goodstack#install) in the root README.

A local checkout uses the directory as the source.

```bash
npx skills add /path/to/goodstack --list
npx skills add /path/to/goodstack --skill gs-show-me
```

Add `-g` to install into your user skill directory instead of the current project.

## Usage

```
/gs-show-me
```

Use it when a diagram or a sketch of the code's shape would explain the topic faster than prose.

## Source

HumanLayer wrote this skill. The original source is the show-me plugin in the [HumanLayer skills repository](https://github.com/humanlayer/skills/tree/4d69d20f6e9b57b4fcf0d501ccfb1be961f0f329/plugins/show-me/skills/show-me), path `plugins/show-me/skills/show-me`, commit `4d69d20f6e9b57b4fcf0d501ccfb1be961f0f329`. The license is MIT. Copyright 2026 HumanLayer. The full notice is `LICENSE` in this directory. The file was pulled from [themusicman's grabbag](https://github.com/themusicman/grabbag/blob/main/skills/humanlayer/show-me/SKILL.md), which records it as unmodified from that commit.

`SKILL.md` in this directory is adapted from that text so it runs on any harness and operating system. The HTML bullet changed in these ways:

- The original opened the HTML file with `Bash(open ...)`, which is Claude Code notation for the macOS `open` command. The skill now renders the file in the conversation when the harness can. Otherwise it uses the harness's preview or browser tool, or the system opener for macOS, Linux, or Windows. It publishes a shareable page only when someone else will read it, and it always gives the user the path.
- The original named the file but not its directory. The skill writes it to the temp directory, so nothing lands in the repository.
- The skill says when HTML beats text, and it lists five layouts: before and after, annotated mock, options, stepper, and chart.
- The skill makes the page self-contained, with pinned CDN versions, light and dark modes, and no server. It uses real labels and data.
- The skill updates the same file on a follow-up, and it checks the page with a screenshot when the harness can take one.
- The em dash in the original bullet is gone. The `disable-model-invocation: true` line is kept, and other skills in this repo read the installed `SKILL.md` instead of starting it. The description adds when to use the skill and says to run only when the user asks for it. The upstream `agents/openai.yaml` is not included.
