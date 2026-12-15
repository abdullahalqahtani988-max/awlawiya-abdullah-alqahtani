# Architecture | Awlawiya

Trainee: Abdullah Al-Qahtani · Branch: `workshop/abdullah`

Status: **Day 3 (complete)** — runtime, container and verification views are done. The delivery part (PR, release, image digest, staging) was completed on Day 3.

## Two views of the project

**1. Repository (source of truth)** — what I edit and commit:

```text
awlawiya-abdullah-alqahtani/
├── README.md
├── ARCHITECTURE.md
├── notebooks/Awlawiya.ipynb      # all project code lives in marked cells
├── tools/materialize.py          # turns the marked cells into real files
└── .github/workflows/workshop.yml
```

**2. Generated artifact** — what Actions builds from the notebook (`awlawiya-stage-2`):

```text
awlawiya-stage-2/
├── app/                 # API, domain rule, model adapter, settings
├── model/priority.json  # synthetic model parameters and version
├── tests/               # unit, HTTP and model-behaviour tests
├── scripts/smoke.py     # real HTTP readiness / acceptance check
├── requirements.txt / requirements-dev.txt
├── Dockerfile
├── .dockerignore / .env.example
└── compose.yaml
```

I do not copy the generated files back into the repository; the notebook is the only source.

## Runtime request flow (Day 2)

```mermaid
flowchart LR
  Client["Client on the same machine"] -->|"127.0.0.1:8081 (host port)"| Map["Compose port mapping"]
  Map -->|"8000 (container port)"| API["FastAPI: validate input"]
  Smoke["smoke container"] -->|"http://api:8000 (Compose network)"| API
  API --> UseCase["Use case: score >= 0.5 is high"]
  UseCase --> Model["Model adapter: logistic score"]
  Config["Settings: MODEL_PATH"] --> Model
  Weights["model/priority.json (synthetic-lr-v1)"] --> Model
  UseCase --> API
  API --> Response["priority, score, model_version"]
```

| Port | Where | Why |
|---|---|---|
| `8081` | Host, bound to `127.0.0.1` | Default host port (`${API_PORT:-8081}`); only the same machine can reach it. |
| `8000` | Inside the container | uvicorn listens here; the smoke container calls `http://api:8000`. Unchanged. |

Response codes: invalid input → `422`; valid input but no loaded model → `503`; otherwise `200`.

## Container startup and readiness

1. The image is `python:3.12-slim` with only runtime files (`app/`, `model/`, `scripts/smoke.py`, `requirements.txt`). Tests and dev tools are excluded by `.dockerignore`.
2. The service runs as a non-root user (`USER 10001:10001`). The image carries the OCI label `org.opencontainers.image.title="Awlawiya priority service"`.
3. At startup the app loads the model in its lifespan. If loading fails, the app still runs: `/health` = 200, `/ready` = 503.
4. Compose healthcheck: `smoke.py --ready-only` every 2 s, up to 20 retries, checks `/ready` = 200.
5. The `smoke` service has `depends_on: condition: service_healthy`, so it starts only after the model is loaded. It then checks `/health`, a normal ticket, a high ticket and an invalid request (422).

## Build and verification flow

```text
Colab: File → Save a copy in GitHub
  → commit on workshop/abdullah
  → Actions: materialize project from the notebook
  → install requirements-dev.txt and run pytest
  → docker compose up --build --wait api
  → smoke container: normal, high, invalid request = 422
  → verify host port 127.0.0.1:8081 and the image title
  → upload artifact awlawiya-stage-2
```

Day 3 delivery (done): reviewed PR to my own `main` → release tag `vX.Y.Z` → image pushed to GHCR with a digest → fresh staging job pulls that digest and checks HTTP.

## Decisions

- **Separation:** validation (FastAPI/Pydantic), the priority rule (`domain.py`), model loading (`model_adapter.py`) and settings (`settings.py`) are separate. So the threshold unit test uses a dummy model and needs neither FastAPI nor Docker, and changing the model path only needs `MODEL_PATH`.
- **Failure behaviour:** *alive* (`/health`) means the process runs; *ready* (`/ready`) means the model is loaded. With a missing or corrupt model file the app is alive but not ready, and `/v1/predict` returns 503 instead of a wrong answer.
- **Reproducibility:** each result is traced by the commit SHA, the Actions run, the artifact, and the model version (`synthetic-lr-v1`). Release `v1.0.0` (commit `4f88687`) was published as `ghcr.io/abdullahalqahtani988-max/awlawiya-abdullah-alqahtani@sha256:762122cc93e003fd3801d93990fe88af460b397d7c58de8833c5f3061a486710`, and the staging job pulled that exact digest and passed HTTP acceptance.
- **Limit:** the tests use fixed synthetic tickets. They prove the contract and the container behaviour, not the model's accuracy or fairness on real tickets, and not production load or security.

## Day 3 evidence

- Reviewed [PR #1](https://github.com/abdullahalqahtani988-max/awlawiya-abdullah-alqahtani/pull/1): review by Mohammed (simulated reviewer), response, merged into `main` as `4f88687`.
- Controlled regression: [Run #12](https://github.com/abdullahalqahtani988-max/awlawiya-abdullah-alqahtani/actions/runs/49498781979) red (`score > 0.5`), [Run #14](https://github.com/abdullahalqahtani988-max/awlawiya-abdullah-alqahtani/actions/runs/49499086342) Install and test green after the fix, [Run #20](https://github.com/abdullahalqahtani988-max/awlawiya-abdullah-alqahtani/actions/runs/49501162574) fully green.
- Release [v1.0.0](https://github.com/abdullahalqahtani988-max/awlawiya-abdullah-alqahtani/releases/tag/v1.0.0): [Run #23](https://github.com/abdullahalqahtani988-max/awlawiya-abdullah-alqahtani/actions/runs/49502140599) published the image (attempt 2; attempt 1 was denied by the registry) and the [staging job](https://github.com/abdullahalqahtani988-max/awlawiya-abdullah-alqahtani/actions/runs/49502140599/job/152416174655) passed HTTP acceptance.

## Day 2 evidence

- Commit `3cc8e60` — [Actions run #7](https://github.com/abdullahalqahtani988-max/awlawiya-abdullah-alqahtani/actions/runs/49241299053): `13 passed`, `PASS prediction=normal`, `PASS prediction=high`, `PASS invalid request=422`, `PASS host address=127.0.0.1:8081`, `PASS OCI title=Awlawiya priority service`.
