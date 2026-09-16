# Developing Batey

Batey uses Nix for its Rust, Node.js, Python, SQLite, and test tooling. Read [AGENTS.md](https://github.com/JuanDelPueblo/batey/blob/master/AGENTS.md) before making a change; it defines the repository’s architecture and change boundaries. For documentation work, also follow [`docs/STYLE_GUIDE.md`](https://github.com/JuanDelPueblo/batey/blob/master/docs/STYLE_GUIDE.md).

## Set up the repository

```sh
git clone https://github.com/JuanDelPueblo/batey.git
cd batey
direnv allow
```

If you are not using direnv, enter the same environment explicitly:

```sh
nix develop
```

The development shell provides Rust and Cargo tools, `cargo-nextest`, Node.js 22, Python, Git, SQLite, direnv, and the frontend build tools. Keep `.envrc.local` for machine-specific settings; it is not committed.

## Repository structure

```text
backend/src/acp/       ACP transport, process protocol, and callbacks
backend/src/auth/      Agent sign-in and terminal authentication flows
backend/src/agents/    Agent catalog, Registry, and installed definitions
backend/src/service/   HubService application operations
backend/src/session/   Chat process and turn lifecycle
backend/src/store/     SQLite persistence and migrations
backend/src/web/       Axum routes and static serving
backend/fake/          In-memory REST/WebSocket backend for frontend work
frontend/src/app/      Angular application, state, routes, and components
tests/                 Backend integration tests and fake ACP process
docs/                  Repository documentation
nix/                   Packaging, NixOS module, OCI image, and verification
```

`HubService` is the shared home for user-visible operations. HTTP handlers adapt it; they should not duplicate business rules. ACP and process behavior stays in the ACP and session layers.

## Frontend development

The fake backend serves the REST and WebSocket surface from memory. It needs no Rust build, no real ACP agent, and no access to the real filesystem. From the repository root:

```sh
cd frontend
npm ci
npm run dev
```

`npm run dev` starts both `backend/fake/server.mjs` and Angular’s development server. Open `http://localhost:4200`. The Angular proxy sends `/api` and `/ws` traffic to the fake backend on `127.0.0.1:8765`.

The fake backend resets on restart and has no persistence, authentication, real filesystem access, or real agent process. Use the Rust backend and integration tests for those behaviors. To run only the fake backend:

```sh
npm run fake-backend
```

Run frontend tests and the production frontend build from `frontend/`:

```sh
npm test
npm run build
```

## Backend development

The Rust binary is in `backend/src/main.rs`; the library surface is exported from `backend/src/lib.rs`. During iteration, use focused tests where possible. The backend test suite uses Cargo’s test harness and `tests/` contains integration coverage, including the fake ACP process at `tests/fake_acp.py`.

```sh
cargo test --all-targets
```

The faster project-standard runner is:

```sh
cargo nextest run
```

## Formatting, linting, and verification

Before submitting a backend change, run:

```sh
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo nextest run
```

The canonical source-level check runs from the repository root and supplies its own Nix tools, so it does not require an active `nix develop` shell:

```sh
nix run .#verify
```

It checks Rust formatting, Clippy, Rust tests, frontend dependencies, frontend tests, the frontend production build, and fake-backend tests. It runs `npm ci --prefix frontend` before the frontend stages.

Use the narrowest relevant check while iterating, then run `nix run .#verify` before a normal implementation handoff. Do not weaken a test to make an implementation pass.

## Production build

The authoritative complete application build is:

```sh
nix build .#batey
```

It builds the Angular frontend, stages its production assets into `static/`, and compiles the Rust binary with those assets embedded. It is packaging and release verification; it does not rerun the Rust test suite. Use `nix run .#verify` for source-level verification.

The OCI image is a separate flake output:

```sh
nix build .#batey-oci
```

The output is an image archive suitable for `docker load` or `podman load`. The local Compose helper in `nix/load-local-image.sh` performs that loading and prepares the disposable Compose state.

## Documentation changes

The five pages in the separate `batey.wiki` repository are the user and contributor documentation set:

- [Home](Home.md) is the table of contents.
- [Installation](Installation.md) covers deployment and persistence.
- [Configuration](Configuration.md) is the operator reference.
- [Features](Features.md) describes completed user-facing behavior.
- [Developing](Developing.md) covers contributor setup and verification.

Keep one canonical explanation for each topic, use exact names from the current source, and do not document roadmap behavior as available. Check every command and wiki link before committing. The wiki is a nested Git repository; commit wiki changes from `batey.wiki/` and do not stage the nested repository from the parent Batey checkout.
