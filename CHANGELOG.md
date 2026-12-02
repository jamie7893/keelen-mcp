# Changelog

## Unreleased — 2026-11-30: availability wording for the three reviews

- Corrected the descriptions of `run_security_review`,
  `run_legal_exposure_review` and `run_control_gap_review`. They said that
  starting a review was switched off for most projects. Each now states what
  the tool needs: a paid plan, plus a saved profile for the Legal and Controls
  reviews. If a review is not enabled for a project, the call still returns a
  message and starts nothing, and earlier results stay readable.
- No tool, argument or response shape changed. The disclaimers and the
  `counsel_reviewed` field are unchanged.
- The README now opens with what Keelen does before it describes the MCP
  server.
- The primary `/mcp` listing still serves 49 tools, and the ChatGPT and Claude
  directory surfaces each still serve 47 tools.

## Unreleased — 2026-11-14: Portfolio `get_request` and policy version 9

- Added the Portfolio-only read `get_request(project_id, thread_id)`. It
  returns one Request thread with its full text in `submission_md`, plus
  `status`, `created_at`, `source`, `client_label` and
  `generated_roadmap_item_ids`. Before this, a Portfolio Bot could see only the
  120-character `list_requests` `first_line`, so it could not copy a Request
  into another tracker. Credential shapes in the text are redacted, and the
  text is bounded by the 16,000-character `submit_request` limit.
- A thread that does not exist and a thread of another project give the same
  404.
- Portfolio surface: policy version 9 (not released until a deployment serves
  it) adds this one read. Connections approved under version 4 to 8 keep every
  call they had; `get_request` answers `policy_upgrade_required` for them
  until the owner approves version 9 under Needs you. No primary tool changes.
- The primary `/mcp` listing still serves 49 tools, and the ChatGPT and Claude
  directory surfaces each still serve 47 tools.

## Unreleased — 2026-10-28: bulk steering-rule retirement

- Added `retire_steering_rules(project_id, rule_ids)` on the primary `/mcp`
  server and on the ChatGPT and Claude member plugin surfaces. It retires 1–100
  project rules in one all-or-nothing transaction: every ID is locked and
  validated first, a missing or foreign ID returns the same 404 and retires
  nothing, and each changed rule gets its own audit entry. Already-retired
  rules return `changed: false` rather than a second audit entry.
- The tool is **member-only**: the Portfolio surface keeps its single-rule
  `retire_steering_rule` owner decision and does not serve bulk retirement. A
  Portfolio batch capability would require an owner-approved policy version 9;
  the current policy version remains 8.
- `list_steering_rules` rows now carry advisory `suggested_retire` and
  `suggested_retire_reasons`, and the list adds `suggested_retire_count` and
  `bulk_retire_limit` (100). Suggestions cover expired rules, duplicates of an
  older rule with the same text, rules tied to a finished source request,
  regression-flagged rules, and rules pending for more than 30 days.
  Marker-protected and planner-owed structural rules are never suggested.
  Suggestions are read-only and never retire anything on their own.
- `project_digest` now always carries `steering_rules` with
  `suggested_retire_count`, `message` and `settings_path`, independent of the
  activity window. It does not change `is_empty`, and weekly digest email
  eligibility is unchanged.
- The primary `/mcp` listing serves 49 tools, and the ChatGPT and Claude
  directory surfaces each serve 47 tools.

## Unreleased — 2026-10-27: shorter MCP server instructions

- Both servers' instruction blocks now fit the roughly 4,000-character limit
  some clients apply. Claude Code cut the old primary block off, dropping the
  rule that the agent must ask the user for their signup email; the safety
  rules now come first, followed by the `next_action` contract.
- The primary block names `project_digest(project_id)` as the first read for a
  running project, with `list_escalations`, `list_roadmap` and
  `project_status` as the detail reads behind it.
- The `project_status` field glossary moved into that tool's own description:
  `prs_merged_today` as the delivery signal versus the local verification
  `pass_rate`, the verify counters, pause/freshness/deployment fields, the GLM
  peak pause, the planning lane and the legacy UI-review fields.
- Because tool descriptions are shared, the updated `project_status`
  description is also what `/claude/mcp`, `/chatgpt/mcp` and the Portfolio
  surface serve. No tool, input schema, response shape or permission changed.
- Tool counts are unchanged: the primary `/mcp` listing still serves 48 tools,
  and the ChatGPT and Claude directory surfaces each still serve 46 tools.

## 2026-10-25 — fewer default tools and managed recovery

- The primary `/mcp` listing now serves 48 tools. The ChatGPT and Claude
  directory surfaces each serve 46 tools.
- `resolve_platform_regression` was added to all three mounts. It recovers a
  task whose failure Keelen's own automated change caused, by recording a
  recovery note and requeueing the same task lineage.
- Two older tools left the public catalog because Keelen now resolves those
  situations itself.

## Unreleased — 2026-10-22: planning-question relay guidance

- For a caller that cannot answer a planning question itself,
  `list_escalations` now says how to relay the owner's answer: copy the
  owner's exact words without a rewrite, submit them with the delegated
  Portfolio `manage_blocker` action `answer_planning_question` from a
  Portfolio-delegated connection, or show the owner the exact text and ask the
  owner to submit it from their own connection or the dashboard card. The
  planning-question card's `recommended_action` says that a relayed answer
  must be the owner's exact words. Only guidance text changed: no tool,
  permission or routing changed.
- The tool counts do not change: the primary surface serves 49 tools, and the
  ChatGPT and Claude directory surfaces each serve 47 tools.

## 2026-10-21: `project_digest` is always served

- `project_digest` is now always on the primary server. The primary surface
  serves 49 tools. The ChatGPT and Claude directory surfaces each still serve
  47 tools and never serve `project_digest`.

## Unreleased — 2026-10-21: owner `answer_planning_question`

