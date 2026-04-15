# Self-Improving Loop — Data Annotation Company

## Purpose

Annotation quality is a function of three things: guidelines quality, Claude prompt quality, and contractor quality. All three improve with deliberate iteration. The self-improving loop is the mechanism that makes this iteration systematic.

## The Loop

```
PROJECT CLOSES
      ↓
PROJECT LOG — kappa scores, Claude accuracy, guidelines issues, time breakdown
      ↓
MONTHLY EVALUATE — patterns across projects this month
      ↓
HYPOTHESIZE — one improvement to guidelines template, Claude prompt, or contractor workflow
      ↓
TEST — apply on next pilot or on synthetic test data
      ↓
MEASURE — did kappa improve? Did Claude accuracy improve? Did throughput improve?
      ↓
CHANGELOG — document what changed and result
```

## What Improves Over Time

### Annotation Guidelines Templates
Each task type (binary classification, multi-class, NER) gets a template that improves after every project. The template captures:
- Standard label definitions structure that works
- Common edge cases and their resolutions
- Decision trees refined from real disagreements

By project 10, the guidelines template for binary classification produces near-zero guidelines-related disagreements.

### Claude Prompt Library
For each task type, maintain the best-performing prompt. Track:
- The prompt
- The task type and label schema it was designed for
- Claude accuracy on the test set
- Common failure modes
- The revised prompt that improved accuracy

File: `/docs/self_improving_loop/prompt_library/{task_type}/`

### Contractor Performance Database
Track kappa history per contractor per task type. Over time:
- Match contractors to task types where they consistently perform above 0.80
- Identify contractors who are good at specific domains (customer reviews, legal text, etc.)
- Retire contractors who consistently produce kappa < 0.75 even after calibration

### Kappa Baseline by Task Type
After 5+ projects of the same task type, establish the expected kappa range. Use this to:
- Set realistic expectations with new clients
- Identify when a project is underperforming vs. the baseline
- Confidently price task types where baseline kappa is predictable

## Monthly Review

First Monday of the month:
1. Read all project logs from past 30 days
2. Look for kappa patterns by task type — what's the average kappa this month? Trend up or down?
3. Look for Claude prompt failures — any task type where Claude accuracy is < 70%?
4. Form one hypothesis, test on next project, log result
