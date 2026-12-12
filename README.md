# BHP Website — Exam Service

**English** · [Tiếng Việt](README.vi.md)



Assessment domain service for question management, exam publishing, online attempts and paper-exam scoring. It owns the exam database and final scoring rules, consuming structured OMR results from Scoring Service.

[System architecture and integration documentation](https://github.com/PhDuy2005/DoAn1_BhpWebsite)

## Features

- Question bank: multiple choice (MCQ), true/false (TFQ) and short answer (SAQ).
- Reusable question groups, random selection and question snapshots.
- Exam publishing, availability and attempt limits; answer history, submission and scheduled auto-submission.
- Printable exam papers, OMR import and asynchronous scoring jobs with per-page results.
- Student identity resolution via Management gRPC; raw mark extraction via Scoring gRPC.

## Technology stack

Java 17 · Spring Boot 4.0.6 · Spring Data JPA · Spring Security · MySQL · gRPC · PDFBox · JLaTeXMath · Gradle

## Integrated deployment

Use the [DoAn1_BhpWebsite](https://github.com/PhDuy2005/DoAn1_BhpWebsite) repository for the complete system and shared Docker Compose configuration.

```bash
git clone --recurse-submodules https://github.com/PhDuy2005/DoAn1_BhpWebsite.git
cd DoAn1_BhpWebsite
cp .env.example .env
# Edit development settings before running.
docker compose up --build -d
```

## Local development

The Gradle protobuf source set reads `../../proto` from the parent repository. Clone the integration project with submodules, initialize `exam_service` with the root DB dump, configure the DB, shared storage and JWT, and start Management and Scoring services for the OMR workflow. From `ExamService/ExamService/`, run `./gradlew bootRun` (Windows: `./gradlew.bat bootRun`).

## Configuration

| Variable | Local default / guidance |
| --- | --- |
| `EXAMSERVICE_SERVER_PORT` | 8080 |
| `EXAMSERVICE_DB_URL` | jdbc:mysql://localhost:3306/exam_service |
| `EXAMSERVICE_DB_USERNAME / EXAMSERVICE_DB_PASSWORD` | set locally |
| `EXAMSERVICE_JWT_BASE64_SECRET / JWT_SECRET` | same secret as Management |
| `EXAMSERVICE_STORAGE_ROOT_PATH` | shared writable absolute path |
| `EXAMSERVICE_EXAM_PAPER_FONT_PATH` | existing font file |
| `EXAMSERVICE_MANAGEMENT_SERVICE_HOST / EXAMSERVICE_MANAGEMENT_SERVICE_PORT` | localhost / 9092 |
| `EXAMSERVICE_SCORING_SERVICE_HOST / EXAMSERVICE_SCORING_SERVICE_PORT` | localhost / 50051 |

Set variables in the process environment or your IDE run configuration. Docker Compose reads the root `.env` file; standalone runtimes may not automatically load it.

## API highlights

| Method | Path |
| --- | --- |
| POST / GET | `/api/v1/exams` |
| GET | `/api/v1/exams/{examUuid}` |
| POST | `/api/v1/student/exams/{examUuid}/attempts` |
| POST | `/api/v1/student/attempts/{attemptUuid}/answers` |
| POST | `/api/v1/student/attempts/{attemptUuid}/submit` |
| POST | `/api/v1/omr/scoring-jobs` |
| GET | `/api/v1/omr/scoring-jobs/{jobUuid}` |

Direct API documentation: `http://localhost:8080/swagger-ui.html`. Source is under `src/main/java/com/DoAn1/examservice/`, with controllers, services, repositories, domain types and configuration. See [WORK_SUMMARY.md](WORK_SUMMARY.md) for implementation notes.

## OMR integration

`OmrScoringJobWorker` consumes streamed page results, resolves student identities, calls `OmrService.importOmrData`, records completed/failed page results and updates job status. A completed stream may contain failed pages; job completion alone does not imply every page succeeded. See the [integration diagrams](https://github.com/PhDuy2005/DoAn1_BhpWebsite#key-workflows).

## Build and checks

```bash
./gradlew clean build
```

These commands are configured or derived from the project build/CI setup; they have not been executed as part of this documentation draft.
