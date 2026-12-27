<p align="center"><img src="assets/banner.svg" alt="HELM — Maritime Crisis Operations" width="100%"></p>

# HELM — Maritime Crisis Operations

**A real-time fleet command simulator for a Strait of Hormuz crisis scenario — 15 vessels, Command and Captain views, live over Socket.IO.**

![TypeScript](https://img.shields.io/badge/TypeScript-informational?style=flat-square) ![React](https://img.shields.io/badge/React-informational?style=flat-square) ![Vite](https://img.shields.io/badge/Vite-informational?style=flat-square) ![Node.js](https://img.shields.io/badge/Node.js-informational?style=flat-square) ![Express](https://img.shields.io/badge/Express-informational?style=flat-square) ![Socket.IO](https://img.shields.io/badge/Socket.IO-informational?style=flat-square) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-informational?style=flat-square) ![PostGIS](https://img.shields.io/badge/PostGIS-informational?style=flat-square) ![Leaflet](https://img.shields.io/badge/Leaflet-informational?style=flat-square) ![Docker](https://img.shields.io/badge/Docker-informational?style=flat-square)

## Overview

HELM loads a supplied 15-vessel fleet and simulates it authoritatively on the server, streaming vessel state to every connected client. A **Command** view sees the whole fleet and can draw restricted zones; **Captain** sessions are scoped to a single ship, its alerts and its history. It was built for the Code Rush Strait of Hormuz scenario, including the supplied navigable-water polygon, ten ports, and all 15 named vessels.

## Features

- **Authoritative simulation** ticking at 1 Hz by default, broadcast over Socket.IO, with browser-side interpolation between updates.
- **Role-scoped views** — Command sees everything; Captains receive only their assigned ship and can respond only for that ship. Optional per-ship and Command access codes are enforced server-side.
- **Restricted zones** — draw, edit and delete geofences; alerts fire each tick, including zones drawn around a ship already inside.
- **Proximity warnings** below 2 km, resolving above 2.25 km.
- **Weather & fuel modelling** — adverse wind applies a 30% fuel penalty; Open-Meteo forecasts are batched per fleet/destination with a deterministic offline fallback.
- **Routing** checked against the navigable-water polygon and active restricted zones, terminating at the nearest navigable approach point to a port.
- **AI distress handling** — Captain distress text is sent to OpenAI when `AI_API_KEY` is configured and validated against a structured schema, with a deterministic fallback otherwise; alerts show whether AI or fallback produced the result.
- **Map UI** — Leaflet map with ship list, selection focus, hover telemetry and live coordinates.

## Demo preview

![Demo preview](assets/demo.svg)

*Animated preview illustrating the project's visuals (not a screen capture). Replace with a real capture when available.*

## Tech stack

- TypeScript
- React
- Vite
- Node.js
- Express
- Socket.IO
- PostgreSQL
- PostGIS
- Leaflet
- Docker

## Build & run

With Docker (frontend, backend and PostgreSQL/PostGIS together):

```bash
cp .env.example .env   # optional: override defaults
docker compose up --build
# open http://localhost:5173
```

Locally, the backend needs PostgreSQL with PostGIS and a database named `helm`; then run `npm run dev` in `backend/` (with `DATABASE_URL` set) and in `frontend/`. See the assumptions section in the original notes for fleet-data conventions (coordinates, knots vs km/h, fuel tonnage).

## Project structure

```text
frontend/   React + Vite + Leaflet client
backend/    Express + Socket.IO simulation server (TypeScript)
server/     supplied fleet data (fleet.json)
docker-compose.yml   full-stack local run
```

## Status

Working simulator built for the Code Rush scenario. The supplied water polygon is a simplified operational boundary, not a detailed coastline chart, so routing cannot guarantee clearance from every real-world shoreline feature.

---

Built by [Usman Javed](https://github.com/UsmanJ-Graphics) · Graphics programmer & systems developer
