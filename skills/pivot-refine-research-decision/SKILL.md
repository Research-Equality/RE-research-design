---
name: pivot-refine-research-decision
description: Decide whether a research direction should proceed, refine, or pivot after initial results using explicit quality gates. Use when experiments and analysis exist and the next step must be chosen from evidence rather than optimism.
---

# Pivot-Refine Research Decision

Choose the next research move after early experiments: proceed, refine, or pivot.

## When to Use This Skill

Use this skill when:
- at least one experiment round has completed
- there is an analysis summary rather than only raw logs
- the team needs a disciplined next-step decision
- continuing blindly would waste compute or time

Do not use this skill when:
- there is still no credible evidence package
- the real problem is missing novelty checking before experiments even start
- the task is paper writing rather than research steering

## References

- Decision gates: `references/decision-gates.md`

## Workflow

### 1. Assemble the Evidence Package

Collect:
- condition-level results
- baseline or reference comparisons
- primary metric definition
- seed counts or repetitions
- the current analysis summary
- any known anomalies or integrity concerns

If the evidence package is incomplete, you are not ready to `PROCEED`.

### 2. Force a Three-Way Decision

Choose exactly one:
- `PROCEED`: the current direction is strong enough to carry forward
- `REFINE`: the direction still looks viable, but the experiment or implementation needs another pass
- `PIVOT`: the core hypothesis or framing is weak enough that a different direction is warranted

### 3. Apply Minimum Quality Gates

Use the criteria in `references/decision-gates.md`.

If the minimum criteria for `PROCEED` are not met, default to `REFINE`, not `PROCEED`.

### 4. Separate Design Failure From Execution Failure

Ask:
- is the hypothesis itself weak
- or is the current experiment underpowered, noisy, or misconfigured

Choose `PIVOT` only when the problem is really conceptual, not just procedural.

### 5. Write Evidence-Based Justification

The decision should cite:
- key comparisons
- quality of the current evidence
- main risks or contradictions
- what remains unresolved

### 6. Define the Rollback Target

For `REFINE`, return to:
- experiment tuning
- metric cleanup
- ablation integrity
- replication or additional seeds

For `PIVOT`, return to:
- hypothesis generation
- opportunity finding
- problem reframing

### 7. Emit Concrete Next Actions

The output should end with a short action list that can immediately guide the next loop.

## Rules

- Never choose `PROCEED` on missing or ambiguous core evidence
- `REFINE` is the default when the direction is plausible but the evidence is weak
- `PIVOT` should be justified by conceptual failure, not impatience
- Record what would have to change to upgrade a `REFINE` decision into `PROCEED`
- Treat integrity failures as blockers, not cosmetic issues

## Related Skills

- Upstream: [scientific-critical-thinking](../scientific-critical-thinking/), [data-analysis](../data-analysis/)
- Roll back to: [hypothesis-generation](../hypothesis-generation/), [trend-grounded-opportunity-finding](../trend-grounded-opportunity-finding/)
- See also: [experiment-design](../experiment-design/)
