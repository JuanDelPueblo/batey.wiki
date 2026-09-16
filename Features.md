# Features

Batey uses the Agent Client Protocol (ACP) to connect chats to local coding agents.

## Projects

- View projects in the project dashboard, including their paths, chat counts, and recent activity.
- Add existing folders from the Batey host.
  Directory browsing and project creation stay inside configured project-root boundaries.
- Clone Git repositories with HTTPS or SSH and register the result as a project.
  Batey rejects plain HTTP clone URLs.
- Delete projects without deleting project files.
  Batey blocks deletion when active work or dirty managed worktrees could be lost.

## Chats and workspaces

- Create persistent chats under each project.
  Each chat keeps its title, configuration, activity, and ACP session identifier.
- Follow agent messages, thoughts, tool calls, plans, permission requests, and user-input requests
  as they arrive.
- Choose **Isolated worktree** or **Project checkout** for a Git chat.
  An isolated chat gets a Batey-managed branch named `batey/chat/<chat-id>` and its own worktree.
  A project checkout chat works directly in the selected checkout.
- Keep Git work safe.
  Batey does not silently reset, clean, stash, switch, rebase, merge, or delete Git work.
  Managed-worktree deletion blocks dirty or untracked files.
- Open, reconnect, prompt, cancel, stop, archive, restore, rename, and delete chats.
  Stopping or reaping a resumable agent preserves the chat and its ACP session identifier.
- Accept ACP title updates until you rename the chat.
- View the configuration options that an ACP agent advertises, including grouped selects and
  boolean settings.
- Use agent-advertised slash commands with autocomplete.
  Press <kbd>Enter</kbd> to send, <kbd>Shift</kbd>+<kbd>Enter</kbd> for a new line, or
  <kbd>Control</kbd>+<kbd>J</kbd> for a new line.
- View context, token, and cost information when the agent reports it.

## ACP interaction

- Handle permission choices that an ACP agent advertises.
  Batey shows each choice, including plan approval, and sends the selected choice back.
- Answer supported form requests in a chat.
  Review URL requests manually because Batey does not open or fetch elicitation URLs.
  Accept, decline, or cancel each request.
- Monitor long-running terminal commands created through ACP.
  Inspect bounded output and exit status in **Terminal tasks**, then stop a running task.
- Configure Model Context Protocol (MCP) servers for each chat.
  Use `stdio`, HTTP, or SSE transport. Reorder, edit, or remove servers.
  Batey redacts their secret values after save.
- Grant a chat access to other registered projects in **Other project access**.
  Batey validates those paths before applying them to agent callbacks.
- Resolve a boundary-safe `.envrc` with direnv for an agent and its terminal tasks.
  Batey shows an approval banner instead of executing a blocked environment.

## Agents

- Use built-in, file-defined, declarative, Batey-managed custom, and ACP Registry agents from
  the **Agents** page.
- Browse the public ACP Registry, refresh its catalog, install a compatible distribution, update
  a Registry-managed installation, and uninstall it.
  Installed entries keep a pinned launch snapshot.
- Create and edit custom agents with an id, display name, command, arguments, launch environment,
  idle timeout, usage provider, metadata, and description.
  Validate each definition before saving it.
- Check agent availability, source, editability, and any reason that prevents a launch.
  Batey does not infer provider behavior from an agent id.
- Manage private per-agent environment values for Batey-managed and Registry-managed agents.
  Batey does not show these values in lists or logs or pass them to another agent.
- Sign in with ACP-advertised in-app authentication or a supported terminal method.
  View observed sign-in state, sign out where supported, and resume a running terminal flow after
  navigation.

## Interface and recovery

- Use the Angular Material interface on compact, medium, and expanded layouts.
  The drawer and two-pane workspace adapt to the window size.
- Monitor connection, process, turn, and terminal-task activity in chat headers and project cards.
- Reconnect to a chat and replay missed activity in event-sequence order.
- Keep authentication terminal input and output in memory.
  Batey does not write them to chat history, the event log, the database, or normal tracing output.
