# Keelen MCP tools

Full reference for all 49 tools exposed by `https://keelen.ai/mcp`. Most
tool responses include `next_action` (and usually `next_step`) — follow it;
polling loops are your responsibility, the server does not push updates.

**Polling:** a `next_action` of `wait` is paired with `poll_after_seconds`
whenever there is a tool to poll — re-check that many seconds later (300 for
intake threads, 10 for provisioning). A `wait` carrying **no**
`poll_after_seconds` has nothing to poll over MCP. Five cases produce one: a
successful `run_security_review` (its findings land on the project's Security
review page rather than in a tool response), a successful
`run_legal_exposure_review` (same reason, on the project's Legal page), a
successful `run_control_gap_review` (same reason, on the project's Controls
page), an **errored** `get_provisioning_status` (fix the reported cause, then
re-check — polling again without fixing it will not change the result), and any
rate-limited tool below. Report those to the user instead of looping.

**Rate limits:** `create_project`, `run_security_review`,
`run_legal_exposure_review`, and `run_control_gap_review` each start billable
machine work, so every
workspace gets a bounded number of calls per hour — see [the table in `SECURITY.md`](SECURITY.md#rate-limits). Past the
limit the tool returns `ok: false` with `next_action: "wait"` and no
`poll_after_seconds`, and starts nothing. Tell the user and try again after
the hour rolls over. Every other tool is a read or a row update (plus the
credential-use write described under "Annotation hints"), and is uncapped beyond
your workspace's normal API limits.

## Annotation hints

Every tool carries the four MCP behaviour hints (`readOnlyHint`,
`destructiveHint`, `idempotentHint`, `openWorldHint`). They describe the COMPLETE
call, not only the business row it ends up writing:

- **No authenticated tool is strictly read-only.** Resolving the
  `Authorization` header persists a credential-use timestamp on every
  authenticated call, so even a listing mutates state we hold. `readOnlyHint` is
  `false` for every tool.
- **`idempotentHint` is `false` for every tool too**, for the same reason plus
  the tools that mint a credential, start a new review run, or send email. Where
  a tool below says "idempotent", that is a BUSINESS-level replay guard — a
  second call does not double-apply the business change — not a promise about the
  whole endpoint.
- **`destructiveHint` marks an irreversible or materially destructive outcome,
  including an indirect effect** — destroyed worker process state, a permanent
  purge, an invalidated one-time credential. A reversible setting or update is
  not automatically destructive: `archive_project` is destructive because
  stopping its in-flight workers destroys their process state even though the
  project row can be restored, while `cancel_roadmap_item`, `reorder_roadmap`
  and `clear_horizon_pin` are not destructive because their state changes are
  safely reversible.
- **Open-world means public, unowned scope** — public repositories and package
  registries, arbitrary email recipients, live Roblox players. A private GitHub
  installation, our Stripe account, or an engine account we hold a credential for
  does not make a tool open-world by itself.

Every tool also carries a human-readable `title`: a short (at most 40
characters) behavior-accurate name served both as the tool's top-level `title`
and inside its `annotations`. Titles come from the same audited registry as the
hints, so a missing, duplicated or malformed title fails the listing instead of
being served.

## Tool surfaces

Three surfaces serve the same tool objects with different exclusions:

| Surface | URL | Tools | Omits |
| --- | --- | --- | --- |
| Primary | `https://keelen.ai/mcp` | 49 | — |
| ChatGPT plugin | `https://keelen.ai/chatgpt/mcp` | 47 | `get_billing`, `project_digest` |
| Claude | `https://keelen.ai/claude/mcp` | 47 | `get_billing`, `project_digest` |

Billing for the ChatGPT plugin and Claude surfaces is handled in the Keelen
dashboard; the primary surface is the only one that serves `get_billing`.

## The `next_action` registry

`next_action` is **always a string**, drawn from this closed set. Structured
direction rides sibling fields (`next_tool`, `poll_after_seconds`) — the field
itself never changes type, so you can read it the same way on every tool.

| value | what it means | sibling fields |
| --- | --- | --- |
| `wait` | Nothing for you to do yet. | `poll_after_seconds` when there is a tool to poll; absent means report to the user (or fix the reported provisioning error and re-check) and do **not** loop. |
| `answer_questions` | Intake needs clarification. | `questions` — call `answer_request` with one answer per question. |
| `done` | Terminal success. | — |
| `cancelled` | Terminal; nothing was produced. | — |
| `failed` | Terminal failure. | `intake_failure_reason` |
| `approve_plan` | A planned request's plan awaits the user's approval. Ask the user to approve it or request changes in the Keelen dashboard; there is no MCP tool for this decision. | `stage`, `plan_cycle`, `max_cycles` |
| `call_tool` | Call the MCP tool named in `next_tool`. | `next_tool` |
| `browser` | Send the user a URL to open in a browser. | the URL field named in `next_step` (`checkout_url` / `login_url` / `install_url`) |
| `collect_code` | Ask the user for the 6-digit code emailed to them. | — |
| `save_key_and_reconnect` | Store the reveal-once key in your client config, then reconnect. | `api_key` |
| `none` | Nothing to do. | — |

Thread tools (`submit_request`, `get_request_status`, `answer_request`,
`refine_request`) use only the first five values, plus `approve_plan` from
`get_request_status`.

Two tools work with no key configured at all. Every other tool requires the
`Authorization: Bearer <api_key>` header described in [`SETUP.md`](SETUP.md)
and [`SECURITY.md`](SECURITY.md).

## Getting started (no account yet)

### `signup`

**Params:** `email: str`

Creates a Keelen account for `email` (or, if the email already has one,
silently reuses it — the response is identical either way, so this call also
works as agent-driven login for an existing user). Emails a 6-digit
verification code that expires in 15 minutes. Rate-limited per email and per
IP; call it again any time to resend a fresh code. Each new code invalidates the
previous one, and every call writes the per-email and per-IP rate-limit counters.

**Agents: ask the user for `email` and wait for their reply before calling
this.** Never infer the address from your client profile, the logged-in
account, `git config`, or any other ambient source; if you already hold a
candidate, echo it back and get an explicit yes first. Because this call also
logs an existing user in, a guessed address signs them in to whatever workspace
owns it, and the rest of setup then mints an API key on, and creates a project
in, an account they did not choose.

**Auth:** Unauthenticated.

### `verify_email`

**Params:** `email: str`, `code: str`

Redeems the 6-digit code from `signup` for a reveal-once workspace API key.
The code allows 5 attempts before it's dead — call `signup` again for a
fresh one if you run out. The returned `api_key` is shown exactly once and
must be stored only in your MCP client's own configuration (never in a repo
or file) as the `Authorization: Bearer <api_key>` header for this server;
reconnect after saving it.

**Auth:** Unauthenticated.

## Onboarding

### `get_onboarding_status`

**Params:** none

Reports where onboarding stands — `engine_connected`, `github_connected`,
`project_count`, `payment_status` — plus `next_action` / `next_tool` /
`next_step` telling you exactly what to do next: `next_action` is `call_tool`
(call the tool named in `next_tool`, following the `next_step` prose) at every
incomplete step, and `done` once onboarding is finished. Loop this between
every onboarding step until `step` reports `"done"`.

The engine connection step has the legacy name `claude` for all five
supported engines: Claude Code, Codex, GLM, Kimi, and Grok. At that step,
`next_tool` is `open_dashboard`; call it to obtain the `login_url` for the
user. `get_onboarding_status` itself does not return a dashboard login link.
The project selection steps are `repo` and `configure`; their `next_tool`
is `list_github_repos`, after which the user chooses import or creation.

`engine_connected` means a credential is stored for at least one supported
engine. It is a presence flag, not a live provider health check; an expired
sign-in can still require reconnection in the dashboard.

`github_connected` is a PRESENCE flag: it says a GitHub connection was made for
this workspace, not that the loop can read a given repository right now. A
connection can be present while a lane fails every read (the app was removed
from the repository's account, the repository moved). For live health read
[`project_status`](#project_status)'s `pm_lane.repo_access`.

> **Deprecated:** before 2026-07-29 this tool returned `next_action` as an
> object (`{kind, tool, instructions}`) rather than a string — the only tool
> that did. That object is still echoed as `next_action_detail` for
> compatibility and **is removed on 2026-10-29**. Read
> `next_action` / `next_tool` / `next_step` instead. See
> [`CHANGELOG.md`](CHANGELOG.md). Also returns a `usage` block (monthly iteration pool used/included,
today's count vs the daily cap, machine-hours vs the monthly cap, and the
tier's concurrent-machines / scheduled-projects caps with the live
scheduled-project count) so capacity-aware clients can check headroom before
starting work; `0` means unlimited (`-1` for `scheduled_projects_cap`). That
block is retained for compatibility and its fields are unchanged.
`iterations_today` is the effective count the spawner enforces: an expired daily
window (a non-null reset timestamp strictly in the past) reports `0` with
`iterations_today_reset_at` set to the next UTC midnight, while a `null` reset
timestamp reports the stored count and `null` (that count is still in effect).

`usage_display` is the field to present to the user. It has `monthly`, `daily`
and `machine` entries, each with `percent_used` (a whole percent from 0 to 100,
or `null` when the cap is unlimited), `unlimited`, `awaiting_checkout`,
`reset_at` and a ready-to-show `summary` such as
`Monthly usage 42% · resets 2026-11-01`, `Today 42% · resets 00:00 UTC` or
`Machine usage 42%`. `awaiting_checkout` is set on every block when the account
has no monthly plan yet (a zero monthly cap on a non-enterprise tier), and the
summaries read `Awaiting checkout`; otherwise a zero daily or machine cap reads
`Unlimited`. Without a monthly reset date the summary reads
`reset date unavailable`. Its `guidance` field says to show these summaries and
not quote the legacy `usage` counters: usage is a percentage of the plan, and
pull-request counts are estimates.

**Auth:** Bearer token.

### `open_dashboard`

**Params:** none

Mints a one-click, pre-authenticated dashboard sign-in link for the
workspace owner. Because this server already authenticated the owner, the
returned `login_url` (a `/login?token=…` deep link) signs the user straight
into the dashboard — no email round-trip, no password — and lands them where
onboarding left off (the engine-connect screen when that's the current step).
Use it whenever the user needs the dashboard: connecting an engine,
updating a billing card, or opening a project page. The link is
single-use and expires in 15 minutes — call it again for a fresh one.

The dashboard supports these engine connection methods:

| Engine | Connection methods |
| --- | --- |
| Claude Code | Claude Pro/Max subscription token or Anthropic API key |
| Codex | ChatGPT subscription sign-in via an `auth.json` upload, or OpenAI API key |
| GLM | Z.ai API key |
| Kimi | Kimi Code membership key or Moonshot Open Platform key |
| Grok | SuperGrok sign-in via an `auth.json` upload, or xAI API key |

The user connects these credentials only in the dashboard. Never ask for
them in chat or pass them to an MCP tool. Connecting the Grok coding engine
does not connect a Grok Bot MCP client.

**Auth:** Bearer token.

### `connect_github`

**Params:** none

Mints a GitHub App install link (`install_url`) for the workspace. Send it
to the user to open in their browser; they pick the account/org and approve
the install, then land on a confirmation page. The link expires in 10
minutes — call this again for a fresh one. Poll `get_onboarding_status()`
afterward until `github_connected` is true.

**Auth:** Bearer token.

### `list_github_repos`

**Params:** none

Lists the CALLER's own GitHub-visible repositories (`full_name`,
`default_branch`, `private`, `language`, `pushed_at` for each). For an OAuth
connector that is the connected member; for a static workspace key it is an
eligible active owner. A successful, complete listing publishes a caller-bound
proof valid for 10 minutes, and that proof is what authorizes `import_project`
by the same caller. Reading the list can mint a short-lived GitHub installation
token, so this is not a pure read. Use a returned `full_name` with
`import_project`. Returns an error if GitHub isn't connected yet — call
`connect_github()` first. Provider failures are translated into typed,
actionable errors instead of passing GitHub's response through: a missing or
suspended GitHub App installation, a revoked OAuth token, or a non-rate-limit
permission denial returns `409` naming `connect_github()`; a recognized rate
limit returns `429`; other provider failures return `502`; a timeout or
transport failure returns `503`.

**Auth:** Bearer token.

### `import_project`

**Params:** `repo_full_name: str`, `engine: str | None` (`claude_code` |
`codex` | `glm` | `kimi` | `grok`; omitted means automatic selection),
`build_description: str | None`, `project_kind: str | None`, `stack: str |
None`, `preview_command: str | None`

When `engine` is omitted, Keelen selects from the workspace's connected
engines in this order: Claude Code, Codex, GLM, Kimi, then Grok. If none is
connected, it falls back to Claude Code. Pass `engine` explicitly to choose
among multiple connections. This selection uses credential presence, not a
live provider health check; a selected engine can still need reconnection.

Connects an EXISTING GitHub repository as a Keelen project. This is the
counterpart of `create_project` — use `import_project` when the repository
already exists, and `create_project` only to scaffold a brand-new one.

Import requires that the SAME caller listed the repository with
`list_github_repos` within the last 10 minutes, OR that the workspace already
holds a valid repository grant. An absent or expired authorization returns
`repository_access_required`; call `list_github_repos` again, then retry.
Missing, expired, foreign and nonexistent repositories share that same generic
denial, so the tool never reveals whether a guessed repository exists.

`build_description` is optional but strongly recommended: it is submitted as
the project's first Request, so the loop has work. An imported project with no
Request sits idle until you call `submit_request(project_id, ...)`.

`project_kind` is optional and auto-detected when omitted. **Pass it when the
repository is a monorepo (apps in subdirectories) or uses a stack with no
standard root manifest (Java, Ruby, PHP, .NET, Elixir).** Detection resolves
those to `unknown`, and `unknown` blocks the project's dev lane until someone
overrides it. A value you pass is authoritative and is never overwritten by
later auto-detection. Allowed values: `library`, `node_library`,
`python_library`, `service`, `cli`, `web_app`, `godot_game`, `roblox_game`,
`mobile_app`, `unknown` (an explicit `unknown` is a deliberate reset that
re-enables auto-detection). `stack` is the optional language axis — `python`,
`node`, `rust`, `go`, `cpp` — for a kind that does not imply one.

`preview_command` is **required** when `project_kind` is `web_app` (the command
that serves the app locally, e.g. `npm run dev`); elsewhere it is optional and
overrides the detected command.

#### Imported mobile apps (Expo)

A root **Expo** repository imports as `mobile_app` under a conservative,
Expo-only contract. Recognition requires a root `package.json` declaring both
`expo` and `react-native` plus root Expo config evidence, resolved in
documented precedence order (first present wins): dynamic app.config.ts,
app.config.mts, app.config.cts, app.config.mjs, app.config.cjs, app.config.js
by FILENAME PRESENCE only, then static app.config.json, then app.json. Imported
config is inspected as data and never executed; a nested config, config-free
Expo package, ordinary Node package, or unreadable root probe does not qualify
— unreadable evidence stays `unknown` instead of manufacturing a mobile
result. Mobile is a Node toolchain whose automated QA is the detected
`test_command`; it has no preview command and therefore no browser or native
verification. This recognition phase is Expo-only: mobile creation is
unavailable until R2 (`create_project` refuses `mobile_app` with
`mobile_creation_unsupported`), and browser activation, export readiness and
native verification are outside this item. When detection cannot qualify the
repository, pass `project_kind: "mobile_app"` (optionally `stack: "node"`)
yourself; a supplied pick is authoritative and preserved against later
auto-detection. Picking the kind derives the `test_command` QA default — a
kind-derived default, not explicit QA ownership; explicit QA ownership is a
deliberate test-command choice in the dashboard QA setup.

Business-level replay guard: importing the same live repo twice returns the
existing project with `already_exists: true` rather than erroring (the complete
call is not idempotent; see "Annotation hints"). Re-importing a SOFT-DELETED repo
restores that deleted row in place — it does not create a fresh project — and
restored queued work can include refinement that deletes tasks. Follow the
returned `next_step` and poll
`get_provisioning_status(project_id)` after the returned
`poll_after_seconds`. If your plan has no scheduled-project allowance the
project is still created but with the loop OFF, and `next_action` is
`call_tool` with `next_tool: "get_billing"` instead. (That arm also still
carries a deprecated `tool` key alongside `next_tool`; it is removed
2026-10-29 — see [`CHANGELOG.md`](CHANGELOG.md).)

**Auth:** Bearer token.

### `get_provisioning_status`

**Params:** `project_id: str`

Reports first-launch provisioning progress for a freshly created or imported
project: an overall status (`provisioning` | `ready` | `errored`), a
multi-stage checklist, and a human-readable error description if something
failed. Reaching `"ready"` also persists the owner's onboarding-completion state,
so the poll is not a pure read. Poll roughly every 10 seconds while `overall` is
`"provisioning"`, and stop when it is `"ready"`. An `"errored"` result carries no
`poll_after_seconds` — polling again will not change it — so fix the reported
cause (the dashboard / a named credential / turning the project's scheduler on)
and then call the tool again to confirm.

**Auth:** Bearer token.

### `get_billing`

**Params:** `plan: str` (`starter` | `pro` | `agency`, default `starter`)

Reports billing status and, when the workspace needs a new subscription,
returns a Stripe `checkout_url`: send it to the user to open in a browser.
After payment, follow `get_onboarding_status`. A project created with its
loop off still needs `control_scheduler(project_id, "enable")` to start
work. If a past payment failed (`payment_status` is `past_due`), this returns no
checkout link — the fix is to update the card on the dashboard billing page,
not to start a new subscription.

**Auth:** Bearer token.

## Projects & roadmap

### `list_projects`

**Params:** none

Lists the caller's Keelen projects (id, repo, status, kind, scheduler
on/off). Deleted projects are excluded, so a caller reconciling against
this listing never re-acts on a project it already removed.

**Auth:** Bearer token.

### `create_project`

**Params:** `name: str`, `build_description: str`, `project_kind: str`,
`private: bool` (default `true`), `preview_command: str | None`,
`org: str | None`, `engine: str | None`, `ci_runs_on: list[str] | None`,
`framework: str | None`

`engine` accepts `claude_code`, `codex`, `glm`, `kimi`, or `grok`. When
omitted, it uses the same connected-engine selection as
[`import_project`](#import_project).

Scaffolds a brand-new GitHub repository from scratch, creates a bootstrap
Keelen project for it, and submits `build_description` as the project's
first Roadmap Request. `project_kind` is required (e.g. `web_app`,
`library`, `service`, `cli`, `godot_game`, `roblox_game`); `preview_command`
is required when `project_kind` is `web_app`. Pass `org` to create the repo
inside a GitHub organization instead of a personal account. Poll
`get_request_status` with the returned `thread_id`. On the rare arm where the
project was created but its first Request failed to submit, there is no
`thread_id` and `next_action` is `call_tool` with
`next_tool: "submit_request"` — call `submit_request(project_id, text)` with
the build description to start intake.

`mobile_app` is not a creation kind in this phase: mobile creation is
unavailable until R2, so a `mobile_app` request returns
`mobile_creation_unsupported` before any repository or project is created.
Imported Expo repositories are recognised through
[`import_project`](#import_project) instead.

Pass `ci_runs_on` to point the scaffolded CI workflow at your own runners,
e.g. `["self-hosted", "linux", "x64", "my-fleet"]`. Omit it to inherit your
workspace default, which falls back to GitHub-hosted `ubuntu-latest`. Labels
that no registered runner in `org` carries are rejected up front, because
GitHub queues such a job indefinitely rather than failing it.

Pass `framework` to pick the frontend rails of a `web_app` — `vite` (the
default: a vanilla-TypeScript SPA) or `next` (a Next.js app-router app). The
scaffold ships the matching build config, entry shell, and dependencies, so the
first iteration starts from a repo that already builds and serves. `framework`
is only valid with `project_kind: "web_app"`; passing it with any other kind is
rejected.

If scaffolding fails after the repository has been created, this tool deletes
that just-created repository so a retry can reuse the name.

For a `roblox_game` project, Keelen can auto-generate game assets (images,
audio, meshes, skyboxes, animated characters) from plain-language asset
requests — you describe the asset, the loop declares and generates it and wires
it into the game. See [`roblox-assets.md`](roblox-assets.md).

Rate-limited: **10 calls per hour per workspace**. Past the limit the call
returns `ok: false` with `next_action: "wait"` and creates nothing — no repo,
no project, no Request. Report it to the user; do not retry in a loop.

**Auth:** Bearer token.

### `archive_project`

**Params:** `project_id: str`

Archives a project — stops any in-flight machine, then drops the project out of
the per-tier project cap (freeing a slot for a new project) and stops the loop
dispatching it. Stopping a machine destroys the running process state, and
restoring the project later cannot bring that execution back — which is why this
is destructive even though the project row itself can be restored from the
dashboard. The project and its history are kept and can be restored from the
dashboard project page; a business-level replay guard makes re-archiving a
no-op, but `idempotentHint` is still `false` because every authenticated call
writes credential-use state. Prefer this over `delete_project` unless you
specifically want the project gone. Owner-scoped (an MCP key is owner-only); a
project not in your workspace 404s.

**Auth:** Bearer token.

### `delete_project`

**Params:** `project_id: str`

Soft-deletes a project (the harder option) — stops any in-flight machine, then
removes it from `list_projects`, frees its slot, and stops the loop dispatching
it. It ALSO permanently purges the project's stored review artifacts. The row is
retained for audit and re-importing the repo restores that deleted row in place;
unlike `archive_project` there is no in-tool restore, the purged artifacts are
gone for good, and the stopped workers' process state cannot be recreated. A
business-level replay guard makes a second delete a no-op. Owner-scoped; a
project not in your workspace 404s.

**Auth:** Bearer token.

### `submit_request`

**Params:** `project_id: str`, `text: str` (max 16,000 characters)

Submits one free-form Roadmap Request — a single feature or intent per
call — which enters the PM intake pipeline exactly like a web-submitted
request. Split a multi-feature ask into separate calls. Poll
`get_request_status` with the returned `thread_id`.

Placement: intake puts every new roadmap item at the BACK of the queue, behind
every queued item. Parked or capped items ahead of it are skipped by the
expand picker and do not delay it. If the new work must run before other
electable items, call `reorder_roadmap` after intake finishes;
`get_request_status` reports where each item landed.

**Auth:** Bearer token.

### `get_request_status`

**Params:** `project_id: str`, `thread_id: str`

Reports intake status for a submitted request. Intake runs on an async
cadence (roughly every 5 minutes), so poll periodically rather than in a
tight loop. `next_action` is one of `wait`, `answer_questions`, `done`,
`cancelled`, `failed`, or `approve_plan` — the thread-tool subset of the
[`next_action` registry](#the-next_action-registry).

When the project runs a plan stage, a request is planned (and its plan
reviewed) before any roadmap item exists. Such a request carries three more
fields; a request without a plan stage carries none of them:

| Field | Meaning |
|---|---|
| `stage` | `intake`, `planning` (a plan is being written), `plan_review` (a plan is being reviewed), `awaiting_plan_approval`, `plan_escalated` (the owner must decide on a needs-you card), `plan_failed`, `done`, `cancelled`, `failed`, or `refining` |
| `plan_cycle` | the AI planning cycle the request is on; `null` before planning starts |
| `max_cycles` | the project's cycle budget (1–3) |

While the stage is `awaiting_plan_approval`, `next_action` is `approve_plan`:
ask the user to approve the plan or request changes in the Keelen dashboard
(the request's Plan panel on the Roadmap tab, or the Reviews queue). There is
no MCP tool for this decision yet. While it is `plan_escalated` or
`plan_failed`, `next_action` stays `wait` without `poll_after_seconds`: report
it to the user instead of polling.

While `next_action` is `wait` and the request is still in intake, two extra
fields say *why* the intake lane is idle and *when* it next acts, so a normal timed wait is distinguishable from a
stall:

| Field | Meaning |
|---|---|
| `intake_lane_reason` | `debounce` (waiting out the quiet period after your most recent submit), `in_flight` (a batch is running now), `daily_cap` (the per-project daily thread cap is reached), `backoff` (a timed hold after an upstream quota limit), `no_pending` (nothing queued), `spawn` (eligible — the next tick takes it) |
| `intake_next_eligible_at` | ISO-8601 UTC instant the wait ends, for the timed reasons (`debounce`, `backoff`, `daily_cap`). `null` for the others, whose end is not a knowable instant |

A batch of submissions restarts the `debounce` window on each one, so several
requests sent together begin processing a few minutes after the **last** of
them — that is normal, and `intake_next_eligible_at` is the moment to expect it.
`control_scheduler(project_id, "process_now")` durably prioritizes the project
and immediately attempts the batch. It reports a typed gate instead of claiming
that a blocked batch will start.

When `next_action` is `done` and the request produced roadmap items, the
response carries `roadmap_placement`, one entry per item that is still queued,
and `next_step` says the same in a sentence:

| Field | Meaning |
|---|---|
| `queue_position` / `queued_total` | the item's 1-based position in the expand queue |
| `queued_ahead` | how many queued items sit ahead of it |
| `electable_ahead` | how many of those the expand picker would actually elect first — parked, capped, cooling and intake-pending items are skipped and do not count |
| `electable` / `skip_reason` | whether the picker would elect this item now, and if not why (see `list_roadmap`) |

`electable_ahead: 0` means the item is next to expand and no reorder is
needed. A positive value means `reorder_roadmap` is required if it must run
before those items.

**Auth:** Bearer token.

### `answer_request`

**Params:** `project_id: str`, `thread_id: str`, `answers: list[{idx: int,
answer_md: str}]`

Answers a thread's clarifying questions (thread must be awaiting answers).
Answer every question exactly once, referencing the `idx` values from
`get_request_status`. Moves the thread back into intake; poll
`get_request_status` again afterward. Answering again replaces the stored answer
content for those questions and requeues intake.

**Auth:** Bearer token.

### `refine_request`

**Params:** `project_id: str`, `thread_id: str`, `feedback_md: str`
(1–2000 characters)

Refines a completed thread's generated roadmap items with follow-up
feedback (maximum 5 refinements per thread). Each refinement re-plans the
thread's items and can edit or hard-delete the task rows generated earlier, so
treat it as destructive. Poll `get_request_status` to
see the revised items.

**Auth:** Bearer token.

### `set_product_vision`

**Params:** `project_id: str`, `vision_md: str`

Sets a project's product vision, which is prepended to every PM/dev/QA
iteration prompt as project context.

This REPLACES the whole document; it does not append. Read the current text
with [`get_product_vision`](#get_product_vision) first, edit it, and set the
full result back.

**Auth:** Bearer token.

### `get_product_vision`

**Params:** `project_id: str`

Reads a project's current product vision. Returns `{project_id,
product_vision_md, updated_at}`; `product_vision_md` is `null` when no vision
has been set. Call this before `set_product_vision` — the setter replaces the
whole document, so writing without reading first discards whatever the user
already recorded.

**Auth:** Bearer token.

### `set_product_goal`

**Params:** `project_id: str`, `goal_md: str`

Sets a project's product goal, which is prepended to every PM/dev/QA
iteration prompt as project context alongside the vision.

This REPLACES the whole document; it does not append. Read the current text
with [`get_product_goal`](#get_product_goal) first, edit it, and set the full
result back.

**Auth:** Bearer token.

### `get_product_goal`

**Params:** `project_id: str`

Reads a project's current product goal. Returns `{project_id,
product_goal_md, updated_at}`; `product_goal_md` is `null` when no goal has
been set. Call this before `set_product_goal` — the setter replaces the whole
document, so writing without reading first discards whatever the user already
recorded.

**Auth:** Bearer token.

### `list_roadmap`

**Params:** `project_id: str`, `status: str` (default `queued`)

Lists a project's roadmap items filtered by status.

Queued rows also carry `electable` and `skip_reason`. `electable` is the expand
picker's own answer to "would this item be elected now"; a skipped item ahead
of yours does not delay it. `skip_reason` is one of `awaiting_intake_thread`
(its request has not finished intake), `awaiting_clarification`,
`crash_capped`, `noop_capped`, `crash_cooldown`, `noop_cooldown`,
`held_on_open_pr`, or `other` (a fresh spawn claim or an already-shipped
guard). When more than one reason applies, the first one in that order is
returned.

`awaiting_clarification` means that a planning run asked a planning question
about the item and waits for the answer. It comes before the cooldown and cap
reasons because it names what the item waits for: to wait for a cooldown changes
nothing while the question is open. `list_escalations` returns that question
with the item's `roadmap_item_id`. The workspace owner answers it on its card in
the Keelen dashboard; on the portfolio surface a delegated manager can answer it
with `manage_blocker` (see [PORTFOLIO.md](PORTFOLIO.md)).

**Auth:** Bearer token.

### `reorder_roadmap`

**Params:** `project_id: str`, `ordered_ids: list[str]`

Reprioritizes a project's queued roadmap items to a new front-to-back order
(the first id becomes the highest priority — expanded into tasks next).
Items pinned to a specific point in time still dominate regardless of
position in `ordered_ids`; unknown or no-longer-queued ids are skipped.

The response says whether the requested order actually holds:
`order_honoured` is `false` when a horizon pin overrode it, and
`pin_overrides` lists each pinned item that won — `{id, title, horizon_pin,
requested_position, actual_position}` — while `next_step` names it, names the
requested head it displaced, and points at `clear_horizon_pin`. Read
`order_honoured`, not `updated`: `updated` counts the rows written, not
whether the order you asked for is the order the loop will use.

**Auth:** Bearer token.

### `cancel_roadmap_item`

**Params:** `project_id: str`, `item_id: str`

Cancels / closes a single roadmap item (get its id from `list_roadmap`). Use
this to close a delivered or duplicate item that keeps re-parking — when the
work already shipped, every expand produces no dev-ready tasks and files a
recurring escalation. Cancelling drops the item out of the expand queue and
resolves any open expand-lane escalation for it. Business-level replay guard: an
already expanded or cancelled item changes nothing, and a cancelled item can be
restored from the dashboard; refuses (409) while the item is actively being
expanded.

**Auth:** Bearer token.

### `clear_horizon_pin`

**Params:** `project_id: str`, `item_id: str`

Clears a queued roadmap item's horizon pin (now/next/later → none). A horizon
pin dominates the queue order, so `reorder_roadmap` cannot move a pinned item
out of its band; clearing the pin lets the item follow plain priority order
again. Only queued items carry a settable pin, so this refuses (422) on a
non-queued item — use `cancel_roadmap_item` to close a delivered item.

**Auth:** Bearer token.

### `stop_iteration`

**Params:** `project_id: str`, `iter_n: int`, `reason: str`

Stops the exact running project iteration. Requires a personal OAuth connection
from an active workspace owner. Workspace API keys and Portfolio delegation
cannot stop compute. The reason must contain 1 through 2000 characters.

The tool first confirms Fly or local runtime cleanup. It then finalizes the
machine and its unfinished iterations, records the owner and reason, and blocks
unfinished legacy tasks with an `owner_stopped` card. The owner can close or
replan these tasks. Retry budgets, failure evidence and delivery evidence stay
unchanged. This operation gives no merge authority.

A cleanup failure returns 503 and leaves the iteration active. A busy subject,
a finished iteration without a confirmed receipt, or a workflow-owned iteration
returns 409. A confirmed replay returns the same audit receipt. Response fields:
`ok`, `iter_n`, `machine_state`, `ended_at`, `audit_id`, `replayed`.

**Auth:** Personal owner OAuth; scope `mcp:write`.

### `close_task`

**Params:** `project_id: str`, `task_id: str`, `reason: str`,
`superseded_by_task_id: str` (optional), `superseded_by_pr_number: int`
(optional)

Closes a task that should not be built — a duplicate, or work that already
shipped in another PR. The task is marked `cancelled` and keeps all of its
history (acceptance criteria, QA steps, iterations); nothing is deleted.

`reason` is required and is recorded on the audit trail. Pass
`superseded_by_pr_number` or `superseded_by_task_id` when the work was really
delivered elsewhere — that records verified provenance instead of a bare
abandon.

What the close means for tasks that declared a dependency on this one:

- A task already recorded as merged stays delivered; closing it afterwards
  does not take that away from its dependents.
- `superseded_by_pr_number` is checked against GitHub before anything is
  written. A merged PR releases the dependents. A PR that is missing, open, or
  closed without merging is refused with 422; if GitHub cannot be reached the
  close is refused with 409 and you retry. Nothing is closed in either case.
- `superseded_by_task_id` moves the dependents onto that task, so they wait on
  the work that actually delivers.
- A plain close with neither keeps them waiting: closing a ticket does not put
  its content on the default branch.

The response carries `superseding_pr_verified` (`true` after a confirmed
merge, `null` when no PR was given), `dependents` — one
`{task_id, title, status, dependency_met, dev_ready}` per task that depended
on this one — plus `dependents_released` / `dependents_held`, and `next_step`
names them and says why any are still waiting.

Returns 409 while a running iteration holds the task (stop the machine first),
and 404 for a task outside the caller's workspace. Business-level replay guard:
closing an
already-closed task changes nothing.

The response echoes `open_tasks` — how many tasks remain open on the project,
counted after the close commits. Compare it against what you expected: if it
did not drop, the ticket was already closed. This is the same count
`project_status` reports, and neither counts a `cancelled` task as open.

Prefer this over leaving a dead task on the board. Unfinished tasks count
against a project's planning capacity, so stale duplicates quietly stop new
roadmap items from being expanded.

**Auth:** Bearer token.

### `rollback_roblox_place`

**Params:** `project_id: str`, `version_number: int`

Rolls a `roblox_game` project's place back to a previously-published version. It
re-publishes the retained build artifact for `version_number` (from the web
Roblox Publishing card) rather than rebuilding from source, minting a new Roblox
version that points at the old build. An unknown version returns 404; a version
with no retained artifact returns 422; a place open in Studio or rate-limited
returns 409 (retry); an invalid or unscoped Open Cloud key returns 409 / 403.

**Auth:** Bearer token.

### `project_status`

**Params:** `project_id: str`

Reports a project's open task count, iterations run today, `prs_merged_today`,
`pass_rate`, `verify_decided_14d` / `verify_errored_14d`, open
escalation count, pause state, and activity freshness — a quick health
snapshot for the loop.

**`queued_roadmap_items`** counts this project's roadmap items with status
`queued`, separately from `open_tasks`. A project can have zero open tasks
and still have planned work waiting for expansion, especially when autonomous
scheduling is disabled. This count includes queued items held by planning
gates; it is not a count of immediately runnable work. Use `list_roadmap` for
their titles, ordering and eligibility. If this optional count is absent,
roadmap size is unknown rather than zero.

**`prs_merged_today`** is the DELIVERY signal: the number of distinct pull
requests whose merge landed today (UTC). Tasks that share one pull request
collapse to a single count. One caveat: the merge timestamp this counts is only
stamped for projects on the automatic merge policy. On `manual_merge` or
`branch_only` the field reads 0 even while the project's pull requests are
being merged by hand — read the repository, not this number, for those.

**`deployment`** keeps merging, deploying and verifying apart. It is
`{merged, deployed, verified, last_deploy_attempt, legacy_last_successful_deploy_at,
legacy_provenance}`: `merged` is the newest confirmed merge, `deployed` the
newest deploy a deployment system reported as successful, `verified` the newest
deployment the server corroborated (the revision is a confirmed merge of this
project and the environment's current deployment record still names it), and
`last_deploy_attempt` the newest deploy observation of any outcome, so a failed
deploy after a success is visible. Each fact carries its `revision`,
`environment`, `source`, `outcome`, `occurred_at` and `observed_at`. Treat only
`verified` as a verified deployment. `last_successful_deploy_at` is the LEGACY
pointer this replaces: a `legacy_provenance` of `legacy_unknown` means the value
was written when merges and deployments shared one timestamp, so it may be a
merge instant — never read it as a deployment.

**`pass_rate`** is the LOCAL VERIFICATION pass rate over the last 14 days of
dev/QA iterations — the share whose verification step passed, out of those that
reached a verdict. It is NOT a delivery measure and is structurally independent
of merges: planning iterations carry no verification verdict at all, and a pull
request can merge with a failed one. Use `prs_merged_today` to answer "is this
project shipping".

**`verify_decided_14d`** and **`verify_errored_14d`** are `pass_rate`'s own
denominator and its sandbox-timeout share: the same 14-day window and the same
`passed`/`failed`/`errored` verdict set the ratio uses. `errored` is the local
verify sandbox running out of its time budget, not a code verdict — when it
dominates `verify_decided_14d`, `pass_rate` is measuring the verify budget, not
the code.

**`pm_lane`** is `{last_pm_iter_at, repo_access}` and answers "is the PLANNING
lane actually working". `repo_access` is `"ok"` or `"failing"`; `"failing"`
means the lane that turns roadmap items into tasks cannot read the repository
from GitHub, even when runs are still starting and `github_connected` reads
true. Freshness alone cannot show this: the planning lane's repository reads
fail quietly, so a planning run that saw nothing still finishes successfully and
still moves `last_pm_iter_at` forward. On `"failing"`, re-authorize the keelen
GitHub App on the repository's account, or reconnect GitHub in Settings.

Also carries `intake_lane_reason` and `intake_next_eligible_at` (same values as
[`get_request_status`](#get_request_status)). A lane held by a timed gate sets
no pause field and lets `last_iter_at` go stale, so without these a normal
debounce looks identical to a stall.

**`scheduler_paused_until_kind`** and **`pause_resolves_when`** sit beside the
pause state. A dead credential, an error streak, or a manual pause is held
with a far-future sentinel (`9999-01-01`) because it has no timed self-resume;
that reads as permanent, so the kind says which it is — `until_you_act`,
`timed`, `elapsed`, or `null` with no pause — and `pause_resolves_when` states
the fix in one line (for a credential pause: reconnect it in Settings; the
codex, grok and glm reconnects resume the project themselves). The same two
fields ride on `control_scheduler`'s state echo.

**Auth:** Bearer token.

### `project_digest`

**Params:** `project_id: str`, `since?: str`

Reads a compact progress digest for one project: how much work landed
(`merged_count`, `pr_open_count`, `pushed_branch_count`, and the five newest
delivered items with their state labels), a count of recent loop activity, the
project's current holds (`paused`, `pause_label`, `blocked_task_count`), and the
single highest-priority open decision (`next_decision`, plus `more_decisions`).

`since` is an optional ISO-8601 timestamp **with a timezone**. It defaults to 24
hours ago and is clamped to the last seven days; a malformed, timezone-less, or
future value is refused with a 400. The read is tenant-scoped: a project outside
the caller's workspace 404s.

The two steering fields are **always** present, and `next_action` is always a
string:

- a visible decision returns `next_action: "call_tool"` with
  `next_tool: "list_escalations"`;
- no visible decision returns `next_action: "none"` with `next_tool: null`.

The response also carries `steering_rules` with `suggested_retire_count`,
`message` and `settings_path`. It is **always** present and is independent of
the activity window and of `is_empty`: a window with no activity can still
report advisory steering-rule backlog. It never adds that backlog to
`is_empty`.

The response omits ask copy, the decision's raw `reason`, and rendered activity
text.

**`project_digest` is served on the main `/mcp` listing (49 tools).** The
ChatGPT plugin and the Claude directory surface never serve it.

**Auth:** Bearer token.

### `list_escalations`

**Params:** `project_id: str`

Lists a project's open escalations — the dead-ends that need a human
decision — each with its kind, reason, detail, and (when task-scoped) the
blocked task. Each row carries server-derived `task_retry_available`,
`task_acknowledgement_available`, `next_action`, and `next_tool` fields. Follow
`next_tool`: only auxiliary cards that leave another visible recovery path use
`resolve_escalation`; eligible recovery-budget causes use `retry_blocked_task`,
dependency parks use `rearm_roadmap_item`, platform-policy conflicts use their
structured resolver, an orphan block (`recovery_orphan_blocked`) whose task still
has its own pull request in Keelen's records uses `requeue_for_review`, and other
unretryable stale work uses `replan_task`. The `requeue_for_review` route is
chosen from stored records only; the tool itself checks the live pull request.
That tool takes the row's `task_id`, not its `id`. It is named as `next_tool`
only to a caller that can use it: the personal connection of an active
workspace owner on `/mcp`, or a Portfolio connection whose owner approved
policy 6 or later. Every other caller (a workspace key, a member who is not an
owner, an unattended routine, or a Portfolio connection on an older policy) gets
`next_tool: "list_escalations"` and a `next_step` that names who can act.

A row about a roadmap item carries `roadmap_item_id`, which matches the `id` in
`list_roadmap`. It is `null` for a task-only, project-level or synthetic row. A
planning question (reason `expand_needs_clarification`) is such a row. An open
planning question also carries `planning_questions` (`idx`, `question_md`, in
order) and routes to `answer_planning_question` for the personal connection of
an active workspace owner. A Portfolio connection is sent to `manage_blocker`
and its delegated `answer_planning_question` action. Every other caller gets
`next_tool: "list_escalations"` and a `next_step` that names who can answer
and how to relay the owner's answer. The relayed answer is the owner's exact
words: do not rewrite it, and ask the owner for the words when the owner has
not given an answer yet. A Portfolio-delegated connection may submit those
words with `manage_blocker` and its `answer_planning_question` action. For any
other connection, show the owner the exact answer text and ask the owner to
submit it from their own connection or on the card in the Keelen dashboard.
`resolve_escalation` refuses an open planning question, because an
acknowledgement would drop the answer.

**Auth:** Bearer token.

### `resolve_escalation`

**Params:** `escalation_id: str`, `decision_md: str`

Acknowledges an escalation, recording `decision_md` as an audit note. Resolving
a project-pause escalation resumes the project. A blocked task's final visible
card and every platform-policy conflict are refused: use the typed transition
named by `list_escalations` so the work cannot disappear while staying blocked.
An open planning question (reason `expand_needs_clarification`) is refused with
409 `planning_question_needs_answer`: an acknowledgement stores no answer, so
the next planning run would ask again. Answer it with
`answer_planning_question`, or call `cancel_roadmap_item` if the item is no
longer needed.
The acknowledgement itself is replay-guarded, but the call is not idempotent end
to end: resuming a paused project lets queued refinement run, and that
refinement can delete tasks.

**Auth:** Bearer token.

### `answer_planning_question`

**Params:** `escalation_id: str`, `answer_md: str`

Stores ONE answer for every question on an open planning-question card (reason
`expand_needs_clarification`) and releases its roadmap item. The questions are
in the card's `planning_questions` from `list_escalations`. The answer is
stored with the roadmap item, the card is resolved, the item's no-emit count
and cooldown are reset, and the next planning run of that item reads the
answer. Normal scheduling still decides when that run starts. This is the same
service as the dashboard's answer form on the card. The answer must be 1 to
4,000 characters after trimming and at most 16,384 UTF-8 bytes. Nothing is
stored on any refusal.

Requires a personal OAuth connection from an active workspace owner. A
workspace API key is refused with 403 `owner_identity_required`, and a member
who is not an owner is refused with 403 `owner_required`. An unknown or
cross-workspace id is a 404.

A success returns `ok: true`, `escalation_id`, `roadmap_item_id`,
`clarification_id`, `answered_at`, `status: "answered"` and
`next_action: "none"`. A refusal returns `ok: false`, `status: "refused"`,
`http_status`, a fixed `refusal_code`, an optional `reason` and a
`next_tool`/`next_step` pair:

| Refusal code | Meaning |
| --- | --- |
| `execution_paused` | The project is paused or its scheduler is disabled. Resume it first. |
| `planning_question_already_answered` | The round already has its one answer. |
| `blocker_no_longer_open` | The card is already closed. |
| `planning_subject_busy` | Another change holds the card. Send the same answer again. |
| `subject_state_changed` | The question changed while the answer was stored. Read it again. |
| `not_planning_question` | The card is not a planning question. |
| `roadmap_item_not_queued` | The item is no longer queued. |
| `workflow_item_contained` | A staged workflow owns the item. |
| `invalid_planning_answer` | The answer is empty, too long or has control characters (see `reason`). |
| `planning_answer_not_renderable` | Nothing readable remains after secret and internal text removal (see `reason`). |
| `planning_answer_too_large_for_prompt` | The questions and answer do not fit the planning prompt. |

**Auth:** Personal owner OAuth; scope `mcp:write`.

### `retry_blocked_task`

**Params:** `escalation_id: str`, `decision_md: str`

After fixing the cause of an eligible `recovery_budget_exhausted_*` task block,
returns that one task to the queue with a fresh recovery episode and resolves
the block. Eligibility and tenant ownership are derived server-side. Other open
blockers prevent the retry. Business-level replay guard: an already-retried
block is not retried again (the complete call is not idempotent; see "Annotation
hints"). This is a state-changing,
compute-spending action; confirm it with the operator. The response carries
`next_action: "done"`.

**Auth:** Bearer token.

### `requeue_for_review`

**Params:** `task_id: str`, `expected_head_sha: str`, `reason: str`,
`request_id: str`

Returns one blocked task to `done`, which means implementation awaiting review,
so that the normal pull request review finds its existing pull request again.
Pass the task id, not an escalation id. `expected_head_sha` is the exact
40-character lowercase head commit of the pull request. The reason must contain
1 to 2,000 characters. `request_id` is a value you choose: 1 to 128 letters,
digits, `.`, `:`, `_` or `-`.

Requires a personal OAuth connection of an active workspace owner. A workspace
API key is refused. The owner membership is checked again under a lock.

All of these must be true:

- The task is `blocked`, not merged and not closed, and no iteration claims or
  runs it. No workflow owns it, no owner stopped it, and it has no open owner
  action card. An open `recovery_orphan_blocked` task block does not refuse.
- The task has exactly one pull request of its own: open, not a draft, on a
  `keelen/iter-*` branch against the default branch, cleanly mergeable, at
  `expected_head_sha`. No other recovery task works on that pull request.
- Its required CI has completed green at that head.
- The latest development run of the task succeeded and verified that same head.
  A failed latest run refuses, even when an older run passed.

The pull request is read twice; a change between the two reads refuses. Review,
design, CI, acceptance and dependency gates still control merge. This operation
starts no development retry, records no delivery, clears no review hold or
card, and resets no recovery budget.

The receipt binds the owner, the task, the head, `request_id` and the
arguments. The same `request_id` and arguments return the same receipt with
`replayed: true`. The same `request_id` with other arguments, or for another
task of the same project, is refused with `receipt_binding_changed`.

Success fields: `ok`, `requeued`, `task_id`, `pr_number`, `head_sha`,
`audit_id`, `replayed`, `next_action` (`wait`) and `next_step`. When a
current-default freshness check finds that the task needs owner review, the
result is `requeued: false` with `owner_review_required: true`; that receipt is
kept, and the next step is to replan or close the task.

A refusal is a result, not an error: `{ok: false, reason:
"review_requeue_refused", cause_code, message, next_action: "wait"}`. `message`
is a fixed sentence for the cause; it never contains GitHub or exception text.
Nothing changes on a refusal.

| Cause code | Meaning |
| --- | --- |
| `owner_identity_required` | No personal connection of an active owner. |
| `invalid_request_id` | `request_id` is empty, too long or uses other characters. |
| `invalid_reason` | The reason is empty or longer than 2,000 characters. |
| `head_sha_format` | `expected_head_sha` is not a 40-character lowercase SHA. |
| `task_not_found` | The task is not in this workspace. |
| `subject_busy` | Another operation holds the task, its evidence or the owner row. Retry. |
| `receipt_binding_changed` | The `request_id` was already used with other arguments. |
| `task_not_blocked` | The task is not blocked, or it is merged or closed. |
| `execution_claimed` | An iteration claims the task. |
| `workflow_owned` | A workflow owns the task or its latest run. |
| `owner_stopped` | An owner stopped the task. Replan or close it. |
| `open_operator_action` | The task has an open owner action card. |
| `no_active_own_pr` | No single active pull request of the task's own. |
| `competing_recovery` | Another recovery task works on that pull request. |
| `iteration_running` | An iteration of the task still runs. |
| `no_verified_dev_run` | The latest development run did not succeed and verify this pull request. |
| `verify_head_mismatch` | The latest successful verification covers another commit. |
| `pr_not_mergeable` | The pull request is not open, ready and cleanly mergeable. |
| `pr_head_changed` | The pull request head is not `expected_head_sha`. |
| `ci_not_green` | Required CI is failed, cancelled, pending or absent at that head. |
| `github_evidence_unavailable` | GitHub could not be read. Retry later. |
| `admission_changed` | The task admission changed during the call. Read the state again. |

The Portfolio surface has its own delegated form of this tool, with a recorded
decision instead of `request_id`; see [`PORTFOLIO.md`](PORTFOLIO.md). Its
refusals use the same codes, plus `budget`.

**Auth:** Personal owner OAuth; scope `mcp:write`.

### `rearm_roadmap_item`

**Params:** `escalation_id: str`

Performs the same replay-guarded transition as the dashboard's **Re-arm this item**
action. Keelen verifies the delivered prerequisite from structural
`depends_on_item_ids` and exact linked PR identities, grants the same roadmap
item one expand retry, preserves its id and dependency list, and resolves its
park card in one transaction. It never treats a PR title or free-text citation
as structural lineage. A bounded live GitHub check may be used when local merge
state is stale.

**Auth:** Bearer token.

### `resolve_platform_regression`

**Params:** `escalation_id: str`, `decision_md: str`

Recovers a task that a change from Keelen's own automated pipeline caused to
fail. `escalation_id` is an open platform conflict card that the server
attributed to Keelen's postprocessor, and `decision_md` is a concrete recovery
note recorded on the new plan section. The call records the decision, requeues
the same task lineage, and resolves the card in one transaction. It cannot
change an evidence selector or move any limit. A
card with another reason or origin is refused with a fixed conflict and changes
nothing, including an internal receipt, an exhausted hold, or a card Keelen did
not attribute to its own postprocessor. A repeat call after success changes
nothing. The tool is on `/mcp`, `/chatgpt/mcp` and `/claude/mcp`.

**Auth:** Bearer token; scope `mcp:write`.

### `list_steering_rules`

**Params:** `project_id: str`

Lists the project's active and pending steering rules. Keelen adds every active
rule to each planning, development and QA prompt. Each rule has:

- `state`: `active` (in the prompt), `pending` (it waits for a project
  member's approval and is not in the prompt) or `expired` (past its
  `expires_at`, so no longer in the prompt);
- `origin`: `owner_request` (written from a Request), `retro_kaizen` (a sprint
  retrospective kaizen), `failure_pattern` (a recurring failure),
  `automatic` (activated without human review from another source) or
  `unknown` (a legacy rule with no recorded source);
- `auto_approved` (true when no person reviewed the rule), `is_structural`,
  `scope`, `expires_at`, `created_at`, `applied_at` and the source identifiers
  `source_thread_id`, `proposed_by_retro_id` and `source_failure_pattern_id`;
- `suggested_retire` and `suggested_retire_reasons`: advisory hints that the
  rule may be outdated (expired, duplicated by an older rule, tied to a
  finished source request, regression-flagged, or pending for more than 30
  days). Marker-protected and planner-owed structural rules are never
  suggested. Suggestions are read-only and never retire a rule.

Pending rules come first, then active, then expired. Retired rules are not
listed. The response also has `pending_count`, `active_count`,
`expired_count`, `suggested_retire_count`, `bulk_retire_limit` (100) and
`settings_path`, the dashboard link to the same controls
(Settings -> Steering rules).

**Auth:** Bearer token; scope `mcp:read`.

### `approve_steering_rule`

**Params:** `project_id: str`, `rule_id: str`

Approves one `pending` rule so later iteration prompts carry it. Keelen records
the member who approved it. An already active rule returns `changed: false`. A
retired rule is refused with 409: approval never re-activates a retired rule.
A rule of another project answers 404, the same as a rule that does not exist.

**Auth:** Bearer token; scope `mcp:write`.

### `retire_steering_rule`

**Params:** `project_id: str`, `rule_id: str`

Retires one rule, active or pending, so no later iteration prompt carries it.
This includes a structural retrospective kaizen that the automatic curation
pass protects. The rule's text and history are kept, the retirement shows in
Loop Activity and Keelen records the member who retired it. A rule that is
already retired returns `changed: false`. No tool re-activates a retired rule:
to bring a convention back, submit it as a new Request. Iterations that already
run keep the prompt they started with.

**Auth:** Bearer token; scope `mcp:write`.

### `retire_steering_rules`

**Params:** `project_id: str`, `rule_ids: list[str]`

Retires between 1 and 100 rules in one all-or-nothing operation. Every rule
must belong to the project and still exist: a missing or foreign ID returns the
same 404 and retires nothing. Keelen locks the complete set, records one audit
entry per rule it actually changes, and commits once. Each entry in `results`
carries `rule_id` and `changed`; a rule that was already retired returns
`changed: false` and writes no new audit entry. Suggestions do not restrict
owner-requested retirement, so this tool also retires a rule that
`list_steering_rules` marks `suggested_retire` or a structural retrospective
kaizen. The rule text and history are kept. No tool re-activates a retired
rule. The tool is on `/mcp`, `/chatgpt/mcp` and `/claude/mcp`; the separate
Portfolio surface does not serve it and keeps its single-rule
`retire_steering_rule` decision.

**Auth:** Bearer token; scope `mcp:write`.

### `replan_task`

**Params:** `project_id: str`, `task_id: str`, `title: str`, `body_md: str`,
`acceptance_criteria: list[str]`, `decision_md: str`

Replaces an unretryable blocked task under the same roadmap and attempt
lineage. The replacement receives pending acceptance criteria, inherited
prerequisites, and every downstream dependency; the stale task is cancelled
with `plan_superseded` provenance. Its exact PR attempts become terminal
`replanned` non-delivery records, so their SHA and failure history remain
auditable and no work is falsely marked delivered. Business-level replay guard: a
repeated call returns the existing replacement (the complete call is not
idempotent; see "Annotation hints").

**Auth:** Bearer token.

### `remove_cancelled_dependency`

**Params:** `escalation_id: str`, `task_id: str | None`,
`predecessor_task_id: str | None`

Works on a `prerequisite_hold_stalled` card (see `list_escalations`). A waiting
task whose dependency points at a task that was cancelled without proof of
delivery can never start. Without `task_id` and `predecessor_task_id`, the call
lists every such dependency in the card's project (`cancelled_dependencies`,
each with both ids and titles) and changes nothing. With both ids, it removes
that ONE dependency, so the waiting task can be groomed and built without the
cancelled work. It refuses (409) a dependency on a live or delivered task and a
task that is not waiting (`next` or `backlog`); pass both ids or neither. When
the last dependency goes, the task counts as independent. Keelen records an
audit row, then refreshes the card, or resolves it when no held prerequisite
remains. A repeated removal is refused because the dependency is already gone.
This tool is not on the Portfolio surface.

**Auth:** Bearer token.

### `control_scheduler`

**Params:** `project_id: str`, `action: str` (`enable` | `disable` |
`resume` | `process_now`)

Enables/disables a project's autonomous scheduler, resumes it from a pause,
or durably prioritizes and immediately attempts the next intake batch. Enabling
or resuming can execute pending refinement that DELETES tasks, so treat this as
destructive. Intake
is independent of the dev scheduler switch. `process_now` returns
`will_spawn_intake=true` only after a machine claim is persisted; otherwise it
returns `process_now_reason`, `process_now_raw_reason`, a truthful `next_step`,
the durable wake id, and request/override/election/machine/runner timestamps.
Inactive projects and credential, in-flight, daily-cap, quota, concurrency, or
runner-launch gates return false; an unconfirmed launch keeps the wake queued
and leaves `runner_started_at` empty until the hand-off is confirmed.

**Auth:** Bearer token.

### `run_security_review`

**Params:** `project_id: str`

Kicks off a deep, whole-repo security review: a one-shot audit machine scans
the repo across a project-kind-aware taxonomy (secrets + git history,
vulnerable/abandoned dependencies, injection, SSRF, path traversal, unsafe
deserialization, crypto misuse, info-leak, plus web-app authz/session/CORS,
library API-misuse, game client-trust, or infra/CI modules as applicable) and
posts findings to the project's Security review. Findings are surfaced for human
triage — you review them and choose which to send into the loop as Requests; no
fix is applied automatically. Billable; one audit in-flight per project.
Requires a paid plan: a free or trial workspace gets a message telling the user
to upgrade. If the review is not enabled for a project, the call returns a
message and starts nothing. Results from earlier reviews stay visible.

This tool returns `next_action: "wait"` with **no** `poll_after_seconds` —
there is no MCP tool that reports review progress. Tell the user the review
started and point them at the project's Security review page; do not loop.

Rate-limited: **4 calls per hour per workspace**. Past the limit you get the
same `next_action: "wait"` shape, but with `ok: false` and no review started.
Read `next_step` to tell the two apart.

**Auth:** Bearer token.

### `run_legal_exposure_review`

**Params:** `project_id: str`

Starts a legal exposure review of a project's repository. A one-shot review
machine reads the checkout offline and maps what the code **does** onto
commonly cited legal obligations, filtered by the project's saved compliance
profile (its jurisdictions plus eleven product facts). Findings land on the
project's Legal page for a human to triage, and `get_legal_exposure_findings`
reads them. No change is ever applied automatically.

**This is not legal advice and it is not a legal clearance.** The result
carries a `disclaimer_md` field. Read that text to the user before you
summarise anything the review produced.

The project needs a saved compliance profile and a paid plan that carries the
feature. If the review is not enabled for a project, the call returns a message
and starts nothing. Billable; one review in flight per project. Every refusal
comes back as `ok: false` with an actionable `next_step`, and starts nothing.

This tool returns `next_action: "wait"` with **no** `poll_after_seconds` —
there is no MCP tool that reports review progress. Tell the user the review
started, then read the findings later; do not loop.

Rate-limited: **12 calls per hour per workspace**. Past the limit you get the
same `next_action: "wait"` shape, but with `ok: false` and no review started.
Read `next_step` to tell the two apart.

**Auth:** Bearer token.

### `get_legal_exposure_findings`

**Params:** `project_id: str`, `limit: int = 25` (max 100),
`include_all: bool = false`

Reads a project's legal exposure findings, worst exposure first. Each finding
is an **observation** about the code, plus the obligation commonly cited over
that pattern, its citation, the date the citation was last checked, and
`counsel_reviewed` (false today for every registry entry). `exposure_order` is
an **order**, never a score: this output carries no grade, no percentage, and
no overall state.

Read the `not_determinable` list before you summarise. Those are checks that
could not reach a verdict, and dropping them turns a partial review into a
clean answer. An empty findings list is never proof that anything is in order,
and the `disclaimer_md` field must reach the user.

`include_all` adds resolved, dismissed, and out-of-scope rows to the default
actionable set. Read-only: no compute, no rate limit, and it keeps working
when a new review cannot be started for the project, so a project never loses
its own history.

**Auth:** Bearer token.

### `run_control_gap_review`

**Params:** `project_id: str`

Starts a security control gap review of a project's repository evidence. The
user first saves a framework selection and stack context. A one-shot review
records engineering observations under Cyber Essentials or CMMC Level 1 or
Level 2 context. It makes no code change automatically.

**This does not determine an organisation's standing under a security
framework.** The result carries `disclaimer_md`. Read that text to the user
before you summarise any observation. A missing observation does not establish
anything about a control.

The project needs a saved framework profile and an eligible paid plan. If the
review is not enabled for a project, the call returns a message and starts
nothing. Billable; one review can run at a time for a project. Refusals return
`ok: false` with a next step and start nothing.

This tool returns `next_action: "wait"` with **no** `poll_after_seconds`.
Tell the user the review started, then use `get_control_gap_findings` later;
do not loop.

Rate-limited: **4 calls per hour per workspace**. Past the limit you get the
same `next_action: "wait"` shape, but with `ok: false` and no review started.

**Auth:** Bearer token.

### `get_control_gap_findings`

**Params:** `project_id: str`, `limit: int = 25` (max 100),
`include_all: bool = false`

Reads security-control observations grouped by their evidence class, along
with records that the review could not determine and controls outside this
review's visibility. The response has no total and no overall framework
outcome. Read `not_determinable`, `outside_review_scope`, and `disclaimer_md`
before you summarise an observation. An empty evidence group does not establish
that a control is in place.

`include_all` adds resolved, dismissed, and out-of-scope records to the default
actionable set. Read-only: no compute quota, and it keeps working when a new
review cannot be started for the project.

**Auth:** Bearer token.
