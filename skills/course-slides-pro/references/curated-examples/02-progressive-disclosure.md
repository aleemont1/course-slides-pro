# Exemplar 02: Multi-Step Mechanism (Progressive Disclosure)

* **Mode:** Mode A (Live Presentation)
* **Principle Demonstrated:** Progressive Disclosure / Segmenting (David J. Malan — Harvard CS50; Mayer's Signaling Principle).
* **Layout Archetype:** `progressive-build` (3-frame sequence)

---

## Before

* **Single Slide Title:** Retrieval-Augmented Generation (RAG) Architecture
* **Body:** One crowded flowchart with 13 boxes (`PDFs -> Parser -> Chunker -> Embeddings -> Vector DB`, `User Query -> Query Embed -> Hybrid Search -> Reranker -> Prompt -> LLM -> Guardrails -> Answer`) plus 6 bullet points squeezed into the sidebar.
* **Why it fails:** Zero entry point for the eye. Students decode boxes instead of listening to the instructor.

---

## After

Three linked frames sharing one fixed diagram.

### Frame 1 of 3
* **Action Title:** Offline, source documents are split and indexed as vectors just once
* **Visual:** Simplified 3-stage pipeline drawn in fixed coordinates. Stage 1 (`Documents -> Chunks -> Vector Index`) rendered at 100% contrast; Stages 2 and 3 visible as faint 20% opacity ghosts to preserve spatial orientation.
* **On-Screen Copy:** ~26 words (title plus all node labels, ghosts included).
* **Speaker Notes:** "Before a single user asks a question, we do the heavy lifting up front. Each file becomes small semantic pieces, and we store an embedding for every piece."

### Frame 2 of 3
* **Action Title:** At query time, each question retrieves only the top-K relevant passages
* **Visual:** Same exact layout. Stage 1 dims to 20% opacity; Stage 2 (`User Query -> Retriever -> Top-K Passages`) lights up at 100% contrast with a single highlight arrow querying the Vector Index.
* **On-Screen Copy:** ~26 words (title plus all node labels, ghosts included).
* **Speaker Notes:** "At runtime, we never feed the whole library to the model. We embed the question and pull back only the handful of chunks that sit closest to it."

### Frame 3 of 3
* **Action Title:** The LLM then answers using those retrieved passages as its context
* **Visual:** Stages 1–2 dimmed to 20%; Stage 3 (`Top-K Passages + Question -> LLM -> Grounded Answer`) at 100% contrast.
* **On-Screen Copy:** ~26 words (title plus all node labels, ghosts included).
* **Speaker Notes:** "Finally, the model gets the question together with the evidence we found. That reduces hallucination, although it does not eliminate it, because the model has something concrete to synthesize."

---

## What to Copy

* Keeping spatial coordinates frozen across frames so the eye tracks change effortlessly.
* Dimming inactive context to ~20% opacity rather than deleting it (preserves the mental map).
* Updating the Assertion Title on every single frame.

## What NOT to Copy

* Exactly 3 frames (use 2 to 4 depending on the real mechanism).
* The AI/RAG topic.
* Left-to-right flow when your mechanism is cyclical or layered.
