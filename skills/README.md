# Skills Catalog

This directory is the only authoritative, loadable skill set maintained by `RE-research-design`.

## Routing Rules

Canonical flow:

1. Choose one entry skill for opportunity discovery:
   `scientific-brainstorming` for fuzzy conversational exploration
   `brainstorming-research-ideas` for structured divergence
   `creative-thinking-for-research` for non-obvious creative leaps
   `trend-grounded-opportunity-finding` for trend- or gap-driven prioritization
   `template-grounded-idea-generation` for codebase- or harness-bounded ideation
2. `idea-generation` to package, compare, and rank the candidate directions
3. `novelty-assessment` before committing to one direction
4. `hypothesis-generation` only when observations or early evidence need to become testable claims
5. `research-planning` for the canonical study plan
6. `success-signal-experiment-planning` for stage goals, success signals, dependencies, and preflight checks
7. `research-template-design` only if the project should become a reusable study harness
8. `atomic-decomposition` and / or `math-reasoning`, then `algorithm-design`, when the method needs formal grounding
9. `experiment-design` for the general evaluation matrix
10. Choose one experiment specialization if needed:
   `condition-role-experiment-design` for domain-agnostic condition schemas
   `baseline-anchored-experiment-design` for fixed harnesses and limited run budgets
11. `scientific-critical-thinking` for design-risk and validity review
12. `data-analysis` for completed result interpretation
13. `stage-reflection-plan-updates` after meaningful checkpoints
14. `pivot-refine-research-decision` for proceed / refine / pivot calls
15. `research-memory-evolution` to distill durable lessons at the end of a cycle

Supplementary rules:

1. `idea-generation` is the default consolidation layer for ideation. Do not run all ideation skills sequentially by default.
2. Among `scientific-brainstorming`, `brainstorming-research-ideas`, and `creative-thinking-for-research`, pick the lightest one that fits the task.
3. `trend-grounded-opportunity-finding` is a prioritization layer, not a replacement for novelty checking.
4. `template-grounded-idea-generation` is a constrained variant of ideation, not a general brainstorming skill.
5. `research-planning` is the canonical top-level plan. `success-signal-experiment-planning` refines it into execution stages; it does not replace it.
6. `research-template-design` is a side branch for reusable harness design, not a required step for every project.
7. `experiment-design` is the default evaluation planner. Use `condition-role-experiment-design` or `baseline-anchored-experiment-design` only when their special constraints apply.
8. `stage-reflection-plan-updates` is a local checkpoint update. Use `pivot-refine-research-decision` only for project-level go / no-go decisions.
9. `research-memory-evolution` is a cycle-closing archival skill. Do not use it during initial planning.

## Anti-Redundancy Rules

1. One project should usually use at most one primary ideation skill before `idea-generation`.
2. Do not use both `condition-role-experiment-design` and `baseline-anchored-experiment-design` on the same experiment plan unless there is a clear reason to maintain two representations.
3. Do not use `research-template-design` unless the output will be reused by future ideas or future runs.
4. `scientific-critical-thinking` critiques design quality; `data-analysis` interprets completed evidence; `pivot-refine-research-decision` chooses the next move. Keep those roles separate.
5. If a skill only narrows or restructures the output of another skill without adding a new decision layer, prefer the upstream skill alone.

## Shared Artifacts

- `outputs/<project-slug>/idea_candidates.json`
- `outputs/<project-slug>/opportunity_map.json`
- `outputs/<project-slug>/novelty_report.json`
- `outputs/<project-slug>/hypotheses.md`
- `outputs/<project-slug>/research_plan.json`
- `outputs/<project-slug>/success_criteria.md`
- `outputs/<project-slug>/template_spec.md`
- `outputs/<project-slug>/method_atoms.json`
- `outputs/<project-slug>/algorithm_spec.md`
- `outputs/<project-slug>/experiment_design.json`
- `outputs/<project-slug>/condition_plan.yaml`
- `outputs/<project-slug>/run_plan.md`
- `outputs/<project-slug>/critical_review.md`
- `outputs/<project-slug>/analysis/summary.json`
- `outputs/<project-slug>/plan_update.json`
- `outputs/<project-slug>/research_decision.md`
- `outputs/<project-slug>/memory/`

