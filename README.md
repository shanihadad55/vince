<p align="center">
  <img src="assets/logo.png" alt="Vince logo" width="132">
</p>

<p align="center"><strong>Vince tells Israeli drivers, in one glance, whether the bus lane in front of them is legal right now, which cameras are watching, and what the nearest parking lot will really cost.</strong></p>

<p align="center">
  <img src="assets/screens/home-day.png" alt="Home screen: the bus lane next to the driver is forbidden right now, with its weekly hours and a camera 120 m ahead" width="250">
  &nbsp;
  <img src="assets/screens/plus-lane.png" alt="Drive mode on Highway 1: a 2+ occupancy lane, open to cars with a passenger until 09:00" width="250">
  &nbsp;
  <img src="assets/screens/lots.png" alt="Parking search: lots sorted by distance with the real price for a two-hour stay" width="250">
</p>

<p align="center">
  <a href="https://hiivince.pages.dev"><img src="https://img.shields.io/badge/live-hiivince.pages.dev-1E5BFF?style=for-the-badge" alt="Live app"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/tests-1%2C296-2EA44F" alt="1,296 automated tests">
  <img src="https://img.shields.io/badge/commits-690-555" alt="690 commits">
  <img src="https://img.shields.io/badge/JavaScript-ES%20modules-F7DF1E?logo=javascript&logoColor=000" alt="JavaScript">
  <img src="https://img.shields.io/badge/MapLibre%20GL-map-396CB2" alt="MapLibre GL">
  <img src="https://img.shields.io/badge/Cloudflare-Pages%20%26%20Workers-F38020?logo=cloudflare&logoColor=fff" alt="Cloudflare Pages and Workers">
  <img src="https://img.shields.io/badge/Capacitor-Android%20%26%20iOS-119EFF?logo=capacitor&logoColor=fff" alt="Capacitor">
  <img src="https://img.shields.io/badge/Playwright-visual%20gallery-2EAD33?logo=playwright&logoColor=fff" alt="Playwright">
  <img src="https://img.shields.io/badge/UI-Hebrew%20RTL-8E3FD1" alt="Hebrew RTL">
</p>

<p align="center"><a href="https://hiivince.pages.dev"><b>Open the live app →</b></a> &nbsp;·&nbsp; Hebrew, mobile first, day and night themes</p>

---

## Drive mode

<p align="center">
  <img src="assets/drive-mode.gif" alt="Drive mode along the Namir Road bus lane in Tel Aviv: a red banner says the lane is forbidden now and allowed from 22:00, while bus-lane cameras slide past on the map" width="300">
</p>

<p align="center"><sub>Recorded from the real build with a simulated GPS track along the Namir Road bus lane in Tel Aviv, Thursday 15:10. The banner only ever talks about the road you are on.</sub></p>

## The problem, and what Vince does about it

| A driver in Israel has to know... | ...and today the answer is | Vince |
|---|---|---|
| Is this bus lane open to me **right now**? | A sign with weekday, Friday and Saturday hours, vehicle exceptions, and a different rule on the next block | A red, green or yellow answer for the lane you are on, for your vehicle, at this minute |
| Can I use the 2+ / 3+ "Lane Plus" on the highway? | Hours buried in a government Q&A page | The lane turns orange in drive mode and says until when it is open |
| Is there a camera ahead, and what does it enforce? | Scattered across municipal GIS layers and news items | Bus-lane, parking-enforcement and speed cameras, each labelled with what it catches |
| What will this lot cost for **my** stay? | A price board at the gate: first hour, each extra hour, day rate, night rate, resident discount | The actual total for the hours you chose, sorted by distance, with a one-tap Waze route |
| I got a ticket I think is wrong. Now what? | Find the right city form, rewrite the facts, attach photos | A guided appeal package prepared on the phone, for 21 local authorities |

**What ships in the first release:** bus lanes (including the highway "Lane Plus" HOV lanes), cameras (bus-lane, parking and speed, with the violation type), parking lots by real price, and ticket appeals.

### Coverage, counted from the repository on 10 Dec 2026

| | |
|---|---|
| Bus-lane segments | **1,033** in 56 localities, of which 125 intercity and 12 highway "Lane Plus" segments (2+ / 3+ occupancy) |
| Cameras | **552**: 333 bus-lane, 52 parking-enforcement (Tel Aviv-Yafo), 167 speed (158 fixed, 4 average-speed, 5 decoy) |
| Parking lots | **1,374** in 86 localities, every one with a machine-readable tariff |
| Ticket-appeal authorities | **21** (bus-lane appeals: Tel Aviv-Yafo) |
| Automated tests | **1,296** (1,294 passing, 2 marked to-do, 0 failing) plus a 38-screen visual gallery |
| Commits on `main` | **690**, since 22 Oct 2026 |

