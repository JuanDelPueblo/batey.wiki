# Configuration

Batey has no general-purpose YAML or TOML application file. Normal configuration comes from command-line flags, their `BATEY_*` environment-variable equivalents, or typed NixOS module options. Run `batey --help` for the binary’s generated help.

When both forms are supplied, use the command-line flag for a one-off override and the environment variable for service/container configuration. `--project-root` may be repeated; the project-root environment variable accepts a comma-separated list.

## Server and project roots

| Flag | Environment variable | Default | Purpose |
| --- | --- | --- | --- |
| `--host` | `BATEY_HOST` | `127.0.0.1` | Address on which the web server listens. |
| `--port` | `BATEY_PORT` | `8765` | Web server port. |
| `--public-origin` | `BATEY_PUBLIC_ORIGIN` | unset | External origin reported to browser clients when Batey is behind a proxy, such as `https://batey.example.com`. |
| `--project-root` | `BATEY_PROJECT_ROOTS` | required | One or more filesystem boundaries for projects and agent file access. The flag is repeatable and accepts comma-separated values. |

Project roots are security boundaries, not just browse locations. Batey rejects paths outside them, traversal, and symlink escapes. The service or container user needs read and write access to each root.

The default server is intended for local access. Batey’s normal CLI does not configure a user login or password. A remote deployment must use an authenticated HTTPS reverse proxy; `--public-origin` only describes that proxy origin and does not provide authentication.

## Paths and persistence

| Flag | Environment variable | Default or derivation | Purpose |
| --- | --- | --- | --- |
| `--data-dir` | `BATEY_DATA_DIR` | `$XDG_DATA_HOME/batey`, or `$HOME/.local/share/batey` | Primary persistent data directory. |
| `--database` | `BATEY_DATABASE` | `<data-dir>/batey.sqlite3` | Explicit SQLite database file. |
| `--state-dir` | `BATEY_STATE_DIR` | `$XDG_STATE_HOME/batey`, or `$HOME/.local/state/batey`; with an explicit database, its parent directory | Runtime state and agent-auth working data. |
| `--config-dir` | `BATEY_CONFIG_DIR` | `$XDG_CONFIG_HOME/batey`, or `$HOME/.config/batey` | Batey configuration directory path. |
| `--log-dir` | `BATEY_LOG_DIR` | `<state-dir>/logs` | Batey log directory path. |
| `--worktrees-dir` | `BATEY_WORKTREES_DIR` | `<data-dir>/worktrees` | Root for Batey-managed Git worktrees. |

The data directory also determines the Registry cache at `<data-dir>/registry-cache` and installed-agent storage at `<data-dir>/agents`. Batey creates the parent directory for the database when it opens it.

If `--database` is explicit, the default managed-worktree root is `worktrees` beside the database instead of under `data-dir`. Set `--worktrees-dir` when you want an unambiguous location. Keep the database, managed worktrees, agent Registry installs, and agent authentication home on persistent storage.

Path defaults use `XDG_DATA_HOME`, `XDG_CONFIG_HOME`, and `XDG_STATE_HOME`; `HOME` is used for the fallback locations. The NixOS module supplies explicit paths under `/var/lib/batey` by default, and the container supplies explicit paths under `/data`.

The current process logger writes through tracing to standard error. `--log-dir` and `BATEY_LOG_DIR` define the configured log-directory path used by the deployment interface; they do not by themselves make Batey write a separate application log file.

There is no automatic migration from an unrelated or legacy SQLite file. Batey refuses a non-Batey database without modifying it; configure a new database path instead.

## ACP Registry

| Setting | Environment variable | Default |
| --- | --- | --- |
| `--registry-url` | `BATEY_REGISTRY_URL` | `https://cdn.agentclientprotocol.com/registry/v1/latest/registry.json` |

The Registry client accepts HTTPS only, validates the catalog, and caches the last good document under `<data-dir>/registry-cache`. Installed Registry agents keep a pinned launch snapshot, so resuming a chat does not require a live Registry request. A refresh failure leaves the last valid cache and installed agents in place.

The Agents page can browse the Registry, refresh it, install a compatible distribution, update Registry-managed agents, and uninstall them. A Registry install must have a free Batey agent id; ids are never silently reassigned between sources.

## Agent definitions

### File definitions

Set `--agents-file` or `BATEY_AGENTS_FILE` to a JSON object. The file must contain at least one agent. Each key is an agent id containing only ASCII letters, digits, `-`, and `_`; unknown fields are rejected.

```json
{
  "opencode": {
    "command": "opencode",
    "args": ["acp"]
  }
}
```

`command` is required. The optional fields are:

- **`args`** - Arguments passed to the command, as an array of strings.
- **`env`** - Non-secret launch environment values, as an object of strings.
- **`idle_timeout`** - Idle process timeout in seconds; the default is `900`.
- **`display_name`** - Name shown in the web interface; it defaults to the id.
- **`usage_provider`** - Explicit provider identifier for usage information. Batey never infers it from the id.
- **`metadata`** - JSON metadata stored with the definition and not interpreted by Batey.

Supplying `--agents-file` selects the file catalog. Define every file-based agent you need there; the local built-in catalog is not merged into it. File definitions cannot be edited from the web management page.

Without an agents file, the built-in catalog currently adds local OpenCode only when an `opencode` executable is available on Batey’s runtime `PATH`. Other ACP agents enter through the Registry, a Batey-managed custom definition, a file definition, or a declarative deployment definition.

### Declarative deployment definitions

Set `--declarative-agents-file` or `BATEY_DECLARATIVE_AGENTS_FILE` to add immutable deployment definitions to the catalog. They use the file-definition fields plus `pass_env` and `description`. The NixOS module generates this file from `services.batey.agents`.

