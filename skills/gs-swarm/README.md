# gs-swarm

This skill hunts a codebase for many small, independent improvements. It starts one worker per candidate, and each worker proves its win with before and after numbers and opens its own pull request. The skill then scores each pull request for win size and shipping risk, has models from other families vet it, and sorts it into ship, fix, hold, or drop. It merges, closes, and deletes nothing.

## Use cases

- You want a sweep of small wins with a number to prove each one, such as faster tests, a smaller bundle, or fewer lint warnings, and you want each win in its own pull request.
- You have a batch of agent pull requests from a hunt and want them scored, vetted by other models, and sorted before you merge any.

## Install

The source is `agoodway/goodstack`. From a local checkout, pass that directory instead of `agoodway/goodstack`.

List the skills in this repo.

```bash
npx skills add agoodway/goodstack --list
```

Install this skill into the current project.

```bash
npx skills add agoodway/goodstack --skill gs-swarm
```

To install every skill in this repo, see [Install](https://github.com/agoodway/goodstack#install) in the root README.

A local checkout uses the directory as the source.

```bash
npx skills add /path/to/goodstack --list
npx skills add /path/to/goodstack --skill gs-swarm
```

Add `-g` to install into your user skill directory instead of the current project.

## Usage

Ask for a swarm in your request, or call the skill directly.

```
/gs-swarm
```

Name the goal and the metric that proves a win, such as "swarm this repo for test suite speedups, measured by the CI test time". The skill refuses one big feature, one hard bug, planning, a known list of tickets, a repository where workers cannot check their own changes, and a harness with no subagent tools.

The skill runs in Claude Code, Codex, Cursor, Amp, and other harnesses with subagent tools. Workers run in worktree subagents, Amp orbs, T3 Code threads, or worktrees the skill creates with `git worktree add`. The sweep uses `gs-council` when it is installed, and starts its own reviewers without it.

## Source

The skill is original to this repo. The idea comes from Theo Browne's talk "/swarm is amazing (kinda)" on the "Theo - t3.gg" channel, at https://www.youtube.com/watch?v=XR8DKGE-fMM. The skill takes the workflow ideas from the talk and puts them in new words. No text comes from the talk's transcript.
