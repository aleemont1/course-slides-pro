---
theme: default
title: Course Module Title
transition: fade
mdc: true
---

# Replace with the one claim this module will prove

<p class="text-2xl">Course name and instructor name</p>

<!--
Speaker Notes:
Introduce the real-world problem before showing definitions or syntax.
-->

---
layout: default
---

# Only the top-K closest passages ever reach the prompt window

<div class="grid grid-cols-12 gap-8 mt-6 items-center">
  <div class="col-span-7">

```python {5-6}
# Example content: replace with your own
def retrieve(
    query: str, top_k: int = 4
) -> list[str]:
    vector = embed(query)
    return store.search(vector, top_k)
```

  </div>
  <div class="col-span-5 text-2xl space-y-4">
    <p><strong>Why it matters:</strong> smaller prompts cost less and drift less.</p>
    <p><strong>Risk:</strong> a tiny <code>top_k</code> misses evidence.</p>
  </div>
</div>

<style>
.slidev-code {
  font-size: 20px !important;
  line-height: 1.5 !important;
}
</style>

<!--
Speaker Notes:
Walk through lines 5 and 6 only. Explain how top_k trades latency and noise against missing evidence.
-->
