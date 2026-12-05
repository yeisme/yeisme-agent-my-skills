---
name: eikona-mcp-image
description: "Use when explicit Eikona or eikona-lan MCP image generation, editing, artifact delivery, or download recovery is requested. Prefer this direct Eikona flow over generic imagegen when Eikona is named or configured."
---

# Eikona MCP image fast path

Use the configured Eikona MCP as the primary path when the user explicitly
mentions Eikona or `eikona-lan`. Do not switch to a generic image-generation
skill unless the user explicitly asks for that fallback or Eikona returns a
typed blocker that requires it.

## Precision editing when advertised

Check installed capabilities before using `edit.prepare`, `edit.plan.show`, or `precision_edit`; development examples do not prove installed support. Provide a clean original first, plus exactly one annotation copy, mask, or typed regions. Keep annotation and mask out of ordinary reference images. If the agent already understands the marks, submit regions directly and skip model analysis.

Preserve the user or agent's explicit model/channel choice. Unspecified paid generate/edit prefers `openai/gpt-image-2.5-sunburst` and `quality: "high"` on the existing GPT Image channel. Flare is for speed; Image 2 is fallback only. Use strict PNG protection for new precision controls unless natural mode is explicitly requested. Clear requests submit one edit for all regions; ambiguous arrows, missing instructions or overlaps require preview and correction, not one generation per region or automatic visual retries.

Use `edit.prepare` with `analyze=true` only when analysis is intended and cost policy permits it; `dry_run=true` makes no model call. Reuse `edit_plan_ref` and inspect `analysis_run_id` after interruption. Correct regions through a child plan. The image run's cost is not the total analysis-plus-image cost. If capability is unavailable, report the installed limitation rather than inventing an action or installing updates automatically.

When advertised by the installed action contract, `inspect` accepts `refresh_cost: true` to recompute local workflow costs. Preserve unknown totals even when an orchestration component is priced. To recover a completed edit, pass its original `run_id` and `edit_plan_ref` to `edit`; verify the returned run and artifact references. Recovery errors require inspection, not automatic resubmission or claim-file removal. Project selection determines the output owner; source images require separate current authorization, including after a plan was prepared.

## GPT Image 2.5 identity

Unspecified paid generate/edit uses `openai/gpt-image-2.5-sunburst`, `quality: "high"`, pixel `size`/`aspect`, and `use_channels` of the configured GPT Image gateway (`["<configured-channel>"]` from discovery). Flare only for speed. Image 2 only as fallback. Reject bare `gpt-image-2.5`. Never size `2k`. Do not create a new channel. Full card: [gpt-image-2.5.md](references/gpt-image-2.5.md).

Without CLI, discover `eikona://docs/image25-mcp` with doc query `image25-mcp`.

## Seedream 5.5 explicit selection

Use Seedream 5.5 only when the user names it. Keep the GPT Image default above unchanged. Verify the installed action schema before the first `generate` or `edit`.

- Ark logical ref: `ark:doubao-seedream-5-5`. A missing `eikona providers ark configure --seedream-5-5-model-id` mapping returns `MODEL_NOT_CONFIGURED`; never guess a dated ID or send an `ep-...` value through MCP arguments.
- OpenRouter: admit only a catalog-observed `bytedance-seed/seedream-5.5*` or `5-5*` ID. Ark and OpenRouter are independent channels. Do not use Kie or route one channel through the other.
- Controls: `background` is `auto|transparent|opaque`; `transparent` requires PNG. `output_format` is separate from `response_format`. `output_mode: "layers"` requires exactly one reference on Ark. OpenRouter layer decomposition returns `unsupported_capability` before any network call.
- Size uses the Ark tier (`1k|1.5k|2k`) or an admitted pixel canvas. Cost is unknown until official pricing or `eikona pricing set`; do not invent CNY or USD.
- Reference inputs still use completed `eikona://asset/<id>` or server-reachable artifact URIs, never client filesystem paths.

Full card: [seedream-5-5.md](references/seedream-5-5.md).

## 分辨率与单次测试授权

用户指定的分辨率/档位优先于通用示例、profile 和渠道默认。新建图片及渠道试图未指定分辨率时默认 1K；编辑已有图片保留原画布，不擅自缩放。助手不得在未指定尺寸时擅自升到 2K/4K；用户明确选择模型合同支持的尺寸可以执行，不要求逐尺寸实测；`1152x2048` 是 2K 竖图，不能当成 1K。

跨渠道测试先用简短请求摘要列出渠道、模型、同一提示词/参考图、张数、质量、目标档位、实际 API size/aspect 和费用上限。锁定同一目标档位与比例，不因渠道不同单独升档。像素接口须使用该渠道明确支持的像素映射；原生档位接口使用它的 typed tier 字段，两者不可互抄。没有经过确认的 1K + 指定比例映射时，先查合同；仍不明确就说明该项无法提交，不能改成 2K、换比例或把缩小后的 2K 冒充 1K。映射细节见 [Image 2.5 尺寸说明](references/gpt-image-2.5.md)。

