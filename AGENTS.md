# Project context for coding agents

## How to use this document

This file is the onboarding map for the repository. Read it before making a change, then inspect the relevant source files and confirm assumptions against the code. Some notes below are observed facts from configuration/source; they are not proof that the application currently builds or runs. No services or commands were executed while preparing this document.

When beginning a task:

1. Identify which frontend, backend service, gateway routes, and data store are involved.
2. Read the actual implementation and related DTO/schema/configuration before editing. Treat README files as supplementary; several are generic or may be stale.
3. Keep changes scoped, preserve existing API contracts unless the task explicitly changes them, and update directly related documentation/tests.
4. Do not expose, copy, print, or commit secrets. `.env` files, database contents, upload files, generated output, and private keys are not source-of-truth documentation.
5. Do not delete database volumes, uploads, build output, or user data as “cleanup” without explicit confirmation and a verified backup.
6. If a requirement depends on credentials, external MongoDB, Google AI, or an unclear API contract, state that dependency and ask only the smallest necessary clarification.
7. Before claiming verification, actually run the smallest appropriate checks and report what ran. Do not represent a code inspection as a successful build or test.

## What this project is

An online English/IELTS practice and test system. The repository is a multi-service application rather than one monolith:

- A React user website for registration/login, test discovery, taking Reading/Listening/Writing tests, discussion, and history.
- A React + TypeScript admin website for managing users and tests, including importing test content from an Excel workbook and editing test questions.
- A Python FastAPI gateway that exposes a browser-facing API and forwards requests to internal services.
- NestJS services for tests/questions/uploads and comments/discussion, using MongoDB.
- Spring Boot services for users/authentication and submissions/answers, using MySQL.
- A Python FastAPI grading service that calls Google Gemini for essay feedback.

The root `docker-compose.yml` is the intended integrated stack. Some services rely on external MongoDB Atlas and Google AI credentials. The system also contains service-specific configuration and a second Compose file that does not match the root deployment; see the run-readiness notes below.

## Repository map

```text
.
|-- docker-compose.yml            # Main multi-service deployment
|-- frontend/                     # User React/Vite SPA, JavaScript + JSX/TSX
|   |-- src/api/                  # Authentication API client
|   |-- src/routes/               # User-site routes
|   |-- src/views/                # Home, login/register, tests, profile, history
|   |-- src/views/components/     # Test-taking widgets, comments, shared UI
|   |-- src/views/states/         # Redux test/answer state
|   |-- public/, src/assets/      # Static assets
|   |-- Dockerfile, nginx.conf
|-- fe-admin/                     # Admin React/Vite SPA, TypeScript + TSX
|   |-- src/api/                  # User/test API clients and types
|   |-- src/pages/                # Admin user/test pages
|   |-- src/components/, layouts/, routes/
|   |-- Dockerfile, nginx.conf
|-- gateway-service/app/          # FastAPI gateway and route proxies
|   |-- main.py
|   |-- routers/, core/           # Present as directories; inspect actual files
|-- test-service/                 # NestJS tests, questions, Excel/audio/image uploads
|   |-- src/app.controller.ts
|   |-- src/model/{test,question}/
|   |-- src/dto/, src/service/
|   |-- uploads/                  # Runtime test media; preserve user data
|-- comment-service/              # NestJS comments and one-level replies
|   |-- src/app.controller.ts, app.gateway.ts, model/, dto/, service/
|-- user-service/                 # Spring Boot 3.5 / Java 21 / MySQL / JWT
|   |-- src/main/java/...         # controllers, services, repositories, entities, DTOs
|   |-- src/main/resources/application.yaml
|-- submit_service/               # Spring Boot 3.5 / Java 17 / MySQL / JPA
|   |-- src/main/java/...         # Submit and Answer entities, services, controllers
|   |-- src/main/resources/application.properties
|   |-- docker-compose.yml        # Separate, conflicting/stale Compose configuration
|-- grading-service/app/          # FastAPI essay validation, Gemini call, formatter
|   |-- core/, models/, routers/, services/
|-- mysql_data_user/              # Persistent MySQL files mounted by root Compose
|-- mysql_data_submit/            # Persistent MySQL files mounted by root Compose
```

