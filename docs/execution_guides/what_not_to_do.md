# What Not To Do — Data Annotation Company

## Quality Mistakes

**Do not deliver below kappa 0.75. Ever.**
The moment you do, the standard is gone. "We usually hit 0.75 but this time was 0.69" is indistinguishable from "we have no standard." Rework the batch. Communicate the delay. Deliver above threshold.

**Do not start annotation without client-approved guidelines.**
Guidelines written and not reviewed by the client cause "we never agreed that label X means this" disputes. Get the approval. It takes a day. Not getting it costs days of rework.

**Do not run full project batches without a pilot.**
A task definition problem discovered at item 10,000 requires annotating 10,000 items again. A task definition problem discovered at item 300 requires annotating 300 items again. The pilot cost is trivial vs. the rework cost.

**Do not use the main project data for contractor calibration.**
Contractors who saw 50 items with correct labels during calibration cannot annotate those same 50 items with unbiased fresh eyes. Gold standard items must be separate from the project data.

**Do not let kappa drop below 0.75 on 2 consecutive batches without a methodology review.**
One batch below threshold: diagnose and fix. Two consecutive batches below threshold: stop, review the task definition, guidelines, and contractor assignment. Something systematic is wrong.

**Do not skip gold item tracking.**
Seeding gold items into batches and tracking contractor accuracy on them is the continuous quality signal. Contractors don't know which items are gold — this keeps their attention consistent across the batch, not just on items they think you're watching.

## Contractor Mistakes

**Do not assign a live project to an uncalibrated contractor.**
Every new contractor goes through calibration first. Even if they have "10 years of annotation experience." The calibration is specific to your guidelines and your task type — not annotation in general.

**Do not rely on one contractor for any project > 2,000 items.**
Contractor unavailability mid-project is a real risk. Maintain a pool. Large projects use at least 2 contractors.

**Do not pay hourly for annotation work.**
Per-item pay creates the right incentive: accuracy counts, not time spent. Hourly pay rewards time regardless of output quality.

**Do not let contractor questions go unanswered for more than 4 hours.**
A contractor annotating with an unresolved question about a label definition will guess — and those guesses will be wrong in a systematic way. Answer questions fast.

## Business Mistakes

**Do not promise kappa on task types you haven't run before.**
"We deliver kappa ≥ 0.75 on all tasks" — have you run NER on legal contracts before? On medical text? On a custom entity schema? Don't promise what you haven't proven. Run the pilot, prove the kappa, then commit to the full project.

**Do not take projects under 500 items at per-item rates.**
Below 500 items, setup cost (guidelines, calibration, Label Studio config) is a large percentage of the revenue. Charge a flat pilot fee for small projects.

**Do not annotate highly subjective tasks without explicit kappa caveats.**
Some tasks are genuinely hard for humans to agree on (e.g., "is this tweet sarcastic?"). On these tasks, kappa of 0.60–0.70 might be the realistic ceiling for the task type — not a quality failure. Be honest with clients before starting: "This task type tends to have lower inter-annotator agreement. We target ≥ 0.75 but we should discuss realistic expectations on this specific task."

**Do not share contractor names, rates, or internal quality data with clients.**
Client knows: the methodology, the kappa score, and the deliverable. Contractor-specific data is internal. Clients don't need to know who the contractors are or what they're paid.
