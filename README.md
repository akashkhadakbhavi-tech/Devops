# Devops

A small Flask application used for DevOps practice. It exposes a home page, a Jenkins test endpoint and a health endpoint.

## Requirements

- Python 3.x
- The packages pinned in `requirements.txt` (Flask 3.1.1)

## Installation

```bash
git clone https://github.com/akashkhadakbhavi-tech/Devops.git
cd Devops
python -m venv .venv
# macOS / Linux
source .venv/bin/activate
# Windows (PowerShell)
# .venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

## Run

```bash
python app.py
```

The app listens on `0.0.0.0:5000` (development server).

## Usage

| Endpoint | Response |
| --- | --- |
| `GET /` | `Hello! Flask application is running successfully.` |
| `GET /test` | `Jenkins Flask test PASSED` |
| `GET /health` | JSON with `status: UP` and a health message |

For example:

```bash
curl http://127.0.0.1:5000/health
```
