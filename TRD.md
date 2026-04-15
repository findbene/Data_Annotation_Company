# Technical Requirements Document
# Data Annotation Company

---

## Core Stack

**Label Studio** — annotation project management UI
- Open source, self-hosted
- Supports: text classification, NER, sentiment, QA, image annotation
- Multiple annotators on same project (IAA calculation built in)
- Import/export JSONL natively

**Claude API** — first-pass annotation
- Model: claude-haiku-4-5-20251001 (fast, cost-efficient for classification)
- claude-sonnet-4-6 for complex NER or nuanced judgment tasks
- Prompt template per task type (see internal tools)

**Python (sklearn)** — IAA calculation
```python
from sklearn.metrics import cohen_kappa_score
kappa = cohen_kappa_score(claude_labels, human_labels)
```

**Python (pandas + JSONL)** — data pipeline
- Load raw items → batch for Claude → parse responses → format JSONL → output

---

## Annotation Pipeline Architecture

```
Raw items (CSV/JSON)
        ↓
Preprocessing script (normalize text, assign IDs)
        ↓
Claude annotation (batch API calls, structured output)
        ↓
Label Studio (human QA review interface)
        ↓
Disagreement resolution (third reviewer)
        ↓
JSONL export + QA stats
        ↓
Client delivery
```

---

## Claude Annotation Prompt Template (Classification)

```python
CLASSIFICATION_PROMPT = """
You are a professional data annotator. Your task is to classify the following text.

Taxonomy:
{taxonomy}

Annotation guidelines:
{guidelines}

Examples:
{examples}

Text to classify:
{text}

Respond with ONLY the label from the taxonomy. Nothing else.
Label:
"""
```

For structured output, use Claude's JSON mode to enforce label validity.

---

## JSONL Output Format

```json
{"id": "item_001", "text": "Sample text here", "label": "positive", "confidence": 0.94, "claude_label": "positive", "human_label": "positive", "review_status": "confirmed", "annotator": "claude-haiku-4-5", "reviewer": "human_qa_1"}
```

---

## Quality Control

**Kappa calculation:** After every batch of 100 items, calculate rolling kappa between Claude and human reviewer.

**Confidence scoring:** Use logprobs (where available) or prompt Claude to output a confidence score (1–5). Flag low-confidence items for priority human review.

**Calibration set:** 50 items with known correct labels. Used to onboard new human reviewers. Any reviewer scoring < 80% accuracy on calibration set requires retraining before working on production data.

---

## Data Security

- Client data in isolated directory per project
- Never committed to git
- JSONL exports encrypted at rest (AES-256) if they contain PII
- Deleted within 30 days of delivery confirmation
- Contractor access: Label Studio only — no direct file system access to raw data
