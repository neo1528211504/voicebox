# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is a local-first voice synthesis studio (FastAPI backend + React frontends). The monorepo contains:

| Directory | Role | Stack |
|-----------|------|-------|
| `backend/` | TTS/STT inference server | Python 3.12, FastAPI, PyTorch, SQLite |
| `app/` | Shared React UI library | React 18, TypeScript, Tailwind, Zustand |
| `web/` | Browser deployment of the UI | Vite wrapping `app/` |
| `tauri/` | Desktop app shell (requires Rust) | Tauri v2 |
| `landing/` | Marketing site | Next.js |
| `docs/` | Documentation site | Fumadocs (Next.js) |

### Prerequisites

System packages required beyond what the update script installs:

- `python3.12-venv`, `python3.12-dev`, `libstdc++-14-dev` (needed for native Python package builds)
- `just` command runner: `curl --proto '=https' --tlsv1.2 -sSf https://just.systems/install.sh | sudo bash -s -- --to /usr/local/bin`
- `bun` JS runtime: `curl -fsSL https://bun.sh/install | bash` (adds to `~/.bun/bin`)

### Running services

See `justfile` for all commands (`just --list`). Key dev commands:

- **Backend only:** `just dev-backend` (uvicorn on port 17493)
- **Backend + Web UI:** `just dev-web` (backend + Vite on port 5173)
- **Backend + Desktop:** `just dev` (backend + Tauri, requires Rust)

For Cloud Agents without Rust, use `just dev-web` or start services separately:
```bash
backend/venv/bin/uvicorn backend.main:app --reload --port 17493  # backend
cd web && bun run dev                                              # frontend
```

### Lint and tests

- **JS/TS lint:** `bun run check` (Biome) — note: codebase has pre-existing Biome warnings
- **Python lint:** `just check-python` (Ruff) — note: codebase has pre-existing Ruff style issues (`just fix-python` to auto-fix)
- **Python tests:** `just test` — 2 test files (`test_progress.py`, `test_profile_duplicate_names.py`) have pre-existing import errors; remaining 22 tests pass
- **Web build:** `just build-web` has pre-existing TypeScript strict errors; the Vite dev server works fine

### Gotchas

- The Python venv is at `backend/venv/`. Activate it or prefix commands with `backend/venv/bin/`.
- `bun` binary is at `~/.bun/bin/bun` — ensure `PATH` includes `$HOME/.bun/bin`.
- Tauri desktop builds require Rust toolchain + Tauri prerequisites — skip for backend/web-only work.
- ML models auto-download from HuggingFace on first use (several GB). CPU-only inference works but is slow.
- The SQLite database auto-initializes on first backend startup in the `data/` directory.
