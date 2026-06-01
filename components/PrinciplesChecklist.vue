<script setup lang="ts">
const columns = [
  {
    axis: 'VERIFIABILITY',
    sub: 'Axis 1',
    principles: [
      { num: '01', text: 'Deterministic checks before semantic ones' },
    ],
  },
  {
    axis: 'HORIZON',
    sub: 'Axis 2',
    principles: [
      { num: '02', text: 'Name failure modes — score at every stage' },
    ],
  },
  {
    axis: 'STAKES',
    sub: 'Axis 3',
    principles: [
      { num: '03', text: 'Asymmetric verification budget' },
      { num: '04', text: 'Tie to the business metric, not a proxy' },
    ],
  },
]
</script>

<template>
  <div class="checklist-root">
    <div class="header">
      <div class="prompt">$ cat ~/.rubrics/principles.md</div>
      <div class="title">EVALUATION PRECEDES EVOLUTION</div>
      <div class="subtitle">— the four-point checklist —</div>
    </div>
    <div class="columns">
      <div v-for="col in columns" :key="col.axis" class="col">
        <div class="col-header">
          <div class="axis-name">{{ col.axis }}</div>
          <div class="axis-sub">{{ col.sub }}</div>
        </div>
        <ol class="col-body">
          <li v-for="p in col.principles" :key="p.num">
            <span class="num">{{ p.num }}.</span>
            <span class="text">{{ p.text }}</span>
          </li>
        </ol>
      </div>
    </div>
    <div class="footer">Apply before you ship a single optimization loop.</div>
  </div>
</template>

<style scoped>
.checklist-root {
  width: 100%;
  height: 100%;
  background: var(--bg);
  padding: 48px 60px;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  gap: 26px;
  font-family: var(--font-mono);
  color: var(--text);
}
.header {
  display: flex;
  flex-direction: column;
  gap: 6px;
  border-bottom: 1px dashed var(--border);
  padding-bottom: 16px;
}
.prompt { color: var(--accent-green); font-size: 18px; }
.title {
  font-size: 40px;
  letter-spacing: 3px;
  color: var(--accent-orange);
  font-weight: 700;
}
.subtitle { font-size: 18px; color: var(--text-muted); letter-spacing: 1.5px; }

.columns {
  flex: 1;
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 24px;
  min-height: 0;
}
.col {
  background: var(--bg-elevated);
  border: 1px solid var(--border);
  border-radius: 8px;
  padding: 22px 24px;
  display: flex;
  flex-direction: column;
  gap: 18px;
  min-height: 0;
}
.col-header {
  display: flex;
  flex-direction: column;
  gap: 2px;
  border-bottom: 1px dashed var(--border);
  padding-bottom: 12px;
}
.axis-name {
  font-size: 20px;
  color: var(--accent-orange);
  font-weight: 700;
  letter-spacing: 2px;
}
.axis-sub {
  font-size: 14px;
  color: var(--text-muted);
  letter-spacing: 1px;
}
.col-body {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 18px;
  flex: 1;
}
.col-body li {
  display: flex;
  gap: 14px;
  align-items: baseline;
}
.num { color: var(--accent-blue); font-weight: 700; font-size: 24px; min-width: 40px; }
.text { color: var(--text); font-size: 22px; line-height: 1.4; }

.footer {
  font-size: 18px;
  color: var(--text-faint);
  font-style: italic;
  border-top: 1px dashed var(--border);
  padding-top: 14px;
  text-align: center;
}
</style>