- Added `answer_planning_question(escalation_id, answer_md)` to the primary
  server. It stores ONE answer for every question on an open planning-question
  card (reason `expand_needs_clarification`), resolves the card and releases
  the roadmap item, and the next planning run of that item reads the answer.
  It is the same service as the dashboard answer form. It requires a personal
  owner OAuth connection; workspace keys are refused with
  `owner_identity_required`. A refusal returns `ok: false` with a fixed
  `refusal_code` and stores nothing.
- `list_escalations` now routes an open planning question to
  `answer_planning_question` (owners), to `manage_blocker` (Portfolio) or to
  `list_escalations` with a pointer to an owner, and lists the card's
  `planning_questions`. It used to route the card to `resolve_escalation`,
  which acknowledged it without storing the answer, so the next planning run
  asked the same question again.
- `resolve_escalation` now refuses an open planning question with 409
  `planning_question_needs_answer`.
- Portfolio keeps its delegated `manage_blocker` action
  `answer_planning_question`; the new tool is not served on that surface.
- The primary surface now serves 48 tools by default, 49 with the optional
  digest. The ChatGPT and Claude directory surfaces each serve 47 tools.

## 2026-10-21: remove a dependency on a cancelled task

- Added `remove_cancelled_dependency(escalation_id[, task_id,
  predecessor_task_id])` to the primary server. On a
  `prerequisite_hold_stalled` card it lists, or removes ONE, dependency of a
  waiting task on a task that was cancelled without proof of delivery. Such a
  dependency could never be satisfied, so the waiting task could never start,
  and no tool could remove it before. Any other dependency is refused. The
  dashboard card has the same "Remove dependency" control.
- The primary surface now serves 47 tools by default, 48 with the optional
  digest. The ChatGPT and Claude directory surfaces each serve 46 tools.
- The tool is not on the Portfolio surface, so the Portfolio policy version
  does not change.

## Unreleased — 2026-10-19: steering-rule controls and Portfolio policy version 8

- Added `list_steering_rules(project_id)`, `approve_steering_rule(project_id,
  rule_id)` and `retire_steering_rule(project_id, rule_id)` to the primary
  server. Any active workspace member can call them, the same as the new
  Settings -> Steering rules card in the dashboard. The list shows each active
  and pending rule with its `state` and `origin` (`owner_request`,
  `retro_kaizen`, `failure_pattern`, `automatic` or `unknown`). Approval
  changes only a pending rule and never re-activates a retired one.
  Retirement works for any rule, including a protected retrospective kaizen,
  and keeps the rule's text and history. Keelen records the acting member,
  and repeating either call changes nothing.
- When intake does not save a Request's rule because the rule is about
  Keelen's own steering rules, the Request now asks one question that links to
  Settings -> Steering rules. When that pass made no roadmap items,
  `get_request_status` reports `answer_questions` until the question is
  answered. The question never says that a rule was changed.
- The Portfolio `manage_blocker` action `resolve_platform_conflict` no longer
  recommends `split_task`. It does not decompose the task and does not create a
  follow up task, so never use it to create a follow up. To split work, use
  `replan_task` or submit a new Request.
- Portfolio surface: policy version 8 (not released until a deployment serves
  it) adds the three tools. `list_steering_rules` is `allow_read`;
  `approve_steering_rule` and `retire_steering_rule` are `owner_decision` and
  need an answered owner card. The rule must belong to the `project_id` that
  the call names. Connections approved under version 4 to 7 keep every call
  they had, and get `policy_upgrade_required` for these tools until the owner
  approves version 8.
- The primary surface now serves 46 tools by default, 47 with the optional
  digest. The ChatGPT and Claude directory surfaces each serve 45 tools.

## Unreleased — 2026-10-19: usage shown as percentages

- `get_onboarding_status` adds `usage_display` with `monthly`, `daily` and
  `machine` entries, each carrying `percent_used` (a whole percent, `null`
  when the cap is unlimited), `unlimited`, `awaiting_checkout`, `reset_at` and
  a ready-to-show `summary`, plus a `guidance` line telling agents to present
  those summaries rather than the legacy iteration counters. `awaiting_checkout`
  is set on every block when the account has no monthly plan yet (a zero
  monthly cap on a non-enterprise tier), and the summaries read
  `Awaiting checkout`; otherwise a zero daily or machine cap reads `Unlimited`.
  A missing monthly reset date reads
  `reset date unavailable`.
- The existing `usage` block is unchanged: no field is removed or altered, and
  it remains the raw capacity surface for automation clients.

## Unreleased — 2026-10-15: owner `requeue_for_review` and stable refusal causes

- Added `requeue_for_review(task_id, expected_head_sha, reason, request_id)`
  to the primary server. Only a personal OAuth connection of an active
  workspace owner can call it; a workspace API key is refused. It returns one
  blocked task whose own pull request is green and verified at that exact head
  to normal review. Review, CI, acceptance and merge gates still apply, and no
  retry starts and no budget resets. The same `request_id` and arguments return
  the stored receipt; changed arguments under that `request_id` are refused.
