---
name: consistency-audit
description: Native-multimodal S2 visual consistency audit for MuWeave. Compares generated episode keyframes against locked Manju Series Bible reference sheets and emits a strict consistency-audit.v1.json with actionable retry hints.
---

# Visual Consistency Audit (Native Multimodal S2)

Use this skill to inspect generated Episode 2+ keyframes against locked **Series Bible** character/costume/prop reference sheets before approving a shot or triggering targeted retries.

## Inputs
1. Locked Series Bible reference images (character turnaround, outfit variant, key props).
2. Candidate shot keyframe PNG(s) from `Eikona` / `Scaena`.

## Output Contract
Emit JSON strictly conforming to `docs/contracts/consistency-audit.schema.json`:
- Score `character_face_score`, `costume_score`, `prop_continuity_score`, and `overall_score` on `0..100`.
- Set `pass: true` only when `overall_score >= 80` and there is no `blocker` defect.
- For every failed shot, populate concrete `defects[]` and targeted `retry_prompt_hints[]` that preserve unchanged composition while fixing only the drifted detail.
