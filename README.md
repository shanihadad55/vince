<p align="center">
  <img src="screenshots/vince-banner.png" alt="Vince logo on a blue banner" width="1280">
</p>

<h1 align="center">Vince</h1>

<p align="center"><strong>A parking and driving assistant for Israel.</strong></p>

<p align="center">
  <a href="https://hiivince.pages.dev"><strong>Try the live app</strong></a>
  ·
  <a href="https://www.youtube.com/watch?v=U-7Ho6c6L10"><strong>Watch the launch film</strong></a>
  ·
  <a href="#screenshot-gallery"><strong>Screenshot gallery</strong></a>
  ·
  <a href="#from-fragmented-data-to-a-decision"><strong>Engineering</strong></a>
</p>

Can I park here right now? Is this bus lane open to me? How much will I pay if I stay for two hours? Vince brings those decisions into a single mobile map. It combines local rules, permit eligibility, lane schedules and parking tariffs in an installable Hebrew app with a right-to-left interface.

I built Vince end to end as a solo founder and developer. I designed the mobile experience, built the data pipelines and rules engine, and set up the tests, staging environment and release workflow. I coordinated and reviewed work from 30+ AI coding agents across the project.

| Coverage | Engineering |
| --- | --- |
| **117 cities** · **1,374 parking lots** · **1,031 bus lanes** · **770+ cameras** | **1,200+ automated tests** · Playwright visual checks · staging and production releases |

**Stack:** JavaScript · Vite · MapLibre GL · PWA · Cloudflare Pages, Workers and D1 (SQL) · Node.js · Python · LLM APIs with function calling · Playwright · GitHub Actions · Oracle Cloud Ubuntu, nginx

## What drivers see

<table align="center">
<tr>
<td align="center" valign="top"><img src="screenshots/dec-2026/parking-allowed-day.webp" alt="A green curbside parking verdict in day mode, with the hourly rate and nearby lots" width="230"><br><sub>Parking allowed now: ₪6.90 an hour, with nearby lots</sub></td>
<td align="center" valign="top"><img src="screenshots/dec-2026/parking-restricted-day.webp" alt="Red curbside parking verdict in day mode, explaining the resident-permit restriction and showing nearby lots" width="230"><br><sub>Not now: zone permit holders only, 7:00–17:00</sub></td>
<td align="center" valign="top"><img src="screenshots/dec-2026/parking-lots-map-list.webp" alt="A map of parking lots with a list showing prices for a two-hour stay and directions" width="230"><br><sub>Lots near the destination, priced for a two-hour stay</sub></td>
</tr>
</table>

- **Street parking.** Get a decision for the selected curb. The parking profile lets Vince account for permits and eligibility, and the verdict can explain the restriction or show nearby alternatives.
- **Bus lanes.** See whether a lane is open to the driver and when the restriction changes. The two screens below show the same lane at noon and at rush hour.
- **Parking lots.** Search by destination or current location, enter the planned duration and compare estimated totals on the map and list. Filters include free, paid and municipal lots.
- **On the road.** Browse parking and enforcement cameras by type, see nearby roadworks, and use optional voice alerts. The mobile UI has day and night themes.

<table align="center">
<tr>
<td align="center" valign="top"><img src="screenshots/dec-2026/bus-lane-open-day.webp" alt="Day view showing a bus lane open to the driver at noon" width="230"><br><sub>12:00: the bus lane is open to you until 14:00</sub></td>
<td align="center" valign="top"><img src="screenshots/dec-2026/bus-lane-restricted-day.webp" alt="The same lane at 5:30 p.m., showing a red restriction and when access resumes" width="230"><br><sub>17:30: the same lane is closed until 19:00</sub></td>
</tr>
</table>

## Screenshot gallery

### Map, search and parking profile

<table align="center">
<tr>
<td align="center" valign="top"><img src="screenshots/dec-2026/home-day.webp" alt="Vince home map in day mode, with a nearby curb rule and shortcuts to check parking" width="230"><br><sub>Home map: what applies around you right now</sub></td>
<td align="center" valign="top"><img src="screenshots/dec-2026/destination-search.webp" alt="Hebrew destination search with location, parking lots, roadworks and bus-lane categories" width="230"><br><sub>Destination search with lots, roadworks and bus lanes</sub></td>
<td align="center" valign="top"><img src="screenshots/dec-2026/parking-profile.webp" alt="Driver parking profile for specifying permits and eligibility" width="230"><br><sub>Parking profile: the permits that change the answer</sub></td>
</tr>
</table>

