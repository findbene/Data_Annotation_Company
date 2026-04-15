# Client Delivery Rules — Data Annotation Company

1. **Never deliver below kappa 0.75.** This is our published standard. If a batch fails to meet it, rework before delivery. If the timeline will slip as a result, notify the client immediately with a revised date.

2. **Kappa score in every delivery.** Every delivery includes the Cohen's kappa score for the batch. The client sees the quality metric. This is part of what they're paying for.

3. **JSONL is the default output format.** Unless the client specifies otherwise. One annotation per line. Schema confirmed with client at project kickoff.

4. **Guidelines delivered before annotation begins.** Annotation guidelines are a deliverable — the client reviews and approves them before we begin. If the client changes the task definition after annotation has started, that is a scope change.

5. **Pilot-first for large projects.** Any project > 2,000 items starts with a 200–500 item pilot. Client sees the pilot output, quality report, and kappa score before approving the full project. This protects both parties.

6. **Batch delivery with quality reports.** Large projects deliver in batches (500–1,000 items per batch), each with its own kappa score and quality report. The client has visibility throughout the project.

7. **Label distribution report with every delivery.** The client receives a breakdown of how labels were distributed across the batch — not just the items, but the aggregate. If the distribution is surprising (e.g., 95% of items labeled "negative"), flag it.

8. **Timeline commitments:**
   - Pilot (500 items): 5 business days
   - 2,000-item project: 10 business days
   - 10,000-item project: 3–4 weeks
   - Miss projection? Notify 3 business days before deadline.

9. **Annotation guidelines revisions.** If guidelines need to be revised mid-project (due to discovered edge cases): log the change, re-annotate any items affected by the change, include the revision history in the final delivery report.

10. **30-day question period.** After final delivery, client can ask clarifying questions about the annotation methodology, label choices, or quality metrics at no charge for 30 days.
