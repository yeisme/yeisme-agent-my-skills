---
name: eikona-mcp-actions
description: "Use when an agent operates the Eikona MCP beyond ordinary image generation: routing an intent to the right eikona_execute action, checking consumer/operator lane entitlement, batching, review and feedback, visual library, assets, workflows, delivery, comparison, dataset, or evidence writeback actions, or recovering from typed Eikona action errors. For plain image generate/edit delivery use eikona-mcp-image first."
---

# Eikona MCP action routing

The Eikona MCP tool surface is intentionally compact: `eikona_search` (read-only
card retrieval) and `eikona_execute` (one allowlisted `action` + `args` per
call). This skill routes an intent to the right action in the fewest calls.
Ordinary image generation and editing
stay in `eikona-mcp-image`; everything else starts here.

## Current map and drift

Use the bundled action map for its matching release. The development map also
contains unreleased actions; inspect advertised capabilities when that version
is not installed. Do not
fetch a full catalog or generate a card at session start. Refresh the map only
after an actual installed-version mismatch or a typed action denial that needs
diagnosis:

1. Local released `eikona` CLI present → run `eikona mcp capabilities --json
   --full` on demand.
2. Service endpoint known → read `GET <service-origin>/api/v1/mcp/actions`
   only to resolve that demonstrated drift.
3. Otherwise, stop on the typed denial; do not enumerate guesses.

Do not depend on a bundled helper script: released Skill bundles intentionally
contain only the installed Skill content.

Never guess or pluralize an action name. `DeniedActionError` is returned
identically for unknown and non-entitled actions (existence-oracle
protection); on denial, stop and reassess the lane, do not probe action names.

## Navigation map (by intent domain)

Lane markers: `op` = operator lane (owner/operator principal only; remote
consumer tokens never see them). Unmarked = consumer lane.

| Intent domain | Actions |
| --- | --- |
| Generation loop | `generate`, `edit`, `run.batch`, `wait`, `status`, `inspect`, `cancel`, `retry`, `repair`, `resume`, `reroll`, `trace.tail`, `report` |
| Precision editing (when advertised) | `edit.prepare`, `edit.plan.show`, then `edit` with `edit_plan_ref` |
| Review & feedback | `review.packet`, `review.contact_sheet`, `feedback.accept`, `feedback.reject`, `feedback.needs-edit`, `feedback.reference-only`, `analyze` |
| Assets & delivery of accepted work | `assets.handoff`, `assets.stage`, `assets.apply`, `artifact.access` (op), `replace.preview`, `replace.apply`, `rollback`, `export` |
| Visual library & style | `library.search`, `library.list`, `library.show`, `library.save`, `library.tag`, `library.update`, `library.import-url`, `library.import-runs`, `style.build-from-image`, `deck.list`, `deck.show`, `recipes.list`, `recipes.show`, `prompts.list` |
| Workflows | `workflow.plan`, `workflow.validate`, `workflow.run`, `workflow.pack.inspect`, `workflow.submit_scaena_request`, `preview.status` |
| Delivery pipeline | `delivery.create`, `delivery.status`, `delivery.capture`, `delivery.review`, `delivery.resume`, `delivery.cancel`, `delivery.outcome` |
| Comparison loop | `comparison.preflight`, `comparison.start`, `comparison.status`, `comparison.inspect`, `comparison.retry_failed` |
| Model catalog & diagnostics | `models.search`, `models.readiness`, `health` |
| Operator diagnostics & indexing | `config.inspect` (op), `providers.doctor` (op), `projects.list` (op), `index.status` (op), `worker.status` (op), `capsa.status` (op), `sync.status` (op) |
| Evidence writeback & datasets | `lifecycle.inspect` (op), `outcomes.record` (op), `reuse.record` (op), `repairs.record` (op), `dataset.build` (op), `dataset.export` (op), `bindings.confirm` |

Full per-action kind (readonly/generation/mutation) and safety columns live in
[references/action-map.md](references/action-map.md).

## Shortest sequences for common jobs

- **Accept and land an artifact**: `feedback.accept` → `assets.handoff` (for a
  downstream agent) or `assets.stage`/`assets.apply` (to land it). Read-only
  inspection first only when the typed response directs it.
- **Safe replacement**: `replace.preview` → human confirms → `replace.apply`;
  undo via `rollback`.
- **Queued workflows**: `workflow.validate` (cheap, no provider calls) →
  `workflow.run` → `preview.status`/`status` → `review.packet`.
- **Delivery**: `delivery.create` → `delivery.status` → `delivery.capture` →
  `delivery.review` → `delivery.outcome`; resume/cancel only on typed
  non-terminal states.
- **Comparison**: `comparison.preflight` → `comparison.start` →
  `comparison.status` → `comparison.inspect`; failed members via
  `comparison.retry_failed`.
- **Find reusable visuals**: `library.search` (not `eikona_search`) —
  `eikona_search` is the cross-type card index for docs/skills/samples, not
  the library itself.

## Error recovery rules

- Keep the idempotency key as submission evidence. If the transport outcome is
  lost before any `run_id` arrives, report unknown outcome and stop; never
  resubmit or claim the key reconciled the run.