## Core Skills

### `idea-generation`

Purpose: generate, refine, and rank candidate research ideas with explicit feasibility and novelty criteria.

Directory: `skills/idea-generation/`

### `brainstorming-research-ideas`

Purpose: expand the candidate idea space using structured ideation lenses such as contradiction hunting, abstraction shifts, and cross-pollination.

Directory: `skills/brainstorming-research-ideas/`

### `creative-thinking-for-research`

Purpose: apply deeper cognitive creativity frameworks such as bisociation, problem reformulation, and adjacent-possible exploration.

Directory: `skills/creative-thinking-for-research/`

### `novelty-assessment`

Purpose: pressure-test whether an idea is meaningfully new or only a trivial extension.

Directory: `skills/novelty-assessment/`

### `scientific-brainstorming`

Purpose: explore a fuzzy research space through interactive questioning, reframing, and interdisciplinary prompts.

Directory: `skills/scientific-brainstorming/`

### `trend-grounded-opportunity-finding`

Purpose: derive and rank candidate projects from trend signals, method shifts, and observed research gaps.

Directory: `skills/trend-grounded-opportunity-finding/`

### `template-grounded-idea-generation`

Purpose: generate ideas that are explicitly constrained by an existing experiment harness, codebase, and resource envelope.

Directory: `skills/template-grounded-idea-generation/`

### `hypothesis-generation`

Purpose: turn observations, anomalies, or early evidence into competing mechanistic hypotheses with testable predictions.

Directory: `skills/hypothesis-generation/`

### `research-planning`

Purpose: create the canonical research plan, task graph, risks, deliverables, and evaluation framing.

Directory: `skills/research-planning/`

### `success-signal-experiment-planning`

Purpose: turn a study direction into staged work with explicit success signals, expected artifacts, dependencies, and preflight checks.

Directory: `skills/success-signal-experiment-planning/`

### `research-template-design`

Purpose: design reusable experiment templates with stable files, baseline outputs, and ideation contracts.

Directory: `skills/research-template-design/`

### `atomic-decomposition`

Purpose: decompose a method into auditable conceptual atoms with math-to-implementation traceability.

Directory: `skills/atomic-decomposition/`

### `math-reasoning`

Purpose: formalize assumptions, notation, derivations, proofs, and statistical-test selection.

Directory: `skills/math-reasoning/`

### `algorithm-design`

Purpose: convert a method specification into pseudocode, interfaces, and architecture diagrams.

Directory: `skills/algorithm-design/`

### `experiment-design`

Purpose: define staged experiments, baselines, ablations, metrics, seeds, and hyperparameter search.

Directory: `skills/experiment-design/`

### `condition-role-experiment-design`

Purpose: express experiments with portable reference, proposed, and variant conditions instead of domain-specific baseline buckets.

Directory: `skills/condition-role-experiment-design/`

### `baseline-anchored-experiment-design`

Purpose: plan a small coherent run sequence relative to an existing baseline and fixed execution interface.

Directory: `skills/baseline-anchored-experiment-design/`

### `scientific-critical-thinking`

Purpose: audit research claims, evidence quality, confounding, statistical pitfalls, and design validity.

Directory: `skills/scientific-critical-thinking/`

### `data-analysis`

Purpose: summarize results, recommend statistical tests, and produce auditable significance reports.

Directory: `skills/data-analysis/`

### `stage-reflection-plan-updates`

Purpose: revise the remaining stage plan after a baseline, suspicious iteration, or other meaningful checkpoint.

Directory: `skills/stage-reflection-plan-updates/`

### `pivot-refine-research-decision`

Purpose: choose whether a research direction should proceed, refine, or pivot after early evidence and analysis.

Directory: `skills/pivot-refine-research-decision/`

### `research-memory-evolution`

Purpose: distill ideation and experiment outcomes into durable memory that can guide future planning and iteration.

Directory: `skills/research-memory-evolution/`