## Built solo with a team of AI agents

I am one person. Vince was built by me directing a team of AI coding agents from three model families (Claude, GPT/Codex and Grok), each with a name, a lane of work, and its own copy of the code. I designed the process they work in. It runs on a few plain files and scripts, and it is the reason the agents could work in parallel for weeks without breaking `main`.

```mermaid
flowchart TB
  subgraph PLAN["Plan"]
    direction LR
    S(["Shani<br/>product owner"]) -->|task + card| B["Task board<br/>187 numbered tasks"]
    PH(["iPhone<br/>beta change request"]) -->|request number| B
    B -->|agent claims a row| C["Own copy<br/>npm run new-copy<br/>branch name/work"]
  end
  subgraph BUILD["Build and review"]
    direction LR
    T["Code + tests<br/>in the copy"] --> R{"bodek-kod<br/>reviewer agent"}
    R -->|findings| T
  end
  subgraph GATE["npm run ship: one at a time"]
    direction LR
    L["Lock on the<br/>shared repo"] --> FT["Full test suite<br/>1,296 tests"]
    FT -->|all green| M["main"]
    FT -->|any failure| X["Nothing merges"]
  end
  subgraph REL["Release"]
    direction LR
    ST["Staging site<br/>auto-deploy"] --> F["Figma frame updated<br/>by the agent that<br/>changed the screen"]
    F --> OK{"Shani approves"}
    OK -->|go live| LV["Live site<br/>npm run release"]
    OK -.->|change request| CR["New row<br/>on the board"]
  end
  PLAN --> BUILD
  BUILD -->|review clean| GATE
  GATE -->|merged| REL
```

**The rules that make it work**

- **One board, one row per task.** An agent writes its name on the row before it starts and a ✅ with the commit when it ends, plus one line in a shared log. Decisions I make in conversation go into a decisions file that overrides everything else.
- **Nobody edits `main`.** Every agent works in its own clone on its own branch. The only way in is `npm run ship`, which merges only if every test passes.
- **A reviewer agent before every ship.** `bodek-kod` ("code checker") reads the diff and looks for edge cases (midnight, Shabbat, missing location), missing tests, secrets, and the specific mistakes we have already made once.
- **Screens are locked.** A change to what the driver sees needs my approval, a visual-gallery state that covers it, and an updated Figma frame. Without Figma the task is not done.
- **Data has its own rulebook.** The stricter source wins, nothing is inferred from a neighbouring dataset, and anything that did not make it into the app gets a line explaining why.

### Three incidents, and the fix at the root

| What broke | Root cause | The fix that keeps it from happening again |
|---|---|---|
| A ship was interrupted halfway through a merge and left the shared `main` checkout dirty, and nothing stopped another agent's ship or release from starting on top of it. | `ship` assumed it was the only process touching the shared repository. | `ship` and `release` take a lock in the shared `.git` directory, tagged with an owner token so no process can remove someone else's lock. A recovery tool snapshots an interrupted checkout to a recovery branch first, and refuses to run if `HEAD` or the index changed after the snapshot. |
| Tests that passed in CI and in the agents' Linux sandboxes failed on my Windows machine. | The project folder has a Hebrew name. Paths built with `new URL(...).pathname` stay percent-encoded, so the files "did not exist". | Every file path is built with `fileURLToPath`. The rule is in the instructions every agent reads, and the reviewer agent flags any `.pathname` on every change. |
| An approved parking-search screen sat in a `git stash` for more than two weeks and was nearly lost. | Work could be "set aside" without anyone being able to see it. | Nothing stays on the side: every change is a commit. An agent may only finish when `git status` is clean and `git log main..HEAD` is empty; otherwise the branch name goes on the board. |

## From my phone to my AI agents, and back

I write a change request on my iPhone, with a photo and the screen I was on; an agent picks it up and does it, and the request turns blue on my phone once the change is really on the staging site.

