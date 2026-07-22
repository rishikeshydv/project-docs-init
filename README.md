# project-docs-init

A Claude skill that scaffolds a new project's foundational docs before any code
is written: `CLAUDE.md`, `docs/PROD-SPEC.md`, `docs/ARCHITECTURE.md`, and
`docs/MILESTONES.md`.

## What it does

1. Checks whether any of the four files already exist and asks before
   overwriting.
2. Asks a short set of intake questions (project name, use case, stack,
   non-goals, scope) if not already provided.
3. Drafts the four docs in dependency order — PROD-SPEC → ARCHITECTURE →
   CLAUDE.md → MILESTONES — so later docs stay consistent with earlier
   decisions.
4. Matches your personal style by reading the templates in `templates/` before
   drafting each file.

## Usage

Trigger it by asking to set up project docs, kick off a new project, or
scaffold a repo — or by name: "run project-docs-init."

## Files

```
project-docs-init/
├── SKILL.md
├── README.md
└── templates/
    ├── claude.md
    ├── prod-spec.md
    ├── architecture.md
    └── milestones.md
```

## Customizing

Your style lives in `templates/`, not in `SKILL.md`. To change tone, section
order, or conventions, edit the templates — the skill will pick up the change
on the next run. `SKILL.md` should only need edits if you want to change what
sections exist or how the docs relate to each other.