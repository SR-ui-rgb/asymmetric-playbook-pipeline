# Asymmetric Playbook Pipeline

A free-tier, human-in-the-loop content engine for **The Asymmetric Playbook**—built for moody, gender-neutral editorial carousels (1080×1350) and cross-platform distribution.

## Pipeline Flow
1. **Trigger:** Scheduled webhook (`cron-job.org`)
2. **Orchestration:** Self-hosted `n8n` on Render
3. **Copy & Structure:** LLM-generated JSON payload
4. **Rendering:** HTML/CSS slide template (`templates/slide.html`) + rotating asset manifest
5. **Review & Publish:** Human check before Buffer / social publishing

## Key Design & Infra Constraints
- **Visual system:** `#121417` slate ground, `#F3EFE6` ink, `#C7C1B6` muted copy, 2×2 cover collage, numbered thesis slides, and a clean AP monogram outro.
- **Resilience:** Ephemeral free-tier storage means workflow `.json` exports and external persistence matter.
- **Security hygiene:** No API keys, tokens, webhook secrets, or personal account details are committed here.

## Repo Layout
- `BUILD_LOG.md` — chronological notes, bugs, and decisions
- `templates/slide.html` — reusable 1080×1350 HTML/CSS slide template
- `assets/manifest.json` — background rotation list
- `workflows/` — sanitised `n8n` backups
- `samples/` — exported slide previews
