---
name: success-signal-experiment-planning
description: Plan a research project as staged experiments with explicit success signals, artifacts, dependencies, and preflight checks. Use when a study must become an executable stage plan rather than a high-level roadmap.
---

# Success-Signal Experiment Planning

Turn a research direction into staged work with explicit evidence thresholds.

## Positioning

Use this skill after `research-planning`, not instead of it.

- `research-planning` defines the study.
- This skill defines how progress will be judged stage by stage.
- Hand off to `stage-reflection-plan-updates` once actual checkpoint results start arriving.

## When to Use This Skill

Use this skill when:
- you already have a chosen direction and need an execution-ready stage plan
- the team needs explicit success signals before running code
- resource constraints, dependencies, and expected artifacts should be decided up front
- you want iteration triggers that say when to change dataset, model, or objective

Do not use this skill when:
- the project still needs open-ended ideation or novelty checking
- you only need a loose roadmap without stage-level evidence gates
- the work is already in post-hoc reflection mode after results arrive

## References

- Plan template: `references/plan-template.md`

## Workflow

### 1. Read Prior Memory First

If prior cycle memory exists, review:
- promising directions
- failed directions
- proven experiment strategies

Do not start planning from a blank slate if the project already has history.

### 2. Fix Assumptions and Scope

State:
- what question the plan is trying to answer
- what is in scope versus deferred
- what resource limits matter

If scope is vague, the stage plan will become noise.

### 3. Break the Work Into Stages

For each stage, record:
- goal
- success signals
- what to run at a high level
- expected artifacts

Stages should be concrete enough to evaluate, but not so granular that the plan becomes a command log.

### 4. Define Success Signals Explicitly

Success signals can be:
- quantitative thresholds
- baseline comparisons
- stability or variance checks
- qualitative sanity checks

Every stage should have at least one signal that says whether the stage actually worked.

### 5. Capture Dependencies and Preflight

List:
- data dependencies
- compute requirements
- environment assumptions
- required packages or tooling

Include a lightweight environment preflight before any heavy run.

### 6. Add Iteration Triggers

Write down when the plan should change:
- change dataset
- change model
- change objective
- pause for diagnostics

This prevents drifting into arbitrary iteration.

### 7. Specify Evaluation and Data Quality Checks

Before execution, record:
- splits or evaluation partitions
- primary metrics
- baselines
- data quality or leakage checks

## Rules

- Plans must be stage-based, not a flat task dump
- Success signals should be measurable or clearly falsifiable
- Every stage should produce identifiable artifacts
- Include preflight checks before heavy execution
- If model scale is unspecified, bias toward lightweight baselines first

## Related Skills

- Upstream: [research-planning](../research-planning/), [research-memory-evolution](../research-memory-evolution/)
- Downstream: [experiment-design](../experiment-design/), [stage-reflection-plan-updates](../stage-reflection-plan-updates/)
- See also: [baseline-anchored-experiment-design](../baseline-anchored-experiment-design/)
