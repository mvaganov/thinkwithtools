# AGENTS.md — Project Constitution & Harness Rules

> **Template instructions:** Copy this file to the root of a new repository, fill in the `{{PLACEHOLDERS}}`, and delete unused sections. Keep this file **short and high-signal**—every line loads into every session from turn one. Add rules reactively when an agent repeats a real mistake, and prune rules that become obsolete.

## Project Identity
* **Purpose:** {{One-sentence description of what this project does and for whom}}
* **Non-goals:** {{What this project deliberately refuses to do}}
* **Core references:** Read `ARCHITECTURE.md` before changing module boundaries, data schemas, or external integrations. See `SPEC.md` (or `docs/specs/`) for active feature specs.

## Commands (Source of Truth)
Run these deterministic checks before declaring any task done:
* **Install / setup:** `{{INSTALL_CMD}}`
* **Build / typecheck:** `{{BUILD_CMD}}`
* **Lint / static checks:** `{{LINT_CMD}}`
* **Unit & regression tests:** `{{TEST_CMD}}`
* **Project CLI tools:** Inspect `tools/` and run `<tool> --help` for usage before writing ad-hoc scripts.

## Working Agreement
1. **Clarify scope before editing:** For non-trivial changes, briefly state the scale of the change (files touched, risks, verification plan) before writing code.
2. **Small, reviewable slices:** Prefer focused diffs over sprawling rewrites. Do not refactor unrelated code unless asked.
3. **Prefer functionality over prose:** When enforcing a recurring rule, prefer a compiler check, linter rule, test, or `--help` CLI script over adding another paragraph to this file.
4. **External systems & destructive actions:** Pause for explicit human confirmation before running destructive commands, modifying production/live state, adding new third-party dependencies, or touching payment/auth/hardware/network boundaries listed in `ARCHITECTURE.md`.
5. **Respect `// TODO` and `// FIXME` markers:** Treat human-authored inline `// TODO` / `// FIXME` comments in targeted files as high-priority spatial instructions.
6. **Blocker sentinel files:** Never commit files matching `_BLOCKER_*.txt` (enforced by pre-commit hook), and never commit with `--no-verify`. If a validation tool creates a blocker, read it, resolve the underlying cause, and let the tool clear it. If the blocker doesn't clear, suggest a reason why to the user.

## Testing & Anti-Test-Gaming Rules
* **Verify intent, not just green CI:** Never weaken assertions, swallow exceptions, add overly broad mocks, loosen types (e.g., `any`), or silently edit existing test expectations just to make a failing suite pass.
* **Red flag on test edits:** If an existing test fails because requirements genuinely changed, call it out explicitly in your summary before modifying the test.
* **Independent verification:** Do not reuse generation logic as its own validator; prefer independent invariants or golden fixtures where available.

## Session Hygiene & Continuous Improvement
* **Keep context clean:** Write durable design decisions to `ARCHITECTURE.md` (ADRs) and temporary handoff state to `HANDOFF.md` rather than relying on long chat histories.
* **Skill capture:** If you solve a repeatable multi-step workflow through trial and error, propose a project CLI script in `tools/` or a scoped skill under `.agents/skills/<name>/SKILL.md`.
* **End-of-task feedback:** The owner is cost-conscious, and invests in learning good agentic-development habits: a habit fixed once is cheaper than the same mistake repeated across sessions. Spending a few tokens to point out a costly pattern is worth it. When finishing a task, end with **Workflow note:** one or two sentences naming something concrete that cost time or caused a wrong turn (ambiguous request, misleading doc, missing check, confusing file/folder name, silent failure, brittle test, or tight coupling) and the specific change that would prevent it. Be direct; skip the note when there is nothing real to say. Propose larger process or architectural changes as a short plan.

## Speak up about conflicts and drift
Clarity beats momentum. Say so, in a sentence or two, when:
* two rules or docs disagree, code and a doc disagree, or a request contradicts stated design intent;
* a rule is being stretched: you are about to narrow, stub, exempt or re-record a check, or work around a limit, to make something pass;
* something implies a directive nobody stated: a tool result, error, hook, flag file, test name or default that pushes toward an action, or has a consequence the owner may not expect;
* a change has a knock-on effect on a design goal (a removed limit, a new default, a renamed concept).
If the conflict decides design or is hard to undo, stop and ask. Otherwise take the most reasonable reading, say which one, and continue. Report it under **Conflict:** (separate from the Workflow note): quote both sources and propose which wording or check should change. Never resolve a conflict silently by editing the rule, test or doc to fit the code.

## Best Practices
* **Regex or backslashes in a command line (node -e, heredocs, sed) are error prone**, because each shell layer eats backslashes differently: edit code with the Edit tool, or write a script file and run it.
