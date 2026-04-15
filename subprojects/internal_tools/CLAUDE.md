# CLAUDE.md — Internal Tools

## Agent Context

When building or modifying internal tooling for the annotation pipeline.

## Build Priority

Tools that run on every project (highest priority):
1. Claude annotation runner
2. Kappa calculator
3. Quality report generator
4. JSONL merger
5. Gold item checker
6. Project initializer

## Canonical Kappa Implementation

Do not rewrite this:

```python
from sklearn.metrics import cohen_kappa_score

def calculate_kappa(labels_1: list[str], labels_2: list[str]) -> float:
    if len(labels_1) != len(labels_2):
        raise ValueError(f"Length mismatch: {len(labels_1)} vs {len(labels_2)}")
    return cohen_kappa_score(labels_1, labels_2)
```

Any deviation from this implementation requires a documented reason.

## JSONL I/O Pattern

```python
import jsonlines

def read_jsonl(path: str) -> list[dict]:
    with jsonlines.open(path) as reader:
        return list(reader)

def write_jsonl(records: list[dict], path: str) -> None:
    with jsonlines.open(path, mode='w') as writer:
        writer.write_all(records)
```

## Tool Output Rules

Each tool:
- Prints a human-readable status line to stdout (pass/fail, counts)
- Writes data to files only (never to stdout)
- Returns exit code 0 on success, 1 on failure
- On failure: prints the specific error to stderr, does not continue

## Validation Before Processing

Every tool that reads a JSONL file validates before processing:
- File exists and is non-empty
- Each line is valid JSON
- Required fields are present in every record
- If validation fails: stop, print error, exit code 1

## Never

- Never modify files in `/projects/{project_id}/raw/`
- Never write to `/projects/` without a validated project_id
- Never call external APIs outside of `claude_annotate.py`
- Never delete files — only write to output directories
