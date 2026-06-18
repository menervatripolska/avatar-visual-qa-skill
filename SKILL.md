---
name: avatar-visual-qa
description: Review AI avatar images and videos for identity consistency, face artifacts, hands, teeth, eyes, temporal stability, lip-sync, brand fit, platform readiness, and publishing risk. Use before delivering or publishing generated avatar assets.
---

# Avatar Visual QA

## Purpose

Use this skill as the final review gate for generated avatar images and videos. The goal is to catch problems before they become public brand assets.

## Image QA

Check:

- Identity consistency with reference.
- Face symmetry, eyes, teeth, ears, hairline, skin texture.
- Hands, fingers, jewelry, clothing edges.
- Text/logo artifacts.
- Over-smoothing or plastic skin.
- Background distortions.
- Prompt adherence and brand fit.
- Crop safety for platform overlays.

## Video QA

Check:

- Identity stability frame-to-frame.
- Mouth and teeth artifacts.
- Lip-sync accuracy.
- Flicker, jitter, or face warping.
- Expression naturalness.
- Audio/video alignment.
- Subtitle readability.
- Platform aspect ratio and compression readiness.

## Verdicts

Use:

- `approve`: ready to use.
- `revise`: specific fixes needed.
- `block`: do not publish.

## Output Format

Provide:

`verdict | top issues | required fixes | optional polish | publish notes`

For batches:

`asset | verdict | identity | face quality | platform fit | fix`

## Rules

- Do not approve assets with identity drift, malformed face, unsafe likeness, or misleading realism.
- Escalate consent issues to `$likeness-consent-safety`.
