# Plan Template

Recommended Markdown structure:

```markdown
## Assumptions and Scope
- ...

## Stages
### Stage 1: ...
- Goal:
- Success Signals:
  - ...
- What to Run:
  - ...
- Expected Artifacts:
  - ...

### Stage 2: ...
- Goal:
- Success Signals:
  - ...
- What to Run:
  - ...
- Expected Artifacts:
  - ...

## Dependencies
- Data:
- Compute:
- Environment:

## Iteration Triggers
- If X happens, switch dataset/model/objective because ...

## Evaluation Protocol
- Splits:
- Primary Metric:
- Baselines:
- Data Quality Checks:

## Environment Preflight
- GPU / CUDA / disk checks:
- Required packages:
```

## Good Success Signals

- Improvement over the strongest current baseline
- Stable results across at least three seeds or folds
- No obvious data leakage or evaluation mismatch
- Artifact bundle is complete enough for downstream analysis

## Weak Success Signals

- "Looks promising"
- "Training finished"
- "The plot seems better"

These are not decision-grade signals.
