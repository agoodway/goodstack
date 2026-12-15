# gs-status-report

This skill shows progress toward a goal in a small text diagram. A short report follows with what the agent could verify, what comes next, and where the work is stuck.

## Use cases

- You return to a long conversation and want to pick up where you left off.
- You want to know which parts of a feature passed testing before you ship it.
- You want to see which decisions still hold up a plan.

## Install

Install the skill into the current project.

```bash
npx skills add agoodway/goodstack --skill gs-status-report
```

From a local checkout, use the path to the repository.

```bash
npx skills add /path/to/goodstack --skill gs-status-report
```

Add `-g` to install into your user skill directory. To install every skill, see [Install](https://github.com/agoodway/goodstack#install) in the root README.

## Usage

Ask "Where are we?" or name the work you want to catch up on.

```text
/gs-status-report
/gs-status-report What's left before we can ship Google sign-in?
```

The agent checks existing evidence and stops after the report.

## Example

```text
✓ Implement Google sign-in
│
✓ Test locally
│
◆ Configure production  ← Blocked
│
○ Verify live sign-in
```

**Goal**

Customers can sign in with Google on the live site.

**Status**

Local tests passed for new and returning customers. We haven't verified either case on the live site.

**Next steps**

1. Ask the project owner for access to the production OAuth settings.
2. Register the live callback URL.
3. Try both sign-in cases on the live site.

**Blocked on**

Only the project owner can grant access.
