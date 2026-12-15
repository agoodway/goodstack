---
name: gs-status-report
description: "Show progress toward the current goal in a small text diagram, then summarize what remains. Use when the user says where are we, catch me up, give me a status report, what's left to do, what do we need to finish, or names gs-status-report. Only when the user asks for it."
disable-model-invocation: true
---

# Status report

Report on the work the user names, or the current task if they name none. Follow the latest agreed goal, including changes of direction. If you cannot tell which task they mean, ask one short question.

## Check the facts

Start with the conversation. When a fact could change the report, check the nearest available evidence, such as the current diff, an existing test result, a draft, or a review decision. Keep the check brief and read-only. Do not run new tests, change files, or start the next step.

Distinguish what someone did from what they verified. A passing test on an earlier revision tells you only about that revision. If you cannot confirm something that matters, say what remains unknown.

## Draw progress first

Start the reply with a fenced plain text diagram. Pick the smallest view that shows where the work stands. Use a timeline for a sequence, a tree for parallel work, or a flow diagram when one step depends on several others. A single line is enough for one milestone.

Label outcomes in the user's terms. Mark each milestone with `✓` for complete, `◐` for in progress, `○` for remaining, `◆` for blocked, or `?` for unknown. Make the current step easy to spot. Skip implementation details and estimated percentages.

```text
✓ Draft the survey
│
◆ Approve the questions  ← Blocked
│
○ Send the survey
```

## Explain what matters

Aim for 100 words or fewer, with a maximum of 150 words for the whole report. Omit empty sections and avoid repeating the diagram.

- **Goal.** State what the user wants to achieve in one sentence.
- **Status.** Explain what the evidence establishes and what gap remains. Skip the history of the work.
- **Next steps.** Put the first useful action first. Number the steps in dependency order. If the goal is met, say so and stop.
- **Blocked on.** Name the missing input or decision and who can provide it, if known. Make any request for the user's help specific.
