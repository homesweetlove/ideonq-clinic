<p align="center">
  <a href="./README.md">English</a> |
  <strong>한국어</strong> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# IDEONQ Clinic — 병원 접수·대기열·예약 일정 관리 UI 데모 (Clinic Management UI Showcase)

[한국어](#한국어) | [English](#english)

병원 접수·대기열, 예약·진료실 일정, 가상 차트, 직원 운영 체크리스트 흐름을 보여주는 **오프라인 정적 웹 데모**입니다. A dependency-free vanilla JavaScript **clinic management UI prototype** that keeps every interaction in browser memory and uses only synthetic data.

<p>
  <a href="https://github.com/homesweetlove/ideonq-clinic/actions/workflows/verify.yml"><img src="https://github.com/homesweetlove/ideonq-clinic/actions/workflows/verify.yml/badge.svg" alt="Verify public showcase"></a>
  <a href="https://ideonq-clinic.vercel.app"><img src="https://img.shields.io/badge/demo-Vercel-000000?logo=vercel&logoColor=white" alt="Live demo"></a>
  <img src="https://img.shields.io/badge/Node.js-%3E%3D20-339933?logo=node.js&logoColor=white" alt="Node.js 20 or newer">
  <img src="https://img.shields.io/badge/JavaScript-vanilla%20ES%20modules-F7DF1E?logo=javascript&logoColor=black" alt="Vanilla JavaScript ES modules">
  <img src="https://img.shields.io/badge/dependencies-none-blue" alt="No external dependencies">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green" alt="MIT License"></a>
</p>

![ideonq-clinic demo](docs/demo.gif)

[**▶ 웹에서 인터랙티브 데모 체험하기 · Launch the interactive web demo**](https://ideonq-clinic.vercel.app)

> **Public demonstration only.** Every person, record, schedule, clinic, and event shown here is invented. This repository contains **no production backend, real health records, authentication system, database schema, credentials, or deployment configuration.**

## 한국어

IDEONQ Clinic의 제품 방향과 화면 흐름을 소개하는 독립형 정적 웹 데모입니다. 실제 의료기관 운영 시스템을 공개하거나 실환자 정보를 사용하는 프로젝트가 아닙니다.

### Features

- **대시보드** — 접수, 대기, 진료 중, 완료 카운트와 진료실 1·2·3 현황
- **접수 · 대기열** — 대기 중 / 진료 중 / 완료 보드. 환자명, 접수 코드, 진료실로 검색하고 호출·완료 처리
- **상태 전이** — `대기 중` → `호출` → `완료`. 완료된 접수는 이 데모 동작으로 다시 열리지 않음
- **가상 접수 추가** — `DEMO-P-` 코드의 가상 환자를 대기열에 추가
- **예약 · 진료실 일정** — 읽기 전용 타임라인. 도착·예약 상태와 진료실 배정 표시. 실제 예약을 생성하지 않음
- **가상 차트** — 방문 목록에서 읽기 전용 샘플 차트 상세 패널을 엽니다. 개인정보, 진단, 처방, 실제 진료기록 없음
- **운영 체크리스트** — 가상 운영 항목 4개를 토글하면 진행률이 갱신됨
- **4단계 가이드 데모** — 가상 접수 등록 → 진료실 호출 → 가상 차트 열기 → 완료 처리
- **역할 전환 (UI 시뮬레이션)** — 관리자, 의사, 접수 직원. 보이는 메뉴만 바뀌며 권한 검사가 아님
- **반응형 레이아웃** — 화면 크기에 맞춘 레이아웃, 모바일 메뉴, 상세 패널

| 역할 | 보이는 화면 |
| --- | --- |
| 관리자 | 대시보드, 접수 · 대기, 예약 · 일정, 진료 작업, 운영 체크 |
| 의사 | 대시보드, 예약 · 일정, 진료 작업 |
| 접수 직원 | 대시보드, 접수 · 대기, 예약 · 일정, 운영 체크 |

모든 조작은 브라우저 메모리에서만 이루어지며 새로고침 시 초기화됩니다. 데모 소스에는 서버 요청, 쿠키, 로컬 저장소가 없고, 공개 범위 테스트가 `fetch`, `XMLHttpRequest`, `WebSocket`, 외부 URL, `localStorage`, `sessionStorage`를 막습니다. 역할 전환은 **보안 권한 구현이 아닌 UI 시뮬레이션**입니다.

### Workflow

```mermaid
flowchart LR
    A[가상 접수 등록] --> B[대기 중]
    B --> C[호출]
    C --> D[가상 차트 확인]
    D --> E[완료]
```

```mermaid
flowchart TD
    A[Browser demo] --> B[UI views]
    B --> C[In-memory model]
    C --> D[Synthetic fixtures]
```

가이드 데모는 위 접수 흐름을 브라우저 안에서만 진행합니다. 아래 구조도는 이 공개 쇼케이스만 설명하며, 배포 토폴로지나 비공개 백엔드가 아닙니다.

### Quickstart

Node.js 20 이상. 외부 패키지를 설치하지 않습니다.

```bash
npm run serve
```

브라우저에서 `http://127.0.0.1:4173`에 접속합니다. `tools/serve.mjs`는 `demo/`만 제공하고 `127.0.0.1:4173`에 바인딩합니다. 데모 파일만 확인하려면 `demo/index.html`을 정적 웹 서버로 제공해도 됩니다.

```bash
npm test
```

`node --test tests/*.test.mjs`로 합성 데이터, 상태 전이, 검색, 역할별 메뉴, 공개 범위 경계를 확인합니다. GitHub Actions `Verify public showcase`는 push와 pull request에서 Node.js 22로 `npm test`를 실행합니다.

### Tech Stack

| 영역 | 사용 기술 |
| --- | --- |
| UI | HTML, CSS, vanilla JavaScript ES modules |
| 상태 | 브라우저 메모리의 합성 데이터 (`demo/model.mjs`, `demo/sample-data.mjs`) |
| 아이콘 | 저장소에 포함된 Lucide SVG (`demo/icons.mjs`) |
| 로컬 서버 | Node.js `http` (`tools/serve.mjs`), 외부 패키지 없음 |
| 테스트 | Node.js 내장 테스트 러너 |
| CI | GitHub Actions, Node.js 22 |
| 공개 데모 | [ideonq-clinic.vercel.app](https://ideonq-clinic.vercel.app) |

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

### 프로젝트 범위

| 포함 | 포함하지 않음 |
| --- | --- |
| 독립형 HTML/CSS/JavaScript UI | 원본 비공개 Flutter 앱 전체 코드 |
| 합성 데이터와 로컬 상호작용 | 인증·인가, 의료정보 암호화 구현 |
| 화면 흐름과 기술 문서 | API 서버, PostgreSQL, 마이그레이션 |
| 자동 테스트, 정적 파일 | 백업·복구, 운영 인프라, 비밀값 |

이 데모는 제품의 **업무 흐름과 인터페이스를 설명하기 위한 축약본**입니다. 실제 진료기록 작성, 개인정보 처리, 의료기관 운영, 보안 수준 증명 또는 실서비스 배포에 사용하면 안 됩니다.

공개/비공개 분리 원칙은 [공개 범위](docs/PUBLIC-SCOPE.md), 단순화한 구조는 [아키텍처](docs/ARCHITECTURE.md)를 참고하세요.
아이콘의 라이선스 고지는 [THIRD_PARTY.md](THIRD_PARTY.md)에 있습니다. 보안·개인정보 안내는 [SECURITY.md](SECURITY.md)에 있습니다.

## English

IDEONQ Clinic Public Showcase is a **standalone, offline, synthetic-data UI demo** illustrating clinic reception and waiting queues, appointments, sample chart views, and staff operations.

**[Launch the interactive web demo](https://ideonq-clinic.vercel.app)** — includes a four-step guided workflow, responsive layout, and synthetic chart drawer.

- No API calls, sign-in, cookies, analytics, browser storage, or external dependencies.
- All sample patients, appointments and clinic names are explicitly fictional.
- Changes remain in memory and are reset on refresh.
- Switching roles only changes the demonstration UI; it does not implement authorization.
- The private clinical backend, source history, database migrations, credentials, and operations configuration are **not included**.

Run `npm run serve`, open `http://127.0.0.1:4173`, and run `npm test` for the local test suite (Node.js 20+).

**Not a medical device, electronic health record system, or production-ready clinic solution.** Do not use it with patient data or for clinical decisions.

### License

The code in **this showcase repository only** is available under the [MIT License](LICENSE). The IDEONQ name and identifying marks are not granted as trademarks. This license does not cover any separate private IDEONQ repositories or third-party code.
