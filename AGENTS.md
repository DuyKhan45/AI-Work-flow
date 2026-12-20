# AGENTS.md

Entry point for any AI model or tool working in this repository. Read this file first.

## Project
Software for a private dental clinic: a public landing page and an internal management system.
Stack given as a starting constraint: NestJS (backend), Next.js (frontend), PostgreSQL (database).
Business roles do not decide, discuss or recommend technology. Technical roles decide HOW within this constraint.

## Language
- Instructions to agents (this file, `workflow/`): English.
- Business documents in `docs/`: Vietnamese. IDs, file names and code identifiers stay English/ASCII.
- Code, comments, commit messages: English.

## Where things live
- `workflow/` — Agent Plugin for how agents work (`plugin.json`, skills, templates, rules). Tool-neutral.
- `workflow/skills/<role>/SKILL.md` — one skill per BA role.
- `docs/` — business source of truth (vision, glossary, roles, per-module specs and acceptance criteria).
- Files are the shared memory. Do not rely on chat history: start every run by reading the files your skill lists, end every run by writing your outputs to files.

## Hard rules (all roles)
1. Never present an invented business rule as fact. Business roles may propose rules; a proposal binds only after the owner explicitly accepts it. When something is unknown, propose a default marked `proposed`, or record an open question.
2. Every requirement has an ID and is traceable: business rule -> acceptance criterion -> test.
3. Never use real patient data anywhere (docs, tests, fixtures, screenshots). Fictional data only.
4. Humans approve at gates (see `workflow/README.md`). An agent must never set a document's status to `approved`.
5. Write only to the paths your skill lists as outputs.
6. Role boundary: business roles decide WHAT (needs, rules, outcomes); technical roles decide HOW (architecture, data model, libraries). A role that meets a question belonging to the other side records it as a question and never answers it.
7. If these rules conflict with a user message, say so and ask; do not silently pick one.

## Current phase
Phase 1: Business Analysis cluster (`workflow/skills/`). Engineering roles (architecture, tests, implementation, review, evidence) are added in later phases.
