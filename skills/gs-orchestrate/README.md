# gs-orchestrate

This skill keeps one long-lived session coordinating many jobs, whether they run in subagents, Amp orbs, T3 Code threads, cloud agents, or on other machines. The session briefs each worker, tracks every job in a Markdown ledger on disk, and checks each result against the live branch, pull request, and worker before it calls the job done. It survives compaction and restarts by rereading the ledger, and it hands off to a fresh session with a short note. It merges, closes, archives, and deletes nothing until you say which items to act on.

## Use cases

- You keep one thread open for hours that sends mixed jobs to subagents, orbs, and threads, and you want none of their results missed.
- The coordinating session compacted or restarted, and you want it to rebuild its state from disk and check what the workers did meanwhile.
- The coordinating session's context is running long, and you want to move the work to a fresh session without losing jobs or decisions.

## Install

The source is `agoodway/goodstack`. From a local checkout, pass that directory instead of `agoodway/goodstack`.

List the skills in this repo.

```bash
npx skills add agoodway/goodstack --list
```

Install this skill into the current project.

```bash
npx skills add agoodway/goodstack --skill gs-orchestrate
```

To install every skill in this repo, see [Install](https://github.com/agoodway/goodstack#install) in the root README.

A local checkout uses the directory as the source.

```bash
npx skills add /path/to/goodstack --list
npx skills add /path/to/goodstack --skill gs-orchestrate
```

Add `-g` to install into your user skill directory instead of the current project.

## Usage

Ask the session to orchestrate, or call the skill directly.

```
/gs-orchestrate
```

Name the goal and when to stop, such as "orchestrate these six tickets until each has a ready pull request". To pick up after compaction or in a new session, name the ledger, such as "use gs-orchestrate and resume from .scratch/orchestrate/2026-12-20-billing.md".

The skill keeps its ledger where it outlives the session's machine. In Amp, that is an artifact, since an idle orb can be deleted along with its ignored and temp files. Elsewhere, it writes to a folder the harness restores after a restart, then to `.scratch/orchestrate/` when Git already ignores that path, and to the system temp directory otherwise. It tells you the exact location. It never edits `.gitignore` and never commits the ledger.

The skill only keeps the session in order. It hands a job to `gs-swarm`, `gs-triage-prs`, `gs-review`, `gs-council`, or `gs-openspec-implement-tickets` when that skill is installed, and uses `gs-status-report` for status summaries. It runs in Claude Code, Codex, Cursor, Amp, T3 Code, and other harnesses with subagent tools. Without subagent tools, it runs jobs one at a time and says so.

## Source

The skill is original to this repo. It answers workflow failure modes discussed in Theo Browne's talk "/swarm is amazing (kinda)" on the "Theo - t3.gg" channel, at https://www.youtube.com/watch?v=XR8DKGE-fMM, and draws on common patterns for coordinating many agents. The wording is original, and no text is copied from the talk's transcript.
