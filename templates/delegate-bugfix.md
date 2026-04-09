Fix this properly and delegate automatically.

Bug:
[paste bug report, stack trace, failing test, or symptom here]

Environment:
[paste branch, repo, runtime, repro steps, or constraints here]

Requirements:
- Start with `fast_triage`.
- If root cause is unclear, use `debugger` and `code_mapper` in parallel.
- If the bug is straightforward once understood, fix with `bug_fixer_fast`.
- If the issue is cross-cutting, regression-prone, or unclear, escalate to `complex_fixer`.
- Use `auth_task_runner` for targeted verification.
- If verification fails, do one rectification retry and rerun verification once.
- Include latest official guidance only if it is relevant to the bug.
- Return the root cause, fix summary, verification evidence, and residual risks.

Do not stop at analysis. Carry the work through fix and verification unless blocked.
