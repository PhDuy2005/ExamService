# BHP Website — Exam Service

**English** · [Tiếng Việt](README.vi.md)

Exam Service owns the assessment domain: question banks, exam publishing, online attempts, answer snapshots and final grading. For paper exams it accepts a PDF, creates an asynchronous scoring job, receives raw page-level recognition results from Scoring Service, resolves candidate identity through Management Service, then applies the exam's answer keys and scoring rules.

[System architecture and integration documentation](https://github.com/PhDuy2005/DoAn1_BhpWebsite)

## Contents

- [Responsibilities and workflows](#responsibilities-and-workflows)
- [Technology and prerequisites](#technology-and-prerequisites)
- [Run with the integration repository](#run-with-the-integration-repository)
- [Standalone development](#standalone-development)
- [Configuration and upload limits](#configuration-and-upload-limits)
- [API highlights](#api-highlights)
- [Build and CI](#build-and-ci)

## Responsibilities and workflows

- Manage MCQ, TFQ and SAQ questions, reusable groups, exam publication and attempt availability.
- Snapshot exam questions and scores for attempts; record answer history, submission and scheduled auto-submission.
- Generate printable exam papers and import scanned answers.
- Grade recognized MCQ, TFQ and SAQ answers against Exam Service answer keys. Scoring Service detects marks and returns structured raw answers; it does not decide correctness or the final score.
- Process OMR jobs asynchronously. `POST /api/v1/omr/scoring-jobs` returns `202 Accepted`; poll `GET /api/v1/omr/scoring-jobs/{jobUuid}` for job and per-page results. A job can be `COMPLETED` while one or more page results are `FAILED`; inspect `completedCount`, `failedCount` and `results`.

The worker calls Scoring Service's `ScoringNormalService.ReadOmr` server stream. For each successful page it resolves the student code for the exam's school year, imports the recognized answers and persists the grading result; scoring errors, unresolved students and import errors are stored as failed page results. A transport or worker-level exception fails the job. See [system workflows](https://github.com/PhDuy2005/DoAn1_BhpWebsite#key-workflows) and [Vietnamese workflows](https://github.com/PhDuy2005/DoAn1_BhpWebsite/blob/main/README.vi.md#lu%E1%BB%93ng-nghi%E1%BB%87p-v%E1%BB%A5-ch%C3%ADnh).

## Technology and prerequisites

Java 17 · Spring Boot 4 · Spring Data JPA · Spring Security · MySQL · gRPC / Protocol Buffers · PDFBox · Gradle Wrapper.

For standalone development, install JDK 17 and use the checked-in Gradle Wrapper; provide a MySQL database and the shared Protocol Buffer definitions from the integration repository at `../../proto`. OMR processing additionally requires reachable Management and Scoring gRPC services and a storage path shared with Scoring Service. Configure the exam-paper font path to a font file available on the host. Docker deployment is configured from the integration repository and does not require a local JDK.

## Run with the integration repository

The supported integrated setup keeps service configuration, shared protobuf contracts and storage mounts together:

```bash
git clone --recurse-submodules https://github.com/PhDuy2005/DoAn1_BhpWebsite.git
cd DoAn1_BhpWebsite
cp .env.example .env
# Set local development values in .env before starting services.
docker compose up --build -d
```

See the integration [Docker guide](https://github.com/PhDuy2005/DoAn1_BhpWebsite/blob/main/DOCKER.md) for initialization, readiness checks and shutdown instructions. Access the service API at `http://localhost:8080/swagger-ui.html` when its configured port is available.

## Standalone development

Clone the integration repository with submodules so the shared `proto/` directory and sibling service sources are present. Initialize the `exam_service` MySQL schema using the integration project's database setup, set the required environment variables below, then run from `ExamService/ExamService/`:

```bash
./gradlew bootRun
# Windows PowerShell
./gradlew.bat bootRun
```

For the complete OMR flow, start MySQL, Management Service, Scoring Service and Exam Service with access to the same storage files. A local Gradle build also needs the integration repository's `proto/` files at the relative path expected by `build.gradle.kts`.

## Configuration and upload limits

Set values in the process environment or IDE run configuration. Docker Compose reads the integration repository's root `.env`; standalone Spring Boot does not automatically load that file. Defaults shown in `application.properties` are development conveniences: provide local credentials and a private JWT secret through environment variables. Never use sample or repository fallback credentials outside an isolated development environment.

| Variable | Default or guidance |
| --- | --- |
| `EXAMSERVICE_SERVER_PORT` | `8080` |
| `EXAMSERVICE_DB_URL` | `jdbc:mysql://localhost:3306/exam_service` |
| `EXAMSERVICE_DB_USERNAME`, `EXAMSERVICE_DB_PASSWORD` | Supply local MySQL credentials; aliases `EXAM_DB_USERNAME`, `EXAM_DB_ROOT_PASSWORD` are supported. |
| `EXAMSERVICE_JWT_BASE64_SECRET` or `JWT_SECRET` | Use the same signing secret as Management Service in the integrated development environment. |
| `EXAMSERVICE_STORAGE_ROOT_PATH` | Absolute writable path mounted and shared with Scoring Service. |
| `EXAMSERVICE_EXAM_PAPER_FONT_PATH` | Path to an installed font file; default is Windows-specific. |
| `EXAMSERVICE_MANAGEMENT_SERVICE_HOST`, `EXAMSERVICE_MANAGEMENT_SERVICE_PORT` | `localhost`, `9092` by default. |
| `EXAMSERVICE_SCORING_SERVICE_HOST`, `EXAMSERVICE_SCORING_SERVICE_PORT` | `localhost`, `50051` by default. |
| `EXAMSERVICE_SCORING_SERVICE_TIMEOUT_SECONDS`, `EXAMSERVICE_MANAGEMENT_SERVICE_TIMEOUT_SECONDS` | gRPC deadlines; defaults `90` and `20`. |
| `EXAMSERVICE_MULTIPART_MAX_FILE_SIZE`, `EXAMSERVICE_MULTIPART_MAX_REQUEST_SIZE` | Spring multipart limits; each defaults to `50MB`. |

The OMR scoring-job endpoint accepts PDF files only. In the integration Compose defaults, the Gateway allows `100MB` per file and `110MB` per request, while Exam Service allows `50MB` per file and `50MB` per request. Exam Service is therefore the tighter configured limit on this route; multipart overhead counts toward its request ceiling, so a file at exactly `50MB` may exceed the request cap. A reverse proxy or deployment may impose a lower limit. Multi-page PDFs also require enough processing time and shared storage; no maximum page count is configured here. Confirm deployment limits before uploading large files.

## API highlights

| Method | Path | Notes |
| --- | --- | --- |
| `POST`, `GET` | `/api/v1/exams` | Create and list exams. |
| `GET` | `/api/v1/exams/{examUuid}` | Retrieve an exam. |
| `POST` | `/api/v1/student/exams/{examUuid}/attempts` | Start an online attempt. |
| `POST` | `/api/v1/student/attempts/{attemptUuid}/answers` | Save an answer. |
| `POST` | `/api/v1/student/attempts/{attemptUuid}/submit` | Submit an attempt. |
| `POST` | `/api/v1/omr/scoring-jobs` | Multipart fields: `file` (PDF) and `examUuid`; responds `202 Accepted`. |
| `GET` | `/api/v1/omr/scoring-jobs/{jobUuid}` | Read job status, counts and ordered page results. |

OpenAPI UI is served at `/swagger-ui.html`. Java sources are under `src/main/java/com/DoAn1/examservice/`; the shared OMR contract is in the integration repository at `proto/scoring/v1/scoring_normal.proto`.

## Build and CI

```bash
./gradlew clean build
```

The command above is the repository's CI build command. It was not run while preparing this documentation update. CI checks out the shared protobuf contract, sets up JDK 17 and runs the Gradle build and tests; availability of the integration repository to the CI token is required for the proto checkout.
