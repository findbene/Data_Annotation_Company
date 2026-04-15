---
name: Anti-Patterns
description: Patterns that cause quality or business problems — avoid these
type: feedback
---

# Anti-Patterns — Data Annotation Company

## Quality Anti-Patterns

**Anti-pattern: Delivering below kappa 0.75.**
Even once. Even with client pressure. Even when the deadline has passed. The moment you deliver below your published standard, you've made the standard meaningless. "We target kappa ≥ 0.75 but delivered 0.68 this time" is not a firm. Rework the batch. Communicate the delay. Deliver above threshold.

**Anti-pattern: No guidelines before annotation.**
"We'll figure it out as we go." This produces annotation drift: label definitions evolve during the project and early items are annotated differently than late items. Write the guidelines, get client approval, then start. Every time.

**Anti-pattern: Large batches without kappa checkpoints.**
Running 5,000 items and measuring kappa once at the end. If there's a systematic labeling error, you've built it into 5,000 items. Measure after every 500.

**Anti-pattern: Using client data for contractor calibration.**
The gold standard set must be created from synthetic data or a small approved sample — never from the main project data. Contractors who saw the "correct" labels on calibration items cannot give unbiased annotations on those same items in the live project.

**Anti-pattern: Relying on Claude alone (no human QA).**
Claude first-pass is not the final annotation. It is a draft. For any task type where Claude accuracy is below 85%, human review rate must be higher. For new task types with unknown Claude accuracy: 100% human review until accuracy is measured.

**Anti-pattern: Vague label definitions.**
"Positive: the customer is happy." What does happy mean — explicit praise, or just not negative? Every label definition must be precise enough that two different annotators reading it independently would make the same call on the same item.

## Contractor Anti-Patterns

**Anti-pattern: One contractor for a large project.**
If your only contractor goes dark mid-project, you have no redundancy and a delivery failure. Maintain 3–5 vetted contractors. Large projects (> 5,000 items) use at least 2 active contractors.

**Anti-pattern: Paying by the hour for annotation.**
Hourly pay rewards time spent, not accuracy. A contractor who checks items quickly may flag "rush" work as accurate. Per-item pay fails fast: inaccurate work gets caught at QA and doesn't get paid.

**Anti-pattern: Skipping calibration for "simple" tasks.**
"This task is so straightforward, I don't need to calibrate." Every new task type, every new contractor — calibration runs. Simple tasks still have edge cases that produce systematic errors.

## Business Anti-Patterns

**Anti-pattern: Taking a project below 5,000 items at standard rates.**
Below 5,000 items, the setup cost (guidelines, calibration, Label Studio configuration) is a large fraction of the revenue. Take smaller projects only as pilots (flat fee) that are likely to expand.

**Anti-pattern: Promising kappa on task types you haven't run before.**
"We deliver kappa ≥ 0.75 on all tasks." Have you run this task type before? Do you know where Claude struggles on it? Do you have contractors calibrated for it? Promise what you can prove. For new task types: "We target ≥ 0.75 and will pilot before committing to the full project."
