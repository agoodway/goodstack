# gs-create-verification-skill

This skill generates a project-local verification skill for the current repo. The generated skill launches the app, checks that the instance is healthy, drives it the way a user does, captures evidence, and cleans up. It also seeds a feature map with one file per user-facing feature, and the agent runs the generated skill once end to end before handing it over.

The skill puts the generated skill in the project skills directory of the harness it runs in, such as `.cursor/skills/`, `.claude/skills/`, or `.agents/skills/`. The companion `gs-maintain-verification-skill` skill, which is in this repo, keeps that skill and its feature map current.

## Use cases

- Your project has no scripted way to start the real app and prove that a UI, CLI, or service change works.
- You want later agents to have a tested recipe for launching, driving, and cleaning up the app, with real selectors and commands from the repo.
- You want verification runs driven by cheaper or faster models than your main session, set once per repo.
- You want a feature map that lists each user-facing feature, how to reach it, and what end state proves it works.

## Install

The source is `agoodway/goodstack`. From a local checkout, pass that directory instead of `agoodway/goodstack`.

List the skills in this repo.

```bash
npx skills add agoodway/goodstack --list
```

Install this skill into the current project.

```bash
npx skills add agoodway/goodstack --skill gs-create-verification-skill
```

To install every skill in this repo, see [Install](https://github.com/agoodway/goodstack#install) in the root README.

A local checkout uses the directory as the source.

```bash
npx skills add /path/to/goodstack --list
npx skills add /path/to/goodstack --skill gs-create-verification-skill
```

Add `-g` to install into your user skill directory instead of the current project.

## Usage

```
/gs-create-verification-skill
```

Run it in a repo that has no verification skill yet, or run it again later. On a repo that already has one, it asks whether to change only the driver models or rebuild the skill in place, and it keeps the feature files that are still true. In a harness without slash commands, ask for it by name.

### Choose the driver models for a repo

By default the agent drives the app in its own session, on its own model. The skill asks which models should drive instead, suggests the list below, and writes your answer to the repo's guidance, such as `AGENTS.md`, under `## Verification drivers`. Rerun the skill to change it, or edit that section by hand. The agent uses the first model on the list that the harness can start a session on, and falls back to its own session when the harness reaches none. Models you name when you start the skill replace the list. The report says which model drove and where that choice came from.

```markdown
## Verification drivers

Drive verification runs on the first of these models the harness reaches:

1. DeepSeek V4.1 Flash, max effort.
2. GPT-6 Luna, high effort.
3. Gemini 4 Neon, low effort.
```

## Source

Lauren Tan wrote this skill. The original source is the pstack plugin in the [Cursor plugins repository](https://github.com/cursor/plugins/tree/e58dd043600587dbaf58ba315e7f2b38373eeb43/pstack/skills/create-verification-skill), path `pstack/skills/create-verification-skill`, commit `e58dd043600587dbaf58ba315e7f2b38373eeb43`. The license is MIT. Copyright 2026 Lauren Tan. The full notice is `LICENSE` in this directory.

`SKILL.md` and the files in `references/feature-map-example` are adapted from the original. The steps and the generated skill's sections are the same. These parts changed:

- The skill is named `gs-create-verification-skill`, where the original is `create-verification-skill`.
- The generated skill writes every run's evidence to `.verify/<app>/<run-id>/` at the repo root, with a `run.md` index that records the commit SHA, branch, whether the working tree was clean, time, outcome, and each feature driven with its artifact files. `run.md` opens with `gs-verify-run-notes/1` YAML front matter that other tools can read, or with the run notes format the project's guidance names. It adds `.verify/` to `.gitignore`, and cleanup never removes it. The original let the generated skill name its own location and gave the index no fixed shape.
- The feature map example writes its proof under `.verify/notes/$RUN_ID/` and records each feature in `run.md`. The original wrote to `artifacts/<feature>/`.
- The generated skill goes in the project skills directory of the current harness, such as `.cursor/skills/`, `.claude/skills/`, or `.agents/skills/`, and in the one the repo already uses when this harness reads it. The original always wrote to `.cursor/skills/`.
- The last step points to the `gs-maintain-verification-skill` skill by name. The original named only the `/maintain-verification-skill` command.
- A "Who drives the app" section hands the live drive to one session on another model when the user names driver models or the project's guidance, such as `AGENTS.md`, lists them, and the harness can choose a model. The agent takes the first model on the list that the harness reaches, and drives the app itself when there is no list or the harness reaches none of them. The report names the model that drove and where it came from. The driver never edits the skill, and the agent checks its evidence in `.verify/` before trusting its report. Step 5 sends its proof run and every rerun after a fix to that driver. The original drove the app in the agent's own session.
- A new step 4 asks the user which models drive verification, suggests DeepSeek V4.1 Flash, GPT-6 Luna, and Gemini 4 Neon, and writes the answer to the project's guidance under `## Verification drivers`, replacing that section on later runs. The original had no such step.
- The skill can run again on a repo that already has a verification skill. It asks whether to change only the driver models or rebuild the skill in place, keeping what is still true. The original assumed no verification skill existed.
- Em dashes are replaced with colons, a comma, or a period.
- The description says what the skill does, then when to use it in plain phrases and by name, so a harness that routes on the description alone, such as Amp, can find it. It keeps `disable-model-invocation: true` and ends by saying to run only when the user asks for it.
