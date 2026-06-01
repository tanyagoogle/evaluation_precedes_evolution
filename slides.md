---
theme: default
title: Evaluation Precedes Evolution
info: |
  Web Directions AI Engineer, Sydney — 2026-06-02
  Tanya Dixit
canvasWidth: 1920
aspectRatio: 16/9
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
    fontSize: '22px'
class: text-white
highlighter: shiki
lineNumbers: false
drawings:
  persist: false
transition: fade
layout: none
---

<style>
@import './style.css';
</style>

<div class="newlayer-root">
  <div class="prompt">$ rubrics --inventory --layer agent-evolution</div>
  <div class="title-hd">the new layer</div>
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

  <div class="tagline">different names — <span class="emphasis">same shape</span></div>
</div>

<style scoped>
.newlayer-root {
  width: 100%; height: 100%;
  background: var(--bg);
  padding: 40px 60px;
  box-sizing: border-box;
  display: flex; flex-direction: column; gap: 18px;
  font-family: var(--font-mono); color: var(--text);
}
.prompt { color: var(--accent-green); font-size: 22px; }
.title-hd { font-size: 64px; color: var(--text); font-weight: 700; letter-spacing: -1px; }
.subtitle { font-size: 22px; color: var(--text-muted); }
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
  display: flex; flex-direction: column; gap: 6px; justify-content: center;
}
.box-name { font-size: 36px; color: var(--accent-blue); font-weight: 600; }
.box-meta { font-size: 18px; color: var(--text-muted); letter-spacing: 1px; }
.tagline { font-size: 28px; color: var(--text); text-align: center; font-style: italic; }
.emphasis { color: var(--accent-orange); font-style: normal; font-weight: 700; }
</style>

<!--
# 0:00 — Opening: agents are the floor, not the topic
"A year ago, the work was shipping an agent that did the thing correctly once. Customer support, coding, document processing, data extraction — pick your domain. That's table stakes now.

Today the work has moved one floor up. Your agent doesn't just do the thing anymore. It improves itself at doing the thing. GEPA. ReasoningBank. OpenAI's prompt optimizer. Memory accumulation. Agent swarms. Different names, same shape: your agent improves itself in production, without you in the loop."
-->

---
layout: none
title: Hill-climbing on a rubric
---

<div class="mountain-root">
  <div class="prompt">$ rubrics --observe</div>
  <svg viewBox="0 0 800 460" preserveAspectRatio="xMidYMid meet">
    <polygon points="80,400 400,80 720,400" fill="#161b22" stroke="#30363d" stroke-width="2"/>
    <path d="M 80 400 L 200 330 L 280 280 L 340 220 L 390 130 L 400 80" stroke="#7ee787" stroke-width="2" stroke-dasharray="4 6" fill="none"/>
    <line x1="400" y1="80" x2="400" y2="30" stroke="#f0883e" stroke-width="2"/>
    <polygon points="400,30 460,40 400,55" fill="#f0883e"/>
    <text x="470" y="50" font-family="JetBrains Mono, monospace" font-size="22" fill="#f0883e" font-weight="700">rubric</text>
    <circle cx="340" cy="220" r="9" fill="#79c0ff"/>
    <text x="318" y="252" font-family="JetBrains Mono, monospace" font-size="18" fill="#79c0ff" text-anchor="end">your agent</text>
    <line x1="40" y1="400" x2="760" y2="400" stroke="#30363d" stroke-width="1"/>
  </svg>
  <div class="tagline">your agent climbs whatever you point it at.</div>
</div>

<style scoped>
.mountain-root {
  width: 100%; height: 100%;
  background: var(--bg);
  padding: 40px 60px;
  box-sizing: border-box;
  display: flex; flex-direction: column; justify-content: center; gap: 18px;
  font-family: var(--font-mono); color: var(--text);
}
.prompt { color: var(--accent-green); font-size: 22px; }
svg { width: 100%; max-height: 70vh; height: auto; }
.tagline { font-size: 32px; color: var(--text); text-align: center; font-style: italic; }
</style>