- A refusal is a result: `ok: false`, `reason: "review_requeue_refused"`, a
  stable `cause_code` and a fixed `message`. No GitHub or exception text is
  returned. [`TOOLS.md`](TOOLS.md#requeue_for_review) lists every code.
- `list_escalations` now routes an open `recovery_orphan_blocked` card to
  `requeue_for_review` when Keelen's records still show the task's own pull
  request. Pass the row's `task_id`, not its `id`.
- The Portfolio surface keeps its delegated form, with a recorded decision and
  an intent key and no `request_id`. Policy version 6 is unchanged. Its
  refusals add `cause_code` and `message` beside the existing fields, and a
  daily or mutation-window limit on this tool adds `cause_code: "budget"`.
- The primary surface now serves 43 tools by default, 44 with the optional
  digest. The ChatGPT and Claude directory surfaces each serve 42 tools.

## Unreleased — 2026-10-15: Portfolio policy version 7: `retry_request_plan`

Portfolio surface only. Version 7 is not released until a deployment serves it.
One portfolio-only tool is added, and the policy version moves to 7.

- `retry_request_plan(escalation_id, expected_run_id, expected_fence, reason)`
  retries one Request whose planning run halted with `plan_step_failed`, with
  a recorded decision and a stable `intent_key`. The effect is the owner's
  Retry on the plan card: the failed step runs again in the same human round
  and AI cycle at the next attempt, the halt is cleared, the run fence
  increases by one, and every open plan card is resolved. The receipt keeps
  `old_round`/`new_round`, now equal, and `old_fence`/`new_fence`, which differ
  by one. It never approves, changes, splits or cancels a plan.
- Limits: one delegated retry per Request for its lifetime; only an open
  `plan_step_failed` card on an active halted run with the expected id and
  fence; no other plan card on the Request; the plan loop on and no step
  running; the ordinary mutation reservation. A refusal changes nothing and
  returns `plan_retry_not_eligible`, `plan_retry_stale`,
  `plan_retry_conflicting_hold`, `plan_retry_limit_reached`,
  `plan_loop_disabled` or `plan_step_in_flight`.
- `list_escalations` adds `plan_retry` to each open Request plan card for a
  version-7 connection: `request_thread_id`, `run_id`, `fence`, `run_state`,
  `halt_reason`, `failed_step_code` and `delegated_retries_remaining`.
- `list_decisions` links a `retry_request_plan` decision to its plan card in
  `linked_escalation`.
- Connections approved under version 4, 5 or 6 keep working with every call
  they had. The new tool, and a decision bound to it, return
  `policy_upgrade_required` until the owner approves version 7 in Keelen
  (Needs you, or Settings → Connected apps). No connection is upgraded
  automatically.

## Unreleased — 2026-10-13: Portfolio connections keep their approved policy version

Portfolio surface only. No tool is added or removed, and the policy version
stays 6.

- A connection is now evaluated against the tool policy version its owner
  approved. Connections approved under version 4, 5 or 6 are supported. A
  newer server version no longer disconnects an older supported connection:
  every read and write that the approved version allowed keeps working.
- A tool or mode that a later version added returns the tool error
  `policy_upgrade_required` for that connection. Its `structuredContent` has
  `code`, `tool`, `capability`, `consented_version`, `introduced_version` and
  `approval_link`. It is not an authentication failure: the token stays valid
  and no OAuth challenge is sent. Do not retry the call or start OAuth again;
  tell the owner which tool needs which version.
- This applies to an added read tool too: `get_task` needs version 5. A read
  that existed at the approved version is never refused for a version
  difference.
- `portfolio_digest` and `get_management_context` add
  `policy_upgrade_available` and `policy_upgrade` (`consented_version`,
  `current_version`, `changes`, `approval_link`,
  `delegation_review_required`). `policy_upgrade` is `null` when there is
  nothing to approve.
- Only the workspace owner approves a newer version, in Keelen; no MCP tool
  does. The owner approves with one click on a card in Needs you or in
  Settings → Connected apps. There is no OAuth flow, and the token, the
  projects, the charter and the autonomous management settings stay the same.
  A Portfolio re-connect of the same connection also records the current
  version.
- Keelen sends the owner one email for each connection and policy release. The
  email lists the changes and links to the approval card.
- A re-connect that changes nothing (same projects, charter text, repository
  and visibility bindings, scopes and mode, on a connection that was not
  revoked) now keeps the autonomous management settings and the charter
  version. Any other re-connect disables delegation as before.
- A version outside 4 to 6 is still refused with 403
  `policy_version_mismatch` and needs a new Portfolio consent.

## Unreleased — 2026-10-12: plan stage on `get_request_status`

- `next_action` gains `approve_plan`: a planned request's plan awaits the
  user's approval in the Keelen dashboard (there is no MCP tool for that
  decision yet). It is returned only by `get_request_status`.
- A request on a project with a plan stage also carries `stage`,
  `plan_cycle` and `max_cycles`. Requests without a plan stage are unchanged:
  none of the three fields appears and every other field keeps its meaning.
- A plan stage needing the owner's decision (`plan_escalated`) or a failed
  plan (`plan_failed`) returns `wait` without `poll_after_seconds`: report it
  instead of polling.

## Unreleased — 2026-10-09

- Portfolio policy version 6 adds `requeue_for_review`: a recorded decision
  can return one blocked task at its verified green PR head to normal review.
  All merge gates and recovery budgets remain in force. The owner must
  approve version 6 for a connection; existing grants are not changed. Since
  2026-10-13 an older supported connection keeps its other calls meanwhile.
- Added owner-only `stop_iteration`: runtime cleanup must succeed before state
  changes. A confirmed stop holds unfinished tasks for owner review and writes
  an audit receipt. Workspace keys and Portfolio delegation cannot call it.
- The primary surface now serves 42 tools by default, 43 with the optional
  digest. The ChatGPT and Claude directory surfaces each serve 41 tools.

Notable changes to the Keelen MCP server's public contract. Newest first.

Dates are when the change reached the named hosted MCP surface. Deprecations name
the date the old shape is removed; nothing is removed without appearing here
first.

## Unreleased — 2026-10-08: Portfolio policy version 5: `get_task`, `withdraw_decision` and the safe acknowledgement

Portfolio surface only. The primary server's tools, including its
`resolve_escalation`, are unchanged.

- The portfolio tool policy version is now 5. As first built, a connection
  approved under version 4 was refused whole until the owner reconnected.
  Since 2026-10-13 a version 4 connection keeps working and only the version 5
  additions return `policy_upgrade_required` (see the 2026-10-13 entry). A
  connection approved under version 3 or earlier is refused with 403
  `policy_version_mismatch`. Data consent is otherwise unchanged.
