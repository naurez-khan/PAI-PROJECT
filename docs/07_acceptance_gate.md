# Stage 7: Stage 1 Acceptance Gate & Verification

Pipeline Stage 7.

## Objective

Run the quality gate and automated tests; demonstrate API-to-database-to-EDA flow.

## Prerequisites

Complete Stage 6 first. Read `common.py` and the helpers used by `stage1.py:acceptance_gate`.

## Run

From the project root:

```powershell
.\.venv\Scripts\python.exe pipeline/07_acceptance_gate.py
```

## Today's implementation

The executable source is `stage1.py`, function `acceptance_gate`. The function below relies on its module imports and shared helpers; use the supplied entry point rather than pasting it into an empty file.

```python
def acceptance_gate():
    import pandas as pd
    with sqlite3.connect(DATA / "code_similarity.db") as conn:
        frame = pd.read_sql_query("SELECT * FROM solutions", conn)
    assert frame.solution_id.is_unique and frame.canonical_hash.is_unique
    assert not frame.isna().any().any()
    eligible = int((frame.groupby("problem_id").size() >= 2).sum())
    if eligible < 50:
        raise RuntimeError(f"Only {eligible} eligible problems. Increase MAX_PROBLEMS and rerun Stages 02-06.")
    quality = read_json(REPORTS / "quality.json")
    assert len(frame) == quality["accepted_solutions"]
    save_json(REPORTS / "stage1_gate.json", {"passed": True, "eligible_problems": eligible,
                                             "rows": len(frame)})
    print("Stage 1 gate passed. Freeze this snapshot before Stage 2.")
```

## Documentation to write

docs/stage1_handoff.md: commands, actual counts, failure cases, screenshots, unresolved limitations.

Use this daily log template:

- Objective and design decision:
- Exact command and dependency versions:
- Input snapshot / split / run identifier:
- Actual output counts or metrics:
- Checks passed and failures investigated:
- Evidence files or screenshots:
- Interpretation and limitations:
- Next-day dependency:

## Acceptance check

At least 50 problems have two distinct valid solutions; integrity checks and tests pass.

If this check fails, resolve it before the next day. Never insert invented output values into your report.
