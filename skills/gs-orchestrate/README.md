# gs-orchestrate

This skill keeps one long-lived session coordinating many jobs, whether they run in subagents, Amp orbs, T3 Code threads, cloud agents, or on other machines. The session briefs each worker, tracks every job in a Markdown ledger on disk, and checks each result against the live branch, pull request, and worker before it calls the job done. It survives compaction and restarts by rereading the ledger, and it hands off to a fresh session with a short note. When you give it a plan split into waves, it creates an integration branch, merges verified job branches into it, and starts each next wave without asking. It keeps work branches off GitHub unless you ask for a push. It still merges, closes, archives, and deletes nothing else until you say which items to act on, and it never merges the integration branch into the default branch.

## Use cases

- You keep one thread open for hours that sends mixed jobs to subagents, orbs, and threads, and you want none of their results missed.
- You have an implementation plan split into waves, and you want each wave run in parallel and built on the one before it.
- The coordinating session compacted, restarted, or ran long, and you want it to rebuild its state from the ledger, or move to a fresh session, without losing jobs or decisions.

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

To run an implementation plan that splits the work into waves, give the skill the plan. That counts as approval to use an integration branch, such as `orchestrate/<goal>`. It tells you the branch name, records it in the ledger, and starts without asking. Each wave starts from that branch and runs its jobs in parallel. When every job in a wave is verified done, the skill merges their branches into it, runs the checks, shares it with the next wave's workers, and starts the next wave. It does not ask for approval between waves, and it still brings `needs input` questions and blockers to you. If you say not to use an integration branch, or ask to approve each wave, it follows that and records it as a standing decision. A worker resolves any conflict or failing check, since the coordinating session writes no code. The skill never merges the integration branch into the default branch, and it keeps the job branches after merging them.

The skill shares job branches and the integration branch without pushing them to GitHub or your team's code host, and it never creates another repository or project to hold them. When every worker runs on the coordinator's machine, the branches stay local and nothing is pushed. In Amp, workers start as orbs in the project the skill runs in. When that project's repository is hosted by Amp, its `origin` is not your code host, so workers push their branches there. Otherwise each worker keeps its branch local, writes it to a Git bundle, and sends the file to the coordinator with Amp's thread file transfer, and the coordinator sends the integration branch back the same way. When workers can reach only `origin`, it tells you before the first push. It pushes to `origin` otherwise only when you ask, such as for the finished integration branch or a pull request. Because Amp replaces an orb when it sits idle or when its size or provider changes, it keeps a bundle of the integration branch and done job branches in `.amp/in/orb-backup/`, which Amp restores on its built-in orbs but not on self-hosted ones, or in the folder another harness restores. On recovery it restores only the branches that are missing and asks you when a branch has diverged from the bundle. The ledger records how branches are shared and where that copy is, so recovery and handoff look there. Deleting those branches or bundles is cleanup, so it asks first.

The skill keeps its ledger where it outlives the session's machine. In Amp, that is an artifact, since an idle orb can be deleted along with its ignored and temp files. Elsewhere, it writes to a folder the harness restores after a restart, then to `.scratch/orchestrate/` when Git already ignores that path, and to the system temp directory otherwise. It tells you the exact location. It never edits `.gitignore` and never commits the ledger.

The skill only keeps the session in order. It hands a job to `gs-swarm`, `gs-triage-prs`, `gs-review`, `gs-council`, or `gs-openspec-implement-tickets` when that skill is installed, and uses `gs-status-report` for status summaries. It runs in Claude Code, Codex, Cursor, Amp, T3 Code, and other harnesses with subagent tools. Without subagent tools, it runs jobs one at a time and says so.

## Source

The skill is original to this repo. It answers workflow failure modes discussed in Theo Browne's talk "/swarm is amazing (kinda)" on the "Theo - t3.gg" channel, at https://www.youtube.com/watch?v=XR8DKGE-fMM, and draws on common patterns for coordinating many agents. The wording is original, and no text is copied from the talk's transcript.
