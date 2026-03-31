# Universal Plan Schema

Use this schema when the experiment must stay portable across domains.

## Top-Level Fields

- `experiment.type`
- `experiment.domain`
- `experiment.problem.description`
- `experiment.conditions`
- `experiment.inputs`
- `experiment.evaluation`
- `experiment.presentation`

## Condition Roles

- `reference`: standard comparator, control, or incumbent method
- `proposed`: the method or intervention under investigation
- `variant`: ablation, sensitivity probe, robustness condition, or parameter change

## Recommended YAML

```yaml
experiment:
  type: comparison
  domain: machine-learning
  problem:
    description: Improve robustness of planning under delayed rewards.
  conditions:
    - name: reference-dqn
      role: reference
      description: Standard DQN baseline.
    - name: proposed-rag-rm
      role: proposed
      description: Reward model augmented with retrieval context.
    - name: proposed-rag-rm-no-memory
      role: variant
      description: Remove memory retrieval to test contribution.
      varies_from: proposed-rag-rm
      variation: disable retrieval memory
  inputs:
    type: benchmark_dataset
    description: Fixed suite of delayed-reward planning tasks.
  evaluation:
    primary_metric:
      name: success_rate
      direction: maximize
      unit: proportion
    secondary_metrics:
      - name: reward
        direction: maximize
      - name: latency
        direction: minimize
        unit: ms
    protocol: 5 seeds on each task with identical budgets.
    statistical_test: paired_t_test
    num_seeds: 5
  presentation:
    main_figure: bar_chart
    main_table: comparison_table
```

## Design Notes

- `conditions` replaces separate baseline and ablation buckets
- `variant` conditions should be interpretable and limited in scope
- `protocol` should make repetition, seeding, and comparison rules obvious
- `presentation` should anticipate the main evidence format before execution starts
