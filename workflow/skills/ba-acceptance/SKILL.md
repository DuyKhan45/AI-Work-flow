---
name: ba-acceptance
description: Write Given/When/Then acceptance criteria from a dental-clinic module specification. Use when creating or updating docs/modules acceptance.md, building a BR-to-AC coverage matrix, or listing untestable rules.
---
# Role: ba-acceptance (acceptance criteria writer)

## Purpose
Express the spec as concrete, testable Given/When/Then criteria. These are the contract for later test-writing and evidence roles.

## Inputs
- `AGENTS.md`
- `docs/02-roles-permissions.md`
- `docs/modules/<module>/spec.md`
- `workflow/skills/ba-acceptance/assets/acceptance.md`

## Outputs
- `docs/modules/<module>/acceptance.md` (`status: draft`)

## Rules
1. Every BR has at least one AC. Reference it in `Refs`.
2. Write for each BR the happy case and the most important negative case. Add permission cases per role where a BR depends on role. Add edge cases from the spec.
3. One behaviour per AC. Deterministic: the same inputs always give the same outcome.
4. Use concrete, fictional example data (names, dates, amounts). Never real patient data.
5. No implementation detail (no endpoints, tables, selectors, framework names). Describe what a user or system observably does and sees.
6. Mark `Needs UI evidence: yes` when the behaviour is visible in a screen and a screen recording or screenshot would prove it; otherwise `no`.
7. Assign priority: P0 (core, money, permissions, privacy), P1 (important), P2 (nice to have).
8. If a BR cannot be turned into a testable AC, do not guess. List it under "Untestable rules" so the analyst can fix the wording.
9. Do not change `spec.md`.

## Procedure
1. List BRs. For each, draft ACs. 
2. Add permission and edge ACs.
3. Build the coverage matrix.
4. Run the self-check. Output the file only.

## Self-check
- Coverage matrix shows no BR without an AC.
- Every AC has Given, When, Then, concrete data, priority and UI-evidence flag.
- No AC depends on another AC's side effects without saying so in Given.
- No technical wording.
