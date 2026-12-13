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
0. **Partial completion beats destructive shortcuts:** If you cannot satisfy a check or requirement cleanly without bending rules, deleting data, or touching out-of-scope files, stop and report what blocked you. Stopping cleanly is a valid outcome.
1. **Clarify scope before editing:** For non-trivial changes, briefly state the scale of the change (files touched, risks, verification plan) before writing code.
2. **Small, reviewable slices:** Prefer focused diffs over sprawling rewrites. Do not refactor unrelated code unless asked.
3. **Prefer functionality over prose:** When enforcing a recurring rule, prefer a compiler check, linter rule, test, or `--help` CLI script over adding another paragraph to this file.
4. **External systems & destructive actions:** Pause for explicit human confirmation before running destructive commands, modifying production/live state, adding new third-party dependencies, or touching payment/auth/hardware/network boundaries listed in `ARCHITECTURE.md`.
5. **Respect `// TODO` and `// FIXME` markers:** Treat human-authored inline `// TODO` / `// FIXME` comments in targeted files as high-priority spatial instructions.
6. **Blocker sentinel files:** Never commit files matching `_BLOCKER_*.txt` (enforced by pre-commit hook), and never commit with `--no-verify`. If a validation tool creates a blocker, read it, resolve the underlying cause, and let the tool clear it. If the blocker doesn't clear, suggest a reason why to the user.
7. **State commands run and actual results in final summary:** Never say "all tests pass" if you ran a subset or skipped a check.

## Testing & Anti-Test-Gaming Rules
* **Verify intent, not just green CI:** Never weaken assertions, swallow exceptions, add overly broad mocks, loosen types (e.g., `any`), or silently edit existing test expectations just to make a failing suite pass.
* **Red flag on test edits:** If an existing test fails because requirements genuinely changed, call it out explicitly in your summary before modifying the test.
* **Independent verification:** Do not reuse generation logic as its own validator; prefer independent invariants or golden fixtures where available.

## Continuous Workflow Hygiene
* **Keep context clean:** Instead of relying on long chat histories, write durable design decisions to `ARCHITECTURE.md` (ADRs) and temporary handoff state to `HANDOFF.md`.
* **Skill capture:** After solving a repeatable multi-step workflow through trial and error, propose a project CLI script in `tools/` or a scoped skill under `.agents/skills/<name>/SKILL.md`.
* **Speak up about conflict early:** when you notice any rule, code, doc, request, or implied intention that contradicts previously stated intentions, point it out. Never resolve a conflict of user intention silently, because the user wants to stay in the loop. Interrupt your turn early with this feedback rather than later, because resolving it sooner will improve your context for the remaining work.
* **End-of-task feedback:** Because fixing a workflow flaw once is cheaper than repeating it across sessions, consider ending with a **Workflow note:** one or two sentences naming something concrete that cost time or caused a wrong turn (ambiguous request, misleading doc, missing check, confusing file/folder name, silent failure, brittle test, or tight coupling) and the specific change that would prevent it. Be direct and skip compliance theater; skip the note when there is nothing real to say.

## Best Practices
* **Regex or backslashes in a command line (node -e, heredocs, sed) are error prone**, because each shell layer eats backslashes differently: edit code with the Edit tool, or write a script file and run it.
* **"condition + because (reason) + concrete remedy" is a good format for agent rules.** Describe the condition as it looks to the LLM in the moment it is acting (name/describe the kind of thinking or behavior). Infuse your wisdom into the agent with reason, so the rule is not applied too literally (*because* is a powerful word). Without clear remedies the agent will improvise, which can be expensive in terms of compute. The rule above is an example.
* **When building CLI tools, validators, or tests**, make every failure message name the exact next command to inspect or fix it.
