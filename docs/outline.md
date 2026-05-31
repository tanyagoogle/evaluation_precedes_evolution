# Talk Outline — Evaluation Precedes Evolution

**Speaker:** Tanya Dixit
**Venue:** Web Directions AI Engineer (Sydney), 2026-06-02
**Length:** 20 min + 5 min Q&A
**Title:** Evaluation Precedes Evolution: Rubrics as the Load-Bearing Infrastructure of Self-Improving Agents

---

## At a glance

| Section | Time | Slides | Beat |
|---|---|---|---|
| 1 — Opening | 0:00–2:00 | 2 | Hook: the agent stack grew an evolution loop. Every system is hill-climbing on a judge |
| 2 — Thesis | 2:00–4:00 | 2 | Judge ≠ rubric. Rubric is what the judge climbs. Vague rubrics → confidently wrong agents |
| 3 — Evidence | 4:00–6:00 | 1 | Three fast proof-points (OpenAI optimizer, ReasoningBank, Princeton 18-mo) |
| 4 — Framework | 6:00–14:00 | 5–6 | 3D rubric space (verifiability × horizon × stakes). Cube. Invoice processing deep walk. NL2SQL concrete rubric. Quick contrasts |
| 5 — Principles | 14:00–16:30 | 1 | Five-point checklist (recall, not reveal) |
| 6 — Agent_gym | 16:30–18:30 | 1 | The principles wired into one production system |
| 7 — Close | 18:30–20:00 | 1 | Bookend the anchor phrase. Open Q&A |

**Anchor phrase (appears at minute 4 and minute 19):** *"Evaluation precedes evolution."*

