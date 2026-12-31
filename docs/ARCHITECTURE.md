# Architecture

## 1. System overview

The application has two runtime components:

| Component | Entry point | Responsibility |
|---|---|---|
| Express API | `server/index.ts` | Retrieves the RSS feed, normalizes entries, and adds keyword-based topic, triage, and hotspot fields |
| React client | `src/App.tsx` | Requests report data, manages search/filter/selection state, and renders the feed and map |

During local development, Vite listens on port `5173` and proxies `/api` requests to Express at `http://localhost:4000`. Express uses port `4000` by default, or the numeric `PORT` environment variable.

## 2. Request lifecycle

1. The client calls `GET /api/news` when the dashboard mounts or the user selects **Refresh**.
2. Express uses `rss-parser` to retrieve the BBC World RSS feed.
3. The server takes up to 50 feed entries.
4. Each entry is normalized into an object containing an ID, title, summary, article link, source, publication date, topic, triage label, and optional coordinates.
5. The API returns the reports as a JSON array.
6. The client stores the response in React state and selects the first report when available.
7. Search and filter criteria are applied in the browser.
8. Filtered reports appear in the feed. Reports with non-null coordinates also appear as Leaflet markers.
9. Selecting a report updates the detail panel; if coordinates exist, the map moves to that approximate hotspot.

The frontend does not retrieve RSS directly. Its data dependency is the local `/api/news` endpoint.

## 3. API data contract

### `GET /api/news`

A successful response is a JSON array containing up to 50 reports.

| Field | Type | Origin / behavior |
|---|---|---|
| `id` | string | RSS GUID, article link, or title/date/index fallback |
| `title` | string | RSS title; defaults to `Untitled report` |
| `summary` | string | Feed snippet/content/summary, markup stripped, whitespace normalized, then truncated to 160 characters |
| `link` | string | RSS link; defaults to `#` |
| `source` | string | RSS feed title; defaults to `RSS Source` |
| `pubDate` | string | RSS publication date; defaults to an empty string |
| `type` | `cyber` / `protest` / `conflict` | Keyword-derived topic |
| `severity` | `critical` / `high` / `medium` | Keyword-derived triage label |
| `location` | `[number, number]` or `null` | First matching static hotspot coordinate, or null |

If retrieval or parsing of the upstream feed fails, the API responds with HTTP `502` and:

```json
{
  "error": "The upstream news feed is currently unavailable."
}
```

The current client catches a failed request, clears the report list and selection, and ends its loading state. A dedicated visible error and retry state are not yet implemented.

## 4. Server-side enrichment

All report enrichment currently happens in `server/index.ts`.

### 4.1 Text normalization

The server selects the RSS title and a summary candidate, strips HTML-like tags, collapses whitespace, and trims the result. The summary is limited to 160 characters in the API response.

### 4.2 Topic classification

The server checks the combined title and summary using configured keyword groups:

- **Cyber:** cyber, hack, data, ransomware, breach
- **Protest:** protest, march, rally, demonstration, strike, riot
- **Conflict:** fallback when neither earlier group matches

The first matching category wins. This is rule-based labeling, not semantic classification.

### 4.3 Triage label

The server applies the following priority order:

1. **Critical:** war, attack, kill, dead, blast, explosion, nuclear, crisis, hostage, bomb, massacre
2. **High:** threat, warning, sanction, cyber, hack, breach, military, strike, protest, riot, storm
3. **Medium:** fallback when no configured term matches

Critical terms take precedence if a report contains terms from more than one group. The label is a review hint only; it is not a probability, prediction, or validated severity assessment.

### 4.4 Hotspot matching

The server checks the combined title and summary against a static list of hotspot keywords. Text and terms are normalized to lowercase alphanumeric words before matching, reducing accidental substring matches. The first matching hotspot supplies a fixed latitude/longitude pair.

If no keyword matches, the API returns `location: null`. The report remains in the feed but is not plotted on the map.

**Important:** this is a keyword-to-hotspot lookup, not geocoding. A mention of a country, city, leader, or institution does not prove that the event took place there. The first-match strategy can also miss multiple locations or choose a contextual mention.

## 5. Client-side state and presentation

The main state in `src/App.tsx` includes:

| State | Purpose |
|---|---|
| `news` | Complete report array returned by the API |
| `selected` | Currently selected report |
| `search` | Search text for title, summary, and source |
| `typeFilter` | Topic filter |
| `severityFilter` | Triage-label filter |
| `sourceFilter` | Publisher/source filter |
| `loading` | Initial or manual request state |
| `lastUpdated` | Local time shown after a successful refresh |

Filtering is performed in the browser. The same filtered array drives the report list and map markers, so applying a filter affects both views.

## 6. External services

| Service | Use | Dependency |
|---|---|---|
| BBC World RSS | Upstream news items | Feed must be reachable and parseable |
| Carto | Dark map tiles | Tile service and network connection |
| OpenStreetMap | Map data attribution | Attribution is displayed through Leaflet |

The project does not maintain a local archive of RSS entries or map tiles.

## 7. Current design boundaries

- One configured RSS feed; no source configuration UI.
- No persistent database or historical event store.
- No event deduplication or clustering.
- No entity resolution or contextual geocoding.
- No claim verification or source-reliability scoring.
- No automated refresh interval.
- No automated test script currently defined in `package.json`.

The interface helps users find and review reports; it does not turn RSS content into verified intelligence.

## 8. Potential extensions

1. **Feed adapters:** isolate source-specific parsing and normalize multiple publishers into a shared report contract.
2. **Event grouping:** distinguish individual articles from the events they describe.
3. **Entity extraction and geocoding:** resolve locations from context and retain a location-confidence value.
4. **Persistence:** store reports and event updates for timeline and historical analysis.
5. **Evaluation:** add fixtures and tests for parser behavior, keyword edge cases, API failures, and location matching.
6. **Analyst annotations:** record source provenance, corroboration, uncertainty, and assessment changes.

Any new automated label should expose the evidence and rule behind it rather than presenting a score without explanation.
