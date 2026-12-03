# Master Prompt for Claude / Claude Code — Build & Publish `course-slides-pro`

Copy and paste the prompt below into Claude Code (inside your local repository folder) or Claude to scaffold, audit, customize with your own slide examples, and prepare the plugin for GitHub / Marketplace publication.

---

```text
You are an expert AI Systems Architect and Instructional Designer specializing in Claude Code plugins and modular agent skills.

Your task is to create (or verify and refine) a clean, marketplace-ready plugin repository named `course-slides-pro` in the current working directory.

### 1. Goal & Design Philosophy
Build a reusable skill plugin that elevates AI-generated course slides and educational materials to the standard of master presenters (Michael Alley's Assertion-Evidence, Richard Mayer's Cognitive Theory of Multimedia Learning, David J. Malan's CS50 Progressive Disclosure, Edward Tufte's Data-Ink Ratio, Nancy Duarte's Glance Test & Slidedocs, Garr Reynolds' Presentation Zen, and Barbara Minto's Action Titles / MECE).

Crucial architectural constraints:
- **Zero Cookie-Cutter Overfitting:** Do NOT create rigid visual templates that force every deck to look identical. Separate abstract layout archetypes from annotated exemplars.
- **Progressive Disclosure:** Keep `SKILL.md` concise (< 200 lines) as a smart router that instructs the agent to load specific files in `references/` only when needed.
- **Format-Agnostic Core:** Always enforce a Two-Step Workflow (Step 1: Assertion Storyboard of titles only; Step 2: Slide-by-slide spec, with optional export to Marp, Slidev, Reveal.js, Beamer, or `python-pptx`).
- **Mode Separation (Rule Zero):** Strictly separate Mode A (Live Presentation, <= 35 words/slide + Speaker Notes) from Mode B (Autonomous Slidedoc, 60-110 words/slide, scannable blocks, >= 35% whitespace).
- **International Marketplace Ready:** Write all plugin files, metadata, and comments in clean English, while instructing the skill to always generate output slides in the user's language.

### 2. Required Repository Structure
Create or validate this exact layout:
- `.claude-plugin/plugin.json` (valid marketplace manifest with name, version, description, author, keywords, license, skills path)
- `README.md` (clear installation, architecture overview, anti-overfitting design explanation, usage examples)
- `LICENSE` (MIT)
- `skills/course-slides-pro/SKILL.md` (frontmatter with crisp activation triggers + Rule Zero + Selective Reference Loading + Two-Step Workflow + Avoid-List + 4-point Self-Audit)
- `skills/course-slides-pro/references/01-pedagogy-rules.md`
- `skills/course-slides-pro/references/02-layout-archetypes.md` (10 abstract layout archetypes + max-2-consecutive-same-layout rule)
- `skills/course-slides-pro/references/03-anti-patterns.md` (7 annotated failure modes with concrete fixes)
- `skills/course-slides-pro/references/curated-examples/index.md` (semantic routing table)
- `skills/course-slides-pro/references/curated-examples/` (5 annotated exemplars covering: quantitative proof, progressive disclosure, slidedoc decision matrix, visual mental model, and problem-hook opening; EVERY exemplar must include `Before`, `After`, `What to Copy`, and `What NOT to Copy`)
- `skills/course-slides-pro/templates/marp-starter.md`
- `skills/course-slides-pro/templates/slidev-starter.md`

### 3. Optional Customization (If I provide my own slides)
If I attach or point you to a folder of my existing slides:
1. Audit them against `03-anti-patterns.md` and `01-pedagogy-rules.md`.
2. Distill 1-2 real anonymized Before/After case studies and add them to `references/curated-examples/` (updating `index.md`), ensuring they teach transferable cognitive grammar without locking the plugin to my specific topic.

### 4. Quality Gate Before Finishing
Before concluding, run a self-check on the generated repository:
- Verify all relative paths referenced in `SKILL.md` and `index.md` exist verbatim.
- Verify `plugin.json` is valid JSON.
- Verify `SKILL.md` frontmatter `description` clearly distinguishes when to trigger vs. when NOT to trigger.
- Provide a short checklist of the exact placeholder fields I need to replace (e.g., author name, GitHub handle) before pushing to GitHub / a plugin marketplace.
```
