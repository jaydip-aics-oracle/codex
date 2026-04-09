# Codex Subagent Operating Guide

## Purpose

This document captures the final global subagent pattern configured in `~/.codex`, how to use it, which model lane handles which kind of work, and what repo-level modifications are needed when a project needs stricter steering.

## Current global pattern

The global behavior is controlled primarily by:

- `~/.codex/AGENTS.md`
- `~/.codex/config.toml`
- `~/.codex/agents/*.toml`
- `~/.codex/skills/global-subagent-orchestration/SKILL.md`
- `~/.codex/templates/`
- `~/.codex/templates/bitbucket/`

### Delegation rule

The current global rule treats any execution-oriented request as permission to delegate unless the user explicitly says:

- stay single-agent
- plan only
- no subagents

Execution-oriented requests include things like fix, debug, implement, build, create, set up, wire, integrate, migrate, review, analyze, add a feature, refactor, verify, and ship.

### Steering rule

The current pattern uses medium steering:

- the manager agent classifies the task
- the manager chooses the workflow
- the manager gives each worker a compact mode contract
- each worker has a strict lane and should hand back if the task drifts outside that lane

This is the closest Codex equivalent to a stronger “power steering” style workflow without repeating long role text on every message.

## Model lanes

### `gpt-5.4-nano`

Use for quick repo scouting and lightweight routing.

Agents:

- `repo_scout`
- `fast_triage`

When to use:

- finding likely files fast
- locating symbols, commands, and probable fix surfaces
- deciding the next worker without spending expensive tokens

### `gpt-5.4-mini`

Use for verification execution only.

Agents:

- `auth_task_runner`

When to use:

- running builds, tests, smoke checks, and verification commands
- collecting evidence after a change
- re-running validation after one rectification pass

### `gpt-5.3-codex`

Use for existing-code work and normal code review.

Agents:

- `code_mapper`
- `implementer`
- `bug_fixer_fast`
- `rewrite_refactor`
- `code_reviewer`

When to use:

- understanding an existing code path
- implementing scoped changes in an existing repo
- fixing known bugs in an existing codebase
- behavior-preserving refactors
- reviewing diffs for regressions and implementation quality

### `gpt-5.4`

Use for orchestration, planning, deep debugging, document research, internet finding, and deep review.

Agents:

- `general_orchestrator`
- `proposal_planner`
- `debugger`
- `web_researcher`
- `docs_researcher`
- `deep_reviewer`

When to use:

- deciding the best workflow
- planning ambiguous or multi-step work
- debugging unclear failures
- researching latest facts
- checking official documentation and migration guidance
- high-stakes architecture or risk review

### `gpt-5.4-pro`

Use for requirement shaping, net-new feature work, new tasks, and complex risky coding.

Agents:

- `requirements_breakdown`
- `new_feature_builder`
- `complex_fixer`

When to use:

- turning rough asks into implementation-ready specs
- building new features or new project surfaces
- handling risky, cross-cutting, or high-blast-radius changes

## Agent catalog

### Manager and routers

- `general_orchestrator`: top-level manager for non-trivial execution
- `repo_scout`: fast repo scan for likely files and commands
- `fast_triage`: lightweight intake and routing

### Planning and research

- `requirements_breakdown`: requirement shaping and acceptance criteria
- `proposal_planner`: planning and sequencing for complex tasks
- `web_researcher`: latest dated external findings
- `docs_researcher`: official-doc verification

### Coding lanes

- `code_mapper`: existing-code impact mapping
- `implementer`: scoped existing-code implementation
- `bug_fixer_fast`: straightforward existing-code bug fixes
- `rewrite_refactor`: behavior-preserving refactor work
- `new_feature_builder`: net-new features and new project/setup work
- `complex_fixer`: risky or cross-cutting implementation and repair

### Review and verification

- `code_reviewer`: normal code review
- `deep_reviewer`: high-stakes architecture and migration review
- `auth_task_runner`: verification, builds, tests, smoke checks

## Default task patterns

### Bug fix in an existing project

Recommended flow:

`general_orchestrator` -> `repo_scout` + `code_mapper` -> `debugger` if needed -> `bug_fixer_fast` -> `auth_task_runner` -> `code_reviewer` if needed

