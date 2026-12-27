# Funeral OS v1 — Production Build (copy 3)

A funeral-home operations platform ("Funeral OS") in a production-oriented layout: a Rust back end, a web front end, and Docker-based infrastructure, with the stack decision and a production checklist documented.

## What's inside

- `backend/` — Rust service (`Cargo.toml`, migrations, `src/`), with a Dockerfile.
- `frontend/` — web front end (`app/`, `package.json`, Tailwind configuration), with a Dockerfile.
- `infra/` — Docker Compose files for the full stack.
- `docs/STACK_DECISION.md` — the recorded stack decision.
- `docs/PRODUCTION_CHECKLIST.md` — the production readiness checklist.

## Tech

Rust, TypeScript/web front end with Tailwind CSS, Docker Compose.

## Status

Duplicate snapshot of `funeral-os-v1-production` with the same structure.

Production-structured build. Duplicate-numbered files (e.g. `Cargo_1.toml`, `Dockerfile_1`) are alternate copies kept in the repo.
