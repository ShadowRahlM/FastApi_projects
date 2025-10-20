# FastApi_projects

A small FastAPI example project (personal learning project).

Repository structure

- `fastapi1/` — a Python virtual environment included in the workspace (typically it should be recreated locally instead of committed).
- `myapp/` — contains the FastAPI application source.
  - `myapp/main.py` — main FastAPI app with example endpoints.

Quick overview

This repository contains a toy FastAPI application to experiment with query/path parameters, request bodies and headers.

Endpoints

- `GET /` — simple root endpoint returning {"Hello": "World"}.
- `GET /welcome?name=<name>&age=<age>` — query endpoint that returns a welcome message and the age.
- `GET /greet/{name}?age=<age>` — path + query endpoint that returns a greeting and age.
- `GET /optional_query?name=<name>&age=<age>` — demonstrates optional query parameters with defaults.
- `POST /create` — accepts JSON body `{ "title": "...", "author": "..." }` and echoes it back.
- `GET /headers` — returns select request headers (Accept, Content-Type, User-Agent, Host). Responds with HTTP 201.

Setup (recommended)

1. Create and activate a virtual environment (example uses Python 3.11+):

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt  # if you create one, otherwise install fastapi and uvicorn
```

2. Install dependencies manually if there's no `requirements.txt`:

```bash
pip install fastapi uvicorn
```

Run locally

```bash
uvicorn myapp.main:app --reload
# App available at http://127.0.0.1:8000
```

Try the endpoints

- Visit [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs) for interactive Swagger UI.
- Example: curl the headers endpoint

```bash
curl -i -H "User-Agent: curl/7.0" http://127.0.0.1:8000/headers
```

Notes and next steps

- The `fastapi1/` folder currently contains a virtual environment; consider recreating it locally and adding it to `.gitignore` (already ignored by default in this repo).
- Add a `requirements.txt` to make environment setup reproducible.
- Add tests (pytest) and a simple CI workflow for running them on push.

License

This repository is for personal use and learning. Add a license file if you plan to publish or reuse the code.
