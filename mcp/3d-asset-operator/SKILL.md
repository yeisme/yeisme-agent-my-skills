---
name: 3d-asset-operator
description: Use when operating the Blender MCP to Forma to Scaena Director 3D asset pipeline, including curated GLB export, registry import, human review, and frozen asset binding.
---

# 3D Asset Operator

Operate the 3D asset path as a contract-first pipeline. Blender authoring,
Forma registration, human review, and Scaena binding are separate owners and
separate gates.

## Format and coordinate contract

- The canonical interchange is binary glTF 2.0 (`.glb`). Use meter units with
  Blender `scale_length=1.0`, `+Y` up, and a ground-aligned origin.
- Keep each Director-stage GLB at or below `12 MiB`. If it cannot fit, reduce
  source geometry/material payload or split the asset; never silently upload an
  oversized file.
- Every asset must state whether its scale claim is `relative` or
  `anchored_metric`. A relative prop cannot be bound as a metric set piece
  without an explicit review decision; preserve units, axis, origin, bounds,
  and digest in the handoff.

## Safe Blender authoring

Use the Gateway's curated typed write tools only, discovering the live schema
before execution:

1. `create_parametric_blockout`
2. `apply_transform_and_unit_check`
3. `export_curated_glb`

Never request or route `execute_blender_code` through the Gateway. Validate
parameters and expected revisions, retain the operation receipt, and reconcile
an unknown result before any retry. The export is an artifact candidate, not a
frozen or accepted Director asset.

## Forma registration and inspection

Register the exported artifact through the current Forma contract:

1. `forma_search` for the project/asset identity and existing revisions.
2. `forma_request_import` with the stable GLB ref and idempotency key.
3. `forma_inspect` to verify `bbox_m`, coordinate/unit claims, digest, and
   `thumbnail_digest`.
4. If import times out, inspect the original operation with `forma_operation`;
   do not submit a duplicate import merely because the client lost a response.

Keep the Forma revision, import receipt, bounding box, thumbnail digest, and
source GLB digest together. A successful import is not a review or freeze.

## Human review and freeze gate

Stop at `HUMAN_REVIEW_REQUIRED` after inspection. A human must run `forma review`
and then `forma freeze` (or the equivalent explicitly confirmed owner actions)
before Scaena receives an `asset_binding`. Do not infer approval from a
thumbnail, an inspect response, or a successful import. If Scaena rejects an
unreviewed or out-of-scope binding with `422 CAPABILITY_UNAVAILABLE`, return to
the review/freeze gate and correct scope or ownership; do not bypass it.

## MCP client without CLI

When no local CLI is available, read `forma://contracts/interop` and use the
published MCP tools and typed input schemas. Never guess action names, private
URLs, or credentials. Preserve stable refs and digests, and keep upload,
registration, review, freeze, and binding as distinct statuses.

## Boundary

This skill does not operate Director world composition, camera proposals,
provider generation, or story canon. The 3D Director Operator owns those
proposals; this operator owns asset interchange and the reviewable registration
handoff only.
