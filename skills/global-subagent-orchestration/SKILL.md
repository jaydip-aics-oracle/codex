---
name: global-subagent-orchestration
description: Use when handling non-trivial software work across bug fixes, new features, project setup, migrations, research-first tasks, or verification-heavy execution and you need to classify the task, choose the right subagent flow, and minimize back-and-forth.
---

# Global Subagent Orchestration

Use this skill to generalize subagent routing across repos and stacks.

## Quick start

1. Classify the task:
   - `bug-fix-existing-project`
   - `feature-existing-project`
   - `new-project-or-setup`
   - `migration-or-cross-cutting-change`
   - `refactor`
   - `review-only`
   - `research-only`
2. If the task is trivial and isolated, stay single-agent.
3. Otherwise delegate and keep one manager responsible for the final answer.

## Model lanes

- `gpt-5.4-nano`: use for quick repo scouting, likely-file discovery, and lightweight route discovery.
- `gpt-5.4-mini` with `high` reasoning: use for verification runs.
- `gpt-5.3-codex`: use for existing-code exploration, implementation, bug fixing, refactoring, and code review.
- `gpt-5.4`: use for deep planning, hard debugging, official-doc research, internet finding, and high-stakes architecture review.
- `gpt-5.4-pro`: use for orchestration, requirement shaping, net-new feature implementation, greenfield work, and complex risky coding.

## Default workflows

### Bug fix in an existing project

Use `repo_scout` first for a fast fix-surface scan, then `code_mapper`.
If the root cause is unclear, run `debugger` in parallel.
Then use `bug_fixer_fast`.
Finish with `auth_task_runner`.
Add `code_reviewer` only when the change is risky or cross-cutting.

### New feature in an existing project

Use `repo_scout` and `code_mapper` first.
If the spec or architecture is unclear, use `proposal_planner`.
Use `docs_researcher` or `web_researcher` only when external behavior or freshness matters.
Implement with `new_feature_builder`.
Finish with `auth_task_runner`, then `code_reviewer`.

### New project or setup

Start with `proposal_planner`.
Use `docs_researcher` and `web_researcher` for framework, package, or provider decisions.
Implement with `new_feature_builder` when the scope is straightforward, otherwise `complex_fixer`.
Finish with `auth_task_runner`.

### Migration or cross-cutting change

Start with `proposal_planner`.
Run `docs_researcher`, `web_researcher`, `repo_scout`, and `code_mapper` as needed.
Implement with `complex_fixer`.
Finish with `auth_task_runner`.
Use `deep_reviewer` for final risk review.

### Refactor

Use `code_mapper` first, then `rewrite_refactor`, then `auth_task_runner`.

## Execution rules

- Prefer parallel subagents for independent research, docs verification, and code mapping.
- Keep fixers narrow. Do not let research agents edit code.
- After a failed verification, do one rectification retry if the failure is actionable and the safe fix is small.
- Return one synthesized final answer rather than raw worker output.
