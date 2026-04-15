# Reporting Framework — Data Annotation Company

## Deliverable Set (Every Batch and Final Project)

| Document | When | Content |
|----------|------|---------|
| Pilot quality report | After pilot | Kappa, label distribution, Claude accuracy, guidelines used |
| Batch quality report | After each 500-item batch | Kappa, label distribution, gold item accuracy |
| Final quality report | Project close | All batches, overall kappa, full label distribution, methodology summary |
| JSONL output | Per batch and final | Annotated items in delivery format |
| Annotation guidelines | Project start | Full guidelines document, versioned |

---

## Batch Quality Report Template

```markdown
# Batch Quality Report — {project_id} — Batch {n} — {date}

## Summary

- Items in batch: {X}
- Items delivered (confirmed label): {X}
- Items flagged (no confident label): {X}
- Items excluded (annotation error): {X}

## Quality Metrics

| Metric | Value | Target |
|--------|-------|--------|
| Cohen's kappa (claude vs. reviewer) | {X.XX} | ≥ 0.75 |
| Cohen's kappa (reviewer_01 vs. reviewer_02) | {X.XX} | ≥ 0.75 |
| Claude first-pass accuracy on gold items | {X}% | ≥ 80% |
| Human QA rate applied | {X}% | Per task type calibration |

## Label Distribution

| Label | Count | % of Batch |
|-------|-------|-----------|
| [label_1] | X | X% |
| [label_2] | X | X% |
| [label_3] | X | X% |

## Disagreement Analysis

Items where reviewers disagreed: {X} ({X}% of batch)
Most common disagreement: {label_A} vs. {label_B} — {X} occurrences
Resolution: [guideline clarification added / items re-annotated / flagged for client]

## Guidelines Version

Guidelines version applied to this batch: v{X.X}
Any changes from previous batch: [yes: what changed / no]

## Delivery

Output file: {project_id}_batch_{n}_{date}.jsonl
Items in output: {X}
```

---

## JSONL Schema

Standard schema for text classification:

```json
{
  "id": "item_001",
  "text": "The product arrived damaged and customer service was unresponsive.",
  "label": "negative",
  "confidence": 0.94,
  "annotator": "claude_first_pass",
  "reviewed_by": "reviewer_01",
  "review_status": "confirmed",
  "batch": "batch_001",
  "annotation_date": "2024-01-15"
}
```

`review_status` values:
- `confirmed` — human reviewer agreed with Claude label
- `corrected` — human reviewer changed the label (final label is correct)
- `flagged` — human reviewer could not confidently assign a label (excluded from training data)

---

## Kappa Score Communication

Always report kappa as a number with context:

> "Batch 3 kappa: 0.83 (substantial agreement, above our 0.75 threshold)"

Never report kappa without the interpretation. Clients may not know what 0.83 means — tell them.

For below-threshold batches (internal only, never delivered):
> "Batch held for rework — kappa: 0.69. Identified disagreement pattern in [label pair]. Guidelines updated. Re-annotation in progress. Revised delivery: [date]."
