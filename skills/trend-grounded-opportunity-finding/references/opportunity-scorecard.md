# Opportunity Scorecard

Use this compact scorecard to rank trend-derived research opportunities.

## Required Fields

- `topic`: one-sentence research question
- `signal_basis`: rising keyword, method shift, bottleneck, or domain transition
- `rationale`: why this looks promising now
- `feasibility`: `high`, `medium`, or `low`
- `main_uncertainty`: what could make the opportunity collapse
- `next_step`: the cheapest useful validation action

## Scoring Lenses

Rate each opportunity on 1-5:

- `evidence_strength`: how real the trend signal is
- `scientific_leverage`: how meaningful a positive result would be
- `testability`: how cleanly the idea can be evaluated
- `resource_fit`: how well it fits current data, code, and compute

## Ranking Guidance

- Promote opportunities with strong leverage and clear testability
- Down-rank items that are only fashionable but operationally vague
- Merge near-duplicates before ranking
- Flag ideas that need novelty checking before serious planning

## Output Shape

Recommended JSON shape:

```json
[
  {
    "topic": "Can retrieval-augmented reward models improve long-horizon planning robustness?",
    "signal_basis": ["rising keyword: reward models", "bottleneck: long-horizon planning"],
    "rationale": "Two active lines are converging, but robustness protocols remain weak.",
    "feasibility": "medium",
    "scores": {
      "evidence_strength": 4,
      "scientific_leverage": 5,
      "testability": 3,
      "resource_fit": 3
    },
    "main_uncertainty": "May require a stronger simulator than the current stack supports.",
    "next_step": "Check whether an existing benchmark and baseline harness already cover the planning setting."
  }
]
```