- Remote LAN `edit` has a hard upload-before-edit gate. Never send the MCP
  host local path as `reference_image`, `reference_images`, `references`, or
  `mask_image`. If a source is `/Users/...`, `/var/folders/...`, a Linux home
  or temp path, Windows drive/UNC path, clipboard temp file, or `file://`, stop
  before calling `edit`; use `input.prepare` with `purpose: reference` when
  advertised (otherwise `asset.upload.begin`), transfer the bytes, complete it,
  and pass only the returned `eikona://asset/<id>`. Use
  `eikona://artifact/<handle>` for an artifact already on Eikona. `wait` is a
  bounded status snapshot; a worker-failed run must be treated as `failed`, not
  as an infinite queue. `AUTH_ACTION_DENIED` on operator diagnostics from a
  generation-loop key is expected.
- Consume the MCP `ResourceLink` immediately. On 404/expiry, call
  `artifact.access` once only when it is advertised for the active credentials
  and the caller is an authorized operator; send `confirm: true` and the
  completed run's canonical `artifact_uri`, then retry the new link once. If
  it is absent or denied, report that an operator grant or a compatible MCP
  host is required; do not retry or probe actions.
- Only run `models.search`, `providers.doctor` (op), or resource reads after a
  typed Eikona error says that exact information is needed.
- Mutations report `safety: mutates_local_state_or_requires_dry_run`; when a
  preview variant exists (`replace.preview`, `workflow.validate`,
  `comparison.preflight`), run it before the applying call.

## On-demand drift check

Run `eikona mcp capabilities --json --full` or read the scoped REST action
endpoint only after an actual version mismatch or typed denial. Neither is a
per-session preflight. Re-check after an Eikona upgrade only when the bundled
map no longer matches the installed action set.

## Single-file multitransport intake

For a client file, discover `eikona://input/capabilities` and the installed execute schemas. Use `input.prepare` with purpose `reference` and one stable idempotency key. Prefer executable `object_storage` through the transient HTTP `POST /input-requests/{id}/transfer` plan, then `http_put`; a user may select/preview a file on the one-time page. Only when explicitly advertised, a client program may encode a file up to the owner's inline limit (default 4 MiB) for `input.upload_base64` with file name, MIME, size, SHA-256 and `data_base64`. The dedicated MCP envelope permits 6 MiB; ordinary/legacy actions retain their original limits. Never ask the model to produce or echo base64.

Call `input.complete` after transfer; repeated completion returns the original receipt. Query `input.status` before retry/switch, wait for active writers, and reuse the request. A failed auth, MIME, digest, permission or capacity check cannot be bypassed by switching transport. Keep temporary plans/grants/signatures and file bytes out of logs and notes. An object-store PUT receives only its required signed headers, never the MCP bearer or owner grant. Upload readiness does not approve generation, transcription, rights or canonical acceptance. Owner configuration is documented in the product's `docs/mcp-input-intake.md`; missing object storage does not disable separately configured HTTP/base64.

## GPT Image 2.5 channel-specific guidance

For Sunburst/Flare generation, use `eikona-mcp-image`. Default live model is `openai/gpt-image-2.5-sunburst` with `quality=high` and pixel sizes on the configured GPT Image channel (`<configured-channel>`). Never size `2k` or bare `gpt-image-2.5`. Do not invent unconfigured channel names. Preserve the user's explicit model/channel and inspect original run/attempt evidence before any repeat.

## Seedream 5.5 channel-specific guidance

Use `eikona-mcp-image` only after the user explicitly selects Seedream 5.5. Ark uses logical ref `ark:doubao-seedream-5-5` and requires a local `--seedream-5-5-model-id` mapping; OpenRouter requires a catalog-observed `bytedance-seed/seedream-5.5*` or `5-5*` ID. Keep the channels independent, reject Kie routing, and reject OpenRouter layer decomposition before submission. `transparent` requires PNG. Cost stays unknown unless official pricing or `eikona pricing set` supplies it. Never place `ep-...`, credentials, presigned URLs, or raw prompts in tool arguments or evidence.

## Midjourney prompt assistance

Use `tools/list` and the action input schema before calling `prompt.preview` or `prompt.tune`. Read `review.packet`, submit structured feedback, then pass `changed_controls` into a new reroll. Never treat prompt text as provider, credential, cost, sandbox, or permission authority.

## DriveBridge and measured effort (development capability)

Read `eikona://docs/drivebridge` and the installed action schemas before using
`input.drivebridge.import/status/resume/cancel`. Connections are configured on
the owner host for an exact actor and project. A stable source reference is
not an access credential; completed imports remain unreviewed Eikona assets.
Only a configured local adapter can read computer files; a remote MCP cannot.

`assets.saveback.select/status/resume/cancel` manage an independent selected
delivery copy. Selection requires explicit rights, and candidates stay marked
as candidates. On partial failure, inspect the original saveback and resume
missing items; never regenerate. Complete means every item and provenance
manifest has a verified file version. Source, destination and input purposes
remain independently scoped.

`feedback.effort` records measured preparation, review, repair, transfer or
recovery minutes. `report.effort` joins independent consumer usage; acceptance
and saveback are not adoption. Keep latency proxies separate from measured
work. These actions require matching installed capabilities; this source map
does not prove release, deployment or live-provider readiness.

## DriveBridge interaction and recovery

For local-source versus Server-source routing, three different connection IDs,
remote CLI usage and failure-state decisions, read
[references/drivebridge-journey.md](references/drivebridge-journey.md).
Use the installed owner response's recovery.next_action and recovery.instruction;
these are advisory, never a grant to retry generation or expand permissions.