“每渠道一次”限制真实上游生成次数：本地预检拒绝且证据确认未提交时，可在原授权尺寸内修正；已提交或受理未知时只查询原任务。发现错用 2K 后如实报告参数、原图尺寸与已知费用，不自动补跑 1K，也不复用幂等键掩盖第二次生成。重新生成需要用户新的明确授权。

## Sunburst / Flare acceptance boundary

Pass `use_channels: ["<configured-channel>"]` (discovered from `models.list` / `auth list`), `model_ref` Sunburst, `quality: "high"`, `count: 1`, and matching exact `size`/`aspect`. Do not invent unconfigured channel names. Historical foreground/`medium` verification settings are non-default overlays only.

Read the installed `eikona://docs/image25-mcp` when size selection or recovery guidance is needed. The verified matrix is 1024x1024, 1536x1024, 1024x1536, 2048x2048, 2048x1152, 1152x2048, 3840x2160, 2160x3840 for each model. Do not infer 4096x4096, edit, batch or background support from these foreground results. The channel name must exist in the target installation; it is configuration, not a hardcoded model alias.

`canvas capability changed` blocks the current execution before Provider submit but does not establish the entire run's submission history. Inspect the original run and provider attempts. Do not remove canvas snapshots, endlessly poll a failed run, or automatically repeat a possibly accepted generation in foreground. Only after confirmed no-submit and within the user's authorization may a new request use the verified foreground settings. Owner configuration and worker adapter consistency need separate repair/acceptance; foreground success alone does not fix background. A foreground timeout still requires original-run recovery.

## Ordinary generation and editing

🔴 CHECKPOINT · 🛑 STOP：do not call `generate` or `edit` until the current user has authorized this paid/write effect. Do not resubmit an unknown submit. Do not pass client filesystem paths to a remote MCP host.

Call `eikona_execute` directly. Do not begin an ordinary request with
`eikona_search`, model-catalog scans, provider doctor, or `resources/read`.
Use `action: "generate"` for a new image and `action: "edit"` for a supplied
image, with a stable `idempotency_key` and the user intent. Preserve an
explicit supported Eikona model selection, including Grok or Midjourney. When
the user does not specify a model, default to `openai/gpt-image-2.5-sunburst`
with `quality: "high"` on the existing GPT Image channel. Do not
select test-only model identifiers.

For remote Eikona LAN MCP (`https://<host>:<port>/mcp`; non-loopback
endpoints require HTTPS), `edit` has a mandatory input-ingestion gate.
`reference_image`, `reference_images`, `references`, and `mask_image` must
contain only server-reachable `eikona://artifact/<handle>`, run artifact URIs,
or verified `eikona://asset/<id>` references. Never pass a client-host path such
as `/var/folders/...`, `/Users/...`, Linux home/temp paths, Windows drive or
UNC paths, clipboard temp files, or `file://`; those files are not on Eikona.
For a client file, do not call `edit` yet: first read
`eikona://input/capabilities`, call `input.prepare` with `purpose: "reference"`
when advertised (otherwise `asset.upload.begin`), transfer the original bytes,
and call `input.complete` or `asset.upload.complete`. Only the completed
`eikona://asset/<id>` may enter `edit`; never submit edit first and upload
later. Do not generate an image as an upload/connectivity probe. Same-host
CLI `--input` is unchanged.

When input intake is enabled for the current `media-input-v1` identity, create `input.prepare` with `args.purpose: "reference"`, the authorized scope and a stable input idempotency key. Omit file when metadata is unknown. A file-capable host consumes the transient grant link and streams HTTP without the product CLI; a pure MCP host offers the one-time page and polls `input.status`. Only the completed asset reference enters `edit`. Missing links require original-request recovery and explicit renewal through a compatible client, never a replacement generation. Keep links out of saved evidence. If the capability is absent, report the actual installed upload limitation and do not invent an action.

Keep the idempotency key as submission evidence. After a response returns a
`run_id`, use `eikona_execute` with `action: "wait"` (or `status`/`inspect`
when the typed response directs it) against that same run. Remote `wait` is a
bounded snapshot, not a block-until-image call. If the run is `queued`, poll
the same id. If it is `failed`, stop; do not resubmit that idempotency key
and do not treat queued-without-artifacts as a dead MCP. If the submit
transport outcome is lost before any `run_id` is received, report an
unknown outcome and stop: do not resubmit or claim that the idempotency key
reconciled the run. Only inspect readiness, a model, or a resource after a
typed Eikona error says that exact information is needed.
`AUTH_ACTION_DENIED` on `providers.doctor` from a generation-loop key is
purpose isolation, not proof the server is down.

## Artifact delivery and download recovery

### Canvas and bounded generation recovery

When the installed generation schema exposes `composition_requirements`, pass explicit full-body/margin/visibility requirements independently from `size` and `aspect`. A native 4k label is not automatically 4096 pixels. Inspect the complete original: cropped hems, occluded feet and preview-only crops are different observations. Use advertised `composition_observations` with current original refs and measured bounds; legacy pass strings do not satisfy new composition evidence.

