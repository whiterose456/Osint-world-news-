# Intelligence Signal Analysis Framework

This document describes a lightweight analyst workflow for turning news reports into **signals worth monitoring**. It is designed to complement the dashboard's existing keyword labels—not to treat headlines as verified intelligence.

## 1. Event, signal, and trend

- **Report:** one item from a news source.
- **Event:** multiple reports describing the same underlying occurrence.
- **Signal:** an event or pattern that may indicate a meaningful change.
- **Trend:** multiple related signals evolving over time.

A single dramatic headline is not automatically a strong signal. Repetition, independent corroboration, context, and change over time matter.

## 2. Signal dimensions

Review each event across these dimensions. Use a qualitative rating (Low / Moderate / High) and record the evidence supporting it.

| Dimension | Analyst question |
|---|---|
| Impact | If confirmed, how consequential could this event be? |
| Novelty | Is this meaningfully different from the recent baseline? |
| Momentum | Is the situation accelerating, spreading, or escalating? |
| Confidence | How well is the report corroborated and sourced? |
| Exposure | What systems, populations, regions, or sectors could be affected? |

Keep **impact** separate from **confidence**: a high-impact claim with low confidence should be surfaced for verification, not presented as established fact.

## 3. Suggested triage score

A transparent prioritization score can help decide what an analyst reviews first. This is an illustrative heuristic, not a validated risk model.

Assign each dimension a score from 1 to 5:

- Impact (I)
- Novelty (N)
- Momentum (M)
- Confidence (C)

Suggested formula:

`Signal Priority = 0.35I + 0.25N + 0.20M + 0.20C`

The resulting score is between 1 and 5. Suggested triage bands:

| Score | Triage | Meaning |
|---|---|---|
| 1.0–2.0 | Routine | Monitor through normal feed review |
| 2.1–3.0 | Watch | Keep an eye on updates or corroboration |
| 3.1–4.0 | Elevated | Review sources and related events |
| 4.1–5.0 | Priority | Prompt analyst review; do not imply certainty |

Do not calculate a score if evidence is too sparse. Mark the event **Insufficient information** instead.

## 4. Corroboration and source hygiene

Before treating an event as a signal:

1. Open the original article; do not rely only on the feed snippet.
2. Check publication time, update time, and whether the article is describing a new event or an older one.
3. Look for corroboration from independent sources. Several outlets repeating the same wire report do not necessarily count as independent confirmation.
4. Separate confirmed details from allegations, estimates, and analysis.
5. Note source limitations, access restrictions, and missing context.
6. Preserve links and timestamps so another analyst can reproduce the assessment.

A source count is not a credibility score. Evaluate independence, provenance, reporting method, and transparency.

## 5. Event clustering and change detection

Reports may be grouped into an event when they share several features:

- overlapping named entities (people, organizations, locations)
- similar event descriptions or keywords
- compatible time windows
- links to the same underlying incident

After clustering, monitor changes such as:

- new actors or locations mentioned
- a change in event frequency
- movement from statements to reported actions
- increasing geographic spread
- newly reported impact or disruption
- conflicting reports or corrections

These observations can form a timeline. Avoid interpreting correlation or repeated coverage as proof of causation.

## 6. Location confidence

Geographic placement should carry its own confidence label:

- **Exact:** article explicitly identifies a place and it can be resolved reliably.
- **Approximate:** a broader area is stated, but precision is limited.
- **Unconfirmed:** location inferred from context or not reliably resolved.
- **Unknown:** no defensible location available.

Never use a random fallback coordinate. An unknown location is better than a misleading map marker. This framework is especially important when map visualization may influence decisions.

## 7. Analyst note template

Copy this template for an event that needs follow-up:

```text
Event:
First observed:
Last updated:
Sources:
Independent corroboration:
Location / location confidence:
What is confirmed:
What is unconfirmed:
Impact (1–5):
Novelty (1–5):
Momentum (1–5):
Confidence (1–5):
Signal priority (optional):
Why it matters:
What to monitor next:
Assessment timestamp:
```

## 8. Responsible use

- Treat feed classifications and scores as review aids, not automated conclusions.
- Do not publish personal data or speculate about private individuals.
- Do not infer intent from incomplete reporting.
- Revisit assessments when new evidence arrives; retain corrections and uncertainty.
- Use this workflow for situational awareness and research, not as a substitute for domain expertise or official guidance.

## 9. How this could be integrated into the dashboard

A future **Signals** view could build on the current RSS pipeline:

1. Deduplicate and cluster similar reports into events.
2. Store event first-seen and last-seen timestamps.
3. Show corroborating source links and source independence notes.
4. Display impact, novelty, momentum, and confidence separately.
5. Let users watch an event and see a chronological update timeline.
6. Replace random geolocation fallbacks with explicit location-confidence states.

The framework should remain explainable: every label or score should show the underlying reports and the reason it was assigned.
