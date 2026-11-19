# Iteration Workflow

## Project settings

Resolve this section during setup; store project choices here and replace template pointers with actual project-relative paths.

- Spec content scope: solidified, confirmed invariants and external/cross-module contracts (default; replace with the project's selected scope). Omitted designs, implementations, and rollout coverage remain freely replaceable.
- Formal Specs and index: `docs/spec/`, `docs/spec/README.md`.
- Bundles: `docs/spec/changes/<change-id>/`.
- Formal Spec template: `docs/spec/spec-template.md`.
- Change template: `docs/spec/change-template.md`.
- Design details: disabled; if enabled, record filename, content scope, and template path here.
- Non-Spec discussion traces: `docs/traces/discussion/`.

## Artifacts and authority

Formal Specs record only solidified, confirmed invariants and constraints within the selected content scope. **Absence from a Spec means freely replaceable, never "unimplemented" or "unsupported."**

A Bundle records one proposed or accepted Spec change; `change.md` alone owns its lifecycle: `proposed → in progress → merged`. `proposal.md` records resolved grilling questions and final decisions, not formal Spec text. Optional design details record confirmed concrete designs, separate from `proposal.md`.

Keep non-Spec facts in their own homes and out of formal Specs:
- Product goals and source requirements belong in requirements docs.
- Coverage status, capability gaps, and verification evidence belong in status/tracking docs or issues.
- Internal tools, tuning parameters, architecture, and deployment notes belong in module/package READMEs.
- Discussions with no Spec impact belong in `docs/traces/discussion/`.

## Discuss and propose

Read the Spec index, relevant formal Specs, and selected templates when planning a Spec change. Determine whether the request has **Spec impact**—meaning it adds, modifies, removes, or breaks solidified content within the project's Spec scope:

- **No Spec impact** (replacing designs within existing Specs, refactoring internals, tuning parameters, or advancing coverage of existing product goals): implement directly without a Bundle and without touching `docs/spec/`. Use `docs/traces/discussion/` if discussion is needed.
- **Spec impact**: follow the grilling and Bundle flow below.

For existing behavior without a Spec that now needs solidified constraints, inspect only the affected scope, present the observed baseline, and let the designer choose what to solidify. Code proves behavior exists, not acceptance. An empty project has no baseline to invent; propose a new target Spec and create it after implementation.

Use the project-local `grilling` skill for unresolved requirements or candidate constraints. Start with intent, ask each frontier of independent decisions together, and do not re-open settled decisions.

Before ending grilling, explicitly present and confirm **two separate buckets**:
1. **Spec changes to solidify**: target Spec, absorption section, and concrete additions, changes, or removals in the project's chosen Spec model. Unseen constraints never enter the Spec delta.
2. **Iteration plan & replaceable design (excluded from Specs)**: task breakdown, replaceable technical choices, and temporary deferrals (e.g., "not in this iteration").

At discussion completion, run `record-grill-trace` to write the Bundle's `proposal.md`.

Create one Bundle per Spec change with a descriptive kebab-case `change-id`, reusing it across sessions. `change.md` starts as `proposed`, lists every target Spec, and separates **Spec Changes (absorbed into Specs on merge)** from **Iteration Plan & Replaceable Design (excluded from Specs)**. For multiple targets, keep an index in `change.md` and one delta file per target under `specs/`.

**Bundles must faithfully mirror grilling decisions**: record only what was confirmed in discussion. Do not add unconfirmed negative constraints, exclusion lists, or defensive guardrails, and never turn a temporary deferral ("not now") into a permanent prohibition ("unsupported").

Done proposing when every intended Spec change is represented once in the project's chosen model, target locations are explicit, non-Spec planning is cleanly separated, and no unresolved Spec questions remain. Leave unresolved changes `proposed`.

## Accept and hand off

Present `change.md` for confirmation and record the accepted scope and recoverable confirmation evidence before marking `in progress` and implementing. Prior explicit acceptance of the same concrete Spec delta during grilling suffices; vague feature requests or one-line instructions never confirm unseen Spec constraints. Formal Specs remain at the previous baseline during implementation.

When optional design details are enabled, record only user-confirmed designs with recoverable confirmation evidence, and create the file only when such choices exist. Neither design details nor `proposal.md` override the accepted Spec changes.

A new session reads `change.md`, target Specs, any delta files under `specs/`, `proposal.md`, and applicable design details to recover scope and confirmation. Ask if confirmation evidence is missing. Implementers freely decide unresolved replaceable choices within the accepted Specs without modifying Specs.

If implementation requires adding, modifying, or removing any confirmed Spec content, stop, confirm the change in discussion, and update `change.md` before implementing. Keep the current Bundle unless this is an independent change.

## Complete and merge

After implementation, verify every accepted Spec change and iteration acceptance requirement with project-appropriate evidence. If implementation is incomplete or verification is missing, keep `in progress` and report remaining work; resolve any Spec discrepancy before merging.

Once satisfied, **faithfully absorb only the confirmed `Spec Changes` section of `change.md`** into target formal Specs using the project's Spec template:
- Preserve exact confirmed scope and semantics; do not narrow rules or invent extra constraints, boundaries, or guardrails not present in grilling and `change.md`.
- Do not absorb `Iteration Plan & Replaceable Design` or ad-hoc implementation choices into formal Specs.
- Do not write rollout gaps, verification limitations, or open-issue pointers into formal Specs.

Update the Spec index for added or moved Specs. Record a concise completion-evidence summary in `change.md`, then mark `merged` only after all target Specs are updated. Faithful absorption of an already confirmed Spec delta requires no extra confirmation.

Report the Bundle path and status, affected Specs, optional design document if present, completion-evidence summary, and remaining work.
