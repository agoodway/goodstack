# gs-review second-opinion providers

Read Availability and timeouts, then only the section for the provider you are about to use.

## Contents

- Availability and timeouts
- Grok headless
- Claude headless
- Amp thread on another vendor's model
- Claude subagent on another model

## Availability and timeouts

Before the first pass, check that the provider exists, and skip it without attempting a pass if it does not:

- Grok headless: `command -v grok` succeeds
- Claude headless: `command -v claude` succeeds
- Amp thread: you are an Amp agent with a tool that creates a thread on a chosen model, and this thread runs in an Amp project

Give every pass a 10-minute timeout, using the shell call's timeout for a CLI and the thread wait tool's timeout for an Amp thread. A pass that times out, fails, or returns no usable review makes that provider unusable for the rest of the review; move to the next one in the host's row.

## Grok headless

Run each pass as a new Grok CLI process in single-turn headless mode, with the prompt as one argument:

```text
grok --cwd [repository root] --permission-mode dontAsk --sandbox strict --tools read_file,list_dir,grep --deny 'MCPTool(*)' --disable-web-search --no-subagents --output-format plain -p "[pass prompt]"
```

The tool allowlist lets Grok inspect the changed files while withholding edit and shell tools. Keep MCP and web access disabled, and run Grok inside both its strict sandbox and any read-only sandbox supplied by the host.

## Claude headless

Run each pass as a new Claude Code process from the repository root, with the prompt on stdin:

```text
claude -p --tools Read,Grep,Glob --permission-mode dontAsk --strict-mcp-config --no-session-persistence < [pass prompt file]
```

`--tools` limits Claude to read-only file tools, and `--strict-mcp-config` with no MCP config loads no MCP servers. Write the prompt file outside the repository so it never appears in the change.

## Amp thread on another vendor's model

Amp's subagents run on the session's model, so a second opinion needs a new thread. Start each pass as a new child orb thread, and set its model to the strongest one the thread tool lists from a vendor other than the session's model's vendor. Do not set a premium mode or a larger orb.

The child runs in a fresh orb that starts from the project's default branch, so it cannot see the change until it downloads this thread's changed files, which cover committed branch work as well as uncommitted edits. Put this before the pass prompt, with this thread's ID filled in:

```text
You are a read-only reviewer. Before reading any code, download the changed files of thread [this thread's ID] into the checkout with overwrite on, and delete the files that thread deleted. The diff below is the source of truth; where a downloaded file disagrees with it, trust the diff. Do not edit other files, commit, push, open pull requests, or create threads. End your turn with only the rows the pass asks for.
```

The orb is disposable, so nothing the child does reaches the user's working tree. Wait for the child with the thread wait tool, with the 10-minute timeout, then read its final message from the thread and use the rows exactly as written. A child that errors, times out, or asks for input makes this provider unusable.

## Claude subagent on another model

Only for a Claude host with no external provider. If the runtime lets you choose a subagent's model, launch a generic subagent on the most capable Claude model that is not the host's. This is a cross-tier opinion from the same vendor, weaker than a cross-vendor one.
