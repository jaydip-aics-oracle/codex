# Codex Capability Cheatsheet

## Purpose

This is a short reference for what capabilities are typically available in this Codex environment, what is runtime-provided, what is configurable, and how to think about them without assuming every hidden tool exists in every session.

## Core idea

There are two classes of capability:

- runtime-provided capabilities
- user-configurable capabilities

Runtime-provided capabilities may appear or differ depending on the environment running Codex.
User-configurable capabilities are the parts you can shape persistently through `~/.codex`.

## Runtime-provided capabilities

These are usually injected by the current Codex runtime and are not guaranteed to be user-toggleable from `config.toml`.

### Shell execution

Use for:

- repo inspection
- command output
- builds
- tests
- local verification

Typical examples:

- `rg`
- `sed`
- `ls`
- `git`
- `pytest`
- `npm`
- `docker`

### Patch editing

Use for:

- file edits
- creating files
- updating config

Typical behavior:

- precise file diffs
- safer than ad-hoc write commands

### Web access

Use for:

- current information
- release notes
- official docs
- versions
- external verification

Typical behavior:

- search
- open pages
- cite sources

### Parallel tool wrappers

Use for:

- multiple file reads at once
- multiple shell reads at once
- grouped inspection work

Typical behavior:

- speeds up non-conflicting inspection
- should not be used for conflicting writes

### Subagents

Use for:

- planning
- research
- repo scouting
- coding
- review
- verification

Important note:

- subagents are runtime-driven and orchestrated by the parent agent
- they are not simply a static config feature

### MCP access

Use for:

- external structured tools
- docs servers
- service connectors
- repo or product specific helper systems

Important note:

- availability depends on which MCP servers are configured and active

## User-configurable capabilities

These are the parts you can shape persistently under `~/.codex`.

### Global guidance

Files:

- `~/.codex/AGENTS.md`

Use for:

- global workflow rules
- model lanes
- steering discipline
- capability defaults

### Repo-local guidance

Files:

- `<repo>/AGENTS.md`
- `<repo>/AGENTS.override.md`

Use for:

- repo-specific commands
- service entrypoints
- verification rules
- deployment constraints
- stronger local steering

### Custom subagents

Files:

- `~/.codex/agents/*.toml`

Use for:

- manager pattern
- repo scouting
- research
- coding lanes
- verification lanes

### Skills

Files:

- `~/.codex/skills/**`

Use for:

- reusable workflow knowledge
- reference material
- bundled guidance

### Profiles

File:

- `~/.codex/config.toml`

Use for:

- model defaults
- sandbox defaults
- approval defaults
- named working modes

Current named profiles:

- `manager-pro`
- `scout-nano`
- `research-5-4`
- `existing-code-codex`
- `new-feature-pro`
- `review-codex`
- `verify-mini`

### MCP servers

File:

- `~/.codex/config.toml`

Use for:

- making external tool servers available when supported by the runtime

Current configured example:

- `openaiDeveloperDocs`

### Aliases

File:

- `~/.codex/config.toml`

Use for:

- repeated workflow prompts
- shorthand invocation patterns

Current aliases:

- `orchestrate`
- `bugfix`
- `feature`
- `setup`
- `research`
- `verify`
- `review`
- `refactor`

### Notification hooks

File:

- `~/.codex/config.toml`

Use for:

- completion signals for long workflows

Current hook:

- macOS notification through `osascript`

## Model lane summary

- `gpt-5.4-nano`: quick finding and routing
- `gpt-5.4-mini`: verification
- `gpt-5.3-codex`: existing-code work and review
- `gpt-5.4`: planning, docs, web, deep debugging, deep review
- `gpt-5.4-pro`: manager, requirement shaping, new features, risky coding

## Safe mental model

Use this rule:

- assume runtime tools may vary
- assume `AGENTS.md`, profiles, aliases, MCP config, and custom agents persist
- use runtime tools opportunistically when present
- do not hardcode assumptions that every hidden tool exists in every session

## What to do when you want “more capability”

If you want stronger behavior, prefer this order:

1. update `AGENTS.md`
2. add or refine a subagent
3. add a repo-level `AGENTS.md`
4. add a profile or alias
5. add or configure an MCP server

Do not start by bloating the global prompt with a long list of assumed hidden tools.

## Final shortcut

Think of the environment like this:

- runtime gives tools
- config gives habits
- agents give roles
- repo docs give local rules

That is the stable way to reason about Codex capability.
