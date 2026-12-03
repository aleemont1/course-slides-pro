# course-slides-pro

A Claude Code plugin with one skill for designing, auditing, and refactoring **professional course presentations** and **autonomous study slidedocs**.

Instead of generating walls of bullet points, the skill applies established instructional design principles:

- **Assertion-Evidence Approach** (Michael Alley)
- **Cognitive Theory of Multimedia Learning** (Richard E. Mayer)
- **Progressive Disclosure** (David J. Malan, Harvard CS50)
- **Data-Ink Ratio and Zero Chartjunk** (Edward Tufte)
- **Glance Test and Slidedocs** (Nancy Duarte)
- **Visual Restraint and Whitespace** (Garr Reynolds)
- **Action Titles and MECE Structure** (Barbara Minto)

Plugin files are written in English. Generated slides, storyboards, and speaker notes follow the language of your request.

## Installation

### Try it locally (no install)

From the folder that contains your clone:

```bash
claude --plugin-dir ./course-slides-pro
```

### Install from GitHub

After the repository is pushed, run inside Claude Code (2.1.275 or later):

```text
/plugin install course-slides-pro --marketplace aleemont1/course-slides-pro
```

On earlier versions, add the marketplace first:

```text
/plugin marketplace add aleemont1/course-slides-pro
/plugin install course-slides-pro@course-slides-pro
```

### Copy the skill only

Copy `skills/course-slides-pro/` into `~/.claude/skills/` (all your projects) or `.claude/skills/` (one project).

## Usage

The skill activates when you ask for slides, a lecture deck, a training module, or a slidedoc. You can also call it explicitly as `/course-slides-pro:course-slides-pro` (`/course-slides-pro` if you copied the skill only).

Example requests:

```text
Create a 20-minute live lecture on HTTP caching for second-year students.
```

```text
Audit this deck. Most slides are titled "Overview" and carry seven bullets each.
```

```text
Turn these notes into a self-study slidedoc comparing REST and gRPC, then export it to Marp.
```

### Two modes

| Mode | Use | Words per slide | Narrative lives in |
| :--- | :--- | :--- | :--- |
| **A: Live Presentation** | Projected behind a speaker | At most 35 | Speaker notes |
| **B: Slidedoc** | Read without a presenter | 60–110, at least 35% whitespace | The slide itself |

### Two-step workflow

1. **Assertion Storyboard:** titles only, so you can check the narrative before any slide is designed.
2. **Slide-by-slide specification:** layout, evidence, on-screen copy, and notes, with optional export to Marp, Slidev, Reveal.js, Beamer, or `python-pptx`.

A storyboard for the first request might start like this:

```text
1. [Hook]    Every repeated download of an unchanged file wastes the user's time
2. [Concept] A cache answers from a stored copy while that copy is still fresh
3. [Proof]   A revalidation request transfers headers instead of the whole body
```

## Repository Structure

```text
course-slides-pro/
├── .claude-plugin/
│   ├── plugin.json                        # Plugin manifest
│   └── marketplace.json                   # Lets users install straight from this repository
├── README.md                              # Documentation and installation guide
├── LICENSE                                # MIT License
├── CLAUDE_BUILD_PROMPT.md                 # Reusable prompt to extend or customize this plugin
└── skills/
    └── course-slides-pro/
        ├── SKILL.md                       # Lightweight router, two-step workflow, avoid-list, audit
        ├── references/
        │   ├── 01-pedagogy-rules.md       # Cognitive science and Live vs. Slidedoc rules
        │   ├── 02-layout-archetypes.md    # 10 abstract layout archetypes
        │   ├── 03-anti-patterns.md        # 7 annotated failure modes with fixes
        │   └── curated-examples/
        │       ├── index.md               # Semantic routing index for selective loading
        │       ├── 01-assertion-evidence-data.md
        │       ├── 02-progressive-disclosure.md
        │       ├── 03-slidedoc-decision-matrix.md
        │       ├── 04-conceptual-metaphor.md
        │       └── 05-narrative-arc-pitch.md
        └── templates/
            ├── marp-starter.md            # Marp starter (uses raw HTML for columns)
            └── slidev-starter.md          # Slidev starter
```

## Anti-Overfitting Design

Slide skills tend to fail in one of two ways: vague advice ("make it clean and engaging") or rigid templates that make every deck look identical. This plugin counters both:

1. **Selective loading:** `SKILL.md` stays short and routes the agent to only the reference files the current task needs, and to at most two exemplars.
2. **Abstract layout archetypes:** `02-layout-archetypes.md` describes structure independently of color, theme, or domain, and forbids more than two consecutive slides with the same layout (a progressive-build sequence counts once).
3. **Annotated exemplars:** every file in `curated-examples/` has `Before`, `After`, `What to Copy`, and `What NOT to Copy`, separating transferable reasoning from surface style.

The files in `templates/` are rendering starters, loaded only when you ask for Marp or Slidev output. Change their palette and layouts to fit each deck. If the Marp columns collapse or tags show as text, enable raw HTML in your Marp tool (Marp CLI flag: `--html`).

## Customizing with Your Own Slides

Section 3 of the prompt in `CLAUDE_BUILD_PROMPT.md` explains how to audit your existing decks and turn them into anonymized `Before`/`After` exemplars.

## Development

```bash
claude plugin validate .claude-plugin/plugin.json --strict
claude plugin validate .claude-plugin/marketplace.json --strict
claude plugin validate skills --strict
```

## License

MIT. See [LICENSE](LICENSE).
