# Slide Anti-Patterns (Audit Reference)

Consult this file when auditing or refactoring an existing deck. Each anti-pattern includes a diagnostic signal, why it degrades learning, and the exact refactoring rule.

---

## Anti-Pattern 1: The "Topic + Bullet Wall"
* **Symptom:** Title is 1–3 generic words (`"Introduction"`, `"Security"`, `"Overview"`), followed by 5–8 bullet points of full sentences (80–150 words) on a live slide.
* **Why it fails:** Triggers Mayer's Redundancy Effect. Students read ahead at 250 words/min while the instructor speaks at 130 words/min, causing cognitive collision and disengagement.
* **Fix:** Extract the single core claim into an Assertion Title. Replace the bullets with a diagram, chart, or 3-row table. Move all explanatory prose into Speaker Notes.

## Anti-Pattern 2: The "Spaghetti Diagram Dump"
* **Symptom:** A full system architecture with 12 boxes, 20 crossing arrows, and tiny 9pt labels dropped onto a single slide.
* **Why it fails:** Instant visual overwhelm. Learners don't know where to look first and miss the causal path.
* **Fix:** Apply `progressive-build`. Simplify into 3–4 logical phases across consecutive slides, dimming inactive components to 20% opacity and changing the title at each step.

## Anti-Pattern 3: The "Colon Cliché Title"
* **Symptom:** Every slide is titled `"X: Understanding Y"` or `"X: Key Benefits and Challenges"`.
* **Why it fails:** Reads like generic AI output and wastes the highest-attention real estate on the slide without communicating any actual insight.
* **Fix:** Delete the colon and rewrite as a direct declarative assertion with a strong verb.

## Anti-Pattern 4: The "Decorative Chartjunk & Stock Cliché"
* **Symptom:** 3D pie charts, heavy drop shadows, boxed bullet cards with random clip-art icons (lightbulbs, rockets, gears), or full-bleed stock photos of smiling office workers.
* **Why it fails:** Violates Tufte's Data-Ink Ratio and Mayer's Coherence Principle. Signals low production rigor in professional courses.
* **Fix:** Strip all non-informational graphics. Use flat 2D charts with direct inline labels, crisp typography, and generous whitespace.

## Anti-Pattern 5: The "Hybrid Monster" (Live + Handout Mashup)
* **Symptom:** Slides have too much text to scan in 3 seconds during a live talk, yet too little context (cryptic fragments) to understand when studying alone later.
* **Why it fails:** Fails both audiences simultaneously.
* **Fix:** Enforce Rule Zero. Separate Mode A (visual live slide + thorough Speaker Notes) from Mode B (structured, self-contained Slidedoc).

## Anti-Pattern 6: The "Template Stamp" (Monotonous Repetition)
* **Symptom:** 15 slides in a row using the exact same Left-Text / Right-Icon-Box layout.
* **Why it fails:** Visual habituation causes audience attention to flatline within 5 minutes.
* **Fix:** Vary archetypes from `02-layout-archetypes.md` based on the underlying data shape (max 2 consecutive slides with the same layout; a deliberate `progressive-build` sequence counts once).

## Anti-Pattern 7: Unlabeled Raw Code or Unexplained Data
* **Symptom:** Pasting a 35-line function or a raw spreadsheet screenshot without highlighting what the student should notice.
* **Why it fails:** Violates Mayer's Signaling Principle; learners waste time hunting for the relevant line or column.
* **Fix:** Trim code to the essential lines (`code-spotlight`: at most 14 in Mode A, 18 in Mode B), dim context lines, highlight the 1–3 lines that prove the title, and place an explicit inline callout.
