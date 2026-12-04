# gs-maintain-verification-skill

This skill runs an upkeep pass on a project's verification skill and its feature map. Readers explain each feature from source and flag drift, then one live session drives every feature. The pass ends clean, changed with one pull request of proven corrections, or blocked with the reason.

It maintains a skill made by the companion `gs-create-verification-skill` skill, which is in this repo, or any project-local verification skill with a feature map. It looks for that skill in every project skills directory the repo has, such as `.cursor/skills/`, `.claude/skills/`, and `.agents/skills/`.

## Use cases

- The app changed and you want to know whether the verification skill still launches it and drives every feature.
- You want doc drift and harness gaps in the feature map fixed in one pull request. The skill reports product bugs to you and keeps them out of that pull request.
- You want a periodic audit that covers every feature from source and live, not only the ones that changed.

## Install

The source is `agoodway/goodstack`. From a local checkout, pass that directory instead of `agoodway/goodstack`.

List the skills in this repo.

```bash
npx skills add agoodway/goodstack --list
```

Install this skill into the current project.

```bash
npx skills add agoodway/goodstack --skill gs-maintain-verification-skill
```

To install every skill in this repo, see [Install](https://github.com/agoodway/goodstack#install) in the root README.

A local checkout uses the directory as the source.

```bash
npx skills add /path/to/goodstack --list
npx skills add /path/to/goodstack --skill gs-maintain-verification-skill
```

Add `-g` to install into your user skill directory instead of the current project.

## Usage

```
/gs-maintain-verification-skill
```

Run it in a repo that already has a verification skill. In a harness without slash commands, ask for it by name.

### Choose the driver models for a repo

By default the agent drives the app in its own session, on its own model. To hand the drive to another model, list driver models in the repo's guidance, such as `AGENTS.md`, in the order to try them. When that section is missing, this skill asks which models to use at the start of the pass, suggests the list below, and writes your answer there. The `gs-create-verification-skill` skill asks the same question. The agent uses the first one the harness can start a session on, and falls back to its own session when the harness reaches none. Models you name when you start the skill replace the list. The report says which model drove and where that choice came from.

```markdown
## Verification drivers

Drive verification runs on the first of these models the harness reaches:

1. DeepSeek V4.1 Flash, max effort.
2. GPT-6 Luna, high effort.
3. Gemini 4 Neon, low effort.
```

## Source

Lauren Tan wrote this skill. The original source is the pstack plugin in the [Cursor plugins repository](https://github.com/cursor/plugins/tree/e58dd043600587dbaf58ba315e7f2b38373eeb43/pstack/skills/maintain-verification-skill), path `pstack/skills/maintain-verification-skill`, commit `e58dd043600587dbaf58ba315e7f2b38373eeb43`. The license is MIT. Copyright 2026 Lauren Tan. The full notice is `LICENSE` in this directory.

`SKILL.md` is adapted from the original. The outcomes, edit scope, and steps are the same. These parts changed:

- The skill is named `gs-maintain-verification-skill`, where the original is `maintain-verification-skill`.
- The skill looks for the target in every project skills directory, such as `.cursor/skills/`, `.claude/skills/`, and `.agents/skills/`. The original looked in `.cursor/skills/`.
- The source wave uses the harness's subagent tools. When the harness has no subagents, the agent reads the feature files one at a time with the same read-only limits and the same return shape.
- Index hygiene checks where the verification skill writes evidence. Any location other than `.verify/<app>/<run-id>/` with a `run.md` index and `.verify/` in `.gitignore` is drift, and the pass moves it there. The live pass writes its own evidence to the same place. The edit scope allows one change outside the skill's directory, adding `.verify/` to the root `.gitignore`. The original let each skill name its own location and allowed no edits outside the skill's directory.
- When the project's guidance names a validator for feature files, index hygiene runs it on the feature map and fixes each error it lists. The original has no such check.
- The skill points to the `gs-create-verification-skill` skill by name. The original named only the `/create-verification-skill` command.
- A "Who drives the app" section hands the live drive to one session on another model when the user names driver models or the project's guidance, such as `AGENTS.md`, lists them, and the harness can choose a model. The agent takes the first model on the list that the harness reaches, and drives the app itself when there is no list or the harness reaches none of them. The report names the model that drove and where it came from. The driver never edits the skill, and the agent checks its evidence in `.verify/` before trusting its report. The live pass gives all driving to that driver, and the coordinator keeps triage and every edit. The original drove the app in the agent's own session.
- When the project's guidance has no `## Verification drivers` section, the pass asks which models drive verification, suggests DeepSeek V4.1 Flash, GPT-6 Luna, and Gemini 4 Neon, and writes the answer there. The edit scope allows that section as a second change outside the skill's directory. The original had no such question.
- Em dashes are replaced with colons, periods, or commas.
- The description says what the skill does, then when to use it in plain phrases and by name, so a harness that routes on the description alone, such as Amp, can find it. It keeps `disable-model-invocation: true` and ends by saying to run only when the user asks for it.
