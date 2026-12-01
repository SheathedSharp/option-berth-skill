# Attention handoff (optional)

Use this guide when entering an oberth-related runtime task, when a deterministic
anomaly needs assessment, or when explaining local quality data. It does not
turn an unrelated coding task into a background monitoring job.

At task entry read `oberth attn status --json` once. The default document is the
decision plus a quality summary and still carries `quality.activity`; add
`--quality` only when the full ledger is needed (`--since` and
`--quality-project` imply it). `enabled` means permission to assess this task's
bounded runtime events, not that a runner is already observing. Do not ask the person to repeat a special “continuous attention”
phrase when this permission is already enabled. If off, missing configuration,
or unavailable, continue the ordinary fact-only service loop and explain the
fixed reason once; do not enable, reconfigure, or probe credentials.

Capture `scope.root` from the current runtime status as the canonical project.
Use a one-sentence task summary with no source code, raw logs, paths, secrets,
or copied conversation. Start with read-only evaluation options:
`inspect_logs`, `inspect_port`, `inspect_dependency`, `inspect_manifest`,
`continue_without_action`, and `ask_user_for_context`. Add mutating candidate
options only when relevant to this task; they remain suggestions and still
require the person's explicit choice before execution.

Do not assess a normally stopped service, an unrelated listener, an unreferenced
`machine:` dependency, or an unrelated task. When a routine failure has a clear
deterministic next step, perform the already-authorized inspection and refresh
facts instead of buying an assessment merely to increase call counts.

