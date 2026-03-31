---
name: research-template-design
description: Design a reusable experiment template that constrains and scaffolds automated or semi-automated research. Use when turning a research area into a stable study harness with fixed files, baseline outputs, seed ideas, and evaluation contracts.
---

# Research Template Design

Create a reproducible research template that makes later ideation and experimentation feasible.

## When to Use This Skill

Use this skill when:
- You want to operationalize a research problem into a reusable study harness
- Different ideas should all run through the same experimental interface
- You need stable artifacts such as baseline runs, plots, prompts, and seed ideas
- You want future work to be scoped by code reality rather than unconstrained prompting

## References

- Template layout: `references/template-layout.md`

## Workflow

### 1. Define the Core Question

State clearly:
- what the template studies
- what kind of interventions should be allowed
- what counts as progress

The template should encode one coherent problem family, not an entire field.

### 2. Freeze the Experiment Contract

Choose the stable entrypoints and artifacts:
- `experiment.py` as the single canonical runner
- `plot.py` for comparative figures
- `prompt.json` for domain framing
- `seed_ideas.json` for good initial directions
- `run_0/` as the baseline reference run

### 3. Design Output Contracts

Specify what every run must produce:
- machine-readable summaries
- metric files or JSON reports
- plot-ready outputs
- notes or metadata for later interpretation

### 4. Make the Baseline Worth Comparing Against

The baseline should be:
- reproducible
- scientifically non-trivial
- cheap enough to rerun when needed
- rich enough to anchor later comparisons

### 5. Seed the Search Space

Write 1-3 seed ideas that:
- span distinct directions
- are feasible inside the harness
- demonstrate the intended style of intervention

### 6. Document Allowed Degrees of Freedom

Clarify what future experiments may change:
- model internals
- schedules
- loss terms
- representations
- datasets already present in-template

Also clarify what must remain stable:
- command-line interface
- output schema
- baseline comparability

## Rules

- One template should correspond to one bounded research family
- Baseline first, ideation second
- File and output contracts should be simple and stable
- Templates should encourage comparison, not novelty theater
- Prefer minimal moving parts over maximally flexible frameworks

## Related Skills

- Downstream: [template-grounded-idea-generation](../template-grounded-idea-generation/), [baseline-anchored-experiment-design](../baseline-anchored-experiment-design/)
- See also: [research-planning](../research-planning/), [experiment-design](../experiment-design/)
