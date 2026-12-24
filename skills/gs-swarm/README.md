# gs-swarm

This skill runs many small, independent changes in parallel. The changes come from a hunt through the codebase or from a list you give it. It starts one worker per item in its own branch and worktree, and each worker proves its change with a before and after result and commits it on that local branch. The skill stops there, with a table of the winning branches and their proof. You can then merge selected branches into a local integration branch, or push branches and open pull requests if you ask. It merges, pushes, and deletes nothing until you choose.

## Use cases

- You want a sweep of small wins with a number to prove each one, such as faster tests, a smaller bundle, or less memory, and you want each win on its own local branch.
- You have a list of independent items with a check that proves each one, such as a dozen API migrations, lint cleanups, or dead exports, and you want them done in parallel.
- You want to review the winning branches and merge the ones you pick into a local integration branch.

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

Name the goal and the check that proves each change. The check is a number that must move by more than its noise, such as "swarm this repo for test suite speedups, measured by the CI test time", or a command that must go from failing to passing, such as "swarm the unused exports until `knip` reports none". The skill refuses one big feature, one hard bug, planning, tightly coupled work, a repository where workers cannot check their own changes, and a harness with no subagent tools.

The skill runs in Claude Code, Codex, Cursor, Amp, and other harnesses with subagent tools. Workers run in worktree subagents, Amp orbs, T3 Code threads, or worktrees the skill creates with `git worktree add`. After the run, you can merge selected branches into a local integration branch, leave the branches for later, or ask the skill to push them and open pull requests. Each pull request description carries the worker's before and after proof, and when you ask, the same proof also goes in a `verification-report` GitHub pull request artifact tied to the worker's commit. Artifacts are a GitHub.com public preview that each reviewer turns on under Feature preview. To vet and sort a batch of pull requests after that, the skill points you to `gs-triage-prs` when it is installed.

## Source

The skill is original to this repo. The idea comes from Theo Browne's talk "/swarm is amazing (kinda)" on the "Theo - t3.gg" channel, at https://www.youtube.com/watch?v=XR8DKGE-fMM. The skill takes the workflow ideas from the talk and puts them in new words. No text comes from the talk's transcript.
