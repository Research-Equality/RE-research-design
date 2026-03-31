# Template Layout

Recommended minimal template:

```text
template/
  experiment.py
  plot.py
  prompt.json
  seed_ideas.json
  run_0/
  notes.txt
```

Optional additions:

```text
  latex/
  README.md
  requirements.txt
  datasets/
```

Design guidance:

- `experiment.py`: one stable entrypoint with a fixed output location contract
- `plot.py`: consumes run outputs and produces comparative figures
- `prompt.json`: concise domain framing for future ideation
- `seed_ideas.json`: a small archive of representative feasible ideas
- `run_0/`: baseline outputs generated once for the environment
- `notes.txt`: cumulative natural-language description of runs and figures

Baseline outputs should ideally include:

- metrics summary
- per-run directory
- figure-ready artifacts
- a compact machine-readable final report
