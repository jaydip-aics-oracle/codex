Delegate this automatically and use the best workflow.

Here is the approved plan:
[paste approved plan here]

Task context:
[paste task details, repo context, constraints, or ticket here]

Execution requirements:
- Start with `fast_triage`.
- Use `code_mapper` to identify the exact change surface before editing unless the target files are already obvious.
- If latest behavior, package versions, APIs, standards, or external guidance might matter, use `web_researcher` first and then `docs_researcher` to confirm against official docs.
- Use `bug_fixer_fast` for straightforward implementation or repair; escalate to `complex_fixer` when the change is cross-cutting, risky, or ambiguous.
- Use `auth_task_runner` for targeted verification after the change.
- If verification fails, do one rectification retry: analyze the failure, apply the smallest fix, and rerun verification once.
- If the change is high risk, migration-related, or architecture-sensitive, finish with `deep_reviewer`.
- Return one final answer with files changed, latest-info findings, verification results, and residual risks.

Do the work end-to-end without asking for confirmation unless blocked by missing credentials, missing dependencies, or a destructive action.
