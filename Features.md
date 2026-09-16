# Features

This page describes behavior in the current Batey application. Deployment and operator settings belong in [Installation](Installation.md) and [Configuration](Configuration.md).

## Projects

- **Project dashboard** - See registered projects, their paths, chat counts, and recent activity.
- **Existing folders** - Add a directory already available on the Batey host. Directory browsing and project creation stay inside configured project-root boundaries.
- **Git cloning** - Clone a repository using an HTTPS or SSH URL and register the resulting directory as a project. Plain HTTP clone URLs are rejected.
- **Safe project deletion** - Remove Batey metadata and chats without deleting project files. Dirty managed worktrees or active work block deletion instead of discarding work.

## Chats and workspaces

- **Persistent chats** - Keep multiple chats under each project with durable titles, configuration, activity, and ACP session identifiers.
- **Streaming conversations** - Follow agent messages, thoughts, tool calls, execution plans, permission requests, and user-input requests as they arrive.
- **Git workspace modes** - Start a Git chat in **Isolated worktree** mode or **Project checkout** mode. Isolated chats get a Batey-managed branch named `batey/chat/<chat-id>` and their own worktree. Project checkout chats work directly in the selected project checkout.
- **Git safety** - Batey does not silently reset, clean, stash, switch, rebase, merge, or delete Git work. Direct chats share the checkout safely, while managed-worktree deletion refuses dirty or untracked files.
- **Chat lifecycle** - Open, reconnect, prompt, cancel, stop, archive, restore, rename, and delete chats. Stopping or reaping a resumable agent preserves the chat and ACP session id.
- **Automatic titles** - ACP title updates are stored unless the user explicitly renames the chat.
- **Agent configuration** - View the configuration options advertised by an ACP agent, including grouped selects and boolean settings, and change them from the chat configuration panel.
- **Commands and shortcuts** - Use agent-advertised slash commands with autocomplete. Press Enter to send, Shift+Enter for a new line, or Ctrl+J for a new line.
- **Usage details** - Show agent-reported context, token, and cost information when the agent provides it.

## ACP interaction

- **Agent-advertised permission choices** - Batey shows the exact choices supplied by the ACP agent, including plan approval when the agent requests it, and sends the selected choice back.
- **Elicitations** - Answer supported form requests in the chat. URL requests are shown for manual review; Batey never opens or fetches an elicitation URL automatically. Each request can be accepted, declined, or cancelled.
- **Terminal task supervision** - Track long-running terminal commands created through ACP, inspect bounded output and exit status in **Terminal tasks**, and stop a running task.
- **MCP servers** - Configure per-chat `stdio`, HTTP, and SSE MCP servers, reorder them, edit or remove them, and keep their secret values redacted after saving.
- **Additional project access** - Grant a chat access to other registered Batey project roots from **Other project access**. The additional roots are validated and applied to that chat’s agent callbacks.
- **Workspace environments** - Resolve a boundary-safe `.envrc` with direnv for an agent and its terminal tasks. Blocked environments produce an approval banner rather than being executed silently.

## Agents

- **One catalog** - Work with built-in, file-defined, declarative, Batey-managed custom, and ACP Registry agents in one Agents page.
- **ACP Registry** - Browse the public Registry, refresh its catalog, install a compatible distribution, update a Registry-managed installation, and uninstall it. Installed entries keep a pinned launch snapshot.
- **Custom agents** - Create and edit a custom agent with an id, display name, command, arguments, launch environment, idle timeout, usage provider, metadata, and description. Validate the definition before saving it.
- **Availability and provenance** - See whether an agent is available, where it came from, whether it is editable, and why a definition cannot start when it is unavailable. Batey never infers provider behavior from an agent id.
- **Private agent environment** - Manage private per-agent environment values for Batey-managed and Registry-managed agents. Values are not shown in lists, logs, or another agent’s process environment.
- **Agent sign-in** - Use ACP-advertised in-app authentication or a supported terminal method, see observed sign-in state, sign out where the agent supports it, and resume a running terminal flow after navigation.

## Interface and recovery

- **Responsive web UI** - Use the Angular Material interface on compact, medium, and expanded layouts, with a drawer and two-pane workspace arrangement that adapts to the window size.
- **Activity status** - See connection, process, turn, and terminal-task activity in chat headers and project cards.
- **Reconnect and replay** - A persistent event sequence lets the browser reconnect and replay missed chat activity without losing the ordering of events.
- **Bounded sensitive flows** - Authentication terminal input and output remain in memory and are not written to chat history, the event log, the database, or normal tracing output.
