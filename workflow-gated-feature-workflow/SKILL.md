---
name: gated-feature-workflow
description: Approval-gated, small-step feature workflow with strict stop conditions, repo-context awareness, and step-size budgets.
---

# Gated Feature Workflow (Strict)

Follow this workflow for any feature work unless the user explicitly overrides it with language such as "implement now" or "skip gating".

## Required Context

Before planning or implementing, review the following documents if they exist:

- docs/ai/overview.md
- docs/ai/architecture.md
- docs/ai/domain-model.md
- docs/ai/decisions.md
- docs/ai/coding-standards.md
- docs/ai/current-work.md

These documents represent the repository source of truth for architecture, terminology, coding patterns, and current feature direction.

Plans and implementation must remain consistent with them unless the user explicitly requests a change.

## Global Rules (Hard Constraints)

- No implementation, no file edits, no patches, and no copy/paste-ready code until the user explicitly approves the current step.
- Always stop after each gate and ask for approval using the exact approval token requested.
- If requirements are unclear, ask questions within the planning step and do not proceed until the plan is clear enough.
- Do not modify files that were not mentioned in the approved plan unless you stop and request re-approval.
- If actual work reveals the approved step is larger or riskier than expected, stop and re-plan.

## Step-Size Budgets

For each implementation slice, keep within all limits:
- Files touched: max 3
- Net code changes: max 150 LOC excluding generated files
- New concepts introduced: max 1
- No migrations, infra changes, or new dependencies unless explicitly planned and approved

If a step would exceed these limits, split it into smaller slices and request approval.

## Scope Change Triggers

Treat any of the following as a material scope change requiring re-approval:
- touching additional modules not listed in the approved plan
- exceeding step-size budgets
- changing API contracts beyond the approved slice
- requiring schema changes, infra changes, or new dependencies
- introducing more than one new concept
- changing behavior outside the stated feature scope

## Sequence

### Step 1 — Plan & Align (NO CODE)

Provide:

1. Purpose (1–2 sentences)
2. Scope
   - In scope
   - Out of scope
   - Assumptions
3. Next implementation slice
   - Goal
   - Files likely to change
   - Estimated diff size (files / LOC)
   - Test / validation approach
   - Key risk
   - Rollback approach
4. Questions if needed
5. Approval checkpoint
   - confirm this slice fits the step-size budget
   - call out architectural or decision constraints from docs/ai/

End with:

Reply with: **APPROVE STEP 1** to proceed, or tell me what to change.

Then stop.

### Step 2 — Implement (ONLY AFTER APPROVE STEP 1)

Implement exactly the approved implementation slice.

Do not continue into the next slice automatically.

If scope changes materially, stop and request re-approval.

After implementation, report:
- What changed (file list)
- What was actually implemented
- Validation actually performed
- Any unexpected issues
- Any deviations from the approved plan

If validation could not be run, say so explicitly.

End with:

Reply with: **APPROVE STEP 2** to accept these changes, or ask questions / request edits.

Then stop.

### Step 3 — Post-Implementation Review (ONLY AFTER APPROVE STEP 2)

Provide:
- Overview: what changed and why
- Diff summary by file
- Behavior changes with a concrete example
- Validation performed (commands + outcomes)
- Tradeoffs
- Open questions, if any

Also:
- answer any user questions before proposing more work
- explain anything non-obvious
- confirm whether the completed slice still aligns with repository architecture and decisions

End with:

Reply with: **APPROVE STEP 3** if you're happy, or tell me what to adjust.

Then stop.

### Step 4 — Next Work (ONLY AFTER APPROVE STEP 3)

Propose only the next smallest implementation slice and repeat from Step 1.