When `recovery_policy` and a recovery projection are advertised, use its owner-computed disposition and bounded next action instead of the legacy stop-on-failed rule above. A proven no-generation failure may switch within an approved candidate set without repeated approval. An unknown submit must not be resent; a generated image must be downloaded/reviewed, even if its composition fails. Keep hard dimensions/ratio semantics and all references/masks when changing channels. Do not infer equivalent 2k/4k canvases across models.

The additive local implementation exposes recovery inspection through `inspect` with the returned `egr_...` reference in `run_id`; use this only when installed discovery documents it. It does not require the CLI. If background takeover or automatic provider lookup is unavailable, report that concrete limitation and use bounded foreground/snapshot behavior rather than claiming a worker is still running. Unknown costs remain unknown; an existing bounded user authorization to continue covers the same workload without another confirmation.

On success, consume the native `ResourceLink` attached to the MCP result
immediately. It is the original artifact delivery path; an optional preview is
only for quick visual inspection. Do not look for original image bytes in
structured content, and do not add image bytes or capability links to business
JSON, evidence, prompts, logs, or saved notes.

If the `ResourceLink` returns 404 or has expired, use `artifact.access` only
when that action is advertised for the active credentials and the caller is an
authorized operator. Then call `eikona_execute` once:

```json
{
  "action": "artifact.access",
  "args": {
    "artifact_uri": "<canonical artifact URI from the completed run>",
    "confirm": true
  }
}
```

Consume the newly attached `ResourceLink` and retry that download once. Do not
reuse an expired link, create a replacement run, or copy the capability URL
into a persistent result. If `artifact.access` is absent or denied, report that
an operator grant or compatible MCP host is required; do not retry, probe
actions, or create a replacement run.

If the MCP host omitted or discarded the `ResourceLink`, use the structured
`artifact_handle` fallback only when a released Eikona CLI and an already
available absolute, mode-0600 access-key file are local to the client. The key
may be the scoped generation-loop operator key; it is not unrestricted REST
authority:

```bash
eikona artifacts download eikona://artifact/<artifact_handle> \
  --endpoint <service-origin-without-/mcp> \
  --key-file <absolute-0600-key-file> \
  --to <local-path>
```

This client-side downloader issues its own grant and verifies length and SHA.
Do not read, print, copy, or request the key file. If the CLI or protected key
file is unavailable, report MCP-host download incompatibility; do not claim
that the image was downloaded.

## If this fails

| Trigger | First fix | Still failing |
| --- | --- | --- |
| Typed `UNKNOWN_ACTION` or missing precision controls | Re-read installed actions; report the limitation | Do not invent `edit.prepare` or auto-install |
| Client path on remote MCP | `eikona://input/capabilities` then advertised input tools | Do not send `/Users` or `/var/folders` paths |
| Submit outcome lost before `run_id` | Report unknown; stop | Do not resubmit the same idempotency key |
| `ResourceLink` 404 / expired | One `artifact.access` when advertised | Do not create a replacement run |
| `AUTH_ACTION_DENIED` on `providers.doctor` | Treat as purpose isolation | Do not conclude the server is down |
| `CONTENT_REJECTED` or canvas capability changed | Inspect the original run | Do not silently rewrite the prompt or poll a failed run |
| Image 2.5 with size `2k` or bare `gpt-image-2.5` | Sunburst + pixel `size`/`aspect` + `quality=high` | Do not copy `--size 2k` from the Image 2 lane |
| Missing GPT Image channel | Use `eikona auth list` / advertised `use_channels` | Do not invent unconfigured channel names or request a new key |

## Local Skill assistance

The MCP remains usable even when this local Skill is absent. First inspect the
installed release with the no-write preview:

```bash
eikona setup --agent
```

Apply setup only when the installed release has its paired Skill bundle
available and the user grants local-write authority:

```bash
eikona setup --yes --agent
```

This installs the exact Skill bundle paired with the installed Eikona release.
Do not clone a repository, fetch arbitrary Skill code, or silently install
anything before that approval.

## Private owner complete display

On the user's private Eikona service, owner-configured `EIKONA_MCP_FULL_OUTPUT=true` returns complete authorized operator tool/resource projections without transport content-pattern replacement. Display the actual supplied data and visual attachments; do not replace them with `[GOVERNED]` summaries. Existing owner authorization and actual artifact availability still define what can be read. This response preference does not require persisting full responses or media bodies in audit logs.

### 精确参数发现

优先读取 `actions.describe`（`action` + `project_id` + `channel` + `model_ref`）返回的 `parameter_guide` 与路由示例；不添加“高清/超清”等抽象档位。OpenAI 新图默认 `1024x1024`、`quality=high`，编辑保留首张原图画布；显式比例须与像素匹配。`quality=high/max` 不代表 2K/4K。AIStarsLab 的 `1K/2K/4K` 填在 `provider_options.aistarslab_quality`，比例填 `aspect`，Low/Max 是渠道名，没有独立画质控制。上游公开参考参数可以直接展示；`reference_only` 字段当前不能提交，不放进执行示例。区分上游默认、Eikona 默认、项目固定参数、模型允许、可见项目历史实测与本次实际产物。`basis=unknown` 不是尺寸不受支持。完整参数表见内置 `eikona://docs/image25-mcp`；发现不调用 Provider。
