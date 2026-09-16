# Installation

Batey is a single Rust binary with the production Angular frontend embedded in it. Choose the deployment that fits the machine where your ACP agents and project directories live.

## Before you expose Batey

Batey binds to `127.0.0.1` by default. It does not provide a user account or login screen in the normal CLI deployment. Before making Batey reachable from another machine, put it behind an authenticated HTTPS reverse proxy and keep the Batey listener private to that proxy or to a trusted network.

Binding to `0.0.0.0` or publishing a container port is not authentication. `--public-origin` tells Batey the external browser origin; it does not add access control. See [Configuration](Configuration.md#server-and-project-roots) for the networking settings.

## Docker and Compose

### Planned GHCR image

The expected published image name is:

```text
ghcr.io/juandelpueblo/batey:latest
```

This is a temporary placeholder. The image is planned and may not exist yet, so pulling it can fail until GHCR publishing is enabled.

Once it is published, the intended `docker run` shape is:

```sh
docker run --rm \
  --publish 127.0.0.1:8765:8765 \
  --volume batey-data:/data \
  --volume "$PWD/projects:/projects" \
  ghcr.io/juandelpueblo/batey:latest
```

The intended Compose shape is:

```yaml
services:
  batey:
    image: ghcr.io/juandelpueblo/batey:latest
    ports:
      - "127.0.0.1:8765:8765"
    volumes:
      - batey-data:/data
      - "${BATEY_PROJECT_ROOT:-./projects}:/projects"

volumes:
  batey-data:
```

`/data` holds Batey’s persistent database, state, configuration, Registry cache, installed agents, and agent authentication home. Keep it on a named volume or a persistent host directory. `/projects` must contain the directories you want to add as Batey projects.

The image runs as the unprivileged user with UID `65534`. A host bind mount for `/data` or `/projects` must be writable and searchable by that user. A named data volume gets the image’s prepared ownership automatically.

### Test the local OCI image with Compose

The checked-in `compose.yml` uses a locally built image named `batey:local`; it does not pull the planned GHCR image. From the Batey repository root, run:

```sh
nix/load-local-image.sh
docker compose up -d
```

`nix/load-local-image.sh` builds `.#batey-oci`, loads the versioned image into Docker or Podman, tags it as `batey:local`, creates `.batey-docker/data` and `.batey-docker/projects`, and writes the numeric `BATEY_UID` and `BATEY_GID` needed by `compose.yml` to the ignored root `.env` file. `compose.yml` uses those values for the container user so bind-mounted project files are owned by the host user. Docker is selected when both Docker and Podman are installed.

Open `http://localhost:8765` after the container starts. Inspect or stop it with:

```sh
docker compose logs -f
docker compose down
```

To use a host project directory instead of the disposable default, set the Compose interpolation variable before starting the service:

```sh
BATEY_PROJECT_ROOT="$PWD/my-projects" docker compose up -d
```

Here `BATEY_PROJECT_ROOT` is a Compose variable that selects the host side of the `/projects` mount. It is not Batey’s `BATEY_PROJECT_ROOTS` application setting. Podman users can use `podman compose` when their installation provides Compose compatibility.

The local Compose workflow stores all Batey state under `.batey-docker/data` and does not use the host XDG directories. Removing `.batey-docker` resets this disposable instance.

### Container runtime requirements

The Nix-built image includes the generic runtime surface Batey needs for common deployments: `bash`, `coreutils`, `git`, `openssh`, `direnv`, Node.js, `uv`, and CA certificates. It also includes foreign-ELF compatibility for ordinary Linux binaries installed from ACP Registry distributions. The image does not include the Nix CLI, so a project `.envrc` that uses `use flake` needs Nix supplied separately or a different deployment.

It does not include project-specific compiler toolchains or arbitrary ACP agents. An agent command must be in the image, on its `PATH`, or supplied by a mounted environment. Registry `npx` agents need Node.js and Registry `uvx` agents need `uv`; add or provide anything else the agent itself requires. A project’s toolchain should normally come from its own project environment.

The image starts Batey with these defaults:

- bind address `0.0.0.0` inside the container;
- port `8765`;
- data directory `/data`;
- state directory `/data/state`;
- configuration directory `/data/config`;
- project root `/projects`;
- `HOME=/data`.

Agent authentication happens inside the container. Keep `/data` persistent or authentication and agent configuration may disappear when the container is replaced. Some providers need headless authentication: matching Codex authentication probes use `NO_BROWSER=1`, and matching GitHub Copilot authentication uses `CI=true`. OpenCode can use its terminal method for `opencode auth login`. Antigravity can use `GEMINI_API_KEY`; its interactive browser flow may require forwarding the callback to the machine running the browser.

## Nix package

The flake exposes the canonical package as `batey` and as the default package. A project root is required:

```sh
nix run github:JuanDelPueblo/batey -- --project-root /srv/projects
```

From a local checkout, use:

```sh
nix run . -- --project-root /srv/projects
```

To build the package and run the resulting binary:

```sh
nix build github:JuanDelPueblo/batey#batey
./result/bin/batey --project-root /srv/projects
```

The local equivalent is `nix build .#batey`. The build embeds the production frontend in the binary. Persist the data and state paths described in [Configuration](Configuration.md#paths-and-persistence), or set them explicitly with the corresponding flags or environment variables.

## NixOS service

Batey provides a first-class module through `batey.nixosModules.default`. A minimal flake configuration is:

```nix
{
  inputs.nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
  inputs.batey.url = "github:JuanDelPueblo/batey";

  outputs = { nixpkgs, batey, ... }: {
    nixosConfigurations.server = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux";
      modules = [
        batey.nixosModules.default
        {
          services.batey.enable = true;
          services.batey.projectRoots = [ "/srv/projects" ];
        }
      ];
    };
  };
}
```

Apply the configuration with your normal NixOS workflow, for example:

```sh
sudo nixos-rebuild switch --flake /path/to/your-flake#server
```

The module defaults `services.batey.package` to the exact package from the flake. `services.batey.projectRoots` is required and the service user must be able to read and write every listed root. The module creates a dedicated `batey` user and group by default, starts the service at the multi-user target, restarts it after failures, and places supervised agent processes in the same systemd control group.

The default service-owned locations are:

- `/var/lib/batey/data` for the database, managed worktrees, Registry cache, and installed agents;
- `/var/lib/batey/state` for Batey state and agent-auth flow working data;
- `/var/lib/batey/config` for the configuration directory;
- `/var/lib/batey` as the service user’s persistent `HOME`.

The module creates and owns these Batey directories. It deliberately does not take ownership of project roots. Use `services.batey.dataDir`, `stateDir`, `configDir`, `logDir`, `worktreesDir`, or `database` when you need a different layout. See [Configuration](Configuration.md#nixos-module) for the complete option set, including declarative agents and secret environment files.

Check the service with:

```sh
systemctl status batey
journalctl -u batey -f
```

## Project directories and network exposure

Every deployment needs at least one project-root boundary. Batey only accepts existing project paths inside those boundaries and rejects traversal and symlink escapes. For a standalone binary, repeat `--project-root` or set `BATEY_PROJECT_ROOTS`. For NixOS, use `services.batey.projectRoots`. For a container, mount the host directory at `/projects` and leave the image’s `--project-root /projects` default in place, or provide matching project-root flags yourself.

Keep the listener on `127.0.0.1:8765` for local use. If a reverse proxy is required, bind Batey only to the proxy’s private interface, terminate HTTPS at the proxy, enforce authentication there, and set `--public-origin https://batey.example.com` (or `BATEY_PUBLIC_ORIGIN`) to the external origin. The public origin must match the scheme, host, and port through which browsers reach Batey.
