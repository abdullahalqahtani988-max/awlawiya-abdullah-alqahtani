# Awlawiya | Ticket Priority Service

Trainee: Abdullah Al-Qahtani · Branch: `workshop/abdullah`

## What this service does

A small FastAPI service for a **fictional** support team. It receives one synthetic support ticket and returns a suggested priority.

- **Input:** `hours_open` (number, 0–720), `followups` (whole number, 0–30), `service_interrupted` (JSON boolean). All three fields are required, and extra fields are rejected.
- **Output:** `priority` (`normal` or `high`), `score` (0–1) and `model_version`.
- **Decision rule:** `score >= 0.5` → `high`, otherwise `normal`.

The model is a ready-made logistic regression file (`model/priority.json`, version `synthetic-lr-v1`) fitted on 400 synthetic examples. It is not retrained in this workshop, and the score is not calibrated confidence.

The service does **not** connect to a real ticketing system. It never assigns, closes or contacts real tickets; a support agent makes the final decision.

## How to reproduce

**Day 1 (Colab):** open `notebooks/Awlawiya.ipynb`, run Setup, then the cells D1.A → D1.C. Expected result: `8 passed`.

**Full run (after Day 3):**

1. Open [the notebook after merge](https://github.com/abdullahalqahtani988-max/awlawiya-abdullah-alqahtani/blob/main/notebooks/Awlawiya.ipynb).
2. Open the [green Stage 3 Actions run](https://github.com/abdullahalqahtani988-max/awlawiya-abdullah-alqahtani/actions/runs/49502140599) and download/extract `awlawiya-stage-3`.
3. From the extracted folder, with Docker Compose available, run:

```sh
docker compose up --build --wait api
docker compose run --rm --no-deps smoke
docker compose down -v
```

To run the smoke check from the host after `docker compose up --build --wait api`, pass the host port: `python scripts/smoke.py http://127.0.0.1:8081`. The script's default `http://127.0.0.1:8000` is the container-internal address used by the Compose healthcheck and the staging job.

If Docker is not available locally, the linked hosted run is the execution record.

## API contract

| Method and route | Meaning |
|---|---|
| `GET /health` | The API process is running (`200` even when the model is unavailable). |
| `GET /ready` | The model is loaded; otherwise `503`. |
| `POST /v1/predict` | Validates and scores a ticket. Invalid input → `422`; valid request with no usable model → `503`. |
| `GET /openapi.json` | Machine-readable description of the contract. |

Example request: `{"hours_open":2,"followups":0,"service_interrupted":false}`

Observed result (Day 1, D1.C cell in my Colab notebook):

```text
8 passed
200 {'priority': 'normal', 'score': 0.004084, 'model_version': 'synthetic-lr-v1'}
422 invalid followups
503 model unavailable
```

My added test: `followups: 0.5` is rejected with `422`.

## Evidence log

| Day | Evidence | Link |
|---|---|---|
| Day 1 | Actions run for commit `517de2c` — Install and test: `8 passed` | [Run #4](https://github.com/abdullahalqahtani988-max/awlawiya-abdullah-alqahtani/actions/runs/49091508988) |
| Day 2 | Compose run: HTTP smoke result, port, image title | [Run #7](https://github.com/abdullahalqahtani988-max/awlawiya-abdullah-alqahtani/actions/runs/49241299053) — commit `3cc8e60`: 13 passed; smoke normal/high/422 PASS; 127.0.0.1:8081 and OCI title PASS |
| Day 3 | Reviewed PR | [PR #1](https://github.com/abdullahalqahtani988-max/awlawiya-abdullah-alqahtani/pull/1) — review by Mohammed (simulated reviewer) and my response; merged into `main` |
| Day 3 | Red run / green run after the fix | [Run #12 red](https://github.com/abdullahalqahtani988-max/awlawiya-abdullah-alqahtani/actions/runs/49498781979) (`score > 0.5`, `test_threshold_boundary` failed) / [Run #14](https://github.com/abdullahalqahtani988-max/awlawiya-abdullah-alqahtani/actions/runs/49499086342) (Install and test green after restoring `score >= 0.5`); fully green after review: [Run #20](https://github.com/abdullahalqahtani988-max/awlawiya-abdullah-alqahtani/actions/runs/49501162574) |
| Day 3 | Release, staging run, image digest | [Release v1.0.0](https://github.com/abdullahalqahtani988-max/awlawiya-abdullah-alqahtani/releases/tag/v1.0.0) / [staging job: HTTP acceptance passed](https://github.com/abdullahalqahtani988-max/awlawiya-abdullah-alqahtani/actions/runs/49502140599/job/152416174655) / `ghcr.io/abdullahalqahtani988-max/awlawiya-abdullah-alqahtani@sha256:762122cc93e003fd3801d93990fe88af460b397d7c58de8833c5f3061a486710` (publish succeeded on re-run attempt 2; attempt 1 was denied by the registry) |
| Final | Last verified commit on `main` | `4f88687` (merge of PR #1, released as v1.0.0; [Run #22 on main](https://github.com/abdullahalqahtani988-max/awlawiya-abdullah-alqahtani/actions/runs/49501866464)) |

## Architecture, decision and limitation

See [ARCHITECTURE.md](ARCHITECTURE.md) (started on Day 2).

- **Engineering decision:** `followups` is a strict integer, so `0.5` returns `422`, while `hours_open` can be fractional.
- **Limitation:** the tests check the service's behaviour on fixed synthetic cases; they do not measure the model's accuracy or fairness on real tickets.

## Training-program attribution

This project was completed for the **Software Engineering Practices for AI Systems** workshop (Awlawiya), a three-day program delivered by **SDAIA Academy**. Session: **December 2026**.

Training-program reference: [SDAIA Academy on GitHub](https://github.com/SDAIAAcademy).
