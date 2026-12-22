# gs-triage-prs

This skill triages a batch of open pull requests. It snapshots each one, finds the ones that overlap and the order to merge them in, and scores value and shipping risk on separate scales. Models from other families vet each pull request read-only, and the skill sorts the batch into ship, fix, hold, and drop. It merges, closes, edits, and deletes nothing.

When a pull request carries GitHub pull request artifacts, a GitHub.com public preview, and the `gh pr-artifact` extension is installed, the snapshot reads them as the author's evidence. A row's note says when an artifact is tied to an older commit than the snapshotted head, and such an artifact does not count as proof for the current diff. The skill does not install the extension, and it never publishes, edits, or deletes an artifact.

## Use cases

- A parallel run opened a stack of pull requests, including ones opened when you asked `gs-swarm` to push and open them, and you want to know which to merge before you read them all.
- Dependabot or a team's review queue has piled up, and you want the safe merges split from the ones that need a fix or a decision.
- Several pull requests touch the same code, and you want to know which to keep and the order to merge them in.

## Install

The source is `agoodway/goodstack`. From a local checkout, pass that directory instead of `agoodway/goodstack`.

List the skills in this repo.

```bash
npx skills add agoodway/goodstack --list
```

Install this skill into the current project.

```bash
npx skills add agoodway/goodstack --skill gs-triage-prs
```

To install every skill in this repo, see [Install](https://github.com/agoodway/goodstack#install) in the root README.

A local checkout uses the directory as the source.

```bash
npx skills add /path/to/goodstack --list
npx skills add /path/to/goodstack --skill gs-triage-prs
```

Add `-g` to install into your user skill directory instead of the current project.

## Usage

Name the pull requests, give a filter, or say nothing to triage every open pull request.

```
/gs-triage-prs
/gs-triage-prs #101 #102 #107
/gs-triage-prs everything from Dependabot
```

The skill returns one table sorted by bucket, then by value within each bucket, with the overlaps, the merge order, and the model families that vetted the batch. Value and risk each run from 1 to 5. Risk measures shipping the exact diff, so a pull request is low risk only when you would merge it as is, and green CI alone does not qualify it. For a single pull request, the skill points you to `gs-review` or `gs-council` unless you ask for triage scores.

The skill runs in Claude Code, Codex, Cursor, Amp, and other harnesses. It vets with `gs-council` when that skill is installed, and starts its own read-only reviewers with the harness's subagent tools without it. When the harness reaches only one model family, the hand off says so.

## Source

The skill is original to this repo. The idea comes from Theo Browne's talk "/swarm is amazing (kinda)" on the "Theo - t3.gg" channel, at https://www.youtube.com/watch?v=XR8DKGE-fMM. The wording is original, and no text is copied from the talk's transcript.
