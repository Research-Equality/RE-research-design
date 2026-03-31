---
name: research-planning
description: Design research plans and methodology architectures. Given a research topic or idea, generate structured plans with methodology outlines, deliverable structure, dependency-ordered task lists, UML diagrams, and experiment designs. Use when starting a new research project or study.
argument-hint: [topic-or-idea]
---

# Research Planning

Create comprehensive research plans and methodology architectures from a research topic or idea.

## Positioning

This is the canonical top-level planning skill.

- Use this skill to decide the study structure, deliverables, risks, and task graph.
- Do not use it as a replacement for `success-signal-experiment-planning`; that skill translates this plan into stage-level execution criteria.
- Do not use it as a replacement for `research-template-design`; that skill is only for reusable harness design.

## Input

- `$0` — Research topic, idea description, or paper to reproduce

## References

- Planning prompts from Paper2Code, AI-Researcher, AgentLaboratory: `references/planning-prompts.md`
- Output schemas and templates: `references/output-schemas.md`

## Workflow

### Step 1: Understand the Research Context
- Read any provided papers, code, or references
- Identify the core research question and its significance
- Assess available resources (datasets, compute, existing code)

### Step 2: Generate Research Plan
Use the 4-stage planning approach (adapted from Paper2Code):

1. **Overall Plan** — Strategic overview: methodology, key experiments, evaluation metrics
2. **Architecture Design** — File structure, system design, Mermaid class/sequence diagrams
3. **Logic Design** — Task breakdown with dependencies, required packages, shared knowledge
4. **Configuration** — Extract or specify hyperparameters, training details, config.yaml

### Step 3: Structure the Deliverables
Design the research deliverables with section-by-section or artifact-by-artifact planning:
- Problem statement, hypotheses, method specification, experiment matrix, evaluation criteria, risk log
- Optional paper structure if the project already targets a manuscript
- For each artifact: key points to cover, required figures/tables, target outputs

### Step 4: Create Task Dependency Graph
- Order tasks by dependency (data → model → training → evaluation → writing)
- Identify parallelizable tasks
- Flag risks and potential failure modes

## Output Format

```json
{
  "research_question": "...",
  "methodology": "...",
  "deliverables": {
    "artifacts": ["problem_statement", "method_spec", "experiment_plan", "evaluation_protocol"],
    "artifact_plans": { "experiment_plan": "..." }
  },
  "task_list": [
    {"task": "...", "depends_on": [], "priority": 1}
  ],
  "baselines": ["..."],
  "datasets": ["..."],
  "evaluation_metrics": ["..."],
  "risks": ["..."]
}
```

## Rules

- Each plan component must be detailed and actionable
- Include specific implementation references when available
- Ensure all components work together coherently
- Always include a testing/evaluation plan
- Flag ambiguities explicitly rather than making assumptions

## Related Skills
- Upstream: [idea-generation](../idea-generation/), [novelty-assessment](../novelty-assessment/)
- Downstream: [atomic-decomposition](../atomic-decomposition/), [algorithm-design](../algorithm-design/), [experiment-design](../experiment-design/)
- See also: [atomic-decomposition](../atomic-decomposition/)
