# OSINT World News

A lightweight news-monitoring dashboard that collects public RSS headlines, applies transparent keyword-based triage, and displays approximate geographic matches on an interactive world map.

<p align="center">
  <a href="https://osint-world-news.vercel.app"><strong>Live Demo</strong></a>
  ·
  <a href="https://github.com/whiterose456/Osint-world-news-"><strong>Source Code</strong></a>
</p>

![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?style=flat-square&logo=express)
![Leaflet](https://img.shields.io/badge/Maps-Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white)

> **Project status:** Experimental prototype. The dashboard organizes RSS reports; it does not verify claims, identify events with certainty, or produce professional intelligence assessments.

## Overview

OSINT World News provides one place to review international headlines and inspect reports that may deserve further attention. Its current pipeline is intentionally small:

1. An Express API retrieves the BBC World RSS feed.
2. The server normalizes up to 50 feed entries into a consistent JSON structure.
3. Keyword rules assign a broad topic and a triage label.
4. A static keyword-to-coordinate lookup attempts to associate each report with an approximate hotspot.
5. The React client presents the reports in a searchable, filterable feed and plots reports with a location match on a Leaflet map.

These labels and map matches are navigation aids for human review. They are not evidence that an event occurred at the mapped location or that a report has a particular level of risk.

## Features

- **RSS ingestion** from the BBC World feed through the backend.
- **Interactive world map** using Leaflet and Carto dark map tiles.
- **Search** across report titles, summaries, and source names.
- **Filters** for topic, triage label, and source.
- **Report details** with summary, publisher, publication date, location status, and original article link.
- **Explicit unknown locations:** unmatched reports remain in the feed and are not plotted.
- **Manual refresh** and a last-successful-refresh indicator.
- **Responsive interface** built with React and Tailwind CSS.

## Preview

Open the [live application](https://osint-world-news.vercel.app).

**Interpretation note:** a map marker means that a configured place keyword was found in the report text. It is an approximate hotspot association, not a verified event coordinate. Topic and triage labels are also keyword-based.

## Architecture

```text
BBC World RSS
     |
     v
Express API — GET /api/news
     |
     +--> Parse feed and take up to 50 entries
     +--> Normalize title, summary, link, source and date
     +--> Apply topic and triage keyword rules
     +--> Match text against static hotspot keywords
     |
     v
JSON report array
     |
     v
React + TypeScript client
     |
     +--> Search and filter state
     +--> Report list and selected-report panel
     +--> Leaflet markers for reports with coordinates
```

### Repository structure

```text
Osint-world-news-/
├── docs/
│   ├── ANALYST-WORKFLOW.md
│   ├── ARCHITECTURE.md
│   └── SIGNAL-ANALYSIS.md
├── server/
│   └── index.ts             # RSS retrieval and report enrichment
├── src/
│   ├── App.tsx              # Dashboard, filters, report panel and map
│   ├── main.tsx             # React entry point
│   └── index.css            # Global styles
├── index.html
├── package.json
├── tsconfig.json
└── vite.config.ts
```

Further reading:
- [Architecture and request lifecycle](docs/ARCHITECTURE.md)
- [Analyst workflow](docs/ANALYST-WORKFLOW.md)
- [Signal analysis framework](docs/SIGNAL-ANALYSIS.md)

## Technology stack

| Area | Technology | Role |
|---|---|---|
| UI | React 19 | Dashboard and client state |
| Language | TypeScript | Application types and implementation |
| Build tool | Vite 5 | Development server and production build |
| Styling | Tailwind CSS 3 | Layout and visual styling |
| API | Node.js and Express 4 | RSS endpoint |
| RSS parsing | rss-parser | Feed retrieval and parsing |
| Mapping | Leaflet and React Leaflet | Interactive map and markers |
| Map tiles | Carto dark basemap | Map tile rendering |
| Icons | lucide-react | Interface icons |
| Local development | tsx and concurrently | TypeScript server watch mode and combined scripts |

## Getting started

### Prerequisites

- Node.js 20 or later recommended
- npm
- Internet access for the upstream RSS feed and map tiles

### Install

```bash
git clone https://github.com/whiterose456/Osint-world-news-.git
cd Osint-world-news-
npm install
```

### Run locally

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173). The `dev` script starts Vite and Express concurrently. Vite proxies `/api` requests to `http://localhost:4000`.

To run the services separately:

```bash
# Terminal 1: Express API
npm run dev:server

# Terminal 2: Vite client
npm run dev:client
```

### Available scripts

| Command | Description |
|---|---|
| `npm install` | Install dependencies |
| `npm run dev` | Run frontend and backend concurrently |
| `npm run dev:client` | Start Vite on port 5173 |
| `npm run dev:server` | Start Express in watch mode (port 4000 by default) |
| `npm run build` | Build the frontend for production |
| `npm run preview` | Preview the production build |

The API port can be changed with the `PORT` environment variable. If changed, update the Vite proxy target in `vite.config.ts` to match.

## API reference

### `GET /api/news`

Retrieves the configured BBC World RSS feed and returns up to 50 normalized reports.

**Success:** `200 OK` with a JSON array.

Example (illustrative values):

```json
[
  {
    "id": "feed-item-id",
    "title": "Example headline",
    "summary": "A short article summary.",
    "link": "https://www.bbc.com/news/example",
    "source": "BBC News",
    "pubDate": "Tue, 31 Dec 2026 10:00:00 GMT",
    "type": "conflict",
    "severity": "medium",
    "location": null
  }
]
```

| Field | Type | Description |
|---|---|---|
| `id` | string | RSS GUID, article link, or generated fallback |
| `title` | string | RSS title; defaults to `Untitled report` |
| `summary` | string | Sanitized feed summary, truncated to 160 characters |
| `link` | string | Original article URL; defaults to `#` |
| `source` | string | RSS feed title; defaults to `RSS Source` |
| `pubDate` | string | Publication date supplied by the feed, or empty string |
| `type` | string | Keyword-derived topic: `cyber`, `protest`, or `conflict` |
| `severity` | string | Keyword-derived triage label: `critical`, `high`, or `medium` |
| `location` | array or null | Approximate `[latitude, longitude]` hotspot match, or `null` |

**Upstream failure:** if the feed cannot be retrieved or parsed, the API returns `502 Bad Gateway`:

```json
{
  "error": "The upstream news feed is currently unavailable."
}
```

The current client clears the feed after a failed request; a dedicated visible error and retry state are not yet implemented.

## Classification and location methodology

Enrichment is performed in `server/index.ts` using deterministic keyword matching.

### Topic

- **Cyber:** terms such as cyber, hack, data, ransomware, and breach.
- **Protest:** terms such as protest, march, rally, demonstration, strike, and riot.
- **Conflict:** fallback when neither earlier group matches.

### Triage label

- **Critical:** war, attack, kill, dead, blast, explosion, nuclear, crisis, hostage, bomb, massacre.
- **High:** threat, warning, sanction, cyber, hack, breach, military, strike, protest, riot, storm.
- **Medium:** fallback when no configured term matches.

Critical terms take precedence over high terms. These labels are not probabilities, predictions, or validated risk scores. A word match does not establish the context or seriousness of an event.

### Geographic matching

The server checks the combined title and summary against a static list of place-related keywords. The first matching hotspot supplies a fixed coordinate pair.

- A match produces an approximate map marker.
- No match produces `location: null`; the report remains in the feed.
- The system does not perform named-entity recognition, contextual geocoding, or event-location verification.

A place may be mentioned as background or as a political actor rather than as the location of the reported event. Treat every marker as a lead to inspect, not as a confirmed location.

## Responsible use and limitations

- Only one RSS source is currently ingested: BBC World.
- RSS summaries may omit context available in the full article.
- Keyword rules can produce false positives and false negatives.
- Topic and triage labels are not independently evaluated or calibrated.
- The first matching hotspot may not be the event location.
- Duplicate coverage is not grouped into unique events.
- The dashboard does not independently verify claims or assess source credibility.
- Feed freshness depends on the publisher; map rendering depends on external Carto tiles.

For responsible review:

1. Open the original article and check publication and update times.
2. Attribute claims to the publisher rather than presenting them as established facts.
3. Seek independent corroboration and check whether sources rely on the same original report.
4. Separate reported details, corroborated facts, allegations, and your own assessment.
5. Preserve uncertainty when a claim or location cannot be established.

See the [analyst workflow](docs/ANALYST-WORKFLOW.md) for a review checklist.

## Roadmap

The following are possible next steps, not currently implemented features:

- [ ] Add configurable RSS sources and per-source attribution.
- [ ] Add automated tests for parsing, classification, and API behavior.
- [ ] Improve client-side error and retry states.
- [ ] Deduplicate reports and cluster coverage around shared events.
- [ ] Add date-range filtering and optional automatic refresh.
- [ ] Introduce contextual entity extraction and geocoding with location confidence.
- [ ] Add event timelines and analyst notes.
- [ ] Track source provenance and corroboration without treating source count as proof.

## Contributing

Contributions and bug reports are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for setup and the suggested workflow. Preserve source attribution and avoid presenting heuristic outputs as verified information.

## Security

Treat RSS content and external article links as untrusted input. Do not commit credentials, tokens, or private data. See [SECURITY.md](SECURITY.md) for reporting guidance.

## License

No license file is currently present in the repository. Until a license is added, the project should not be assumed to grant permission for reuse or redistribution.

---

*An experimental project exploring public-news monitoring, explainable keyword triage, and geospatial visualization.*
