# Rubrics Talk — Slides Design

**Author:** Tanya Dixit (with Claude)
**Date:** 2026-05-31
**Talk date:** 2026-06-02 (2 days out)
**Companion to:** `2026-05-31-rubrics-talk-outline.md`

This spec covers *how* the slides get built. Content (script, story, citations) is locked in the outline — this doc deals only with engine, identity, layouts, components, and build order.

---

## Goals & constraints

- **14 slides** (outline maps to 1.1, 1.2, 2.1, 2.2, 3, 4.1–4.6, 5, 6, 7 — 6 slides in Section 4 per the body text, not 5)
- **20 min + 5 Q&A**, Sydney, in-person, projector + back row legibility
- **3 photographable slides** — anchor card (×3, one variant for close), reference cards (slide 6), principles checklist (slide 12)
- **Versionable**, exportable to PDF (for conference site) and PPTX (AV fallback)
- **No live deps** during the talk — no Three.js, no live network calls. Static SPA only.

## Architecture

### Repo layout

```
talks/2026-06-02-rubrics-talk/
├── slides.md                        # the deck (Slidev: --- separates slides)
├── components/
│   ├── AnchorCard.vue               # slides 4 + 14 (variant prop)
│   ├── ReferenceCards.vue           # slide 6 (8 agent cards, hero invoice 2×2)
│   ├── ContrastPlot.vue             # slide 11 (2D plot, stakes-as-area, contrast highlights)
│   ├── ProofPoint.vue               # slide 5 (one of three columns)
│   ├── PrinciplesChecklist.vue      # slide 12
│   └── JudgePromptCard.vue          # slide 3 (fake "rate 1–10" prompt mockup)
├── diagrams/
│   ├── invoice-pipeline.mmd         # slide 8 — Mermaid 9-stage pipeline
│   ├── verifiability-split.mmd      # slide 7 — Mermaid 2-layer split
│   ├── stakes-asymmetric.mmd        # slide 9 — Mermaid asymmetric verify flow
│   ├── nl2sql-flow.mmd              # slide 10 — Mermaid 2-layer + scorecard
│   └── agent-gym-arch.mmd           # slide 13 — Mermaid 3-layer architecture
├── public/
│   ├── logos/                       # GEPA, ReasoningBank, OpenAI, etc. (slide 1)
│   └── reasoningbank-fig13.svg      # mini chart from arXiv:2509.25140 Fig 13
├── package.json
├── netlify.toml                     # static SPA hosting
└── README.md                        # build/dev/export commands
```

### Tech stack

- **Slidev** `^0.49` — npm-installed in the talk dir; `node_modules/` gitignored
- **Theme:** `slidev-theme-the-unnamed` as base, overridden by `style.css` for our palette
- **Diagrams:** hand-coded SVG (Vue SFCs) for slides 6, 11; Mermaid (Slidev native) for slides 7, 8, 9, 10, 13
- **Fonts:** `JetBrains Mono` (display/code), `Inter` (body) — Slidev auto-loads from Google Fonts
- **Speaker notes:** Slidev's native `<!-- ... -->` blocks under each slide, populated verbatim from outline scripts

### Visual identity (locked from mockup B)

