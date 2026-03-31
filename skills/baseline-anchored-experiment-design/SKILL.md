---
name: baseline-anchored-experiment-design
description: Plan a bounded experiment sequence around an existing baseline harness and limited run budget. Use when experiments must be staged relative to baseline results, share one command interface, and produce writeup-ready notes and plots.
---

# Baseline-Anchored Experiment Design

Plan experiments around a fixed baseline, stable execution interface, and small run budget.

## When to Use This Skill

Use this skill when:
- A baseline run already exists and should not be rerun casually
- Every experiment must use the same entrypoint and output structure
- You have a limited number of runs and need to plan them deliberately
- Results must feed later plots, notes, or reports

## Workflow

### 1. Start From Baseline, Not From Scratch

Capture:
- baseline metrics
- baseline assumptions
- known failure modes
- which dimensions are worth perturbing

Do not spend run budget reproducing what is already known unless verification is itself the question.

### 2. Plan the Full Run List Up Front

Before editing code, define:
- the intervention for each run
- the comparison logic
- the stopping criteria
- which runs are exploratory versus confirmatory

### 3. Constrain the Search Space

A small run budget means each run must earn its slot:
- one run for the simplest meaningful intervention
- one or two runs for parameter or component variants
- one run for the strongest refined version
- optional final ablation or sanity check

### 4. Preserve Interface Stability

The execution contract should remain fixed across runs:
- same command pattern
- same output schema
- same evaluation path

That is what makes plots and downstream interpretation reliable.

### 5. Re-Plan Only on New Evidence

After each run:
- compare against baseline and prior runs
- decide whether the original plan still makes sense
- adjust the remaining budget only when the results justify it

### 6. Record Writeup-Ready Metadata

For each run, capture:
- exact intervention
- rationale
- result summary
- interpretation
- whether the run should appear in final plots

### 7. End With Comparison-Friendly Outputs

The experiment plan should anticipate:
- which figures will be needed
- which labels each run should carry
- which results belong in the final narrative

## Rules

- Never design runs in isolation from the baseline
- Prefer a short coherent sequence over many weak trials
- Keep interventions interpretable
- Record every run as if someone else will write the report later
- Budget for at least one negative or sanity-check result when possible

## Related Skills

- Upstream: [template-grounded-idea-generation](../template-grounded-idea-generation/), [experiment-design](../experiment-design/)
- Downstream: [data-analysis](../data-analysis/)
- See also: [research-template-design](../research-template-design/)