```mermaid
sequenceDiagram
  participant P as iPhone (beta)
  participant S as Requests server
  participant A as AI agent
  participant G as Tests + ship
  participant T as Staging site
  participant F as Figma
  P->>S: Request text, up to 4 photos, screen context
  S-->>P: Request number, orange
  Note over P,A: I tell any agent "handle request N"
  A->>S: Read the request and its photos, set "working"
  A->>G: Code + tests, reviewer agent, npm run ship
  G->>T: main deploys to staging
  A->>F: Update the frame of the changed screen
  A->>S: Set "ready" with the commit and branch
  P->>T: Read the version the site is running
  Note over P,T: Blue only if that version contains the request's commit
  T-->>P: Request turns blue, with "open in staging" and "before and after"
  Note over P,S: After go-live the request is marked published, turns green and moves to History
```

**How it works, from the code**

- **The button.** A small ✎ button exists only on the staging site and local builds, never in the store app. It captures what I was looking at: the screen's heading, day or night theme, the running version, viewport size and URL. Photos are scaled down on the phone before upload.
- **The server.** A separate Cloudflare Worker with a D1 database, apart from the app's own user reports. It accepts calls only from the staging site and local builds, and only with my personal key, which it stores as a hash. Every change to a request (status, edit, photo, trash, restore) is written to a history table.
- **The agents' side.** One command-line script: `list` shows the open requests, `show N` prints the text and context and saves the photos into the repo, and `set N working | ready | published` moves the status. `ready` must name the commit and the branch.
- **Colours come from what really happened, not from what an agent says.** `new`, `working` and `ready` all stay **orange**. The phone turns a request **blue** only after it fetches the staging site's `version.json` and finds the request's commit in the version that is actually running. **Green** means published on the live site, and it moves to History.

<p align="center">
  <img src="assets/screens/requests-button.png" alt="The ✎ change-request button on the left edge of the staging build" width="190">
  <img src="assets/screens/requests-form.png" alt="New request form: the screen context line, a sample request text and an attached marked screenshot" width="190">
  <img src="assets/screens/requests-list.png" alt="My requests: one orange request in progress and one blue request that is on the staging site" width="190">
  <img src="assets/screens/requests-history.png" alt="History: a green request that was published on the live site" width="190">
</p>

<sub>Taken from a local build at iPhone size (390×844). The requests server was replaced in Playwright with sample requests, so no real requests, keys or addresses appear.</sub>

## Architecture

```mermaid
flowchart TB
  subgraph SRC["Sources"]
    GOV["Government open data<br/>bus lanes, speed cameras"]
    GIS["Municipal ArcGIS layers<br/>cameras, curbs, zones"]
    OPS["Parking operators'<br/>tariff pages"]
    REQ["Formal data requests<br/>to municipalities"]
    FIELD["Street-sign photos<br/>and field checks"]
    OSM["OpenStreetMap<br/>roads, POI"]
  end

  subgraph PIPE["Data pipeline (Node.js + Python)"]
    COL["collect + normalise"] --> TAR["tariff converter<br/>price board → rules"]
    COL --> GEO["geometry<br/>lanes, directions, cameras"]
    TAR --> CHK["data tests<br/>pinned facts, conflicts kept"]
    GEO --> CHK
  end

  subgraph EDGE["Cloudflare"]
    API["Data API Worker<br/>region tiles, per-device limits"]
    LIVE["Live occupancy Worker"]
    ACC["Reports and accounts Worker + D1"]
    PAGES["Pages<br/>staging and live"]
  end

  subgraph APP["Client: Vite, vanilla JS, MapLibre GL"]
    LANE["Bus-lane verdict engine"]
    PRICE["Lot price calculator"]
    DRIVE["Drive mode<br/>road matching + voice"]
    APPEAL["Appeals<br/>on-device OCR, encrypted vault"]
  end

  SRC --> PIPE
  CHK --> API
  API --> APP
  LIVE --> PRICE
  PAGES --> APP
  APP --> NATIVE["Capacitor<br/>Android and iOS,<br/>background location"]
  APP --> ACC
  CI["GitHub Actions<br/>sharded tests, visual checks,<br/>gated live deploy"] --> PAGES
```

**Stack:** JavaScript (ES modules), Vite, MapLibre GL with RTL text, Node.js test runner, Playwright, Python, Cloudflare Pages, Workers and D1, Capacitor, GitHub Actions.

## Four hard problems

### 1. "Is this lane legal right now?" is a time-zone, calendar and vehicle problem

