# Exemplar 04: Visual-First Mental Model (Glance Test)

* **Mode:** Mode A (Live Presentation)
* **Principle Demonstrated:** 3-Second Glance Test (Nancy Duarte) + Visual Restraint (Garr Reynolds — *Presentation Zen*).
* **Layout Archetype:** `contrast-split`

---

## Before

* **Title:** Precision vs. Recall in Classification
* **Body:**
  * Precision is True Positives divided by True Positives plus False Positives. It measures how many selected items are relevant.
  * Recall is True Positives divided by True Positives plus False Negatives. It measures how many relevant items are selected.
  * There is always a trade-off between precision and recall depending on the threshold you choose.
* **Why it fails:** Abstract algebraic definitions on a slide invite students to confuse the two denominators.

---

## After

* **Action Title:** Precision asks how clean the catch is; recall asks what got away
* **Visual Specification:**
  * Two minimalist side-by-side schematic fishing nets over the same pond holding 7 target fish (clean vector geometry, zero clip-art, equal visual weight):
    * **Left (`High Precision`):** Small tight net capturing 4 target fish and 0 junk (leaves 3 target fish outside). Inline formula subtly underneath: `TP / (TP + FP)`.
    * **Right (`High Recall`):** Wide net capturing all 7 target fish plus 5 pieces of junk. Inline formula subtly underneath: `TP / (TP + FN)`.
* **On-Screen Copy:** ~22 words total (title, panel labels, and formulas).
* **Speaker Notes:** "Forget memorizing denominators for a second. Now move from the pond to a spam filter versus a cancer screening test. For spam, you care about Precision, because a false alarm deletes an important email. For medical screening, you care about Recall, because a missed patient is far worse than an extra follow-up test."

---

## What to Copy

* Translating formal definitions into a crisp, memorable paired contrast in the title.
* One metaphor shared by title and visual, with both panels drawn over the same underlying data.
* Compact formulas anchored directly under their diagram (spatial contiguity).
* Real-world analogies placed in Speaker Notes rather than cluttering the slide.

## What NOT to Copy

* The ML/statistics domain.
* The fishing-net metaphor: invent a crisp, domain-authentic visual for your own subject.
