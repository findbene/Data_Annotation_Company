# Coding Rules — Data Annotation Company

## Stack

- Python 3.11+
- Label Studio — annotation platform (self-hosted or cloud)
- Claude API — first-pass annotation
- scikit-learn — kappa calculation (`sklearn.metrics.cohen_kappa_score`)
- pandas — data handling
- jsonlines — JSONL I/O
- python-dotenv — API key management

## Kappa Calculation (Canonical Implementation)

```python
from sklearn.metrics import cohen_kappa_score
import numpy as np

def calculate_kappa(
    annotator_1_labels: list[str],
    annotator_2_labels: list[str]
) -> float:
    """
    Calculate Cohen's kappa between two annotators.
    Returns kappa score (float, -1 to 1).
    Raises ValueError if label lists have different lengths.
    """
    if len(annotator_1_labels) != len(annotator_2_labels):
        raise ValueError(
            f"Label list length mismatch: "
            f"{len(annotator_1_labels)} vs {len(annotator_2_labels)}"
        )
    return cohen_kappa_score(annotator_1_labels, annotator_2_labels)


def calculate_multi_annotator_kappa(
    annotations: dict[str, list[str]]
) -> dict[str, float]:
    """
    Calculate pairwise kappa for all annotator pairs.
    annotations: {annotator_id: [label_1, label_2, ...]}
    Returns: {"{a1}_{a2}": kappa_score, ...}
    """
    annotators = list(annotations.keys())
    results = {}
    for i in range(len(annotators)):
        for j in range(i + 1, len(annotators)):
            a1, a2 = annotators[i], annotators[j]
            key = f"{a1}_{a2}"
            results[key] = calculate_kappa(annotations[a1], annotations[a2])
    return results
```

## JSONL Output Format

Every delivery is JSONL (one JSON object per line):

```jsonl
{"id": "item_001", "text": "I love this product!", "label": "positive", "confidence": 0.95, "annotator": "claude_first_pass", "reviewed_by": "reviewer_01", "review_status": "confirmed"}
{"id": "item_002", "text": "The shipping was terrible.", "label": "negative", "confidence": 0.92, "annotator": "claude_first_pass", "reviewed_by": "reviewer_01", "review_status": "confirmed"}
```

Required fields for every item:
- `id` — unique item identifier matching the client's input
- `text` — the original text (or truncated if very long)
- `label` — the final assigned label
- `annotator` — who/what made the initial label
- `reviewed_by` — human reviewer ID
- `review_status` — confirmed / corrected / flagged

## Claude API Usage for First-Pass

```python
import anthropic
from dotenv import load_dotenv
import os

load_dotenv()
client = anthropic.Anthropic(api_key=os.getenv("ANTHROPIC_API_KEY"))

def annotate_batch(
    items: list[dict],
    system_prompt: str,
    label_schema: list[str],
    batch_size: int = 20
) -> list[dict]:
    """
    Annotate a list of items using Claude.
    Returns list of items with 'claude_label' and 'claude_confidence' added.
    """
    results = []
    for i in range(0, len(items), batch_size):
        batch = items[i:i+batch_size]
        # Build prompt for batch
        # Parse structured output
        # Append to results
    return results
```

Use structured output (JSON mode or XML tags) for Claude annotations — never parse free text.

## File Safety

All client data in validated project directories:

```python
import re
from pathlib import Path

def validate_project_id(project_id: str) -> bool:
    return bool(re.match(r'^[a-zA-Z0-9_]+$', project_id))

def get_project_path(project_id: str) -> Path:
    if not validate_project_id(project_id):
        raise ValueError(f"Invalid project_id: {project_id}")
    return Path("projects") / project_id
```
