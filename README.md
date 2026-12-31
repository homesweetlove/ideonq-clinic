<p align="center">
  <strong>English</strong> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# IDEONQ Clinic — Clinic reception, waiting queue, and appointment schedule management UI demo (Clinic Management UI Showcase)

This is an **offline static web demo** that shows clinic reception and waiting-queue flows, appointment and exam-room schedules, sample charts, and staff operations checklists. A dependency-free vanilla JavaScript **clinic management UI prototype** that keeps every interaction in browser memory and uses only synthetic data.

<p>
  <a href="https://github.com/homesweetlove/ideonq-clinic/actions/workflows/verify.yml"><img src="https://github.com/homesweetlove/ideonq-clinic/actions/workflows/verify.yml/badge.svg" alt="Verify public showcase"></a>
  <a href="https://ideonq-clinic.vercel.app"><img src="https://img.shields.io/badge/demo-Vercel-000000?logo=vercel&logoColor=white" alt="Live demo"></a>
  <img src="https://img.shields.io/badge/Node.js-%3E%3D20-339933?logo=node.js&logoColor=white" alt="Node.js 20 or newer">
  <img src="https://img.shields.io/badge/JavaScript-vanilla%20ES%20modules-F7DF1E?logo=javascript&logoColor=black" alt="Vanilla JavaScript ES modules">
  <img src="https://img.shields.io/badge/dependencies-none-blue" alt="No external dependencies">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green" alt="MIT License"></a>
</p>

![ideonq-clinic demo](docs/demo.gif)

