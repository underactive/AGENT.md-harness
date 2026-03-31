# Agent Documentation Harness

A generic, language-agnostic documentation template that makes any codebase
legible to AI coding agents. Drop these files into a greenfield project and
agents get a complete orientation system from day one.

## How it works

The harness uses **progressive disclosure**. AGENTS.md is the single entry
point — a routing table that links to specialized docs. Agents start there
and follow links only as needed, keeping context windows focused.

```
AGENTS.md (orientation map — agents read this first)
  ├── ARCHITECTURE.md          (system diagram, domains, design decisions)
  ├── docs/design-docs/        (core beliefs, architectural decisions)
  ├── docs/product-specs/      (user-facing behavior specs)
  ├── docs/exec-plans/         (execution plans for complex work)
  ├── docs/QUALITY_SCORE.md    (quality grades by domain)
  ├── docs/RELIABILITY.md      (failure modes, invariants, testing)
  ├── docs/SECURITY.md         (threat model, rules)
  ├── docs/DESIGN.md           (output & UI conventions)
  ├── docs/PRODUCT_SENSE.md    (product principles & taste)
  ├── docs/PLANS.md            (plan index & template)
  └── docs/HISTORY.md          (project timeline)
```

## Placeholder convention

All project-specific values use `{{PLACEHOLDER}}` syntax. This is
grep-friendly — run `grep -r '{{' .` to find everything that needs filling in.

| Placeholder | What to fill in |
|---|---|
| `{{PROJECT_NAME}}` | Your project name |
| `{{PROJECT_DESCRIPTION}}` | 1–2 sentence project description |
| `{{LANGUAGE}}` | Primary language and mode (e.g., "TypeScript (strict mode)") |
| `{{BOUNDARY_STRATEGY}}` | How you validate data at system edges |
| `{{TEST_STRATEGY}}` | Testing approach and co-location rules |
| `{{LOGGING_STRATEGY}}` | Logging format and conventions |
| `{{NAMING_CONVENTIONS}}` | File, type, and function naming rules |
| `{{FILE_SIZE_LIMIT}}` | Maximum file length before splitting |
| `{{IMPORT_RULES}}` | Dependency direction and import conventions |
| `{{TEST_COMMAND}}` | Command to run tests (e.g., `npm test`, `go test ./...`) |
| `{{LINT_COMMAND}}` | Command to run linting (e.g., `npm run lint`, `golangci-lint run`) |

## Setup checklist

1. Copy the contents of `AGENT.md-harness/` into your project root
2. Search-and-replace `{{PROJECT_NAME}}` with your project name
3. Fill in remaining `{{PLACEHOLDER}}` values in AGENTS.md
4. Fill in ARCHITECTURE.md with your system diagram and domains
5. Fill in docs/PRODUCT_SENSE.md with your user persona and principles
6. Fill in docs/SECURITY.md and docs/RELIABILITY.md for your domain
7. Review docs/design-docs/core-beliefs.md — keep, edit, or extend

## File guide

| File | Type | Purpose |
|---|---|---|
| **AGENTS.md** | Fill once, update as conventions change | Agent entry point. Orientation table + repo conventions + workflow |
| **ARCHITECTURE.md** | Fill once, update as architecture evolves | System diagram, domain layers, design decisions |
| **CLAUDE.md** | Fill once | Claude Code-specific entry point (references AGENTS.md) |
| **README.md** | Fill once, update regularly | User-facing project documentation |
| docs/**DESIGN.md** | Fill once | Output and UI conventions |
| docs/**HISTORY.md** | Living document | Project timeline — update at milestones |
| docs/**PLANS.md** | Living document | Execution plan index + template |
| docs/**PRODUCT_SENSE.md** | Fill once, revisit quarterly | Product principles and user persona |
| docs/**QUALITY_SCORE.md** | Living document | Quality grades by domain — update on every ship |
| docs/**RELIABILITY.md** | Fill once, update as failure modes are discovered | Failure modes, invariants, testing strategy |
| docs/**SECURITY.md** | Fill once, update as threat model evolves | Threat model, security rules, sensitive files |
| docs/design-docs/**index.md** | Living document | Design decision index |
| docs/design-docs/**core-beliefs.md** | Fill once | Agent-first operating principles |
| docs/product-specs/**index.md** | Living document | Product spec index + writing guide |
| docs/product-specs/**_template.md** | Reference | Spec template — copy for each new feature |
| docs/exec-plans/**tech-debt-tracker.md** | Living document | Known tech debt inventory |
| docs/generated/**README.md** | Living document | Index of generated/maintained data schemas |
