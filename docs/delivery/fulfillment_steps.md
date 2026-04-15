# Fulfillment Steps — Data Annotation Company

## Text Classification: Step-by-Step

### Phase 1: Project Setup (Days 1–3)

1. **Agreement signed** — project scope: task type, label set, item count, quality standard (kappa ≥ 0.75), output format, timeline, price
2. **Sample data received** — 20–50 items to assess task difficulty and Claude accuracy
3. **Guidelines written:**
   - Label definitions (one paragraph per label)
   - Decision tree for ambiguous cases
   - 3+ worked examples per label (including edge cases)
   - Common mistakes section
4. **Client approves guidelines** — must approve before annotation begins
5. **Gold standard set created** — 50–100 items with verified correct labels (synthetic or approved sample — never main project data)
6. **Contractors assigned** — calibrate any not previously calibrated on this task type
7. **Label Studio project configured** — task type, label set, assigned annotators

### Phase 2: Pilot (Days 3–5)

200–500 items from the actual project data:

1. Claude first-pass annotation on all pilot items
2. Calculate Claude accuracy on gold items embedded in pilot batch
3. Set human QA rate based on Claude accuracy:
   - ≥ 85% accurate: review 20–30%
   - 70–84%: review 40–60%
   - < 70%: review 100%
4. Human reviewer(s) review assigned percentage
5. Calculate kappa:
   - Claude vs. human reviewer
   - Reviewer 1 vs. reviewer 2 (if double review)
6. **If kappa ≥ 0.75:** Deliver pilot with quality report, proceed to full project
7. **If kappa < 0.75:** Review disagreements, update guidelines, re-annotate pilot, recheck kappa

### Phase 3: Full Project Annotation (Batches of 500)

For each 500-item batch:

1. Load items into Label Studio
2. Claude first-pass annotation (full batch)
3. Human QA review (at the calibrated rate for this task type)
4. Calculate kappa for the batch
5. If kappa ≥ 0.75: proceed to output generation
6. If kappa < 0.75: stop, diagnose, fix, re-annotate problem items
7. Generate JSONL output for the batch
8. Generate quality report for the batch
9. Deliver batch with kappa score and label distribution report

### Phase 4: Final Delivery

After all batches complete:

1. Combine all batch JSONL files into one final JSONL
2. Calculate overall project kappa (across all batches)
3. Final quality report: item count, kappa per batch, overall kappa, label distribution
4. Deliver final file + final quality report
5. 30-day Q&A period begins

---

## NER Annotation: Step-by-Step

Same phase structure. Key differences:

**Guidelines must include:**
- Entity type definitions with boundary rules (what counts as part of the entity span?)
- Examples of nested entities if applicable
- Examples of tricky boundary cases (e.g., "Apple Inc." — is "Inc." part of the entity?)

**Claude first-pass:** Use structured output with start/end character offsets for each entity span.

**Human QA rate:** Higher than classification — NER is more complex. Default 50–100% human review until Claude accuracy is measured on this specific entity schema.

**Quality metrics:** Cohen's kappa on entity type + token-level F1 score.
