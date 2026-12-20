# Contributing

Issues and pull requests are welcome.

## Before opening a pull request

```bash
pip install -r requirements.txt ruff
ruff check .
python analysis/analyze.py
git diff --stat results/summary.csv results/per_run_metrics.csv
```

- Keep pull requests focused on one change.
- Firmware changes must still build with `bash sync.sh` (Contiki 3.0, `TARGET=sky`).
- If a change affects the results, re-run the simulations (`bash simulation/run_all.sh`),
  commit the new logs in `results/raw/`, and update the tables in `README.md`.
- Write commit messages in the imperative mood, for example `Add gateway retry timer`.

## Reporting issues

Use the issue templates and include your OS, how you ran the project (WSL or native Ubuntu),
and the full command output.