Additional files and folders may exist beyond this abbreviated map. Source code is under each service's `src/` or `app/`; do not treat all recursively listed files as source.

## Technology and data ownership

| Component | Main technology | Owns / connects to | Local/container port |
|---|---|---|---|
| `frontend` | React 19, Vite 7, JavaScript/JSX with some TSX, MUI, Redux Toolkit, Axios, React Router | Browser-facing user workflows | Vite 5173; Nginx container 80, published 5173 |
| `fe-admin` | React 19, TypeScript, Vite 7, MUI, Axios, React Router | Admin workflows | Vite 5174; Nginx container 80, published 5174 |
| `gateway-service` | Python 3.12, FastAPI, Uvicorn, httpx | Proxies user/test/comment/submit/AI APIs and uploaded media | 8888 |
| `test-service` | Node 20, NestJS 11, TypeScript, Mongoose, MongoDB, Multer, xlsx | Test, task, section, question data; test media files | 8000 |
| `comment-service` | Node 20, NestJS 11, TypeScript, Mongoose, MongoDB | Comments and replies | 8001 |
| `user-service` | Spring Boot 3.5.7, Java 21, Spring Web/Security/JPA, MySQL, JWT | Users, roles, invalidated JWT IDs | 8081; context `/userservice` |
| `submit_service` | Spring Boot 3.5.4, Java 17, Spring Web/JPA, MySQL; Redis starter is declared | Submissions, typed answers, objective scores, essay AI text | 8080 |
| `grading-service` | Python 3.12, FastAPI, Pydantic Settings, Google GenAI SDK | Essay validation and AI feedback; no database currently used by shown routes | 8003 |
| `user-db`, `submit-db` | MySQL 8 | Separate user and submission schemas | Container 3306; host 3307/3308 in root Compose |
| `phpmyadmin` | phpMyAdmin | MySQL administration | Host 8088 |

MongoDB Atlas is referenced by the Nest services. Redis is declared as a Spring dependency in `submit_service`, but no Redis service is present in the root Compose file and no Redis use was found in the inspected application flow. Verify whether Redis is intentionally needed before adding infrastructure or removing the dependency.

## Main request routes and ownership

The gateway is intended to be the browser-facing API at `http://localhost:8888`:

| Browser-facing path | Forwarded service path |
|---|---|
| `/api/test/{path}` | test service `/api/test/{path}` |
| `/api/comment/{path}` | comment service `/api/comment/{path}` |
| `/api/submit/{path}` | submit service `/api/submit/{path}` |
| `/api/answer/{path}` and `/api/answers/{path}` | submit service answer controllers |
| `/api/ai/{path}` | grading service `/api/ai/{path}` |
| `/api/auth/{path}` | user service `/userservice/api/auth/{path}` |
| `/api/user/{path}` | user service `/userservice/api/user/{path}` |
| `/uploads/{path}` | test service `/uploads/{path}`, streamed with Range support |

The test service owns `/api/test` CRUD/listing and upload endpoints (`/api/test/audio`, `/api/test/image`, `/api/test/excel`), and a query route for test questions. The admin interface calls test-service endpoints for list/detail/create/update, image upload/delete, Excel import, and template download.

User-service auth endpoints include `POST /api/auth/login`, `loginAdmin`, `introspect`, `logout`, and `refreshToken`, under the `/userservice` context path. User endpoints include registration, admin user creation, paginated listing, detail, update, and delete. Admin authorization is enforced with role scopes on selected endpoints.

Submission endpoints include `POST /api/submit/newSubmit`, user submission history, user+test history, `CheckDone`, admin progress, and delete routes. Answer endpoints include get-by-id, get-by-submit, get-by-submit+question, delete, and update.