For a NixOS service, a command-backed agent looks like this:

```nix
services.batey.agents.my-agent = {
  command = "${pkgs.my-agent}/bin/my-acp";
  args = [ "--stdio" ];
  displayName = "My agent";
  idleTimeout = 300;
  usageProvider = "provider-id";
  description = "Our ACP agent";
  passEnv = [ "MY_AGENT_TOKEN" ];
};
```

Pinned package launches are also available:

```nix
services.batey.agents.npm-agent = {
  npx.package = "package-acp@1.2.3";
  npx.args = [ "--acp" ];
};

services.batey.agents.python-agent = {
  uvx.package = "package-acp==1.2.3";
};
```

Each declarative agent sets exactly one of `command`, `npx`, or `uvx`. Package specifications must pin an exact version. The generic runtimes for these launches come from `services.batey.runtimePackages`, which defaults to Node.js and `uv`.

## Per-agent environment

There are two distinct environment settings:

- `env` in an agent definition is a non-secret launch environment. In NixOS, values under `services.batey.environment` and an agent’s `env` are written into the evaluated configuration, so they must not contain API keys, tokens, or passwords.
- The Agents page’s **Environment** action stores private per-agent values for Batey-managed and Registry-managed agents. Values are never displayed again, returned in agent summaries, written to logs, or passed to another agent. The page shows names and whether a value is present, then offers **Keep**, **Replace**, and **Remove**.

For NixOS secrets, put values in a systemd `EnvironmentFile`, name the variables with `passEnv`, and optionally list unrelated secret names in `secretEnvVars`:

```nix
services.batey.environmentFiles = [ "/run/secrets/batey.env" ];
services.batey.agents.my-agent.passEnv = [ "MY_AGENT_TOKEN" ];
```

At startup Batey removes configured secret names from the shared inherited environment and injects each value only into the agent that names it with `passEnv`. Use `services.batey.environment` only for non-secret values.

The CLI equivalent is:

| Flag | Environment variable | Purpose |
| --- | --- | --- |
| `--secret-env-vars NAME,...` | `BATEY_SECRET_ENV_VARS` | Names of inherited environment variables that Batey removes from the shared environment before agent processes start. |

This option does not create a secret or choose an agent by itself. It is the redaction side of the deployment-level `pass_env` mechanism.

## Agent authentication

Authentication belongs to an installed agent, not to a chat. On the Agents page, Batey displays methods advertised by the agent during ACP initialization. It can run supported in-app protocol methods and, on Unix builds, terminal methods in a real PTY. Terminal input and output stay in bounded memory and the flow socket; they are not stored in the database or tracing logs.

Authentication processes use the agent’s configured executable, arguments, sanitized environment, and a Batey-owned working directory. They never run a project `.envrc`, and a browser request cannot choose their executable, arguments, working directory, or environment. A persistent `HOME` is important because upstream agents commonly store their sign-in state there.

The current CLI has no `BATEY_AUTH_TOKEN` setting. Configure authentication at the HTTPS reverse proxy before remote exposure. The origin and bearer checks in the web layer are request-safety checks, not a substitute for a user-facing authentication system.

## Direnv workspace environments

When a workspace contains a boundary-safe `.envrc`, Batey resolves it with:

```sh
direnv export json
```

The resolved environment is used for the ACP agent and its terminal work. Batey never sources `.envrc` directly and never discovers one above the validated project boundary.

The first use of a blocked `.envrc` shows **Workspace environment blocked** in the chat. Use **Authorize environment** to run `direnv allow` for the verified workspace path. The optional remember action records the path and content hash for that project; unchanged content can skip the next approval, while an edit requires approval again. Batey never auto-authorizes an unknown environment.

Install `direnv` and make it available on `PATH`. The Nix development shell, NixOS module, and Nix-built container provide it. The NixOS service also provides the Nix settings required for `use flake` environments in its own service environment.

## Timeouts

### Prompt inactivity watchdog

`--prompt-timeout` or `BATEY_PROMPT_TIMEOUT` sets an optional prompt inactivity timeout in seconds. It is unset by default, which means Batey does not stop a silent prompt. Activity from the agent resets the inactivity window.

### Agent process idle timeout

Each agent definition may set `idle_timeout` or the corresponding NixOS `idleTimeout`. The default is `900` seconds. Batey reaps an idle process only when the agent advertises a resumable ACP session capability, so the chat and its ACP session id remain usable after a normal idle reap.

## Command-line help

The purpose-based sections above give each flag and its exact environment-variable equivalent. Use `--help` after the binary name for the current generated usage text:

```sh
batey --help
```

## NixOS module

The module exposes typed options corresponding to the settings above:

- **`services.batey.package`** - Package to run; defaults to the package exported by `batey.nixosModules.default`.
- **`services.batey.enable`**, **`projectRoots`**, **`host`**, **`port`**, **`publicOrigin`**, **`promptTimeout`**, and **`registryUrl`** - Service lifecycle, networking, project boundaries, Registry, and timeout settings.
- **`dataDir`**, **`stateDir`**, **`configDir`**, **`logDir`**, **`worktreesDir`**, and **`database`** - Batey-owned paths.
- **`user`**, **`group`**, and **`home`** - Service identity and persistent agent HOME.
- **`runtimePackages`** - Generic runtimes added to the service `PATH`; defaults to Node.js and `uv`.
- **`environment`**, **`environmentFiles`**, and **`secretEnvVars`** - Non-secret values, systemd environment files, and names to redact from inherited environments.
- **`agents`** - Declarative ACP definitions with `command`, `args`, `env`, `passEnv`, `idleTimeout`, `usageProvider`, `metadata`, `description`, `npx`, or `uvx` settings.

Project roots are intentionally not created or chowned by the module. The account named by `services.batey.user` must already be able to access them.
