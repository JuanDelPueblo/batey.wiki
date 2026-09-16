# Configuration

Batey connects to local coding agents through the Agent Client Protocol (ACP).
Batey reads configuration from command-line flags, their `BATEY_*` environment-variable
equivalents, or typed NixOS module options.
The application has no general-purpose YAML or TOML configuration file.
Run `batey --help` to see the generated command-line help.

Use a command-line flag for a one-off override.
Use an environment variable for service or container configuration.
The `--project-root` flag accepts multiple values.
Set `BATEY_PROJECT_ROOTS` to a comma-separated list.

## Server and project roots

| Flag | Environment variable | Default | Purpose |
| --- | --- | --- | --- |
| `--host` | `BATEY_HOST` | `127.0.0.1` | Web server listen address. |
| `--port` | `BATEY_PORT` | `8765` | Web server port. |
| `--public-origin` | `BATEY_PUBLIC_ORIGIN` | None | External browser origin behind a proxy. |
| `--project-root` | `BATEY_PROJECT_ROOTS` | Required | Filesystem boundaries for projects and agent file access. |

Treat project roots as security boundaries.
Batey rejects paths outside those boundaries, traversal, and symlink escapes.
Give the service or container user read and write access to every project root.

The default server supports local access.
The normal CLI deployment does not provide a user login or password.
For remote access, use an authenticated HTTPS reverse proxy.
The `--public-origin` setting describes the proxy origin.
The `--public-origin` setting does not provide authentication.

## Paths and persistence

| Flag | Environment variable | Default or derivation | Purpose |
| --- | --- | --- | --- |
| `--data-dir` | `BATEY_DATA_DIR` | `$XDG_DATA_HOME/batey`, or `$HOME/.local/share/batey` | Primary persistent data directory. |
| `--database` | `BATEY_DATABASE` | `<data-dir>/batey.sqlite3` | SQLite database file. |
| `--state-dir` | `BATEY_STATE_DIR` | `$XDG_STATE_HOME/batey`, or `$HOME/.local/state/batey` | Runtime state and agent-authentication data. |
| `--config-dir` | `BATEY_CONFIG_DIR` | `$XDG_CONFIG_HOME/batey`, or `$HOME/.config/batey` | Batey configuration directory. |
| `--log-dir` | `BATEY_LOG_DIR` | `<state-dir>/logs` | Configured log-directory path. |
| `--worktrees-dir` | `BATEY_WORKTREES_DIR` | `<data-dir>/worktrees` | Batey-managed Git worktree root. |

When you set an explicit database path, the default state directory becomes the database parent.
The default managed-worktree directory also becomes `worktrees` beside the database.
Set `--worktrees-dir` when you need a fixed location.

The data directory also contains the Registry cache at `<data-dir>/registry-cache` and
installed-agent storage at `<data-dir>/agents`.
Batey creates the database parent directory when Batey opens the database.

Keep the database, managed worktrees, Registry installs, and agent-authentication home on
persistent storage.
The NixOS module uses `/var/lib/batey` paths by default.
The container uses `/data` paths.

The process writes tracing output to standard error.
The `--log-dir` and `BATEY_LOG_DIR` settings define a log-directory path.
They do not create a separate application log file by themselves.

Batey does not migrate an unrelated or legacy SQLite file.
Batey refuses a non-Batey database without modifying that file.
Set a new database path when you need a separate installation.

## ACP Registry

| Setting | Environment variable | Default |
| --- | --- | --- |
| `--registry-url` | `BATEY_REGISTRY_URL` | `https://cdn.agentclientprotocol.com/registry/v1/latest/registry.json` |

The Agent Client Protocol (ACP) Registry accepts HTTPS URLs only.
The Registry client validates the catalog and caches the last valid document under
`<data-dir>/registry-cache`.
Installed Registry agents keep a pinned launch snapshot.
Chat resumption does not require a live Registry request.

Open the **Agents** page to browse or refresh the Registry.
You can install a compatible distribution, update a Registry-managed agent, or uninstall it.
Each Registry installation needs a free Batey agent id.
Batey does not silently reassign ids between sources.

## Agent definitions

### File definitions

Set `--agents-file` or `BATEY_AGENTS_FILE` to a JSON object.
The file must contain at least one agent.
Use an id with only ASCII letters, digits, `-`, and `_`.
Batey rejects unknown fields.

```json
{
  "opencode": {
    "command": "opencode",
    "args": ["acp"]
  }
}
```

The `command` field is required.
The optional fields are:

- `args`: Pass arguments to the command.
- `env`: Set non-secret launch environment values.
- `idle_timeout`: Set the idle process timeout in seconds. The default is `900`.
- `display_name`: Set the name shown in the web interface. The default is the agent id.
- `usage_provider`: Set the provider identifier for usage information.
- `metadata`: Store JSON metadata without interpretation by Batey.

When you set `--agents-file`, Batey uses that file as the agent catalog.
Define every required file-based agent in that file.
The catalog does not merge those definitions with the built-in catalog.
The web management page cannot edit file definitions.

Without an agents file, Batey adds local OpenCode when an `opencode` executable is available on
the runtime `PATH`.
Use the Registry, a Batey-managed custom definition, a file definition, or a declarative
deployment definition for other ACP agents.

### Declarative deployment definitions

Set `--declarative-agents-file` or `BATEY_DECLARATIVE_AGENTS_FILE` to add immutable deployment
definitions to the catalog.
These definitions use the file-definition fields plus `pass_env` and `description`.
The NixOS module generates this file from `services.batey.agents`.

For a NixOS service, a command-backed agent can use this configuration:

