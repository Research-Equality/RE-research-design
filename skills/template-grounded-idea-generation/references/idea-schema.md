# Idea Schema

Use this JSON shape for each template-grounded idea:

```json
{
  "Name": "short_snake_case_name",
  "Title": "Human-readable research title",
  "Experiment": "Concrete outline of implementation and evaluation steps.",
  "Interestingness": 1,
  "Feasibility": 1,
  "Novelty": 1
}
```

Field guidance:

- `Name`: lowercase, concise, stable identifier
- `Title`: should read like a plausible paper or experiment title
- `Experiment`: mention where the intervention lives, how the result will be measured, and what comparison matters
- `Interestingness`: scientific upside if it works
- `Feasibility`: realistic ease of implementation and execution in the current harness
- `Novelty`: how likely the idea is to be more than a trivial extension

Rating guidance:

- `1-3`: weak
- `4-6`: plausible but limited
- `7-8`: strong
- `9-10`: exceptional; use sparingly