## End-to-end user flows

### 1. Registration and authentication

1. The user website registers through the user-service registration endpoint.
2. The user logs in; the UI stores access token, refresh token, and user ID in browser `localStorage` using keys supplied through `VITE_LOCAL_STORAGE_*`.
3. Pages that require an authenticated user call `introspect` and commonly fetch the user's profile.
4. Admin login uses the separate `loginAdmin` endpoint and is expected to require an `ADMIN` or `SUPER_ADMIN` role.
5. The backend signs access/refresh JWTs, checks expiry and invalidated token IDs, and stores invalidated IDs on logout.

### 2. Browse and take a test

1. User-site `/test` requests active tests with page/type/name/date filters from the test service.
2. It also calls submission `CheckDone` for those test IDs and merges submission-count/prior-completion information into the displayed cards.
3. The detail page fetches one test with populated tasks/questions. It offers standard/custom practice, history, and discussion tabs.
4. The user chooses tasks and a time limit/mode. Redux stores selected question IDs and initial answer values; the take-test route renders Reading passages, Listening audio, or Writing prompts.
5. Choice and fill answers are compared with stored question keys on submission. Writing answers are sent to the grading service through the submission service.
6. Before persistence, the submission service checks the user via user-service and retrieves the selected test/task/question data from test-service. It creates a typed submission and corresponding answer records.
7. Reading/listening submissions compute objective score data; essay answers call `POST /api/ai/grade`, whose response is formatted as Markdown-like text and stored as AI recommendation.
8. The UI can display prior submissions and a submission detail view with questions, answers, correct answers, and AI feedback.

### 3. Admin test authoring

1. Admin logs in with an admin account.
2. Admin lists Reading/Listening/Writing tests, searches/filters, and can upload the prescribed Excel workbook.
3. Test service parses workbook sheets for test information, tasks, sections, and questions; it stores questions separately and references them from test documents.
4. Admin reviews/modifies the parsed test and saves it; other pages fetch and update an existing test or upload/delete images.
5. Test deletion also attempts to remove related questions, media and comments. Inspect deletion side effects before changing that path.

### 4. Comments/discussion

The user-site test detail loads comments by test ID. A comment can have a parent ID, replies are grouped under root comments, and the UI supports adding, editing, and deleting. The Nest comment service uses MongoDB. Inspect authentication/ownership behavior carefully: the shown comment API routes themselves do not show guards.

### 5. Admin user management

Admin pages list/search users, show user details, create/update/delete accounts, and update roles via user-service endpoints. Deleting a user also attempts a call to delete their submissions; verify the URL and behavior for Docker versus local execution.

## Environment variables and configuration

Do not copy secret values into source, prompts, logs, or generated documentation. Configure local values in untracked environment files or process environment. Vite `VITE_*` values are compiled into browser-delivered assets; they must never contain secrets.

### User frontend variables referenced by source

- `VITE_BASE_AUTH_SERVICE_LINK`
- `VITE_BASE_USER_SERVICE_LINK`
- `VITE_BASE_TEST_SERVICE_LINK`
- `VITE_BASE_SUBMIT_SERVICE_LINK`
- `VITE_BASE_ANSWERS_SERVICE_LINK`
- `VITE_BASE_COMMENT_SERVICE_LINK`
- `VITE_LOCAL_STORAGE_ACCESS_TOKEN`
- `VITE_LOCAL_STORAGE_REFRESH_TOKEN`
- `VITE_LOCAL_STORAGE_USER_ID`

For a gateway-based local setup, API base URLs should be based on `http://localhost:8888` and the matching `/api/...` route. Local-storage variables should be simple key names, not credentials.

### Admin frontend variables referenced by source

- `VITE_USER_API_URL` (base URL; admin API code appends `/api/...`)
- `VITE_TEST_API_URL` (test API base)
- `VITE_SUBMIT_API_URL` (submission API base)

