# Developing Batey

Use Nix for the Rust, Node.js, Python, SQLite, and test toolchains.
Batey uses the Agent Client Protocol (ACP) for communication with local agents.
Read [AGENTS.md](https://github.com/JuanDelPueblo/batey/blob/master/AGENTS.md) before making a
change.
For documentation changes, follow [`docs/STYLE_GUIDE.md`](https://github.com/JuanDelPueblo/batey/blob/master/docs/STYLE_GUIDE.md).

## Set up the repository

Clone the repository and enter the development environment:

```sh
git clone https://github.com/JuanDelPueblo/batey.git
cd batey
direnv allow
```

If you do not use direnv, enter the environment with:

```sh
nix develop
```

The development shell includes Rust and Cargo tools, `cargo-nextest`, Node.js 22, Python, Git,
SQLite, direnv, and frontend build tools.
Keep machine-specific settings in `.envrc.local`.
Do not commit that file.

## Repository structure

```plaintext
backend/src/acp/       ACP transport, process protocol, and callbacks
backend/src/auth/      Agent sign-in and terminal authentication flows
backend/src/agents/    Agent catalog, Registry, and installed definitions
backend/src/service/   HubService application operations
backend/src/session/   Chat process and turn lifecycle
backend/src/store/     SQLite persistence and migrations
backend/src/web/       Axum routes and static serving
backend/fake/          In-memory REST and WebSocket backend for frontend work
frontend/src/app/      Angular application, state, routes, and components
tests/                 Backend integration tests and fake ACP process
docs/                  Repository documentation
nix/                   Packaging, NixOS module, OCI image, and verification
```

Keep user-visible operations in `HubService`.
HTTP handlers adapt those operations and do not duplicate business rules.
Keep ACP and process behavior in the ACP and session layers.

## Frontend development

The fake backend serves the REST and WebSocket surface from memory.
The fake backend needs no Rust build, real ACP agent, or real filesystem access.
Run the frontend development server from the repository root:

```sh
cd frontend
npm ci
npm run dev
```

The `npm run dev` script starts `backend/fake/server.mjs` and the Angular development server.
Open `http://localhost:4200`.
The Angular proxy sends `/api` and `/ws` traffic to the fake backend at `127.0.0.1:8765`.

The fake backend resets on restart.
The fake backend has no persistence, authentication, real filesystem access, or real agent process.
Use the Rust backend and integration tests for those behaviors.
Run only the fake backend with:

```sh
npm run fake-backend
```

Run frontend tests and the production frontend build from `frontend/`:

```sh
npm test
npm run build
```

## Backend development

The Rust binary starts in `backend/src/main.rs`.
The library entry point is `backend/src/lib.rs`.
The backend test suite uses Cargo.
The `tests/` directory contains integration coverage and the fake ACP process at
`tests/fake_acp.py`.

Run a focused test by passing a test-name filter to `cargo test`.
Run all backend targets with:

```sh
cargo test --all-targets
```

Run the project test runner with:

```sh
cargo nextest run
```

## Formatting, linting, and verification

Check backend formatting, linting, and tests with:

```sh
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo nextest run
```

Run the canonical source-level check from the repository root:

```sh
nix run .#verify
```

The verification command checks Rust formatting, Clippy, Rust tests, frontend dependencies,
frontend tests, the frontend production build, and fake-backend tests.
The command runs `npm ci --prefix frontend` before the frontend checks.

Run focused checks while you work.
Run `nix run .#verify` before a normal implementation handoff.
Do not weaken tests to make an implementation pass.

## Production build

Build the complete application with:

```sh
nix build .#batey
```

The build compiles the Angular frontend, stages production assets into `static/`, and embeds
those assets in the Rust binary.
The build verifies packaging and release output.
The build does not run the Rust test suite.
Use `nix run .#verify` for source-level verification.

Build the OCI image with:

```sh
nix build .#batey-oci
```

The output is an image archive for `docker load` or `podman load`.
The `nix/load-local-image.sh` helper loads the archive and prepares local Compose state.

## Documentation changes

Keep the wiki pages focused:

- [Home](https://github.com/JuanDelPueblo/batey/wiki) provides the table of contents.
- [Installation](https://github.com/JuanDelPueblo/batey/wiki/Installation) covers deployment and persistence.
- [Configuration](https://github.com/JuanDelPueblo/batey/wiki/Configuration) provides the operator reference.
- [Features](https://github.com/JuanDelPueblo/batey/wiki/Features) describes completed user-facing behavior.

Keep one canonical explanation for each topic.
Use exact names from the current source.
Do not document roadmap behavior as available.
Check every command and wiki link before committing.

The wiki is a nested Git repository.
Commit wiki changes from `batey.wiki/`.
Do not stage the nested repository from the parent Batey checkout.
