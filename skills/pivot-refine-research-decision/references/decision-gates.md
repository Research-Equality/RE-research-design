# Decision Gates

Use these gates when deciding `PROCEED`, `REFINE`, or `PIVOT`.

## Minimum Criteria for `PROCEED`

All of the following should hold:

1. At least two reference conditions and the proposed condition have results
2. The primary metric is clearly defined, including direction and units when relevant
3. Each condition has at least three seeds or repetitions
4. There are no integrity red flags such as copied per-seed values across supposedly different conditions
5. The current analysis quality is at least minimally trustworthy

If any of these fail, do not choose `PROCEED`.

## When to Choose `REFINE`

Choose `REFINE` when:
- the hypothesis still looks plausible
- comparisons are incomplete or noisy
- baselines are weak or missing
- metric definitions are unclear
- more seeds, ablations, or cleanup could materially change the conclusion

## When to Choose `PIVOT`

Choose `PIVOT` when:
- the core premise is contradicted by evidence
- the predicted mechanism does not show up even after credible tests
- the question turned out to be uninteresting or untestable
- the required rescue would amount to a different project

## Output Structure

Recommended markdown:

```markdown
## Decision
REFINE

## Justification
The current direction remains plausible, but the evidence does not yet clear the quality bar for proceed.

## Evidence
- Proposed method beats one reference but not the strongest one.
- Only two seeds were run for one condition.
- The primary metric is defined, but one ablation appears misconfigured.

## Next Actions
- Rerun the strongest reference with matched seeds.
- Fix the broken ablation and rerun.
- Re-evaluate after the updated comparison table is available.
```
