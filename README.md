<div align="center">
  <img width="60%" src="docs/fareas_assets/core.jpg" alt="Fareas attendance dashboard preview" width="100%">

  <h1>Fareas</h1>
  <p><strong>Face-recognition attendance for university classrooms.</strong></p>
  <p>A full-stack academic project connecting computer vision, attendance rules, and classroom IoT.</p>

  <p>
    <img src="https://img.shields.io/badge/Angular-21-DD0031?logo=angular&logoColor=white" alt="Angular 21">
    <img src="https://img.shields.io/badge/FastAPI-0.141.1-009688?logo=fastapi&logoColor=white" alt="FastAPI 0.141.1">
    <img src="https://img.shields.io/badge/Python-3.13+-3776AB?logo=python&logoColor=white" alt="Python 3.13 or newer">
    <img src="https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL 17">
    <img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white" alt="TypeScript 5.9">
    <img src="https://img.shields.io/badge/Tailwind_CSS-4.1-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4.1">
    <img src="https://img.shields.io/badge/ONNX_Runtime-CPU-005CED?logo=onnx&logoColor=white" alt="ONNX Runtime on CPU">
  </p>
</div>

Fareas is an attendance system developed for the Faculty of Computer Engineering and Systems at the National University Micaela Bastidas of Apurímac (UNAMBA), Peru. It combines a web application, a local facial-recognition pipeline, academic attendance rules, and an ESP32 device at the classroom entrance.

> **Project status:** Academic prototype with a limited pilot. Performance, biometric results, and usability findings are preliminary; they should not be interpreted as production certification or as results generalizable to other institutions.

## What it does

- **Recognizes enrolled students:** SCRFD detects faces and ArcFace creates normalized 512-dimensional embeddings. Three to five enrollment photos are checked and combined into one template.
- **Applies classroom rules:** attendance is checked against the active schedule, course group, enrollment, session window, and configured late-arrival tolerance.
- **Signals the result at the door:** an ESP32 receives verdicts and controls a 16-LED NeoPixel ring and buzzer.
- **Provides live monitoring:** staff can view attendance activity and camera video from the web dashboard.
- **Supports academic workflows:** manage courses, groups, schedules, enrollments, holidays, justifications, and attendance corrections.
- **Imports institutional documents:** OCR extracts schedule, roster, and curriculum information for review before it is saved.
- **Provides reports and traceability:** export attendance reports and review administrative audit records.
- **Separates access by role:** administrator, teacher, and student views are backed by server-side authorization.

## System at a glance

```text
IP camera ── RTSP ──> FastAPI
                         ├── SCRFD detection + ArcFace embeddings (ONNX Runtime, CPU)
                         ├── Attendance rules ──> PostgreSQL
                         ├── WebSocket ──> ESP32 ──> LED ring + buzzer
                         └── SSE ──> Angular live dashboard

Camera video ──> go2rtc ── WebRTC ──> Angular dashboard
```

Facial processing runs on the local server; the project does not train its own recognition model. Cloudflare R2 is used for private file storage where configured, not for facial inference. Enrollment photographs are not all retained: the generated embedding is used for recognition, while a single reference image may be stored for the enrollment interface.

## Technology

| Area | Technology |
|---|---|
| Web client | Angular 21, TypeScript 5.9, PrimeNG 21, Tailwind CSS 4, Chart.js |
| API | FastAPI, Python 3.13+, Pydantic, SQLModel, SQLAlchemy async |
| Database | PostgreSQL 17 |
| Face processing | SCRFD, ArcFace, ONNX Runtime, OpenCV, NumPy |
| Live communication | RTSP, WebRTC through go2rtc, Server-Sent Events, WebSocket |
| Device | ESP32, WS2812B NeoPixel ring, active buzzer |
| File storage | Private Cloudflare R2 bucket or local development storage |
| Document extraction | RapidOCR and PDF/image processing |
| Testing | Vitest for Angular; pytest for the backend |

## Repository layout

```text
fareas/
├── src/                      # Angular application
│   └── app/
│       ├── core/             # API services, auth, guards, models
│       ├── features/         # Attendance, catalog, dashboard, reports, student portal
│       ├── layouts/          # Auth and application shells
│       └── shared/           # Reusable UI, validators, and utilities
├── back-fareas/
│   ├── app/
│   │   ├── ai/               # Face detection, embeddings, recognition, runtime
│   │   ├── core/             # Settings, security, dependencies
│   │   ├── routers/          # HTTP and WebSocket endpoints
│   │   ├── schemas/          # API request and response schemas
│   │   └── services/         # Attendance, OCR, reports, storage, and other logic
│   ├── db/                   # PostgreSQL schema and seed scripts
│   ├── firmware/             # ESP32 firmware
│   ├── scripts/              # Camera and device utilities
│   └── tests/                # Backend tests
├── docs/                     # Research, pilot, and architecture documents
├── tools/                    # Local video-relay utilities
├── PLAN-FRONTEND.md          # Frontend implementation notes
├── PLAN-BACKEND.md           # Backend implementation notes
└── Functional-requirements.md
```

## Run locally

### Frontend

Requirements: Node.js and npm.

```powershell
npm ci
npm start
```

The Angular development server is available at `http://localhost:4200`. The API must also be running for features that use backend data.

### Backend

The backend requires Python 3.13 or newer and PostgreSQL 17. Follow the setup guide in [`back-fareas/README.md`](back-fareas/README.md) to configure the database, environment variables, and optional camera/storage integrations.

For development, the API provides interactive documentation at `http://localhost:8000/docs`. In production mode, the API can serve the built Angular application from the same origin.

## Tests and build

Run the frontend tests and production build from the repository root:

```powershell
npm test
npm run build
```

Run the backend tests from the `back-fareas` directory after setting up its virtual environment and test database:

```powershell
.\.venv\Scripts\python.exe -m pytest tests\ -v
```

Test totals can change as the project evolves. Refer to the latest test run rather than historical counts in implementation notes.

## Research and privacy notes

- Enrollment requires explicit consent for facial biometric processing.
- The recognition template is kept in PostgreSQL; enrollment and profile images are stored separately.
- R2 buckets are private and the backend issues time-limited signed URLs; configure storage credentials outside source control.
- The pilot involved a small, convenience sample. Its biometric and usability results are exploratory.
- Measured CPU processing did not consistently meet the configured three-frames-per-second target on the tested development computer.

See [`docs/`](docs/) for the research article, pilot protocol, and architecture documentation. Some supporting documents are currently written in Spanish.
