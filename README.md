# My Agent Skills

A curated collection of **Agent Skills** (`SKILL.md`-based) that I use, adapt and
maintain for AI coding/creative agents in real production workflows — advertising
design, browser automation, and vertical video editing.

Each skill keeps its original authorship and source notes inside its own
`SKILL.md`. This repository is a curation/maintenance effort, not a claim of
sole authorship of the upstream material.

## Skills included

| Skill | What it does |
|---|---|
| `skills/elite-poster-studio` | Creative-director workflow for poster/ad design: one concept per product, protect the original product photo, never invent prices/claims, strict Vietnamese diacritics QC. |
| `skills/chatgpt-poster-method` | Structured mega-prompt poster method distilled from public GitHub sources (sources credited in the file): exact-text discipline, reference-photo rules, small follow-up fixes instead of rewrites. |
| `skills/unlocked-browser` | Authorization-first browser automation with Playwright: persistent session, human handoff for CAPTCHA/security checks. Explicitly does **not** bypass CAPTCHA, bot detection or auth (see its `docs/ANTI-BLOCK.md`). Upstream source credited in the file. |
| `skills/muse-video-editor` | Vertical short-form video editing with ffmpeg: probe inputs, cut to 1080×1920 H.264/AAC, burned-in captions. Ships with its own LICENSE/README. |

## Usage

Copy a skill folder into your agent's skills directory (for example
`~/.claude/skills/`, `~/workspace/custom-skills/`, or your agent's documented
skills path) and restart the agent. Each `SKILL.md` is self-contained.

## Why this repo

I maintain these skills because I run them every week on real projects
(a live text-sharing tool, a document downloader, food-brand advertising and
a clinic booking website). Fixes and adaptations here come from those
real runs, not from theory.

## License

MIT for my own additions and curation — see [LICENSE](LICENSE).
Individual skills keep any license/authorship stated inside their own folders
(e.g. `skills/muse-video-editor/LICENSE`), which takes precedence for that folder.
