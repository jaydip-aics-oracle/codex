# Personal Subagents

These custom agents live in `~/.codex/agents/` and are available to Codex through the `/agent` workflow.

## Recommended flows

- General non-trivial execution: `general_orchestrator` first, then let it choose the worker flow
- New feature: `general_orchestrator` -> `repo_scout` and `code_mapper` -> `proposal_planner` if needed -> `new_feature_builder` -> `auth_task_runner` -> `code_reviewer`
- Complex feature or migration: `general_orchestrator` -> `proposal_planner` -> `web_researcher` and `docs_researcher` and `repo_scout` and `code_mapper` -> `complex_fixer` -> `auth_task_runner` -> `deep_reviewer`
- Bug or regression: `general_orchestrator` -> `repo_scout` and `debugger` and `code_mapper` -> `bug_fixer_fast` or `complex_fixer` -> `auth_task_runner`
- Small bug fix: `fast_triage` -> `bug_fixer_fast` -> `auth_task_runner`
- Refactor: `fast_triage` -> `code_mapper` -> `rewrite_refactor` -> `auth_task_runner`
- Research and proposal: `proposal_planner` -> `web_researcher` -> `docs_researcher`
- Latest external info: `fast_triage` -> `web_researcher` or `docs_researcher`
- High-risk review: `requirements_breakdown` or `proposal_planner` -> `deep_reviewer`

## Agent roles

- `general_orchestrator`: manager that classifies the task, delegates intelligently, and owns the final answer
- `repo_scout`: quick repo finder on `gpt-5.4-nano` for likely files and fix surfaces
- `fast_triage`: rapid intake, complexity sorting, and next-step routing
- `requirements_breakdown`: `gpt-5.4-pro` requirement shaper for implementation-ready specs
- `proposal_planner`: research-first planner for complex tasks and execution proposals
- `code_mapper`: traces real code paths and likely change surfaces
- `rewrite_refactor`: behavior-preserving rewrites and maintainability work
- `implementer`: default coding worker for features and bug fixes
- `new_feature_builder`: `gpt-5.4-pro` builder for net-new features and new tasks
- `bug_fixer_fast`: fast lane for straightforward bug fixes
- `complex_fixer`: high-effort implementation and repair worker for risky tasks
- `code_reviewer`: `gpt-5.3-codex` reviewer for normal code review and regression review
- `debugger`: reproduces failures and isolates root cause before code changes
- `auth_task_runner`: runs authenticated checks, tests, builds, and smoke verification
- `web_researcher`: gathers latest authoritative external information
- `docs_researcher`: validates behavior against official docs and guides
- `deep_reviewer`: performs high-stakes review and second-opinion analysis

## Notes

- Global subagent concurrency is controlled in `~/.codex/config.toml` under `[agents]`.
- Global instruction routing is controlled in `~/.codex/AGENTS.md`.
- Reusable prompt templates live in `~/.codex/templates/`.
- Bitbucket workspace-specific templates live in `~/.codex/templates/bitbucket/`.
- Global orchestration skill lives in `~/.codex/skills/global-subagent-orchestration/`.
- Read-only agents are for exploration, planning, and review.
- `workspace-write` agents can run local commands and, where instructed, make changes.