Use this when:

- the work is inside an existing repo
- the bug is a regression or bounded behavior issue
- the fix should stay narrow

Escalate to `complex_fixer` if:

- blast radius is large
- multiple services or modules are involved
- the root cause implies redesign

### New feature in an existing project

Recommended flow:

`general_orchestrator` -> `repo_scout` + `code_mapper` -> `proposal_planner` if unclear -> `docs_researcher` or `web_researcher` if needed -> `new_feature_builder` -> `auth_task_runner` -> `code_reviewer`

Use this when:

- the repo already exists
- the work adds new behavior or a new surface
- architecture or external behavior may matter

### New project, setup, or greenfield task

Recommended flow:

`general_orchestrator` -> `proposal_planner` -> `docs_researcher` + `web_researcher` -> `new_feature_builder` or `complex_fixer` -> `auth_task_runner`

Use this when:

- bootstrapping a new repo
- creating a new service or app
- wiring infrastructure, dependencies, or scaffolding

### Complex migration or risky implementation

Recommended flow:

`general_orchestrator` -> `proposal_planner` -> `web_researcher` + `docs_researcher` + `code_mapper` -> `complex_fixer` -> `auth_task_runner` -> `deep_reviewer`

Use this when:

- the change is cross-cutting
- external APIs, framework changes, or migration guidance matter
- the operational risk is non-trivial

### Refactor

Recommended flow:

`general_orchestrator` -> `code_mapper` -> `rewrite_refactor` -> `auth_task_runner`

Use this when:

- behavior should stay the same
- the goal is structure, readability, or maintainability

### Review-only

Recommended flow:

`general_orchestrator` -> `code_reviewer`

Optional parallel evidence workers:

- `code_mapper`
- `docs_researcher`

Use `deep_reviewer` instead of `code_reviewer` when:

- the change is high risk
- it is a migration or architecture decision
- security or operational risk dominates

## How to use the setup

### Best prompt style

Use direct execution-oriented prompts. The current global rules treat those as delegation permission.

Good examples:

- `Fix this bug in the current repo.`
- `Add this feature to the existing project.`
- `Set up a new FastAPI service in this repo.`
- `Review this change and verify it.`
- `Investigate this failing flow and implement the fix.`

If you want stronger delegation certainty, use:

- `Delegate this automatically and use the best workflow.`
- `Research first, then implement.`
- `Fix this properly and verify it.`

### Expected behavior

For non-trivial work, the manager should:

1. classify the task
2. choose the right lane
3. spawn the right workers
4. keep workers in their lanes
5. run verification
6. do one rectification retry if verification fails and the fix is small and safe
7. return one final synthesized answer

## Repo-level modifications needed

### Add local steering where needed

If a repo needs stricter or more specific behavior, add one of these near the repo root:

- `AGENTS.md`
- `AGENTS.override.md`

Use local files for:

- repo-specific commands
- required verification order
- environment constraints
- branch or deployment rules
- team-specific coding rules
- stronger enforcement for one repo without bloating the global file

### What to put in a repo-level `AGENTS.md`

Keep it short and practical. Include:

- project purpose
- dominant stack
- primary run/build/test commands
- key service entry points
- required environment setup
- constraints on migrations, credentials, or deployment
- when to use smoke checks vs full tests
- repo-specific handoff rules if one worker flow is preferred

### Good repo-level examples

For a Python/FastAPI/MCP repo:

- exact test command
- lint command
- service startup command
- where env vars and credentials come from
- what counts as sufficient verification

For a Docker Compose repo:

- affected services
- startup order
- healthcheck expectations
- when to verify one service vs the full stack

For a Terraform repo:

- provider and module layout
- non-destructive validation commands
- what may require credentials or a real plan
- risk review requirements before apply-level work

For a frontend repo:

- build and lint commands
- route/component entrypoints
- whether UI verification is visual, test-driven, or both

## Bitbucket stack pattern detected

The current Bitbucket workspace patterns this setup was tuned around are:

- Python backends using FastAPI, LangGraph, FastMCP, OCI, Oracle DB, and OpenAI-related tooling
- MCP server/client style repos
- OCI Terraform infrastructure
- React/Vite frontends
- Next.js frontends
- Oracle JET plus Electron UI
- Docker Compose multi-service development flows

