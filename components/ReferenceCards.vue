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
  padding: 20px;
  display: flex;
  flex-direction: column;
  gap: 12px;
  font-size: 14px;
}
.card.hero {
  grid-column: span 2;
  grid-row: span 2;
  background: linear-gradient(135deg, rgba(240,136,62,0.12) 0%, rgba(240,136,62,0.04) 100%);
  border: 1.5px solid var(--accent-orange);
  box-shadow: 0 0 16px rgba(240,136,62,0.2);
  padding: 28px 32px;
}
.card-header {
  display: flex;
  align-items: center;
  gap: 10px;
}
.icon { font-size: 32px; }
.hero .icon { font-size: 56px; }
.name { font-size: 18px; font-weight: 600; color: var(--text); }
.hero .name { font-size: 32px; color: var(--accent-orange); }
.archetype {
  font-size: 13px;
  color: var(--text-muted);
  text-transform: uppercase;
  letter-spacing: 0.8px;
  border-left: 2px solid var(--border-strong);
  padding-left: 8px;
}
.hero .archetype {
  font-size: 17px;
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
  gap: 10px;
  font-size: 13px;
}
.bar-label { color: var(--text-faint); width: 50px; }
.hero .bar-label { color: var(--text-muted); }
.bar-track {
  flex: 1;
  height: 7px;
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
.bar-badge { color: var(--accent-orange); font-size: 13px; }
.principle {
  color: var(--accent-green);
  font-size: 13px;
  border-top: 1px dashed var(--border);
  padding-top: 6px;
  margin-top: auto;
}
.principles-heading {
  color: var(--accent-orange);
  font-size: 17px;
  margin-top: 6px;
}
.principles-list {
  list-style: none;
  padding: 0;
  margin: 0;
}
.principles-list li {
  font-size: 16px;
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
  font-weight: 700;
}
.caption {
  font-size: 16px;
  color: var(--text-faint);
  text-align: center;
}
</style>
