# Dental clinic

Software for a private dental clinic: a public landing page and an internal management system.

## Agent workflow

Business analysis runs as an Agent Plugin in `workflow/`:

- Manifest: `workflow/plugin.json`
- Roles: `workflow/skills/<role>/SKILL.md`
- Flow and gates: `workflow/README.md`

Business source of truth lives in `docs/`. Start any agent run from `AGENTS.md`.