### Backend variables seen in configuration/source

- Test service: `MONGO_URI`, `APP_PORT`, `BASE_URL`, `BASE_COMMENT_SERVICE_LINK`; Compose also sets `PORT`.
- Comment service: `MONGO_URI`, `APP_PORT`.
- Gateway: `USER_SERVICE_URL`, `SUBMIT_SERVICE_URL`, `TEST_SERVICE_URL`, `COMMENT_SERVICE_URL`, `GRADING_SERVICE_URL`.
- Grading service: `GOOGLE_API_KEY`.
- User service: standard Spring datasource overrides (`SPRING_DATASOURCE_URL`, username, password); JWT signing keys and lifetimes are configured in `application.yaml`.
- Submit service: datasource overrides plus `USER_SERVICE_URL`, `TEST_SERVICE_URL`, `AI_SERVICE_URL`.

Use the correct service base URLs for the chosen mode. Compose DNS names such as `test-service` and `user-db` work only on the Compose network; a browser or local process outside that network must use a host-reachable address.

## Running with Docker Compose (intended integrated mode)

The root `docker-compose.yml` defines two MySQL databases, phpMyAdmin, both Spring services, both Nest services, gateway, grading service, and both static frontends. Expected host entry points are user website `http://localhost:5173`, admin website `http://localhost:5174`, gateway `http://localhost:8888`, phpMyAdmin `http://localhost:8088`, MySQL host ports 3307 and 3308.

Before using Compose:

1. Review and replace all secrets/credentials with local environment injection. Do not rely on values committed in configuration.
2. Verify MongoDB Atlas access, both Mongo database URIs, Google AI access/model availability, MySQL persistence, and free ports.
3. Check Compose frontend build-time environment: Vite variables are embedded during `npm run build`; setting runtime container environment alone does not rewrite a static bundle.
4. Review the upload URL generated by test service. A URL containing Compose-only DNS is not browser-reachable; use a browser-reachable gateway/media URL.
5. Confirm the exposed service ports and gateway CORS origins match the actual browser origin.
6. Back up persistent DB data before any operation that could replace or migrate it.

Root Compose binds `mysql_data_user/` and `mysql_data_submit/` as live MySQL data directories. These are persistent database state, not disposable caches. Do not remove or edit them to troubleshoot without a verified backup.

The root Compose uses service names and internal MySQL port 3306. It publishes host port 3307 for `user-db` and 3308 for `submit-db`; Spring environment overrides in Compose are intended to correct the differing datasource URLs in service config files. Verify readiness beyond container-start order because application calls also depend on other services.

## Running services manually (Windows PowerShell example)

Manual mode means all processes run on the host. Start a local MySQL 8 server and create the `userservice` and `submit` schemas first (or use another configured MySQL endpoint). Have reachable MongoDB databases for test and comments, and obtain a valid Google API key. Keep each long-running service in its own PowerShell terminal. The commands below are operating instructions only; they were not run while preparing this file.

### Prerequisites

- Node.js/npm compatible with Vite 7 and the Nest projects. Prefer a current Node 20 LTS; check compatibility before using the Node 18 base image currently referenced by the frontend Dockerfiles.
- Java 21 for `user-service`; Java 17 for `submit_service`.
- Python 3.12 and pip for both Python services.
- MySQL 8, MongoDB Atlas (or suitable MongoDB instances), and valid Google AI credentials for essay grading.

### 1. Start the user service

In `user-service`, set datasource variables to your local MySQL endpoint (use the actual username/password locally), then start Spring Boot:

```powershell
cd user-service
$env:SPRING_DATASOURCE_URL = "jdbc:mysql://localhost:3306/userservice?useSSL=false&allowPublicKeyRetrieval=true"
$env:SPRING_DATASOURCE_USERNAME = "root"
$env:SPRING_DATASOURCE_PASSWORD = "<local-mysql-password>"
.\mvnw.cmd spring-boot:run
```

