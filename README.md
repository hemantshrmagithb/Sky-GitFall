<div align="center">

<h1>Sky Git Fall</h1>

**Skydive through a year of GitHub contributions and land on today.**

![Version](https://img.shields.io/badge/version-0.0.1-135a3e?style=flat-square)
![TypeScript](https://img.shields.io/badge/TypeScript-7.1.2-3178c6?style=flat-square)
![Three.js](https://img.shields.io/badge/Three.js-0.188.0-0b2f3a?style=flat-square)
![Vite](https://img.shields.io/badge/Vite-8.4.5-646cff?style=flat-square)
![License](https://img.shields.io/badge/license-unspecified-596870?style=flat-square)

[Live Demo](#live-demo) · [Features](#key-features) · [Quick Start](#quick-start) · [Architecture](#architecture--tech-stack)

![Preview](./assets/preview.png)

</div>

## Overview

Sky Git Fall turns a public GitHub contribution calendar into a 3D obstacle course. Enter your username or a friend's and watch each active day become a green block. The busier the day, the bigger the obstacle.

## Key Features

- **Fly your own calendar.** Enter a GitHub username or profile URL, or try a generated year without an account.
- **Read the sky.** Follow your route on the contribution graph and watch for moving blocks during the busiest week.
- **Pick up spare chutes.** Catch another skydiver to absorb one collision.
- **Share a finish.** Save a PNG of your run or use the share sheet on supported touch devices.
- **Race a ghost.** With online features configured, post a verified run to the daily board and share a replay link that lasts 30 days.

## Architecture & Tech Stack

| Layer | Technology | Purpose |
| --- | --- | --- |
| Browser | TypeScript, Three.js, WebGL 2 | Render the plane, freefall and landing |
| Course | Web Worker, `src/fair.ts` | Tune block sizes and place other divers during the intro |
| Simulation | `src/fall.ts`, `src/replay.ts` | Record steering and replay it at 60 steps per second |
| API | Vite middleware, Vercel Functions | Serve the calendar, authentication and run endpoints |
| Online play | GitHub OAuth, Upstash Redis REST | Identify players and store rankings and replays |

```mermaid
flowchart LR
    G[GitHub calendar] --> A[Calendar API]
    A --> Y[Contribution year]
    D[Demo generator] --> Y
    Y --> W[Course worker]
    W --> B[Browser game]
    B -->|Signed calendar and inputs| R[Server replay]
    R -->|Verified run| S[(Redis)]
    S -->|Board or ghost via API| B
```

The server rebuilds the course and replays the player's inputs before ranking a run. A landing beats a crash. Among crashes, the later week wins, with close calls breaking ties.

## Quick Start

**Prerequisites** · Git, a WebGL 2 browser and Node.js `^20.19.0 || >=22.12.0` for Vite. This checkout was tested with Node.js `25.9.0` and Bun `1.5.0`.

```sh
git clone https://github.com/hemantshrmagithb/Sky-GitFall.git
cd Sky-GitFall
bun install --frozen-lockfile
bun run dev
```

### Live Demo

Open the local URL printed by Vite and choose **Try a made-up year**. To fly a real calendar, enter a GitHub username and select **Jump**.

| Action | Controls |
| --- | --- |
| Steer | Arrow keys, WASD or drag |
| Pause / resume | P or Esc |
| Restart during a fall or after a run | R |
| Toggle sound | M |

> [!TIP]
> Append `?year=holiday` to the local URL and choose **Try a made-up year**. Other demo courses are `steady`, `quiet` and `nonstop`.

### Environment Variables

Guest play needs no keys. For optional services, copy [`.env.example`](./.env.example) to `.env.local`, fill in the relevant values and restart Vite.

| Variable | Required | Description | Example |
| --- | --- | --- | --- |
| `AUTH_SECRET` | Online play | Signs session cookies and calendar receipts | `<long-random-secret>` |
| `GITHUB_CLIENT_ID` | Online play | GitHub OAuth app ID | `<client-id>` |
| `GITHUB_CLIENT_SECRET` | Online play | GitHub OAuth app secret | `<client-secret>` |
| `KV_REST_API_URL` | Online play | Redis REST endpoint | `https://example.upstash.io` |
| `KV_REST_API_TOKEN` | Online play | Redis REST token | `<redis-token>` |
| `VITE_UMAMI_SCRIPT_URL` | Optional | Production analytics script | `https://example.org/script.js` |
| `VITE_UMAMI_WEBSITE_ID` | Optional | Umami site identifier | `<website-id>` |

Set the OAuth callback to `<origin>/api/auth/callback`. Redis also accepts `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN`.

> [!IMPORTANT]
> Keep secrets out of `VITE_*` variables. Keep the development server local because it includes a test sign-in route and an in-memory Redis emulator.

## Project Structure

```text
Sky-GitFall/
|-- index.html          Start screen and game controls
|-- src/
|   |-- main.ts         Screen transitions, input and sharing
|   |-- world.ts        Three.js scene
|   |-- tune.worker.ts  Background course generation
|   |-- fall.ts         Flight and collisions
|   `-- replay.ts       Input recording and scoring
|-- public/             Game models, textures and fonts
|-- art/                Blender scripts for game assets
|-- api/                Vercel function entry points
|-- server/             Calendar, sign-in, storage and run verification
|-- tests/              Simulation and server tests
`-- vite.config.ts      Local API middleware
```

## Developer Notes

<details>
<summary><strong>Scripts and known limitations</strong></summary>

| Command | Purpose |
| --- | --- |
| `bun run dev` | Start Vite with local API handlers |
| `bun run test` | Run the Bun test suite |
| `bun run typecheck` | Check TypeScript without emitting files |
| `bun run build` | Type-check and build the client into `dist/` |
| `bun run preview` | Preview the built client |

Real calendars depend on GitHub's public contribution page. A static preview serves the client only. Use the development server or deploy the API handlers for calendar lookups and online play.

</details>

<details>
<summary><strong>Contributing, credits and license</strong></summary>

Run the tests and production build before opening a pull request. For gameplay changes, include a reproducible course and the expected result.

[Hemant Sharma](https://github.com/hemantshrmagithb) adapted Sky Git Fall from [Git Fall](https://github.com/Sammy949/gitfall) by [Samuel Urah Yahaya](https://samuelyahaya.com).

No project-wide license is specified. The bundled fonts have separate SIL Open Font License 1.1 notices for [Dela Gothic One](./public/fonts/display-LICENSE.txt) and [Gabarito](./public/fonts/text-LICENSE.txt).

</details>