<!--
# 0:35 — Hill-climbing on a rubric
"Every one of those self-improvement loops is hill-climbing on a rubric. Here is what nobody is talking about: over the last twenty months, frontier model capability climbed seven times faster than reliability. That is not a model failure. That is a rubric failure. We wrote rubrics that scored capability and ignored reliability — and the agents got exactly what we asked for. Today: how to ask for the right thing."
-->

---
layout: none
title: Vague judge prompt
---

<JudgePromptCard />

<!--
# 2:30 — Vague judge prompt (the problem made literal)
"Quick clarification before we go further. The judge is not the rubric. The judge is the LLM that reads the rubric and renders a verdict. The rubric is the thing the judge climbs.
And here's the uncomfortable part: in most production agent systems, the rubric is a paragraph. Sometimes a sentence. Sometimes a vibe.
When the rubric is vague, capability gains don't disappear — they compound. Each round of self-improvement makes the agent more confidently wrong. The system gets better at maximizing your bad metric. That's the paradox of self-evolution: more compute, more iterations, more — worse."
-->

---
layout: none
title: Thesis — Evaluation Precedes Evolution
---

<AnchorCard variant="thesis" />

<!--
# 4:00 — Anchor card (thesis): "Evaluation Precedes Evolution"
Click to this slide right after the "more confidently wrong" line.
Beat. Read aloud: "Evaluation precedes evolution. Before you build the loop, build the rubric."
-->

---
layout: none
title: The framework (3-axis grid)
---

<ReferenceCards />

<!--
# 4:00 — Reference cards (framework reveal)
"Here's the claim. Every agent task lives somewhere in a three-axis space. Where it lives tells you what shape the rubric has to be.
Three axes. Verifiability — can you check correctness without a human? Horizon — how many steps before you can score anything? Stakes — what happens when the agent is wrong: recoverable, expensive, or unfixable?
Every agent has coordinates. Most rubrics ignore at least two of them.
Take twenty seconds. Find your agent on this grid."
[DELIBERATE 20-SECOND PAUSE — do not fill the silence.]
-->

---
layout: none
title: Axis 1 — Verifiability
---

<div class="diag-root">
  <div class="diag-header">
    <span class="prompt">$</span>
    <span class="title-hd">Axis 1 — verifiability</span>
    <span class="principle">→ deterministic checks before semantic ones</span>
  </div>

