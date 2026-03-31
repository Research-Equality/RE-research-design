---
name: condition-role-experiment-design
description: Design a domain-agnostic experiment plan using reference, proposed, and variant conditions instead of ML-only baseline and ablation language. Use when a study must be specified as a portable schema across domains, metrics, and evaluation protocols.
---

# Condition-Role Experiment Design

Represent an experiment as a portable set of conditions, metrics, and evaluation contracts.

## When to Use This Skill

Use this skill when:
- the study should work across domains, not only standard ML benchmark setups
- `baseline` and `ablation` language is too narrow for the actual experiment
- you need a schema that can later drive code, execution, or reporting
- the plan should explicitly distinguish references, proposed methods, and structured variants

Do not use this skill when:
- you only need a loose natural-language experiment sketch
- the work is already locked to a single existing baseline harness with a tiny run budget
- the main challenge is hypothesis generation rather than evaluation structure

## References

- Universal plan schema: `references/universal-plan-schema.md`

## Workflow

### 1. Define the Experiment Type

Choose the broad pattern:
- comparison
- convergence
- progressive specification
- simulation
- ablation study

This keeps the plan honest about what kind of evidence it is trying to produce.

### 2. State the Problem and Inputs

Specify:
- the problem description
- what inputs are used
- whether inputs are benchmarked, generated, or loaded from elsewhere

Separate the scientific question from the mechanics of data access.

### 3. Enumerate Conditions by Role

Use three roles:
- `reference`: existing standard, baseline, or control condition
- `proposed`: the main method or intervention being tested
- `variant`: structured changes for robustness, ablation, or sensitivity analysis

Every condition should have a name and a concise description.

### 4. Make Variants Traceable

For each `variant`, specify:
- which condition it varies from
- what exactly changes

Variants should not be anonymous side notes. They should be first-class planned conditions.

### 5. Define Evaluation Explicitly

Record:
- primary metric
- metric direction
- units if relevant
- secondary metrics
- statistical test
- number of seeds or repetitions
- evaluation protocol

If the metric direction is unclear, the plan is not ready.

### 6. Add Presentation Contracts

Decide early:
- the main figure type
- the main table type

This forces the experiment to remain comparison-friendly.

### 7. Emit a Portable Plan

Serialize the design using the schema in `references/universal-plan-schema.md`.

## Rules

- Prefer at least one `reference` condition unless the study is explicitly exploratory
- Every `variant` must name its parent and its changed factor
- Metric direction and units must be explicit
- Keep the schema domain-agnostic and transportable
- Use this skill to structure the plan, then use `experiment-design` or `baseline-anchored-experiment-design` for execution detail

## Related Skills

- Upstream: [experiment-design](../experiment-design/), [algorithm-design](../algorithm-design/)
- Downstream: [baseline-anchored-experiment-design](../baseline-anchored-experiment-design/), [data-analysis](../data-analysis/)
- See also: [research-template-design](../research-template-design/)
