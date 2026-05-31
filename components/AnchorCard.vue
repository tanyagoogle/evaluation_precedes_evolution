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
  font-size: 28px;
}
.anchor {
  font-size: 88px;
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
  width: 28px;
  height: 76px;
  background: var(--text);
  vertical-align: middle;
  animation: blink 1s infinite;
}
@keyframes blink { 50% { opacity: 0; } }
.sidebar {
  background: var(--bg-elevated);
  border: 1px solid var(--border);
  border-radius: 8px;
  padding: 32px 36px;
  max-width: 520px;
  font-size: 22px;
  color: var(--text);
}
.sidebar-title {
  color: var(--accent-green);
  font-size: 16px;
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
  bottom: 24px;
  left: 32px;
  font-size: 15px;
  color: var(--text-faint);
}
</style>