[**▶ Launch the interactive web demo**](https://ideonq-clinic.vercel.app)

> **Public demonstration only.** Every person, record, schedule, clinic, and event shown here is invented. This repository contains **no production backend, real health records, authentication system, database schema, credentials, or deployment configuration.**

IDEONQ Clinic Public Showcase is a standalone static web demo that introduces the product direction and screen flows of IDEONQ Clinic. It is not a project that publishes a real medical-institution operations system or uses real patient information.

**[Launch the interactive web demo](https://ideonq-clinic.vercel.app)** — includes a four-step guided workflow, responsive layout, and synthetic chart drawer.

- No API calls, sign-in, cookies, analytics, browser storage, or external dependencies.
- All sample patients, appointments and clinic names are explicitly fictional.
- Changes remain in memory and are reset on refresh.
- Switching roles only changes the demonstration UI; it does not implement authorization.
- The private clinical backend, source history, database migrations, credentials, and operations configuration are **not included**.

### Features

- **Dashboard** — counts for reception, waiting, in consultation, and completed, plus the status of exam rooms 1, 2, and 3
- **Reception · waiting queue** — boards for waiting / in consultation / completed. Search by patient name, reception code, or exam room, then call or complete a visit
- **Status transitions** — `대기 중` (waiting) → `호출` (called) → `완료` (completed). A completed reception cannot be reopened through this demo action
- **Add a synthetic reception** — add a synthetic patient with a `DEMO-P-` code to the waiting queue
- **Appointments · exam-room schedule** — read-only timeline. Shows arrival and reservation status and exam-room assignment. Does not create real appointments
- **Sample chart** — open a read-only sample chart detail panel from the visit list. No personal information, diagnoses, prescriptions, or real clinical records
- **Operations checklist** — toggle four synthetic operations items to update progress
- **Four-step guided demo** — register a synthetic reception → call to an exam room → open a sample chart → mark complete
- **Role switching (UI simulation)** — administrator, physician, reception staff. Only the visible menus change; this is not an authorization check
- **Responsive layout** — layout that fits the screen size, a mobile menu, and a detail panel

| Role | Visible screens |
| --- | --- |
| Administrator | Dashboard, reception · waiting, appointments · schedule, clinical work, operations check |
| Physician | Dashboard, appointments · schedule, clinical work |
| Reception staff | Dashboard, reception · waiting, appointments · schedule, operations check |

Every interaction happens only in browser memory and is reset on refresh. The demo source has no server requests, cookies, or local storage, and the public-scope tests block `fetch`, `XMLHttpRequest`, `WebSocket`, external URLs, `localStorage`, and `sessionStorage`. Role switching is a **UI simulation, not a security-authorization implementation**.

### Workflow

```mermaid
flowchart LR
    A[Register synthetic reception] --> B[Waiting]
    B --> C[Called]
    C --> D[Review sample chart]
    D --> E[Completed]
```

```mermaid
flowchart TD
    A[Browser demo] --> B[UI views]
    B --> C[In-memory model]
    C --> D[Synthetic fixtures]
```

The guided demo walks through the reception flow above only inside the browser. The structure diagram below describes this public showcase only; it is not a deployment topology or a private backend.

### Quickstart

Node.js 20 or newer. No external packages are installed.

```bash
npm run serve
```

Open `http://127.0.0.1:4173` in a browser. `tools/serve.mjs` serves only `demo/` and binds to `127.0.0.1:4173`. To inspect only the demo files, you can also serve `demo/index.html` with a static web server.

```bash
npm test
```

`node --test tests/*.test.mjs` checks synthetic data, status transitions, search, role-specific menus, and public-scope boundaries. GitHub Actions `Verify public showcase` runs `npm test` on Node.js 22 for pushes and pull requests.

### Tech Stack

| Area | Technology |
| --- | --- |
| UI | HTML, CSS, vanilla JavaScript ES modules |
| State | Synthetic data in browser memory (`demo/model.mjs`, `demo/sample-data.mjs`) |
| Icons | Lucide SVG included in the repository (`demo/icons.mjs`) |
| Local server | Node.js `http` (`tools/serve.mjs`), no external packages |
| Tests | Node.js built-in test runner |
| CI | GitHub Actions, Node.js 22 |
| Public demo | [ideonq-clinic.vercel.app](https://ideonq-clinic.vercel.app) |

### Repository Structure

```text
.
├── .github/workflows/verify.yml   # npm test on push and pull request
├── demo/
│   ├── index.html                 # document shell
│   ├── app.mjs                    # rendering and interaction
│   ├── model.mjs                  # in-memory state, filters, status changes
│   ├── sample-data.mjs            # fictional fixtures
│   ├── icons.mjs                  # self-contained Lucide SVG icons
│   └── styles.css                 # responsive layout
├── docs/
│   ├── ARCHITECTURE.md
│   └── PUBLIC-SCOPE.md
├── tests/
│   ├── model.test.mjs
│   └── public-scope.test.mjs
├── tools/serve.mjs                # static server for demo/ on 127.0.0.1:4173
├── package.json
├── LICENSE
├── SECURITY.md
└── THIRD_PARTY.md
```

### Project scope

| Included | Not included |
| --- | --- |
| Standalone HTML/CSS/JavaScript UI | Full source of the original private Flutter app |
| Synthetic data and local interaction | Authentication, authorization, and medical-information encryption implementations |
| Screen flows and technical documentation | API server, PostgreSQL, migrations |
| Automated tests, static files | Backup and recovery, operations infrastructure, secrets |

This demo is a **shortened version intended to explain the product’s workflow and interface**. It must not be used to write real clinical records, process personal information, operate a medical institution, prove a security level, or deploy a live service.

See [public scope](docs/PUBLIC-SCOPE.md) for the public/private separation principles, and [architecture](docs/ARCHITECTURE.md) for the simplified structure.
Icon license notices are in [THIRD_PARTY.md](THIRD_PARTY.md). Security and privacy guidance is in [SECURITY.md](SECURITY.md).

Run `npm run serve`, open `http://127.0.0.1:4173`, and run `npm test` for the local test suite (Node.js 20+).

**Not a medical device, electronic health record system, or production-ready clinic solution.** Do not use it with patient data or for clinical decisions.

### License

The code in **this showcase repository only** is available under the [MIT License](LICENSE). The IDEONQ name and identifying marks are not granted as trademarks. This license does not cover any separate private IDEONQ repositories or third-party code.
