# Ayamil AI Prototype

![Stack](https://img.shields.io/badge/Stack-FastAPI%20%2F%20HTML-0552df?style=flat-square) ![Project type](https://img.shields.io/badge/Project%20type-API%20prototype-0f3cb0?style=flat-square)

[Walkthrough](#step-by-step-walkthrough) · [Project map](#project-map) · [Scope](#scope-and-limitations)

---

An experimental FastAPI backend and browser interface for business chat. This is a source prototype, not a live or verified production service.

## Repository map

- `backend/`: application sources and Docker build definition.
- `frontend/`: static landing, sign-in, sign-up, and chat pages, plus CSS and browser scripts.
- `requirements.txt`: Python dependencies.
- `main.py`: top-level API code; check the package layout before choosing an entry point.

Use synthetic business and user data during development. Review configuration and authentication before deployment; no production setup is implied here.


## Step-by-step walkthrough

1. Read `requirements.txt` and `backend/Dockerfile` to identify the build context and service dependencies.
2. Inspect `backend/app/` and compare it with the root `main.py` before choosing an import path; they are separate locations.
3. Set up a local environment with dummy configuration and data only.
4. Open `frontend/index.html` to inspect the landing page and the mock sign-in, sign-up and chat screens. Do not enter real credentials into an unverified deployment.
5. Before testing API behavior, verify the active package entry point and local configuration against the backend build file.

## Project map

| Path | Role |
| --- | --- |
| `backend/` | Backend package and container build definition |
| `frontend/` | Browser pages, CSS and JavaScript |
| `requirements.txt` | Python dependency declarations |
| `main.py` | Root API source reference |

## Scope and limitations

> [!NOTE]
> The code is an experiment. It has not been verified as a live public chat service.
