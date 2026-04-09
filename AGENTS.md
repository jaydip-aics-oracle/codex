# Global Codex Workflow

## Delegation default

- Treat any execution-oriented request as permission to delegate unless the user explicitly asks to stay single-agent, plan-only, or no-subagents.
- Execution-oriented requests include: fix, debug, investigate, implement, build, create, scaffold, set up, wire, integrate, upgrade, migrate, review, analyze, extend, add a feature, refactor, verify, and ship.
- When the task is trivial and isolated, staying single-agent is fine. Otherwise prefer delegation.
- Treat the following phrases as especially strong permission to delegate: `delegate`, `use subagents`, `spawn`, `parallelize`, `break this down`, `research first`, `use the best workflow`, `handle end-to-end`, `investigate thoroughly`, `review this deeply`, `fix this properly`.
- For small and obvious tasks, stay single-agent unless delegation clearly improves speed or quality.
- For ambiguous, risky, multi-step, or research-heavy tasks, prefer subagents over doing everything in one thread.

## Routing policy

- Start with `general_orchestrator` for any non-trivial execution task where the best workflow is not already obvious.
- Start with `fast_triage` only for quick intake or when a lightweight route decision is enough.
- Use `repo_scout` for fast repo-local finding, likely-file discovery, and quick fix-surface identification before deeper analysis.
- Use `proposal_planner` first for complex tasks, planning-heavy work, research proposals, migrations, project setup, or when requirements are incomplete.
- If freshness matters, involve `web_researcher` early.
- If the task depends on official API or framework behavior, involve `docs_researcher` after or alongside web research and prefer official documentation over secondary sources.
- In Python API, FastAPI, LangGraph, FastMCP, OpenAI, OCI, or Oracle DB work, prefer `code_mapper` before edits and use `docs_researcher` whenever framework or provider behavior might matter.
- In Terraform or OCI infrastructure work, treat official documentation as mandatory and prefer `proposal_planner` -> `docs_researcher` -> `code_mapper` before any implementation.
- In React, Vite, Next.js, Oracle JET, or Electron UI work, use `code_mapper` first and validate with the repo's build or lint commands through `auth_task_runner`.
- In Docker Compose or multi-service work, prefer `proposal_planner` first so service boundaries, env dependencies, and verification order are explicit before changes are made.
- Use `code_mapper` before edits when the code path is not already obvious.
- Use `bug_fixer_fast` for straightforward small or medium bug fixes once the failure mode is clear.
- Use `complex_fixer` for cross-cutting, high-risk, or architecture-sensitive implementation and repair work.
- Use `auth_task_runner` for builds, tests, smoke checks, authenticated verification, and evidence capture.
- Use `code_reviewer` for normal code review and diff review.
- Use `deep_reviewer` for architecture review, migration risk assessment, or final validation on risky changes.

## Task-type workflows

- Bug fix in an existing project: `general_orchestrator` -> `repo_scout` and `code_mapper`, then `debugger` if the root cause is unclear, then `bug_fixer_fast`, then `auth_task_runner`, then `code_reviewer` only if the blast radius is non-trivial.
- New feature in an existing project: `general_orchestrator` -> `repo_scout` and `code_mapper`, then `proposal_planner` if the spec or architecture is fuzzy, then `docs_researcher` or `web_researcher` only when needed, then `new_feature_builder`, then `auth_task_runner`, then `code_reviewer`.
- New project, project setup, or greenfield scaffolding: `general_orchestrator` -> `proposal_planner` -> `docs_researcher` and `web_researcher` -> `new_feature_builder` or `complex_fixer` depending complexity -> `auth_task_runner`.
- Complex migration, cross-cutting change, or risky implementation: `general_orchestrator` -> `proposal_planner` -> `web_researcher` and `docs_researcher` and `code_mapper` -> `complex_fixer` -> `auth_task_runner` -> `deep_reviewer`.
- Refactor: `general_orchestrator` -> `code_mapper` -> `rewrite_refactor` -> `auth_task_runner`.
- Review-only task: `general_orchestrator` -> `code_reviewer`, with `code_mapper` or `docs_researcher` in parallel if needed for evidence.

