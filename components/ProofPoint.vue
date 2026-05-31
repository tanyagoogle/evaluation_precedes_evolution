<script setup lang="ts">
defineProps<{
  number: string
  source: string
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
  font-size: 42px;
  color: var(--accent-orange);
  font-weight: 700;
}
.source {
  font-size: 16px;
  color: var(--accent-green);
  text-transform: uppercase;
  letter-spacing: 2px;
}
.title { font-size: 20px; color: var(--text); }
.big-stat {
  font-size: 38px;
  color: var(--accent-orange);
  font-weight: 700;
  text-align: center;
  padding: 18px 0;
  border-top: 1px dashed var(--border);
  border-bottom: 1px dashed var(--border);
  line-height: 1.1;
}
.one-liner {
  font-size: 17px;
  color: var(--accent-blue);
  font-style: italic;
}
.detail {
  font-size: 15px;
  color: var(--text-muted);
  line-height: 1.5;
}
</style>
