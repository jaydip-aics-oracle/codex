Delegate this automatically. Research first, then implement using the best workflow.

Task:
[paste task here]

Context:
[paste repo, ticket, acceptance criteria, constraints, or links here]

Required workflow:
- `proposal_planner` first
- `web_researcher` for latest relevant information
- `docs_researcher` for official docs, migration guides, and vendor guidance
- `code_mapper` for local code understanding and exact change surface
- choose `bug_fixer_fast` or `complex_fixer` based on complexity and blast radius
- `auth_task_runner` for verification
- `deep_reviewer` if the risk is high

Execution rules:
- Run independent research and mapping tasks in parallel when safe.
- Prefer official documentation over blogs or forum posts.
- If the research changes the implementation approach, explain that clearly before coding.
- If verification fails, do one rectification pass and retry.
- Return only the final synthesized result with research findings, implementation summary, verification, and residual risks.