The service listens on 8081 with context path `/userservice`. The default admin account bootstrap in source is a development convenience; replace/remove it and change credentials before any shared or production deployment.

### 2. Start the test service

In a new terminal, set a Mongo URI for the test database, reachable upload base URL, and comment-service URL:

```powershell
cd test-service
npm ci
$env:APP_PORT = "8000"
$env:MONGO_URI = "<test-mongodb-uri>"
$env:BASE_URL = "http://localhost:8888"
$env:BASE_COMMENT_SERVICE_LINK = "http://localhost:8001/api/comment"
npm run start:dev
```

`BASE_URL` must match the browser-reachable URL used for media, not a Compose-only hostname. Check the gateway's `/uploads` proxy before choosing it.

### 3. Start the comment service

```powershell
cd comment-service
npm ci
$env:APP_PORT = "8001"
$env:MONGO_URI = "<comment-mongodb-uri>"
npm run start:dev
```

### 4. Start the grading service

Use a new terminal and a local virtual environment:

```powershell
cd grading-service
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
$env:GOOGLE_API_KEY = "<your-google-api-key>"
uvicorn app.main:app --host 0.0.0.0 --port 8003
```

Check that the configured Gemini model name in `app/services/ai_handler.py` is available to the selected API account before relying on essay grading.

### 5. Start the submission service

Wait until user, test, grading, and MySQL are reachable. In a separate terminal:

```powershell
cd submit_service
$env:SPRING_DATASOURCE_URL = "jdbc:mysql://localhost:3306/submit?useSSL=false&allowPublicKeyRetrieval=true"
$env:SPRING_DATASOURCE_USERNAME = "root"
$env:SPRING_DATASOURCE_PASSWORD = "<local-mysql-password>"
$env:USER_SERVICE_URL = "http://localhost:8081/userservice/api/user/"
$env:TEST_SERVICE_URL = "http://localhost:8000/api/test/"
$env:AI_SERVICE_URL = "http://localhost:8003/api/ai/"
.\mvnw.cmd spring-boot:run
```

The default submit service port is 8080. It calls the other backends directly in the current implementation.

### 6. Start the gateway

```powershell
cd gateway-service
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
$env:USER_SERVICE_URL = "http://localhost:8081"
$env:SUBMIT_SERVICE_URL = "http://localhost:8080"
$env:TEST_SERVICE_URL = "http://localhost:8000"
$env:COMMENT_SERVICE_URL = "http://localhost:8001"
$env:GRADING_SERVICE_URL = "http://localhost:8003"
uvicorn app.main:app --host 0.0.0.0 --port 8888
```

### 7. Start the two websites

Set the frontend variables listed above in each SPA's ignored `.env.local` (or `.env`) before starting Vite. For gateway routing, use host URLs such as `http://localhost:8888/api/test`, `.../api/user`, `.../api/auth`, `.../api/submit`, `.../api/answers`, and `.../api/comment` as appropriate. For admin, `VITE_USER_API_URL` is the gateway origin and the test/submit variables are their gateway route bases.

```powershell
cd frontend
npm ci
npm run dev
```

```powershell
cd fe-admin
npm ci
npm run dev
```

The user Vite app defaults to 5173; the admin Vite config pins port 5174 with strict port checking. Gateway and user-service CORS currently allow these origins.

### Manual startup order summary

1. MySQL and schemas; confirm external MongoDB connectivity and credentials.
2. `user-service`.
3. `test-service` and `comment-service`.
4. `grading-service`.
5. `submit_service` after its HTTP dependencies are reachable.
6. `gateway-service`.
7. `frontend` and `fe-admin`.

If frontend `.env` points directly to backends rather than the gateway, those backends must be reachable from the browser and their CORS configuration must allow the corresponding origins. Prefer one consistent gateway-based setup.

## Pre-run / pre-change checks and known mismatches