```mermaid {scale: 1.15}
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
  width: 100%; height: 100%;
  background: var(--bg);
  padding: 40px 60px;
  box-sizing: border-box;
  display: flex; flex-direction: column; gap: 24px;
  font-family: var(--font-mono); color: var(--text);
}
.diag-header { display: flex; align-items: baseline; gap: 14px; border-bottom: 1px dashed var(--border); padding-bottom: 12px; }
.prompt { color: var(--accent-green); font-size: 22px; }
.title-hd { font-size: 32px; color: var(--text); font-weight: 600; }
.principle { font-size: 18px; color: var(--accent-orange); margin-left: auto; }
.diag-footer { font-size: 24px; color: var(--text-muted); border-top: 1px dashed var(--border); padding-top: 16px; line-height: 1.6; }
</style>

<!--
# 5:15 — Axis 1: Verifiability (invoice processing)

# SETUP (≈30s, before launching into the axis) — bridge from the cube
"I'm going to walk one dot through all three axes — methodology, not domain. I'm picking invoice processing because it's what I work on, and every axis is vivid in regulated finance.

Quick picture. A PDF lands in the system — usually an invoice, often a work authorization form alongside it, sometimes an email thread for context. A pipeline classifies the documents, extracts structured data, validates against business rules, and decides one of three things: pay it, reject it, or escalate to a human.

The cost shape is asymmetric. Wrong-pay is money out the door and an audit finding. Wrong-reject is an angry vendor and manual review work. Same agent, very different blast radii.

Apply the method to your own dot at the end."

# AXIS 1 proper
"Verifiability of invoice processing is split. Some things are deterministically checkable — does the ABN tax ID checksum? Do line items sum to the total? Is the vendor on our approved list? Other things aren't — did the agent correctly interpret an ambiguous service date on a work authorization form?
For the rubric: stack deterministic checks first. Checksum, schema, calculation totals — pure Python before any LLM. The LLM judge only fires for things that genuinely can't be checked deterministically.
Skip the deterministic layer and let the LLM judge score everything, and you'll spend tokens learning what a regex could've told you for free. Worse: the LLM judge will happily score a maths error as '8/10, looks reasonable.'"
→ Principle 1: deterministic checks before semantic ones.

# AXIS 3 callback hook
# When you reach Axis 3, open with: "Remember the asymmetry I named at the start — wrong-pay versus wrong-reject. Here's what that means for the rubric." Then go into the Axis 3 script. The seed you plant in the SETUP above pays off here.
-->

---
layout: none
title: Axis 2 — Horizon
---

<div class="horizon-root">
  <div class="diag-header">
    <span class="prompt">$</span>
    <span class="title-hd">Axis 2 — horizon</span>
    <span class="principle">→ name failure modes · score at every stage</span>
  </div>

  <div class="pipeline">
    <div class="stage">
      <div class="stage-num">01</div>
      <div class="stage-name">Classify</div>
      <div class="stage-rubric">doc-type confidence</div>
    </div>
    <div class="arrow">→</div>
    <div class="stage">
      <div class="stage-num">02</div>
      <div class="stage-name">Extract</div>
      <div class="stage-rubric">field completeness</div>
    </div>
    <div class="arrow">→</div>
    <div class="stage">
      <div class="stage-num">03</div>
      <div class="stage-name">Validate</div>
      <div class="stage-rubric">schema + checksums</div>
    </div>
    <div class="arrow">→</div>
    <div class="stage">
      <div class="stage-num">04</div>
      <div class="stage-name">Calculate</div>
      <div class="stage-rubric">total reconciliation</div>
    </div>
    <div class="arrow">→</div>
    <div class="stage">
      <div class="stage-num">05</div>
      <div class="stage-name">Match Vendor</div>
      <div class="stage-rubric">approved-list lookup</div>
    </div>
    <div class="arrow">→</div>
    <div class="stage">
      <div class="stage-num">06</div>
      <div class="stage-name">Apply Rules</div>
      <div class="stage-rubric">rule-trigger trace</div>
    </div>
    <div class="arrow">→</div>
    <div class="stage">
      <div class="stage-num">07</div>
      <div class="stage-name">Transform</div>
      <div class="stage-rubric">taxonomy correctness</div>
    </div>
    <div class="arrow">→</div>
    <div class="stage">
      <div class="stage-num">08</div>
      <div class="stage-name">Output</div>
      <div class="stage-rubric">format spec</div>
    </div>
    <div class="arrow">→</div>
    <div class="stage audit">
      <div class="stage-num">09</div>
      <div class="stage-name">Audit</div>
      <div class="stage-rubric">every decision logged</div>
    </div>
  </div>

  <div class="diag-footer">
    Named failure modes <strong>per stage</strong>. A scalar score at the end is a thermometer — what you need is a dashboard.
  </div>
</div>

<style scoped>
.horizon-root {
  width: 100%; height: 100%;
  background: var(--bg);
  padding: 60px 60px 50px;
  box-sizing: border-box;
  display: flex; flex-direction: column; gap: 50px;
  font-family: var(--font-mono); color: var(--text);
}
.diag-header { display: flex; align-items: baseline; gap: 22px; border-bottom: 1px dashed var(--border); padding-bottom: 20px; }
.prompt { color: var(--accent-green); font-size: 24px; }
.title-hd { font-size: 36px; color: var(--text); font-weight: 600; }
.principle { font-size: 20px; color: var(--accent-orange); margin-left: auto; }
.diag-footer { font-size: 22px; color: var(--text-muted); border-top: 1px dashed var(--border); padding-top: 24px; }
.diag-footer strong { color: var(--accent-orange); font-weight: 700; }

.pipeline {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 4px;
}
.stage {
  flex: 1;
  background: var(--bg-elevated);
  border: 1px solid var(--border-strong);
  border-top: 3px solid var(--accent-green);
  border-radius: 6px;
  padding: 24px 14px;
  display: flex;
  flex-direction: column;
  gap: 10px;
  align-items: center;
  text-align: center;
  min-height: 220px;
  justify-content: space-between;
}
.stage.audit {
  border-top-color: var(--accent-orange);
}
.stage-num {
  font-size: 28px;
  color: var(--accent-blue);
  font-weight: 700;
  letter-spacing: 1px;
}
.stage-name {
  font-size: 22px;
  color: var(--text);
  font-weight: 600;
  line-height: 1.2;
}
.stage-rubric {
  font-size: 14px;
  color: var(--accent-green);
  line-height: 1.4;
  font-weight: 500;
}
.arrow {
  color: var(--accent-green);
  font-size: 28px;
  font-weight: 700;
  opacity: 0.7;
  flex-shrink: 0;
}
</style>

<!--
# 7:00 — Axis 2: Horizon
"Horizon for invoice processing is medium-to-long. A single invoice runs through nine stages — classify, extract, validate, transform, output, audit. Each stage's output is the next stage's input. By stage 9, an error from stage 2 has compounded silently.
For the rubric: you can't only score the final output. Score failures explicitly at every stage. Don't ask 'did the final decision come out right' — ask 'did stage 4's calculation validation actually run' and 'did stage 7's transformer use the correct taxonomy.' Named failure modes per stage.
Without per-stage rubrics, when the final output is wrong, you have no signal about where it went wrong. Self-improving systems need that locality. A scalar score at the end is a thermometer — what you need is a dashboard."
→ Principle 2: name failure modes — and score them at every stage.
-->

---
layout: none
title: Axis 3 — Stakes
---

<div class="stakes-root">
  <div class="diag-header">
    <span class="prompt">$</span>
    <span class="title-hd">Axis 3 — stakes</span>
    <span class="principle">→ asymmetric verification · tie to business metric</span>
  </div>

  <div class="stakes-body">

```mermaid {scale: 1.1}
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
  width: 100%; height: 100%;
  background: var(--bg);
  padding: 40px 60px;
  box-sizing: border-box;
  display: flex; flex-direction: column; gap: 20px;
  font-family: var(--font-mono); color: var(--text);
}
.diag-header { display: flex; align-items: baseline; gap: 14px; border-bottom: 1px dashed var(--border); padding-bottom: 12px; }
.prompt { color: var(--accent-green); font-size: 22px; }
.title-hd { font-size: 32px; color: var(--text); font-weight: 600; }
.principle { font-size: 18px; color: var(--accent-orange); margin-left: auto; }
.stakes-body { flex: 1; display: grid; grid-template-columns: 1.4fr 1fr; gap: 32px; align-items: center; }
.metric-callout {
  background: var(--bg-elevated);
  border: 1px solid var(--border);
  border-left: 3px solid var(--accent-orange);
  border-radius: 8px;
  padding: 20px 24px;
  display: flex; flex-direction: column; gap: 10px;
}
.callout-title { font-size: 20px; color: var(--accent-orange); text-transform: uppercase; letter-spacing: 2px; }
.callout-bad { color: #f85149; font-size: 25px; }
.callout-good { color: var(--accent-green); font-size: 25px; }
.callout-note { font-size: 19px; color: var(--text-muted); border-top: 1px dashed var(--border); padding-top: 10px; margin-top: 4px; line-height: 1.5; }
</style>

<!--
# 8:30 — Axis 3: Stakes
"Remember the asymmetry I named at the start — wrong-pay versus wrong-reject. Here's what that means for the rubric. An invoice approved that shouldn't have been — money out the door, audit finding, regulatory exposure. An invoice flagged that shouldn't have been — annoyed vendor, manual review work. Same agent, very different cost shapes.
For the rubric: asymmetric verification. A 'looks compliant' verdict gets trusted once. A 'looks like a violation' verdict gets run three times independently — only violations confirmed all three times halt the pipeline. Compliant cases have a downstream correction layer that can catch errors. Violations halt hard. Different blast radius, different verification budget.
And the rubric has to point at a business metric, not a proxy. Our metric isn't 'compliance score above 80%' — it's 'percentage of invoices that need no manual intervention.' That's what the business cares about. Compliance score is a proxy that an agent will learn to game."
→ Principle 3: asymmetric verification. Principle 4: tie to business metric.
-->

---
layout: none
title: NL2SQL — same framework, different domain
---

<div class="nl2sql-root">
  <div class="diag-header">
    <span class="prompt">$</span>
    <span class="title-hd">NL2SQL · production</span>
    <span class="principle">same framework, different domain</span>
  </div>

```mermaid {scale: 0.95}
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
      <tbody>
        <tr><td>column / table selection</td><td class="pts">25</td></tr>
        <tr><td>operators &amp; predicates</td><td class="pts">20</td></tr>
        <tr><td>values &amp; functions</td><td class="pts">15</td></tr>
        <tr><td>logical structure</td><td class="pts">15</td></tr>
        <tr><td>joins &amp; subqueries</td><td class="pts">15</td></tr>
        <tr><td>ordering &amp; syntax</td><td class="pts">10</td></tr>
      </tbody>
    </table>
    <div class="bands">
      EQUIVALENT 90+ · MOSTLY_CORRECT 75+ · PARTIALLY_CORRECT 50+ · MOSTLY_WRONG 25+ · COMPLETELY_WRONG &lt;25
    </div>
  </div>
</div>

<style scoped>
.nl2sql-root {
  width: 100%; height: 100%;
  background: var(--bg);
  padding: 32px 50px;
  box-sizing: border-box;
  display: flex; flex-direction: column; gap: 18px;
  font-family: var(--font-mono); color: var(--text);
}
.diag-header { display: flex; align-items: baseline; gap: 14px; border-bottom: 1px dashed var(--border); padding-bottom: 10px; }
.prompt { color: var(--accent-green); font-size: 22px; }
.title-hd { font-size: 30px; color: var(--text); font-weight: 600; }
.principle { font-size: 16px; color: var(--accent-orange); margin-left: auto; }
.scorecard {
  background: var(--bg-elevated);
  border: 1px solid var(--border);
  border-radius: 8px;
  padding: 16px 20px;
}
.sc-title { font-size: 24px; color: var(--accent-orange); margin-bottom: 10px; }
.sc-sub { color: var(--text-muted); }
table { width: 100%; border-collapse: collapse; font-size: 22px; }
table td { padding: 6px 0; color: var(--text); }
table td.pts { color: var(--accent-green); font-weight: 700; text-align: right; width: 70px; }
.bands {
  margin-top: 12px;
  border-top: 1px dashed var(--border);
  padding-top: 10px;
  font-size: 14px;
  color: var(--text-muted);
  text-align: center;
}
</style>

<!--
# 10:00 — NL2SQL (photographable #2)
"Now look at the same principles in a completely different domain. I shipped an NL2SQL evaluator to production. Two layers.
Layer 1: a pure-Python SQLComparator. Normalize keyword case, canonicalize column names, resolve aliases, normalize quotes, collapse whitespace. If the normalized strings match exactly — EQUIVALENT, done. Zero LLM cost. Deterministic first, exactly like Layer 1 of invoice processing.
Layer 2 fires only if Layer 1 fails. And Layer 2 isn't 'rate this 1–10.' It's a 100-point rubric across 6 weighted categories: column/table selection, operators and predicates, values and functions, logical structure, joins and subqueries, ordering and syntax. With verdict bands — EQUIVALENT at 90+, MOSTLY_CORRECT at 75+, PARTIALLY_CORRECT at 50+, MOSTLY_WRONG at 25+, COMPLETELY_WRONG below. Failures named by category, not collapsed into a scalar.
Plus a heuristic fallback that defaults toward DIFFERENT when the LLM judge is unavailable — conservative bias built into the code path.
Here's the line I want you to remember: we didn't build this from the framework. We built the framework from realizing every production rubric we shipped looked like this. The framework is the retrospective rationalization of the moves that actually worked. Which is also why I think it's reusable — every production agent team independently discovers some subset of these principles. The talk just names them."
-->

---
layout: none
title: Contrasts (cube returns)
---

<ContrastPlot />

<!--
# 11:30 — Contrasts (the cube returns, three highlights)
"Two more on the grid — 15 seconds each.
Customer-support refund agent — medium verifiability, medium stakes, asymmetric cost. Lean on asymmetric verification: refund-yes is harder to undo than refund-no.
Multi-step coding agent — variable verifiability, long horizon, high stakes in prod. All four principles matter, and your business metric isn't 'tests pass,' it's 'PR doesn't get reverted within 7 days.'
Same four principles every time. Different weights, set by where your agent sits on this grid."
-->

---
layout: none
title: Principles checklist
---

<PrinciplesChecklist />

<!--
# 12:00 — Principles checklist (photographable #3)
"Roll it all into a checklist you can apply this afternoon. Four things. Each one dropped out of an axis during the walkthrough — they're consequences, not preferences.
One: deterministic checks before semantic ones.
Two: name failure modes — and score them at every stage.
Three: asymmetric verification — verdict costs aren't symmetric, so the verification budget shouldn't be either.
Four: tie to a business metric, not a proxy."
DO NOT read the slide aloud. The audience can read. Use the time to gesture at the three axis columns and say "and these all dropped out of your agent's position on the grid."
-->

---
layout: none
title: agent_gym — principles wired
---

<div class="diag-root">
  <div class="diag-header">
    <span class="prompt">$</span>
    <span class="title-hd">agent_gym — all four principles, wired</span>
    <span class="principle">Dixit &amp; Omran · production · regulated finance · 2026-05-05</span>
  </div>

  <div class="quad-grid">
    <div class="quad">
      <div class="quad-head">
        <span class="quad-num">1</span>
        <span class="quad-title">DETERMINISTIC FIRST</span>
      </div>
      <ul class="quad-body">
        <li>Rubric lives in two files (YAML + Markdown) — versioned in git, like code</li>
        <li>Pure-Python checks run before any LLM judge fires</li>
      </ul>
    </div>
    <div class="quad">
      <div class="quad-head">
        <span class="quad-num">2</span>
        <span class="quad-title">NAME FAILURE MODES AT EVERY STAGE</span>
      </div>
      <ul class="quad-body">
        <li>9-stage pipeline emits one structured artifact per stage</li>
        <li>Each stage's failures scored separately — never collapsed to one end-scalar</li>
      </ul>
    </div>
    <div class="quad">
      <div class="quad-head">
        <span class="quad-num">3</span>
        <span class="quad-title">ASYMMETRIC VERIFICATION</span>
      </div>
      <ul class="quad-body">
        <li>Suspected violations get triple-checked; compliant verdicts trusted once</li>
        <li>Verification sequence enforced in Python, not the prompt — can't be skipped</li>
      </ul>
    </div>
    <div class="quad">
      <div class="quad-head">
        <span class="quad-num">4</span>
        <span class="quad-title">BUSINESS METRIC, NOT A PROXY</span>
      </div>
      <ul class="quad-body">
        <li>Target: % of invoices needing no manual review</li>
        <li>NOT "compliance score ≥ 80%" — the proxy the agent would game</li>
      </ul>
    </div>
  </div>

  <div class="tagline-gym">We didn't design it from these principles. We landed there iteratively. We paid the tuition. You don't have to.</div>
</div>

<style scoped>
.diag-root {
  width: 100%; height: 100%;
  background: var(--bg);
  padding: 32px 50px;
  box-sizing: border-box;
  display: flex; flex-direction: column; gap: 16px;
  font-family: var(--font-mono); color: var(--text);
}
.diag-header { display: flex; align-items: baseline; gap: 14px; border-bottom: 1px dashed var(--border); padding-bottom: 10px; }
.prompt { color: var(--accent-green); font-size: 22px; }
.title-hd { font-size: 30px; color: var(--text); font-weight: 600; }
.principle { font-size: 16px; color: var(--text-muted); margin-left: auto; }

.quad-grid {
  flex: 1;
  display: grid;
  grid-template-columns: 1fr 1fr;
  grid-template-rows: 1fr 1fr;
  gap: 16px;
  min-height: 0;
}
.quad {
  background: var(--bg-elevated);
  border: 1px solid var(--border);
  border-radius: 6px;
  padding: 16px 20px;
  display: flex; flex-direction: column; gap: 10px;
  min-height: 0;
}
.quad-head { display: flex; align-items: baseline; gap: 12px; }
.quad-num {
  color: var(--accent-orange);
  font-weight: 700;
  font-size: 28px;
  font-family: var(--font-mono);
  line-height: 1;
}
.quad-title {
  color: var(--text);
  font-weight: 600;
  font-size: 18px;
  letter-spacing: 0.04em;
}
.quad-body {
  margin: 0;
  padding-left: 18px;
  color: var(--text);
  font-size: 16px;
  line-height: 1.5;
  list-style: square;
}
.quad-body li { margin-bottom: 6px; }
.quad-body li:last-child { margin-bottom: 0; }

.tagline-gym {
  font-size: 20px;
  color: var(--accent-green);
  font-style: italic;
  text-align: center;
  border-top: 1px dashed var(--border);
  padding-top: 12px;
}
</style>

<!--
# 14:30 — agent_gym callback (walk the 4 quadrants in order)
"Briefly — a system Pouya Omran and I shipped called agent_gym wires all four principles into one production architecture. Pouya built invoice processing — the system you've been hearing about for the last nine minutes. One slide, walk the quadrants.

Top-left, deterministic first: the rubric lives in two files — YAML and Markdown — versioned in git like code. Pure-Python checks run before any LLM judge fires.

Top-right, named failure modes at every stage: the 9-stage pipeline emits one structured artifact per stage. Each stage's failures are scored separately, never collapsed into one end-scalar.

Bottom-left, asymmetric verification: suspected violations get triple-checked. Compliant verdicts trusted once. And the verification sequence is enforced in Python, not the prompt — it can't be skipped.

Bottom-right, business metric: we optimize for the percentage of invoices needing no manual review. Not a compliance score the agent would learn to game.

We didn't design it from these principles. We landed there iteratively, over a year. Which is partly why I'm here. We paid the tuition. You don't have to."
-->

---
layout: none
title: Close — Evaluation Precedes Evolution
---

<AnchorCard variant="closing" />

<!--
# 16:30 — Close (bookend): "Evaluation Precedes Evolution"
"If you take one thing from this: your agent is climbing whatever you point it at. Make sure you're pointing it at something worth climbing.
Evaluation precedes evolution. Build the rubric first. The agent will follow.
I'm Tanya. Invoice processing — the system I kept coming back to — was built with Pouya Omran. Find both of us in the hallway. Slides will be on the conference site. Q&A?"
-->
