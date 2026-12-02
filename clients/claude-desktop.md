# Claude Desktop

## Prerequisites

- Claude Desktop, a recent version with custom connector / remote MCP
  server support.
- A Keelen workspace. You sign in as the workspace owner during the browser
  consent step, so use the account that owns (or administers) the workspace
  you want to reach.

## Add the connector (OAuth, recommended)

1. Open Claude Desktop → **Settings → Connectors** (some versions label
   this **Settings → Integrations**).
2. Choose **Add custom connector** (or **Add MCP server**).
3. Set the URL to:
   ```
   https://keelen.ai/claude/mcp
   ```
4. Leave any auth/header fields blank and save.
5. Claude opens the Keelen consent page in your browser. Sign in as the
   workspace owner and approve the connection.

Keelen's `/claude/mcp` asks for read, write and admin at connect, and the
consent page you approve in the browser grants that whole set: you choose
**Approve** or **Deny** the entire connection — there is no separate admin
checkbox. Admin covers `archive_project`, `delete_project`,
`rollback_roblox_place`, and `open_dashboard`, which mints a live owner
dashboard session. Signed in as a member rather than the owner, the request is
narrowed to read and write. There is no API key to paste for this path.

### What this surface includes

`https://keelen.ai/claude/mcp` is the Claude connector surface. It omits two
tools, so it always exposes **47 tools**: `get_billing` (billing is handled in
the Keelen dashboard) and `project_digest`. The full surface, including those
tools, is `https://keelen.ai/mcp` — use it for a headless or API-key client
instead (see below).

## Headless / API key (secondary)

If you already have an API key (minted by `verify_email` or from the
dashboard) and want to call the full surface, point the connector at
`https://keelen.ai/mcp` and add a custom header:

- **Name:** `Authorization`
- **Value:** `Bearer <api_key>`

This path does not use the browser consent flow.

## Reconnect and disconnect

- **Reconnect:** toggle the `keelen` connector off and on, or restart Claude
  Desktop if the UI offers no explicit reconnect action. Toggling or refreshing
  does NOT add scopes: to move an existing connection to admin, revoke the
  Keelen grant in the dashboard and reconnect so Claude starts a fresh
  authorization (an owner then sees Approve for all requested permissions, or
  Deny).
- **Disconnect:** remove the connector from **Settings → Connectors**. To
  revoke the grant on Keelen's side as well, delete or revoke it from the
  Keelen dashboard.

## Where the config lives

Claude Desktop stores connector configuration in its own app settings
(managed through the Settings UI). Exact file locations vary by OS and
version and are not guaranteed stable — use the in-app Settings UI rather
than editing config files directly.

## Troubleshooting

- **Connector shows 401 / unauthenticated.** Reconnect the connector and
  complete the browser consent again. If you used the API-key path, the key
  is missing, wrong, or was rotated/revoked — re-run the signup flow or rotate
  a key from the dashboard, then update the header.
- **A tool call fails with `insufficient_scope`.** Admin was not granted (for
  example by a member, who is always narrowed to read and write), or Claude is
  reusing an older grant. Reconnecting alone does not add the scope: revoke the
  Keelen grant in the dashboard, reconnect as the workspace owner, and approve
  the full requested set.
- **Connector shows an error immediately after adding the URL.** Both
  `/claude/mcp` and `/claude/mcp/` are served directly, with no redirect, so
  the trailing slash is never the cause. Double-check the URL has no typos and
  try removing/re-adding the connector.
- **Changes don't seem to take effect.** Fully disconnect/remove and re-add
  the connector rather than editing a header in place, if the UI doesn't
  offer an explicit reconnect.
