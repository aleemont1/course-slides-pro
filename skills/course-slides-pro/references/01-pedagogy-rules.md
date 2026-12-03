# Pedagogy & Cognitive Load Rules

These evidence-based principles govern every design decision in `course-slides-pro`. Consult this reference when structuring a curriculum module, auditing dense slides, or justifying refactoring choices to the user.

---

## 1. Cognitive Theory of Multimedia Learning (Richard E. Mayer)

Human working memory has two separate, limited channels: **auditory/verbal** (listening to the instructor) and **visual/pictorial** (processing diagrams and spatial layouts). Reading on-screen text hijacks the *verbal* channel and collides directly with listening.

| Principle | What It Means for Slides | Concrete Rule |
| :--- | :--- | :--- |
| **Redundancy Principle** | People learn worse when identical narration and dense on-screen text appear simultaneously. | In Mode A, put prose in Speaker Notes and keep only visual anchors + short labels on screen. |
| **Coherence Principle** | Extraneous visuals, decorative icons, and fun trivia hurt learning by consuming working memory. | Delete every visual element that does not directly reinforce the slide's assertion. |
| **Signaling (Cueing) Principle** | Learners process complex visuals faster when visual cues direct attention to the active part. | Use one accent color, bold labels, or dimmed background layers (20% opacity) to spotlight what matters now. |
| **Spatial Contiguity Principle** | Text labels must sit directly next to the diagram parts they explain, not in a detached legend. | Label chart lines and architecture blocks inline; eliminate separate color-coded legends whenever possible. |
| **Segmenting Principle** | Breaking complex mechanisms into learner-paced or step-by-step frames prevents cognitive overload. | Split multi-stage workflows, proofs, and code traces across 2–4 sequential slides. |

---

## 2. Live Presentation vs. Slidedoc Specification

| Dimension | Mode A: Live Presentation | Mode B: Slidedoc (Study Handout) |
| :--- | :--- | :--- |
| **Primary Consumer** | Audience listening in real time | Student reading asynchronously |
| **Word Budget / Slide** | At most 35 words (typically 15–35) | 60–110 words (structured blocks) |
| **Role of Slide** | Visual billboard & memory anchor | Self-contained visual brief |
| **Role of Speaker Notes** | Full spoken explanation & transitions | Optional facilitator notes / references |
| **Whitespace Target** | 40%–60% open canvas | 35%–45% open canvas |
| **Visual Complexity** | 1 focal point per slide | 1 primary visual + 2–3 concise callouts |
| **Typography Floor** | Body >= 20pt, Title >= 32pt | Body >= 14pt, Title >= 24pt |

**Anti-Hybrid Rule:** When a user wants *both* a live deck and a study handout, design Mode A first and place the rich study prose in the Speaker Notes (so "Notes Pages" export becomes the handout), OR generate a separate Mode B slidedoc pass. Never compromise the live slide by cramming handout paragraphs onto it.

---

## 3. Writing Strong Assertion Titles (Michael Alley / Barbara Minto)

An **Assertion Title** (or Action Title) states the *conclusion* or *mechanism*, not the category.

* **Weak (Topic Label):** `Memory Hierarchy`
* **Weak (Colon Cliché):** `Memory Hierarchy: Understanding Speed and Cost`
* **Strong (Assertion):** `Moving data from RAM instead of L1 cache increases latency by roughly 100x`

### Rules for Assertion Titles
1. **Declarative sentence** with a concrete verb (shows cause, contrast, rule, or consequence).
2. **Length:** 8–16 words, maximum 2 lines at title font size.
3. **Falsifiable or Specific:** Avoid vague adjectives ("important", "effective", "modern"). Replace them with mechanisms, trade-offs, or numbers.
4. **Exception:** Section divider slides and title covers may use a short thematic title (2–6 words) paired with a crisp framing question or objective.

---

## 4. Pacing & Structural Rhythm for Professional Courses

A strong 30–45 minute technical or professional lecture follows a deliberate cognitive rhythm rather than an endless stream of definitions:
1. **Problem / Hook (5–10%):** Establish *why* the learner should care using a failure case, surprising metric, or real-world dilemma.
2. **Mental Model First (15–20%):** Give the high-level conceptual map before diving into syntax, formulas, or edge cases.
3. **Progressive Deep-Dive (50–60%):** Alternate between *Concept -> Visual Proof -> Concrete Example / Counterexample*.
4. **Decision Rule / Synthesis (10–15%):** Close every module with an actionable heuristic ("When to use X vs. Y") so learners know how to apply the knowledge tomorrow.
