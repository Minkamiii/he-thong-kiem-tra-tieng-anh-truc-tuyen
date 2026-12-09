# Online English Test and Practice Platform

This repository contains a multi-service web application for creating and taking IELTS-style Listening, Reading, and Writing practice tests. It includes a learner-facing site, an admin site, APIs for users, test content, comments, submissions, and an AI-assisted writing-feedback service.

## Contents

- [Features](#features)
- [Architecture](#architecture)
- [Repository layout](#repository-layout)
- [Requirements](#requirements)
- [Configuration](#configuration)
- [Run the backend with Docker Compose](#run-the-backend-with-docker-compose)
- [Run the frontends](#run-the-frontends)
- [Services and API overview](#services-and-api-overview)
- [Development and tests](#development-and-tests)
- [Data and privacy notes](#data-and-privacy-notes)
- [Known integration notes](#known-integration-notes)

## Features

### Learners

- Create an account, sign in, and view a profile.
- Browse tests by type and view test details.
- Take Listening, Reading, and Writing tests, navigate between tasks and questions, and submit answers.
- Review paginated submission history and inspect previous answers.
- Read and post test-specific comments, including threaded replies.

### Administrators

- Sign in through the admin authentication flow.
- Browse users, search the user list, and view or edit user details.
- Browse tests by type, view test details, and create or update test content.
- Work with question and test media, including image, audio, and spreadsheet upload flows supported by the test API.
- View submission progress for a test.

### Writing feedback

Essay answers are sent by the submission service to the grading service. The grading service validates the essay, asks Google Gemini for proofreading feedback, and returns a formatted response that is stored with the essay answer. If the grading service is unavailable, the submission service can save a fallback recommendation.

## Architecture

```mermaid
flowchart LR
    learner[ Learner web app ]
    admin[ Admin web app ]
    gateway[ FastAPI gateway :8888 ]

    user[ User service :8081 ]
    submit[ Submission service :8080 ]
    tests[ Test service :8000 ]
    comments[ Comment service :8001 ]
    grading[ Grading service :8003 ]

    userdb[(MySQL: userservice)]
    submitdb[(MySQL: submit)]
    mongodb[(External MongoDB)]
    gemini[Google Gemini API]

    learner --> gateway
    admin --> gateway
    gateway --> user
    gateway --> submit
    gateway --> tests
    gateway --> comments
    gateway --> grading

    user --> userdb
    submit --> submitdb
    tests --> mongodb
    comments --> mongodb
    submit --> tests
    submit --> user
    submit --> grading
    grading --> gemini
    tests -. removes a test's comments .-> comments
```

The web apps are separate Vite projects and are **not** started by the root [Docker Compose file](./docker-compose.yml). Compose builds and runs the backend services, two MySQL databases, and phpMyAdmin. The MongoDB connection is external (for example, MongoDB Atlas); there is no MongoDB container in the Compose configuration.

| Component | Technology | Purpose | Local port |
|---|---|---|---:|
| [frontend/](./frontend/) | React, Vite, JavaScript/JSX with a few TypeScript files | Learner experience | 5173 |
| [fe-admin/](./fe-admin/) | React, Vite, TypeScript, Material UI | Admin experience | 5174 |
| [gateway-service/](./gateway-service/) | FastAPI, HTTPX | Routes browser API calls to backend services and proxies uploaded files | 8888 |
| [user-service/](./user-service/) | Spring Boot, Java | Registration, authentication, user and role management | 8081 |
| [submit_service/](./submit_service/) | Spring Boot, Java | Stores submissions and answers, calculates results, requests essay feedback | 8080 |
| [test-service/](./test-service/) | NestJS, TypeScript, Mongoose | Test and question data, filtering, spreadsheet import, media uploads | 8000 (container) |
| [comment-service/](./comment-service/) | NestJS, TypeScript, Mongoose | Test comments and replies | 8001 (container) |
| [grading-service/](./grading-service/) | FastAPI, Python, Google GenAI SDK | Essay validation and AI proofreading feedback | 8003 (container) |
| `user-db` | MySQL 8 | User and authentication data | 3307 on host |
| `submit-db` | MySQL 8 | Submission and answer data | 3308 on host |
| `phpmyadmin` | phpMyAdmin | MySQL administration UI | 8088 |

The NestJS and grading containers are intended to be reached through the gateway from a browser; their ports are not published by the root Compose file. The Compose file also publishes the user and submission APIs directly. The gateway's CORS allowlist currently includes browser origins `http://localhost:5173` and `http://localhost:5174`.

## Repository layout

```text
.
├── docker-compose.yml
├── frontend/          # Learner React/Vite application
├── fe-admin/          # Admin React/Vite application
├── gateway-service/   # FastAPI reverse proxy
├── user-service/      # Spring Boot identity and user API
├── submit_service/    # Spring Boot submission and answer API
├── test-service/      # NestJS test/question API
├── comment-service/   # NestJS comment API
├── grading-service/   # FastAPI essay-grading API
├── mysql_data_user/   # Local MySQL bind-mounted data (generated)
└── mysql_data_submit/ # Local MySQL bind-mounted data (generated)
```

Each app has its own dependency manifest and development workflow; there is no root-level npm workspace or single build command. Additional service-level documentation is available in [test-service/README.md](./test-service/README.md), [grading-service/README.md](./grading-service/README.md), and [submit_service/README](./submit_service/README).

## Requirements

- Docker Engine with Docker Compose v2.
- Node.js 20 or newer and npm for the web apps and NestJS services.
- Java 17 or newer for local Spring Boot development (the services include Maven wrapper scripts).
- Python 3.12 for local FastAPI development.
- A reachable MongoDB instance and connection strings for both Mongo-backed services.
- A Google AI Studio API key for essay feedback.

Docker Compose builds the server containers; Node.js, Java, and Python are only needed if running or building those apps directly on the host.

## Configuration

### Backend services

The root Compose configuration wires services together using their Compose service names. The main settings are:

| Service | Configuration | Purpose |
|---|---|---|
| Gateway | `USER_SERVICE_URL`, `SUBMIT_SERVICE_URL`, `TEST_SERVICE_URL`, `COMMENT_SERVICE_URL`, `GRADING_SERVICE_URL` | Internal URLs used for proxying requests |
| Test service | `MONGO_URI`, `APP_PORT`, `BASE_URL`, `BASE_COMMENT_SERVICE_LINK` | MongoDB connection, listen port, public asset URL, and comment-service integration |
| Comment service | `MONGO_URI`, `APP_PORT` | MongoDB connection and listen port |
| Grading service | `GOOGLE_API_KEY` | Google Gemini authentication |
| Spring services and MySQL | `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`, and the MySQL initialization settings | Database connection and initialization |

Before starting Compose, configure valid MongoDB URIs with appropriate network access and provide your own AI API key. The checked-in Compose file currently contains literal development credentials and connection values. Replace them with local-only values or change the file to use environment-variable interpolation / a secrets manager; do not commit real keys, passwords, or connection strings. Treat credentials already present in the repository as exposed, rotate them, and remove sensitive values from any public history.

### Learner web app

Create an untracked `frontend/.env.local` and set the service base URLs. For a local Compose backend, the intended gateway base paths are:

```dotenv
VITE_BASE_AUTH_SERVICE_LINK=http://localhost:8888/api/auth
VITE_BASE_USER_SERVICE_LINK=http://localhost:8888/api/user
VITE_BASE_TEST_SERVICE_LINK=http://localhost:8888/api/test
VITE_BASE_SUBMIT_SERVICE_LINK=http://localhost:8888/api/submit
VITE_BASE_ANSWERS_SERVICE_LINK=http://localhost:8888/api/answers
VITE_BASE_COMMENT_SERVICE_LINK=http://localhost:8888/api/comment
```

The learner app also expects `VITE_LOCAL_STORAGE_ACCESS_TOKEN`, `VITE_LOCAL_STORAGE_REFRESH_TOKEN`, and `VITE_LOCAL_STORAGE_USER_ID`. These values are the browser `localStorage` key names used by the app, not credentials.

### Admin web app

Create an untracked `fe-admin/.env.local`:

```dotenv
VITE_USER_API_URL=http://localhost:8888
VITE_TEST_API_URL=http://localhost:8888/api/test
VITE_SUBMIT_API_URL=http://localhost:8888/api/submit
```

Vite reads these values at build/dev-server startup. Restart the corresponding Vite process after changing the file. Do not put private API keys in `VITE_*` variables: Vite embeds them in browser-delivered assets.

## Run the backend with Docker Compose

1. Install Docker Desktop / Docker Engine with Compose v2.
2. Configure the database, MongoDB, and AI settings described above. Review [docker-compose.yml](./docker-compose.yml) before running it; its current values are for development and are not safe to reuse as deployment credentials.
3. From the repository root, build and start the backend stack:

   ```sh
   docker compose up --build -d
   ```

4. Check container status and logs:

   ```sh
   docker compose ps
   docker compose logs -f gateway-service
   ```

5. The gateway health response is available at [http://localhost:8888/](http://localhost:8888/). phpMyAdmin is available at [http://localhost:8088/](http://localhost:8088/).

Stop the containers while retaining database files with:

```sh
docker compose down
```

The MySQL databases use the host folders `mysql_data_user/` and `mysql_data_submit/` as persistent bind mounts. Those folders are generated runtime data and are ignored by Git; preserve them if the database contents are needed.

## Run the frontends

Start the backend first and create the frontend `.env.local` files described above. Run each app in a separate terminal from the repository root.

Learner app:

```sh
cd frontend
npm ci
npm run dev
```

Open [http://localhost:5173/](http://localhost:5173/).

Admin app:

```sh
cd fe-admin
npm ci
npm run dev
```

The admin Vite configuration uses port `5174` and requires that port to be available. Open [http://localhost:5174/](http://localhost:5174/).

For production bundles, run `npm run build` in the relevant frontend directory. The generated `dist/` folders are build output and should not be committed.

## Services and API overview

When using the gateway, the main public route groups are:

| Gateway route | Backend responsibility |
|---|---|
| `/api/auth/*` | Login, admin login, token introspection, logout, and refresh via the user service |
| `/api/user/*` | Registration and user management |
| `/api/test/*` | Test CRUD, listing/filtering, question retrieval, and media/spreadsheet operations |
| `/api/comment/*` | Add, edit, list, and delete comments and replies |
| `/api/submit/*` | Submit tests, view history/progress, and delete submissions |
| `/api/answer/*`, `/api/answers/*` | Retrieve, update, and delete saved answers |
| `/api/ai/*` | Essay-grading API |
| `/uploads/*` | Static test-service files, proxied by the gateway |

The service APIs provide these main capabilities:

- **Users and authentication:** `/api/auth/login`, `/api/auth/loginAdmin`, `/api/auth/introspect`, `/api/auth/logout`, and `/api/auth/refreshToken`; user registration and management under `/api/user`.
- **Tests and questions:** `GET /api/test` supports pagination and filters such as test name, type, date range, and active state. Test records contain tasks and sections; questions are stored separately and may be choice, fill-in, or essay questions. Reading, Listening, and Writing are represented as test types. The test API also supports image/audio upload, spreadsheet upload, and a downloadable spreadsheet template.
- **Comments:** `/api/comment/:testId` returns a test's comments as a threaded structure. The service supports creating, editing, and deleting comments; deleting a parent comment also removes its replies.
- **Submissions:** `/api/submit/newSubmit` stores a test attempt. Other routes provide per-user history, history filtered by test, completion/count information, admin progress, and deletion. Answers are managed under `/api/answer` and `/api/answers`.
- **Essay grading:** `POST /api/ai/grade` accepts JSON such as `{"answer":"An essay with at least 25 words..."}` and returns a status plus formatted feedback. The grader rejects empty, too-short, numeric-only, and highly repetitive text before calling the external AI provider.

For the complete request shapes and implementation-specific endpoints, see the controllers in each service and the service-level READMEs linked above.

## Development and tests

Install dependencies inside the individual app/service directory; do not run npm commands from the repository root.

| Project | Common commands |
|---|---|
| Learner app (`frontend/`) | `npm ci`, `npm run dev`, `npm run build`, `npm run lint` |
| Admin app (`fe-admin/`) | `npm ci`, `npm run dev`, `npm run build`, `npm run lint` |
| NestJS services (`comment-service/`, `test-service/`) | `npm ci`, `npm run start:dev`, `npm run build` |
| Spring Boot services (`user-service/`, `submit_service/`) | `mvnw.cmd test` on Windows; `./mvnw test` on macOS/Linux |
| Python services (`gateway-service/`, `grading-service/`) | `pip install -r requirements.txt`; start with Uvicorn using each service's configured app and port |

Each service has its own dependencies and configuration. The root Compose build is the simplest way to run the services together; local one-service runs also need their dependent databases and service URLs configured.

The NestJS package manifests define Jest scripts (`npm test` and `npm run test:e2e`); confirm that the relevant service has test specifications before relying on those commands.

## Data and privacy notes

- User and submission records are stored in separate MySQL databases. Test and comment records are stored in MongoDB through their respective `MONGO_URI` settings.
- Uploaded test media is written under `test-service/uploads/`. The Compose setup bind-mounts this folder so uploaded assets remain available across container rebuilds.
- Essay text is sent from the submission service to Google Gemini for writing feedback. Use an API key you control and consider the data-handling implications before using real or personally identifying essays.
- Authentication uses signed access/refresh tokens. Treat tokens as secrets and avoid sharing browser storage exports or logs containing request headers.
- The Compose setup is for local development, not production. It publishes database/admin and backend ports, uses development-oriented settings, and does not provide production TLS, secret management, network policy, or deployment hardening.

## Known integration notes

- The user-service API exposes token refresh at `/api/auth/refreshToken`, while the browser clients currently call `/api/auth/refresh`. Align these routes before relying on automatic refresh after token expiry.
- The gateway's test proxy is registered as a catch-all path; verify collection-root requests such as `/api/test` against the gateway routes when configuring or troubleshooting the frontend.
- The gateway forwards backend API traffic and file requests, but its upload proxy routes should be checked against the test-service upload paths when changing or deploying the stack.
- The learner and admin Vite apps depend on the gateway's current CORS allowlist. If you change their ports or use a different hostname, update the gateway CORS origins as well.
- MongoDB and Google AI are external dependencies; a running Compose stack alone does not guarantee that test storage or essay feedback is available. Check service logs and credentials when those integrations fail.
