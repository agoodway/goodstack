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

Amp's subagents run on the session's model, so a second opinion needs a new thread. Start each pass as a new child orb thread on a model from a vendor other than the session's model's vendor. Do not set a premium mode or a larger orb.

### Pick a model the user already pays for

Amp bills a model to the user's own connection when one serves it, and to Amp credits otherwise. Pick the child's model so that its inference does not spend Amp credits unless the project allows it. The child's orb is metered compute and is billed on its own, whatever serves the model:

1. List the user's model provider connections with Amp's read-only tool for them, personal and workspace. Never create, activate, deactivate, or reorder a connection. When the list shows that the workspace forbids personal connections, or marks a personal connection as not applying, leave those personal connections out of every step below.
2. Find which active connections serve a model. When a connection has a model mapping, the mapping decides, whatever the connection's type: a pattern matches the model, the last matching line wins, and a leading `-` excludes. Amazon Bedrock is the exception: it serves a model only through an exact line for it, because Amp skips a Bedrock wildcard for a model whose Bedrock ID it does not know, and the list does not show which IDs it knows. When the mapping is empty, the connection serves its type's default: a subscription or API key serves its own vendor's models, such as a Claude subscription for `anthropic/*` or a ChatGPT subscription for `openai/*`, a router or Custom URL serves every model its provider offers, and Amazon Bedrock, Google Cloud Agent Platform, and Microsoft Foundry serve none. Treat a GitHub Copilot connection as serving nothing, because its models come from the user's GitHub account and the list does not show them. When the list fails, treat every model as served by nothing.
3. A model is covered when a connection other than Copilot serves it. Amp bills the first active connection that serves the model, trying personal connections before workspace ones and each list in `priority` order, 0 first. That connection is the payer.
4. From the models the thread tool lists, take the strongest one that is from another vendor and is covered, and note its payer. Skip a model whose description names a credential the user's connections do not meet, such as an API key from a verified organization, since a pass on it fails and drops this provider.
5. When none is covered, read `amp_credits` under `[review]` in `.goodstack.toml` as it is at the review's base, with `git show [base]:.goodstack.toml` as its own shell call, so a change cannot grant spending for its own review. The base is `HEAD` for uncommitted changes and the merge-base for `/gs-review [ref]`. For `/gs-review [ref]`, also read the key at the ref's tip with `git show [ref]:.goodstack.toml`, and allow spending only when both say `true`, so turning it off on the target branch takes effect at once, and turning it on reaches an older branch only after that branch rebases onto or merges the commit. When a command fails, the key is missing, or it is `false`, this provider is unusable: move to the next one in the host's row, and say in the report that the Amp thread was skipped because no subscription covers another vendor's model. With `true`, take the strongest model from another vendor and bill Amp credits.

Label the provider in the report with its payer, such as `Amp thread on gpt-6.2-astra (ChatGPT subscription)`. When an active GitHub Copilot connection, or an Amazon Bedrock connection with a wildcard that matches the model, comes before the payer in routing order, add `, unless GitHub Copilot serves it` or `, unless Amazon Bedrock serves it`, as in `(Anthropic API key, unless Amazon Bedrock serves it)`. Either can serve the model in fact, and neither spends Amp credits on inference. When the model is not covered, write `(Amp credits, unless GitHub Copilot serves it)` when the user has an active Copilot connection, and `(Amp credits)` otherwise.

Three limits stay outside the skill's control, and the label names the payer the skill expects, not a guarantee. When the workspace forbids personal connections but the list does not show it, Amp skips the personal connection the skill named and may bill Amp credits. A subscription that reaches its usage limit continues on Amp credits unless a workspace admin turns on Block Amp-Billed Inference, and the list does not show how much is left. On Enterprise pricing, Amp can charge a fee from Amp credits on tokens the user's own connections serve.

The child runs in a fresh orb that starts from the project's default branch, so it cannot see the change until it downloads this thread's changed files, which cover committed branch work as well as uncommitted edits. Put this before the pass prompt, with this thread's ID filled in:

```text
You are a read-only reviewer. Before reading any code, download the changed files of thread [this thread's ID] into the checkout with overwrite on, and delete the files that thread deleted. The diff below is the source of truth; where a downloaded file disagrees with it, trust the diff. Do not edit other files, commit, push, open pull requests, or create threads. End your turn with only the rows the pass asks for.
```

The orb is disposable, so nothing the child does reaches the user's working tree. Wait for the child with the thread wait tool, with the 10-minute timeout, then read its final message from the thread and use the rows exactly as written. A child that errors, times out, or asks for input makes this provider unusable.

## Claude subagent on another model

Only for a Claude host with no external provider. If the runtime lets you choose a subagent's model, launch a generic subagent on the most capable Claude model that is not the host's. This is a cross-tier opinion from the same vendor, weaker than a cross-vendor one.
