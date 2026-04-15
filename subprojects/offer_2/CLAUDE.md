# CLAUDE.md — Offer 2: NER + Guidelines Consulting

## NER Agent Context

When working on an NER annotation project, this context applies.

## Claude NER Prompt Structure

For NER, Claude must return structured span data:

```python
NER_SYSTEM_PROMPT = """
You are an expert Named Entity Recognition annotation assistant.

## Entity Types
{entity_type_definitions}

## Instructions
- Identify all entities in the text that match the entity types above
- For each entity, return: the text of the entity, its type, and its start/end character positions
- If no entities are found: return an empty list
- Return your response as JSON only

## Output Format
{
  "entities": [
    {"text": "Apple Inc.", "type": "ORG", "start": 0, "end": 10},
    {"text": "Tim Cook", "type": "PERSON", "start": 15, "end": 23}
  ]
}
"""
```

## NER Output Schema (JSONL)

```json
{
  "id": "item_001",
  "text": "Apple Inc. CEO Tim Cook announced the new product.",
  "entities": [
    {"text": "Apple Inc.", "type": "ORG", "start": 0, "end": 10},
    {"text": "Tim Cook", "type": "PERSON", "start": 15, "end": 23}
  ],
  "annotator": "claude_first_pass",
  "reviewed_by": "reviewer_01",
  "review_status": "confirmed",
  "batch": "batch_001"
}
```

## NER Quality Metrics

Kappa alone is insufficient for NER — use both:

1. **Cohen's kappa on entity type** — do annotators agree on what type of entity this is?
2. **Token-level F1** — do annotators agree on entity boundaries (which tokens are in the entity)?

```python
# Token-level F1 calculation
from seqeval.metrics import f1_score

# Convert span annotations to BIO tags for seqeval
# Then: f1 = f1_score(gold_tags, predicted_tags)
```

Both metrics reported in every quality report.

## Guidelines Consulting Agent Context

When working on a guidelines consulting engagement:

### Guidelines Document Structure

```markdown
# Annotation Guidelines — {task_name}

## Task Description
[What decision is the annotator making?]

## Label Definitions

### Label 1: {label_name}
**Definition:** [precise definition]
**Includes:** [what counts as this label]
**Excludes:** [what does not count — important for edge cases]

### Label 2: ...

## Decision Tree
[Step-by-step: "If the text contains X, then... If not, check Y..."]

## Worked Examples (3+ per label, including edge cases)

### Example 1 — {label_name}
> "{example text}"
**Label:** {label}
**Why:** [explanation]

### Edge Case Example
> "{ambiguous text}"
**Label:** {label}
**Why:** [the rule that resolves the ambiguity]

## Common Mistakes
- Mistake 1: [description] → Correct label: [label]
- Mistake 2: [description] → Correct label: [label]
```

### Gold Standard Set

50–100 items created for calibration:
- Represent all label types proportionally
- Include edge cases
- Never use client's main project data
- Verified labels are final — document reasoning for any borderline items
```
