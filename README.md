# OSINT World News

A lightweight global news-monitoring dashboard that turns public RSS headlines into a searchable feed and an interactive map. It combines an Express ingestion API, transparent keyword-based triage, and Leaflet geospatial visualization.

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

---

## What it does

OSINT World News is an experimental situational-awareness interface. Its current pipeline is intentionally small and explainable:

1. The Express API retrieves the BBC World RSS feed.
2. Feed entries are normalized into report objects with source links and publication dates.
3. Keyword rules assign a broad topic and a triage label.
4. A static hotspot matcher looks for place-related terms in the headline and summary.
5. The React dashboard presents reports in a filterable feed and maps only reports with a hotspot match.

The dashboard is a news-monitoring aid, not an intelligence assessment or a claim-verification system.

## Features

- **Live RSS ingestion** from the BBC World feed through the backend.
- **Interactive world map** using Leaflet and Carto's dark basemap.
- **Search and filters** for headline, summary, source, category, and triage label.
- **Report details** with publication metadata and a link to the original article.
- **Transparent heuristic labels** for cyber, protest, and conflict topics, plus critical/high/medium triage.
- **Conservative location handling:** unmatched reports stay in the feed with no map marker.
- **Manual refresh** and a last-updated indicator.
- **Responsive dark interface** built with React and Tailwind CSS.

## Preview

Live application: **[osint-world-news.vercel.app](https://osint-world-news.vercel.app)**

> Map locations are approximate hotspot matches. Category and triage labels are keyword-based. Neither should be treated as verified facts.

## Tech stack

| Layer | Technology | Purpose |
|---|---|---|
| Frontend | React 19, TypeScript | UI and client state |
| Build tooling | Vite 5 | Development and production builds |
| Styling | Tailwind CSS 3 | Interface styling |
| Mapping | Leaflet, React Leaflet | Interactive map and markers |
| Map tiles | Carto dark basemap | Map rendering |
| Backend | Node.js, Express | RSS API |
| Feed parsing | rss-parser | RSS normalization |
| Development | tsx, concurrently | Run server and client together |

## Architecture

```text
BBC World RSS (HTTPS)
        |
        v
Express API — GET /api/news
        |
        +--> Parse up to 50 feed entries
        +--> Normalize title, summary, link and date
        +--> Apply keyword topic and triage labels
        +--> Match known place terms to approximate hotspots
        |
        v
JSON reports
        |
        v
React + TypeScript dashboard
        |
        +--> Search and filters
        +--> Report list and detail panel
        +--> Leaflet map markers for matched locations
```

### Repository layout

```text
Osint-world-news-/
├── docs/
│   ├── ARCHITECTURE.md
│   └── SIGNAL-ANALYSIS.md
├── server/
│   └── index.ts
├── src/
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
├── index.html
├── package.json
└── vite.config.ts
```

See [Architecture](docs/ARCHITECTURE.md) for the request lifecycle, [Signal Analysis](docs/SIGNAL-ANALYSIS.md) for the analytical framework, and [Analyst Workflow](docs/ANALYST-WORKFLOW.md) for a practical review checklist.

## Getting started

### Requirements

- Node.js 20 or later recommended
- npm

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

Open [http://localhost:5173](http://localhost:5173). Vite serves the frontend and proxies `/api` requests to the Express server on port 4000.

To run the services separately:

```bash
# Terminal 1 — API
npm run dev:server

# Terminal 2 — frontend
npm run dev:client
```

## Available scripts

| Command | Description |
|---|---|
| `npm install` | Install dependencies |
| `npm run dev` | Run frontend and backend concurrently |
| `npm run dev:client` | Start the Vite development server |
| `npm run dev:server` | Start the Express server in watch mode |
| `npm run build` | Build the frontend for production |
| `npm run preview` | Preview the production build |

## API reference

### `GET /api/news`

Fetches the configured BBC World RSS feed and returns up to 50 normalized reports.

Example response:

```json
[
  {
    "id": "feed-item-id",
    "title": "Example headline",
    "summary": "A short article summary.",
    "link": "https://www.bbc.com/news/",
    "source": "BBC News",
    "pubDate": "Publication date from RSS",
    "type": "conflict",
    "severity": "medium",
    "location": [51.5074, -0.1278]
  }
]
```

| Field | Meaning |
|---|---|
| `id` | Identifier generated for the feed item |
| `title` | RSS headline |
| `summary` | Sanitized, truncated feed summary |
| `link` | Original article URL |
| `source` | RSS feed title |
| `pubDate` | Publication date supplied by the feed |
| `type` | Heuristic topic: `cyber`, `protest`, or `conflict` |
| `severity` | Heuristic triage label: `critical`, `high`, or `medium` |
| `location` | Approximate hotspot coordinates, or `null` when unmatched |

If the upstream feed cannot be retrieved or parsed, the API returns HTTP 500 with an error response.

## Classification and location methodology

The current enrichment is deterministic keyword matching—not machine learning, entity resolution, or a dedicated geocoding service.

- **Topic:** configured terms classify reports as cyber, protest, or conflict (the fallback category).
- **Triage label:** configured terms assign critical, high, or medium. This is not a validated risk score.
- **Location:** the headline and summary are checked against a static list of hotspot keywords. The first match supplies approximate coordinates.
- **Unknown location:** when no hotspot matches, `location` is `null`. The report remains visible in the feed but is not plotted on the map.

A country or city mention does not necessarily identify where an event occurred. A future version should use contextual entity extraction and geocoding before presenting a location as more than an approximate text match.

## Limitations and responsible use

- Only one RSS source is currently ingested.
- Keyword classification can produce false positives and false negatives.
- The first matching hotspot may not be the actual event location.
- Severity labels are triage hints, not validated risk assessments.
- The feed may be delayed, updated, removed, or temporarily unavailable.
- The dashboard does not independently verify claims, establish source credibility, or provide professional threat intelligence.

Always open the original reporting, check timestamps, seek independent corroboration, and distinguish confirmed facts from allegations or analysis. See [docs/SIGNAL-ANALYSIS.md](docs/SIGNAL-ANALYSIS.md).

## Roadmap

- [ ] Add configurable RSS sources with clear source attribution.
- [ ] Deduplicate stories and cluster reports describing the same event.
- [ ] Extract entities and resolve locations with explicit confidence levels.
- [ ] Add date-range filtering and automatic refresh.
- [ ] Add source provenance and corroboration indicators.
- [ ] Add automated tests for parsing, classification, and API behavior.
- [ ] Improve API error states and deployment documentation.
- [ ] Add an event timeline and analyst notes.

## Contributing and security

Contributions and bug reports are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. For security concerns, see [SECURITY.md](SECURITY.md).

## License

No license file is currently included. Unless a license is added, reuse and redistribution are not granted by this README.

---

**An experimental project exploring open-source news monitoring, transparent triage heuristics, and geospatial visualization.**
