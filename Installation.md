# Installation

Batey is a Rust binary.
The binary embeds the production Angular frontend.
Choose a deployment that keeps Batey close to the Agent Client Protocol (ACP) agents and the
project directories used by those agents.

## Before remote access

By default, Batey listens on `127.0.0.1`.
The normal CLI deployment does not provide a user account or login screen.
Before you allow remote access, place Batey behind an authenticated HTTPS reverse proxy.
Keep the Batey listener private to that proxy or to a trusted network.

Binding to `0.0.0.0` or publishing a container port does not provide authentication.
`--public-origin` tells Batey the external browser origin.
The setting does not provide access control.
See [Configuration](https://github.com/JuanDelPueblo/batey/wiki/Configuration) for networking settings.

## Docker and Compose

### Planned GitHub Container Registry image

The expected GitHub Container Registry (GHCR) image name is:

```plaintext
ghcr.io/juandelpueblo/batey:latest
```

This image is a temporary placeholder.
GHCR publication is planned, and the image may not exist yet.
A pull can fail until GHCR publication is enabled.

After publishing, use this `docker run` pattern:

```sh
docker run --rm \
  --publish 127.0.0.1:8765:8765 \
  --volume batey-data:/data \
  --volume "$PWD/projects:/projects" \
  ghcr.io/juandelpueblo/batey:latest
```

Use this Compose pattern:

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

Keep the `/data` volume persistent.
The `/data` volume stores the database, state, configuration, Registry cache, installed agents,
and agent authentication home.
Mount project directories at `/projects`.

The image runs as the unprivileged user with UID `65534`.
Make bind-mounted `/data` and `/projects` writable and searchable by that user.
A named data volume receives the ownership prepared in the image.

### Run the local OCI image with Compose

The checked-in `compose.yml` uses the local image `batey:local`.
The local Compose setup does not pull the planned GHCR image.
Run these commands from the Batey repository root:

```sh
nix/load-local-image.sh
docker compose up -d
```

The helper builds `.#batey-oci`, loads the image into Docker or Podman, and tags it as
`batey:local`.
The helper creates `.batey-docker/data` and `.batey-docker/projects`.
The helper writes the numeric `BATEY_UID` and `BATEY_GID` values that `compose.yml` uses for
the container user.
The helper selects Docker when Docker is installed.
The helper uses Podman when Docker is not installed.

Open `http://localhost:8765` after the container starts.
Inspect or stop the service with:

```sh
docker compose logs -f
docker compose down
```

To mount a different host project directory, set the Compose interpolation variable:

```sh
BATEY_PROJECT_ROOT="$PWD/my-projects" docker compose up -d
```

`BATEY_PROJECT_ROOT` selects the host side of the `/projects` mount.
`BATEY_PROJECT_ROOT` is not the Batey application setting `BATEY_PROJECT_ROOTS`.
Podman users can use `podman compose` when the installation provides Compose compatibility.

The local Compose workflow stores Batey state under `.batey-docker/data`.
The local Compose workflow does not use host XDG directories.
Removing `.batey-docker` starts a new local instance.

### Container runtime requirements

The Nix-built image includes the generic runtime that common deployments need:
`bash`, `coreutils`, `git`, `openssh`, `direnv`, Node.js, `uv`, and CA certificates.
The image also includes foreign ELF compatibility for ordinary Linux binaries from ACP Registry
distributions.

The image does not include the Nix CLI.
A project `.envrc` that uses `use flake` requires Nix in the container or a different
deployment.

The image does not include project-specific compiler toolchains or arbitrary ACP agents.
Put an agent command in the image, on its `PATH`, or in a mounted environment.
Registry `npx` agents need Node.js.
Registry `uvx` agents need `uv`.
Provide any other runtime that an agent requires.
Keep project toolchains in the project environment when possible.

The image starts Batey with these settings:

- Batey listens on `0.0.0.0` inside the container.
- Batey uses port `8765`.
- Batey stores data in `/data`.
- Batey stores state in `/data/state`.
- Batey stores configuration in `/data/config`.
- Batey uses `/projects` as the project root.
- Batey sets `HOME=/data`.

Run agent authentication inside the container.
Keep `/data` persistent so authentication and agent configuration survive container replacement.
Some providers need headless authentication.
Matching Codex authentication probes use `NO_BROWSER=1`.
Matching GitHub Copilot authentication uses `CI=true`.
OpenCode can use its terminal method with `opencode auth login`.
Antigravity can use `GEMINI_API_KEY`.
The Antigravity interactive browser flow might require callback forwarding to the browser machine.

## Nix package

The flake exposes `batey` as the canonical package and as the default package.
The command requires at least one project root:

```sh
nix run github:JuanDelPueblo/batey -- --project-root /srv/projects
```

From a local checkout, run:

```sh
nix run . -- --project-root /srv/projects
```

To build the package and run the resulting binary:

```sh
nix build github:JuanDelPueblo/batey#batey
./result/bin/batey --project-root /srv/projects
```

The local build command is `nix build .#batey`.
The build embeds the production frontend in the binary.
Keep the data and state paths persistent.

## NixOS service

Batey provides a NixOS module at `batey.nixosModules.default`.
Create a flake with the module:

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

Apply the configuration with the normal NixOS workflow:

```sh
sudo nixos-rebuild switch --flake /path/to/your-flake#server
```

The module sets `services.batey.package` to the package from the Batey flake.
`services.batey.projectRoots` is required.
Give the service user read and write access to every listed root.
The module creates a dedicated `batey` user and group by default.
The service starts at the multi-user target and restarts after failures.
Systemd places supervised agent processes in the same control group.

The module creates these service-owned locations by default:

- `/var/lib/batey/data` stores the database, managed worktrees, Registry cache, and installed
  agents.
- `/var/lib/batey/state` stores Batey state and agent-authentication flow data.
- `/var/lib/batey/config` stores the configuration directory.
- `/var/lib/batey` serves as the persistent `HOME` for the service user.

The module creates and owns Batey directories.
The module does not take ownership of project roots.
Set `services.batey.dataDir`, `stateDir`, `configDir`, `logDir`, `worktreesDir`, or
`database` to change the layout.
See [Configuration](https://github.com/JuanDelPueblo/batey/wiki/Configuration) for declarative agents and secret environment files.

Check the service with:

```sh
systemctl status batey
journalctl -u batey -f
```

## Project directories and network exposure

Batey requires at least one project-root boundary.
The service accepts only existing project paths inside those boundaries.
Batey rejects traversal and symlink escapes.

Configure project roots with `--project-root` or `BATEY_PROJECT_ROOTS` for a standalone
binary.
Use `services.batey.projectRoots` with NixOS.
For a container, mount host directories at `/projects` and keep the image default
`--project-root /projects`.

Keep the listener at `127.0.0.1:8765` for local use.
For remote access, bind Batey to the proxy private interface.
Terminate HTTPS at the proxy and enforce authentication there.
Set `--public-origin https://batey.example.com` or `BATEY_PUBLIC_ORIGIN` to the external
origin.
The public origin must match the scheme, host, and port that browsers use to reach Batey.
