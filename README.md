# Kara Collective — Content Workflow Automation

This repo houses reusable Claude Code skills and client project folders for content workflow automation.

## Structure

- `.claude/skills/` — reusable skills usable across any client project.
  - `trending-content-generator/` — turns a trending industry topic into a structured JSON package of social content (hook, body text, hashtags, image prompt) per platform. See its `SKILL.md` for details.
- `projects/` — one folder per client, holding brand context and generated content.
  - `ryans-pharmacy/` — brand profile, compliance notes, and content output for Ryan's Pharmacy.

## Adding a new client project

Copy `.claude/skills/trending-content-generator/references/brand-profile-template.md` into a new `projects/<client-slug>/brand-profile.md` and fill it in. The content skill will pick it up automatically when asked to generate content for that client.
