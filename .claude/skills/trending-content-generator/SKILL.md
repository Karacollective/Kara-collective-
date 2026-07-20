---
name: trending-content-generator
description: Turns a trending industry topic or news item into a structured JSON package of ready-to-post social content (hook, body text, hashtags, and an image prompt) for one or more platforms. Use this whenever the user wants to repurpose a trending topic, headline, or industry news into social posts, mentions "content calendar," "content workflow," "batch content," or asks for output they can "feed into an API" or pipe into another tool. Also use when the user names a specific client/brand project (e.g. "Ryan's Pharmacy") and wants on-brand content generated for it — check projects/<client-slug>/brand-profile.md for that client's voice, audience, and compliance rules before writing.
---

# Trending Content Generator

Converts a trending topic into a JSON array of platform-ready social content packages. Built for pipelines: the output is strict JSON with no surrounding prose, so it can be piped straight into a posting API, a CMS, or a review queue.

## Why this shape

Content workflow automation breaks down when output is inconsistent — a script expecting `hashtags: []` shouldn't get a comma-separated string half the time. Every post object below always has the same five fields, always in the same types, so downstream code never has to special-case the output.

## Step 1: Identify the client/project context

If the request names a client or brand (e.g. "Ryan's Pharmacy") or a project path is given, look for `projects/<client-slug>/brand-profile.md` in this repo before writing anything. That file holds the brand voice, target audience, compliance constraints, and preferred platforms — content that ignores it will read generically and may violate the client's industry rules (this matters a lot for regulated industries like healthcare/pharmacy; see the compliance note below).

If no matching project folder exists yet, say so and offer to create one from `references/brand-profile-template.md` rather than guessing at brand voice.

If the request is generic (no named client), skip this step and use neutral, professional defaults.

## Step 2: Determine platforms

Ask or infer which platforms to generate for. If unspecified, default to the three most common for the client's audience, or ask the user. Common platforms: `instagram`, `facebook`, `linkedin`, `twitter_x`, `tiktok`. Each platform gets its own post object — see `references/platforms.md` for per-platform hook length, hashtag count, and tone conventions before writing. A LinkedIn hook and a TikTok hook for the same topic should not read the same way.

## Step 3: Write one post object per platform

For the given trending topic, produce a post object per platform with these exact fields:

- `platform` — string, one of the platform slugs above (lowercase, underscore-separated).
- `hook` — string. The first line/attention-grabber, sized to that platform's norms (see references/platforms.md).
- `body_text` — string. The full post copy, ready to publish as-is (no placeholders like `[insert X]`).
- `hashtags` — array of strings, each starting with `#`, no spaces inside a tag. Count follows the platform convention.
- `image_prompt` — string. A concrete, visual text-to-image prompt describing the accompanying image: subject, setting, style/mood, and framing. Specific enough that an image model or designer could act on it without follow-up questions.

## Step 4: Apply compliance guardrails for regulated industries

If the client operates in a regulated space (pharmacy, healthcare, finance, legal, etc.), content must not:
- Make unverified health/efficacy claims about medications or treatments
- Imply prescription-only drugs can be obtained without a prescription
- Offer specific medical advice (diagnosis, dosage recommendations) — redirect to "talk to your pharmacist/doctor"
- Omit required disclaimers the brand profile specifies

Check `projects/<client-slug>/brand-profile.md` for a `compliance_notes` section with the specific rules for that client, since requirements vary by jurisdiction and license type. When in doubt, write generally (wellness tips, health awareness, seasonal reminders) rather than making a claim you can't verify.

## Step 5: Output

Respond with **only** the JSON — no markdown code fence, no explanatory prose before or after — unless the user asks for commentary too, in which case put the JSON first and commentary after, clearly separated. Shape:

```json
{
  "topic": "the trending topic as given",
  "generated_at": "YYYY-MM-DD",
  "posts": [
    {
      "platform": "instagram",
      "hook": "...",
      "body_text": "...",
      "hashtags": ["#Example", "#Pharmacy"],
      "image_prompt": "..."
    }
  ]
}
```

If the user has a project output folder (e.g. `projects/ryans-pharmacy/content-output/`), also offer to save the JSON there as `<topic-slug>-<date>.json` for their records — ask first rather than writing files unprompted.

## Reference files

- `references/platforms.md` — hook length, hashtag count, and tone per platform. Read this before drafting hooks/hashtags.
- `references/brand-profile-template.md` — template for creating a new client's brand profile if one doesn't exist yet.
