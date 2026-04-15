# Annotation Quality Rules — Data Annotation Company

## Cohen's Kappa Standard

**Target:** ≥ 0.75 (substantial agreement)
**Floor:** ≥ 0.75 — do not deliver below this
**Excellent:** ≥ 0.85 — this is the goal on well-defined classification tasks

Kappa interpretation:
- < 0.60: Poor — do not deliver. Return to QA.
- 0.60–0.74: Moderate — do not deliver. Identify disagreement patterns, revise guidelines, re-annotate.
- 0.75–0.84: Substantial — acceptable for delivery.
- ≥ 0.85: Near-perfect — ideal for high-stakes ML training data.

## When to Measure Kappa

- After contractor calibration (before live project begins)
- After every 500-item batch during a large project
- On final delivery (mandatory — must be included in the quality report)

If batch kappa drops below 0.75 mid-project:
1. Stop the batch
2. Review the disagreements — is there a label that annotators interpret differently?
3. Update annotation guidelines with a clarification and a new worked example
4. Re-annotate the problem items
5. Recheck kappa

## Annotation Guidelines Requirements

Every project has written annotation guidelines before any annotation begins. Guidelines must include:

1. **Task definition:** What decision is the annotator making?
2. **Label definitions:** One paragraph per label. What does it mean? What doesn't it include?
3. **Decision tree:** For ambiguous cases, a step-by-step decision process
4. **Worked examples:** At minimum 3 examples per label — including edge cases
5. **Common mistakes:** List of known tricky cases and the correct label for each

Guidelines without worked examples for each label are insufficient. Annotators should never have to guess.

## Gold Standard Set

Every project has a gold standard set: 50–100 items with known correct labels. Used for:
- Contractor vetting (calibration set)
- Ongoing quality monitoring (insert gold items into live batches, spot-check)

Gold standard items are never revealed to annotators. They don't know which items are gold.

## Claude First-Pass Rules

Claude is used to generate a first-pass annotation for every item. This is not the final annotation — it is a draft for human review.

Claude first-pass accuracy varies by task type:
- Binary sentiment: typically 85–92% agreement with human
- Multi-class intent: typically 70–82% agreement
- Named entity recognition: varies widely — often 65–80%

Human QA rate is calibrated based on Claude accuracy on the task type:
- Claude accuracy ≥ 85%: human reviews 20–30% of items (spot-check)
- Claude accuracy 70–84%: human reviews 40–60% of items
- Claude accuracy < 70%: human reviews 100% of items (Claude is a triage tool only)

## Batch Size

Default batch size: 500 items. Measure kappa after each batch.

Do not run batches larger than 1,000 items before measuring kappa. Catching a quality problem at item 2,000 is much worse than catching it at item 500.
