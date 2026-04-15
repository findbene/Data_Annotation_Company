# Deliverable Requirements Document
# Data Annotation Company

---

## Deliverable 1: Annotated Dataset (JSONL)

### Format

One JSON object per line. Every record includes:

```json
{
  "id": "item_001",
  "text": "The original text",
  "label": "positive",
  "confidence": 0.94,
  "claude_label": "positive",
  "human_label": "positive",
  "review_status": "confirmed",
  "annotator": "claude-sonnet-4-6",
  "reviewer": "human_qa_1",
  "timestamp": "2024-01-15T09:23:41Z"
}
```

### Quality Standards

- All items reviewed by human QA (100% in pilot; 20%+ in full project)
- All disagreements resolved (third reviewer, no ties)
- kappa ≥ 0.75 confirmed before delivery
- Spot-check: 20 random items audited against taxonomy and guidelines

---

## Deliverable 2: IAA Report

**Sections:**

1. **Summary**
   - Total items annotated
   - Human QA coverage: % of items reviewed
   - Cohen's kappa: overall and by label (if multiclass)

2. **Kappa by Label**
   | Label | Kappa | Agreement Rate |
   |-------|-------|---------------|

3. **Disagreement Analysis**
   - Count of disagreements
   - Top 3 categories of disagreement (with examples)
   - Resolution: how ties were broken

4. **Edge Case Log**
   - Items that required guideline clarification
   - Guidelines updates made during the project

5. **Confidence Distribution**
   - Histogram or table showing confidence score distribution
   - % of items flagged as low-confidence

---

## Deliverable 3: QA Report

**Sections:**

1. Total items delivered
2. Label distribution (count and % per label)
3. Inter-annotator agreement summary
4. Error rate estimate (from spot-check audit)
5. Excluded items (if any — with reason)
6. Recommended guidelines updates for future annotation projects

---

## Delivery Process

1. Run all items through pipeline
2. Export JSONL from Label Studio
3. Calculate final kappa
4. If kappa ≥ 0.75: proceed to delivery
5. If kappa < 0.75: investigate, refine, re-annotate
6. Generate QA report and IAA report
7. Internal spot-check: 20 random items audited
8. Deliver to client via secure method (SFTP or encrypted drive)
9. 5-day client review period
10. Resolve any disputed items
11. Final delivery confirmed
12. Data destruction (30 days post-confirmation)
