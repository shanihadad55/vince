<p align="center">
  <img src="screenshots/vince-banner.png" alt="Vince logo on a blue banner" width="1280">
</p>

<h1 align="center">Vince</h1>

<p align="center"><strong>A free Israeli parking and driving assistant.</strong></p>

<p align="center">
  Can I park here? What will the lot cost? Is this bus lane allowed right now?<br>
  Vince answers before you have to hunt for the sign.
</p>

<p align="center">
  <a href="https://hiivince.pages.dev"><strong>Live demo</strong></a>
  |
  <a href="https://www.youtube.com/watch?v=U-7Ho6c6L10"><strong>Launch video</strong></a>
  |
  Hebrew RTL PWA
  |
  Day and night themes
</p>

---

## At a glance

| | |
|---|---|
| **Coverage** | 1,374 parking lots, 1,031 bus lanes and 770+ cameras across 117 cities |
| **Quality gate** | 1,200+ automated tests on every change, a staging site and Playwright visual checks |
| **How it was built** | 30+ AI coding agents working in parallel, which I coordinated, reviewed and ran in production |
| **Role** | Founder and developer, October 2026 to present |

## The problem

Driving in Israel means a patchwork of curb rules, resident-permit zones, bus lanes, enforcement cameras, and parking-lot tariffs that change by the hour, the day, and the city. The official information is scattered across street signs, PDFs, municipal maps, and operator apps.

Vince brings that into one installable, Hebrew, right-to-left progressive web app. A driver can check the street they are on — or search around a destination — and get a clear, timely answer.

## Features

<p>
  <img src="screenshots/parking-search-day.png" alt="Parking search around Dizengoff Center, day mode, with duration and filters" width="260">
  <img src="screenshots/settings-day.png" alt="Settings in day mode, including vehicle type and display theme" width="260">
  <img src="screenshots/settings-night.png" alt="Settings in night mode" width="260">
</p>

- **Parking search with lot prices** — search around a place, choose how long you will stay, and filter free, paid, or municipal lots.
- **Bus-lane and camera alerts** — see nearby bus lanes and parking, bus-lane, and speed cameras, including while driving, with optional voice alerts.
- **Roadworks** — check works around you or at a destination, by time of day.
- **Residents-zone and curb rules** — a rules engine for when on-street parking is restricted to permit holders, and when it is not.
- **Day and night themes** — a Hebrew RTL interface that works as a mobile-friendly PWA.

<p>
  <img src="screenshots/bus-lanes-day.png" alt="Bus lanes near the driver, with hours when the lane is restricted" width="260">
  <img src="screenshots/cameras-night.png" alt="Nearby camera types in night mode: parking, bus-lane, and speed" width="260">
  <img src="screenshots/roadworks-night.png" alt="Roadworks around the driver in night mode, with hours and dates" width="260">
</p>

## Architecture and tech stack

The client is a vanilla JavaScript PWA (ES modules, Vite) with a MapLibre GL map and official RTL text support. It is hosted on Cloudflare Pages. HTTP APIs run on Cloudflare Workers with a D1 (SQL) database, for features such as user reports and change requests. An Oracle Cloud Ubuntu server runs nginx and Photon address search, and connects to Cloudflare through Cloudflare Tunnel; I manage it over SSH.

The product calls LLMs through their APIs with function calling, including OCR of street-sign photos.

```mermaid
flowchart LR
  subgraph App["Vince PWA"]
    UI["Map and screens"]
    Search["Place search"]
    Lots["Parking lots"]
    Lanes["Bus lanes"]
    Cams["Cameras"]
    Works["Roadworks"]
    Rules["Curb and residents-zone rules"]
  end

  subgraph Data["Data sources"]
    MOT["Ministry of Transport open data"]
    GIS["Municipal GIS layers"]
    Tariffs["Parking-operator tariffs"]
  end

  MOT --> Lanes
  MOT --> Cams
  GIS --> Rules
  Tariffs --> Lots
  Tariffs --> Rules
  UI --> Search
  UI --> Lots
  UI --> Lanes
  UI --> Cams
  UI --> Works
  UI --> Rules
```