### Cameras and driving alerts (night theme)

<table align="center">
<tr>
<td align="center" valign="top"><img src="screenshots/dec-2026/camera-overview.webp" alt="Camera map highlighting clusters and filtering parking, bus-lane and speed cameras" width="230"><br><sub>Camera map: parking, bus-lane and speed cameras</sub></td>
<td align="center" valign="top"><img src="screenshots/dec-2026/camera-list.webp" alt="Nearby bus-lane cameras listed with distances and active hours" width="230"><br><sub>Nearby bus-lane cameras with distance and active hours</sub></td>
</tr>
</table>

<table align="center">
<tr>
<td align="center" valign="top"><img src="screenshots/dec-2026/speed-camera-alert.webp" alt="Purple speed camera alert showing a posted 50 km/h limit on the night map" width="230"><br><sub>Night drive: speed camera ahead, 50 km/h</sub></td>
<td align="center" valign="top"><img src="screenshots/dec-2026/parking-camera-alert.webp" alt="Teal parking enforcement camera alert ahead on a side street" width="230"><br><sub>Parking-enforcement camera ahead on a side street</sub></td>
</tr>
</table>

## From fragmented data to a decision

- **Ingest and normalize.** Node.js and Python pipelines bring together Ministry of Transport open data, municipal ArcGIS layers and parking-operator tariffs. I also integrated LLM APIs with function calling, including OCR for street-sign photos.
- **Evaluate rules in context.** The curb engine uses city, street side, date, time and permit eligibility. The tariff engine can price a stay across multiple rate windows and apply caps or permit discounts. The interface turns those rules into a status, a time or a price a driver can act on.
- **Serve it on a phone.** Vince is a vanilla JavaScript and Vite PWA with MapLibre GL and Hebrew RTL support. Cloudflare Pages hosts the app. Workers and D1 support server-side workflows such as reports and beta requests. I operate Photon address search on an Ubuntu server on Oracle Cloud, with nginx and Cloudflare Tunnel.

```mermaid
flowchart LR
  Sources["Government datasets, municipal GIS and operator tariffs"] --> Ingest["Node.js and Python data pipelines"]
  Ingest --> Rules["Normalized curb, lane and tariff rules"]
  Rules --> App["Vince mobile PWA"]
  App --> Search["Photon address search"]
  App --> Workers["Cloudflare Workers"]
  Workers --> D1["D1 database"]
```

## How I ran development and releases

**Parallel work with review.** I ran 30+ AI coding agents (Claude Code, Codex, GPT and Grok) in parallel. I gave each agent an isolated clone and branch, a task card and a defined workstream. I designed the shared task board and merge lock, reviewed changes with the help of a dedicated code-review agent, and turned recurring mistakes into written operating rules. GitHub Actions runs automated checks, and Playwright before/after captures make UI changes reviewable on staging.

**A beta feedback loop I built for my phone.** I can report an issue from the screen where I found it. The request carries the screenshot and app context into an agent’s task, and I can see when the fix actually reaches staging.

> Capture on phone → track request → implement on a branch → test and review → verify the deployed commit

<details>
<summary><strong>How the feedback loop verifies a fix</strong></summary>

1. The beta-only request form records the message and attachments with the current screen, theme, app version and viewport.
2. A dedicated Workers service assigns the request an ID and records its history. The agent-facing CLI reads that context, records progress and attaches the branch and commit.
3. The change goes through automated tests, review and the locked staging release workflow. Playwright captures give me a before/after view to inspect.
4. The phone marks the request as live on staging once the deployed version contains its commit. I can review the running change before it goes to production.

</details>

## Launch film and contact

I made the Vince launch film to show the parking, bus-lane and parking-lot search flows. I edited it in ComCut, the branded video editor I also built. [Watch the launch film](https://www.youtube.com/watch?v=U-7Ho6c6L10) · [Explore ComCut](https://github.com/shanihadad55/ComCut-brand-commercial-video-editor)

The app source is private and available on request for interviews. [LinkedIn](https://linkedin.com/in/shanihadad) · [GitHub](https://github.com/shanihadad55) · [Email](mailto:shanihadad55@gmail.com)
