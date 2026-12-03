# Abstract Layout Archetypes (Anti-Cookie-Cutter Catalog)

Use this catalog to match each slide's **content structure** to an appropriate spatial layout. These archetypes are intentionally theme-agnostic (no fixed colors, fonts, or domain assumptions).

**Rhythm Constraint:** Never use the same archetype on more than **2 consecutive slides**. A `progressive-build` sequence (2–4 frames of one evolving visual) counts as a single slide.

**Budget Constraint:** Every archetype obeys the active mode's word budget. In Mode A, drop micro-descriptions and supporting sentences before exceeding it.

---

## 1. Assertion + Full Evidence (`full-visual`)
* **Structure:** Assertion title across the top (15% height). One dominant chart, diagram, screenshot, or annotated photo occupies 75% of the canvas with inline callout labels.
* **Best for:** Quantitative proof, architectural overviews, empirical benchmarks, real-world UI/hardware photos.
* **Avoid when:** Explaining pure text policies without any diagram or data.

## 2. Asymmetric Split 60/40 (`split-asymmetric`)
* **Structure:** Assertion title at top. Left 60% holds the primary visual (diagram, code block, formula). Right 40% holds 2–3 concise takeaways or annotations aligned to the visual.
* **Best for:** Code walkthroughs, formula breakdowns, annotated screenshots (both Mode A and Mode B).
* **Avoid when:** The visual is very wide (e.g., wide timeline or wide data table).

## 3. Progressive Highlight Sequence (`progressive-build`)
* **Structure:** Identical spatial diagram or code block persists across 2–4 consecutive slides. Inactive regions are dimmed (~20% opacity); only the current step is rendered at 100% contrast with a focused title that updates at each slide.
* **Best for:** Multi-step pipelines, algorithms, state machines, complex architectures (CS50 style).
* **Avoid when:** A process only has 2 trivial steps (just use a single clean flow diagram).

## 4. Hero Metric + Context (`big-stat`)
* **Structure:** Oversized single number or short equation centered or left-aligned (occupying 30–40% of visual weight), paired with a 1-sentence contextual comparison and subtle source footnote.
* **Best for:** Opening hooks, impact statements, bottleneck reveals, benchmark deltas.
* **Avoid when:** You need to show a trend over time or compare more than 2 numbers.

## 5. Before / After Contrast (`contrast-split`)
* **Structure:** Two clean side-by-side panels separated by whitespace (not heavy boxes). Left panel = flawed approach / old state (muted or subtle red accent); Right panel = improved approach / target state (clear accent).
* **Best for:** Code refactoring, debugging, design critiques, common misconceptions vs. reality. For two equally valid paired concepts, give both panels equal visual weight.
* **Avoid when:** Comparing 3 or more alternatives.

## 6. Clean Decision Matrix (`comparison-matrix`)
* **Structure:** Minimalist table (max 4 columns x 4–5 rows, horizontal hairline rules only, zero vertical gridlines) + a single-line **Rule of Thumb** takeaway bar at the bottom.
* **Best for:** Trade-off analysis (SQL vs. NoSQL, Protocol A vs. B, Method X vs. Y), especially in Mode B slidedocs.
* **Avoid when:** Cells require more than 8–10 words each (rewrite or split the slide).

## 7. Horizontal Process / Timeline (`linear-flow`)
* **Structure:** 3 to 5 horizontal nodes connected by crisp directional arrows across the middle band, with 1 short label above and 1 micro-description (<= 8 words) below each node.
* **Best for:** Workflows, lifecycles, historical evolution, request/response sequences.
* **Avoid when:** There are branching loops or >5 stages (switch to `progressive-build`).

## 8. Concept + 3 Pillars (`triad-cards`)
* **Structure:** Assertion title at top + 3 evenly spaced vertical columns separated by whitespace (subtle top accent bar, bold 2–4 word heading, 1 short explanatory sentence per column).
* **Best for:** Taxonomies, 3 core principles, MECE breakdowns of a framework.
* **Avoid when:** You have 5+ items (either group them into 3 categories or split across 2 slides).

## 9. Annotated Code / Formula Spotlight (`code-spotlight`)
* **Structure:** Monospace code block (max 10–14 lines in Mode A, 18 lines in Mode B) with syntax highlighting. Only 1–3 critical lines are highlighted; non-essential lines are slightly dimmed. A single pointer callout explains *why* those lines matter.
* **Best for:** Programming courses, mathematical derivations, configuration specs.
* **Avoid when:** Showing boilerplate imports or raw 40-line files.

## 10. Section Breather / Framing Question (`section-divider`)
* **Structure:** Generous whitespace (70%+ empty canvas), section number indicator, concise 2–6 word section title, and optionally one provocative question that the next module will answer.
* **Best for:** Resetting learner attention every 8–12 minutes between major course chapters.
* **Avoid when:** Used every 2 slides (breaks flow).
