# Keelen portfolio surface

The portfolio surface at `https://keelen.ai/portfolio/mcp` is the Bot-facing
tenant-management plane behind the Keelen Portfolio Manager and is available to
existing workspace owners. Open the
[published manual 0.4.1 template](https://x.ai/bot/gvegGULyBESU9brTeOM_r) and use the
[recipient guide](PORTFOLIO-MANAGER.md) to connect your own account. This reference
also describes optional 0.4 management features. Manual reads use selected-project
consent; delegated actions require the separate owner opt-in described below.
It accepts project-scoped OAuth grants only — a
workspace API key is refused — and it exposes every authenticated tool from
[`TOOLS.md`](TOOLS.md) (except `signup` and `verify_email`) under one policy
table plus the tools below.

Every tool carries a `Policy:` line in its description: for an interactive
Portfolio credential, `allow_read` runs directly; `allow_recorded` needs
`record_decision` first and a stable `intent_key`; `owner_decision` needs a card
the workspace owner answered in the Keelen dashboard; `hard_deny` is listed so
an agent can explain it and is refused on call. A non-default `mcp:routine`
credential is a separate least-privilege principal: it can use only
`portfolio_digest`, `get_management_context` and exact delegated
`manage_blocker`; generic recorded writes and generic decision-card tools are
server-refused. A project outside the principal's project scope answers 404. The
same `intent_key` with the same arguments replays the first result while its
receipt is retained; with different arguments it is refused (409).

Terminal decision and intent payloads are eligible for compaction after 90 days.
Terminal Portfolio recovery records use the same 90-day window and retain only
non-sensitive durable proof such as project/PR-head identity, check
classification/digests, status/timestamps and delivery proof. Queue execution
nonces, machine/audit IDs and provider URLs are dropped at terminal compaction.
Live decisions and pending/unresolved actions retain the evidence required for
replay/recovery fences. Historical decision results expose `payload_redacted_at`
when details have been removed. Compact keys, digests and provenance remain: this
bounds payload retention and sweep work, **not lifetime row count**.

After receipt compaction, an exact retry returns HTTP 409
`intent_result_expired`, including for a previously failed action:

> This action's detailed receipt has expired. This key will not execute again.
> Read current project state before deciding whether further work is needed.

The old key never becomes executable again. Changed arguments still return
`intent_conflict`. Receipt expiry is not an unknown outcome or a successful
empty result; do not blindly choose a new key to repeat the action.

Third-party assistant template built by Keelen. The assistant platform does not
create, sponsor, endorse or operate this template. Review the full configuration
before adding it. No creator account or credentials are supplied.

Keelen permits anyone to use, copy and share this template, subject to applicable
platform terms. Each recipient must connect their own accounts. This permission
covers the template, not customer data or Keelen's private source repository.

The initial release was manual, for existing workspace owners and explicitly
chosen existing projects. Public or private repository access uses explicit
data consent, introduced in policy version 3. Optional delegated management described below
requires separate owner opt-in and deployed tool availability. Keep scheduled
Bot routines disabled unless the recipient separately enables one.
`create_project` and `import_project` are hard-denied on this mount while
disposable sandbox creation is deferred. The current policy version is 9.
A connection requires fresh
owner consent to selected project data reaching the assistant provider, binding
each selection to its repository and public/private visibility. Policy version 4
added the [delegated task close](#closing-a-delivered-task-on-a-recorded-decision).
Policy version 5 adds the
[safe acknowledgement](#acknowledging-an-auxiliary-card-on-a-recorded-decision)
and the tools [`get_task`](#get_task) and
[`withdraw_decision`](#withdraw_decision). Policy version 6 adds the delegated
[`requeue_for_review`](#returning-a-blocked-task-to-review-on-a-recorded-decision),
which restores an implemented head to review. Policy version 7 (unreleased) adds
[`retry_request_plan`](#retry_request_plan), which retries one Request whose
planning step failed. Policy version 8 (unreleased) adds the
[steering-rule controls](#steering-rules-on-an-owner-decision): a read of a
project's rules, and approval or retirement of one rule on an owner decision.
Policy version 9 (unreleased) adds [`get_request`](#get_request), which reads
the full text of one Request.
A connection keeps the policy version its owner approved: a newer
version does not disconnect it and does not widen it. See
[Tool policy versions and upgrades](#tool-policy-versions-and-upgrades). Legacy
grants and repository/visibility changes require reconnect; inaccessible or
unknown repositories are refused. Every operation checks current repository
authorization.
These changes do not affect the
primary MCP server's project-creation tools.

Management can expose selected project names, visions, goals, Requests, roadmap
content and progress to the assistant provider in the authenticated conversation.
Share only information you are authorized to provide and keep secrets out of chat.
Bots on one account may share skills, files, sessions and connectors; they are not
separate security boundaries. Do not save project data, mappings, conversations,
tokens or retry state into reusable configuration, shared skills or analytics.
Management consent is not public-showcase consent. Public showcases still reject
private repositories. Keelen's 90-day terminal payload retention does not control
the provider's conversation or shared-environment retention.

## Tool policy versions and upgrades

Each connection records the tool policy version its owner approved at consent.
Keelen evaluates every call of that connection against that version. A later
server release never changes the recorded version and never ends the
connection.

**Supported consented versions:** `4`, `5`, `6`, `7`, `8`, `9`.

- A connection approved under an older supported version keeps working. Every
  read and write that version allowed is still allowed, with the same decision
  rules.
- A tool or mode that a later version added is refused for that connection
  with `policy_upgrade_required` until the owner approves the newer version.
  This includes a read tool that a later version added, such as `get_task` for
  a connection approved under version 4. A read that existed at the approved
  version is never refused because the versions differ.
- A path that the approved version already had stays available. A connection
  approved under version 4 can still use an owner-approved
  `resolve_escalation`; only the recorded acknowledgement needs version 5.
- A security restriction in a later version applies to every connection, but
  only to the tools or modes that it names.
- A version outside the supported list (older, unknown or newer than the
  server) is still refused with 403 `policy_version_mismatch`. That connection
  needs a new Portfolio consent.

Each tool description names the server's current policy version. The
connection's own version can be older.

#### The `policy_upgrade_required` error

The refusal is an MCP tool error (`isError: true`), not an authentication
failure. The access token and the connection stay valid, no OAuth challenge is
sent, and the call changes nothing and uses no decision or mutation slot. The
error text names the tool and both versions. The same facts are in
`structuredContent`.

**Structured fields:** `code`, `tool`, `capability`, `consented_version`,
`introduced_version`, `approval_link`.

- `code` is always `policy_upgrade_required`.
- `tool` is the tool that needs the newer version. For `record_decision` and
  `open_decision`, this is the tool that the decision binds when that tool is
  the later addition.
- `capability` is the capability that needs the newer version: `tool:<name>`
  (the tool itself), `mode:<tool>:<action>` (an `action` value that accepts a
  recorded decision), `bootstrap:<tool>` (a write that needs no
  `decision_id`), `proof:<tool>` or `duplicate:<tool>` (a recorded decision
  that suffices with Keelen's own proof), `action:<name>` (a `manage_blocker`
  action) or `routine:<tool>` (a tool an unattended routine may call).
- `consented_version` is the version this connection approved.
- `introduced_version` is the first later version that has the capability.
- `approval_link` is the Keelen dashboard path for this connection's approval,
  `/dashboard/needs-you?policy_upgrade=<grant-id>`.

When an agent receives this error:

1. Do not retry the call, and do not start OAuth again.
2. Tell the owner which tool needs which policy version, and that every call
   the connection could already make still works.
3. Ask the workspace owner to approve the update in Keelen, and give the
   `approval_link`.
4. Continue with work that the approved version allows. Use an owner decision
   card where the approved version already offers one.

Only the workspace owner can approve a newer version, in Keelen. No MCP tool
approves it. The owner sees one approval card per connection, in Needs you and
in Settings → Connected apps. The card lists what the update adds, and one
click approves it. There is no OAuth flow. The approval does not change the
token, the expiry, the projects, the charter or the autonomous management
settings, and the next call of the connection uses the approved version. When
an update asks for a review of the autonomous management choices, the card
shows the current choices and the owner confirms them in the same step.

Keelen sends the owner one email for each connection and policy release that
has an update to approve. The email lists the changes and links to the card. A connection that is two
releases behind gets one email that lists both.

A Portfolio re-connect of the same connection still works and also records the
current version. A connection that was revoked, that expired or that has an
unsupported version has no card: it needs the re-connect.

#### Status fields in `portfolio_digest` and `get_management_context`

Both results carry two top-level fields, so an agent can report a pending
update before a call is refused:

**Status fields:** `policy_upgrade_available`, `policy_upgrade`.

- `policy_upgrade_available` is `true` when a later version adds something
  this connection's scopes can use. Otherwise it is `false` and
  `policy_upgrade` is `null`. For an unattended routine connection, only
  changes to the tools a routine may call count.
- `policy_upgrade` (`consented_version`, `current_version`, `changes`,
  `approval_link`, `delegation_review_required`) describes the update.
  `changes` is a list of plain sentences, one per change, in version order.
  `delegation_review_required` is `true` when the owner must review the
  autonomous management choices as part of the approval.

When `policy_upgrade_available` is `true`, tell the owner once per management
run what the update adds and give the `approval_link`. Do not treat it as a
blocker: current work continues.

#### Re-connecting an existing connection

A Portfolio re-connect always records the current policy version and renews
the expiry. It keeps the autonomous management settings (enabled state,
project categories, attempt limit and permission revision) and the charter
version when the approval changes nothing: the connection was not revoked, and
the projects, the charter text, the repository and visibility of each project,
the scopes and the routine or interactive mode are all the same as before.
Queued delegated work then stays valid. Two cases are never "nothing
changed": a policy update that asks the owner to review the autonomous
management settings, and a connection on a policy version Keelen does not
support.

Any other re-connect moves the permission revision, so delegated work queued
under the old settings will not run. It keeps autonomous management on for
the projects that stay selected, with the same project
categories and attempt limit; a project the owner unticks loses its
categories, and autonomous management turns off when no delegated project
remains. A re-connect never turns autonomous management on. Four re-connects
still turn it off until the owner enables it again: one after revocation, one
that switches between routine and interactive mode, one with a policy update
that asks for an autonomous management review (or an unsupported policy
version), and one whose stored settings are invalid.

## Closing a delivered task on a recorded decision

`close_task` stays `owner_decision` on this surface (policy version 4). One
narrow case accepts a decision from `record_decision` instead of an owner card:
a task whose work another merged PR already delivered. All of these must be
true when the call is admitted, and again immediately before the close:

- The task is `blocked` on `no_change` and no iteration has claimed it.
- `superseded_by_pr_number` names a PR of this project's repository that GitHub
  reports merged.
- That PR's complete changed-file list covers every file of the task's own PR.
  The task's own PR comes from Keelen's task, iteration and attempt records,
  must be the only one, and must not have a new head while the check runs.
- `superseded_by_task_id` is not given. That argument moves dependent tasks and
  still needs an owner card.
- The connection has current authority for the project and the arguments.

Bind the decision to the exact `close_task` arguments, as for any recorded
write. Keelen records the proof identifiers (PR numbers, heads and a digest of
the file list) with the admitted action, and the close is refused when the
proof found immediately before the close differs. A successful close records
the task as superseded by that PR, so its dependent tasks are released. It does
not close or merge the task's own PR.

A refusal is a result, not an error, in the usual limit shape
`{ok: false, reason, limit: 0, next_action: "wait", next_step}`:

| `reason` | Meaning |
| --- | --- |
| `owner_decision_required` | The task or the arguments are outside this rule. Use `open_decision` for an owner card. |
| `delivery_not_proven` | GitHub did not prove the merge and the file coverage, or the proof changed. Do not retry on a recorded decision; use `open_decision`. |
| `delivery_proof_timeout` | GitHub did not answer within 5 seconds. Wait, then retry the same call, or use `open_decision`. |

A refusal at admission uses no decision and no mutation slot. A refusal found
immediately before the close changes nothing, marks the action failed and
returns the decision unused. A recorded `close_task` call outside this rule gets
`owner_decision_required`. An owner-approved close is unchanged.

Keelen also closes such a task without a Bot when a stronger proof holds: the
merged PR belongs to another task of the same roadmap item, and every file of
the task's own PR has the same content in that PR, in the merged PR and on the
default branch. That close uses the reason `delivered-by-PR-N`.

## Acknowledging an auxiliary card on a recorded decision

`resolve_escalation` stays `owner_decision` on this surface.
One narrow case accepts a decision from `record_decision` instead of an owner
card: a card that is not the task's only open blocker. All of these must be
true when the call is admitted, and again immediately before the write:

- The card is open and its kind is `task_block` or `operator_action`.
- The card names a task of the decision's project, and that task is `blocked`.
- At least one other open blocker card that `list_escalations` shows remains on
  the same task. The acknowledgement therefore cannot remove the task's last
  recovery path, and it does not return the task to the queue.
- The card's reason is not `platform_policy_conflict`. A platform conflict
  that Keelen caused uses `resolve_platform_regression`.
- The card is not a project pause. To resolve a pause resumes the project, so
  it always needs an owner card. The identifier `orphan:<project_id>` is
  refused on this surface.

Keelen proves the rule from its own records. No argument can assert it: a flag
or a proof object in the call is ignored. Bind the decision to the exact
`resolve_escalation` arguments (`escalation_id`, `decision_md`), as for any
recorded write. Keelen records the card, the task and the remaining blocker
with the admitted action. Immediately before the write it locks the card and
the task and checks the rule again. A different remaining blocker is accepted.
No remaining blocker is refused.

A refusal is a result, not an error, in the usual limit shape
`{ok: false, reason: "owner_decision_required", limit: 0, next_action: "wait",
next_step}`. Use the recovery tool that the card names (`retry_blocked_task`,
`replan_task`, `close_task`, `resolve_platform_regression`), or use
`open_decision` for an owner card. A refusal at admission uses no decision and
no mutation slot. A refusal found immediately before the write changes nothing,
marks the action failed and returns the decision unused. An owner-approved
acknowledgement is unchanged.

## Returning a blocked task to review on a recorded decision

`requeue_for_review` is also a tool of the primary server, where only a
personal workspace owner connection can call it, with a `request_id` instead
of a decision (see [`TOOLS.md`](TOOLS.md#requeue_for_review)). This surface
never runs that owner form. It registers its own delegated form in its place:

**Params:** `task_id: str`, `expected_head_sha: str`, `reason: str`, plus a
`decision_id` from `record_decision` and a stable `intent_key`. There is no
`request_id` on this surface.

**Policy:** `allow_recorded`. Added in policy version 6: a connection approved
under version 4 or 5 gets `policy_upgrade_required` until the owner approves
the update. An unattended routine cannot call it.

Restores one blocked task to `done`, which means implementation awaiting
review. Its own open `keelen/iter-*` PR must have completed green checks,
confirmed mergeability, and the exact 40-character expected head. The latest
dev iteration must have succeeded and verified that same PR head. Active work,
workflow ownership, a competing recovery task, owner stop, and open owner
action cards refuse. An open `recovery_orphan_blocked` task block does not
refuse. A reason must contain 1 to 2,000 characters.

The existing PR review scan finds the PR. Existing review, design, CI,
acceptance and dependency checks still control merge. This operation starts
no development retry, records no delivery, clears no review hold or card,
and resets no recovery budget. It shares `retry_blocked_task`'s daily
reservation of one action per task per connection; an owner-approved decision
uses the existing exception.

The receipt binds task, PR, head, decision and intent. The same intent key
and arguments return the same receipt. A refusal is a result in the shape
`{ok: false, reason: "review_requeue_refused", cause_code, message, limit: 0,
next_action: "wait", next_step}`; the decision is unspent and the failed
reservation does not use a daily slot. `cause_code` is one of the stable codes
listed for the tool in [`TOOLS.md`](TOOLS.md#requeue_for_review), and
`message` is the fixed sentence for that code. Neither field carries GitHub or
exception text. A daily or mutation-window limit keeps its own `reason`
(`retry_per_task_per_day` or `mutation_window_exhausted`) and adds
`cause_code: "budget"` with its fixed `message`.

## Steering rules on an owner decision

`list_steering_rules`, `approve_steering_rule` and `retire_steering_rule` are
tools of the primary server too (see
[`TOOLS.md`](TOOLS.md#list_steering_rules)). This surface serves the same
handlers under its own policy. All three were added in policy version 8: a
connection approved under an older version gets `policy_upgrade_required` for
them until the owner approves the update. An unattended routine cannot call
any of them.

- `list_steering_rules(project_id)` is `allow_read`. It returns the project's
  active and pending rules with `state`, `origin` and the source identifiers.
- `approve_steering_rule(project_id, rule_id)` and
  `retire_steering_rule(project_id, rule_id)` are `owner_decision`. A
  recorded decision is never enough: call `open_decision` with the exact
  arguments, wait for the owner to answer the card in Keelen, then call the
  tool with that `decision_id` and a stable `intent_key`.
- The rule must belong to the `project_id` you pass. A rule of another
  project, even one this connection manages, answers `project not found`
  before admission, and the write checks the same binding again under the
  rule's row lock.
- Approval changes only a `pending` rule and never re-activates a retired
  one. Retirement works for any rule, keeps its text and history and shows
  in Loop Activity. Repeating either call changes nothing.

## The portfolio-only tools

These tools exist only on this surface — the primary `https://keelen.ai/mcp`
server does not register them. For an INTERACTIVE Portfolio principal, the two
keyword parameters below are not limited to these tools: every `allow_recorded`
or `owner_decision` write on this surface accepts them — the tools below AND
every re-exposed primary write such as `submit_request` or `close_task`. The
wrapper adds both parameters. `manage_blocker` additionally accepts optional
`routine_context`; a routine principal uses that context plus its server-derived
intent key and does not supply a decision ID:

- `intent_key: str` — a stable key you choose per intended action. Required
  on every write; the same key with the same arguments replays the first
  result instead of running twice until receipt compaction (then
  `intent_result_expired`), and the same key with different arguments is
  refused (409).
- `decision_id: str | None` — the id `record_decision` returned for this
  exact project, tool, and arguments. Required (400 if missing) on interactive
  writes **except** the four meta-writes: `record_decision`, `open_decision`,
  `preview_blueprint`, and `withdraw_decision`.
  A `mcp:routine` principal is not allowed to mint those generic cards;
  `manage_blocker` verifies its server-issued `routine_context` instead.

**Optional management permission**

OAuth connection, template copying and blueprint approval do not enable
autonomous management. An active owner can explicitly save a delegation for
selected projects already in the connection's grant in Settings → Connected
apps. Categories are independent:

| Category | Delegated work |
| --- | --- |
| `clarifications` | Routine Request answers within the approved project brief, and answers to planning questions on a roadmap item |
| `escalation_recovery` | Eligible blocked-task retries, non-destructive platform-conflict plans and dependency rearm with authoritative proof |
| `pr_recovery` | Eligible corrective work requested through Keelen's existing recovery workers; exact offered actions depend on current PR evidence |

Unattended execution additionally requires a dedicated Portfolio OAuth
authorization requesting `mcp:read mcp:write mcp:routine`. That scope is not
requested by default and cannot be combined with `mcp:admin`. Entering or leaving
routine mode replaces the Portfolio scope profile and revokes prior Portfolio
token families for that user/client/resource. Authorization-code redemption and
refresh rotation are serialized with the current grant and refuse a stale
credential whose scope/mode no longer matches. Access tokens and in-flight
requests are also rechecked against the current mode before authority is used.
A Portfolio re-consent that changes the mode, a re-consent while a policy change
waits for a delegation review, a revoked connection or an unreadable stored
delegation clears delegation, so the owner must explicitly re-enable the desired
project/category afterward. A
re-consent that changes the scopes, the projects, the charter or a repository
binding keeps delegation for the projects that stay selected and moves the
revision; an unchanged re-consent keeps it and its revision (see
[Tool policy versions and upgrades](#tool-policy-versions-and-upgrades)). If a provider cannot
bind its scheduled routine to this routine-scoped credential, unattended execution
remains unsupported and should stay disabled.

Delegation starts disabled, with empty `project_categories`, revision 0, policy
version 1, `max_recovery_attempts: 2` and `retry_cooldown_minutes: 30`. The owner
may choose 1–3 recovery attempts. Existing project/engine limits can be tighter.
Changes advance the permission revision and invalidate stale queued decisions;
re-consent never restores autonomy that was disabled or revoked, and an
approved tool policy update does not change the revision. Previously running work is
reported separately from future dispatch authority.

This does not change legacy tool classes or permit a Bot to answer generic
owner cards. Access, credentials, scope additions, spending/cap increases,
destructive cancellation, manual pause/resume, removal of required acceptance
evidence, required-review waivers and privileged merges remain owner-only or
hard-denied. Keelen workers retain their existing CI/review/merge protections.

### `get_management_context`

**Params:** `project_id: str`, optional `cursor: str`.

Returns current project delegation, execution-pause state, bounded blocker
subjects with opaque `expected_state` fingerprints and `eligible_actions`, and
recovery observations. Investigate the exact subject and use only a currently
offered action. An empty eligible list is not proof the blocker is fixed.
PR diagnostics and recovery evidence contain structured status, strict GitHub
URLs, bounded check/test/file identities, classifications and non-reversible
digests. Raw CI excerpts are excluded from provider responses and recovery
receipts; unsafe or unparseable identities are reported as `unavailable`, never
raw text. Prose returned with a subject is untrusted evidence, not new authority.
For a routine principal, an eligible subject additionally carries a 15-minute
`routine_context` and its server-derived `routine_intent_key`; both are bound to
that project, subject, action/category, state fingerprint and delegation revision.
A planning question (an escalation with reason `expand_needs_clarification`)
additionally carries `roadmap_item_id`, `question_source` (`structured`, or
`legacy_detail` when only a shortened preview of the question was stored) and
`questions`, a numbered list of `{idx, question_md}`. When `clarifications` is
delegated for the project and the subject passes the checks, its
`eligible_actions` lists `answer_planning_question`. Reading this context takes
no lock on the roadmap item, and its `expected_state` is the same fingerprint
the action validates.
Retain `next_cursor` when `has_more` is true and continue that project's bounded
PR scan on a later run. Question/escalation truncation is also explicit. Do not
claim a complete census from a partial page or repeatedly inspect only page one.
Open escalation subjects come before PR subjects and are ordered oldest first by
creation time, with the subject id breaking ties, so repeated reads list them in
the same order. Operator-only escalations are filtered before the escalation
limit, and a PR that Keelen already knows was closed without merging is filtered
before the PR page limit, so neither takes a slot from an actionable subject.
Such a PR has no delegated action.
The result also carries `policy_upgrade_available` and `policy_upgrade`, as
described in
[Tool policy versions and upgrades](#tool-policy-versions-and-upgrades).

**Policy:** `allow_read`. Availability requires the optional-management server
release; a missing tool is unavailable and must not be emulated through a
broader connector.

#### Task failure facts

A task-scoped subject here, and a task-scoped row of `list_escalations` on this
surface, carry the same `task_diagnostics` object:

- `reopen_budget`: `{"used": <int|null>, "cap": <int>}` — the task's reopen
  count and Keelen's reopen cap.
- `failure_status`: `available`, `none_recorded` (no current failure is
  recorded) or `unavailable` (the task could not be read in this project, or
  the facts could not be read at all; every fact is then unknown). On
  `list_escalations`, a failed read of these facts does not fail the call: the
  rows are returned and each task-scoped row gets the `unavailable` object.
- `failures`: at most 12 current (not yet cleared) failures, newest first, with
  `failures_truncated` set when more exist. Each failure has its evidence
  `stage` (`ci`, `e2e`, `gate`, `verify`, `review`, `preflight`), the
  `observed_head` commit it was seen at (or `unknown`), a `classification`
  (`code_failure`, `infrastructure_failure` or `unknown_failure`), safe
  `checks` (`{name, digest}`, `name` is `unavailable` when it is not safe to
  show) and `failure_identities` (`{file, line?, column?, test?, digest}`) with
  `identity_status`.

An older failure keeps the head it was observed at; it is not a failure of the
current head. File identities keep their full extension (`.tsx`, `.jsx`,
`.pyi`, `package.json`) and a `path:line:column` location. A pytest `FAILED
file.py::test` line yields a test identity and also a bare file identity. Raw
evidence text, log excerpts and failure signatures are never returned, and the
native recovery `detail_md` and `recommended_action` stay omitted for
diagnostic escalations. These facts are presentation only: they are not part of
`expected_state`.

### `manage_blocker`

**Params:** `project_id: str`, `action: str`, `subject_id: str`,
`expected_state: str`, `parameters: dict`. Interactive managers also pass the
exact recorded `decision_id` and a stable `intent_key`. A routine principal must
not pass a decision ID; it passes the exact `routine_context` and
`routine_intent_key` returned for this subject by `get_management_context`.

| Action | Subject | Parameters | Category |
| --- | --- | --- | --- |
| `answer_clarification` | Current Request thread | `answers`, using the Request answer schema | `clarifications` |
| `retry_task` | Current task-block escalation | `decision_md` | `escalation_recovery` |
| `resolve_platform_conflict` | Platform-conflict escalation | `decision` (`reuse_existing_evidence`), `decision_md` | `escalation_recovery` |
| `rearm_dependency` | Dependency escalation | Empty object | `escalation_recovery` |
| `recover_pr` | Originating task identified by current context | Empty object | `pr_recovery` |
| `answer_planning_question` | Planning-question escalation (reason `expand_needs_clarification`) | `answer_md` | `clarifications` |

Use `reuse_existing_evidence` with `resolve_platform_conflict`. Do not send
`split_task`: it does not decompose the task and does not create a follow up
task, so never use it to create a follow up. Every other platform decision needs
an owner decision, and a delegated call returns `403 owner_decision_required`.

Interactive managers record the exact arguments with `record_decision` before
calling, preserving the existing manual behavior. Routine credentials cannot
call `record_decision` or `open_decision`: the server verifies the short-lived
routine context, rechecks current delegation/state and creates the exact
autonomous decision internally. The raw context is never persisted or logged;
its digest is a unique replay fence and deterministically selects the only valid
routine intent key. Admission and effect-time checks bind current grant, project,
charter, subject, action/category and permission revision. Changed PR heads/state
require fresh investigation and a fresh server-issued context.
The context's eligibility is necessary, not a promise that later admission will
succeed under concurrent changes or limits.

The result identifies the recovery, decision, subject, permission revision,
attempts, observed status and evidence. Follow recovery through current context.
Requested work, running work, checks pending, merge, deployment pending and
verification are different facts. `verified` applies to the original condition:
a clarified Request is not a deployed code fix. Inspect the accompanying
evidence before making a delivery claim. Closed escalation or task `done`
alone proves neither merge nor deployment.

Recovery identity and budget are shared by the relevant subject across caller
intent keys. Do not retry unchanged failure, bypass cooldown, mint duplicate
work or use fresh keys after an ambiguous effect. Existing exact-replay and
expired-receipt fences still apply. Report unauthorized/exhausted/unknown
outcomes with the remaining blocker; never silently dismiss it.

#### Answering a planning question

A planning run turns one roadmap item into tasks. When the planner cannot do
that without a product decision, it stops and asks one or more planning
questions about that item. The item then waits: `list_roadmap` reports
`skip_reason: awaiting_clarification`, and the escalation appears in
`get_management_context`.

Use this sequence:

1. Call `get_management_context` and find the subject whose `eligible_actions`
   lists `answer_planning_question`. Read every entry in `questions`.
2. Call `manage_blocker` with `action: "answer_planning_question"`, the
   escalation id as `subject_id`, the subject's `expected_state`, and
   `parameters: {"answer_md": "..."}`. `parameters` has exactly that one key.
   Give ONE answer that covers all of the questions. The answer is 1 to 4,000
   characters after trimming, and at most 16,384 UTF-8 bytes.
3. Follow the planning recovery through `get_management_context`. Do not send
   the answer again.

The answer is stored with the roadmap item, the question closes, and the next
planning run for that item reads the questions and the answer. Do not edit the
item summary to answer a planning question, and do not file a new Request for
it: the planner does not read an answer from either.

An accepted answer does not start a planning run. Normal scheduler gates still
decide when the item is planned. A `verified` planning recovery means that a
planning run used the answer. It is not proof of a merge or a deployment:
`source_changed` and `deployed` stay `false` for this action.

Responses to expect:

| Response | Meaning | What to do |
| --- | --- | --- |
| 409 `subject_state_changed` | The question, its item or its round changed after you read the context. | Read the context again. Answer the current question. |
| 409 `blocker_no_longer_open` | The question is already closed, for example because the owner answered it or edited the item. | Do not retry. Read the current state. |
| 409 `planning_subject_busy` | Another transaction held the item, the question or a related record. Nothing was stored and no recovery attempt was used. | Read the context again, then retry the same intent. |
| 409 `planning_question_already_answered` | This question round already has an answer. | Do not retry. |
| 409 `roadmap_item_not_queued` | The item is no longer queued (for example, it was cancelled or already planned). | Do not retry. |
| 409 `workflow_item_contained` | The item belongs to a staged workflow and cannot be answered here. | Report it to the owner. |
| 409 `not_planning_question` | The subject is not a planning question on a roadmap item. | Use an action the context offers for that subject. |
| 409 `execution_paused` | The project is paused. | The owner must resume the project first. |
| 409 `recovery_cooldown` | A delegated answer for this item was made less than 30 minutes ago. | Wait, or ask the owner to answer in the dashboard. |
| 409 `recovery_attempts_exhausted` | The delegated planning budget for this item is used. | Report it to the owner. |
| 409 `recovery_already_in_progress` | An earlier answer is stored and the item waits for its planning run. | Wait. Follow the recovery. |
| 422 `invalid_planning_answer` | The answer is empty, too long, or contains a control character. | Correct the answer. |
| 422 `planning_answer_not_renderable` / `planning_answer_too_large_for_prompt` | The answer cannot be given to the planner in a usable form. | Shorten or rewrite the answer. |

Exact replay is unchanged: the same `intent_key` with the same arguments returns
the first result and does not store a second answer.

Budget and cooldown. A planning answer has its own recovery identity for each
roadmap item. It is separate from the `rearm_dependency` identity of the same
item, so the attempts and the cooldown of one do not affect the other. The
planning budget is shared by every question round of that item: a new question,
a new `intent_key` or a different manager does not give a new budget. The
default is two attempts with a 30-minute cooldown.

Example. You answer a planning question. Four minutes later the planning run
asks a second, new question about the same item. A delegated answer to the
second question returns `recovery_cooldown`, because the 30-minute cooldown of
the first attempt is not complete. No attempt is used. The workspace owner is
not subject to this cooldown or to the attempt limit: the owner can answer the
second question immediately on the question's card in the Keelen dashboard.
After two delegated answers on one item, a third returns
`recovery_attempts_exhausted`, and the owner answers it.

Rare failure. A concurrent change to the same item can make the database stop
one transaction. The call then returns the generic operation-failed error, not
`planning_subject_busy`, and no answer is stored by that call. Read the current
context before you decide. Follow the normal rules for an unresolved intent: do
not choose a new key to repeat an action whose outcome is not known.

A planning question can also be sent to a webhook endpoint as an
`operator_action.created` event. That event does not contain the question list.
It is sent only when the operator enabled the notification setting for the
project and the endpoint subscribes to that event type. Read the questions
through `get_management_context`.

### `preview_blueprint`

**Params:** `project_id: str`, `blueprint: dict`, `mapping: dict[str, str]`,
plus `intent_key` (required) and `decision_id` (accepted, ignored).

Validates and normalizes a version 1 blueprint, maps client-local project IDs
to explicitly chosen existing Keelen projects, and opens an owner approval
card. It creates no projects, changes no project brief and files no Requests.
Every mapped project must be in this connection's grant, match its consented
repository and visibility, have current repository authorization, be active,
and have no enabled native Owner agent. The
anchor `project_id` must appear among mapped targets. Unknown mapping keys
and duplicate targets are refused. Unmapped blueprint entries are shown as
omitted and will not be imported.

The blueprint has `schema_version: 1` and 1–25 `projects`. Each project has a
unique lowercase slug `local_id` (1–64 characters), `name` (1–120), optional
`vision`, `goal`, and `seven_day_plan` (each at most 4,000), up to ten
`owner_rules` (each 1–500), `priority` (1–100, default 1), and up to two
`requests` with `title` (1–120) and `text`. The composed Request
`title + "\n\n" + text` must be at most 16,000 characters. Unknown fields
and blank required text are refused. Omitted optional prose stays unchanged
on import; a provided empty vision or goal clears that value.

Visions and goals replace provided fields; Requests enter the planning queue.
Priorities, seven-day plans and owner rules are planning material only, with
no automatic scheduling or rule activation.

**Policy:** `allow_recorded` (bootstrap meta-write).

**Result keys:** `blueprint`, `mapping`, `omitted_local_ids`,
`import_arguments`, `decision_id`, `status`, `expires_at`,
`planning_only_fields`, `next_action`, `next_step`.

**`next_action` values:** `wait`. Show the preview to the owner and stop.

### `import_blueprint`

**Params:** the preview's exact `import_arguments` (`project_id`,
`preview_token`, normalized `blueprint`, normalized `mapping`), plus
`decision_id` (the preview's owner-approved card) and `intent_key` (required).

After the owner approves in Keelen Settings or Decision cards, imports the
exact preview once. Changing the blueprint, mapping, anchor or preview token
requires a new preview and approval. A generic decision card does not replace
a server-created blueprint preview. Revoked or expired connections and
projects that have become ineligible are refused before changes.

Mapped brief changes, all Requests, the durable import receipt, the completed
intent and card consumption commit together. Every Request counts toward the
project's daily limit; the mutation window counts every mapped Request and
provided vision or goal replacement, with a minimum cost of one per import.
Split an oversized batch into smaller separately approved previews. A second
intent cannot spend the same approval. Preserve the original intent key for
an exact retry. An unresolved outcome must be reconciled against current
state; do not blindly retry it under a new key.

The owner-only Settings activation status uses the minimal import receipt
after detailed intent payloads expire. It contains IDs, counts and a digest,
not blueprint text. Import success records planning work and never proves
product delivery.

**Policy:** `owner_decision`.

**Result keys:** `import_id`, `status`, `projects` (each `local_id`,
`project_id`, `request_ids`), `omitted_local_ids`, `planning_only_fields`,
`next_action`, `next_step`.

**`next_action` values:** `done`.

### `record_decision`

**Params:** `project_id: str | None`, `rationale_md: str`, `refs: list[str]`,
`tool: str`, `canonical_args: dict`, `category: str | None = None`, plus
`intent_key` (required) and `decision_id` (accepted, ignored).

Records WHY you are about to call `tool` with exactly `canonical_args` on
`project_id`. `project_id` may be omitted only when `tool` is `create_project`
or `import_project`. The binding is exact: a later call to `tool` must carry
the same `project_id`, `tool` name, and arguments (excluding `decision_id`
and `intent_key`) or the mutation is refused. Valid for one hour, single use.

**Policy:** `allow_recorded` (a bootstrap meta-write — see above).

**Result keys:** `decision_id`, `status`, `expires_at`, `next_action`,
`next_tool`, `next_step`.

**`next_action` values:** `call_tool`.

### `open_decision`

**Params:** `project_id: str | None`, `question_md: str`,
`options: list[dict]`, `recommendation: str | None`, `evidence: list[str]`,
`tool: str | None = None`, `canonical_args: dict | None = None`, plus
`intent_key` (required) and `decision_id` (accepted, ignored).

Asks the workspace owner and stops. Only a human answers, in the Keelen
dashboard — this surface has no answer operation. Pass `tool` and
`canonical_args` when the card authorises one exact mutation (its options
become approve/reject); omit them for an informational question with up to
four options of your own. `project_id` may be omitted only when `tool` is
`create_project` or `import_project`. Open for seven days.

**Policy:** `allow_recorded` (a bootstrap meta-write — see above).

**Result keys:** `decision_id`, `status`, `expires_at`, `next_action`,
`next_step`.

**`next_action` values:** `wait`.

### `list_decisions`

**Params:** `project_id: str | None = None`, `status: str | None = None`.

Lists the cards and recorded decisions that this connection created, newest
first, at most 50 per call. Poll this rather than looping on an open card.

With no `status`, the list has every status except `cancelled`. Pass
`status="cancelled"` to read cancelled cards, including the cards this
connection withdrew. Keelen applies the connection, workspace, project and
status filters before it takes the 50 rows, so other rows cannot hide yours.

**Policy:** `allow_read`.

**Result keys:** `decisions`, `next_action`.

Each decision also has three objects. Each one is `null` when it does not
apply:

- `withdrawal` (`decision_id`, `status`, `withdrawn_at`, `reason`,
  `principal_id`, `intent_id`): present when this connection withdrew the card
  with [`withdraw_decision`](#withdraw_decision). A card that the owner
  cancelled has the same `cancelled` status and a `null` `withdrawal`. After
  the 90-day receipt compaction, `reason` is `null`.
- `linked_task` (`id`, `status`, `github_pr_url`, `pr_number`, `merged_at`,
  `pr_closed_unmerged_at`, `completed_at`): the task that the card is about.
- `linked_escalation` (`id`, `kind`, `reason`, `status`, `resolved_at`): the
  escalation that the card is about. `status` is `open` or `resolved`.

Use `linked_task` and `linked_escalation` to decide if an open card is still
necessary. Keelen reads a link only from the structured arguments of the
card's own tool: `task_id` for `close_task`, `replan_task` and `requeue_for_review`,
`escalation_id` for `resolve_escalation`, `retry_blocked_task`,
`rearm_roadmap_item`, `resolve_platform_regression`,
`resolve_platform_policy_conflict` (served only when ui-review autonomy is
switched off) and `retry_request_plan`, and `subject_id`
for a `manage_blocker` action whose subject is a task or an escalation. When a
linked escalation belongs to a task, `linked_task` is that task. Keelen never
reads an identifier from question text or evidence. An informational card has
no structured arguments, so both objects are `null`.

A link is also `null` when the row does not exist, is not in the decision's
own project and workspace, or is an escalation that Keelen hides from every
customer list. `github_pr_url` is returned only when it is a GitHub pull
request URL, and `pr_number` comes from that URL. No escalation detail,
recommendation, log text or other field is returned.

**`next_action` values:** `done`.

### `withdraw_decision`

**Params:** `target_decision_id: str`, `reason: str`, plus `intent_key`
(required) and `decision_id` (accepted, ignored).

Withdraws one open owner card that this connection opened with
`open_decision` or `preview_blueprint`, and records why. Use it when the card
is no longer necessary. The subject is `target_decision_id` because
`decision_id` is the governance parameter.

The card must be an owner card that is open, not answered, not used and not
expired. It must belong to this connection (the same approved connection,
also after a token refresh) and to a project that this connection can
manage. Keelen applies the current repository consent and native-Owner checks
of that project.

`reason` is required text of 1 to 2,000 characters after Keelen removes
leading and trailing white space. A longer reason is refused; Keelen does not
shorten it. Keelen stores and returns the reason after it removes credential
shapes and internal names.

**Policy:** `allow_recorded` (a bootstrap meta-write — see above). The tool
needs no `record_decision` and no owner approval: it only removes this
connection's own request for an owner decision, and it gives no authority.
A routine (`mcp:routine`) credential cannot call it. Each withdrawal uses one
slot of the ordinary mutation limit.

**Result keys:** `decision_id`, `status`, `withdrawn_at`, `reason`,
`principal_id`, `intent_id`, `next_action`.

`status` is always `cancelled`. `principal_id` identifies the connection and
`intent_id` identifies this receipt. The withdrawal, the receipt and one audit
record are stored together or not at all.

The same `intent_key` with the same arguments returns the same receipt and
writes nothing. The same key with other arguments is refused with 409
`intent_conflict`. After the 90-day receipt compaction the same call returns
409 `intent_result_expired`; it never withdraws again.

A withdrawn card leaves the owner's queue and the default `list_decisions`
view. It cannot be answered, and it cannot authorise a write: a call that
passes its id is refused with `decision_cancelled`. The owner sees the reason,
the time and the connection in the dashboard history.

A withdrawal changes the card only. It does not resume, unblock, retry, close
or change a task, an escalation or the scheduler.

**Refusals:**

| Refusal | Meaning |
| --- | --- |
| 404 `decision_not_found` | The card does not exist, belongs to another connection or workspace, is outside this connection's projects, or is a workspace-level card (a card with no project). These cases give the same answer. |
| 409 `decision_not_open` | The card is answered, rejected, in use, used, expired or already cancelled, or it is a recorded decision. Nothing changes and the action keeps no mutation slot. |
| 400 `invalid_reason` | `reason` is missing, empty, not text or longer than 2,000 characters. |

**`next_action` values:** `done`.

### `portfolio_digest`

**Params:** none.

Every project this connection manages, with only the items that need action:
the server-held charter (version, digest, and text), and per allowlisted
project its status, scheduler state, pause reason, counts (`awaiting_answers`,
`failed_requests`, `open_escalations`, `queued_items`, `machines_in_flight`,
`open_cards`, `answered_cards`), and a bounded, ordered attention list. Call
this once per management run and stop once `attention_total` is 0.

**Policy:** `allow_read`.

**Result keys:** `generated_at`, `charter` (`version`, `digest`, `md`),
`projects` (each with `project_id`, `repo`, `status`, `scheduler_enabled`,
`scheduler_paused_until`, `pause_reason`, `counts`, `attention`),
`attention_total`, `policy_upgrade_available`, `policy_upgrade`,
`next_action`, `next_step`. The two `policy_upgrade` fields
are described in
[Tool policy versions and upgrades](#tool-policy-versions-and-upgrades).

**`next_action` values:** `done`, `none`.

### `list_requests`

**Params:** `project_id: str`, `status: str | None = None`, `limit: int = 50`
(clamped to at most 200), `cursor: str | None = None`, `text: str | None = None`
(at most 200 characters), `created_after: str | None = None`.

Every Request thread on one allowlisted project, newest first. The order is
creation time, newest first, then thread id, so threads created at the same
time keep a fixed order.

- `text` finds threads whose Request text contains the value. The match
  ignores letter case. The value is literal: `%` and `_` are ordinary
  characters, not wildcards.
- `created_after` is an ISO-8601 timestamp. The result keeps only threads
  created strictly after it. A value without an offset is read as UTC. A value
  with an offset is converted to UTC. An invalid value is refused with 400
  `invalid_created_after`.
- When `has_more` is `true`, call again with `cursor` set to `next_cursor`.
  Use the same `project_id`, `status`, `text` and `created_after`. `limit` can
  change. A cursor used with another project or with other filters is refused
  with 400 `cursor_mismatch`. A changed or truncated cursor is refused with
  400 `invalid_cursor`. Omit `cursor` to start again from the newest thread.

**Policy:** `allow_read`.

**Result keys:** `requests` (each with `thread_id`, `status`, `created_at`,
`first_line`, `source`, `client_label`, `questions_open`,
`generated_roadmap_item_ids`, `intake_failure_reason`), `has_more`,
`next_cursor` (`null` when `has_more` is `false`), `next_action`.

**`next_action` values:** `done`.

### `get_request`

**Params:** `project_id: str`, `thread_id: str`.

One Request thread on an allowlisted project, with the full Request text. Use
it when you must copy a Request into another tracker: `list_requests` returns
only a short `first_line`. Keelen checks the project first, with the same
tenant, project allowlist, repository consent and native-Owner checks as
`list_requests`. A thread that does not exist and a thread of another project
give the same 404.

**Policy:** `allow_read`. Added in policy version 9 (unreleased until a
deployment serves it). A connection approved under an older version gets
`policy_upgrade_required` until the owner approves version 9.

**Result keys:** `request` (`thread_id`, `project_id`, `status`, `created_at`,
`source`, `client_label`, `submission_md`, `submission_truncated`,
`generated_roadmap_item_ids`), `next_action`.

`submission_md` is the Request text as it was submitted. Credential shapes in
the text become redaction markers. The text is at most 16,000 characters, the
`submit_request` limit; `submission_truncated` is `true` only if a stored text
was longer and was cut. No other thread field is returned.

**`next_action` values:** `done`.

### `get_roadmap_item`

**Params:** `project_id: str`, `item_id: str`.

One roadmap item on an allowlisted project, plus its tasks and each task's
delivery state. 404s if the item belongs to a different project than
`project_id` names.

**Policy:** `allow_read`.

**Result keys:** `item` (`id`, `title`, `summary_md`, `status`,
`priority_int`, `estimated_complexity`, `review_state`, `created_at`,
`expanded_at`), `tasks` (each with `id`, `title`, `status`, `github_pr_url`,
`pr_number`, `delivery_state`, `delivery_label`, `landed`, `merged_at`,
`pr_closed_unmerged_at`, `completed_at`, `reopen_budget`), `next_action`.

`summary_md` is the item summary after two scrubs: credential shapes become
redaction markers, and internal failure names and internal lane names become
neutral words. It is `null` when nothing remains. `reopen_budget` is
`{used, cap}`, the same object as in
[task failure facts](#task-failure-facts).

**`next_action` values:** `done`.

### `get_task`

**Params:** `task_id: str`.

One task on an allowlisted project: its body and its acceptance criteria. Keelen
finds the project from the task and applies the same tenant, project allowlist,
repository consent and native-Owner checks as `get_roadmap_item`. A task that
this connection may not read gives the same 404 as a task that does not exist.

**Policy:** `allow_read`.

**Result keys:** `task` (`id`, `title`, `status`, `kind`, `body_md`,
`acceptance_criteria`, `github_pr_url`, `pr_number`, `roadmap_item_id`),
`next_action`.

`acceptance_criteria` is a list in criterion order. Each entry has `idx`,
`text` and `verdict` (the stored QA verdict, for example `pending`, `pass` or
`fail`). At most 200 entries are returned. `body_md` has the two scrubs of
[`get_roadmap_item`](#get_roadmap_item) `summary_md`, and is an empty string
when nothing remains. Credential shapes in a criterion `text` become redaction
markers. `github_pr_url`, `pr_number` and `roadmap_item_id` are `null` when the
task has none. No other task field is returned.

**`next_action` values:** `done`.

### `list_pull_requests`

**Params:** `project_id: str`, `limit: int = 20` (clamped to at most 100),
`include_ci: bool = True`.

Every task with a PR on one allowlisted project, with delivery state and a
bounded, best-effort live CI check summary per PR (a merged PR's CI is settled
history and is never looked up live). Actionable open PRs come first: not
merged, not closed without merging, and the task is not cancelled. In that
group a reopened task (its PR is open and `completed_at` is `null`) comes
first, then the newest push. History comes next (merged, closed without
merging, or cancelled), newest push first. Equal values are ordered by task
id. The live CI lookups therefore go to actionable PRs first. CI reads use
a separate, tenant-owned single-repository installation token with only
`metadata:read`, `checks:read`, and `statuses:read`. If either check runs or
commit statuses cannot be read completely, CI is unavailable (`ci: null`),
never an incomplete green summary. No broader credential fallback is used.

**Policy:** `allow_read`.

**Result keys:** `pull_requests` (each with the `get_roadmap_item` task
fields plus `task_id`, `pr_url`, `head_sha`, `pushed_at`,
`closed_unmerged_at`, `verify_status`, `ci`, `ci_error`), `merge_policy`,
`next_action`.

**`next_action` values:** `done`.

### `list_machines`

**Params:** `project_id: str | None = None` (omit for every allowlisted
project at once).

In-flight machines across every allowlisted project, or one of them.

**Policy:** `allow_read`.

**Result keys:** `machines` (each with `id`, `project_id`, `role`, `state`,
`started_at`, `last_heartbeat_at`), `next_action`.

**`next_action` values:** `done`.

### `get_loop_activity`

**Params:** `project_id: str`, `after: str | None = None` (an OPAQUE cursor —
pass back a previous call's `next_after` verbatim; only entries after it are
returned), `limit: int = 100` (clamped to at most 500).

The Loop Activity feed for one allowlisted project, oldest-of-the-page
first, rendered the same way the dashboard's Insights tab renders it, and
filtered to a customer-safe action whitelist.

**Policy:** `allow_read`.

**Result keys:** `lines` (each with `at`, `action`, `line`), `next_after`,
`next_action`.

**`next_action` values:** `done`.

### `get_project_usage`

**Params:** `project_id: str`, `days: int = 30` (clamped to 1-90).

A rollup of iterations run on one allowlisted project over a bounded
trailing window.

**Policy:** `allow_read`.

**Result keys:** `window_days`, `iterations_by_role`, `tokens_in`,
`tokens_out`, `cost_usd_estimate`, `machine_minutes`, `next_action`.

**`next_action` values:** `done`.

### `get_definition_of_done`

**Params:** `project_id: str`.

The only completion answer this surface gives for one allowlisted project.
`met` is `true` only on a fresh, enabled-Owner attestation — fresh meaning
it postdates the latest tracked activity — with every tracked count STILL
zero right now, at read time (not merely when the attestation was made). A
project managed through this Bot-facing mount can never carry that
attestation: a project with an enabled Owner agent is refused before this
tool ever runs (one manager per project), so `basis` is always `rows` and
`met` is always `false` here. Read `all_tracked_work_landed` and `unmet`
instead, and never tell the workspace owner a product shipped on a `rows`
basis. A closed-unmerged PR, or a task whose delivery cannot be confirmed on
its merge policy, is never counted as landed. A successful call to any
other tool on this surface is never evidence a product shipped.

**Policy:** `allow_read`.

**Result keys:** `met`, `basis` (`rows` or `owner_lane`),
`all_tracked_work_landed`, `unmet`, `counts` (`open_threads`,
`queued_or_parked_items`, `unlanded_tasks`, `open_escalations`,
`failed_threads`, `closed_unmerged_tasks`, `unknown_delivery_tasks`),
`next_action`, `next_step`.

**`next_action` values:** `wait` (not complete — never `none`, which means
something different on `portfolio_digest`). `done` is a real value this
tool's code can emit on an `owner_lane` `met=true` verdict, but it is
UNREACHABLE through this Bot-facing mount today: that basis needs an
enabled Owner agent, and this mount refuses any project that has one before
this tool ever runs.

### `set_sprint_goal`

**Params:** `project_id: str`, `goal_md: str`, plus `intent_key` (required)
and `decision_id` (required — this is a non-bootstrap write).

Replaces the goal of the project's open sprint. If no sprint is open, nothing
is written and `next_step` says to call `set_product_goal` instead.

**Policy:** `allow_recorded`.

**Result keys:** `sprint_id`, `sprint_goal_md`, `next_action`, `next_step`
(present only when no sprint was open).

**`next_action` values:** `done`, `none`.

### `retry_request_plan`

**Params:** `escalation_id: str`, `expected_run_id: str`,
`expected_fence: int`, `reason: str`, plus a `decision_id` from
`record_decision` and a stable `intent_key`.

**Policy:** `allow_recorded`. Added in policy version 7 (unreleased until a
deployment serves it): a connection approved under version 4, 5 or 6 gets
`policy_upgrade_required` for this tool, and for a `record_decision` bound to
it, until the owner approves the update. Every call that the older version
allowed keeps working. This tool is available only on the Portfolio surface to
an interactive manager connection. An unattended routine cannot call it.

Retries one Request whose planning run halted with `plan_step_failed`. The
effect is the owner's Retry action on the plan card: the failed step runs again
in the same human round and AI cycle at the next attempt, the halt is cleared,
the run fence increases by one, and every open plan card on the Request is
resolved. The receipt keeps `old_round` and `new_round`, which are now equal,
and `old_fence` and `new_fence`, which differ by one. It never approves,
changes, splits or cancels a plan. The plan still needs its normal approval.
The action is always `retry`; the tool has no action argument.

**Limits.** Keelen checks each one under the Request's row locks, in the same
order as the owner's action:

- The card is an open plan card on a Request with reason `plan_step_failed`.
  A `plan_review_exhausted`, `plan_scope_split` or `plan_review_dead_end`
  card is refused.
- The Request's live run is active and halted with `plan_step_failed`, and its
  id and fence equal `expected_run_id` and `expected_fence`.
- No other open plan card holds the Request with a different reason, because
  the action resolves every plan card.
- At most one delegated retry per Request for its whole lifetime: across runs,
  cards, connections and intent keys. The owner's own Retry does not use or
  reset this budget.
- The plan loop is on for the project and no planning step is running.
- The ordinary mutation reservation applies (8 per connection per 15 minutes
  by default).
- A reason must contain 1 to 2,000 characters. Keelen stores the scrubbed
  reason on the intent and only a digest in the audit row.

**Call sequence.** Call `list_escalations(project_id)` first. For a
version-7 connection, each open plan card on a Request carries `plan_retry`
(`request_thread_id`, `run_id`, `fence`, `run_state`, `halt_reason`,
`failed_step_code`, `delegated_retries_remaining`). Retry once for an engine
or infrastructure failure. If the same failure stops two or more Requests,
tell the owner instead of retrying. Then call `record_decision` with
`tool="retry_request_plan"` and the exact arguments, and call this tool with
that `decision_id` and a stable `intent_key`. `failed_step_code` is a short
code or `unavailable`; engine output is never returned. An older connection
does not receive `plan_retry`.

**Result keys:** `retried`, `project_id`, `request_thread_id`,
`escalation_id`, `run_id`, `old_fence`, `new_fence`, `old_round`,
`new_round`, `run_state`, `thread_status`, `delegated_retries_used`,
`delegated_retry_limit`, `principal_id`, `decision_id`, `intent_id`,
`audit_id`, `next_action`, `next_step`.

**Refusals.** A refusal changes nothing: the Request, run, card and budget stay
as they were, the decision is unspent and the failed reservation is released.
The result has `ok: false`, `next_action: "wait"` and one `reason`:

- `plan_retry_not_eligible`: the card or run is not a `plan_step_failed` halt.
- `plan_retry_stale`: the card is resolved, or the run or fence changed. Read
  the current card again.
- `plan_retry_conflicting_hold`: another open plan card holds the Request with a
  different reason.
- `plan_retry_limit_reached`: the Request already used its delegated retry.
- `plan_loop_disabled` and `plan_step_in_flight`: the shared action refused.

Stop on a refusal or an unknown outcome and tell the owner. Never call again
with a new `intent_key` to work around a limit. The same `intent_key` and
arguments return the same receipt, also after a lost response. A card that you
cannot see answers `project not found`.

**Linked card.** `list_decisions` shows the decision's `linked_escalation`
(the plan card) with `status` `open` or `resolved`; `linked_task` is `null`
because a Request plan card has no task.

**`next_action` values:** `wait`.
