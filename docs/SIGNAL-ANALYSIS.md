# Signal Analysis Framework

## Purpose and scope

This document proposes a human-led framework for reviewing news reports and identifying developments that may deserve continued monitoring. It complements the dashboard's current keyword labels; it does **not** describe an automated scoring feature that is already implemented.

The application currently retrieves one RSS feed and adds simple topic, triage, and approximate hotspot labels. The dimensions and scoring method below are an analyst workflow proposal only.

## 1. Report, event, signal, and trend

- **Report:** one article or feed item from a publisher.
- **Event:** an underlying occurrence that may be described by several reports.
- **Signal:** an event or pattern that may indicate a meaningful change.
- **Trend:** multiple related signals evolving over time.

A dramatic headline is not automatically a strong signal. Context, independent corroboration, and change over time matter.

## 2. Review dimensions

Review an event across these dimensions. Use qualitative ratings (Low / Moderate / High) and record the evidence behind each judgment.

| Dimension | Analyst question |
|---|---|
| Impact | If confirmed, how consequential could this event be? |
| Novelty | Is this meaningfully different from the recent baseline? |
| Momentum | Is the situation accelerating, spreading, or escalating? |
| Confidence | How well is the report corroborated and sourced? |
| Exposure | What systems, populations, regions, or sectors could be affected? |

Keep **impact** separate from **confidence**. A potentially high-impact claim with low confidence may deserve verification, but it should not be presented as an established fact.

## 3. Optional prioritization heuristic

The following illustrative score can help an analyst prioritize review. It is not used by the current application and has not been validated as a risk model.

Assign a score from 1 to 5 to each dimension:

- Impact (I)
- Novelty (N)
- Momentum (M)
- Confidence (C)

Suggested formula:

`Priority = 0.35I + 0.25N + 0.20M + 0.20C`

The result ranges from 1 to 5.

| Score | Suggested review priority | Interpretation |
|---|---|---|
| 1.0–2.0 | Routine | Monitor through normal review |
| 2.1–3.0 | Watch | Look for updates or corroboration |
| 3.1–4.0 | Elevated | Review sources and related events |
| 4.1–5.0 | Priority | Prompt analyst review; certainty is not implied |

Do not calculate a score when evidence is too sparse. Record **Insufficient information** instead. A numerical score should never replace the underlying evidence or analyst judgment.

## 4. Corroboration and source hygiene

Before treating a report as a meaningful signal:

1. Open the original article rather than relying only on the RSS snippet.
2. Check publication time, update time, and whether the article describes a new development or an older event.
3. Seek corroboration from independent sources. Several publishers repeating the same wire report do not necessarily provide independent confirmation.
4. Separate confirmed details from allegations, estimates, and analysis.
5. Record source limitations, access restrictions, and missing context.
6. Preserve article links and timestamps so another reviewer can reproduce the assessment.

A source count is not a credibility score. Consider provenance, independence, reporting method, and transparency.

## 5. Event grouping and change detection

Reports may be grouped as one event when they share several features:

- overlapping named entities (people, organizations, or locations)
- similar event descriptions or keywords
- compatible time windows
- references to the same underlying incident

After grouping, monitor for changes such as:

- new actors or locations
- changes in reporting frequency
- movement from statements to reported actions
- wider geographic spread
- newly reported impact or disruption
- conflicting reports, corrections, or retractions

These observations can form an event timeline. Repeated coverage is not proof of causation or independent confirmation.

## 6. Location confidence

Keep location confidence separate from confidence in the event itself:

| Status | Meaning |
|---|---|
| Exact | The article explicitly identifies a place and it can be resolved reliably |
| Approximate | A broader area is stated, but precision is limited |
| Unconfirmed | Location is inferred from context or cannot yet be resolved reliably |
| Unknown | No defensible location is available |

The current application does not calculate these confidence states. Its marker is based on the first matching static hotspot keyword. Do not treat that marker as an exact or confirmed event location.

An unknown location is better than a misleading map marker.

## 7. Analyst note template

Use this template when an event needs follow-up:

```text
Event:
First observed:
Last reviewed:
Sources:
Independent corroboration:
Location / location confidence:
What is explicitly reported:
What is independently corroborated:
What remains disputed or unknown:
Impact (1–5):
Novelty (1–5):
Momentum (1–5):
Confidence (1–5):
Priority score (optional):
Why it matters:
What to monitor next:
Assessment timestamp:
```

## 8. Responsible use

- Treat feed classifications and manually assigned scores as review aids, not automated conclusions.
- Attribute allegations and claims to the sources that report them.
- Do not publish unnecessary personal data or speculate about private individuals.
- Do not infer intent from incomplete reporting.
- Revisit assessments when new evidence arrives and preserve meaningful corrections.
- Use this workflow for research and situational awareness, not as a substitute for domain expertise or official guidance.

## 9. Possible integration with the dashboard

A future Signals view could build on the current RSS pipeline:

1. Deduplicate reports and group coverage around events.
2. Store first-seen and last-seen timestamps.
3. Display source links and notes about source independence.
4. Keep impact, novelty, momentum, and confidence as separate fields.
5. Let users follow an event and review chronological updates.
6. Replace static hotspot matches with contextual location resolution and explicit confidence states.

Any future score or label should remain explainable: show the reports and reasoning behind it, and make uncertainty visible.
