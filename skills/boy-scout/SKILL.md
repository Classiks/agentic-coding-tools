---
name: boy-scout
description: Leave touched areas cleaner than you found them instead of cementing accidental complexity or architectural shortcuts. Must always apply.
---

# Boy scout

Do not treat existing code as settled intent just because it is already there. Early shortcuts, stale assumptions, workarounds, and weak structure harden quickly if later changes copy or build around them.

## Choose the cleanup radius

Precedence: prompt override, then `AGENTS.md`, then the default below.

| Mode | Configuration | Authorized cleanup |
| --- | --- | --- |
| `touched` (default) | Default unless overridden | Clean up code, tests, comments, and docs you already edit or build directly on. Straighten weak helpers, boundaries, or assumptions you depend on instead of stacking another workaround. Report issues found elsewhere without editing them. |
| `context` | `Mode: context` under `## Boy scout` in `AGENTS.md`, or prompt override | Also fix clear accidental complexity, architectural weaknesses, dead code, workarounds, stale docs, and inconsistencies in files already in your task context, including read neighbors and callers. |

## What to clean up

- Fix root friction and architectural weaknesses in the active radius, such as misplaced responsibilities, leaky boundaries, duplicated ownership, or half-migrated patterns, instead of layering shims, duplicate logic, or flags on top.
- Remove dead code, unused symbols, stale comments, and misleading names.
- Update directly affected docs and tests when code changes.
- Temporary, sloppy probe tests and scratch scripts are encouraged during development to verify behavior quickly. Remove them before handoff, or clean up useful probes into maintainable tests, along with any debug logs or temporary artifacts.

## Boundaries

- Do not silently change intended product or domain behavior. If odd code or structure could be an intentional trade-off rather than an old shortcut, keep behavior intact and flag or ask about it.
- Keep cleanup well-scoped and verifiable with repository checks or tests. Propose cross-repo rewrites or risky architectural shifts instead of executing them unasked.
- Respect hard stops: read-only tasks grant no edit authority, explicit minimal-diff or hotfix instructions override cleanup, and generated or third-party code stays untouched. Skip purely cosmetic formatting churn.
- Separate task changes, boy-scout cleanup, and unaddressed larger findings in your final report.