**Stack:** JavaScript, Vite, MapLibre GL, PWA, Cloudflare Pages, Workers and D1 (SQL), Oracle Cloud Ubuntu, nginx, Photon, Cloudflare Tunnel, Node.js and Python, LLM APIs with function calling, GitHub Actions, Node.js test runner, Playwright visual tests.

## Data engineering

Vince is as much a data and rules project as it is a map UI:

- Node.js and Python ETL pipelines merge data.gov.il open data, municipal ArcGIS layers and parking-operator sites.
- AI-based OCR extracts data from street-sign photos.
- A rules engine turns those sources into a timely answer — by city, street, side, hour, and day of week.
- **1,200+ automated tests** cover answers, tariffs, and visual snapshots of key screens.
- Result: 1,374 parking lots, 1,031 bus lanes and 770+ cameras across 117 cities.

## How I built it: a team of 30+ AI agents

I built Vince by orchestrating more than 30 AI coding agents (Claude Code, Codex, GPT and Grok) working in parallel, and I treat them like a team I lead.

- **One branch per agent.** Each agent works in its own clone and branch, with a task card per job and a separate lane per area: data server, search, design and legal texts.
- **Shared coordination.** A task board, a work log, a question file and a shared merge lock I designed, so agents never overwrite each other's work.
- **Review and rules.** I review their output and catch their mistakes, such as a false "no data exists" claim. Each one becomes a written rule in the agents' operating guide.
- **Quality gate.** Nothing merges without passing 1,200+ tests. Every UI change gets Playwright before/after screenshots on a separate staging site before it goes to production.

### Beta change-request loop (in use since November 2026)

**The problem.** I run Vince as a solo developer coordinating a team of AI coding agents. Most of my product feedback happens on my phone, while I'm driving around or using the app. I needed a way to turn "this looks wrong" into a tracked task an agent can act on, without writing tickets on a laptop and without losing context.

**What I built:** a closed loop from my iPhone to my AI agents and back.

1. **In-app request button.** The beta build (staging site and local builds only, never the store app) shows a small floating button. Tapping it opens a request form where I describe the change and attach photos or screenshots. The request is sent with its context, captured automatically: which screen I was on, day or night theme, app version and screen size.
2. **Dedicated request server.** Requests go to a separate serverless backend on Cloudflare Workers, apart from the app's user reports. Access requires a personal key that is delivered once by link, stored on the phone, and kept on the server only as a hash. Every request gets a number, and every status change is recorded in a per-request history.
3. **Agent-facing CLI.** Agents work through a small command-line tool: list the open requests, show one request (text, screen, context and history, with the photos downloaded into the project), and move it between statuses: new, working, ready, published and closed. Each status change carries the agent's name, the commit SHA and the branch.
4. **Honest status on the phone.** The request list on my phone is color-coded: orange while the change is not yet on the staging site, blue only when it is really live there, and green once it is published to production (moved to a history tab). Blue is not taken from the agent's word: the app checks the staging site's deployed version file and turns a request blue only when the running build actually contains that request's commit.
5. **Part of the full pipeline.** A request flows into the same process as all agent work. The agent works in its own copy, the change passes the full automated test suite (1,200+ tests) and a code-review agent, and it merges through a locked ship script to the staging site. The updated screens are pushed into the Figma file, and the status returns to my phone automatically.

**Why it matters.** It closes the gap between noticing a problem in real use and getting it fixed. It gives me a reliable view of what is actually deployed, rather than what an agent claims, and keeps a full audit trail for every request. It turned my phone into the control panel for a multi-agent development team.

## Live demo and launch video

- Try the app: **[https://hiivince.pages.dev](https://hiivince.pages.dev)**
- Watch the launch video: **[YouTube](https://www.youtube.com/watch?v=U-7Ho6c6L10)**. I edited it in [ComCut](https://github.com/shanihadad55/ComCut-brand-commercial-video-editor), the brand video editor I built.

## Source code

Source code is private; available on request for interview.

## Contact

- GitHub: [shanihadad55](https://github.com/shanihadad55)
- LinkedIn: [linkedin.com/in/shanihadad](https://linkedin.com/in/shanihadad)
- Email: shanihadad55@gmail.com