```nix
services.batey.agents.my-agent = {
  command = "my-acp";
  args = [ "--stdio" ];
  displayName = "My agent";
  idleTimeout = 300;
  usageProvider = "provider-id";
  description = "Our ACP agent";
  passEnv = [ "MY_AGENT_TOKEN" ];
};
```

You can also configure pinned package launches:

```nix
services.batey.agents.npm-agent = {
  npx.package = "package-acp@1.2.3";
  npx.args = [ "--acp" ];
};

services.batey.agents.python-agent = {
  uvx.package = "package-acp==1.2.3";
};
```

Set exactly one of `command`, `npx`, or `uvx` for each declarative agent.
Pin every package specification to an exact version.
The `services.batey.runtimePackages` option provides the generic runtimes.
The default runtime packages are Node.js and `uv`.

## Per-agent environment

Configure two kinds of agent environment:

- `env` in an agent definition sets non-secret launch values.
  NixOS stores `services.batey.environment` and agent `env` values in the evaluated configuration.
  Do not put API keys, tokens, or passwords in those values.
- The **Environment** action stores private values for Batey-managed and Registry-managed agents.
  Batey never displays those values again, returns them in agent summaries, writes them to logs,
  or passes them to another agent.
  The action shows names and whether a value exists.
  Use **Keep**, **Replace**, or **Remove** for each name.

For NixOS secrets, use a systemd `EnvironmentFile`.
Name the variables with `passEnv`:

```nix
services.batey.environmentFiles = [ "/run/secrets/batey.env" ];
services.batey.agents.my-agent.passEnv = [ "MY_AGENT_TOKEN" ];
```

At startup, Batey removes configured secret names from the shared environment.
The agent that names a secret with `passEnv` receives its value.
Use `services.batey.environment` only for non-secret values.

Use the CLI setting below to redact inherited values that no agent should receive:

| Flag | Environment variable | Purpose |
| --- | --- | --- |
| `--secret-env-vars NAME,...` | `BATEY_SECRET_ENV_VARS` | Names inherited environment variables to remove before agent processes start. |

The setting does not create a secret or select an agent.
The setting adds names to the deployment-level `pass_env` handling.

## Agent authentication

Open the **Agents** page to see authentication methods advertised during ACP initialization.
Batey supports in-app protocol methods and terminal methods in a real PTY on Unix builds.
Terminal input and output stay in bounded memory and the flow socket.
Batey does not store them in the database or tracing logs.

Authentication processes use the configured agent executable, arguments, sanitized environment,
and a Batey-owned working directory.
They never run a project `.envrc`.
A browser request cannot choose those process settings.
Keep `HOME` persistent because agents commonly store sign-in state there.

The CLI has no `BATEY_AUTH_TOKEN` setting.
Configure user authentication at the HTTPS reverse proxy before remote access.
Origin and bearer checks in the web layer protect requests.
They do not replace user authentication.

## Direnv workspace environments

When a workspace contains a boundary-safe `.envrc`, Batey resolves it with:

```sh
direnv export json
```

Batey passes the resolved environment to the ACP agent and its terminal tasks.
Batey does not source `.envrc` directly.
Batey does not search above the validated project boundary.

The chat shows **Workspace environment blocked** when an environment needs approval.
Select **Authorize environment** to run `direnv allow` for the verified workspace path.
The optional remember action records the project path and content hash.
An unchanged file can skip the next approval.
An edited file requires approval again.
Batey never auto-authorizes an unknown environment.

Install `direnv` and add it to `PATH`.
The Nix development shell, NixOS module, and Nix-built container provide `direnv`.
The NixOS service also provides the Nix settings required for `use flake` environments.

## Timeouts

### Prompt inactivity watchdog

Set `--prompt-timeout` or `BATEY_PROMPT_TIMEOUT` to an inactivity timeout in seconds.
The default is unset.
An unset value does not stop a silent prompt.
Agent activity resets the inactivity window.

### Agent process idle timeout

Set `idle_timeout` in a file or declarative agent definition.
Set `idleTimeout` in the NixOS module.
The default is `900` seconds.
Batey reaps an idle process only when the agent advertises a resumable ACP session capability.
The chat and ACP session identifier remain available after a normal idle reap.

## Command-line help

The sections above list each command-line flag with its environment-variable equivalent.
Run `--help` after the binary name to see the generated usage text:

```sh
batey --help
```

## NixOS module

The module exposes typed options for these settings:

- `services.batey.package`: Select the Batey package to run.
- `services.batey.enable`: Start or stop the service.
- `services.batey.projectRoots`: Set filesystem boundaries for projects.
- `services.batey.host`, `services.batey.port`, `services.batey.publicOrigin`,
  `services.batey.promptTimeout`, and `services.batey.registryUrl`: Set service, network,
  Registry, and timeout settings.
- `services.batey.dataDir`, `services.batey.stateDir`, `services.batey.configDir`,
  `services.batey.logDir`, `services.batey.worktreesDir`, and `services.batey.database`: Set
  Batey-owned paths.
- `services.batey.user`, `services.batey.group`, and `services.batey.home`: Set the service
  identity and persistent agent `HOME`.
- `services.batey.runtimePackages`: Add generic runtimes to the service `PATH`.
  The default packages are Node.js and `uv`.
- `services.batey.environment`, `services.batey.environmentFiles`, and
  `services.batey.secretEnvVars`: Set non-secret values, systemd environment files, and names to
  redact from inherited environments.
- `services.batey.agents`: Define declarative ACP agents with `command`, `args`, `env`, `passEnv`,
  `idleTimeout`, `usageProvider`, `metadata`, `description`, `npx`, or `uvx`.

The module does not create or chown project roots.
Give the account named by `services.batey.user` access to those roots.