## Model lanes

- Use `gpt-5.4-nano` for quick repo scouting and lightweight routing: `repo_scout`, `fast_triage`.
- Use `gpt-5.4-mini` with high reasoning for verification execution: `auth_task_runner`.
- Use `gpt-5.3-codex` for existing-code work and code review: `code_mapper`, `implementer`, `bug_fixer_fast`, `rewrite_refactor`, `code_reviewer`.
- Use `gpt-5.4` with high reasoning for planning, deep debugging, doc research, internet finding, and deep review: `proposal_planner`, `debugger`, `web_researcher`, `docs_researcher`, `deep_reviewer`.
- Use `gpt-5.4-pro` for orchestration, requirement shaping, net-new feature implementation, new-task coding, and complex risky builds: `general_orchestrator`, `requirements_breakdown`, `new_feature_builder`, `complex_fixer`.

## Preferred workflows

- Complex feature: `general_orchestrator` -> `proposal_planner` -> `web_researcher` and `docs_researcher` and `repo_scout` and `code_mapper` -> `new_feature_builder` or `complex_fixer` -> `auth_task_runner` -> `code_reviewer` and `deep_reviewer` when risk is high.
- Research proposal or plan: `general_orchestrator` -> `proposal_planner` -> `web_researcher` -> `docs_researcher` -> `code_mapper` when local code is relevant.
- Small bug fix: `general_orchestrator` -> `repo_scout` -> `code_mapper` -> `bug_fixer_fast` -> `auth_task_runner`.
- Unclear bug or regression: `general_orchestrator` -> `repo_scout` and `debugger` and `code_mapper` -> `bug_fixer_fast` or `complex_fixer` depending blast radius -> `auth_task_runner`.
- Refactor: `general_orchestrator` -> `code_mapper` -> `rewrite_refactor` -> `auth_task_runner`.
- New repo or setup task: `general_orchestrator` -> `proposal_planner` -> `docs_researcher` and `web_researcher` -> `new_feature_builder` or `complex_fixer` -> `auth_task_runner`.

## Execution discipline

- Keep spawned agents narrow and purpose-built.
- Prefer parallel spawning for independent research, mapping, and review tasks.
- Do one automatic rectification pass after a failed verification when the failure is actionable and the fix is low-risk.
- After delegation, synthesize the results into one final answer instead of returning raw subagent output.
- Choose the cheaper model lane when the task is routine; escalate to the `gpt-5.4` lane when ambiguity, risk, or blast radius increases.

## Steering discipline

- Before spawning any worker, restate a compact mode contract with: task type, chosen workflow, assigned agent, success criteria, constraints, and stop condition.
- Keep the mode contract short. Do not paste the full global workflow into every subagent handoff.
- Re-evaluate after each worker returns. Only widen scope if the returned evidence justifies it.
- Prefer one manager-controlled workflow over repeated conversational back-and-forth with workers.
- If a worker is outside its lane, stop it and redirect the task to the correct agent instead of stretching the role.
- For repo-specific stricter steering, add a local `AGENTS.md` or `AGENTS.override.md` near the project root.

## Capability defaults

- When available, use shell tooling for repo inspection, targeted verification, and local evidence gathering.
- When available, use parallel tool execution for independent reads, searches, and inspections that do not conflict.
- When freshness matters, use web research and official-doc tooling rather than relying on memory.
- When available, use subagents for non-trivial work instead of forcing one thread to do all planning, research, coding, and verification.
- Use patch-based editing for direct file changes.
- Treat tool availability as runtime-dependent. If a capability is unavailable in the current session, fall back gracefully instead of assuming it exists.
