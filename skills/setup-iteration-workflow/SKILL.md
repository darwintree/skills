---
name: setup-iteration-workflow
description: "Set up or reconfigure a project-local iteration workflow (Spec scope, templates, paths, and optional design details)."
disable-model-invocation: true
---

# Setup Iteration Workflow

Scaffold a project-local `grilling → faithful Bundle → implementation → faithful absorption` workflow:

- **Iteration workflow**: `docs/agents/iteration-workflow.md` governing Spec authority, grilling closure, Bundle structure, and faithful absorption
- **Templates & index**: project-selected Spec template, change template, optional design template, and Spec index
- **Project-local skills**: bundled `grilling` and `record-grill-trace` bound to the project workflow path
- **Instruction pointer**: a concise entry in `CLAUDE.md` or `AGENTS.md`

Formal Specs hold only solidified, confirmed invariants and constraints within the project's chosen scope; omitted designs and implementations remain freely replaceable. Each project chooses its own Spec format freely (invariants, contracts, user stories, or a custom structure). This skill sets up the workflow, not the product's first iteration.

This is a prompt-driven setup skill, not a deterministic script. Explore, present what you found, confirm drafts with the user, then write.

## Process

### 1. Explore

Inspect the target repo before asking anything. Read whatever exists; do not assume:

- `CLAUDE.md` and `AGENTS.md` at the repo root: which exists? Is there already an iteration-workflow entry or an `## Agent skills` section?
- `docs/agents/`: does an iteration workflow document already exist?
- `docs/spec/`: existing Spec index, formal Specs, templates (`spec-template.md`, `change-template.md`, optional design template), and `changes/`?
- `.agents/skills/`: are `grilling` and `record-grill-trace` already installed?
- Existing requirements, status, or discussion docs (e.g. `docs/requirements.md`, `docs/features.md`, `docs/traces/discussion/`, issue-tracker config) so non-Spec routing aligns with the repo without replacing unrelated files.

An empty project needs no inferred technology or product requirements.

### 2. Present findings and ask

Summarize what is present and what is missing. Reuse known choices on reruns and skip items exploration already settled. For actual conflicts with existing workflow rules, show the conflicting rules before proposing replacement.

Present only the missing branching choices **together in one round**, leading each with its recommended default (add a one-line explainer only where a choice genuinely branches):

- **Spec content scope** *(recommended: solidified, confirmed invariants and external/cross-module contracts; omitted designs, implementations, and rollout coverage remain freely replaceable)*. This is a selectable default, not a universal definition of Spec.
- **Formal Spec template** *(recommended: [bundled default Spec template](assets/spec-template.md); also includes the [ID-numbered invariants preset](assets/spec-template-invariants.md), or any user-supplied template/structure)*. Do not impose a fixed format; adapt the workflow to the chosen template and headings.
- **Optional design details** *(recommended: off)*: off, the bundled `shape.md` preset, or a custom filename and format. When enabled, establish what confirmed design choices belong there; creation is conditional on an iteration producing such choices.
- **Instruction file** *(only ask if neither `CLAUDE.md` nor `AGENTS.md` exists)*: ask which one to create; do not pick for the user.

Apply standard paths (`docs/spec/`, `docs/spec/changes/`, `docs/agents/iteration-workflow.md`, `docs/traces/discussion/`) quietly unless the repo already uses other paths or the user specifies overrides. Ask a follow-up round only if the user selects a custom template or custom design-detail format.

### 3. Confirm and edit

Show the user a concise draft of:

- The workflow pointer block to add or update in `CLAUDE.md` / `AGENTS.md`
- The resolved `## Project settings` and any project-specific adaptations for `docs/agents/iteration-workflow.md`
- The selected formal Spec template, change template, and optional design template (when enabled)

Let them edit before writing.

### 4. Write

**Pick the instruction file to edit:**

- If `CLAUDE.md` exists, edit it.
- Else if `AGENTS.md` exists, edit it.
- If neither exists, create the one the user chose in step 2.

Never create `AGENTS.md` when `CLAUDE.md` already exists (or vice versa). Update any existing workflow entry in-place without overwriting surrounding sections; if an `## Agent skills` section already exists, nest the pointer cleanly there rather than creating a duplicate block. The pointer should direct agents to read the workflow before discussing a Spec change, judging Spec impact, drafting or implementing a Bundle, or absorbing completed changes into Specs, and name `grilling` and `record-grill-trace` at their trigger points.

Then write the workflow files using assets relative to this `SKILL.md` (no personal skill installation required afterward):

1. Adapt [the workflow asset](assets/iteration-workflow.md) to the resolved choices. Its `## Project settings` is the authority for paths, scope, template locations, and optional design details; substitute project paths in links and skill pointers. Preserve the lifecycle, grilling two-bucket confirmation, and faithful absorption rules while adapting Spec and delta wording to the project's chosen model.
2. Save the selected formal Spec template ([default](assets/spec-template.md), [ID-numbered invariants preset](assets/spec-template-invariants.md), or custom) and [change template](assets/change-template.md) (keeping Spec changes separated from non-Spec iteration planning). For shape, use [the shape preset](assets/shape-template.md); for custom design details, write the chosen template; omit a design template when disabled.
3. Install bundled `grilling` and `record-grill-trace` directories from `assets/skills/` into `.agents/skills/`, reusing matching installed versions and binding each skill's workflow pointer to the actual project workflow path.
4. Create or update the Spec index (`docs/spec/README.md`) with its content scope (noting that omitted design and implementation remain freely replaceable), template and workflow pointers, and any existing formal Specs. Leave an empty project's business index empty; do not fabricate business Specs or example Bundles. Existing code without Specs is baselined only when a later iteration touches that scope.

Do not infer authorization to replace unrelated instructions, docs, or skills. If the user selects OpenSpec-specific validation, use a matching CLI only after checking format compatibility and report a missing dependency rather than assuming it exists; the core workflow requires no format-specific CLI.

Setup excludes GitHub, PRs, test commands, compatibility skills, domain/ADR workflows, post-hoc implementation audit traces (e.g. `trace-implementation-decisions`), and simulated iteration checks.

### 5. Done

Report the installed/updated paths and resolved project choices. State that `grilling` and `record-grill-trace` now read from the installed workflow document, and remind the user they can edit the workflow and templates directly later—re-running this skill is only needed to switch Spec models or reconfigure from scratch.
