# ARCHITECTURE.md — Repo-Native Memory & System Design

> **Template instructions:** Copy this file to the root of a new repository and keep it current as the system evolves. Record *why* decisions exist and *where* invariants live—point to source files and `--help` tools instead of duplicating code or prose.

## 1. Purpose, Scope, and Non-Goals
* **Problem solved:** {{What real problem this system solves}}
* **Target users / environment:** {{Who runs it, on what OS/runtime/hardware}}
* **Explicit non-goals:**
  * {{Non-goal 1 — prevents scope creep and speculative abstractions}}
  * {{Non-goal 2}}
* **Product Taste:** {{2–3 crisp sentences guiding UX/design tradeoffs deterministic checks can't enforce}}

## 2. System Topology & Data Flow
Describe the primary flow from entry point to output so a human (or fresh agent) can trace state mutations quickly during an Ownership Audit:

```
[Entry Point / UI / CLI] --> [Validation Layer] --> [Core Domain Logic] --> [Persistence / External Output]
```

* **Entry points:** `{{path/to/entry}}`
* **Where input validation happens:** `{{path/to/validation}}`
* **Where state mutates / persists:** `{{path/to/state_or_storage}}`

## 3. Repository Layout (Implicit Specification)
Keep directory and file names self-explanatory so the filesystem itself communicates intent:

| Path | Responsibility | Allowed Dependencies |
| :--- | :--- | :--- |
| `src/domain/` | Pure core logic and invariants | Standard library only (no UI, no I/O) |
| `src/adapters/` | Storage, network, external APIs | `src/domain/` |
| `src/ui/` (or `src/cli/`) | User/agent interface layer | `src/domain/`, `src/adapters/` |
| `tools/` | Project-local agent-first CLIs (`--help`) & custom linters | Dev/build scripts |
| `tests/` | Unit, integration, property/golden-fixture tests | Test harness + fixtures |

## 4. Inviolable Architectural Invariants
List the rules that must *never* break—and point to the deterministic check enforcing each one:

1. **{{Invariant 1, e.g., Domain purity}}:** {{Description}} — *Enforced by:* `{{linter or test file}}`
2. **{{Invariant 2, e.g., Schema/data validity}}:** {{Description}} — *Enforced by:* `{{validator CLI or test}}`
3. **{{Invariant 3, e.g., No unverified external side effects}}:** {{Description}} — *Enforced by:* `{{sandbox/mock/check}}`

## 5. External Systems & Trust Boundaries
Every interface where code touches external state, networks, finances, credentials, or physical reality requires heightened human scrutiny and incremental testing:

| Interface | Side Effects / Real-World Risk | Validation / Safeguard |
| :--- | :--- | :--- |
| `{{e.g., Database / File Storage}}` | Data loss or corruption | Migrations tested on copy; dry-run mode |
| `{{e.g., Third-Party API / Auth}}` | Billing, rate limits, credential leakage | Least-privilege keys; timeouts; explicit mocks in CI |
| `{{e.g., Hardware / Shell / MCP}}` | Physical or local-machine damage | Sandbox isolation; human approval gate |
| `{{e.g., web fetches, third-party READMEs, issue text}}` | prompt-injection boundary | Isolate read/write privileges and sensitive information from agents doing research |

## 6. Canonical Exemplars (copy these not legacy)
LLM agents don't struggle with syntax, they struggle with style. Name a few code files to imitate, otherwise the LLM may faithfully reproduce your worst legacy patterns. If the owner has not yet identified these exemplars, ask them to do so, and update this section with the file names.

## 7. Custom Harness & CLI Tooling
Prefer lightweight, self-documenting CLIs in `tools/` over prose instructions or bloated protocol integrations. Run `<tool> --help` for full flags:

| Tool | Purpose | Token / Workflow Benefit |
| :--- | :--- | :--- |
| `tools/{{validate.*}}` | Project-specific linting & invariant checks | Deterministic feedback loop; zero prompt prose |
| `tools/{{query.*}}` | Domain-specific search over large data files | Avoids loading large files into the context window |
| `tools/{{qa-cli.*}}` | Headless client / batch test runner | Enables repeatable automated QA & regression checks |

> **Note:** Every script in `tools/` should emit both `--help` usage and next-step remediation hints on failure.

## 8. Known Failure Modes & Pre-Mortem Notes
Record critical assumptions and what happens when they break:
* **Assumption:** {{e.g., Inputs fit in memory / network latency < 200ms}}
  * **Failure mode:** {{What breaks if violated}}
  * **Mitigation:** {{Timeout, streaming, circuit breaker, or explicit error}}

## 9. Architecture Decision Records (ADRs)
Short, dated entries explaining *why* a choice was made and *what was rejected*—so neither humans nor agents accidentally undo deliberate tradeoffs later.

### ADR-001: {{Short Decision Title}} ({{YYYY-MM-DD}})
* **Context:** {{What forced a decision}}
* **Decision:** {{What we chose}}
* **Alternatives rejected:** {{Option B — rejected because ...}}
* **Consequences / revisit trigger:** {{Tradeoffs accepted, and what condition would justify revisiting}}
