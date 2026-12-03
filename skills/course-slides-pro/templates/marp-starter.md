---
marp: true
theme: default
paginate: true
size: 16:9
# Starter only: change palette and layouts to fit each deck.
# The two-column layout uses <div> wrappers. If the columns collapse or tags show
# as text, enable raw HTML in your Marp tool (Marp CLI flag: --html).
# Font sizes respect the Mode A floors on a 1280x720 canvas (1px = 0.75pt).
style: |
  :root {
    --bg: #ffffff;
    --ink: #1a1f2b;
    --accent: #0f4c81;
    --soft: #f1f5f9;
  }
  section {
    background: var(--bg);
    color: var(--ink);
    font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
    padding: 56px 68px;
    font-size: 28px;
    line-height: 1.4;
  }
  h1 {
    font-size: 1.55em;
    line-height: 1.2;
    font-weight: 700;
    color: var(--ink);
    margin: 0 0 28px 0;
    border-left: 5px solid var(--accent);
    padding-left: 18px;
  }
  .split-60-40 {
    display: grid;
    grid-template-columns: 1.5fr 1fr;
    gap: 36px;
    align-items: center;
  }
  .dimmed { opacity: 0.22; }
  .takeaway {
    margin-top: 24px;
    padding: 14px 18px;
    background: var(--soft);
    border-left: 4px solid var(--accent);
  }
  pre {
    font-size: 1em;
  }
  table {
    width: 100%;
    border-collapse: collapse;
    font-size: 1em;
  }
  th, td {
    border: none;
    border-bottom: 1px solid #cbd5e1;
    padding: 10px 12px;
    text-align: left;
  }
  th { color: var(--accent); font-weight: 700; }
---

# Replace with the one claim this module will prove
**Course Name** — Instructor Name

<!--
Speaker Notes:
Open directly with the central problem students will be able to solve by the end of this module.
-->

---

# Replace with a full-sentence claim this slide proves

<div class="split-60-40">
<div>

```text
[ diagram, chart, or code ]
```

</div>
<div>

* **Key mechanism** in a few words
* **Direct consequence** in a few words

</div>
</div>

<div class="takeaway">
<strong>Takeaway:</strong> One heuristic the learner can apply immediately.
</div>

<!--
Speaker Notes:
Explain the mechanism conversationally without reading the on-screen labels verbatim.
-->
