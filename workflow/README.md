# Workflow: Business Analysis cluster

This directory is an Agent Plugin (`plugin.json` + `skills/`). Tool-neutral and model-neutral. A "role" is one skill. Any model, chat tool, agent framework or script can run it.

## Design principles
1. **Files are memory.** Roles read files, write files. Nothing important lives only in a chat.
2. **Contracts, not conversations.** Every role has declared inputs, outputs and a fixed output format, so one role's output is the next role's input regardless of which model ran it.
3. **Independent audit.** The auditor never sees the analyst's reasoning, only the files. Ideally it runs in a fresh session (or a different model).
4. **Humans own the truth.** Agents propose; the domain owner confirms. Only a human sets `status: approved`.
5. **No tool or model names inside skill files.** Keep them portable.

## Roles

| Skill | Job | Writes |
|---|---|---|
| `skills/ba-lead/SKILL.md` | Orchestrates the run, tracks status, enforces gates | `_work/run-log.md` |
| `skills/ba-discovery/SKILL.md` | Proposes the business design; asks the owner only what only the owner knows | `discovery-notes.md`, glossary updates, foundation drafts |
| `skills/ba-analyst/SKILL.md` | Turns confirmed notes into a structured spec | `spec.md` |
| `skills/ba-acceptance/SKILL.md` | Turns the spec into Given/When/Then criteria | `acceptance.md` |
| `skills/ba-auditor/SKILL.md` | Independent review, finds gaps and contradictions | `audit-report.md` |

Supporting files live inside the skill that uses them:
- `skills/ba-discovery/references/dental-domain-checklist.md` and `skills/ba-auditor/references/dental-domain-checklist.md` (topics and typical practice, not facts about this clinic)
- `skills/ba-discovery/assets/` (`discovery-notes.md`, `vision.md`, `roles-permissions.md`)
- `skills/ba-analyst/assets/module-spec.md`
- `skills/ba-acceptance/assets/acceptance.md`

## Flow

```
G1  Project foundation (once)
    discovery(project mode) -> docs/00-vision.md, 01-glossary.md, 02-roles-permissions.md
    HUMAN GATE G1: owner approves foundation + module priority list

For each module:
    ba-discovery  -> discovery-notes.md   (loop with owner until covered)
    ba-analyst    -> spec.md
    ba-acceptance -> acceptance.md
    ba-auditor    -> audit-report.md
        FAIL -> back to ba-analyst (or ba-discovery if facts are missing), max 3 loops
        PASS -> status: audited
    HUMAN GATE G2: owner reviews spec + acceptance, sets status: approved
```

## Human gates
- **G1** foundation approved: vision, glossary, roles-permissions exist; modules listed and prioritized.
- **G2** module approved: audit verdict PASS; every assumption confirmed or removed; owner has reviewed `acceptance.md` (the concrete examples are the easiest thing for a domain owner to judge).

## Definition of Ready (hand-off to engineering roles later)
- `spec.md` and `acceptance.md` have `status: approved`.
- Zero open questions with severity `blocking`.
- Every business rule (BR) has at least one acceptance criterion (AC).
- Every AC is testable and states whether it needs UI evidence.

## Boundary with the technical cluster
- This cluster decides WHAT: rules, flows, outcomes, business-level constraints. It never chooses technology.
- The technical cluster (added in a later phase) decides HOW: architecture, data model, API contract, libraries, test strategy.
- Test: if the clinic owner would notice or care about the answer, it is business and BA records it. If only developers would care, it is technical.
- Business needs that sound technical stay with BA when stated as outcomes, for example "must keep working when the internet is down at reception", "reminders must reach patients through the channel they actually use", "data must stay in Vietnam". BA records the need; the technical cluster chooses the solution.
- Hand-off: technical roles read approved `spec.md`, `acceptance.md`, `02-roles-permissions.md`, and the "Technical constraints mentioned" sections of discovery notes (inputs to consider, not decisions).
- Feedback: if a technical role finds a rule ambiguous, conflicting or very costly to build, it raises a technical question `TQ-<MOD>-NNN` to `ba-lead`. It never edits `spec.md` or `acceptance.md`. The owner decides whether the business rule changes.
- Timing: technical foundation (overall architecture, decision records in `docs/decisions/`) can start after gate G1. Per-module technical design starts after gate G2 of that module.

## Conventions
- Module code: 3 uppercase letters, e.g. `APT` (appointments), `PAT` (patients), `BIL` (billing).
- IDs: `BR-APT-001` business rule, `AC-APT-001` acceptance criterion, `FL-APT-01` flow, `Q-APT-001` question, `F-001` audit finding.
- Status values: `draft` -> `audited` (auditor PASS) -> `approved` (human only).
- Doc paths: `docs/00-vision.md`, `docs/01-glossary.md`, `docs/02-roles-permissions.md`, `docs/modules/<module>/{discovery-notes,spec,acceptance,audit-report}.md`.
- Working files (scratch, run log): `docs/modules/<module>/_work/`.

## How to run a role (pick any)
- **Skill:** load `workflow/skills/<role>/SKILL.md`, then read the input files it lists. Save its output to the path it names.
- **Manual:** open a fresh chat with any model, paste the skill file, then paste or attach the input files it lists. Save its output to the path it names.
- **Script:** a runner reads the skill file as the system prompt and the input files as context. (Later phase.)

If your model is weak at long instructions, run roles one at a time and keep each session to one role.
