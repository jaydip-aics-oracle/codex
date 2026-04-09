Delegate this automatically. Latest information and official guidance are required before implementation.

Task:
[paste task here]

Why freshness matters:
[paste dependency, API, version, standard, vendor change, or external behavior concern here]

Required workflow:
- `fast_triage`
- `web_researcher` first for latest releases, versions, breaking changes, and current guidance
- `docs_researcher` second for official documentation and migration guidance
- `code_mapper` if local code changes are required
- `bug_fixer_fast` or `complex_fixer` only after the external facts are confirmed
- `auth_task_runner` for verification

Requirements:
- Include exact versions, dates, and authoritative sources in the reasoning.
- Separate confirmed facts from inferences.
- If latest information changes the implementation approach, follow the updated approach.
- Return the final result with the latest-info findings, code changes, verification, and remaining unknowns.