The complete adapter contract is in
[`docs/agent/attn-adapter.md`](https://github.com/SheathedSharp/option-berth/blob/main/docs/agent/attn-adapter.md).

## Deterministic notes (`oberth attn notes`)

Attention Notes are deterministic facts derived from Runtime World reductions.
They are always available with zero provider configuration, no key, no network,
and no consent:

```sh
oberth attn notes [--all] [--project <path>] [--json]
```

`notes` reads what the Runtime Service persisted to
`BERTH_HOME/attention/notes/<worktree_id>.json` (lifecycle: `open`, `triaged`,
`delivered`, `resolved`, `suppressed`), or derives notes live from
`oberth runtime inspect` when no host has persisted any yet
(`oberth.attn.notes/v1`). `--all` includes resolved history and `--project`
selects another worktree. `oberth attn status` surfaces a `notes` summary
whenever notes exist (human view adds `loop` `Notes ──▶ Triage ──▶ Hooks`
directly under `Attention:` and reports `last_status: "observing"` for an
active hook delivery lease), and human `oberth status` shows a `notes` line
under its header ending in `oberth attn notes --json` while any note is open.

## Provider presets and triage modes (`oberth attn config`)

`oberth attn config` is the only verb that writes credentials (and does not grant
consent). Presets fill common conventions without restricting custom endpoints:

- `openrouter` (`decisions`), `typesafe` (`decisions`), `openai` (`openai_chat`),
  `anthropic` (`anthropic`), and `ollama` (`openai_chat` loopback
  `http://127.0.0.1:11434/v1/chat/completions`, reporting
  `key_source: "loopback"` with no key required).

`--mode strict|assist|reconcile` (or `BERTH_ATTN_MODE`, defaulting to `assist`)
controls how far triage may go: `strict` adds no recommendation; `assist` adds a
bounded summary and one recommended option; `reconcile` adds
`auto_reconcile_eligible` only when all local-restart safety gates pass (still
not an automatic action). Native runtime triage appends its assessment records
(status and fixed reason when unavailable) to `$BERTH_HOME/quality/events.ndjson`.

## Verify before acting

Read the exact path from the current status. Do not scan `BERTH_HOME`. Refresh
status before acting and verify that the artifact's worktree, state revision,
and freshness marker still match. A missing, malformed, stale, or mismatched
artifact is not actionable.

`event` and `evidence` are code-produced facts. `assessment` is an optional
model recommendation. It is never a fact, diagnosis, command, permission, or new
option. Map recommendations only to the fixed option IDs present in the
artifact's `options` and preserve the existing human approval boundary for
`up`, `restart`, `down`, and manifest adoption.

If an option is needed, present one short choice with the event, evidence, and
bounded next steps. After the person chooses, run only the documented command,
report its result, and read status again. A low-confidence, stale, conflicting,
or context-only handoff goes back to the person.

## Native Claude task entry

The native lifecycle adapter has non-interactive (`-p`) end-to-end evidence
with Claude Code 2.1.322 on macOS and local fake providers. Interactive TTY and
the private `cld` wrapper are not verified: the clean-HOME PTY probe stopped at
Claude’s first-run Anthropic connectivity check under refusing nonlocal proxies,
before any task or hook feedback. Do not infer interactive coverage from `-p`
or bypass project trust/onboarding to claim it.
Project enablement is required; an installed skill or `attn on` is not proof
that a native `cld`/`claude` task attached. Do not install hooks or modify the
person's settings on your own. The CLI prints a configuration for review, not
an installation. The [CLI contract](https://github.com/SheathedSharp/option-berth/blob/main/docs/cli/handoff.md#native-claude-project-hooks)
owns flags, configuration examples, support boundaries and output details.

When enabled, `agent claude-hook` handles `UserPromptSubmit`, `PostToolUse`,
`Stop`, `StopFailure`, and `SessionEnd` JSON envelopes. `UserPromptSubmit` binds
exact worktree, opaque session and task generation. A fixed conservative
summary—not the prompt/transcript—goes to assessment. Explicit `--service`
selectors or exact already-recorded `--run` IDs and read-only options supply the
scope; do not guess ownership by name. When `--service` and `--run` are omitted
and the worktree holds a valid `oberth.yaml`, the hook automatically scopes itself
to the manifest's declared services (an explicit selector always wins; a
worktree with no manifest still returns `scope_required`). Missing
scope/permission/configuration or a pure-edit session reports a reason; when
known, runtime-context unavailability is qualified as
`runtime_context_unavailable:runtime_service_required`,
`runtime_context_unavailable:project_not_registered_in_runtime`, or
`runtime_context_unavailable:timeout` (unknown Prepare failures stay
unqualified). No service or manifest is created. Reuse the selected Runtime facts
even when Attention is off, and retain unknown observation rather than treating
it as down.

`PostToolUse` is the mid-turn delivery path: it takes no delivery lease, skips
the key derivation and consent work of a task boundary, reads this worktree's
notes file under lock, and emits `hookSpecificOutput: {hookEventName:
"PostToolUse", additionalContext: "..."}` capped at 500 runes. Each
`(note, world_revision)` pair is delivered once; it stays silent under
`OBERTH_CLAUDE_TASK_MODE=edit` or when the worktree has no notes file.
`--print-config` includes `PostToolUse` without `onFailure` so a slow disk never
blocks a tool call (keep `UserPromptSubmit`'s `onFailure: "block"`).
`oberth doctor --only claude_hooks` runs a read-only check of the project's
committable `.claude/settings.json` (never reading `settings.local.json` or
user-global Claude config, and never writing hooks) and warns if a hard-coded
`timeout` is below 20 seconds or `--lease` is shorter than the hook budget.

The hook owns one existing runner, including scoped changes/reconnect/cache.
Do not create another follow session. At Stop it cancels/joins observation and
revalidates consent, configuration, scope, revision and freshness before
returning related read-only or human-required findings through official JSON.
Claude can report/inspect at most once; stop_hook_active and consumption prevent
loops. Evidence does not grant tool permissions, approve side effects or prove
that the agent fixed a fault. Never start/stop services because the model suggested it.

StopFailure/SessionEnd and replacement tasks close without replay. A fixed
lease of at most 10 minutes also reclaims lost sessions; an interrupt without a
lifecycle callback waits for the next prompt or that deadline. Killed/expired
observers never resume pending feedback. Only owned observation is reclaimed;
shared services stay running. The public multi-provider stream bridge is removed;
other native agents have no equivalent automatic attachment in this adapter.

## Task-scoped runner and ownership

When no lifecycle adapter already owns it, for a relevant task that continues
while services run, attach one task-owned
`assess --follow` session after the local consent check. For a short task or a
single decision, use one-shot `assess` with the same explicit scope and options;
there is no need to leave a poller behind. The runner itself does not call the
provider when no eligible anomaly is present.

Compatibility: automatic long-lived attachment requires the engine's
`quality.activity` field in the local attn status (the default summary keeps it). If it is absent, use bounded
one-shot assessment with a fresh consent check before each attempt; do not
assume an older runner stops when settings change. Report that limitation once.
No new command is required on the older engine.

Record the task's own background tool handle, canonical worktree, task context,
allow-list, and state directory. Reuse it only for this same task and scope; do
not start another after each status read. A historical `subscribed` row or a
fresh observation from another task is not ownership or permission to reuse it.
Do not share a context file across tasks or worktrees. Never copy credentials
into an isolated state directory to make it look enabled.

When the task finishes, is cancelled, changes scope, or the user disables
attention, cancel/join the owned tool session and remove only this task's
context file. The current runner also rechecks consent while idle and before each fact read, and exits
when it is revoked. Do not use broad process-name kills, port kills, or touch
another task's runner. If the agent cannot own and reliably close a background
handle, use one-shot assessment at meaningful boundaries instead.

The session owns its observation feed and is stopped when the task ends. For this manual runner, you supply the task context; the native project
hooks instead use their explicitly reviewed scope and conservative label. It is your own statement of what this
task is and which of the fixed options it may present. For a short task, pass it
inline:

```sh
oberth attn assess --follow --project "$PWD" \
  --task "keep the API healthy while the integration test runs" \
  --authorize inspect_logs,inspect_port,inspect_dependency,inspect_manifest,continue_without_action,ask_user_for_context
```

For the complete fixed vocabulary, write a file and pass it. Choose a path
unique to this task. Two parallel agents that share one path overwrite each
other.

```sh
cat > "${TMPDIR:-/tmp}/oberth-task-$$.json" <<'JSON'
{
  "task": "keep the API and worker healthy while running the integration test",
  "authorized_options": [
    "inspect_logs", "inspect_port", "inspect_dependency", "inspect_manifest",
    "continue_without_action", "ask_user_for_context"
  ]
}
JSON
oberth attn assess --follow --project "$PWD" --task-context "${TMPDIR:-/tmp}/oberth-task-$$.json"
```

`--task` and `--authorize` override the same fields from the file. With neither
a task nor an allow-list, the runner stops with `--task or --task-context is
required` or `--authorize (or authorized_options) is required`. It does not
guess an allow-list.

`authorized_options` is an allow-list for the current task, not user approval.
Side effects still require an explicit user choice. `oberth attn assess --follow`
is the long-lived form of the one-shot `oberth attn assess`. The runner reads
`$BERTH_HOME/attn.json` (default `~/.option-berth/attn.json`). A copy there with
`enabled: false` keeps the session fact-only and prevents a remote call. Under an
isolated `BERTH_HOME`, the default home file is not the one being read.

For a task that remains active while services run, use the agent-side
subscription instead of rebuilding the request repeatedly:

```sh
oberth attn assess --follow --project "$PWD" --interval 2s \
  --task-context "${TMPDIR:-/tmp}/oberth-task-$$.json"
```

The current runner reuses scoped runtime changes from an existing local Runtime
Service, filters to this exact task worktree, and deduplicates its sequence.
Do not start a second `oberth events` watcher for the same follow session.
An existing broader integration stream may remain only when the task genuinely
needs its other authorized worktrees; it does not grant assessment scope.

Changes wake a bounded status/artifact read, not a model call. Resource samples
alone do not wake the task. Reconnect/drop/restart refreshes a snapshot; a
connected task also performs low-frequency reconciliation. `--interval` controls
consent checks and offline fallback polling, not model frequency. A missing,
older or disconnected Runtime Service safely uses the existing polling path;
do not restart or start a runtime service merely to enable event delivery. The
engine owns feature detection; do not invent a new CLI flag or infer support
from the skill version. Engines without the earlier `quality.activity` safety
contract still use the bounded one-shot recipe above.

No global watcher, global hook, MCP server, model call in the Runtime Service, or
automatic action path is introduced. Consent revocation and task exit close
only the owned session/feed. The provider runs only for an eligible uncached
assessment; a fresh exact-artifact check after model/cache return still binds
any suggestion to the current run facts. Normal observations are not model
calls. NDJSON emits changes only; local freshness and counters update on
completed fact observations, not on idle configuration checks.

## Quality feedback

The runner may write its redacted ledger to
`$BERTH_HOME/quality/events.ndjson`. Keep it local. Do not copy it into the
repository or send it to a provider. When recording feedback, include only the
event identity, revision, fixed enums, and outcome. Never include task text,
logs, commands, absolute paths, credentials, or free-form model output.

Use `oberth attn status --json --since 0` to inspect local results (the filter
implies `--quality`). A `null`
metric means there are too few labeled cases. Read `labeled_cases`,
`unlabeled_cases`, and `label_coverage` before interpreting a score. The
`sessions` object explains whether a quiet ledger came from an armed session
with no events, or from no session at all.

The runner's fixed vocabulary, preflight rules, settings, and exact feedback
schema are maintained in `docs/agent/attn-adapter.md`. Read that document before
you change or evaluate those interfaces.

## Reading quiet status correctly

`on` means assessment is permitted. Read `quality.activity` separately:
`no_session` means no observation is recorded in this home/window/filter;
`observing` means a completed poll has a short, unexpired observation lease;
`failed` means the last observation failed; `recent` means history exists but
there is no fresh lease. A lease is bounded evidence, not proof that a PID is
alive. Never infer active monitoring from a historical `subscribed` row.

`quality.model_calls` and `quality.cache_hits` include one-shot and active-task
observations without waiting for session exit. Lifecycle totals are not added
twice. Older session aggregates that cannot be allocated to a partial time
window are flagged with `legacy_counts_unallocated`; the displayed counters
are then lower bounds, not evidence of zero historical requests. Root-path
quality filters select the exact worktree identity; project labels intentionally
aggregate same-named directories. These are local observations, not a provider
billing statement or an API connectivity test.
