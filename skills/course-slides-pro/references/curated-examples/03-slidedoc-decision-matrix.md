# Exemplar 03: Autonomous Decision Guide (Slidedoc + MECE Matrix)

* **Mode:** Mode B (Slidedoc — Designed to be read and studied without a presenter)
* **Principle Demonstrated:** Slidedoc Architecture (Nancy Duarte) + MECE Trade-Off Synthesis (Barbara Minto).
* **Layout Archetype:** `comparison-matrix`

---

## Before

* **Title:** SQL vs NoSQL Databases
* **Body:** Two dense 9-line paragraphs explaining the history, syntax, and features of relational databases first, followed by document databases.
* **Why it fails:** Impossible to scan during exam prep or architectural review; forces the reader to mentally extract comparison dimensions themselves.

---

## After

* **Action Title:** Default to SQL for integrity; choose NoSQL only for proven schema or scale needs
* **Visual Specification:** Clean 3-column table (max 4 rows, hairline horizontal dividers, no vertical borders) occupying 60% of the canvas, followed by a subtle bottom callout strip.

| Decision Axis | Relational (SQL) | Non-Relational (NoSQL) |
| :--- | :--- | :--- |
| **Data Model** | Normalized tables; enforced upfront schema | Documents, key-value, or wide-column; flexible schema |
| **Consistency** | Strong ACID transactions by default | Tunable; often eventual consistency across shards |
| **Scaling Path** | Vertical first; read replicas for throughput | Native horizontal sharding for massive write volume |
| **Best Fit** | Billing, inventory, multi-entity workflows | High-velocity logs, session stores, evolving catalogs |

* **Bottom Takeaway Strip:** **Practical Heuristic:** Start with PostgreSQL (which also supports JSONB). Introduce a dedicated NoSQL store only after profiling a concrete throughput or schema bottleneck.
* **Word Count:** ~95 words (title, table, and takeaway; inside the Mode B budget of 60–110 words, ~40% open whitespace).

---

## What to Copy

* Decision-oriented Action Title that already encodes the trade-off rule.
* MECE comparison rows (each row tests one orthogonal decision axis).
* Bottom heuristic strip that converts theory into an actionable decision.

## What NOT to Copy

* Database terminology.
* The 2-option shape (the matrix also works with 3 options).
* Mode B density on a Mode A live slide (for Mode A, cut rows and reduce each cell to 1–3 words until the slide fits 35 words).