- New read `get_task(task_id)` (`allow_read`): one task's `id`, `title`,
  `status`, `kind`, `body_md`, ordered `acceptance_criteria` (`idx`, `text`,
  `verdict`), `github_pr_url`, `pr_number` and `roadmap_item_id`. Keelen finds
  the project from the task. A task outside the connection's projects gives
  the same 404 as a task that does not exist. See
  [PORTFOLIO.md](PORTFOLIO.md#get_task).
- `resolve_escalation` stays `owner_decision`. A decision from
  `record_decision` now suffices in one case only: the card is an open
  `task_block` or `operator_action` on a `blocked` task, and another open
  blocker card remains on that task. A `platform_policy_conflict` card, a
  project pause and the default-branch catalog hold still need their own path.
  Keelen proves the rule from its own records when the call is admitted and
  again immediately before the write. No argument can assert it.
- A refusal is a result with `reason: "owner_decision_required"` and
  `limit: 0`. It uses no decision and keeps no mutation slot. See
  [PORTFOLIO.md](PORTFOLIO.md#acknowledging-an-auxiliary-card-on-a-recorded-decision).

- New write `withdraw_decision(target_decision_id, reason)`
  (`allow_recorded`, a meta-write: `intent_key` required, no `decision_id`).
  It withdraws one open owner card that the same connection opened, and
  records a required reason of 1 to 2,000 characters. The card becomes
  `cancelled`, leaves the owner's queue and can never be answered or used. No
  task, escalation or scheduler state changes. The receipt has `decision_id`,
  `status`, `withdrawn_at`, `reason`, `principal_id`, `intent_id` and
  `next_action`; the same `intent_key` and arguments return the same receipt.
  A card of another connection or workspace, a card outside the connection's
  projects and a workspace-level card give the same 404 `decision_not_found`.
  A card that is not open gives 409 `decision_not_open`. See
  [PORTFOLIO.md](PORTFOLIO.md#withdraw_decision).
- `list_decisions` now returns, on each decision, `withdrawal`, `linked_task`
  (`id`, `status`, `github_pr_url`, `pr_number`, `merged_at`,
  `pr_closed_unmerged_at`, `completed_at`) and `linked_escalation` (`id`,
  `kind`, `reason`, `status`, `resolved_at`). Each is `null` when it does not
  apply. With no `status`, the list no longer includes `cancelled` decisions;
  pass `status="cancelled"` to read them. The connection, workspace, project
  and status filters now apply before the 50-row limit. See
  [PORTFOLIO.md](PORTFOLIO.md#list_decisions).

Two portfolio-only tools are added. No tool is removed or renamed. The
`list_decisions` default view changes as stated. This entry records a source
change only.

## Unreleased — `/claude/mcp` asks for admin at connect

- The Claude surface (`https://keelen.ai/claude/mcp`) now requests
  `mcp:read mcp:write mcp:admin` when a connection starts: its
  protected-resource metadata advertises all three scopes and an
  unauthenticated protected call names the same set in its `WWW-Authenticate`
  challenge, so the client authorizes once instead of stepping up later. An
  owner approves all requested permissions or denies the whole connection; a
  member is always narrowed to read and write. `/mcp`, `/chatgpt/mcp` and
  `/portfolio/mcp` are unchanged and keep the least-scope challenge plus the
  authenticated 403 step-up.
- Admin covers `archive_project`, `delete_project`, `rollback_roblox_place`,
  and `open_dashboard`.
- Existing connections do not gain admin automatically. Refreshing or toggling
  the connector does not add scopes; revoke the Keelen grant in the dashboard
  and reconnect so Claude starts a fresh authorization.

This entry records a source change only. It does not claim deployment,
publication, or a directory listing.

## Unreleased — 2026-10-02: actionable GitHub errors, stopped provisioning polling, and effective daily usage

- `list_github_repos` now translates a GitHub provider failure into a typed,
  actionable MCP error instead of one whose cause is opaque: a missing or
  suspended GitHub App installation, a revoked OAuth token, or a non-rate-limit
  permission denial returns `409` naming `connect_github()`; a recognized rate
  limit returns `429`; another provider failure returns `502`; a timeout or
  transport failure returns `503`. `import_project` inherits the same errors
  before it creates or restores anything, and no message carries the upstream
  response body or a credential.
- `get_provisioning_status` no longer tells a client to keep polling an
  `errored` project. An errored response keeps `next_action: "wait"` (no new
  vocabulary value) but returns no `poll_after_seconds`, and its `next_step`
  names the cause and the repair, so the client fixes it and re-checks instead
  of looping. `"provisioning"` still returns a 10-second interval and `"ready"`
  still returns `done`.
- `get_onboarding_status`'s `usage` block is now consistent with the spawn-path
  daily-cap enforcement: when the stored reset timestamp is non-null and
  strictly in the past, `iterations_today` reports `0` and
  `iterations_today_reset_at` the next UTC midnight. A `null` reset timestamp
  preserves the stored count and reports `null` (the count is still in effect
  until the first run rolls the window over); future and exactly-equal
  timestamps are unchanged. The tool never mutates or persists tenant fields.

This entry records a source change only. It does not claim deployment,
publication, or a directory listing.

## Unreleased — 2026-10-02: tool titles, the Claude surface, and the plugin bundle

- Every tool now carries a human-readable `title` (at most 40 characters),
  served both as the tool's top-level `title` and inside its `annotations`.
  Titles are owned by the audited registry and validated like the behaviour
  hints: a missing, duplicated or malformed title fails the listing instead of
  being served.
- A Claude directory surface is served at `https://keelen.ai/claude/mcp`
  (mount `/claude/mcp`; protected-resource metadata at
  `/.well-known/oauth-protected-resource/claude/mcp`). It exposes 40 tools in
  both digest flag states: it omits `get_billing` (billing is handled in the
  Keelen dashboard) and `project_digest`.
- The public repository gains the Claude Code plugin bundle files
  (`.claude-plugin/plugin.json` and `.mcp.json`, pointing at the Claude
  surface) alongside the existing agent-plugins.org manifests (`plugin.json`
  and `mcp.json`, pointing at `https://keelen.ai/mcp`), and a copy of the
  Keelen logo at `assets/keelen-logo-512.png`.

This entry records a source change only. It does not claim deployment,
publication, or a directory listing.

## Unreleased — Portfolio policy version 4: delegated close of a delivered task

Portfolio surface only. The primary server's `close_task` is unchanged.

- The portfolio tool policy version is now 4. A connection approved under
  version 3 or earlier is refused with 403 `policy_version_mismatch` until the
  owner reconnects once in Keelen. Data consent is otherwise unchanged.
- `close_task` stays `owner_decision`. A decision from `record_decision` now
  suffices in one case only: the task is `blocked` on `no_change`,
  `superseded_by_pr_number` names a merged PR of the same project, and that
  PR's complete file list covers every file of the task's own PR.
  `superseded_by_task_id` still needs an owner card. Keelen checks the rule
  when the call is admitted and again immediately before the close.
- A refusal is a result with `limit: 0` and one of three reasons:
  `owner_decision_required`, `delivery_not_proven` or
  `delivery_proof_timeout` (GitHub did not answer within 5 seconds). A refusal
  uses no decision and keeps no mutation slot. See
  [PORTFOLIO.md](PORTFOLIO.md#closing-a-delivered-task-on-a-recorded-decision).
- Keelen itself closes a task whose own change a merged PR of another task in
  the same roadmap item already delivered, with the same file content on the
  default branch, instead of retrying it. Such a task is `cancelled` with the
  reason `delivered-by-PR-N`, and its dependent tasks are released. Its own PR
  is not closed.

No tool is added, removed or renamed. This entry records a source change only.

## Unreleased — Portfolio request paging and read fixes

Portfolio surface only. The primary server is unchanged.

- `list_requests` adds the optional parameters `cursor`, `text` and
  `created_after`, and the result keys `has_more` and `next_cursor`. `text` is
  a literal search of the Request text that ignores letter case. `created_after`
  keeps threads created strictly after an ISO-8601 timestamp (UTC when the
  value has no offset). The order is creation time, newest first, then thread
  id. A cursor is valid only with the same project and filters; another
  project or other filters get 400 `cursor_mismatch`. The existing fields, the
  default limit of 50 and the cap of 200 are unchanged.
- `list_pull_requests` lists actionable open PRs before history. A reopened
  task with an open PR and no `completed_at` is now at the top of the list. It
  was at the bottom before this change, so a short page could omit it. Equal
  values are ordered by task id. The live CI lookups stay bounded and go to
  actionable PRs first.
- `get_roadmap_item` adds `item.summary_md`, scrubbed of credential shapes and
  internal names.
- Task rows of `get_roadmap_item` and `list_pull_requests` add
  `reopen_budget` `{used, cap}`, the same object as in the task failure facts.
- `list_escalations`: if the task failure facts cannot be read, the call now
  returns the rows with `failure_status: "unavailable"`. Before this change it
  failed.

No tool is added, removed or renamed. This entry records a source change only.

## Unreleased — Safe task failure facts on the portfolio surface

Portfolio surface only. The primary server's `list_escalations` is unchanged.

- `list_escalations` (task-scoped rows) and `get_management_context`
  (task-scoped subjects) add one shared `task_diagnostics` object: the reopen
  budget `{used, cap}`, and up to 12 current failures, each with its evidence
  stage, the head it was observed at, a classification, safe check names and
  safe file/line/column/test identities. Missing facts are explicit
  (`unknown`, `unavailable`, `none_recorded`). Raw evidence text, log excerpts
  and failure signatures are never returned. See
  [PORTFOLIO.md](PORTFOLIO.md#task-failure-facts).
- Structured CI identities keep the full file extension and location:
  `Lifecycle.test.tsx:42:7` is now `.tsx`, line 42, column 7 (it was read as
  `.ts` with no location), and `package.json` is no longer read as
  `package.js`. An extension followed by more name characters
  (`Widget.tsxCache`) is no longer read as a file. Identity digests of the
  corrected values change.
- `get_management_context` lists open escalations oldest first by creation
  time and id, before PR subjects. Operator-only escalations no longer use
  escalation slots, and a PR known to be closed without merging no longer uses
  a PR page slot.
- Portfolio excerpts (`list_requests` `first_line`, attention summaries) that
  exceed their limit now end at a whole word plus `…`, counted within the
  limit. A single over-long word keeps a bounded prefix plus `…`. Text within
  the limit is unchanged.

No tool is added, removed or renamed. This entry records a source change only.

## Unreleased — Planning questions on a roadmap item

A planning run that cannot plan a roadmap item without a product decision asks
planning questions about that item. The questions and one answer are now stored
with the item, and the next planning run for the item reads them.

- `list_roadmap` adds the `skip_reason` value `awaiting_clarification`. The
  order of precedence is `awaiting_intake_thread`, `awaiting_clarification`,
  `crash_capped`, `noop_capped`, `crash_cooldown`, `noop_cooldown`,
  `held_on_open_pr`, `other`. An item with an open planning question read
  `other`, or a cooldown or cap reason, before this change.
- `list_escalations` rows add `roadmap_item_id` (`null` for a task-only,
  project-level or synthetic row). For a planning question the
  `recommended_action` text now tells the owner to answer the question. It no
  longer tells the owner to edit the item summary.
- Portfolio surface: `manage_blocker` adds the action
  `answer_planning_question` (category `clarifications`, parameters exactly
  `{"answer_md"}`, subject = the planning-question escalation id).
  `get_management_context` adds `roadmap_item_id`, `question_source` and
  `questions` to that subject. See [PORTFOLIO.md](PORTFOLIO.md).
- Separate recovery identity: a planning answer has its own attempts and
  30-minute cooldown for each roadmap item. They are separate from the
  `rearm_dependency` recovery of the same item, and one planning budget covers
  every question round of the item. Recovery evidence for this action holds
  identifiers, a digest and a time. It does not hold the answer text.
- Busy response: 409 `planning_subject_busy` means that another transaction held
  the item, the question or a related record. Nothing is stored and no recovery
  attempt is used. Read the context again, then retry.
- A queued pickup of an item whose planning question is open is refused with
  409 `awaiting_clarification`.

No tool is added, removed or renamed. This entry records a source change only.
It does not claim the hosted surface has changed.

## Unreleased — `project_digest` (off by default)

The main `/mcp` server gains an optional `project_digest` read: a compact
per-project digest — delivery counts and the five newest delivered items, a
recent loop-activity count, the current holds, and the single highest-priority
open decision with `more_decisions`. It is a tenant-scoped read. Both steering
fields are always present: a visible decision returns `call_tool` with
`list_escalations`; otherwise `next_action` is `none` with a null `next_tool`.

**`project_digest` is off by default and not generally available.** It is
registered only when the server process starts with
`KEELEN_PROGRESS_DIGEST_ENABLED` enabled, so the main listing is 41 tools by
default and 42 tools when enabled. The ChatGPT plugin never serves it (40 tools
in both states), and the Portfolio surface keeps its own `portfolio_digest`.
Turning a live flag off refuses further calls immediately; the listing changes on
restart. This entry records a source change only. It does not claim the hosted
surface has changed.

## Unreleased — Tool annotation audit and description corrections

Every tool's `readOnlyHint`, `destructiveHint`, `idempotentHint` and
`openWorldHint` are sourced from one audited registry
(`mcp/tool_annotations.py`), and in that code path the `tools/list` result is
validated against that registry before it is returned, so a tool cannot be
served with missing, stale or mistyped hints.

Two advertised behaviours changed:

- `readOnlyHint` is now `false` and `idempotentHint` is now `false` for every
  tool. Resolving the `Authorization` header persists a credential-use timestamp
  on every authenticated call, so even a read mutates state we hold and no
  endpoint is guaranteed replay-free. Business-level replay guards (for example
  on `close_task`, `retry_blocked_task` and `replan_task`) are unchanged; see
  "Annotation hints" in [TOOLS.md](TOOLS.md).
- `destructiveHint` marks 15 tools, including `answer_request`,
  `refine_request`, `control_scheduler`, `resolve_escalation`,
  `set_product_goal`, `set_product_vision` and `signup`: each can replace stored
  content, resume work whose refinement deletes generated tasks, or invalidate a
  previously issued one-time code.

Descriptions were corrected where they obscured a side effect: `archive_project`
and `delete_project` state that stopping workers destroys their process
state and that deletion permanently purges stored review artifacts;
`delete_project` and `import_project` state that a re-import restores the
deleted project row in place; `get_provisioning_status` states the
onboarding completion write; `list_github_repos` and `project_status` state
that they can mint a GitHub installation token while reading.

This entry records a source change only. It does not claim the hosted surface
has been redeployed, rescanned or republished, and the ChatGPT plugin listing
keeps its previous metadata until that happens.

## 2026-09-10 — Portfolio Manager 0.4.1 is available

The [published manual template](https://x.ai/bot/gvegGULyBESU9brTeOM_r) and
[recipient guide](PORTFOLIO-MANAGER.md) now cover submitting distinct Requests,
checking the selected-project charter and budget, and returning to the same
work. One eligible project is enough. The five generic `portfolio-v041-*`
skills include complete instructions and embedded schema; existing 0.3 copies
are not upgraded automatically. Native template version 1 contains instruction
package 0.4.1.

The template supplies no connected account, project mapping, memory, routine,
files or conversation. Each recipient uses their own accounts and consent.
This publication does not enable project execution or delegated routines, and
does not establish independent adoption, unattended QA or measured savings.

## Unreleased — Manual recipient setup clarification

The [Portfolio Manager guide](PORTFOLIO-MANAGER.md) separates connecting existing
projects, checking progress and making a supported goal edit from optional
blueprint import. It explains GitHub repository selection, the Keelen workspace
on OAuth consent, recorded decisions versus owner approval cards, and a useful
follow-up when the attention digest is quiet. The walkthrough used two existing
fictional projects on an existing owner account; it is not fresh-account
acceptance. This documentation update does not enable execution or routines.

## Unreleased — Portfolio routine least privilege and recovery minimization

Unattended Portfolio routines use an explicit non-default `mcp:routine` OAuth
principal. It is limited to currently delegated projects and only
`portfolio_digest`, `get_management_context`, and exact server-bound
`manage_blocker`; generic recorded writes and generic decision-card tools are
refused. Routine execution contexts are short-lived and bind project, subject,
action/category, current state, delegation revision, expiry and a replay-resistant
intent identity. Entering/leaving routine mode revokes older Portfolio token
families for that user/client/resource. Routines remain disabled by default.

CI diagnostics returned by Portfolio management are structured-only: safe bounded
check/test/file identity, classification, strict GitHub URL and non-reversible
digests. Raw GitHub Actions lines are never returned or persisted, and unknown
identity parsing fails to `unavailable`. Terminal recovery evidence follows the
existing 90-day payload-retention window and compacts to durable non-sensitive
proof. This entry is source documentation only until a release/deployment is
separately authorized.

## 2026-09-08 — Portfolio Manager 0.3 is available

The [manual recipient guide](PORTFOLIO-MANAGER.md) now describes the accepted
0.3 template configuration: five generic skills, no scheduled routines,
recipient-owned accounts and explicit policy 3 consent for selected existing
public or private projects. Owners review blueprint previews and approve exact
imports in Keelen Settings. The template share link and public availability are
confirmed: [open Keelen Portfolio Manager](https://x.ai/bot/iCqviUzbFmWEKAdNqkXKm)
and follow the guide to connect your own account.

This is the separate `https://keelen.ai/portfolio/mcp` surface. It does not change
the primary MCP setup or enable the separately merged optional 0.4 delegated
actions. Those actions require additional owner permission and deployed
availability; manual management reads use selected-project consent. This entry
makes no claim of native acceptance for a 0.4 template or routine.

## 2026-08-31 — closed tasks stop counting as open work

**What changed.** `project_status.open_tasks` no longer counts a `cancelled`
task. `close_task` now echoes `open_tasks` in its response, counted after the
close commits.

**Why it matters.** `close_task` writes the `cancelled` status and commits, but
`open_tasks` counted everything that was not `done`, so it reported the same
number immediately before and immediately after a successful close. The write
had always landed; the count had never learned the status. With no other
number moving, a close that did nothing looked exactly like one that worked —
including the second, idempotent close of a ticket already closed. The echoed
count makes the effect verifiable from the response alone.

**Compatibility.** Additive. `open_tasks` drops by the number of tasks closed
since a caller last read it; a caller that stored an earlier value should
re-read rather than compare across the change.

## 2026-08-31 — escalation recovery transitions are explicit and atomic

**What changed.** Three idempotent recovery tools were added for roadmap
rearming, platform recovery, and replanning.
`list_escalations.next_tool` now routes each card to the operation that actually
moves its task or roadmap item. `resolve_escalation` no longer acknowledges a
blocked task's final visible recovery card or a platform-policy conflict.

**Why it matters.** An acknowledgement used to hide a Needs You card while its
task stayed blocked. Roadmap dependency parks could be re-armed only from the
dashboard, and stale dependency wording could outlive the exact prerequisite
that had already merged. The new operations share the dashboard's locked state
transitions, use structural lineage and exact PR identities, and keep the card
open if its corresponding transition fails.

**Compatibility.** Additive except for the intentional fail-closed change to
`resolve_escalation`. Clients should follow each row's `next_tool`; a 409 on an
old generic acknowledgement means the task still needs its typed transition.

## 2026-08-28 — `project_status` reports delivery and planning-lane health

**What changed.** `project_status` gains two fields. `prs_merged_today` counts
the distinct pull requests whose merge landed today. `pm_lane` is
`{last_pm_iter_at, repo_access}`, where `repo_access` is `"ok"` or `"failing"`.

**Why it matters.** `pass_rate` is a local verification measure over the last
14 days of dev/QA runs and is independent of merges, so a project shipping
every day could read a low rate with nothing in the tool saying what actually
shipped. And the planning lane's repository reads fail quietly: a run that saw
nothing still finishes successfully and still moves `last_pm_iter_at` forward,
so a planning lane locked out of GitHub looked healthy on every field.

**Caveats to read with them.** `prs_merged_today` counts a merge timestamp that
is only recorded for projects on the automatic merge policy; on manual or
branch-only projects it reads 0 even while pull requests are merged by hand.
`get_onboarding_status`'s `github_connected` remains a PRESENCE flag — read
`pm_lane.repo_access` for live health.

**Compatibility.** Both fields are additive; existing clients do not need to
change. `pass_rate` is unchanged and is now documented for what it measures.

## 2026-08-28 — read the product goal and vision before you replace them

**What changed.** `get_product_goal(project_id)` and
`get_product_vision(project_id)` return the stored document and the timestamp
it was last set. Both are read-only.

**Why it matters.** Only the setters existed, and `set_product_goal` /
`set_product_vision` REPLACE the whole document rather than appending to it. An
agent with no way to read first could only overwrite blind, silently discarding
what the user had already recorded. Read, edit, then set the full result back.

**Compatibility.** Additive; existing clients do not need to change.

## 2026-08-28 — close a task that should not be built

**What changed.** The additive `close_task(project_id, task_id, reason,
superseded_by_task_id?, superseded_by_pr_number?)` tool closes a duplicate or
already-shipped task. The task is marked `cancelled` and keeps its acceptance
criteria, QA steps, and iteration history — this is not a delete.

**Why it matters.** There was no way to close a task at all: the board could
only move a task to `done` (which requires a merged pull request) or delete it
outright, which destroys the record of what was asked for. Duplicates therefore
stayed open, and unfinished tasks count against a project's planning capacity,
so they quietly stopped new roadmap items from being expanded.

**Operator confirmation.** Closing takes work off the board, so confirm with
the operator first. Pass a superseding PR number or task id whenever the work
really shipped elsewhere; that records provenance rather than a bare abandon.
A close does not claim the content reached the default branch, so tasks that
declared a dependency on the closed one keep waiting.

**Compatibility.** Additive; existing clients do not need to change. Replaying
the same close is a no-op.

## 2026-08-26 — explicitly retry a recovery-budget-blocked task

**What changed.** The additive `retry_blocked_task(escalation_id, decision_md)`
tool returns one eligible blocked task to the queue after you fix its recorded
recovery cause. `list_escalations` now reports server-derived
`task_retry_available` and routes each card to the correct tool. Eligibility is
rechecked under locks: the card must be an open `recovery_budget_exhausted_*`
task block, the task must still be blocked, and no other task blocker may remain.

**Operator confirmation.** This action spends compute and grants exactly one
task a fresh recovery episode. Confirm the retry with the operator. Merely
acknowledging a card with `resolve_escalation` remains non-retrying and removes
that card's retry authority.

**Compatibility.** This is additive; existing clients do not need to change.
Response-loss replay is idempotent and returns `requeued: false` after the first
successful retry.

## 2026-08-07 — rotated workspace tokens now carry the `klk_` prefix

**What changed.** Rotating your workspace token in the dashboard
(**Settings → MCP token → Rotate**) now returns a key that starts with `klk_`,
matching every other Keelen key. It previously returned a key with no prefix.

**Why it matters.** The prefix is what makes a key redactable. Keelen's own
logs and error reports strip any `klk_` value before writing it, so an
unprefixed key was the one shape that could survive into them. Rotating now
also upgrades you onto the redacted shape.

**Do you need to do anything?** No. Keys minted before this change keep working
until you rotate them, and nothing about how you send the key changed. If you
want the redaction benefit on an older key, rotate it once.

## 2026-08-06 — API keys are redacted from Keelen's logs and error reports

Nothing changed in the API. Keelen keys carry a `klk_` prefix, and every sink
Keelen controls now strips any `klk_` value before writing it — so a key can no
longer reach our application logs or our error-reporting service by riding
along in an exception or a stack frame. Your own client's transcript is still
outside our reach; see
[`SECURITY.md`](SECURITY.md#reveal-once-keys-rotation-and-revocation).

## 2026-08-06 — hourly caps on the two billable tools

**What changed.** `create_project` (10/hour) and `run_security_review`
(4/hour) are now capped per workspace — see
[`SECURITY.md`](SECURITY.md#rate-limits). Past a cap the tool returns
`ok: false` with `next_action: "wait"` and no `poll_after_seconds`, and starts
nothing at all.

**Why.** Both spawn real machine work and neither had a throughput cap.
`create_project`'s only ceiling was the total per-tier project count, and
`run_security_review`'s one-in-flight guard still allowed unbounded
back-to-back audits — so an agent retry loop could burn compute as fast as it
could call. Every other tool is a cheap read or a row update and is unaffected.

**Client action:** none for normal use — the caps are far above interactive
rates. If your client retries on a falsy `ok`, make it stop on
`next_action: "wait"` without `poll_after_seconds` and report to the user
instead. That is the same shape `run_security_review` already returned.

## 2026-08-06 — the key `verify_email` returns is a transcript surface

Documentation only; nothing changed in the server. [`SECURITY.md`](SECURITY.md#reveal-once-keys-rotation-and-revocation)
now says plainly that an API key minted over MCP passes through the model's
context window and lands in your client's transcript and any hosted provider's
logs, and what to do about it — including minting in the dashboard instead if
you would rather the key never reach a model.

## 2026-08-05 — `import_project` accepts a project kind

**What changed.** `import_project` gained three optional params —
`project_kind`, `stack`, and `preview_command` — and `get_onboarding_status`
now points the repo step at `list_github_repos` instead of `create_project`.

**Why.** Import detected a repository's kind from two root files
(`package.json`, `pyproject.toml`). Everything else resolved to `unknown`,
which blocks a project's dev lane. Several stacks recovered on their own once
the first setup run inspected the checkout, but a **monorepo** (detection is
root-only by design) and any stack without a standard root manifest (Java,
Ruby, PHP, .NET, Elixir) did not — and there was no way to correct the kind
over MCP, so those imports needed the web dashboard to finish. Passing
`project_kind` now settles it at import time, authoritatively.

Separately, `get_onboarding_status`'s repo step named `create_project` in its
machine-readable `next_tool` while mentioning import only in prose. A client
following `next_tool` literally — which the server instructions ask for —
therefore always scaffolded a **new** repo, even for a user who already had
one. That step now names `list_github_repos`, whose result tells you which
branch applies; `next_step` spells out both.

**Client action:** none required. The new params are optional and omitting
them preserves the previous behaviour exactly. If your client hardcodes an
expectation that the repo step's `next_tool` is `create_project`, read
`next_tool` dynamically instead.

## 2026-07-29 — protocol revision `2026-07-28` is served

The server now speaks MCP protocol revision **`2026-07-28`** alongside the
earlier handshake revisions, from the same endpoint, selected per request from
your `MCP-Protocol-Version` header.

**No client action is required** — existing configurations keep working
unchanged and every tool behaves identically on both. Clients on the new
revision additionally get `server/discover` and a cacheable `tools/list`. See
[`clients/generic.md`](clients/generic.md#protocol-support).

## 2026-07-29 — `next_action` is a string on every tool

**What changed.** `next_action` is now guaranteed to be a **string** on every
tool, drawn from a documented closed set — see
[the `next_action` registry](TOOLS.md#the-next_action-registry). Two responses
previously fell outside that shape:

- **`get_onboarding_status`** returned `next_action` as an **object**
  (`{kind, tool, instructions}`) — the only tool of 29 that did, so a client
  reading `next_action` uniformly broke on exactly the tool that drives
  onboarding. It now returns `next_action: "call_tool"` (or `"done"` when
  onboarding is finished), the tool to call in `next_tool`, and the prose in
  `next_step`.
- **`import_project`** (loop-off arm) and **`create_project`**
  (first-Request-failed arm) put a *tool name* where an action belongs
  (`next_action: "tool"` with a `tool` key; `next_action: "submit_request"`).
  Both now return `next_action: "call_tool"` with `next_tool`.

**What you need to do.** If you read `next_action` as a string and follow
`next_tool` / `next_step`, nothing. If you special-cased the
`get_onboarding_status` object, migrate to `next_action` / `next_tool` /
`next_step`.

**Compatibility (removed 2026-10-29).** For the migration window, the old
shapes still ride along:

| deprecated field | on | replaced by |
| --- | --- | --- |
| `next_action_detail` (the old object) | `get_onboarding_status` | `next_action` + `next_tool` + `next_step` |
| `tool` | `import_project` | `next_tool` |

Both are removed on **2026-10-29**.
