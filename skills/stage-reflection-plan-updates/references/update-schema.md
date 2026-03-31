# Update Schema

Recommended JSON shape:

```json
{
  "completed": ["baseline stage complete"],
  "unmet_success_signals": [
    "variance remains high across seeds",
    "strongest baseline comparison is still missing"
  ],
  "skill_suggestions": ["data-analysis", "scientific-critical-thinking"],
  "stage_modifications": [
    {
      "stage": "Stage 2",
      "change": "Repeat with three seeds and matched evaluation budget."
    }
  ],
  "new_stages": [
    {
      "title": "Diagnostic sanity checks",
      "goal": "Verify metric correctness and data split integrity.",
      "success_signals": [
        "metric reproduces baseline table within tolerance",
        "no train-test contamination is detected"
      ],
      "what_to_run": [
        "rerun baseline evaluation",
        "audit split generation"
      ],
      "expected_artifacts": [
        "sanity_check_report.md",
        "recomputed_metrics.json"
      ]
    }
  ],
  "todo_updates": [
    "replace the old stage-2 objective with a stability-focused rerun"
  ]
}
```

## Field Meanings

- `completed`: stages or major items now treated as done
- `unmet_success_signals`: why the current evidence is still insufficient
- `skill_suggestions`: optional next skills to apply
- `stage_modifications`: targeted edits to current stages
- `new_stages`: newly justified stages
- `todo_updates`: concise checklist deltas for the main plan
