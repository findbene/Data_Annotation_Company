---
name: Approved Patterns
description: Annotation and operational patterns confirmed to work — use by default
type: feedback
---

# Approved Patterns — Data Annotation Company

## Methodology

**Pattern: Guidelines with worked examples for every label.**
Annotation guidelines without worked examples produce variable interpretation and low kappa. Every label gets at minimum 3 examples — including at least one edge case. Annotators annotate examples, not concepts.

**Pattern: Gold standard items seeded into live batches.**
Annotators don't know which items are gold. This gives a continuous quality signal without disrupting annotation flow. If gold accuracy drops, catch it at batch 2, not at the end of the project.

**Pattern: Pilot before full project on any project > 2,000 items.**
200–500 item pilot, delivered with kappa score and quality report, before client approves the full project. This catches task definition problems before they propagate to 10,000 items. Client sees real quality before committing.

**Pattern: Clean before Claude, not Claude before clean.**
Claude's accuracy is much higher when the text is clean (no encoding garbage, no truncated records, no empty items). Run a basic cleaning pass before sending items to Claude first-pass.

**Pattern: Per-item pay for contractors.**
Hourly pay for annotation creates an incentive for throughput at the expense of accuracy. Per-item pay aligns throughput with accuracy — annotators don't get paid for items that fail QA.

## Quality

**Pattern: Batch size 500, kappa after every batch.**
Large batches (2,000+) that fail kappa require massive rework. 500-item batches caught early save days of rework. The overhead of measuring kappa per batch is far less than the cost of reworking 2,000 items.

**Pattern: Kappa disagreement analysis before guidelines update.**
When kappa is low, look at the specific disagreements before changing the guidelines. Is there one label that's causing all the disagreement? Is it an edge case that needs a worked example? Is it a label definition ambiguity? Identify the root cause before writing more guidelines text.

## Business

**Pattern: Publish kappa standards publicly and hold to them.**
Our published standard is kappa ≥ 0.75. This is simultaneously a quality floor and a marketing differentiator. When a prospect asks "how do you ensure quality?" the answer is: "We publish our quality standard and report the actual kappa score on every delivery. You see the number."

**Pattern: Specialize in task types with proven kappa record.**
When pitching new clients, lead with the task types where we have demonstrated ≥ 0.80 kappa — not task types we haven't run before. Build the track record in proven categories first.
