# Global Rules — Data Annotation Company

## Quality Floor

**Cohen's kappa ≥ 0.75 on every delivery. No exceptions.**

If a batch comes in below 0.75: it goes back into QA, not to the client. The client never sees a below-threshold batch without explicit disclosure and their written acceptance.

This is not a target — it is the minimum. Our published standard. If a client asks why their timeline slipped, the answer is: "We held a batch for additional QA to meet our kappa standard. We don't deliver below 0.75."

## Annotation Methodology

Every project follows this pipeline:

```
GUIDELINES → CALIBRATION → CLAUDE FIRST-PASS → HUMAN QA → KAPPA CALC → DELIVER
```

No step is optional. No shortcut between them.

## Data Handling

- Client data in `/projects/{project_id}/` — gitignored
- Never used as contractor calibration data — use synthetic or approved samples only
- Never sent to any third-party service other than Label Studio (self-hosted or approved hosted) and the Claude API
- Deleted within 30 days of project close unless client requests longer retention

## Communication Standards

- Report kappa scores to clients on every batch delivery — never hide quality metrics
- If kappa is below 0.75 and we're reworking, tell the client: "We held this batch for QA. Revised delivery by [date]."
- Never overpromise kappa on project types we haven't run before. Say "We target ≥ 0.75 and have achieved it consistently on [similar task types]."
- Contractor calibration results are never shared with clients — internal only

## Project Scale Rule

Minimum viable project: **5,000 items**.

Below 5,000 items: the economics don't work (setup cost vs. revenue). Take smaller projects only as portfolio pieces (charge a pilot rate) or if they're likely to expand.
