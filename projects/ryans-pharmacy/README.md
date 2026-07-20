# Ryan's Pharmacy — Content Workflow

This folder holds the client-specific context and generated content for Ryan's Pharmacy's social content automation.

## How it works

1. `brand-profile.md` — voice, audience, platforms, and (importantly, for a pharmacy) compliance rules. Fill this in with real details before generating client-facing content.
2. The reusable skill lives at `.claude/skills/trending-content-generator/` and reads this brand profile automatically when you ask it to generate content for "Ryan's Pharmacy."
3. `content-output/` — where generated JSON content packages get saved, one file per topic/date, so there's a record of what was produced.

## Usage

Ask Claude Code something like:

> "Generate content for Ryan's Pharmacy about [trending topic] for Instagram and Facebook."

The skill will:
- Read `brand-profile.md` for voice/compliance context
- Produce a JSON object with a `posts` array (one entry per platform), each containing `platform`, `hook`, `body_text`, `hashtags`, and `image_prompt`
- Offer to save the result into `content-output/`

See `content-output/example-heat-wave-medication-safety.json` for a sample of the exact output shape.

## Before publishing

This skill drafts content — it does not replace human/compliance review. Anything touching medications, health conditions, or vaccinations should get a sign-off pass per the compliance notes in `brand-profile.md`.
