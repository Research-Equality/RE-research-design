---
name: template-grounded-idea-generation
description: Generate research ideas that are tightly grounded in an existing experiment template, codebase, and resource envelope. Use when a project already has a runnable experiment harness and you need feasible, code-aware idea proposals rather than unconstrained brainstorming.
---

# Template-Grounded Idea Generation

Generate candidate research ideas from the code, baseline, and constraints of an existing experiment template.

## When to Use This Skill

Use this skill when:
- You already have an `experiment.py` or equivalent research harness
- Available datasets, metrics, and outputs are fixed or tightly constrained
- You need ideas that are implementable without acquiring new data or new infrastructure
- You want proposals shaped by what the current code can realistically test

Do not use this skill when:
- The problem space is still vague and needs open-ended exploration first
- You need a full study plan rather than candidate ideas
- The project has no stable experimental harness yet

## Inputs

- The current task description or scientific question
- The main experiment code or a concise architectural summary
- Existing baseline behavior and available outputs
- Any pre-existing seed ideas or failed directions
- Hard constraints on compute, datasets, interfaces, and allowed modifications

## References

- Template idea schema: `references/idea-schema.md`
- Template scoping checklist: `references/template-constraints.md`

## Workflow

### 1. Read the Template Before Ideating

Inspect the current research harness and identify:
- What scientific question the template already studies
- Which components are easy versus risky to modify
- What metrics already exist
- What artifacts are already produced (`run_0`, logs, plots, summary JSONs)

### 2. Enumerate Hard Constraints

Write down what the idea must respect:
- No new datasets unless already wired into the harness
- No interface-breaking changes to the experimental entrypoint
- No ideas that require scale far beyond the baseline budget
- No ideas that only matter for one exact dataset without broader interpretation

### 3. Compare Against Existing Idea Archive

Before proposing anything new:
- Read all seed ideas and prior attempts
- Note what theme each one explores
- Explicitly avoid duplicates and trivial variations

### 4. Generate Candidate Ideas

For each candidate:
- State the mechanism or intervention clearly
- Explain why the current codebase can test it
- Name which modules or functions likely need to change
- Specify what outcomes would count as success or failure

### 5. Force a Feasibility Pass

For each idea, challenge it:
- Can this be tested with the current code and outputs?
- Is it overfit to the template rather than scientifically meaningful?
- Does it preserve wider significance beyond the exact benchmark?
- Is it simpler than a full architectural rewrite?

### 6. Refine Through Reflection

Run 2-5 rounds of self-critique:
- tighten the scope
- remove unnecessary complexity
- sharpen the comparison against prior ideas
- improve the implementation outline

### 7. Emit Structured Output

Produce one idea at a time using the schema in `references/idea-schema.md`.

Required fields:
- `Name`
- `Title`
- `Experiment`
- `Interestingness`
- `Feasibility`
- `Novelty`

## Rules

- Ideas must be grounded in the existing harness, not imagined in a vacuum
- Prefer a small number of strong ideas over many weak variants
- Ratings must be cautious and internally consistent
- The `Experiment` field must describe concrete code or protocol changes
- Always explain how the idea differs from seed ideas and prior attempts

## Related Skills

- Upstream: [idea-generation](../idea-generation/), [scientific-brainstorming](../scientific-brainstorming/)
- Downstream: [baseline-anchored-experiment-design](../baseline-anchored-experiment-design/), [research-planning](../research-planning/)
- See also: [novelty-assessment](../novelty-assessment/)
