# Evaluation Precedes Evolution

> Rubrics as the load-bearing infrastructure of self-improving agents.

Slides for Tanya Dixit's talk at **Web Directions AI Engineer** (Sydney, 2026-06-02). Built with [Slidev](https://sli.dev).

The talk argues: every self-evolving agent system (GEPA, ReasoningBank, OpenAI's prompt optimizer, memory accumulation, swarms) is hill-climbing on a judge — and the judge's fitness function is the rubric. Most production rubrics are a paragraph or a vibe. Capability gains on a vague rubric compound into confident wrongness. The talk walks a 3-axis framework (verifiability × horizon × stakes), grounds it in two production examples (invoice processing, NL2SQL), and lands on five principles you can apply this afternoon.

## Watch / read

- **PDF:** [`slides-export.pdf`](slides-export.pdf) — for offline / conference distribution
- **PPTX:** [`slides-export.pptx`](slides-export.pptx) — AV-room fallback
- **Speaker script + design notes:** [`docs/`](docs/)

## Develop

```bash
npm install
npm run dev       # local preview at http://localhost:12445
npm run export    # rebuild PDF
npm run build     # static SPA in dist/
```

## Layout

```
.
├── slides.md              # the deck (Slidev: --- separates slides)
├── style.css              # dev-terminal palette (CSS variables)
├── components/            # Vue SFCs for bespoke slides
│   ├── AnchorCard.vue         # slides 4 & 14 (thesis + closing)
│   ├── ReferenceCards.vue     # slide 6 (8 agent cards, hero invoice 2×2)
│   ├── ContrastPlot.vue       # slide 11 (2D scatter, stakes = dot area)
│   ├── ProofPoint.vue         # slide 5 (one of three evidence columns)
│   ├── PrinciplesChecklist.vue  # slide 12
│   └── JudgePromptCard.vue    # slide 3 (faux "rate 1–10" prompt mockup)
└── docs/
    ├── outline.md         # speaker script with per-slide timing
    ├── design.md          # visual identity, slide-by-slide map, build order
    └── plan.md            # task-by-task implementation plan
```

## Aesthetic

Dark terminal: bg `#0d1117`, mono `JetBrains Mono`, accent green `#7ee787` (prompts), orange `#f0883e` (hero highlights), blue `#79c0ff` (axis labels). All defined as CSS variables in `style.css`.

## Citations

- **OpenAI Self-Evolving Agents Cookbook** — [developers.openai.com](https://developers.openai.com/cookbook/examples/partners/self_evolving_agents/autonomous_agent_retraining)
- **ReasoningBank** — Ouyang et al., [arXiv:2509.25140](https://arxiv.org/abs/2509.25140)
- **Princeton Reliability** — Rabanser et al., [arXiv:2602.16666](https://arxiv.org/abs/2602.16666) · [dashboard](https://hal.cs.princeton.edu/reliability)

## License

Slides released under CC-BY-4.0. Code under MIT.
