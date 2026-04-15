# Daily Review — Data Annotation Company

## End of Day (15 minutes)

```
[ ] Update PROGRESS.md — project stages, batch completion status
[ ] Check kappa on any batch that completed today
    → If kappa < 0.75: do NOT deliver. Flag for rework.
[ ] Check contractor queue — are any contractors behind on their batch assignment?
[ ] Any contractor questions unanswered for > 4 hours? → Respond now
    (Unanswered annotation questions cause errors and delays)
[ ] Any batch delivery overdue or at risk? → Notify client now (3 business days before deadline)
[ ] Review API usage — Claude API tokens consumed today?
[ ] Tomorrow's priorities: write exactly 3
```

## Batch Kappa Log (After Every Batch)

```markdown
## Batch: {project_id} — Batch {n} — {date}

- Items in batch: X
- Kappa (Claude vs reviewer): X.XX
- Kappa (reviewer_01 vs reviewer_02, if double-review): X.XX
- Below threshold? Y/N
- If below: identified issue, action taken
- Delivered? Y/N — if yes, delivery date
```

## Contractor Check-In

Weekly check-in with active contractors (Friday):
- Batch completion rate: are they meeting the items/day target?
- Any guidelines questions or ambiguities raised?
- Any upcoming unavailability to plan around?

Record contractor availability in `working_memory.md` — especially for large projects where a contractor going dark mid-project is a significant risk.

## Weekly Label Distribution Review

Once per week, review label distributions across all batches:
- Is any label dramatically over or under-represented vs. expected?
- If a classification task produces 90% "other" labels: is the task definition too broad? Is Claude misclassifying?
- Flag to client if label distribution is surprising — they should know before training their model on it.
