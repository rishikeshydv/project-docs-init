---
name: project-docs-init
description: Create a personalized CLAUDE.md, docs/PROD-SPEC.md, docs/ARCHITECTURE.md, and docs/MILESTONES.md at the start of a new project, before any code is written. Trigger on phrases like "set up project docs," "new project," "project kickoff," "scaffold this project," or when CLAUDE.md/PROD-SPEC.md/ARCHITECTURE.md/MILESTONES.md don't yet exist and the user is about to start building.
---

# Project Doc Init

Produces four markdown files that establish a project's spec, architecture, working
agreements, and milestones before any code is written. Personalization (structure,
tone, section order) comes from the template files listed below — always read the
relevant template in full before drafting its corresponding doc, and match its
structure, not just its "vibe."

| Output file            | Template               |
|-------------------------|------------------------|
| `CLAUDE.md`             | `templates/CLAUDE.md`      |
| `docs/PROD-SPEC.md`     | `templates/PROD-SPEC.md`   |
| `docs/ARCHITECTURE.md`  | `templates/ARCHITECTURE.md`|
| `docs/MILESTONES.md`    | `templates/MILESTONES.md`  |

## Step 0 — Check for existing files

Before doing anything else, check whether any of the four output files already
exist. If any do:
- Ask the user whether to overwrite, merge, or skip that specific file.
- Never silently overwrite an existing file.

## Step 1 — Intake

Before drafting anything, gather (ask the user directly if not already given):
1. Project name and a one-line description of what it is.
2. Target users / use case.
3. Stack preferences or constraints (frontend, backend, database, LLM provider, hosting) — and whether any of these are already decided vs. open.
4. Any explicit non-goals or things to avoid.
5. Rough scope (prototype / MVP / production system) — this determines how much
   detail ARCHITECTURE.md and MILESTONES.md need.

Do not proceed to drafting until you have enough to fill in Step 2's sections
without inventing specifics. If something is genuinely undecided, write
"TBD — decide during Step 1 of MILESTONES" rather than guessing.

## Step 2 — Draft in this order

The docs depend on each other, so draft them in this sequence, carrying forward
decisions made in each step:

1. **docs/PROD-SPEC.md** — no dependencies. Establishes what's being built.
2. **docs/ARCHITECTURE.md** — depends on PROD-SPEC's scope and user flow.
3. **CLAUDE.md** — depends on ARCHITECTURE's stack (code style/tooling rules should match the chosen stack).
4. **docs/MILESTONES.md** — depends on ARCHITECTURE (milestones are scoped around the architecture's components).

Read the matching template immediately before drafting each file.

### docs/PROD-SPEC.md content
- **Overview**: what the project is, in 2–4 sentences. No feature laundry list.
- **Core user flow**: the primary path a user takes from start to end, as an
  ordered list of steps. If there are multiple distinct flows (e.g., admin vs.
  end user), list each separately and label it.
- **Non-goals**: what this project explicitly does not do, from intake.

### docs/ARCHITECTURE.md content
- **Technology stack**: frontend, backend, LLM provider (if any), database — only
  the ones relevant to this project. State the decision, not a menu of options.
- **Architectural goals**: 2–4 concrete musts split into frontend responsibilities
  and backend responsibilities (e.g., "backend owns all auth checks; frontend
  never trusts client-side role state").
- **Security model**: `.env` handling for development vs. production; what must
  never be committed.
- **State management**: framework/library used, and the core data schema/shape it
  manages.
- **Suggested folder structure**: a real tree for this project's stack, not a
  generic placeholder.
- **Optional**: additional sections only if the project genuinely needs them
  (e.g., queueing, caching, multi-tenancy). Omit if not applicable — do not pad.

### CLAUDE.md content
- **Engineering philosophy**: maintainability over premature optimization; no
  speculative abstractions or unnecessary indirection; professional UI/UX and
  performance are priorities but not at the cost of clarity.
- **Workflow rules**:
  - Do: read existing architecture before changing it; implement incrementally;
    verify correctness before moving to the next step.
  - Don't: refactor unrelated code; build future-facing abstractions for
    hypothetical needs; touch files outside the current task's scope.
- **UI principles**: light/dark mode support, layout conventions relevant to the
  chosen stack.
- **Code style**: modular functions, typed parameters, no premature memoization.
- **Modification rules**:
  - Before adding a new file, confirm no suitable file already exists.
  - Before introducing an abstraction, confirm no equivalent already exists.
  - Before adding a dependency, justify why a native API or existing dependency
    is insufficient.

### docs/MILESTONES.md content
- Ordered list of milestones. Each has: **Goal** (what this round achieves),
  **Deliverables** (concrete changes/files touched), **Acceptance** (the
  observable result that confirms it's done).
- **Milestone 1 is always** "Project Scaffolding & Environment Setup" — regardless
  of project type.
- Subsequent milestones should map to ARCHITECTURE.md's components in a logical
  build order (e.g., data layer → core backend logic → frontend shell → feature
  flows → polish).

## Length and truncation rule

Each file has a soft cap of 100 lines. If content must be cut to fit:
1. Cut the ARCHITECTURE.md "Optional" section first.
2. Then compress MILESTONES.md deliverables to one line each.
3. Never cut Engineering Philosophy, Modification Rules, Core User Flow, or Technology Stack — these are load-bearing.

## Do's
- Read the matching template in full before drafting each file, and mirror its
  section order and tone, not just general style.
- Draft in the dependency order given in Step 2.
- Ask the intake questions before drafting if the user hasn't already provided
  the info.

## Don'ts
- Don't overwrite existing project docs without asking.
- Don't exceed 100 lines per file except where explicitly justified to the user.
- Don't invent stack or scope details not given in intake or the templates.