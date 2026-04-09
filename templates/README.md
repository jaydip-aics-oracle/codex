# Codex Prompt Templates

These templates are designed for your personal subagent pack in `~/.codex/agents/`.

## How to use

- Copy one template into a new Codex prompt.
- Replace the bracketed placeholders.
- Keep the first line intact when possible so `AGENTS.md` recognizes the prompt as delegation permission.

## Template list

- `delegate-implement.md`: default end-to-end implementation prompt
- `delegate-research-plan-implement.md`: research-first execution for complex work
- `delegate-bugfix.md`: bug fix with reproduction, fix, rectification retry, and verification
- `delegate-latest-info-verify.md`: latest-info plus official-doc verification before implementation
- `delegate-plan-only.md`: produce the best execution proposal before any code change
- `bitbucket/`: stack-specific templates tailored to your current Bitbucket workspace

## Notes

- If the plan is already approved, prefer `delegate-implement.md`.
- If freshness matters, prefer `delegate-research-plan-implement.md` or `delegate-latest-info-verify.md`.
- If the bug is small and concrete, prefer `delegate-bugfix.md`.