Relevant templates already created:

- `~/.codex/templates/delegate-implement.md`
- `~/.codex/templates/delegate-research-plan-implement.md`
- `~/.codex/templates/delegate-bugfix.md`
- `~/.codex/templates/bitbucket/python-fastapi-mcp-oci.md`
- `~/.codex/templates/bitbucket/terraform-oci.md`
- `~/.codex/templates/bitbucket/docker-compose-fullstack.md`
- `~/.codex/templates/bitbucket/react-vite-ui.md`
- `~/.codex/templates/bitbucket/nextjs-ui.md`
- `~/.codex/templates/bitbucket/oracle-jet-electron.md`

## Limits of the current setup

- Codex still does not become a fully autonomous always-spawn system.
- The strongest effect comes when the prompt is execution-oriented.
- Repo-level `AGENTS.md` files are the right way to tighten behavior further.
- Global rules should stay compact; project-specific enforcement belongs near the repo.

## Hidden tools and capability strategy

There are two different categories of capability:

### Runtime-provided capabilities

These come from the current Codex/chat runtime and are not something `config.toml` can force on permanently:

- shell execution
- patch editing
- web browsing and search
- subagent spawning and orchestration
- MCP resource access
- docs-specific helper tools
- parallel tool wrappers

These can exist in one session and be absent or different in another session.

### Configurable capabilities

These can be made persistent through your local setup:

- `AGENTS.md` guidance
- repo-level `AGENTS.md` and `AGENTS.override.md`
- custom subagents in `~/.codex/agents/`
- MCP servers in `config.toml`
- profiles in `config.toml`
- aliases in `config.toml`
- notification hooks in `config.toml`

### Recommended strategy

Do not try to encode every hidden tool by name into the global prompt.
Instead:

- keep a short capability reminder in global `AGENTS.md`
- document the stable capability categories
- configure persistent things through profiles, MCP, aliases, and subagents
- let runtime-only tools be used opportunistically when they are actually available

This avoids brittle prompts that assume a tool exists in every session.

## Recommended maintenance

- Keep `~/.codex/AGENTS.md` stable and compact.
- Update agent TOML files only when model lanes or worker responsibilities change.
- Add repo-level `AGENTS.md` files only where a repo truly needs stricter behavior.
- Update templates when a new repeated workflow shows up more than once.
- Revisit model routing only when you see repeated misclassification or role drift.

## Final operating summary

Use this simple rule:

- `nano` finds
- `mini` verifies
- `5.3-codex` works inside existing code and reviews it
- `5.4` thinks, plans, researches, and orchestrates
- `5.4-pro` shapes requirements and builds new or risky things

That is the final global pattern currently configured.

## Advanced config adoption

The current `config.toml` now adopts the high-value parts worth carrying forward from external training examples, adapted to this local setup:

- global OpenAI docs MCP under `mcp_servers.openaiDeveloperDocs`
- a notification hook through `osascript`
- subagent-pattern aliases for orchestrate, bugfix, feature, setup, research, verify, review, and refactor
- a default `manager-pro` profile using `gpt-5.4-pro` with `high` reasoning
- task-specific profiles:
  - `scout-nano`
  - `research-5-4`
  - `existing-code-codex`
  - `new-feature-pro`
  - `review-codex`
  - `verify-mini`

### Why these were adopted

- a global docs MCP is useful because official-doc research is now a first-class part of the workflow.
- a notification hook is useful because long multi-agent workflows can complete in the background and you want a visible completion signal.
- subagent-pattern aliases are useful because your repeated workflows are stable enough to encode as shorthand prompts.
- task-specific profiles are useful because your actual working pattern is not one-model-fits-all:
  - orchestration and research differ from coding
  - existing-code work differs from new-feature work
  - review differs from verification
- the default orchestrator profile now uses `gpt-5.4-pro`, because the manager should stay on the stronger model.

### What was intentionally not adopted

The external training examples also show patterns like logging customization, rate limiting blocks, and alternative providers. Those were not applied globally here because they are lower-value than model/profile routing for your current workflow, and some are more environment-specific than your active setup needs right now.
