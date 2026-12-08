# CivicSaathi (సివిక్ సాథీ)

> **Multilingual Civic Complaint Assistant — Hyderabad.** Describe a civic problem in your own words, in your own language. CivicSaathi's on-device AI engine turns it into a routed, trackable, official complaint.

![HTML5](https://img.shields.io/badge/HTML5-single__file-E34F26?logo=html5&logoColor=white)
![No build step](https://img.shields.io/badge/dependencies-zero-2ea44f)
![Languages](https://img.shields.io/badge/languages-6_+_Tenglish-f97316)
![Map](https://img.shields.io/badge/map-OpenStreetMap-6b7280?logo=openstreetmap&logoColor=white)
![Voice](https://img.shields.io/badge/input-voice_+_GPS-8b5cf6)
![Size](https://img.shields.io/badge/app-210__KB-00599c)

## What it is

CivicSaathi — "civic companion" in Telugu — helps Hyderabad residents report everyday civic problems (potholes, garbage, water leaks, broken streetlights, drainage, stray animals, traffic hazards, encroachment, fallen trees) without forms, portals or language barriers.

A resident simply describes the problem in their own words, by typing or speaking. As they type, the **CivicEngine** analyses the text in real time: it identifies the issue category, understands Telugu in native or Roman script ("Tenglish"), recognises the locality, scores urgency, and routes the complaint to the responsible department with the correct SLA. One tap turns the description into an official-format letter in Telugu or English and a trackable complaint ID.

The built-in dashboard maps every complaint on an interactive OpenStreetMap view, with six live stat cards, status timelines, SLA countdowns and a live mode that streams new complaints in real time — seeded with 47 illustrative complaints across real Hyderabad localities.

## Screenshots

| Choose your language | AI analysis while you type |
|:---:|:---:|
| ![Language selection, Telugu first](screenshots/01-home-te.png) | ![AI engine analysing a Telugu complaint](screenshots/02-ai-analysis.png) |

| Confirm the location | Official letter, one tap |
|:---:|:---:|
| ![Location confirmation with locality chips](screenshots/03-location.png) | ![Official-format letter preview](screenshots/04-letter.png) |

| Trackable complaint ID | Live dashboard |
|:---:|:---:|
| ![Submission confirmation with ID](screenshots/05-submitted.png) | ![Map dashboard with stat cards](screenshots/06-dashboard.png) |

| Track your complaint | |
|:---:|:---:|
| ![Tracking view with status timeline](screenshots/07-track.png) | |

## How it works

```mermaid
flowchart LR
    A[Resident describes the problem<br/>typing · voice · 6 languages] --> B[CivicEngine.analyze]
    B --> C[Category · locality<br/>priority · department]
    C --> D[Official letter<br/>Telugu or English]
    D --> E[Trackable ID<br/>HYD-2026-XXXX]
    E --> F[Dashboard map<br/>live tracking · SLA]
```

- **Describe** — type or dictate the complaint in Telugu, Hindi, English, Gujarati, Tamil or Odia. Romanised Telugu ("Tenglish") is understood too.
- **AI triage** — while you type, the engine classifies the issue into one of ten categories, extracts the locality (72 Hyderabad localities, 5 zones), scores priority, and picks the department.
- **Official letter** — a formatted letter is drafted in Telugu or English, with copy, download, print and read-aloud buttons.
- **Track** — every complaint gets an ID (`HYD-2026-XXXX`) with a status timeline and SLA countdown; the dashboard shows everything on a map and streams new complaints live.

## Categories & routing

| Category | Routed to | SLA |
|---|---|---|
| 🛣️ Pothole / road damage | GHMC — Roads & Maintenance | 7 days |
| 🗑️ Garbage | GHMC — Sanitation | 3 days |
| 💧 Water leak | HMWSSB — Metro Water Board | 2 days |
| 💡 Streetlight | GHMC — Electrical | 5 days |
| 🚽 Drainage | GHMC — Drainage / HMWSSB | 4 days |
| 🐕 Stray animals | GHMC — Veterinary | 10 days |
| 🚦 Traffic hazard | Hyderabad Traffic Police | 7 days |
| 🚧 Encroachment | GHMC — Town Planning | 15 days |
| 🌳 Tree / fallen tree | GHMC — Urban Biodiversity | 3 days |
| 📌 Other | GHMC — General | 10 days |

## Quick start

**Run it locally** — open `CivicSaathi.html` in Chrome or Edge (double-click). For voice input and GPS, serve it on localhost:

```bash
# in the folder containing the file
python3 -m http.server 8000      # then open http://localhost:8000
```

**Host it** — rename `CivicSaathi.html` to `index.html` and drop it on any static host:

- **Netlify Drop** — drag the folder onto <https://app.netlify.com/drop> → live URL in ~30 s
- **GitHub Pages** — upload `index.html` to a repo → Settings → Pages → deploy from `main`
- **Vercel** — `npx vercel --prod` in the folder
- **Any web server** — no Node, PHP or database needed; see `CivicSaathi_Hosting_Guide.pdf` for all seven paths

## Tech notes

- **Single file, zero dependencies** — the entire app (design, six-language UI, AI engine, dashboard, data layer) is one 210 KB HTML file. No build step, no server, no database.
- **CivicEngine** — an on-device rule-based engine (`analyze`, `priorityScore`, `draftLetter`, `distKm`): multilingual keyword dictionaries per category and locality, priority scoring, and letter drafting. Nothing is sent to any server.
- **Maps** — Leaflet + OpenStreetMap tiles, with an automatic schematic fallback when offline.
- **Voice** — Web Speech API (Chrome/Edge) for dictation; letters can be read aloud.
- **CivicDB adapter** — the data layer mirrors a Supabase client interface over `localStorage`, so the prototype graduates cleanly to a production backend without touching the UI.
- **Demo data** — 47 seeded complaints across real Hyderabad localities; Export (JSON) and Reset-demo buttons in the footer.

## Roadmap

This is a working prototype of the citizen-facing flow. The production path (detailed in `CivicSaathi_Product_Outline.pdf`, sections 5–7):

1. **Swap CivicDB → Supabase** — shared database, authentication, real complaints across devices
2. **Real GHMC integration** — official complaint IDs and department hand-off
3. **React rebuild** — componentise the wizard and dashboard around the same engine
4. **Pilot** — ward-level pilot with resident associations

## Repository layout

```text
├── CivicSaathi.html                  # the entire app (open or host this)
├── CivicSaathi_Product_Outline.pdf  # product outline: features, engine, roadmap
├── CivicSaathi_Hosting_Guide.pdf    # step-by-step hosting for seven paths
└── screenshots/                      # images used in this README
```

## License

_Replace this section with your chosen license (e.g. MIT) before publishing._