| Token | Hex | Use |
|---|---|---|
| `bg` | `#0d1117` | All slide backgrounds |
| `bg-elevated` | `#161b22` | Cards, mockup containers |
| `border` | `#21262d` / `#30363d` | Card borders, axis lines, dividers |
| `text` | `#c9d1d9` | Body |
| `text-muted` | `#6e7681` / `#8b949e` | Footers, axis labels, captions |
| `accent-green` | `#7ee787` | Default dot color, prompt prefix, principle tags |
| `accent-orange` | `#f0883e` | Hero highlights (Tanya's agent, anchor verb) |
| `accent-blue` | `#79c0ff` | Axis labels, verb highlights |

Faux-terminal chrome on each slide: `$ ` prompt prefix in green where appropriate, monospace section labels, dim `tanya@web-directions:~/ai-engineer` footer.

## Slide-by-slide map

Numbers below are slide indices in the final deck (1–14).

| # | Section | Layout | Custom asset / Mermaid |
|---|---|---|---|
| 1 | 1 Opening — "The new layer" | Grid of 4 logos with terminal chrome | `public/logos/` |
| 2 | 1 Opening — Hill-climbing | Centered inline SVG mountain + agent + flag | Inline SVG |
| 3 | 2 Thesis — Vague judge prompt | `<JudgePromptCard />` — faux LLM prompt mockup with red underline on "1–10" | Component |
| 4 | 2 Thesis — Anchor #1 | `<AnchorCard variant="thesis" />` | Component |
| 5 | 3 Evidence — 3 proof points | Three `<ProofPoint />` columns side-by-side | Inline mini SVG for ReasoningBank Fig 13 |
| 6 | 4A Framework reference | `<ReferenceCards />` — 8 agent cards, hero (invoice) 2×2 | Component (SVG/CSS) |
| 7 | 4B Axis 1 Verifiability | Slidev Mermaid block — 2-layer split flow | `verifiability-split.mmd` |
| 8 | 4B Axis 2 Horizon | Slidev Mermaid block — 9-stage invoice pipeline with per-stage rubric annotations | `invoice-pipeline.mmd` |
| 9 | 4B Axis 3 Stakes | Slidev Mermaid block — asymmetric verification flow + proxy-vs-business callout in sidebar | `stakes-asymmetric.mmd` |
| 10 | 4C NL2SQL | Slidev Mermaid block (top half) + HTML scorecard table (bottom half) | `nl2sql-flow.mmd` |
| 11 | 4D Contrasts ("cube returns") | `<ContrastPlot />` — 2D plot (verif × horizon), stakes = dot area, contrast trio (refund / coding / invoice) highlighted | Component (SVG) |
| 12 | 5 Principles checklist | `<PrinciplesChecklist />` — five-point list, very large type | Component |
| 13 | 6 Agent_gym | Slidev Mermaid block — 3-layer architecture + constitution artifacts | `agent-gym-arch.mmd` |
| 14 | 7 Close — Anchor #2 | `<AnchorCard variant="closing" />` — anchor card with checklist sidebar | Component |

### Reusable components — interfaces

```ts
// AnchorCard.vue
props: { variant: 'thesis' | 'closing' }
// 'thesis' = anchor phrase only; 'closing' = anchor + 5-point checklist sidebar

// ReferenceCards.vue
// No props — static. Card data lives inline in component.
// Hero card (invoice) takes grid-column: span 2 / grid-row: span 2.

// ContrastPlot.vue
props: { highlightSet: 'all' | 'contrasts' }
// 'contrasts' dims non-contrast dots and emphasizes refund / coding / invoice

// ProofPoint.vue
props: { source: 'openai' | 'reasoningbank' | 'princeton', title, stat, oneLiner, citation }

// PrinciplesChecklist.vue
// No props — static. Five principles inline.

// JudgePromptCard.vue
// No props — static. The "rate 1–10" mockup with red underline.
```

### Component design notes

**`ReferenceCards`** (slide 6) — most critical:
- 8 cards in a 4-column grid. Hero card (invoice) occupies a 2×2 cell in the grid.
- Each non-hero card has: emoji icon, agent name, archetype line (e.g. "subjective · low-stakes"), three axis bars (verif/horiz/stakes with `bar-fill` widths), one principle tag (e.g. "→ deterministic-first").
- Hero card has: bigger icon, larger name in orange, archetype line in orange-bordered box, three bars with numeric chips ("split", "9 stages", "audit-grade"), full list of all five principles.
- Card data lives inline in the component — small data table at the top of the SFC.

**`ContrastPlot`** (slide 11):
- 2D scatter: verifiability (x) × horizon (y), `[0,1]² → viewBox(60, 360) → (660, 40)`.
- Subtle quadrant tinting (4 background rects, `#161b22` @ 0.4 opacity) with italic corner labels: "fuzzy + slow", "checkable + slow", "fuzzy + fast", "checkable + fast".
- Dots: stakes encoded as area via `r = sqrt(stakes * 800 + 30) / sqrt(π)` (≈ r = 3.1–16.3).
- `highlightSet="contrasts"` dims all dots to opacity 0.25 except support-refund / coding / invoice, which get glowing orange halos and callout labels with "rubric-shape" sparklines.

**Diagram styling for Mermaid blocks:** all `.mmd` files use a custom Mermaid theme matching the palette. Theme config lives in `slides.md` header:

```yaml
mermaid:
  theme: base
  themeVariables:
    primaryColor: '#161b22'
    primaryTextColor: '#c9d1d9'
    primaryBorderColor: '#30363d'
    lineColor: '#7ee787'
    secondaryColor: '#21262d'
    background: '#0d1117'
```

## Speaker notes

Outline scripts copy-pasted verbatim into `<!-- ... -->` under each slide. Slidev presenter mode shows them next to a timer. The minute-marker for each slide (e.g. "0:00–2:00") goes in the first line of each notes block as a `# 0:00 — slide title` so the presenter view shows it prominently.

## Build order (T-2 days)

Priority queue. Higher priority blocks lower-priority work because the visual identity needs to settle before downstream slides crystallize.

1. **Scaffold** — `npm init slidev@latest`, theme + palette setup, `slides.md` with 14 placeholder slides + section dividers. **~30 min.**
2. **AnchorCard component** — variants thesis + closing. Used on slides 4 + 14. Sets the typographic tone. **~30 min.**
3. **ReferenceCards component** — slide 6. The hardest custom asset; lock it before everything around it. **~90 min.**
4. **ContrastPlot component** — slide 11. Builds on the palette established in 3. **~60 min.**
5. **ProofPoint + PrinciplesChecklist + JudgePromptCard** — slides 5, 12, 3. Straightforward CSS. **~60 min total.**
6. **All 5 Mermaid diagrams** — slides 7, 8, 9, 10, 13. Mermaid is fast; the only nuance is the dark theme. **~60 min total.**
7. **Section 1 slides (logos, mountain)** — slides 1, 2. Inline SVG mountain + Unsplash-or-grab logos. **~30 min.**
8. **Speaker notes pass** — paste verbatim from outline. **~20 min.**
9. **Rehearsal export** — `slidev export` to PDF, scan every slide at 100% zoom. **~30 min.**

Total estimate: ~6.5 hours. With talk in 2 days that's feasible if started today.

## Export & deliverables

- `npm run export` → `slides-export.pdf` (deliverable for conference site)
- `npm run export -- --format pptx` → `slides.pptx` (AV-room fallback)
- `npm run build` → `dist/` (static SPA for hosting; deploy via Netlify if needed)
- `slides.md` + components committed to repo

## Non-goals

- No Three.js / WebGL — too fragile mid-talk
- No live data fetches — everything static at build time
- No animations beyond Slidev's built-in slide transitions (no per-element fade-ins; she's gesturing live)
- No theme system / multi-tenancy — this is one talk, not a template
- No tests — visual review is the test

## Open questions deferred to implementation

- Exact dot positions on `ContrastPlot` (current mockup coordinates are placeholder, refine on first render)
- Whether the hill-climbing mountain (slide 2) is hand-coded SVG or sourced (lean: hand-coded, ~15 lines)
- Whether to include a hidden Q&A slide with the ReasoningBank Figure 13 zoom for the anticipated pushback question

## Out of scope

- The outline itself (`2026-05-31-rubrics-talk-outline.md`) is the source of truth for content and is not modified by this work
- Conference speaker bio / abstract — handled separately by Tanya
