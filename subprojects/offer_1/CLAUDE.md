# CLAUDE.md — Offer 1: Text Classification

## Agent Context

When working on a text classification annotation project, this context applies.

## Claude First-Pass Prompt Structure

Use structured output — never parse free text:

```python
SYSTEM_PROMPT = """
You are an expert text annotation assistant. Your task is to classify text according to the annotation guidelines below.

## Annotation Guidelines
{guidelines_text}

## Instructions
- Classify each text item according to the label definitions above
- Return your response as JSON with fields: "label" and "confidence" (0.0 to 1.0)
- If the text is ambiguous between two labels, choose the better fit and set confidence below 0.7
- Do not include any explanation — only the JSON response
"""

USER_PROMPT = """
Classify this text:
"{text}"

Respond only with JSON: {"label": "...", "confidence": 0.0}
"""
```

## Confidence Threshold

- confidence ≥ 0.80: Claude is confident — low human review priority
- confidence 0.60–0.79: Claude is uncertain — higher human review priority
- confidence < 0.60: Claude is unsure — flag for mandatory human review

Adjust human QA sampling to prioritize low-confidence items. This targets human attention where it matters most.

## Kappa Calculation

```python
from sklearn.metrics import cohen_kappa_score

# Between Claude and human reviewer
kappa_claude_human = cohen_kappa_score(claude_labels, human_labels)

# Between two human reviewers (if double review)
kappa_r1_r2 = cohen_kappa_score(reviewer_1_labels, reviewer_2_labels)

print(f"Claude vs Human kappa: {kappa_claude_human:.3f}")
print(f"Threshold met: {'Yes' if kappa_claude_human >= 0.75 else 'NO - HOLD BATCH'}")
```

## Output Schema

```python
annotation = {
    "id": item["id"],
    "text": item["text"],
    "label": final_label,          # human-reviewed label
    "confidence": claude_confidence,
    "annotator": "claude_first_pass",
    "reviewed_by": reviewer_id,
    "review_status": "confirmed" | "corrected" | "flagged",
    "batch": batch_id,
    "annotation_date": today_iso
}
```

## File Paths

```
/projects/{project_id}/
    /raw/           ← original client data
    /batches/       ← batch JSONL files pre-delivery
    /output/        ← final delivery files
    /guidelines/    ← versioned guidelines documents
    /quality/       ← kappa scores, quality reports
    /gold/          ← gold standard items (never shown to annotators)
```
