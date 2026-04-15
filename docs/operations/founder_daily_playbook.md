# Founder Daily Playbook — Data Annotation Company

## Morning (20 minutes)

1. Read `working_memory.md` — active projects, batch stages, kappa status, contractor queue
2. Check email — client messages, contractor questions (answer annotation questions within 4 hours)
3. Check Label Studio — any batch ready for kappa calculation?
4. Review deadlines — any batch due today or tomorrow?
5. Today's 3 priorities

---

## Deep Work Block 1 (3 hours, 8:00–11:00 AM)

Annotation work:
- Load next batch into Label Studio if previous batch is approved
- Review Claude first-pass output for batches in QA stage
- Calculate kappa when batch is complete
- If kappa ≥ 0.75: generate JSONL and quality report
- If kappa < 0.75: run disagreement analysis, update guidelines, re-annotate problem items

Business development (when no annotation work is urgent):
- Outreach: 10 LinkedIn/Twitter messages
- Content: write weekly LinkedIn post
- Proposals: draft for any qualified discovery calls

---

## Midday Check-In (15 minutes, 11:00 AM)

- Check contractor messages — any questions on live annotations?
- Check Label Studio progress — how far through the current batch?
- Respond to client messages

---

## Deep Work Block 2 (2 hours, 11:15 AM–1:15 PM)

- Continue annotation work or guidelines writing
- Improve loop: when a batch closes, log the project metrics
- Contractor management: calibrate new contractors, review contractor performance data

---

## Admin Block (30 minutes, 1:15–1:45 PM)

- Update PROGRESS.md
- Log Claude API usage
- Track contractor payment schedule
- File any signed agreements

---

## End of Day (15 minutes)

Run `daily_review.md`. Write tomorrow's 3 priorities.

---

## Annotation Work Rhythm

**Per batch (500 items):**
- Claude first-pass: 1–2 hours (API calls + spot-check)
- Human QA (at 30% rate): 2–3 hours contractor time (assign and wait)
- Kappa calculation: 15 minutes
- JSONL + quality report generation: 30 minutes
- Total calendar time per batch: 1–2 days (most is waiting for contractor)

**Parallel batches:** Can have 2 batches in concurrent contractor review. More than that becomes hard to track.

---

## Energy Management

- Guidelines writing requires deep focus — do it in the morning block
- Kappa analysis requires careful attention — never rush it
- Contractor assignment and admin can happen in the afternoon
- Discovery calls: Tuesday and Thursday afternoons
