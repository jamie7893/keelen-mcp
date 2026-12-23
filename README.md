# keelen-mcp

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-jamie7893-keelen-mcp-d36bce96/badge.svg)](https://www.tensorblock.co/mcp/servers/github-jamie7893-keelen-mcp-d36bce96)

**Keelen runs Claude Code, Codex, GLM, Kimi or Grok on the backlog in your
GitHub repository and opens pull requests for you to review.**

Keelen is an AI coding agent for GitHub. Queue requests and it turns them
into a standing roadmap, plans each task with acceptance criteria, runs
checks and opens pull requests in your repository. It keeps working on queued
requests while you are offline, and you choose the approval and merge
controls. Use it to build apps and internal tools or to keep a defined
backlog moving.

This repository documents the hosted MCP server that lets you steer that work
from your chat in Claude Code, Claude Desktop, Cursor, Windsurf, the Codex
CLI or any MCP client.

Paste [SETUP.md](SETUP.md) into a compatible MCP client and say **"set me up."**
Your agent guides account setup and project creation. You confirm your email
and complete AI credential connection, GitHub approval and any billing steps
in the browser. Once connected, use chat to submit requests, set priorities
and answer questions about the work.

Use your own supported **AI subscription or API key** with Claude Code,
Codex, GLM, Kimi or Grok. Keelen adds no markup to AI usage.
[See how the MCP workflow works](https://keelen.ai/mcp-server/?utm_source=mcp-server&utm_medium=github-readme&utm_campaign=readme).

This repo is documentation only. It describes the hosted [Model Context
Protocol](https://modelcontextprotocol.io) (MCP) server at
`https://keelen.ai/mcp`. Keelen runs the coding workflow as a hosted service;
this repository contains its documentation and client configuration examples.

![Recorded Keelen MCP setup walkthrough](keelen-setmeup.gif)

The recording shows an earlier setup flow. Follow the current instructions
below for account verification and browser approvals.

## What it does, in one example

You type one request in your chat. Keelen does the rest and you review a
pull request.

1. You say what you want. "Add a CSV export button to the orders page."
   Your agent calls `submit_request` with those words.
2. Keelen reads the request and turns it into roadmap items. This takes
   about five minutes. Your agent checks progress with `get_request_status`.
3. If Keelen needs a detail from you, it asks a question. You answer in
   chat and your agent sends the answer with `answer_request`.
4. Keelen plans each task with acceptance criteria, writes the code in a
   sandbox and runs the checks.
5. A pull request opens in your GitHub repository. You read it and merge
   it, or you let it merge after the required checks pass. That choice is
   yours for each project.

You can close your laptop after step 1. Queued work carries on without you.

## See real pull requests

You can read what the output looks like before you sign up. Keelen's GitHub
app opened and merged 33 pull requests in
[`jamies-labs/halcyon`](https://github.com/jamies-labs/halcyon), a public
MIT licensed repository, from 26 to 31 August 2026.

- [All 33 merged pull requests](https://github.com/jamies-labs/halcyon/pulls?q=is%3Apr+is%3Amerged+author%3Aapp%2Fkeelen-connect)
- [One example, with the commits, the tests and the passed check](https://github.com/jamies-labs/halcyon/pull/39)

Halcyon is Keelen's own demo project. It is not a customer project and it
is not a promise of output for your repository. Count only the pull
requests authored by `app/keelen-connect`; the repository also holds work
written by hand and by other tools.

## Work you can hand over

- Build an app or progress the fixes, tests and small features on a solo
  project's roadmap.
- Build an internal request portal, reporting dashboard or integration while
  you focus on your main work. Deployment, colleague sign in and access rules
  belong to the software you build and the hosting you choose.
- Queue defined work for a team or client repository, including outside
  staffed hours, then review the resulting pull requests and decisions.
- Run Security, Legal and Controls reviews, triage findings and send selected
  code work into the roadmap. These are bounded reviews, not penetration
  tests, legal advice or certification. Repeated reviews can be triggered
  through MCP by your own agent or external scheduler; Keelen has no built in
  scan scheduler.

These are example uses, not customer deployments or ready made templates.
You set priorities and choose plan approval, manual merge or other supported
controls for each project. Keelen checks changes before they can merge and
holds failed checks. Capacity, provider limits, missing information and
decisions can pause progress; a queue is not a promise of finished work by a
particular time.

## AI engines and credentials

Connect credentials in the Keelen dashboard, never in the MCP chat. The
workspace API key used by your MCP client is separate from these credentials.

| AI engine | Supported connection |
| --- | --- |
| Claude Code | Claude Pro or Max sign in, or an Anthropic API key |
| Codex | ChatGPT sign in, or an OpenAI API key |
| GLM | Z.ai API key |
| Kimi | Kimi Code membership key or Moonshot Open Platform API key |
| Grok | SuperGrok sign in or xAI API key |

Engine availability can differ by role. Grok here means the coding engine;
it does not establish Grok Bot compatibility as an MCP client. The
OpenRouter coding-engine route remains limited to Keelen's own test and
benchmark projects and is not enabled for customer repositories. Separately,
when hosted chat is enabled and the workspace owner permits model processing,
Keelen funds hosted chat inference through OpenRouter and DeepInfra.

## Connect and set up

For a headless / API-key client (including Claude Code with a bearer key),
connect the full surface without a token first, then hand your agent the
setup instructions:

```
claude mcp add --transport http keelen https://keelen.ai/mcp
```

Then paste the contents of [`SETUP.md`](SETUP.md) into your agent and say
**"set me up"**. It will ask for your email and the verification code that
lands in your inbox. It then guides you through connecting an AI engine,
approving GitHub access, creating or importing a project, and provisioning.
Follow the dashboard links for the steps that require your browser.

The whole flow on one page, with the 50-second demo:
<https://keelen.ai/mcp-server/?utm_source=mcp-server&utm_medium=github-readme&utm_campaign=setup>

Using a different client? See the per-client guides:

- [Claude Code](clients/claude-code.md)
- [Claude Desktop](clients/claude-desktop.md)
- [Codex](clients/codex.md)
- [Cursor](clients/cursor.md)
- [Windsurf](clients/windsurf.md)
- [Generic / other MCP clients](clients/generic.md)

## Claude (connector and Claude Code plugin)

Claude connects through OAuth — there is no API key to paste. Add the
connector by URL and sign in through the browser consent page as the workspace
owner:

- **Claude (web, Desktop, mobile) / MCP connector:** `https://keelen.ai/claude/mcp`
- **Claude Code:** `claude mcp add --transport http keelen https://keelen.ai/claude/mcp`

Keelen's `/claude/mcp` asks for read, write and admin at connect. The workspace
owner sees **Approve** (all requested permissions, including admin) or
**Deny**; a member is narrowed to read and write. There is no individual admin
checkbox. Admin covers the destructive lifecycle tools `archive_project`,
`delete_project`, `rollback_roblox_place`, and `open_dashboard`, which mints a
live owner dashboard session. Refreshing or toggling the connector does NOT
add scopes: to get admin on an existing connection, revoke the Keelen grant in
the dashboard and reconnect so Claude starts a fresh authorization. Claude
Code completes OAuth through a localhost callback on a randomly assigned port.

`https://keelen.ai/claude/mcp` is the Claude directory surface. It omits two
tools, so it always exposes **47 tools**: `get_billing` (billing is handled in
the Keelen dashboard) and `project_digest`. The full surface, including both
of those tools, is `https://keelen.ai/mcp` — use it for the headless /
API-key path described above.

This repository is also the Claude Code plugin bundle. Two manifest pairs ship
here and point at different surfaces:

| Files | Ecosystem | MCP surface |
| --- | --- | --- |
| `.claude-plugin/plugin.json` + `.mcp.json` | Claude Code plugin | `https://keelen.ai/claude/mcp` |
| `plugin.json` + `mcp.json` | agent-plugins.org | `https://keelen.ai/mcp` |

The Claude Code plugin is installable from Anthropic's plugin directory once
it is listed there; until then the per-client setup above is the supported
path. Guides: [Claude Code](clients/claude-code.md),
[Claude Desktop](clients/claude-desktop.md).

Building a Roblox game? Keelen can generate art, audio, meshes, skyboxes, and
animated characters from plain-language requests — see
[`roblox-assets.md`](roblox-assets.md).

## Tools (abbreviated)

The server exposes 49 tools. Two work with no key at all (`signup`, `verify_email`);
other tools need authentication. `stop_iteration`, `requeue_for_review` and `answer_planning_question` require a personal owner OAuth connection; workspace keys cannot call them. Full reference with
parameters and behavior: [`TOOLS.md`](TOOLS.md).

| Group | Tools |
| --- | --- |
| Getting started | `signup`, `verify_email` |
| Onboarding | `get_onboarding_status`, `open_dashboard`, `connect_github`, `list_github_repos`, `import_project`, `get_provisioning_status`, `get_billing` |
| Projects & roadmap | `project_digest`, `list_projects`, `create_project`, `archive_project`, `delete_project`, `submit_request`, `get_request_status`, `answer_request`, `refine_request`, `set_product_vision`, `set_product_goal`, `get_product_vision`, `get_product_goal`, `list_roadmap`, `reorder_roadmap`, `cancel_roadmap_item`, `clear_horizon_pin`, `project_status`, `list_escalations`, `answer_planning_question`, `resolve_escalation`, `retry_blocked_task`, `requeue_for_review`, `rearm_roadmap_item`, `resolve_platform_regression`, `replan_task`, `remove_cancelled_dependency`, `close_task`, `stop_iteration`, `control_scheduler`, `rollback_roblox_place`, `list_steering_rules`, `approve_steering_rule`, `retire_steering_rule`, `retire_steering_rules` |
| Reviews | `run_security_review`, `run_legal_exposure_review`, `get_legal_exposure_findings`, `run_control_gap_review`, `get_control_gap_findings` |

The server speaks MCP protocol revision `2026-07-28` as well as the earlier
handshake revisions, from the same endpoint — no client action is required
either way. Details in [`clients/generic.md`](clients/generic.md#protocol-support);
notable contract changes are recorded in [`CHANGELOG.md`](CHANGELOG.md).

[Portfolio Manager 0.4.1](PORTFOLIO-MANAGER.md) is the manual template for managing
selected existing public or private projects. Open the
[published 0.4.1 template](https://x.ai/bot/gvegGULyBESU9brTeOM_r) and follow the guide to
connect your own account. The separate Portfolio OAuth surface is available.
The [portfolio reference](PORTFOLIO.md) documents its scoped interface and optional
0.4 management features. Delegated actions require additional owner opt-in and
are not enabled by copying the manual template; manual management reads use the
selected-project consent. The primary MCP setup above is unchanged.

## FAQ

**Is my code touched before I agree to anything?** No. Connecting the MCP
server tokenless only lets you sign up and verify your email — it can't see,
read, or modify any repository. `connect_github` requires an explicit
GitHub App install you approve in your browser, and every following build
runs inside an isolated per-tenant sandbox scoped to your own workspace.

**What does it cost?** Signing up, connecting GitHub, and creating a project
are all free. Actually running the autonomous loop (compute) requires an
active subscription — `get_billing()` returns a Stripe checkout link the
moment you're ready. A free/unpaid workspace can do everything up through
project creation. Work can start once billing is active,
the project's loop is enabled and its setup requirements are satisfied.

**How do I revoke access?** Every key minted through this flow (or the
dashboard) can be individually revoked. Go to your Keelen dashboard →
**Settings → API keys** and delete the key. Revoking takes effect
immediately; your agent will need a fresh key (rerun the signup flow, or
mint a new one from the dashboard) to keep calling the server.

See [`SECURITY.md`](SECURITY.md) for the full security model: what the MCP
server can and can't reach, rate limits, and key handling.

## Support

Questions or issues: **support@keelen.ai**
