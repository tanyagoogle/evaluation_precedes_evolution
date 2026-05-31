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
.prompt { color: var(--accent-green); font-size: 22px; }
.title {
  font-size: 44px;
  letter-spacing: 4px;
  color: var(--accent-orange);
  font-weight: 700;
}
.subtitle { font-size: 22px; color: var(--text-muted); letter-spacing: 2px; }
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
  gap: 32px;
  align-items: baseline;
  font-size: 40px;
  color: var(--text);
  font-weight: 500;
}
.num { color: var(--accent-blue); font-weight: 700; min-width: 80px; }
.text { color: var(--text); }
.footer {
  font-size: 20px;
  color: var(--text-faint);
  font-style: italic;
  border-top: 1px dashed var(--border);
  padding-top: 16px;
}
</style>