A bus lane has weekday hours, often different Friday hours, and Saturday hours that the source may or may not publish. Shabbat does not end at midnight, so when a source gives no Saturday hours the lane stays open until the end of Shabbat (computed for that date) and only then returns to its weekday hours. A window like 07:00 to 07:00 belongs to the day it started on, midnight is always printed as 00:00, and taxis, motorcycles, electric vehicles and 2+ / 3+ occupancy each change the answer. When the data cannot decide (for example, which side of the street), Vince says yellow, "check the sign", instead of guessing.

A short excerpt, simplified from the engine:

```js
// Saturday/holiday windows. No explicit Shabbat hours in the source:
// the lane is open until the end of Shabbat, then weekday hours resume (not at midnight).
function satWindows(lane, date) {
  if (hasExplicitSatHours(lane)) return lane.sat;
  const end = motzaeiShabbatMin(date);
  return lane.wk.map(([from, to]) => [Math.max(from, end), to]).filter(([from, to]) => to > from);
}
```

### 2. Turning 1,374 price boards into one number

Every lot's price board was converted into structured tariff rules: time blocks per day, first hour versus each extra hour, one-time entry prices with their own validity, resident discounts by zone, free windows, and disabled-permit rules. The calculator then answers a single question: what will *this* stay cost, starting at *this* time. Daylight-saving nights are tested explicitly (a night from 00:00 to 04:00 on the wall clock can be five real hours).

### 3. Drive mode that only talks about your road

A phone GPS fix next to a highway is also next to its service road, a parallel bus lane, and a camera that watches the other direction. Drive mode matches the driver to the road they are actually on, projects onto the nearest lane segment to tell a lane on the road from one beside it, and accepts a camera only inside a narrow strip along the road and within a heading tolerance. Vince never knows your next turn, so it never announces a lane or camera on another street; after a turn, the new road's lanes take over. The native build keeps this running in the background with voice alerts.

### 4. Protecting a dataset that took weeks to collect, and the user's own documents

Much of the data does not exist in any API: it came from municipal GIS layers, formal data requests, operator websites and photographed street signs. The launch build leaves the full data files out: the app asks a Worker for small region tiles, with rate limits per device and per (hashed, never stored) IP, and areas a driver has visited keep working offline. On the other side, ticket appeals never leave the phone: OCR runs on the device with locally bundled models, cases are kept in an encrypted IndexedDB vault whose password is never stored, and Vince prepares the package but never submits on the user's behalf.

## Gallery

<p align="center">
  <img src="assets/screens/home-night.png" alt="Night theme: the same bus-lane answer in the dark map" width="200">
  <img src="assets/screens/cameras.png" alt="Camera view: nearby bus-lane, parking and speed cameras" width="200">
  <img src="assets/screens/tariffs.png" alt="Full tariff table for a parking lot, by day and hour" width="200">
  <img src="assets/screens/appeal.png" alt="Ticket appeal: the guided start screen" width="200">
</p>
<p align="center">
  <img src="assets/screens/lanes.png" alt="Bus lanes near the driver, nearest first, each with its verdict and weekly hours" width="200">
  <img src="assets/splash.png" alt="Vince splash screen with the logo on blue" width="200">
</p>

<sub>All screens are taken from the current build by the same Playwright harness that guards every merge, with a fixed clock and a fixed location. The interface is in Hebrew and reads right to left.</sub>

## Roadmap

- [x] Bus lanes, including highway "Lane Plus" occupancy lanes
- [x] Bus-lane, parking-enforcement and speed cameras, with the violation type
- [x] Parking lots by real price for the planned stay
- [x] Ticket appeals: guided package for 21 local authorities
- [ ] **"Can I park here?"** on-street parking answers (blue-white curbs, resident zones, time limits). *In development.*
- [ ] Android and iOS apps through Capacitor, in the stores
- [ ] Camera "halos" drawn along the exact stretch each camera covers
- [ ] More cities and more appeal authorities

## About me

<img src="assets/logo.png" alt="" width="64" align="right">

I'm **Shani Hadad**, a third-year Computer Science student at Ben-Gurion University, based in Beer Sheva. My coursework is systems-heavy (C++, concurrency, memory management, numerical optimization). Vince is what happens when I own a problem end to end: product, data, design, code, tests and shipping, with a team of AI agents doing the typing and me doing the deciding.

- GitHub: [shanihadad55](https://github.com/shanihadad55)
- Email: shanihadad55@gmail.com
- Live app: [hiivince.pages.dev](https://hiivince.pages.dev)

<sub>The source code is private. This repository is a public showcase; I'm happy to walk through the code in an interview.</sub>
