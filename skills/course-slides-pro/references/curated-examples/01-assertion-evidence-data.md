# Exemplar 01: Quantitative Proof (Assertion-Evidence + Data-Ink)

* **Mode:** Mode A (Live Presentation)
* **Principle Demonstrated:** Assertion-Evidence (Michael Alley) + High Data-Ink Ratio (Edward Tufte) + Inline Labeling (Mayer's Spatial Contiguity).
* **Layout Archetype:** `full-visual`

---

## Before

* **Title:** Memory Latency Overview
* **Body:**
  * Computer memory is organized into a hierarchy with caches and RAM.
  * L1 cache is very small and very fast, taking around 1 nanosecond.
  * L3 cache is larger and shared across cores, taking around 15 nanoseconds.
  * Main RAM is much slower than cache, taking around 100 nanoseconds, which hurts performance when cache misses occur.
* **Why it fails:** Generic title; more than 50 words of prose competing with the speaker; no visual perception of the 100x magnitude gap.

---

## After

* **Action Title:** A single RAM fetch stalls the CPU roughly 100x longer than an L1 cache hit
* **Visual Specification:**
  * Minimalist horizontal bar chart (flat 2D, no gridlines, no y-axis box, no legend).
  * Bar 1 (muted neutral, length 1 unit): inline label `L1 Cache — ~1 ns`
  * Bar 2 (muted neutral, length 15 units): inline label `L3 Cache — ~15 ns`
  * Bar 3 (single strong accent color, length 100 units): inline label `Main RAM — ~100 ns`
  * One subtle annotation arrow pointing to Bar 3: `~300 wasted CPU cycles`
* **On-Screen Copy:** ~31 words total (title, bar labels, and annotation).
* **Speaker Notes:** "We often treat memory access as free when writing high-level code. Look at the physical gap on screen: if the data sits in L1, the CPU gets it almost immediately. Miss every cache and go to RAM, and the processor can sit idle for hundreds of cycles waiting for bytes to arrive. That single gap explains why data locality often beats clever micro-optimizations."

---

## What to Copy

* Quantitative assertion directly in the title.
* Muting baseline bars and reserving the accent color strictly for the focal data point.
* Inline labels directly next to bars instead of legends and axis clutter.

## What NOT to Copy

* The computer architecture domain or the specific color choices.
* Horizontal bar geometry when your data is a time series (use a line chart instead).
* The latency figures themselves: they are order-of-magnitude teaching values that vary by hardware.
