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
  font-size: 24px;
  color: var(--text-muted);
  letter-spacing: 1px;
}
.mockup {
  background: var(--bg-elevated);
  border: 1px solid var(--border);
  border-radius: 8px;
  overflow: hidden;
  max-width: 1100px;
}
.mockup-header {
  background: #21262d;
  padding: 14px 20px;
  display: flex;
  align-items: center;
  gap: 8px;
  border-bottom: 1px solid var(--border);
}
.dot { width: 14px; height: 14px; border-radius: 50%; display: inline-block; }
.dot.red { background: #f85149; }
.dot.yellow { background: #d29922; }
.dot.green { background: #3fb950; }
.title { color: var(--text-muted); font-size: 16px; margin-left: 10px; }
.mockup-body {
  padding: 32px 40px;
  font-size: 22px;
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
  gap: 18px;
  font-size: 22px;
  color: #f85149;
  padding-left: 80px;
}
.callout-arrow { font-size: 36px; }
.callout-text { font-style: italic; }
</style>
