# Claude Code

## Prerequisites

- Claude Code CLI installed and on your `PATH` (`claude --version` to check).
- A Keelen workspace. You sign in as the workspace owner during the browser
  consent step.

## Add the server (OAuth, recommended)

```
claude mcp add --transport http keelen https://keelen.ai/claude/mcp
```

Then start a Claude Code session and run `/mcp`, choose `keelen`, and complete
the browser sign-in. Claude Code completes OAuth through a localhost callback
on a randomly assigned port, so no callback URL needs to be configured by hand.
Leave any auth fields blank — there is no API key to paste for this path.

Keelen's `/claude/mcp` *asks for* read, write and admin when a connection
starts. Whether Claude Code requests that full set is determined by its
connector flow, so treat admin as granted only once you have approved it on the
Keelen consent page: an owner chooses **Approve** (all requested permissions,
including admin) or **Deny**, and a member is narrowed to read and write.
There is no individual admin checkbox. Admin covers `archive_project`,
`delete_project`, `rollback_roblox_place`, and `open_dashboard`.

### What this surface includes

`https://keelen.ai/claude/mcp` is the Claude connector surface. It omits two
tools, so it always exposes **47 tools**: `get_billing` (billing is handled in
the Keelen dashboard) and `project_digest`. The full surface, including those
tools, is `https://keelen.ai/mcp` — use it for the headless / API-key path
below.

## Install the plugin

This repository is also the Claude Code plugin bundle: `.claude-plugin/plugin.json`
plus `.mcp.json`, which points at `https://keelen.ai/claude/mcp`. The plugin is
installable from Anthropic's plugin directory **once it is listed there**;
until then there is no directory or marketplace install command to run. The
per-client setup above is the supported path today.

## Headless / API key (secondary)

If you already have an API key (minted by `verify_email` or from the
dashboard) and want to call the full surface, add the header directly:

```
claude mcp add --transport http keelen https://keelen.ai/mcp \
  --header "Authorization: Bearer <api_key>"
```

This path does not use the browser consent flow.

## Where the config lives

`claude mcp add` writes to Claude Code's own MCP server config (managed by
the `claude mcp` subcommands — use `claude mcp list` / `claude mcp get keelen`
to inspect it rather than editing files by hand, since the exact file and
scope — user vs. project — depend on your Claude Code version and how you
ran the add command).

## Reconnect and disconnect

- **Reconnect (OAuth):** run `/mcp`, choose `keelen`, and complete the browser
  sign-in again. A reconnect that reuses the existing grant does NOT add
  scopes; to move an existing connection to admin, revoke the Keelen grant in
  the dashboard first, then reconnect so Claude starts a fresh authorization.
- **Reconnect (API key):** remove and re-add with the header, then restart the
  session so it re-negotiates the connection:
  ```
  claude mcp remove keelen
  claude mcp add --transport http keelen https://keelen.ai/mcp \
    --header "Authorization: Bearer <api_key>"
  ```
- **Disconnect:** `claude mcp remove keelen`. To revoke an OAuth grant on
  Keelen's side as well, delete or revoke it from the Keelen dashboard.

## Troubleshooting

- **Connects but every authenticated tool call fails / 401.** Reconnect and
  complete the browser consent again. On the API-key path the key is missing,
  wrong, or was rotated/revoked — re-run `verify_email` (via `signup` again)
  or rotate a key from the dashboard, then update the header.
- **A tool call fails with `insufficient_scope`.** Admin was not granted (a
  member is always narrowed to read and write), or the request is being served
  by an older grant. Reconnecting alone does not add the scope: revoke the
  Keelen grant in the dashboard, reconnect as the workspace owner, and approve
  the full requested set.
- **Browser callback never completes.** Claude Code uses a localhost callback
  on a randomly assigned port; retry the sign-in from `/mcp` and allow the
  browser prompt to open the callback.
- **Add command seems to hang or fails to connect.** The URL is not the
  cause: both `/claude/mcp` and `/claude/mcp/` are served directly, with no
  redirect. Re-check the host and, on the API-key path, the `Authorization`
  header value.
- **Tool list looks stale after reconnecting with a new header.** Restart
  the Claude Code session so it re-negotiates the connection.