**The audience-engagement moment (don't rush):** "Find your agent on this cube" at 6:50. 20-second pause.

**Photographable slides:** the reference cube (6:50), the NL2SQL rubric (12:00), the principles checklist (14:00).

---

## Section 1 — Opening (0:00–2:00) · 2 slides

### Speaker script

> "In the last twelve months, the agent stack quietly grew a new layer. Above the model, above the tools, above the scaffold — there's now an *evolution loop*. GEPA. ReasoningBank. OpenAI's prompt optimizer. Memory accumulation. Agent swarms. Different names, same shape: your agent now improves itself in production, without you in the loop."

[Beat. Click to slide 2.]

> "Every one of those systems is doing the same thing: **hill-climbing on a judge**. And the judge has a fitness function. Today I want to talk about that fitness function — because nobody is looking at it, and it's where everything goes wrong."

### Visuals
- **Slide 1.1:** Logos / names of GEPA, ReasoningBank, OpenAI prompt optimizer, agent swarms — all under the tag "the new layer."
- **Slide 1.2:** A mountain with a flag at the top labeled "judge," a small agent climbing toward it. Tagline: *"Your agent climbs whatever you point it at."*

---

## Section 2 — Thesis (2:00–4:00) · 2 slides

### Speaker script

> "Quick clarification before we go further. The judge is not the rubric. The judge is the LLM that reads the rubric and renders a verdict. The rubric is *the thing the judge climbs*. And here's the uncomfortable part: in most production agent systems, the rubric is a paragraph. Sometimes a sentence. Sometimes a vibe."

[Click to slide 2.2 — show a typical LLM-as-judge prompt.]

> "When the rubric is vague, capability gains don't disappear — they compound. Each round of self-improvement makes the agent *more confidently wrong*. The system gets better at maximizing your bad metric. That's the paradox of self-evolution: more compute, more iterations, more — worse."

[Click to slide 2.3 — the anchor card.]

> "Evaluation precedes evolution. Before you build the loop, build the rubric."

### Visuals
- **Slide 2.1:** Literal screenshot of a typical LLM-as-judge prompt: *"Rate this response from 1–10 for helpfulness."* Underline that line in red.
- **Slide 2.2:** Anchor card — **"Evaluation Precedes Evolution"** in large type. This slide returns at minute 19.

---

## Section 3 — Evidence (4:00–6:00) · 1 slide, fast

### Speaker script

> "Three quick proof-points from the past year. Each one tells the same story from a different angle: the field already knows the rubric matters, even when it doesn't say so explicitly.
>
> **One — OpenAI's own self-evolving agents cookbook.** Their reference implementation for autonomous agent retraining shows a prompt regressing from 0.805 to 0.720 in a single iteration. Their fix? A `revert_to_version` method, baked into the reference code. The lesson is in their own example: rubric versioning is non-optional, even at OpenAI.
>
> **Two — ReasoningBank.** Google and UIUC, late 2025. A memory framework that learns from both successes and failures, judged without ground truth. **It works** — up to 20% relative improvement on WebArena. But buried in their own Appendix C, Figure 13, is the catch: as you retrieve *more* memory items, success rate *drops* — peak at one item (49.7%), then 46.0, 45.5, 44.4 as k climbs. Their own words: *"excessive experiences may introduce conflicts or noise."* Memory only helps as much as your judge is consistent. And their robustness analysis only covers random label noise — not the systematic biases real LLM judges actually exhibit. **The rubric is doing the work. Memory just amplifies it.**
>
> **Three — Princeton's reliability paper, February 2026.** They evaluated 14 frontier models across two benchmarks over 20 months. **Accuracy gained at 0.21 per year. Reliability gained at 0.03 per year.** A seven-times divergence. We've been measuring the wrong axis."

### Visual — Slide 3
Three columns:
1. **OpenAI** | cookbook logo | `revert_to_version()` code snippet | "0.805 → 0.720" with a red arrow down
2. **ReasoningBank** | Google/UIUC logos | mini chart from Figure 13: SR vs retrieval count, showing 49.7 → 44.4 as k goes 1→4 | one-line: "their own appendix: more memory, worse performance"
3. **Princeton** | "Towards a Science of AI Agent Reliability" | **0.21 acc/yr vs 0.03 rel/yr** | 7× headline

### Citations (locked)
- **OpenAI:** [Self-Evolving Agents cookbook](https://developers.openai.com/cookbook/examples/partners/self_evolving_agents/autonomous_agent_retraining), Shikhar Kwatra et al., OpenAI. Reference run shows Section 7.1 going 0.805 (v0) → 0.720 (v1) → 0.762 (v2). Includes `VersionedPrompt.revert_to_version` method. `MAX_OPTIMIZATION_RETRIES = 3`. Four-grader rubric: 2 Python deterministic + cosine similarity + LLM-as-judge at 0.85 threshold. Domain: regulated healthcare (FDA CMC pharma documents).
- **ReasoningBank:** Ouyang et al., "ReasoningBank: Scaling Agent Self-Evolving with Reasoning Memory," arXiv:2509.25140. UIUC + Google Cloud AI Research. Distills strategies from self-judged successes AND failures, no ground-truth labels. Headline gains: +4.6 to +8.3 absolute SR points on WebArena, +20% relative SR, +16% fewer steps. SWE-Bench-Verified: 54.0 → 57.4. **Key citation for the talk: Appendix C.1, Figure 13, p. 26 — retrieval-count ablation shows non-monotonic SR (0 items: 39.0; 1: 49.7; 2: 46.0; 3: 45.5; 4: 44.4) with author quote: "excessive experiences may introduce conflicts or noise."** Also: robustness study (Fig 8, p. 11) tests only independent Bernoulli label flips, not the systematic biases real judges exhibit. Limitations p. 30 admits judge errors propagate. If pushed back in Q&A, the response is: "the paper shows robustness to random noise — real judges have systematic biases the study doesn't simulate."
- **Princeton:** Rabanser, Kapoor, Kirgis, Liu, Utpala, Narayanan, "Towards a Science of AI Agent Reliability," arXiv:2602.16666 (Feb 24, 2026). 14 models, May 2024 → Jan 2026. Two benchmarks: AIAG and τ-bench. Accuracy slope **0.21/yr** (both benchmarks). Reliability slope **0.03/yr** on AIAG, **0.10/yr** on τ-bench. 12 metrics across 4 dimensions: consistency, robustness, predictability, safety. Interactive dashboard: https://hal.cs.princeton.edu/reliability

---

## Section 4 — Framework (6:00–14:00) · 5–6 slides · THE CENTERPIECE

### 4A — Setup + reference cube (6:00–7:00)

#### Speaker script
> "Here's the claim. Every agent task lives somewhere in a three-dimensional space. Where it lives tells you what shape the rubric has to be.
>
> Three axes. **Verifiability** — can you check correctness without a human? **Horizon** — how many steps before you can score anything? **Stakes** — what happens when the agent is wrong: recoverable, expensive, or unfixable?
>
> Every agent has coordinates. Most rubrics ignore at least two of them."

[Click to reference cube slide.]

> "Take twenty seconds. Find your agent on this cube."

[**DELIBERATE 20-SECOND PAUSE.** Do not fill the silence. This is the audience-engagement moment.]

#### Visual
- **Slide 4.1 (the reference cube — photographable):** 3D cube with each axis labeled as a spectrum:
  - Verifiability: *parser-checkable ←→ judgment-only*
  - Horizon: *single step ←→ multi-day trajectory*
  - Stakes: *recoverable ←→ irreversible*
  - **6–8 reference dots plotted:** nl2sql, RAG-with-judge, customer-support refund, marketing copy, coding agent (Claude Code / Cursor), voice agent, invoice processing, autonomous research

### 4B — Deep walkthrough: invoice processing (7:00–12:00)

#### Setup (15 seconds)
> "I'm going to walk one dot through all three axes — methodology, not domain. I'm picking invoice processing because it's what I work on and every axis is vivid in regulated finance. Apply the method to your own dot at the end."

#### Axis 1: Verifiability (7:15–9:00)

> "Verifiability of invoice processing is *split*. Some things are deterministically checkable — does the ABN tax ID checksum? Do line items sum to the total? Is the vendor on our approved list? Other things aren't — did the agent correctly interpret an ambiguous service date on a work authorization form?
>
> For the rubric: **stack deterministic checks first.** Checksum, schema, calculation totals — pure Python before any LLM. The LLM judge only fires for things that genuinely can't be checked deterministically.
>
> Skip the deterministic layer and let the LLM judge score everything, and you'll spend tokens learning what a regex could've told you for free. Worse: the LLM judge will happily score a maths error as '8/10, looks reasonable.'"

**→ Principle 1: deterministic checks before semantic ones.**

**Visual — Slide 4.2:** Split-rubric diagram. Layer 1 deterministic (checksum, schema, totals) → Layer 2 LLM judge (ambiguous fields only). Show the bandwidth saved.

#### Axis 2: Horizon (9:00–10:30)

> "Horizon for invoice processing is medium-to-long. A single invoice runs through nine stages — classify, extract, validate, transform, output, audit. Each stage's output is the next stage's input. By stage 9, an error from stage 2 has compounded silently.
>
> For the rubric: you can't only score the final output. **Score failures explicitly at every stage.** Don't ask 'did the final decision come out right' — ask 'did stage 4's calculation validation actually run' and 'did stage 7's transformer use the correct taxonomy.' Named failure modes per stage.
>
> Without per-stage rubrics, when the final output is wrong, you have no signal about *where* it went wrong. Self-improving systems need that locality. A scalar score at the end is a thermometer — what you need is a dashboard."

**→ Principle 2: score failures explicitly. Principle 3: multi-dimensional.**

**Visual — Slide 4.3:** The 9-stage pipeline with a small rubric attached to each stage. Highlight: the rubric is multi-dimensional because the agent is multi-stage.

#### Axis 3: Stakes (10:30–12:00)

> "Stakes here are high and asymmetric. An invoice approved that shouldn't have been — money out the door, audit finding, regulatory exposure. An invoice flagged that shouldn't have been — annoyed vendor, manual review work. Same agent, very different cost shapes.
>
> For the rubric: **asymmetric verification.** A 'looks compliant' verdict gets trusted once. A 'looks like a violation' verdict gets run three times independently — only violations confirmed all three times halt the pipeline. Compliant cases have a downstream correction layer that can catch errors. Violations halt hard. Different blast radius, different verification budget.
>
> And the rubric has to **point at a business metric, not a proxy.** Our metric isn't 'compliance score above 80%' — it's 'percentage of invoices that need no manual intervention.' That's what the business cares about. Compliance score is a proxy that an agent will learn to game."

**→ Principle 4: asymmetric verification. Principle 5: tie to business metric.**

**Visual — Slide 4.4:** Asymmetric verification flowchart (compliant → 1×, violation → 3×) plus a small "proxy vs business metric" callout.

### 4C — NL2SQL: the framework in production code (12:00–13:30)

#### Speaker script
> "Now look at the same principles in a completely different domain. I shipped an NL2SQL evaluator to production. Two layers.
>
> **Layer 1: a pure-Python `SQLComparator`.** Normalize keyword case, canonicalize column names, resolve aliases, normalize quotes, collapse whitespace. If the normalized strings match exactly — `EQUIVALENT`, done. Zero LLM cost. Deterministic first, exactly like Layer 1 of invoice processing.
>
> **Layer 2 fires only if Layer 1 fails.** And Layer 2 isn't 'rate this 1–10.' It's a **100-point rubric across 6 weighted categories**: column/table selection, operators and predicates, values and functions, logical structure, joins and subqueries, ordering and syntax. With verdict bands — EQUIVALENT at 90+, MOSTLY_CORRECT at 75+, PARTIALLY_CORRECT at 50+, MOSTLY_WRONG at 25+, COMPLETELY_WRONG below. Failures named by category, not collapsed into a scalar.
>
> Plus a heuristic fallback that defaults toward DIFFERENT when the LLM judge is unavailable — conservative bias built into the code path.
>
> Here's the line I want you to remember: **we didn't build this from the framework. We built the framework from realizing every production rubric we shipped looked like this.** The framework is the retrospective rationalization of the moves that actually worked. Which is also why I think it's reusable — every production agent team independently discovers some subset of these principles. The talk just names them."

#### Visual — Slide 4.5 (photographable — second key slide)
The actual rubric structure on one slide:
- Top half: two-layer flowchart (SQLComparator → LLM judge only on mismatch)
- Bottom half: 6-category scorecard with point weights, verdict bands listed below
- Caption: *NL2SQL evaluator (production)*

### 4D — Quick contrasts (13:30–14:00)

#### Speaker script
> "Two more on the cube — 15 seconds each.
>
> **Customer-support refund agent** — medium verifiability, medium stakes, asymmetric cost. Lean on asymmetric verification: refund-yes is harder to undo than refund-no.
>
> **Multi-step coding agent** — variable verifiability, long horizon, high stakes in prod. All five principles matter, and your business metric isn't 'tests pass,' it's *'PR doesn't get reverted within 7 days.'*
>
> Same five principles every time. Different weights, set by where your agent sits on the cube."

**Visual — Slide 4.6:** Reference cube returns with the three contrast examples highlighted, each showing a tiny "rubric shape" chart (deterministic-share, judge-share, verification-budget).

---

## Section 5 — Principles synthesis (14:00–16:30) · 1 slide

### Speaker script
> "Roll it all into a checklist you can apply this afternoon. Five things. Each came from an axis — they're consequences, not preferences.
>
> **One: deterministic checks before semantic ones.** Anywhere a parser, executor, regex, or schema check fits — put it before the LLM judge. Free compute, sharper signal.
>
> **Two: score failures explicitly.** Name the failure modes. Don't ask 'is this good,' ask 'is this hitting any of these named bad patterns.'
>
> **Three: multi-dimensional, tied to business metrics.** Your rubric should look like a scorecard, not a thermometer. Each dimension should map to something a stakeholder cares about — not a proxy that the agent will learn to game.
>
> **Four: version the rubric itself.** When you change the judge, you've changed the fitness function. Your agent will drift. Treat rubric changes the way you treat schema migrations — version number, changelog, rollback path.
>
> **Five: keep it cheap.** A rubric you can't afford to run in the loop is a rubric that doesn't constrain behavior. Cache aggressively, decompose, run deterministic-first — these are also cost moves."

### Visual — Slide 5 (photographable — third key slide)
The checklist, large, photographable. This is the slide people Tweet.

```
EVALUATION PRECEDES EVOLUTION — RUBRIC CHECKLIST

  1.  Deterministic checks before semantic ones
  2.  Score failures explicitly
  3.  Multi-dimensional, tied to business metrics
  4.  Version the rubric itself
  5.  Keep it cheap

       Apply before you ship a single optimization loop.
```

---

## Section 6 — Agent_gym callback (16:30–18:30) · 1 slide

### Speaker script
> "Briefly — a system my colleague and I shipped called **agent_gym** wires these principles together end-to-end. The rubric isn't a prompt. It's a YAML constitution plus a markdown rules book, both versioned in git like code.
>
> Deterministic checks run as Layer 1 before any LLM judge fires. Layer 3 triple-checks suspected violations but trusts compliant verdicts once — that's the asymmetric verification I described earlier, generalized. The safety loop is enforced in Python, not the prompt, so the LLM can't talk its way past it.
>
> We didn't design it from these principles. We landed there iteratively, over a year. Which is partly why I'm giving this talk. We paid the tuition. You don't have to."

### Visual — Slide 6
One architecture diagram of agent_gym's three layers + the two constitution artifacts (YAML + rules book). Annotate which principle each layer embodies.

---

## Section 7 — Close (18:30–20:00) · 1 slide

### Speaker script
> "If you take one thing from this: your agent is climbing whatever you point it at. Make sure you're pointing it at something worth climbing.
>
> Evaluation precedes evolution. Build the rubric first. The agent will follow.
>
> I'm Tanya. Slides will be on the conference site. Find me in the hallway and tell me about your rubrics. Q&A?"

### Visual — Slide 7 (bookend)
Anchor card returns — **"Evaluation Precedes Evolution"** — with the 5-point checklist running as a sidebar. Same card the audience saw at minute 4 and again at minute 14. Bookend.

---

## Q&A prep — likely questions

- **"How do you actually version a rubric in production?"** — Same as code: git, tagged releases, changelog entries, dual-run new vs old rubric on the same traffic for N days, watch for divergence, roll forward or back.
- **"What about RLHF / preference rankings? Aren't those also rubrics?"** — Yes, exactly. A preference ranking is a single-dimension rubric. Most preference data is noisy because the rubric was implicit. The same principles apply — score failures explicitly, multi-dimensional, tied to business metric.
- **"How do you bootstrap a rubric when you don't have ground truth?"** — Start with deterministic checks (always available — schema, type, existence). Add failure modes as you find them in production. The rubric evolves alongside the agent. It's never finished.
- **"What about LLM-as-judge bias — same model judging itself?"** — Real problem. Mitigations: use a different model family as judge; pair LLM judge with deterministic checks so the LLM judge only handles the residual; sample human review periodically and treat divergence as a rubric bug.
- **"Doesn't this slow down the iteration loop?"** — Initially yes. After the first build, no. A versioned rubric is a fixed asset that pays compounding interest. Vague rubrics make iteration *look* fast but produce drift that you eventually pay for in a production incident.
- **"Doesn't the ReasoningBank paper show their system is robust to judge errors?"** — Their Figure 8 robustness study only tests *independent Bernoulli label flips* — random noise on individual labels. Real LLM judges have *systematic* biases: they mis-rate whole classes of trajectories consistently. The paper doesn't simulate that. And their own Figure 13 shows performance *drops* monotonically as you retrieve more memory items (49.7% at k=1, down to 44.4% at k=4) — their own quote: "excessive experiences may introduce conflicts or noise." The paper's robustness claim is narrower than the marketing.

---

## Production checklist for the speaker

### Artifacts to prepare
- [ ] 13 slides (numbered above)
- [ ] Reference cube graphic with all 6–8 archetype dots labeled and positioned
- [ ] NL2SQL rubric diagram (2-layer + 6-category scorecard) — clean enough to read from the back row
- [ ] Invoice processing 9-stage pipeline diagram with per-stage rubric annotations
- [ ] Agent_gym architecture diagram (3 layers + 2 constitution artifacts)
- [ ] Anchor card slide ("Evaluation Precedes Evolution") with sidebar variant for the closing bookend

### Citations — locked
All three Section 3 citations are confirmed and stat-backed. See Section 3 above for full references. The OpenAI `0.805 → 0.720`, ReasoningBank "memory amplifies the judge," and Princeton `0.21/yr vs 0.03/yr` numbers are all sourced from primary documents and quotable as-is.

### Optional background citation
- Wei et al., "Agentic Reasoning for Large Language Models: Foundations · Evolution · Collaboration," arXiv:2601.12538 (Jan 2026). 135-page survey across 30+ authors (UIUC, Meta, Amazon, Google DeepMind, UCSD, Yale). Three-dimensional framework: foundational / self-evolving / collective multi-agent. Useful for the Section 1 opening if asked in Q&A "is this just your view or a recognized direction?" — point to the survey as evidence self-evolving agents are now a recognized subfield.

### Rehearsal checks
- [ ] Run the talk end-to-end twice with a stopwatch. The 5-minute invoice processing walk and the 90-second NL2SQL contrast are the two sections most likely to run long.
- [ ] Practice the 20-second silence at the reference cube — silence is uncomfortable; train it into a beat.
- [ ] Memorize the opening line, the thesis line ("Each round of self-improvement makes the agent more confidently wrong"), the NL2SQL punchline ("we built the framework from realizing every production rubric we shipped looked like this"), and the closing line. Everything else can be on slides.

### Things to NOT do
- Don't over-explain the failure cases. They're proof-points, not the talk's content. 30 seconds each, then move on.
- Don't apologize for invoice processing being a niche domain. Frame it as "the domain I know, the method is yours."
- Don't read the principles slide aloud — the audience can read. Use that time to gesture at the cube and say "and these all came from your agent's position on this."
- Don't pitch agent_gym. It's evidence, not a sales pitch. 90 seconds, one slide, move on.

---

## Why the structure works (design notes for your own reference)

1. **The framework section is the talk.** Everything before sets it up; everything after consolidates it. The 8 minutes from 6:00 to 14:00 are where the value transfers.
2. **The five principles are not introduced as a flat list.** Each one drops out of an axis during the deep walkthrough. By the time the principles slide appears at minute 14, all five have already been named in context. The principles slide is *recall*, not *reveal* — which is why it can be 2.5 minutes.
3. **The bookend anchor phrase appears three times** (minute 4 thesis card, minute 14 principles sidebar, minute 19 close). Repetition without redundancy: same phrase, different context each time.
4. **Two production examples carry the framework**, not one. Invoice processing (deep) and NL2SQL (concrete code). One alone could be dismissed as anecdote; two from different domains is a pattern.
5. **The "we built the framework from realizing every production rubric looked like this" line is the talk's intellectual honesty moment.** It earns trust — you're not selling a theory, you're surfacing a pattern. Don't cut this line under time pressure.
6. **The reference cube is the audience's tool.** It's also the only slide they'll Tweet that doesn't require words. Make it good.
