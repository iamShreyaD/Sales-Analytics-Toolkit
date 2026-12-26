# Sales Analytics Toolkit (pure Python)

## What this project does
A command-line toolkit that generates a messy online-store sales dataset, cleans it, analyses it with statistics written from scratch, and exports a report. Standard library only (no NumPy, pandas or matplotlib).

## Project structure
```
sales_toolkit/
├── generate_data.py    # creates sales.csv with deliberate mess
├── models.py           # Order, BulkOrder, InvalidOrderError
├── cleaning.py         # load, clean, @log_step, iter_batches
├── stats_tools.py      # mean, median, std_dev, regression, group_by, pivot...
├── report.py           # formatted table, text bar chart, report.txt, summary.json
├── main.py             # menu-driven CLI
├── test_toolkit.py     # assert tests for stats_tools
└── README.md
```

## How to run (planned)
```
python generate_data.py
python main.py
python test_toolkit.py
```

## Progress tracker
- [ ] `generate_data.py`
- [ ] `models.py`
- [ ] `cleaning.py`
- [ ] `stats_tools.py`
- [ ] `report.py`
- [ ] `main.py`
- [ ] `test_toolkit.py`
- [ ] Final README

## Rules I'm following
- Allowed: `csv`, `json`, `random`, `datetime`, `collections`, `functools`, `time`
- Not allowed: NumPy, pandas, matplotlib, the `statistics` module
- Type hints and a docstring on every function and class
- One-line plan comment before writing each function

## Before submitting
- [ ] Runs from a fresh start with `python main.py`
- [ ] All tests pass
- [ ] Bad input never crashes the menu
- [ ] Numbers match a hand calculation on a small sample
- [ ] No repeated blocks of code