These are inspection findings and candidates for verification/fix; they were not validated by running the system.

### Credentials and security (urgent)

- The root Compose file contains hard-coded database credentials, MongoDB connection credentials, a Google API key, and a Google service-account private key. The grading `.env` also contains a Google API key. User-service `application.yaml` contains JWT signing keys and database credentials.
- Treat all such values as exposed: rotate/revoke Google credentials and service-account keys, rotate database credentials and JWT signing keys, remove secrets from tracked files and repository history where applicable, and use ignored local environment/secret injection. Do not reproduce the values in logs or documentation.
- A private key or API key should not be passed as a literal in Compose YAML. The frontends' `VITE_*` values are public after bundling.
- Default bootstrap administrator credentials are present in source. Disable or replace for any non-local deployment.

### Container versus local configuration

- `user-service/application.yaml` defaults to Compose host `user-db` and port 3307; root Compose uses internal port 3306 and supplies datasource environment overrides. Manual mode must override the URL to a host-reachable MySQL endpoint.
- `submit_service/application.properties` defaults to Compose host `submit-db:3308`; root Compose publishes host port 3308 but the container-side MySQL port is 3306, and the root Compose supplies an override. Manual mode must set datasource and service URLs.
- `submit_service/docker-compose.yml` declares PostgreSQL but maps 3306:3306 (PostgreSQL normally listens on 5432); the Spring app is configured for MySQL. Do not use this nested file as the main setup until it is reconciled with the actual application/database choice.
- Test/comment services use `APP_PORT` in `main.ts`; root Compose sets both `PORT` and `APP_PORT`. Setting only `PORT` for local execution may leave Nest on its default port.
- Root Compose does not publish test, comment, submit, user, or grading ports to the host (only gateway/frontends and databases are published). That is appropriate for gateway-only browser access but not for direct browser calls.
- The test service's Compose `BASE_URL` currently uses a container DNS hostname. URLs returned for uploaded media are then browser-visible and may fail outside the Compose network. Set a browser-reachable URL and validate `/uploads` behavior.
- Root Compose's frontends are static Nginx containers. Vite environment variables are build-time values; changing Compose runtime environment does not necessarily change the already-built JS bundle.
- Frontend Dockerfiles use Node 18 while package manifests use Vite 7. Verify Node engine compatibility; align Docker build Node version if necessary.
- Several root Compose environment values are embedded directly rather than externalized. Avoid using the repository's current credentials for any shared deployment.

### API and implementation behavior to verify

- User frontend refresh code calls `/refresh`, while user-service exposes `/refreshToken`; check and align the path/request/response contract.
- Gateway's dedicated upload proxy methods forward to test-service root paths `/image`, `/audio`, `/excel`, but the Nest controller routes are under `/api/test/image`, `/api/test/audio`, `/api/test/excel`. Verify whether those gateway routes are actually used and fix path alignment if needed.
- Gateway allows a limited set of HTTP verbs per proxy route. Compare them against every UI call before adding an operation (for example test updates are PUT; submit/answer methods have their own route allow-lists).
- `gateway-service/app/main.py` contains both the gateway implementation and ad-hoc upload proxy code. `gateway-service/app/core/` and `app/routers/` exist but were empty in the inspected files; do not assume there are modular routers there.
- Test-service media deletion builds filesystem paths from stored URLs and contains repeated references to task media paths while processing section/question images. Inspect carefully before altering test deletion.
- Test-service test deletion initiates comment deletion asynchronously and then proceeds with question/test deletion. Verify failure/ordering semantics.
- Frontend `AuthApi.jsx` refresh interceptor should be reviewed for the refresh URL, failed-request replay, queue processing, and error handling before relying on auto-refresh.
- `frontend/src/routes/routes.jsx` imports `HistoryView.js`, while the listed implementation is `HistoryView.tsx`; verify the bundler resolves this import on the supported environment.
- Frontend `src/App.jsx` and admin `src/App.tsx` are Vite starter screens; their `main` files render route components instead. They may be unused starter artifacts, but confirm references before removal.
- `HistoryView` requests the test-specific submit history and the detail route from browser-provided state. Verify behavior after direct navigation/reload and on empty history.
- Comment UI and API assumptions about `userId` shape should be checked against user-service responses. Inspect authorization/ownership before exposing mutation routes.
- Essay validation rejects fewer than 25 words, but prompt text says under 150 words is short feedback. Align UX/requirements if this difference is unintended.
- `grading-service` catches broad errors and returns a success-shaped empty grading result from its AI handler; examine error semantics before changing submission behavior.
- `submit_service` calls AI while constructing essay answers. Verify API model availability, response mapping, latency/timeouts, and behavior on AI failure.
- `submit_service` has Redis declared but the root Compose has no Redis container. Confirm if the dependency is still required.
- Check request/response field naming carefully across React, gateway, Spring DTOs, and Nest DTOs; this codebase mixes camelCase and snake_case and response wrappers differ by service.

