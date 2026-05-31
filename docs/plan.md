# Rubrics Talk Slides Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a 14-slide Slidev deck for Tanya's Web Directions AI Engineer talk "Evaluation Precedes Evolution" (2026-06-02), with dev-terminal aesthetic and the visual centerpieces locked in the design spec.

**Architecture:** Slidev project under `talks/2026-06-02-rubrics-talk/`. Six Vue SFC components handle bespoke layouts (AnchorCard, ReferenceCards, ContrastPlot, ProofPoint, PrinciplesChecklist, JudgePromptCard); five Mermaid `.mmd` files handle the flow/pipeline/architecture diagrams. One `style.css` with the dev-terminal palette is applied via a `<style>` tag in `slides.md`. Speaker notes are Slidev's native `<!-- ... -->` blocks under each slide.

**Tech Stack:** Slidev `^0.49`, Vue 3 SFC, Mermaid (via Slidev), JetBrains Mono + Inter (via Slidev's font loader).

**Companion docs:**
- Spec: `docs/superpowers/specs/2026-05-31-rubrics-talk-slides-design.md`
- Outline (content source of truth): `docs/superpowers/specs/2026-05-31-rubrics-talk-outline.md`

**Verification model:** This project has no automated test suite — visual review in the Slidev dev server IS the test. Each task ends with a clear "**Verify:**" step describing what should appear on screen at `http://localhost:12445/N` (where N is the slide number). The user (or reviewing agent) checks each slide against the description. The repo is not a git repo, so there are NO `git commit` steps.

**Slide numbering:** This plan uses 1-indexed slide numbers matching the spec's "Slide-by-slide map" table. Slide N is reached at `http://localhost:12445/N`.

---

## Task 1: Scaffold Slidev project

**Files:**
- Create: `talks/2026-06-02-rubrics-talk/package.json`
- Create: `talks/2026-06-02-rubrics-talk/slides.md`
- Create: `talks/2026-06-02-rubrics-talk/style.css`
- Create: `talks/2026-06-02-rubrics-talk/.gitignore`
- Create: `talks/2026-06-02-rubrics-talk/README.md`

- [ ] **Step 1: Create the talk directory**

```bash
mkdir -p /home/user/research_papers_blogs/talks/2026-06-02-rubrics-talk
cd /home/user/research_papers_blogs/talks/2026-06-02-rubrics-talk
```

- [ ] **Step 2: Write `package.json`**

```json
{
  "name": "rubrics-talk-2026",
  "private": true,
  "scripts": {
    "dev": "slidev --open",
    "build": "slidev build",
    "export": "slidev export",
    "export:pptx": "slidev export --format pptx"
  },
  "dependencies": {
    "@slidev/cli": "^0.49.0",
    "@slidev/theme-default": "^0.25.0",
    "vue": "^3.4.0"
  }
}
```

- [ ] **Step 3: Install dependencies**

Run: `cd /home/user/research_papers_blogs/talks/2026-06-02-rubrics-talk && npm install`
Expected: ~30s, ends with "added N packages". No fatal errors. If `slidev-theme-the-unnamed` install fails or stalls, fall back to `@slidev/theme-default` (already in deps) — it's neutral and our `style.css` overrides it anyway.

- [ ] **Step 4: Write `.gitignore`**

```
node_modules
dist
.DS_Store
*.log
```

- [ ] **Step 5: Write `style.css`** (the dev-terminal palette, applied to all slides)

```css
:root {
  --bg: #0d1117;
  --bg-elevated: #161b22;
  --border: #21262d;
  --border-strong: #30363d;
  --text: #c9d1d9;
  --text-muted: #8b949e;
  --text-faint: #6e7681;
  --accent-green: #7ee787;
  --accent-orange: #f0883e;
  --accent-blue: #79c0ff;
  --font-mono: 'JetBrains Mono', 'Menlo', 'Consolas', monospace;
  --font-sans: 'Inter', system-ui, sans-serif;
}

.slidev-page {
  background: var(--bg) !important;
  color: var(--text);
  font-family: var(--font-mono);
}

.slidev-layout {
  background: var(--bg) !important;
  color: var(--text);
  font-family: var(--font-mono);
}

.slidev-layout h1, .slidev-layout h2, .slidev-layout h3 {
  color: var(--text);
  font-family: var(--font-mono);
}

.slidev-layout code {
  font-family: var(--font-mono);
}

.terminal-prompt {
  color: var(--accent-green);
}
.terminal-footer {
  position: absolute;
  bottom: 16px;
  left: 24px;
  font-size: 10px;
  color: var(--text-faint);
  font-family: var(--font-mono);
}
```

- [ ] **Step 6: Write `slides.md` (placeholders for all 14 slides)**

```markdown
---
theme: default
title: Evaluation Precedes Evolution
info: |
  Web Directions AI Engineer, Sydney — 2026-06-02
  Tanya Dixit
fonts:
  mono: 'JetBrains Mono'
  sans: 'Inter'
mermaid:
  theme: base
  themeVariables:
    primaryColor: '#161b22'
    primaryTextColor: '#c9d1d9'
    primaryBorderColor: '#30363d'
    lineColor: '#7ee787'
    secondaryColor: '#21262d'
    background: '#0d1117'
    fontFamily: 'JetBrains Mono, monospace'
class: text-white
highlighter: shiki
lineNumbers: false
drawings:
  persist: false
transition: fade
---

<style>
@import './style.css';
</style>

# Slide 1 — Opening (the new layer)
PLACEHOLDER

<!--
# 0:00 — Opening (the new layer)
[script paste pending]
-->

---

# Slide 2 — Hill-climbing on a judge
PLACEHOLDER

---

# Slide 3 — Vague judge prompt
PLACEHOLDER

---

# Slide 4 — Anchor card (thesis)
PLACEHOLDER

---

# Slide 5 — Three proof points
PLACEHOLDER

---

# Slide 6 — Reference cards (framework)
PLACEHOLDER

---

# Slide 7 — Axis 1: Verifiability
PLACEHOLDER

---

# Slide 8 — Axis 2: Horizon
PLACEHOLDER

---

# Slide 9 — Axis 3: Stakes
PLACEHOLDER

---

# Slide 10 — NL2SQL
PLACEHOLDER

---

# Slide 11 — Contrasts (cube returns)
PLACEHOLDER

---

# Slide 12 — Principles checklist
PLACEHOLDER

---

# Slide 13 — Agent_gym architecture
PLACEHOLDER

---

# Slide 14 — Close (anchor + sidebar)
PLACEHOLDER
```

- [ ] **Step 7: Write `README.md`**

```markdown
# Rubrics Talk — 2026-06-02

Slidev deck for Tanya's Web Directions AI Engineer talk: *Evaluation Precedes Evolution*.

## Commands

- `npm install` — first-time setup
- `npm run dev` — local preview at http://localhost:12445
- `npm run export` — PDF for conference site
- `npm run export:pptx` — PPTX fallback for AV
- `npm run build` — static SPA in `dist/`

## Source of truth

Content: `../../docs/superpowers/specs/2026-05-31-rubrics-talk-outline.md`
Visual design: `../../docs/superpowers/specs/2026-05-31-rubrics-talk-slides-design.md`
```

- [ ] **Step 8: Verify the dev server starts**

Run: `cd /home/user/research_papers_blogs/talks/2026-06-02-rubrics-talk && npm run dev -- --open false`
(Use `--open false` so it doesn't try to spawn a browser on a headless host.)

Expected: Slidev prints `> Slidev v0.49.x` and `> dashboard: http://localhost:12445/`. Leave it running in a background shell.

**Verify:** Open `http://localhost:12445/` — slide 1 shows "Slide 1 — Opening (the new layer) — PLACEHOLDER" on the dark background, JetBrains Mono font. Press `→` to navigate; all 14 slides reachable, each showing its placeholder title. Stop the server (`Ctrl+C` or `TaskStop` on its background ID) before next task.

---

## Task 2: AnchorCard component (slides 4 & 14)

**Files:**
- Create: `talks/2026-06-02-rubrics-talk/components/AnchorCard.vue`
- Modify: `talks/2026-06-02-rubrics-talk/slides.md` (replace slides 4 and 14 placeholder content)

The anchor card is the deck's typographic anchor — it appears at minute 4 (thesis) and minute 19 (close, with a checklist sidebar). It sets the tone for the whole deck, so build it first after the scaffold.

- [ ] **Step 1: Create `components/AnchorCard.vue`**

```vue
<script setup lang="ts">
defineProps<{ variant?: 'thesis' | 'closing' }>()
</script>

<template>
  <div class="anchor-root">
    <div class="anchor-content">
      <div class="prompt">$ rubrics --evaluate</div>
      <div class="anchor">
        <span class="key">evaluation</span>
        <span class="verb">precedes</span>
        <span class="key">evolution</span><span class="cursor"></span>
      </div>
    </div>

    <aside v-if="variant === 'closing'" class="sidebar">
      <div class="sidebar-title">Rubric checklist</div>
      <ol>
        <li>Deterministic checks before semantic ones</li>
        <li>Score failures explicitly</li>
        <li>Multi-dimensional, tied to business metrics</li>
        <li>Version the rubric itself</li>
        <li>Keep it cheap</li>
      </ol>
    </aside>

    <div class="footer">tanya@web-directions:~/ai-engineer</div>
  </div>
</template>

<style scoped>
.anchor-root {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 48px;
  width: 100%;
  height: 100%;
  background: var(--bg);
  color: var(--text);
  font-family: var(--font-mono);
  padding: 48px;
  box-sizing: border-box;
  position: relative;
}
.anchor-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 28px;
}
.prompt {
  color: var(--accent-green);
  font-size: 18px;
}
.anchor {
  font-size: 56px;
  font-weight: 600;
  letter-spacing: -0.5px;
  display: flex;
  gap: 14px;
  align-items: baseline;
}
.anchor .key { color: var(--accent-orange); }
.anchor .verb { color: var(--accent-blue); }
.cursor {
  display: inline-block;
  width: 18px;
  height: 48px;
  background: var(--text);
  vertical-align: middle;
  animation: blink 1s infinite;
}
@keyframes blink { 50% { opacity: 0; } }
.sidebar {
  background: var(--bg-elevated);
  border: 1px solid var(--border);
  border-radius: 8px;
  padding: 24px 28px;
  max-width: 360px;
  font-size: 15px;
  color: var(--text);
}
.sidebar-title {
  color: var(--accent-green);
  font-size: 12px;
  text-transform: uppercase;
  letter-spacing: 2px;
  margin-bottom: 14px;
}
.sidebar ol {
  margin: 0;
  padding-left: 20px;
  line-height: 1.6;
}
.sidebar ol li {
  margin-bottom: 8px;
}
.footer {
  position: absolute;
  bottom: 18px;
  left: 24px;
  font-size: 10px;
  color: var(--text-faint);
}
</style>
```

- [ ] **Step 2: Wire AnchorCard into slides 4 and 14 in `slides.md`**

Replace the slide 4 block (`# Slide 4 — Anchor card (thesis)` + `PLACEHOLDER`) with:

```markdown
---
layout: none
---

<AnchorCard variant="thesis" />

<!--
# 4:00 — Anchor card (thesis): "Evaluation Precedes Evolution"
Click to this slide right after the "more confidently wrong" line.
Beat. Read aloud: "Evaluation precedes evolution. Before you build the loop, build the rubric."
-->
```

Replace the slide 14 block with:

```markdown
---
layout: none
---

<AnchorCard variant="closing" />

<!--
# 18:30 — Close (bookend): "Evaluation Precedes Evolution"
"If you take one thing from this: your agent is climbing whatever you point it at. Make sure you're pointing it at something worth climbing.
Evaluation precedes evolution. Build the rubric first. The agent will follow.
I'm Tanya. Slides will be on the conference site. Find me in the hallway and tell me about your rubrics. Q&A?"
-->
```

- [ ] **Step 3: Start the dev server in the background**

Run (background): `cd /home/user/research_papers_blogs/talks/2026-06-02-rubrics-talk && npm run dev -- --open false`

- [ ] **Step 4: Verify slide 4 (thesis variant)**

Open `http://localhost:12445/4`. Expected:
- Dark background `#0d1117`
- `$ rubrics --evaluate` prompt at top in green
- Three-word anchor in giant mono: "**evaluation** precedes **evolution**" — first/third words orange (`#f0883e`), middle word blue (`#79c0ff`), blinking cursor after "evolution"
- Faint footer `tanya@web-directions:~/ai-engineer` bottom-left
- No sidebar visible

- [ ] **Step 5: Verify slide 14 (closing variant)**

Open `http://localhost:12445/14`. Expected: same as slide 4 PLUS a sidebar to the right of the anchor showing the 5-point checklist in a bordered box, "RUBRIC CHECKLIST" in green uppercase title above the numbered list.

Stop the dev server before proceeding.

---

## Task 3: ReferenceCards component (slide 6 — the centerpiece)

**Files:**
- Create: `talks/2026-06-02-rubrics-talk/components/ReferenceCards.vue`
- Modify: `talks/2026-06-02-rubrics-talk/slides.md` (slide 6)

This is THE framework reveal. 8 agent cards in a grid; hero (invoice processing) occupies a 2×2 cell and lists all 5 principles. Other 7 cards each have icon + name + archetype + 3 bars + dominant principle.

- [ ] **Step 1: Create `components/ReferenceCards.vue`**

```vue
<script setup lang="ts">
type Card = {
  icon: string
  name: string
  archetype: string
  verif: number  // 0-100
  horiz: number
  stakes: number
  principle: string
}

const cards: Card[] = [
  { icon: '📝', name: 'marketing copy',       archetype: 'subjective · low-stakes',     verif: 5,  horiz: 15, stakes: 25, principle: 'vibes-rubric is fine' },
  { icon: '🔍', name: 'nl2sql',               archetype: 'checkable · low-stakes',      verif: 88, horiz: 8,  stakes: 30, principle: 'deterministic-first' },
  { icon: '🔎', name: 'RAG + judge',          archetype: 'judgment · fast · recoverable', verif: 18, horiz: 20, stakes: 45, principle: 'score by category' },
  { icon: '🎙️', name: 'voice agent',          archetype: 'real-time · multi-turn',      verif: 30, horiz: 50, stakes: 58, principle: 'score failures explicitly' },
  { icon: '💸', name: 'support refund',       archetype: 'asymmetric stakes',           verif: 50, horiz: 35, stakes: 68, principle: 'asymmetric verification' },
  { icon: '🔬', name: 'autonomous research',  archetype: 'multi-day · no ground truth', verif: 10, horiz: 94, stakes: 50, principle: 'multi-dimensional' },
  { icon: '💻', name: 'coding agent',         archetype: 'long · checkable in pieces',  verif: 62, horiz: 72, stakes: 62, principle: 'per-stage rubrics' },
]

const hero = { icon: '🧾', name: 'invoice processing', archetype: "today's deep dive · regulated finance", verif: 60, horiz: 75, stakes: 88, badges: { verif: 'split', horiz: '9 stages', stakes: 'audit-grade' }, principles: ['deterministic-first', 'named failure modes', 'multi-dimensional', 'versioned rubric', 'asymmetric verification'] }
</script>

<template>
  <div class="cards-root">
    <div class="card-grid">
      <!-- Hero card occupies 2x2 grid cell -->
      <article class="card hero">
        <header class="card-header">
          <span class="icon">{{ hero.icon }}</span>
          <span class="name">★ {{ hero.name }}</span>
        </header>
        <div class="archetype">{{ hero.archetype }}</div>
        <div class="bars">
          <div class="bar-row">
            <span class="bar-label">verif</span>
            <div class="bar-track"><div class="bar-fill" :style="{ width: hero.verif + '%' }"></div></div>
            <span class="bar-badge">{{ hero.badges.verif }}</span>
          </div>
          <div class="bar-row">
            <span class="bar-label">horiz</span>
            <div class="bar-track"><div class="bar-fill" :style="{ width: hero.horiz + '%' }"></div></div>
            <span class="bar-badge">{{ hero.badges.horiz }}</span>
          </div>
          <div class="bar-row">
            <span class="bar-label">stakes</span>
            <div class="bar-track"><div class="bar-fill" :style="{ width: hero.stakes + '%' }"></div></div>
            <span class="bar-badge">{{ hero.badges.stakes }}</span>
          </div>
        </div>
        <div class="principles-heading">All five principles fire:</div>
        <ul class="principles-list">
          <li v-for="p in hero.principles" :key="p">{{ p }}</li>
        </ul>
      </article>

      <!-- 7 small cards -->
      <article v-for="c in cards" :key="c.name" class="card">
        <header class="card-header">
          <span class="icon">{{ c.icon }}</span>
          <span class="name">{{ c.name }}</span>
        </header>
        <div class="archetype">{{ c.archetype }}</div>
        <div class="bars">
          <div class="bar-row"><span class="bar-label">verif</span><div class="bar-track"><div class="bar-fill" :style="{ width: c.verif + '%' }"></div></div></div>
          <div class="bar-row"><span class="bar-label">horiz</span><div class="bar-track"><div class="bar-fill" :style="{ width: c.horiz + '%' }"></div></div></div>
          <div class="bar-row"><span class="bar-label">stakes</span><div class="bar-track"><div class="bar-fill" :style="{ width: c.stakes + '%' }"></div></div></div>
        </div>
        <div class="principle">→ {{ c.principle }}</div>
      </article>
    </div>
    <div class="caption">$ rubrics --grid agents/* --highlight invoice</div>
  </div>
</template>

<style scoped>
.cards-root {
  width: 100%;
  height: 100%;
  background: var(--bg);
  padding: 32px 40px;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  gap: 16px;
  font-family: var(--font-mono);
  color: var(--text);
}
.card-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  grid-template-rows: repeat(2, 1fr);
  gap: 12px;
  flex: 1;
}
.card {
  background: var(--bg-elevated);
  border: 1px solid var(--border);
  border-radius: 8px;
  padding: 14px;
  display: flex;
  flex-direction: column;
  gap: 8px;
  font-size: 10px;
}
.card.hero {
  grid-column: span 2;
  grid-row: span 2;
  background: linear-gradient(135deg, rgba(240,136,62,0.12) 0%, rgba(240,136,62,0.04) 100%);
  border: 1.5px solid var(--accent-orange);
  box-shadow: 0 0 16px rgba(240,136,62,0.2);
  padding: 20px 24px;
}
.card-header {
  display: flex;
  align-items: center;
  gap: 10px;
}
.icon { font-size: 22px; }
.hero .icon { font-size: 40px; }
.name { font-size: 12px; font-weight: 600; color: var(--text); }
.hero .name { font-size: 20px; color: var(--accent-orange); }
.archetype {
  font-size: 9.5px;
  color: var(--text-muted);
  text-transform: uppercase;
  letter-spacing: 0.8px;
  border-left: 2px solid var(--border-strong);
  padding-left: 8px;
}
.hero .archetype {
  font-size: 11px;
  color: var(--accent-orange);
  border-left-color: var(--accent-orange);
}
.bars {
  display: flex;
  flex-direction: column;
  gap: 5px;
}
.bar-row {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 9.5px;
}
.bar-label { color: var(--text-faint); width: 36px; }
.hero .bar-label { color: var(--text-muted); }
.bar-track {
  flex: 1;
  height: 5px;
  background: var(--border);
  border-radius: 3px;
  overflow: hidden;
}
.bar-fill {
  height: 100%;
  background: var(--accent-green);
  border-radius: 3px;
}
.hero .bar-fill { background: var(--accent-orange); }
.bar-badge { color: var(--accent-orange); font-size: 9.5px; }
.principle {
  color: var(--accent-green);
  font-size: 9.5px;
  border-top: 1px dashed var(--border);
  padding-top: 6px;
  margin-top: auto;
}
.principles-heading {
  color: var(--accent-orange);
  font-size: 11px;
  margin-top: 6px;
}
.principles-list {
  list-style: none;
  padding: 0;
  margin: 0;
}
.principles-list li {
  font-size: 11px;
  color: var(--text);
  padding-left: 16px;
  position: relative;
  margin-bottom: 4px;
}
.principles-list li::before {
  content: '→';
  position: absolute;
  left: 0;
  color: var(--accent-orange);
}
.caption {
  font-size: 11px;
  color: var(--text-faint);
  text-align: center;
}
</style>
```

- [ ] **Step 2: Wire into slide 6 in `slides.md`**

Replace the slide 6 block with:

```markdown
---
layout: none
---

<ReferenceCards />

<!--
# 6:00 — Reference cards (framework reveal)
"Here's the claim. Every agent task lives somewhere in a three-axis space. Where it lives tells you what shape the rubric has to be.
Three axes. Verifiability — can you check correctness without a human? Horizon — how many steps before you can score anything? Stakes — what happens when the agent is wrong: recoverable, expensive, or unfixable?
Every agent has coordinates. Most rubrics ignore at least two of them.
Take twenty seconds. Find your agent on this grid."
[DELIBERATE 20-SECOND PAUSE — do not fill the silence.]
-->
```

- [ ] **Step 3: Start dev server**

Run (background): `cd /home/user/research_papers_blogs/talks/2026-06-02-rubrics-talk && npm run dev -- --open false`

- [ ] **Step 4: Verify slide 6**

Open `http://localhost:12445/6`. Expected:
- 4-column × 2-row grid of cards
- Top-left 2×2 cell: HERO card with 🧾 icon, orange "★ invoice processing" heading, orange-bordered archetype line, three orange bars (60%, 75%, 88% widths) with badge chips ("split", "9 stages", "audit-grade"), "All five principles fire:" heading, list of 5 arrows
- 7 other cards in the remaining cells: each with emoji icon, name, gray-italic archetype, three green bars, green dashed-top principle line
- Card data matches the table in the component file (marketing 5/15/25, nl2sql 88/8/30, etc.)
- Hero card has a soft orange glow / box-shadow
- Caption at bottom: `$ rubrics --grid agents/* --highlight invoice`

Stop dev server.

---

## Task 4: ContrastPlot component (slide 11)

**Files:**
- Create: `talks/2026-06-02-rubrics-talk/components/ContrastPlot.vue`
- Modify: `talks/2026-06-02-rubrics-talk/slides.md` (slide 11)

2D scatter: verifiability (x) × horizon (y); stakes encoded as dot area. Three contrast dots glow (refund / coding / invoice); others dimmed.

- [ ] **Step 1: Create `components/ContrastPlot.vue`**

```vue
<script setup lang="ts">
type Dot = { name: string; verif: number; horiz: number; stakes: number; highlight?: boolean }

// verif, horiz, stakes all in [0,1]
const dots: Dot[] = [
  { name: 'marketing copy',       verif: 0.05, horiz: 0.15, stakes: 0.25 },
  { name: 'nl2sql',               verif: 0.88, horiz: 0.08, stakes: 0.30 },
  { name: 'RAG + judge',          verif: 0.18, horiz: 0.20, stakes: 0.45 },
  { name: 'voice agent',          verif: 0.30, horiz: 0.50, stakes: 0.58 },
  { name: 'autonomous research',  verif: 0.10, horiz: 0.95, stakes: 0.50 },
  { name: 'support refund',       verif: 0.50, horiz: 0.35, stakes: 0.68, highlight: true },
  { name: 'coding agent',         verif: 0.62, horiz: 0.72, stakes: 0.62, highlight: true },
  { name: 'invoice processing',   verif: 0.60, horiz: 0.75, stakes: 0.88, highlight: true },
]

// Plot area: x ∈ [60, 660], y ∈ [40, 360]  (note: SVG y inverted)
const W = 720, H = 460
const X0 = 60, X1 = 660, Y0 = 360, Y1 = 40

function sx(verif: number) { return X0 + verif * (X1 - X0) }
function sy(horiz: number) { return Y0 - horiz * (Y0 - Y1) }
// area encodes stakes: area = 30 + stakes * 800 → r = sqrt(area / π)
function radius(stakes: number) { return Math.sqrt((30 + stakes * 800) / Math.PI) }
</script>

<template>
  <div class="plot-root">
    <svg :viewBox="`0 0 ${W} ${H}`" preserveAspectRatio="xMidYMid meet">
      <!-- Quadrant tints -->
      <rect :x="X0" :y="Y1" :width="(X1-X0)/2" :height="(Y0-Y1)/2" fill="#161b22" opacity="0.4" rx="4"/>
      <rect :x="X0 + (X1-X0)/2" :y="Y1" :width="(X1-X0)/2" :height="(Y0-Y1)/2" fill="#161b22" opacity="0.4" rx="4"/>
      <rect :x="X0" :y="Y1 + (Y0-Y1)/2" :width="(X1-X0)/2" :height="(Y0-Y1)/2" fill="#161b22" opacity="0.4" rx="4"/>
      <rect :x="X0 + (X1-X0)/2" :y="Y1 + (Y0-Y1)/2" :width="(X1-X0)/2" :height="(Y0-Y1)/2" fill="#161b22" opacity="0.4" rx="4"/>

      <!-- Quadrant corner labels -->
      <text class="q-label" :x="X0 + 12" :y="Y1 + 16">fuzzy + slow</text>
      <text class="q-label" :x="X1 - 12" :y="Y1 + 16" text-anchor="end">checkable + slow</text>
      <text class="q-label" :x="X0 + 12" :y="Y0 - 6">fuzzy + fast</text>
      <text class="q-label" :x="X1 - 12" :y="Y0 - 6" text-anchor="end">checkable + fast</text>

      <!-- Axes -->
      <line stroke="#30363d" stroke-width="1.5" :x1="X0" :y1="Y0" :x2="X1" :y2="Y0"/>
      <line stroke="#30363d" stroke-width="1.5" :x1="X0" :y1="Y0" :x2="X0" :y2="Y1"/>

      <!-- Axis labels -->
      <text class="ax-label" :x="(X0+X1)/2" :y="Y0 + 45" text-anchor="middle">verifiability →</text>
      <text class="ax-spectrum" :x="X0" :y="Y0 + 25">parser-checkable</text>
      <text class="ax-spectrum" :x="X1" :y="Y0 + 25" text-anchor="end">judgment-only</text>

      <text class="ax-label" :x="X0 - 28" :y="(Y0+Y1)/2" text-anchor="middle" :transform="`rotate(-90, ${X0-28}, ${(Y0+Y1)/2})`">↑ horizon</text>
      <text class="ax-spectrum" :x="X0 - 12" :y="Y0" text-anchor="end">1 step</text>
      <text class="ax-spectrum" :x="X0 - 12" :y="Y1 + 8" text-anchor="end">multi-day</text>

      <!-- Midpoint grid -->
      <line stroke="#161b22" stroke-width="0.6" stroke-dasharray="2 4" :x1="(X0+X1)/2" :y1="Y1" :x2="(X0+X1)/2" :y2="Y0"/>
      <line stroke="#161b22" stroke-width="0.6" stroke-dasharray="2 4" :x1="X0" :y1="(Y0+Y1)/2" :x2="X1" :y2="(Y0+Y1)/2"/>

      <!-- Dots: dimmed non-highlights, glowing highlights -->
      <g v-for="d in dots" :key="d.name">
        <!-- Halo for highlighted dots -->
        <circle v-if="d.highlight" :cx="sx(d.verif)" :cy="sy(d.horiz)" :r="radius(d.stakes) + 12" fill="#f0883e" opacity="0.15"/>
        <circle v-if="d.highlight" :cx="sx(d.verif)" :cy="sy(d.horiz)" :r="radius(d.stakes) + 6" fill="#f0883e" opacity="0.35"/>
        <!-- Main dot -->
        <circle
          :cx="sx(d.verif)" :cy="sy(d.horiz)" :r="radius(d.stakes)"
          :fill="d.highlight ? '#f0883e' : '#7ee787'"
          :opacity="d.highlight ? 1 : 0.25"
        />
        <!-- Label -->
        <text
          :x="sx(d.verif) + radius(d.stakes) + 8"
          :y="sy(d.horiz) + 4"
          :class="d.highlight ? 'dot-label-hero' : 'dot-label-dim'"
        >{{ d.highlight ? '★ ' : '' }}{{ d.name }}</text>
      </g>

      <!-- Stakes legend -->
      <g :transform="`translate(${X0 + 240}, ${H - 18})`">
        <text class="ax-spectrum" x="0" y="0" fill="#8b949e">stakes (dot area):</text>
        <circle cx="120" cy="-3" r="5" fill="#8b949e"/>
        <text class="ax-spectrum" x="130" y="0">recoverable</text>
        <circle cx="210" cy="-3" r="10" fill="#8b949e"/>
        <text class="ax-spectrum" x="224" y="0">expensive</text>
        <circle cx="295" cy="-3" r="15" fill="#8b949e"/>
        <text class="ax-spectrum" x="313" y="0">irreversible</text>
      </g>
    </svg>
    <div class="caption">$ rubrics --plot agents/* --highlight refund,coding,invoice</div>
  </div>
</template>

<style scoped>
.plot-root {
  width: 100%;
  height: 100%;
  background: var(--bg);
  display: flex;
  flex-direction: column;
  align-items: stretch;
  justify-content: center;
  padding: 24px 32px;
  box-sizing: border-box;
  font-family: var(--font-mono);
  color: var(--text);
}
svg { width: 100%; height: auto; max-height: 88%; }
.q-label { font-size: 9px; fill: #30363d; font-family: var(--font-mono); font-style: italic; }
.ax-label { font-size: 12px; fill: var(--accent-blue); font-family: var(--font-mono); font-weight: 600; }
.ax-spectrum { font-size: 10px; fill: var(--text-faint); font-family: var(--font-mono); }
.dot-label-dim { font-size: 10.5px; fill: var(--text-faint); font-family: var(--font-mono); }
.dot-label-hero { font-size: 11.5px; fill: var(--accent-orange); font-family: var(--font-mono); font-weight: 700; }
.caption { font-size: 11px; color: var(--text-faint); text-align: center; margin-top: 6px; }
</style>
```

- [ ] **Step 2: Wire into slide 11**

Replace slide 11 block with:

```markdown
---
layout: none
---

<ContrastPlot />

<!--
# 13:30 — Contrasts (the cube returns, three highlights)
"Two more on the grid — 15 seconds each.
Customer-support refund agent — medium verifiability, medium stakes, asymmetric cost. Lean on asymmetric verification: refund-yes is harder to undo than refund-no.
Multi-step coding agent — variable verifiability, long horizon, high stakes in prod. All five principles matter, and your business metric isn't 'tests pass,' it's 'PR doesn't get reverted within 7 days.'
Same five principles every time. Different weights, set by where your agent sits on this grid."
-->
```

- [ ] **Step 3: Start dev server and verify**

Run (background): `npm run dev -- --open false`

Open `http://localhost:12445/11`. Expected:
- 2D scatter, dark background, 4 quadrant tints with italic corner labels ("fuzzy + slow", "checkable + slow", "fuzzy + fast", "checkable + fast")
- Axes: "verifiability →" along bottom, "↑ horizon" along left (rotated)
- 8 dots; 5 dimmed (faint green), 3 glowing orange (support refund, coding agent, invoice processing) with halos and "★" prefixed labels
- Dot SIZES visibly different — invoice (stakes 0.88) is largest; nl2sql (stakes 0.30) is small
- Stakes legend at bottom: three gray dots (small, medium, large) labeled "recoverable / expensive / irreversible"
- Caption: `$ rubrics --plot agents/* --highlight refund,coding,invoice`

Stop dev server.

---

## Task 5: ProofPoint component + slide 5 (three evidence columns)

**Files:**
- Create: `talks/2026-06-02-rubrics-talk/components/ProofPoint.vue`
- Modify: `talks/2026-06-02-rubrics-talk/slides.md` (slide 5)

- [ ] **Step 1: Create `components/ProofPoint.vue`**

```vue
<script setup lang="ts">
defineProps<{
  number: string  // '1', '2', '3'
  source: string  // 'OpenAI', 'ReasoningBank', 'Princeton'
  title: string
  bigStat: string
  oneLiner: string
  detail: string
}>()
</script>

<template>
  <div class="proof-col">
    <div class="header">
      <span class="num">{{ number }}</span>
      <span class="source">{{ source }}</span>
    </div>
    <div class="title">{{ title }}</div>
    <div class="big-stat"><slot name="stat">{{ bigStat }}</slot></div>
    <div class="one-liner">{{ oneLiner }}</div>
    <div class="detail">{{ detail }}</div>
  </div>
</template>

<style scoped>
.proof-col {
  background: var(--bg-elevated);
  border: 1px solid var(--border);
  border-radius: 8px;
  padding: 24px;
  display: flex;
  flex-direction: column;
  gap: 12px;
  height: 100%;
  box-sizing: border-box;
  font-family: var(--font-mono);
  color: var(--text);
}
.header {
  display: flex;
  align-items: baseline;
  gap: 10px;
  border-bottom: 1px solid var(--border);
  padding-bottom: 12px;
}
.num {
  font-size: 28px;
  color: var(--accent-orange);
  font-weight: 700;
}
.source {
  font-size: 11px;
  color: var(--accent-green);
  text-transform: uppercase;
  letter-spacing: 2px;
}
.title { font-size: 14px; color: var(--text); }
.big-stat {
  font-size: 26px;
  color: var(--accent-orange);
  font-weight: 700;
  text-align: center;
  padding: 18px 0;
  border-top: 1px dashed var(--border);
  border-bottom: 1px dashed var(--border);
  line-height: 1.1;
}
.one-liner {
  font-size: 12px;
  color: var(--accent-blue);
  font-style: italic;
}
.detail {
  font-size: 10.5px;
  color: var(--text-muted);
  line-height: 1.5;
}
</style>
```

- [ ] **Step 2: Wire into slide 5**

Replace slide 5 block with:

```markdown
---
layout: none
---

<div class="evidence-root">
  <div class="evidence-header">$ rubrics --evidence --recent</div>
  <div class="evidence-grid">
    <ProofPoint
      number="1"
      source="OpenAI"
      title="Self-Evolving Agents cookbook"
      big-stat="0.805 → 0.720"
      one-liner="A reference run that regressed in one iteration."
      detail="Their fix: revert_to_version(), baked into the reference code. Versioning is non-optional, even at OpenAI."
    />
    <ProofPoint
      number="2"
      source="ReasoningBank"
      title="Google + UIUC, late 2025"
      big-stat="49.7 → 44.4"
      one-liner="Success rate drops as more memory retrieved."
      detail="Their own Appendix C, Figure 13. Author quote: 'excessive experiences may introduce conflicts or noise.' Memory amplifies the judge."
    />
    <ProofPoint
      number="3"
      source="Princeton"
      title="Towards a Science of Agent Reliability"
      big-stat="0.21 / 0.03"
      one-liner="Accuracy gained 7× faster than reliability."
      detail="14 frontier models, 20 months. We've been measuring the wrong axis."
    />
  </div>
  <div class="evidence-footer">accuracy ≠ reliability ≠ rubric-quality</div>
</div>

<style scoped>
.evidence-root {
  width: 100%;
  height: 100%;
  background: var(--bg);
  padding: 32px 40px;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  gap: 18px;
  font-family: var(--font-mono);
  color: var(--text);
}
.evidence-header { color: var(--accent-green); font-size: 14px; }
.evidence-grid {
  flex: 1;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
}
.evidence-footer {
  font-size: 12px;
  color: var(--text-faint);
  text-align: center;
  border-top: 1px dashed var(--border);
  padding-top: 12px;
}
</style>

<!--
# 4:00 — Three proof points
"Three quick proof-points from the past year. Each one tells the same story from a different angle: the field already knows the rubric matters, even when it doesn't say so explicitly.
One — OpenAI's own self-evolving agents cookbook. Their reference implementation for autonomous agent retraining shows a prompt regressing from 0.805 to 0.720 in a single iteration. Their fix? A revert_to_version method, baked into the reference code. The lesson is in their own example: rubric versioning is non-optional, even at OpenAI.
Two — ReasoningBank. Google and UIUC, late 2025. A memory framework that learns from both successes and failures, judged without ground truth. It works — up to 20% relative improvement on WebArena. But buried in their own Appendix C, Figure 13, is the catch: as you retrieve more memory items, success rate drops — peak at one item (49.7%), then 46.0, 45.5, 44.4 as k climbs. Their own words: 'excessive experiences may introduce conflicts or noise.' Memory only helps as much as your judge is consistent. The rubric is doing the work. Memory just amplifies it.
Three — Princeton's reliability paper, February 2026. They evaluated 14 frontier models across two benchmarks over 20 months. Accuracy gained at 0.21 per year. Reliability gained at 0.03 per year. A seven-times divergence. We've been measuring the wrong axis."
-->
```

- [ ] **Step 3: Verify slide 5**

Start dev server in background. Open `http://localhost:12445/5`. Expected:
- Green terminal-style header `$ rubrics --evidence --recent`
- 3 columns side-by-side: each a dark card with a big orange number (1/2/3), green uppercase source name (OPENAI / REASONINGBANK / PRINCETON), gray title, large orange stat in the middle, blue italic one-liner, muted gray detail at bottom
- Footer in dashed-top muted text: `accuracy ≠ reliability ≠ rubric-quality`

Stop dev server.

---

## Task 6: PrinciplesChecklist component (slide 12)

**Files:**
- Create: `talks/2026-06-02-rubrics-talk/components/PrinciplesChecklist.vue`
- Modify: `talks/2026-06-02-rubrics-talk/slides.md` (slide 12)

This is photographable slide #3. Make it BIG.

- [ ] **Step 1: Create `components/PrinciplesChecklist.vue`**

```vue
<script setup lang="ts">
const principles = [
  'Deterministic checks before semantic ones',
  'Score failures explicitly',
  'Multi-dimensional, tied to business metrics',
  'Version the rubric itself',
  'Keep it cheap',
]
</script>

<template>
  <div class="checklist-root">
    <div class="header">
      <div class="prompt">$ cat ~/.rubrics/principles.md</div>
      <div class="title">EVALUATION PRECEDES EVOLUTION</div>
      <div class="subtitle">— rubric checklist —</div>
    </div>
    <ol class="principles">
      <li v-for="(p, i) in principles" :key="i">
        <span class="num">{{ String(i + 1).padStart(2, '0') }}.</span>
        <span class="text">{{ p }}</span>
      </li>
    </ol>
    <div class="footer">Apply before you ship a single optimization loop.</div>
  </div>
</template>

<style scoped>
.checklist-root {
  width: 100%;
  height: 100%;
  background: var(--bg);
  padding: 60px 80px;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: 32px;
  font-family: var(--font-mono);
  color: var(--text);
}
.header { display: flex; flex-direction: column; gap: 6px; }
.prompt { color: var(--accent-green); font-size: 14px; }
.title {
  font-size: 28px;
  letter-spacing: 4px;
  color: var(--accent-orange);
  font-weight: 700;
}
.subtitle { font-size: 14px; color: var(--text-muted); letter-spacing: 2px; }
.principles {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 18px;
}
.principles li {
  display: flex;
  gap: 24px;
  align-items: baseline;
  font-size: 32px;
  color: var(--text);
  font-weight: 500;
}
.num { color: var(--accent-blue); font-weight: 700; min-width: 60px; }
.text { color: var(--text); }
.footer {
  font-size: 14px;
  color: var(--text-faint);
  font-style: italic;
  border-top: 1px dashed var(--border);
  padding-top: 16px;
}
</style>
```

- [ ] **Step 2: Wire into slide 12**

Replace slide 12 block with:

```markdown
---
layout: none
---

<PrinciplesChecklist />

<!--
# 14:00 — Principles checklist (photographable #3)
"Roll it all into a checklist you can apply this afternoon. Five things. Each came from an axis — they're consequences, not preferences.
One: deterministic checks before semantic ones.
Two: score failures explicitly.
Three: multi-dimensional, tied to business metrics.
Four: version the rubric itself.
Five: keep it cheap."
DO NOT read the slide aloud. The audience can read. Use the time to gesture at the framework and say "and these all came from your agent's position on the grid."
-->
```

- [ ] **Step 3: Verify slide 12**

Open `http://localhost:12445/12`. Expected:
- `$ cat ~/.rubrics/principles.md` prompt in green
- Big orange title "EVALUATION PRECEDES EVOLUTION" with letter-spacing
- Muted subtitle "— rubric checklist —"
- 5 numbered principles, each 32px, blue "01." / "02." / etc. numbers, white principle text
- Italic footer: "Apply before you ship a single optimization loop."

Stop dev server.

---

## Task 7: JudgePromptCard component (slide 3)

**Files:**
- Create: `talks/2026-06-02-rubrics-talk/components/JudgePromptCard.vue`
- Modify: `talks/2026-06-02-rubrics-talk/slides.md` (slide 3)

A faux "rate this response 1–10" prompt mockup with the bad line underlined in red.

- [ ] **Step 1: Create `components/JudgePromptCard.vue`**

```vue
<template>
  <div class="judge-root">
    <div class="lead">most LLM-as-judge prompts in production:</div>
    <div class="mockup">
      <div class="mockup-header">
        <span class="dot red"></span><span class="dot yellow"></span><span class="dot green"></span>
        <span class="title">judge.py — production</span>
      </div>
      <div class="mockup-body">
        <div class="line"><span class="kw">def</span> <span class="fn">judge</span>(response: <span class="ty">str</span>) -&gt; <span class="ty">int</span>:</div>
        <div class="line indent">prompt = <span class="str">"""</span></div>
        <div class="line indent">    You are an expert evaluator.</div>
        <div class="line indent"><span class="bad">    Rate this response from 1–10 for helpfulness.</span></div>
        <div class="line indent">    Response: {response}</div>
        <div class="line indent"><span class="str">"""</span></div>
        <div class="line indent">return llm.score(prompt)</div>
      </div>
    </div>
    <div class="callout">
      <span class="callout-arrow">↑</span>
      <span class="callout-text">this is the fitness function for your self-evolving agent</span>
    </div>
  </div>
</template>

<style scoped>
.judge-root {
  width: 100%;
  height: 100%;
  background: var(--bg);
  padding: 60px 80px;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: 32px;
  font-family: var(--font-mono);
  color: var(--text);
}
.lead {
  font-size: 16px;
  color: var(--text-muted);
  letter-spacing: 1px;
}
.mockup {
  background: var(--bg-elevated);
  border: 1px solid var(--border);
  border-radius: 8px;
  overflow: hidden;
  max-width: 720px;
}
.mockup-header {
  background: #21262d;
  padding: 10px 14px;
  display: flex;
  align-items: center;
  gap: 8px;
  border-bottom: 1px solid var(--border);
}
.dot { width: 11px; height: 11px; border-radius: 50%; display: inline-block; }
.dot.red { background: #f85149; }
.dot.yellow { background: #d29922; }
.dot.green { background: #3fb950; }
.title { color: var(--text-muted); font-size: 11px; margin-left: 10px; }
.mockup-body {
  padding: 20px 24px;
  font-size: 14px;
  line-height: 1.7;
  color: var(--text);
}
.line { white-space: pre; }
.indent { padding-left: 24px; }
.kw { color: var(--accent-orange); }
.fn { color: var(--accent-blue); }
.ty { color: var(--accent-green); }
.str { color: #a5d6ff; }
.bad {
  color: var(--text);
  border-bottom: 2px wavy #f85149;
  background: rgba(248, 81, 73, 0.08);
}
.callout {
  display: flex;
  align-items: center;
  gap: 14px;
  font-size: 14px;
  color: #f85149;
  padding-left: 80px;
}
.callout-arrow { font-size: 24px; }
.callout-text { font-style: italic; }
</style>
```

- [ ] **Step 2: Wire into slide 3**

Replace slide 3 block with:

```markdown
---
layout: none
---

<JudgePromptCard />

<!--
# 2:30 — Vague judge prompt (the problem made literal)
"Quick clarification before we go further. The judge is not the rubric. The judge is the LLM that reads the rubric and renders a verdict. The rubric is the thing the judge climbs.
And here's the uncomfortable part: in most production agent systems, the rubric is a paragraph. Sometimes a sentence. Sometimes a vibe.
When the rubric is vague, capability gains don't disappear — they compound. Each round of self-improvement makes the agent more confidently wrong. The system gets better at maximizing your bad metric. That's the paradox of self-evolution: more compute, more iterations, more — worse."
-->
```

- [ ] **Step 3: Verify slide 3**

Open `http://localhost:12445/3`. Expected:
- Gray "most LLM-as-judge prompts in production:" lead
- Mac-style mockup window with red/yellow/green dots and "judge.py — production" title bar
- Code body: `def judge(response: str) -> int:` with syntax-colored keywords (orange `def`, blue `judge`, green `str/int`), then a multiline string block; the line "Rate this response from 1–10 for helpfulness." is highlighted with a red wavy underline and faint red background
- Below: red italic callout with "↑" arrow: "this is the fitness function for your self-evolving agent"

Stop dev server.

---

## Task 8: Slide 2 — hill-climbing mountain SVG

**Files:**
- Modify: `talks/2026-06-02-rubrics-talk/slides.md` (slide 2)

Inline SVG. Mountain on the left, agent climbing toward a flag labeled "judge".

- [ ] **Step 1: Replace slide 2 block in `slides.md`**

```markdown
---
layout: none
---

<div class="mountain-root">
  <div class="prompt">$ rubrics --observe</div>
  <svg viewBox="0 0 800 460" preserveAspectRatio="xMidYMid meet">
    <!-- Mountain (triangle) -->
    <polygon points="80,400 400,80 720,400" fill="#161b22" stroke="#30363d" stroke-width="2"/>
    <!-- Mountain ridge / climbing path (dashed up the side) -->
    <path d="M 80 400 L 200 330 L 280 280 L 340 220 L 390 130 L 400 80" stroke="#7ee787" stroke-width="2" stroke-dasharray="4 6" fill="none"/>
    <!-- Flag at peak -->
    <line x1="400" y1="80" x2="400" y2="30" stroke="#f0883e" stroke-width="2"/>
    <polygon points="400,30 460,40 400,55" fill="#f0883e"/>
    <text x="470" y="44" font-family="JetBrains Mono, monospace" font-size="14" fill="#f0883e" font-weight="700">judge</text>
    <!-- Agent climbing (small dot ~70% up) -->
    <circle cx="340" cy="220" r="9" fill="#79c0ff"/>
    <text x="320" y="248" font-family="JetBrains Mono, monospace" font-size="11" fill="#79c0ff" text-anchor="end">your agent</text>
    <!-- Ground line -->
    <line x1="40" y1="400" x2="760" y2="400" stroke="#30363d" stroke-width="1"/>
  </svg>
  <div class="tagline">your agent climbs whatever you point it at.</div>
</div>

<style scoped>
.mountain-root {
  width: 100%;
  height: 100%;
  background: var(--bg);
  padding: 40px 60px;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: 18px;
  font-family: var(--font-mono);
  color: var(--text);
}
.prompt { color: var(--accent-green); font-size: 14px; }
svg { width: 100%; max-height: 70vh; height: auto; }
.tagline {
  font-size: 20px;
  color: var(--text);
  text-align: center;
  font-style: italic;
}
</style>

<!--
# 0:45 — Hill-climbing on a judge
"Every one of those systems is doing the same thing: hill-climbing on a judge. And the judge has a fitness function. Today I want to talk about that fitness function — because nobody is looking at it, and it's where everything goes wrong."
-->
```

- [ ] **Step 2: Verify slide 2**

Open `http://localhost:12445/2`. Expected:
- Green `$ rubrics --observe` prompt at top
- Centered SVG: dark-elevated triangle (mountain), dashed green path zig-zagging up the slope, orange flag at peak labeled "judge", blue dot ~70% up labeled "your agent"
- Italic tagline below: "your agent climbs whatever you point it at."

---

## Task 9: Slide 1 — "the new layer" logos grid

**Files:**
- Modify: `talks/2026-06-02-rubrics-talk/slides.md` (slide 1)

Four logos / names of the self-evolving systems. Use text/typographic placeholders for the logos — actual logo images are non-essential and risk visual clash; clean typographic treatment fits the dev-terminal aesthetic better.

- [ ] **Step 1: Replace slide 1 block in `slides.md`**

```markdown
---
layout: none
---

<div class="newlayer-root">
  <div class="prompt">$ rubrics --inventory --layer agent-evolution</div>
  <div class="title">the new layer</div>
  <div class="subtitle">↑ above the model, above the tools, above the scaffold</div>

  <div class="grid">
    <div class="box">
      <div class="box-name">GEPA</div>
      <div class="box-meta">prompt evolution</div>
    </div>
    <div class="box">
      <div class="box-name">ReasoningBank</div>
      <div class="box-meta">memory accumulation</div>
    </div>
    <div class="box">
      <div class="box-name">OpenAI Prompt Optimizer</div>
      <div class="box-meta">autonomous retraining</div>
    </div>
    <div class="box">
      <div class="box-name">Agent Swarms</div>
      <div class="box-meta">collective self-evolution</div>
    </div>
  </div>

  <div class="tagline">
    different names — <span class="emphasis">same shape</span>
  </div>
</div>

<style scoped>
.newlayer-root {
  width: 100%;
  height: 100%;
  background: var(--bg);
  padding: 40px 60px;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  gap: 18px;
  font-family: var(--font-mono);
  color: var(--text);
}
.prompt { color: var(--accent-green); font-size: 13px; }
.title { font-size: 38px; color: var(--text); font-weight: 700; letter-spacing: -0.5px; }
.subtitle { font-size: 14px; color: var(--text-muted); }
.grid {
  flex: 1;
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 16px;
  margin-top: 12px;
}
.box {
  background: var(--bg-elevated);
  border: 1px solid var(--border);
  border-radius: 8px;
  padding: 28px;
  display: flex;
  flex-direction: column;
  gap: 6px;
  justify-content: center;
}
.box-name { font-size: 24px; color: var(--accent-blue); font-weight: 600; }
.box-meta { font-size: 12px; color: var(--text-muted); letter-spacing: 1px; }
.tagline {
  font-size: 18px;
  color: var(--text);
  text-align: center;
  font-style: italic;
}
.emphasis { color: var(--accent-orange); font-style: normal; font-weight: 700; }
</style>

<!--
# 0:00 — Opening
"In the last twelve months, the agent stack quietly grew a new layer. Above the model, above the tools, above the scaffold — there's now an evolution loop. GEPA. ReasoningBank. OpenAI's prompt optimizer. Memory accumulation. Agent swarms. Different names, same shape: your agent now improves itself in production, without you in the loop."
-->
```

- [ ] **Step 2: Verify slide 1**

Open `http://localhost:12445/1`. Expected:
- Green prompt `$ rubrics --inventory --layer agent-evolution`
- Big white "the new layer" title
- Muted "↑ above the model, above the tools, above the scaffold" subtitle
- 2×2 grid of 4 dark cards: GEPA / ReasoningBank / OpenAI Prompt Optimizer / Agent Swarms, each with blue name and gray meta line
- Italic tagline at bottom: "different names — same shape" with "same shape" in orange

---

## Task 10: Mermaid diagram — Slide 7 (verifiability split)

**Files:**
- Create: `talks/2026-06-02-rubrics-talk/diagrams/verifiability-split.mmd`
- Modify: `talks/2026-06-02-rubrics-talk/slides.md` (slide 7)

The Mermaid theme is already configured globally in the slides.md frontmatter (Task 1). Each diagram slide embeds Mermaid inline rather than loading from a `.mmd` file — Slidev's Mermaid blocks must be inline. We still keep `.mmd` files alongside as source-of-truth references.

- [ ] **Step 1: Create `diagrams/verifiability-split.mmd` (source reference)**

```mermaid
graph LR
    A[Invoice input] --> B{Layer 1: Deterministic}
    B -->|Pass| C[Continue]
    B -->|Fail| X[Flag immediately]
    C --> D{Layer 2: LLM Judge}
    D -->|Pass| OK[Approve]
    D -->|Fail| FLAG[Flag for review]

    style B fill:#161b22,stroke:#7ee787,color:#7ee787
    style D fill:#161b22,stroke:#f0883e,color:#f0883e
    style X fill:#161b22,stroke:#f85149,color:#f85149
    style FLAG fill:#161b22,stroke:#f0883e,color:#f0883e
```

- [ ] **Step 2: Replace slide 7 block in `slides.md`**

````markdown
---
layout: none
---

<div class="diag-root">
  <div class="diag-header">
    <span class="prompt">$</span>
    <span class="title">Axis 1 — verifiability</span>
    <span class="principle">→ deterministic checks before semantic ones</span>
  </div>

```mermaid {scale: 0.9}
graph LR
    A[Invoice input] --> B{Layer 1<br/>Deterministic}
    B -->|Pass| C[Continue]
    B -->|Fail| X[Flag immediately]
    C --> D{Layer 2<br/>LLM Judge}
    D -->|Pass| OK[Approve]
    D -->|Fail| FLAG[Flag for review]

    style B fill:#161b22,stroke:#7ee787,color:#7ee787
    style D fill:#161b22,stroke:#f0883e,color:#f0883e
    style X fill:#161b22,stroke:#f85149,color:#f85149
    style FLAG fill:#161b22,stroke:#f0883e,color:#f0883e
```

  <div class="diag-footer">
    Checksum, schema, totals → free compute.<br/>
    LLM judge only fires for what genuinely can't be checked deterministically.
  </div>
</div>

<style scoped>
.diag-root {
  width: 100%;
  height: 100%;
  background: var(--bg);
  padding: 40px 60px;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  gap: 24px;
  font-family: var(--font-mono);
  color: var(--text);
}
.diag-header {
  display: flex;
  align-items: baseline;
  gap: 14px;
  border-bottom: 1px dashed var(--border);
  padding-bottom: 12px;
}
.prompt { color: var(--accent-green); font-size: 16px; }
.title { font-size: 22px; color: var(--text); font-weight: 600; }
.principle { font-size: 13px; color: var(--accent-orange); margin-left: auto; }
.diag-footer {
  font-size: 14px;
  color: var(--text-muted);
  border-top: 1px dashed var(--border);
  padding-top: 16px;
  line-height: 1.6;
}
</style>

<!--
# 7:15 — Axis 1: Verifiability (invoice processing)
"Verifiability of invoice processing is split. Some things are deterministically checkable — does the ABN tax ID checksum? Do line items sum to the total? Is the vendor on our approved list? Other things aren't — did the agent correctly interpret an ambiguous service date on a work authorization form?
For the rubric: stack deterministic checks first. Checksum, schema, calculation totals — pure Python before any LLM. The LLM judge only fires for things that genuinely can't be checked deterministically.
Skip the deterministic layer and let the LLM judge score everything, and you'll spend tokens learning what a regex could've told you for free. Worse: the LLM judge will happily score a maths error as '8/10, looks reasonable.'"
→ Principle 1: deterministic checks before semantic ones.
-->
````

- [ ] **Step 3: Verify slide 7**

Open `http://localhost:12445/7`. Expected:
- Header row: `$` prompt (green), "Axis 1 — verifiability" title, orange right-aligned principle "→ deterministic checks before semantic ones"
- Mermaid LR flowchart: "Invoice input" → green "Layer 1 Deterministic" decision → "Continue" / red "Flag immediately" branches; Continue → orange "Layer 2 LLM Judge" decision → "Approve" / orange "Flag for review"
- All nodes have dark fill, colored strokes (green/orange/red per role)
- Two-line footer in muted text explaining the layered architecture

If Mermaid colors don't apply (theme not picking up styles), the frontmatter `mermaid.themeVariables` block from Task 1 is incorrect — re-check it against Slidev 0.49 Mermaid docs.

---

## Task 11: Mermaid diagram — Slide 8 (9-stage invoice pipeline)

**Files:**
- Create: `talks/2026-06-02-rubrics-talk/diagrams/invoice-pipeline.mmd`
- Modify: `talks/2026-06-02-rubrics-talk/slides.md` (slide 8)

Nine sequential stages with a tiny rubric annotation under each.

- [ ] **Step 1: Create `diagrams/invoice-pipeline.mmd` (source)**

```mermaid
graph LR
    S1[1. Classify<br/>rubric: doc-type confidence]
    S2[2. Extract<br/>rubric: field completeness]
    S3[3. Validate<br/>rubric: schema + checksums]
    S4[4. Calculate<br/>rubric: total reconciliation]
    S5[5. Match Vendor<br/>rubric: approved-list lookup]
    S6[6. Apply Rules<br/>rubric: rule-trigger trace]
    S7[7. Transform<br/>rubric: taxonomy correctness]
    S8[8. Output<br/>rubric: format spec]
    S9[9. Audit<br/>rubric: every decision logged]

    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8 --> S9
```

- [ ] **Step 2: Replace slide 8 block in `slides.md`**

````markdown
---
layout: none
---

<div class="diag-root">
  <div class="diag-header">
    <span class="prompt">$</span>
    <span class="title">Axis 2 — horizon</span>
    <span class="principle">→ score failures explicitly · multi-dimensional</span>
  </div>

```mermaid {scale: 0.55}
graph LR
    S1["1. Classify<br/><span style='color:#7ee787'>rubric: doc-type confidence</span>"]
    S2["2. Extract<br/><span style='color:#7ee787'>rubric: field completeness</span>"]
    S3["3. Validate<br/><span style='color:#7ee787'>rubric: schema + checksums</span>"]
    S4["4. Calculate<br/><span style='color:#7ee787'>rubric: total reconciliation</span>"]
    S5["5. Match Vendor<br/><span style='color:#7ee787'>rubric: approved-list lookup</span>"]
    S6["6. Apply Rules<br/><span style='color:#7ee787'>rubric: rule-trigger trace</span>"]
    S7["7. Transform<br/><span style='color:#7ee787'>rubric: taxonomy correctness</span>"]
    S8["8. Output<br/><span style='color:#7ee787'>rubric: format spec</span>"]
    S9["9. Audit<br/><span style='color:#7ee787'>rubric: every decision logged</span>"]

    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8 --> S9
```

  <div class="diag-footer">
    Named failure modes <strong>per stage</strong>. A scalar score at the end is a thermometer — what you need is a dashboard.
  </div>
</div>

<style scoped>
.diag-root {
  width: 100%;
  height: 100%;
  background: var(--bg);
  padding: 40px 50px;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  gap: 20px;
  font-family: var(--font-mono);
  color: var(--text);
}
.diag-header {
  display: flex;
  align-items: baseline;
  gap: 14px;
  border-bottom: 1px dashed var(--border);
  padding-bottom: 12px;
}
.prompt { color: var(--accent-green); font-size: 16px; }
.title { font-size: 22px; color: var(--text); font-weight: 600; }
.principle { font-size: 13px; color: var(--accent-orange); margin-left: auto; }
.diag-footer {
  font-size: 14px;
  color: var(--text-muted);
  border-top: 1px dashed var(--border);
  padding-top: 14px;
}
</style>

<!--
# 9:00 — Axis 2: Horizon
"Horizon for invoice processing is medium-to-long. A single invoice runs through nine stages — classify, extract, validate, transform, output, audit. Each stage's output is the next stage's input. By stage 9, an error from stage 2 has compounded silently.
For the rubric: you can't only score the final output. Score failures explicitly at every stage. Don't ask 'did the final decision come out right' — ask 'did stage 4's calculation validation actually run' and 'did stage 7's transformer use the correct taxonomy.' Named failure modes per stage.
Without per-stage rubrics, when the final output is wrong, you have no signal about where it went wrong. Self-improving systems need that locality. A scalar score at the end is a thermometer — what you need is a dashboard."
→ Principle 2: score failures explicitly. Principle 3: multi-dimensional.
-->
````

- [ ] **Step 3: Verify slide 8**

Open `http://localhost:12445/8`. Expected:
- Same header structure as slide 7 with "Axis 2 — horizon"
- Mermaid LR pipeline: 9 boxes left-to-right (1. Classify → ... → 9. Audit), each with two-line content (stage name + green "rubric: ..." annotation)
- If the pipeline overflows horizontally, the `{scale: 0.55}` slidev option should compress it. If it still overflows, lower scale to 0.45 or split into two rows by changing the Mermaid to a `graph TD` with manual rank breaks.
- Footer in muted text with bold "per stage" emphasis

---

## Task 12: Mermaid diagram — Slide 9 (stakes / asymmetric verification)

**Files:**
- Create: `talks/2026-06-02-rubrics-talk/diagrams/stakes-asymmetric.mmd`
- Modify: `talks/2026-06-02-rubrics-talk/slides.md` (slide 9)

- [ ] **Step 1: Create `diagrams/stakes-asymmetric.mmd` (source)**

```mermaid
graph TD
    V[Verdict from judge] --> Q{Verdict type?}
    Q -->|Looks compliant| A[Run 1× · trust · proceed]
    Q -->|Looks like violation| B[Run 3× independently]
    B --> C{Confirmed all 3?}
    C -->|Yes| HALT[HALT pipeline]
    C -->|No| REV[Re-review]
```

- [ ] **Step 2: Replace slide 9 block in `slides.md`**

````markdown
---
layout: none
---

<div class="stakes-root">
  <div class="diag-header">
    <span class="prompt">$</span>
    <span class="title">Axis 3 — stakes</span>
    <span class="principle">→ asymmetric verification · tie to business metric</span>
  </div>

  <div class="stakes-body">

  ```mermaid {scale: 0.85}
  graph TD
      V[Verdict from judge] --> Q{Verdict type?}
      Q -->|Looks compliant| A[Run 1× · trust · proceed]
      Q -->|Looks like violation| B[Run 3× independently]
      B --> C{Confirmed all 3?}
      C -->|Yes| HALT[HALT pipeline]
      C -->|No| REV[Re-review]

      style A fill:#161b22,stroke:#7ee787,color:#7ee787
      style B fill:#161b22,stroke:#f0883e,color:#f0883e
      style HALT fill:#161b22,stroke:#f85149,color:#f85149
  ```

  <aside class="metric-callout">
    <div class="callout-title">Proxy vs business metric</div>
    <div class="callout-bad">❌ "compliance score above 80%"</div>
    <div class="callout-good">✅ "invoices needing no manual intervention"</div>
    <div class="callout-note">A proxy is what an agent learns to game. A business metric is what the business actually cares about.</div>
  </aside>

  </div>
</div>

<style scoped>
.stakes-root {
  width: 100%;
  height: 100%;
  background: var(--bg);
  padding: 40px 60px;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  gap: 20px;
  font-family: var(--font-mono);
  color: var(--text);
}
.diag-header {
  display: flex;
  align-items: baseline;
  gap: 14px;
  border-bottom: 1px dashed var(--border);
  padding-bottom: 12px;
}
.prompt { color: var(--accent-green); font-size: 16px; }
.title { font-size: 22px; color: var(--text); font-weight: 600; }
.principle { font-size: 13px; color: var(--accent-orange); margin-left: auto; }

.stakes-body {
  flex: 1;
  display: grid;
  grid-template-columns: 1.4fr 1fr;
  gap: 32px;
  align-items: center;
}
.metric-callout {
  background: var(--bg-elevated);
  border: 1px solid var(--border);
  border-left: 3px solid var(--accent-orange);
  border-radius: 8px;
  padding: 20px 24px;
  display: flex;
  flex-direction: column;
  gap: 10px;
}
.callout-title {
  font-size: 11px;
  color: var(--accent-orange);
  text-transform: uppercase;
  letter-spacing: 2px;
}
.callout-bad { color: #f85149; font-size: 14px; }
.callout-good { color: var(--accent-green); font-size: 14px; }
.callout-note {
  font-size: 12px;
  color: var(--text-muted);
  border-top: 1px dashed var(--border);
  padding-top: 10px;
  margin-top: 4px;
  line-height: 1.5;
}
</style>

<!--
# 10:30 — Axis 3: Stakes
"Stakes here are high and asymmetric. An invoice approved that shouldn't have been — money out the door, audit finding, regulatory exposure. An invoice flagged that shouldn't have been — annoyed vendor, manual review work. Same agent, very different cost shapes.
For the rubric: asymmetric verification. A 'looks compliant' verdict gets trusted once. A 'looks like a violation' verdict gets run three times independently — only violations confirmed all three times halt the pipeline. Compliant cases have a downstream correction layer that can catch errors. Violations halt hard. Different blast radius, different verification budget.
And the rubric has to point at a business metric, not a proxy. Our metric isn't 'compliance score above 80%' — it's 'percentage of invoices that need no manual intervention.' That's what the business cares about. Compliance score is a proxy that an agent will learn to game."
→ Principle 4: asymmetric verification. Principle 5: tie to business metric.
-->
````

- [ ] **Step 3: Verify slide 9**

Open `http://localhost:12445/9`. Expected:
- Header as before with "Axis 3 — stakes"
- Two-column body: Mermaid TD flow on the left (Verdict → branches compliant→1× / violation→3× → confirmed-all-3? → HALT/Re-review), with green/orange/red node strokes
- Right column: orange-left-bordered callout box, "PROXY VS BUSINESS METRIC" uppercase orange title, red ❌ proxy line, green ✅ business-metric line, muted note at bottom

---

## Task 13: Mermaid diagram — Slide 10 (NL2SQL: 2-layer flow + scorecard)

**Files:**
- Create: `talks/2026-06-02-rubrics-talk/diagrams/nl2sql-flow.mmd`
- Modify: `talks/2026-06-02-rubrics-talk/slides.md` (slide 10)

Two halves: top = Mermaid flow, bottom = HTML 6-category scorecard.

- [ ] **Step 1: Create `diagrams/nl2sql-flow.mmd` (source)**

```mermaid
graph LR
    Q[NL question + SQL response] --> SC[SQLComparator<br/>normalize · canonicalize · compare]
    SC -->|Exact match| OK[EQUIVALENT · done]
    SC -->|Mismatch| J[LLM judge<br/>6-category 100-point rubric]
    J --> V[Verdict band:<br/>EQUIVALENT / MOSTLY_CORRECT /<br/>PARTIALLY_CORRECT / MOSTLY_WRONG /<br/>COMPLETELY_WRONG]

    style SC fill:#161b22,stroke:#7ee787,color:#7ee787
    style J fill:#161b22,stroke:#f0883e,color:#f0883e
```

- [ ] **Step 2: Replace slide 10 block in `slides.md`**

````markdown
---
layout: none
---

<div class="nl2sql-root">
  <div class="diag-header">
    <span class="prompt">$</span>
    <span class="title">NL2SQL · production</span>
    <span class="principle">same framework, different domain</span>
  </div>

  ```mermaid {scale: 0.7}
  graph LR
      Q[NL question + SQL response] --> SC[SQLComparator<br/>normalize · canonicalize · compare]
      SC -->|Exact match| OK[EQUIVALENT · done]
      SC -->|Mismatch| J[LLM judge<br/>6-cat 100-point rubric]
      J --> V[Verdict band]

      style SC fill:#161b22,stroke:#7ee787,color:#7ee787
      style J fill:#161b22,stroke:#f0883e,color:#f0883e
  ```

  <div class="scorecard">
    <div class="sc-title">Layer 2 — 6-category scorecard <span class="sc-sub">/100</span></div>
    <table>
      <tr><td>column / table selection</td><td class="pts">25</td></tr>
      <tr><td>operators &amp; predicates</td><td class="pts">20</td></tr>
      <tr><td>values &amp; functions</td><td class="pts">15</td></tr>
      <tr><td>logical structure</td><td class="pts">15</td></tr>
      <tr><td>joins &amp; subqueries</td><td class="pts">15</td></tr>
      <tr><td>ordering &amp; syntax</td><td class="pts">10</td></tr>
    </table>
    <div class="bands">
      EQUIVALENT 90+ · MOSTLY_CORRECT 75+ · PARTIALLY_CORRECT 50+ · MOSTLY_WRONG 25+ · COMPLETELY_WRONG &lt;25
    </div>
  </div>
</div>

<style scoped>
.nl2sql-root {
  width: 100%;
  height: 100%;
  background: var(--bg);
  padding: 32px 50px;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  gap: 18px;
  font-family: var(--font-mono);
  color: var(--text);
}
.diag-header {
  display: flex;
  align-items: baseline;
  gap: 14px;
  border-bottom: 1px dashed var(--border);
  padding-bottom: 10px;
}
.prompt { color: var(--accent-green); font-size: 16px; }
.title { font-size: 20px; color: var(--text); font-weight: 600; }
.principle { font-size: 12px; color: var(--accent-orange); margin-left: auto; }

.scorecard {
  background: var(--bg-elevated);
  border: 1px solid var(--border);
  border-radius: 8px;
  padding: 16px 20px;
}
.sc-title { font-size: 13px; color: var(--accent-orange); margin-bottom: 10px; }
.sc-sub { color: var(--text-muted); }
table { width: 100%; border-collapse: collapse; font-size: 12.5px; }
table td { padding: 5px 0; color: var(--text); }
table td.pts { color: var(--accent-green); font-weight: 700; text-align: right; width: 60px; }
.bands {
  margin-top: 12px;
  border-top: 1px dashed var(--border);
  padding-top: 10px;
  font-size: 11px;
  color: var(--text-muted);
  text-align: center;
}
</style>

<!--
# 12:00 — NL2SQL (photographable #2)
"Now look at the same principles in a completely different domain. I shipped an NL2SQL evaluator to production. Two layers.
Layer 1: a pure-Python SQLComparator. Normalize keyword case, canonicalize column names, resolve aliases, normalize quotes, collapse whitespace. If the normalized strings match exactly — EQUIVALENT, done. Zero LLM cost. Deterministic first, exactly like Layer 1 of invoice processing.
Layer 2 fires only if Layer 1 fails. And Layer 2 isn't 'rate this 1–10.' It's a 100-point rubric across 6 weighted categories: column/table selection, operators and predicates, values and functions, logical structure, joins and subqueries, ordering and syntax. With verdict bands — EQUIVALENT at 90+, MOSTLY_CORRECT at 75+, PARTIALLY_CORRECT at 50+, MOSTLY_WRONG at 25+, COMPLETELY_WRONG below. Failures named by category, not collapsed into a scalar.
Plus a heuristic fallback that defaults toward DIFFERENT when the LLM judge is unavailable — conservative bias built into the code path.
Here's the line I want you to remember: we didn't build this from the framework. We built the framework from realizing every production rubric we shipped looked like this. The framework is the retrospective rationalization of the moves that actually worked. Which is also why I think it's reusable — every production agent team independently discovers some subset of these principles. The talk just names them."
-->
````

- [ ] **Step 3: Verify slide 10**

Open `http://localhost:12445/10`. Expected:
- Header as before with "NL2SQL · production"
- Mermaid LR flow on top: input → green SQLComparator → exact-match→EQUIVALENT / mismatch→orange LLM judge → Verdict band
- Below: scorecard panel — orange "Layer 2 — 6-category scorecard /100" title, table of 6 rows (category + green points: 25/20/15/15/15/10), dashed-top bands line listing the 5 verdict bands

---

## Task 14: Mermaid diagram — Slide 13 (agent_gym architecture)

**Files:**
- Create: `talks/2026-06-02-rubrics-talk/diagrams/agent-gym-arch.mmd`
- Modify: `talks/2026-06-02-rubrics-talk/slides.md` (slide 13)

3 zones + 2 constitution artifacts. Annotate which principle each layer embodies.

- [ ] **Step 1: Create `diagrams/agent-gym-arch.mmd` (source)**

```mermaid
graph TB
    subgraph Z1["Zone 1 — Constitution (versioned)"]
        Y[YAML master data]
        M[Markdown rules book]
    end

    subgraph Z2["Zone 2 — Runtime"]
        AA[Acting Agent<br/>9-stage pipeline]
        IA[Investigation Agent<br/>3-layer: det / cached / triple-check]
        ALF[ALF Engine<br/>Tier 3→2→1 execution]
    end

    subgraph Z3["Zone 3 — Learning loop"]
        CL[Case Loader]
        RD[Rule Discoverer]
        IM[Impact Assessor]
        RW[Rule Writer]
        SO[safe_rule_orchestrator.py<br/>Python safety loop]
    end

    Z1 --> Z2
    Z2 --> Z3
    Z3 --> Z1
```

- [ ] **Step 2: Replace slide 13 block in `slides.md`**

````markdown
---
layout: none
---

<div class="diag-root">
  <div class="diag-header">
    <span class="prompt">$</span>
    <span class="title">agent_gym — the 5 principles wired</span>
    <span class="principle">production · regulated finance · published 2026-05-05</span>
  </div>

  ```mermaid {scale: 0.65}
  graph TB
      subgraph Z1["Zone 1 — Constitution (versioned)"]
          Y[YAML master data]
          M[Markdown rules book]
      end

      subgraph Z2["Zone 2 — Runtime"]
          AA[Acting Agent<br/>9-stage pipeline]
          IA[Investigation Agent<br/>3-layer: det / cached / triple-check]
          ALF[ALF Engine<br/>Tier 3→2→1 execution]
      end

      subgraph Z3["Zone 3 — Learning loop"]
          CL[Case Loader] --> RD[Rule Discoverer]
          RD --> IM[Impact Assessor] --> RW[Rule Writer]
          SO[safe_rule_orchestrator.py<br/>Python safety loop]
      end

      Z1 --> Z2 --> Z3 --> Z1
  ```

  <div class="annotations">
    <div class="ann"><span class="ann-key">Layer 1 det</span> → deterministic-first (P1)</div>
    <div class="ann"><span class="ann-key">Triple-check</span> → asymmetric verification (P4)</div>
    <div class="ann"><span class="ann-key">YAML + MD versioned</span> → version the rubric (P4)</div>
    <div class="ann"><span class="ann-key">Python safety</span> → safety in code, not prompts</div>
  </div>

  <div class="tagline">We didn't design it from these principles. We landed there iteratively. We paid the tuition. You don't have to.</div>
</div>

<style scoped>
.diag-root {
  width: 100%;
  height: 100%;
  background: var(--bg);
  padding: 32px 50px;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  gap: 16px;
  font-family: var(--font-mono);
  color: var(--text);
}
.diag-header {
  display: flex;
  align-items: baseline;
  gap: 14px;
  border-bottom: 1px dashed var(--border);
  padding-bottom: 10px;
}
.prompt { color: var(--accent-green); font-size: 16px; }
.title { font-size: 20px; color: var(--text); font-weight: 600; }
.principle { font-size: 11px; color: var(--text-muted); margin-left: auto; }
.annotations {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 8px 24px;
  font-size: 12px;
  color: var(--text);
  background: var(--bg-elevated);
  border: 1px solid var(--border);
  border-radius: 6px;
  padding: 12px 16px;
}
.ann-key { color: var(--accent-orange); font-weight: 600; }
.tagline {
  font-size: 14px;
  color: var(--accent-green);
  font-style: italic;
  text-align: center;
  border-top: 1px dashed var(--border);
  padding-top: 12px;
}
</style>

<!--
# 16:30 — agent_gym callback
"Briefly — a system my colleague and I shipped called agent_gym wires these principles together end-to-end. The rubric isn't a prompt. It's a YAML constitution plus a markdown rules book, both versioned in git like code.
Deterministic checks run as Layer 1 before any LLM judge fires. Layer 3 triple-checks suspected violations but trusts compliant verdicts once — that's the asymmetric verification I described earlier, generalized. The safety loop is enforced in Python, not the prompt, so the LLM can't talk its way past it.
We didn't design it from these principles. We landed there iteratively, over a year. Which is partly why I'm giving this talk. We paid the tuition. You don't have to."
-->
````

- [ ] **Step 3: Verify slide 13**

Open `http://localhost:12445/13`. Expected:
- Header: "agent_gym — the 5 principles wired"
- Mermaid TB diagram showing 3 stacked subgraphs (Zone 1 Constitution, Zone 2 Runtime, Zone 3 Learning loop), connected in a cycle Z1 → Z2 → Z3 → Z1
- Annotations panel below: 4 principle mappings in 2×2 grid
- Green italic tagline at bottom: "We paid the tuition. You don't have to."

---

## Task 15: Pacing pass + verify every slide end-to-end

**Files:**
- (No new files; possibly minor tweaks to `slides.md` after walkthrough)

- [ ] **Step 1: Start dev server**

Run (background): `cd /home/user/research_papers_blogs/talks/2026-06-02-rubrics-talk && npm run dev -- --open false`

- [ ] **Step 2: Walk through every slide in order**

Open `http://localhost:12445/` and use `→` to advance. For each slide 1 → 14:
- Does the slide render with no console errors?
- Does the visual identity match (dark bg, mono font, palette colors present)?
- Is content readable from arm's length on a 1080p display? (Approximation for back-row legibility.)
- Are speaker notes visible in presenter mode (`p` key)?

Record any issues (broken layout, color regression, Mermaid render failure) and fix inline before proceeding.

- [ ] **Step 3: Verify presenter mode**

In the dev server, press `p` to open presenter mode. Expected: a second window/tab with current slide on the left, next slide on the right, and the speaker notes block (markdown comments) rendered below. Each speaker-notes block starts with `# H:MM — slide title` so the title shows prominently.

- [ ] **Step 4: Stop dev server**

Stop the background dev shell.

---

## Task 16: Export PDF and PPTX

**Files:**
- Create: `talks/2026-06-02-rubrics-talk/slides-export.pdf` (build artifact)
- Create: `talks/2026-06-02-rubrics-talk/slides.pptx` (build artifact)

- [ ] **Step 1: Install Playwright (Slidev export dependency)**

Run: `cd /home/user/research_papers_blogs/talks/2026-06-02-rubrics-talk && npx playwright install chromium`
Expected: downloads Chromium browser binary (~150MB). Takes a minute on first run.

- [ ] **Step 2: Export to PDF**

Run: `npm run export`
Expected: produces `slides-export.pdf` (Slidev's default output name) in the talk directory. Open it and verify all 14 slides render correctly. Check especially that:
- Custom Vue components (AnchorCard, ReferenceCards, ContrastPlot) export as static images
- Mermaid diagrams render with the dark theme
- Fonts (JetBrains Mono) render correctly
- Colors are not washed out

- [ ] **Step 3: Export to PPTX**

Run: `npm run export:pptx`
Expected: produces `slides-export.pptx`. Open in Keynote or PowerPoint to confirm slides import cleanly. (PPTX is the fallback for AV-room compatibility; some custom styling may degrade, which is acceptable — the PDF is the canonical deliverable.)

- [ ] **Step 4: Final back-row legibility check**

Open the PDF in fullscreen and step back 3 meters. Confirm:
- Slide 6 reference cards: 7 small cards still individually readable, hero invoice card dominates
- Slide 11 contrast plot: highlighted dots clearly distinct, quadrant labels visible
- Slide 12 principles checklist: each principle readable at distance
- Slide 4 / 14 anchor cards: anchor phrase impactful

If any slide fails the back-row test, increase font sizes or reduce content density in that slide and re-export.

---

## Spec-coverage check

Reviewing the spec sections against the plan:

| Spec section | Task |
|---|---|
| Architecture / Repo layout | Task 1 |
| Tech stack / Slidev | Task 1 |
| Visual identity / palette | Task 1 (`style.css`) |
| `AnchorCard` (slides 4, 14) | Task 2 |
| `ReferenceCards` (slide 6) | Task 3 |
| `ContrastPlot` (slide 11) | Task 4 |
| `ProofPoint` (slide 5) | Task 5 |
| `PrinciplesChecklist` (slide 12) | Task 6 |
| `JudgePromptCard` (slide 3) | Task 7 |
| Hill-climbing mountain (slide 2) | Task 8 |
| "The new layer" logos (slide 1) | Task 9 |
| `verifiability-split.mmd` (slide 7) | Task 10 |
| `invoice-pipeline.mmd` (slide 8) | Task 11 |
| `stakes-asymmetric.mmd` (slide 9) | Task 12 |
| `nl2sql-flow.mmd` (slide 10) | Task 13 |
| `agent-gym-arch.mmd` (slide 13) | Task 14 |
| Speaker notes (verbatim from outline) | Each task's slide-md replacement includes the `<!-- ... -->` block |
| Mermaid dark theme config | Task 1 frontmatter |
| Build order (centerpieces first) | Tasks 1 → 2 → 3 → 4 (scaffold → anchor → reference → contrast), then supporting components, then Mermaid, then polish |
| Export & deliverables | Task 16 |

All spec sections covered. No outstanding gaps.
