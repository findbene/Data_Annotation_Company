# Self-Improving Loop — Data Annotation Company

## Purpose

Annotation quality and throughput improve only if we learn from each project. This loop captures lessons from every project and turns them into better guidelines, prompts, and workflows.

## The Loop

```
PROJECT CLOSES
      ↓
PROJECT LOG — kappa scores, Claude accuracy, contractor performance, guidelines issues
      ↓
MONTHLY EVALUATE — patterns across projects
      ↓
HYPOTHESIZE — one specific improvement to guidelines, prompts, or workflow
      ↓
TEST — apply on next pilot project or synthetic test
      ↓
MEASURE — did kappa improve? Did Claude accuracy improve? Did throughput improve?
      ↓
CHANGELOG — document what changed and result
```

## Project Log Template

```markdown
## Project: {project_id} — {task_type} — {date}

**Record count:** {n} items
**Labels:** {label_set}
**Final kappa:** {score}
**Claude first-pass accuracy:** X% (vs human final labels)

**Guidelines issues discovered:**
- [label or edge case that caused consistent disagreement]
- [what we added to guidelines to resolve it]

**Claude prompt issues:**
- [cases where Claude consistently mislabeled]
- [prompt change that improved accuracy]

**Contractor performance:**
| Contractor | Kappa vs Gold | Kappa vs Other Reviewer |
|-----------|--------------|------------------------|
| reviewer_01 | 0.XX | 0.XX |

**Time breakdown:**
- Guidelines writing: X hours
- Calibration: X hours
- Claude first-pass: X hours
- Human QA: X hours
- Kappa calculation and QA: X hours
- Delivery prep: X hours

**Client satisfaction:** 1–5
**Timeline met:** Y/N — if no, why?
```

## Monthly Evaluate

1. Read all project logs from past 30 days
2. Track kappa by task type — which task types consistently hit ≥ 0.85? Which struggle to hit 0.75?
3. Track Claude accuracy by task type — where is Claude most/least reliable?
4. Identify: which label categories cause the most disagreement across projects?

## Improvement Targets

| Metric | Target |
|--------|--------|
| Delivery kappa | ≥ 0.80 average (floor: 0.75) |
| Claude first-pass accuracy | ≥ 80% on proven task types |
| Contractor calibration pass rate | ≥ 80% of new contractors pass on first calibration |
| On-time delivery | ≥ 95% of batches on time |
| Human QA hours per 1K items | Decrease 10% per quarter |

## Prompt Library

For each task type we've run:
- Store the Claude prompt that achieved ≥ 80% accuracy
- Store examples of where it failed and why
- Store the updated prompt after improvements

File: `/docs/self_improving_loop/prompt_library/{task_type}.md`
