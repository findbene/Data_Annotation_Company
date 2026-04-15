# QA and Review — Data Annotation Company

## Batch QA Checklist

Run before delivering any batch. Every item must be checked.

### Kappa

```
[ ] Kappa calculated for this batch: _____
[ ] Kappa ≥ 0.75? Y/N
    If no: STOP. Do not deliver. Diagnose and rework.
[ ] If using multiple reviewers: pairwise kappa calculated for each pair
[ ] Kappa included in quality report
```

### JSONL Output

```
[ ] JSONL file opens without errors (one valid JSON object per line)
[ ] All required fields present in every record:
    - id (matches client's input ID)
    - text (or text_excerpt if truncated)
    - label (or labels for multi-label)
    - annotator (claude_first_pass)
    - reviewed_by (reviewer ID)
    - review_status (confirmed / corrected / flagged)
[ ] No extra fields the client didn't request
[ ] No null labels (every item has a label — items without confident labels go to flagged status)
[ ] Item count matches expected batch size (accounting for any flagged/excluded items)
[ ] Spot-check 20 items manually: read the text, read the label — does it make sense?
```

### Label Distribution

```
[ ] Label distribution report generated
[ ] Distribution is reasonable for this task type and dataset
    → If any label < 2% of batch: is the label schema working? Is there a systematic issue?
    → If any label > 80% of batch: is the task definition creating a class imbalance? Flag to client.
[ ] Distribution included in delivery notification
```

### Quality Report

```
[ ] Batch item count
[ ] Kappa score (include which annotators were compared)
[ ] Claude accuracy on gold items in this batch
[ ] Human QA rate applied
[ ] Any items flagged (reason and count)
[ ] Any guidelines revisions during this batch (log what changed)
```

---

## Disagreement Analysis Protocol

When kappa is below threshold, run this analysis:

1. Extract all disagreed items (annotator_1_label ≠ annotator_2_label)
2. Group by label pair: how many times did annotator_1 say "positive" when annotator_2 said "neutral"?
3. Identify the most common disagreement pair — that's the guidelines gap
4. Read 10 disagreed items in that pair: what's ambiguous?
5. Write a clarification in the guidelines: a new decision rule and a new worked example
6. Re-annotate the disagreed items after the guidelines update
7. Recheck kappa on re-annotated items

If kappa improves after update: the guidelines were the issue.
If kappa doesn't improve: the task may be inherently subjective. Report to client: "We found that [label pair] has high disagreement. This may indicate the distinction is difficult for human annotators as well. Recommend reviewing the label schema."

---

## Gold Item QA

After every batch, review gold item accuracy:

```
[ ] Gold items identified in the batch
[ ] Annotator accuracy on gold: ___% (target: ≥ 80%)
[ ] If accuracy < 80%: investigate — annotation drift? New edge cases? Guidelines gap?
[ ] Log gold accuracy per batch per contractor in contractor performance log
```