### Redundant or generated folders/files

Potentially removable/generated after verifying repository policy and references:

- `gateway-service/.venv/`, Python `__pycache__/`, `*.pyc`: local interpreter environment/cache. Recreate from requirements; do not commit.
- `user-service/target/`, `submit_service/target/`, and any other Maven `target/`: generated build output, not source. Do not edit by hand.
- Node `node_modules/`, Nest/Vite `dist/`, coverage output: generated and reinstallable from package manifests/lockfiles.
- `frontend/src/App.jsx`, `frontend/src/assets/react.svg` and starter Vite assets, and `fe-admin/src/App.tsx`/starter assets appear unused by the current route-based entrypoints. Confirm import/reference history before deleting.
- `submit_service/docker-compose.yml` is likely stale/inconsistent with root Compose. Reconcile or mark it clearly rather than running both.
- `grading-service/app/services/prompts.py` appears separate from the prompt actually embedded in `AIHandler`; check for references before consolidating.

Do not classify these as disposable without review:

- `mysql_data_user/` and `mysql_data_submit/` contain persistent databases, including data and key/certificate files managed by MySQL.
- `test-service/uploads/` stores runtime media. Keep or back it up.
- `public/`, source assets, package lockfiles, Maven wrappers/config, and application source are legitimate project inputs.
- Do not delete `target/` merely because it exists if a deployment workflow intentionally consumes it; check Dockerfile/build process first. The current service Dockerfiles generally build artifacts inside Docker.

### Documentation and test readiness

- Several READMEs are generic Nest/Vite starter text or describe stale/incomplete setup. Update the service-specific README when behavior/config changes.
- `user-service/README.md` documents API paths but its prose is incomplete; validate endpoints against controllers.
- Root Compose is the best summary of intended deployment topology, but its embedded secret values, service URL overrides, and build-time frontend configuration need correction before relying on it.
- Package manifests declare Jest tests for Nest services and Maven tests for Java services. Discover actual test coverage and test prerequisites before selecting checks; no test/build was run for this documentation task.

## Working conventions for future agents

- Use the repository's existing stack and code conventions within each service; avoid moving logic across service boundaries without an explicit architectural reason.
- Treat test/question IDs, task indexes, question types (`choice`, `fill`, `essay`), answer payload shapes, submit `kind` (`practice`/`exam`), and test type (`reading`/`listening`/`writing`) as cross-service contracts.
- A change to a URL or DTO may require synchronized edits to UI, gateway, backend, and documentation. Trace the full path before editing.
- Use local environment files for developer configuration, keep them out of source control, and provide placeholders/examples rather than working credentials.
- Avoid changing persistent schemas without considering existing MongoDB documents/MySQL data and migration/backward compatibility.
- Do not infer that an endpoint is protected merely because a frontend checks a token; confirm backend guards/security configuration.
