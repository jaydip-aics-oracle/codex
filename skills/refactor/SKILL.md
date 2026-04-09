---
name: refactor
description: Improve code structure and maintainability without changing behavior. Use when users ask to refactor code, clean code, make code modular, improve maintainability, or remove duplicate code.
---

# Refactor

## Objective

Refactor existing code to make it cleaner, modular, and easier to maintain while preserving current functionality.

## Workflow

1. Confirm behavior boundaries
- Identify existing inputs, outputs, side effects, and error semantics.
- Preserve public interfaces unless the user explicitly asks to change them.

2. Identify structural issues
- Find duplicate logic and repeated patterns.
- Find patchy or ad-hoc code blocks that should be consolidated.
- Find unclear naming and tangled function responsibilities.
- Find import issues: duplicates, unused imports, inconsistent ordering.

3. Apply minimal, behavior-preserving refactor
- Extract modular functions only when reuse or clarity justifies it.
- Remove duplicate logic by consolidating into a single implementation.
- Keep control flow straightforward and readable.
- Rename variables/functions to improve intent clarity.
- Keep edits scoped to the requested area; avoid speculative rewrites.

4. Improve operability
- Add targeted logging/debug statements where they improve traceability.
- Add basic error handling where failures are currently ambiguous or silent.
- Add type hints for new or modified functions where the language supports them.

5. Verify and return
- Run available tests/lint/type checks when possible.
- If tests cannot run, state that clearly.
- Summarize what changed and confirm behavior was kept unchanged.

## Constraints

- Do not change business logic or output behavior.
- Do not introduce helper functions unless they improve clarity/reuse materially.
- Do not add large abstractions for small code paths.
- Keep imports clean and non-duplicative.

## Refactor Checklist

Before finalizing, verify all are true:

- No duplicate imports.
- No duplicate logic.
- Modular functions where needed.
- Logging/debugging added where useful.
- Basic error handling added where needed.
- Type hints included for modified/new code when supported.
- Structure and naming are readable and maintainable.
