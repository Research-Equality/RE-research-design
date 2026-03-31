---
name: stage-reflection-plan-updates
description: Update a staged research plan after each meaningful checkpoint using met or unmet success signals, stage modifications, and new stage proposals. Use when a baseline or iteration finishes and the remaining plan must be revised from evidence.
---

# Stage-Reflection Plan Updates

Revise the remaining plan after each important experimental checkpoint.

## When to Use This Skill

Use this skill when:
- a baseline stage has just finished
- a new dataset, model, or training recipe has been introduced
- two iterations in a row failed to improve the primary metric
- results look suspicious or inconsistent

Do not use this skill when:
- there is no stage plan yet
- the project needs a top-level proceed or pivot decision rather than a local plan update
- the evidence is still raw and unanalyzed

## References

- Update schema: `references/update-schema.md`

## Workflow

### 1. Gather the Checkpoint Evidence

Collect:
- stage name or index
- commands or runs performed
- key parameters
- metrics versus baseline
- artifact paths
- which success signals were met or missed

Reflection should operate on concrete evidence, not vague impressions.

### 2. Mark Completed Work

List what the project can now treat as done:
- finished stages
- resolved uncertainties
- established baselines

This reduces plan drift.

### 3. Surface Unmet Success Signals

Identify what still blocks confidence:
- underperforming metrics
- missing comparisons
- unstable runs
- suspicious artifacts

These unmet signals are the main reason to update the plan.

### 4. Propose Minimal Stage Modifications

Adjust only what evidence justifies:
- tighten a stage
- insert a diagnostic run
- expand a comparison
- drop an uninformative branch

Prefer surgical updates over rewriting the entire roadmap.

### 5. Add New Stages Only When Needed

New stages are justified when:
- a missing sanity check appears
- a stronger baseline is now required
- the results reveal a new bottleneck

### 6. Emit Structured Output

Return a machine-friendly plan update using `references/update-schema.md`.

## Rules

- Use stage-level evidence, not narrative intuition
- Preserve continuity with the existing plan when possible
- Suspicious results should add a diagnostic stage, not silent optimism
- Keep updates small enough that the remaining plan stays legible
- If the update becomes a full go or no-go call, hand off to `pivot-refine-research-decision`

## Related Skills

- Upstream: [success-signal-experiment-planning](../success-signal-experiment-planning/), [data-analysis](../data-analysis/)
- Downstream: [pivot-refine-research-decision](../pivot-refine-research-decision/)
- See also: [scientific-critical-thinking](../scientific-critical-thinking/)
