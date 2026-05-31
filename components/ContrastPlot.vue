<script setup lang="ts">
// All coordinates literal in template. SVG viewBox is 1200x680.
// Plot area: x ∈ [120, 1080], y ∈ [560, 80]  (SVG y inverted)
// Dot positions computed inline below for transparency.
</script>

<template>
  <div class="plot-root">
    <svg viewBox="0 0 1200 680" preserveAspectRatio="xMidYMid meet">
      <!-- Quadrant tints (4 regions) -->
      <rect x="120" y="80" width="480" height="240" fill="#161b22" opacity="0.5" rx="6"/>
      <rect x="600" y="80" width="480" height="240" fill="#161b22" opacity="0.5" rx="6"/>
      <rect x="120" y="320" width="480" height="240" fill="#161b22" opacity="0.5" rx="6"/>
      <rect x="600" y="320" width="480" height="240" fill="#161b22" opacity="0.5" rx="6"/>

      <!-- Quadrant corner labels -->
      <text class="q-label" x="140" y="105">fuzzy + slow</text>
      <text class="q-label" x="1060" y="105" text-anchor="end">checkable + slow</text>
      <text class="q-label" x="140" y="552">fuzzy + fast</text>
      <text class="q-label" x="1060" y="552" text-anchor="end">checkable + fast</text>

      <!-- Axes -->
      <line stroke="#30363d" stroke-width="2" x1="120" y1="560" x2="1080" y2="560"/>
      <line stroke="#30363d" stroke-width="2" x1="120" y1="560" x2="120" y2="80"/>

      <!-- Midpoint dashed grid -->
      <line stroke="#21262d" stroke-width="1" stroke-dasharray="3 5" x1="600" y1="80" x2="600" y2="560"/>
      <line stroke="#21262d" stroke-width="1" stroke-dasharray="3 5" x1="120" y1="320" x2="1080" y2="320"/>

      <!-- Axis labels -->
      <text class="ax-label" x="600" y="615" text-anchor="middle">verifiability →</text>
      <text class="ax-spectrum" x="120" y="588">parser-checkable</text>
      <text class="ax-spectrum" x="1080" y="588" text-anchor="end">judgment-only</text>

      <text class="ax-label" x="60" y="320" text-anchor="middle" transform="rotate(-90, 60, 320)">↑ horizon</text>
      <text class="ax-spectrum" x="108" y="560" text-anchor="end">1 step</text>
      <text class="ax-spectrum" x="108" y="88" text-anchor="end">multi-day</text>

      <!-- =================== DIMMED DOTS =================== -->
      <!-- marketing copy (verif 0.05, horiz 0.15, stakes 0.25) → (168, 488), r=13 -->
      <circle cx="168" cy="488" r="13" fill="#7ee787" opacity="0.55"/>
      <text class="dot-label-dim" x="188" y="492">marketing copy</text>

      <!-- nl2sql (verif 0.88, horiz 0.08, stakes 0.30) → (965, 521), r=14 -->
      <circle cx="965" cy="521" r="14" fill="#7ee787" opacity="0.55"/>
      <text class="dot-label-dim" x="945" y="525" text-anchor="end">nl2sql</text>

      <!-- RAG + judge (verif 0.18, horiz 0.20, stakes 0.45) → (293, 464), r=16 -->
      <circle cx="293" cy="464" r="16" fill="#7ee787" opacity="0.55"/>
      <text class="dot-label-dim" x="316" y="468">RAG + judge</text>

      <!-- voice agent (verif 0.30, horiz 0.50, stakes 0.58) → (408, 320), r=17 -->
      <circle cx="408" cy="320" r="17" fill="#7ee787" opacity="0.55"/>
      <text class="dot-label-dim" x="432" y="324">voice agent</text>

      <!-- autonomous research (verif 0.10, horiz 0.95, stakes 0.50) → (216, 104), r=16 -->
      <circle cx="216" cy="104" r="16" fill="#7ee787" opacity="0.55"/>
      <text class="dot-label-dim" x="240" y="108">autonomous research</text>

      <!-- =================== HIGHLIGHTED DOTS =================== -->
      <!-- support refund (verif 0.50, horiz 0.35, stakes 0.68) → (600, 392), r=18 -->
      <circle cx="600" cy="392" r="36" fill="#f0883e" opacity="0.12"/>
      <circle cx="600" cy="392" r="26" fill="#f0883e" opacity="0.3"/>
      <circle cx="600" cy="392" r="18" fill="#f0883e"/>
      <text class="dot-label-hero" x="630" y="396">★ support refund</text>

      <!-- coding agent (verif 0.55, horiz 0.65, stakes 0.62) → (648, 248), r=17 -->
      <circle cx="648" cy="248" r="33" fill="#f0883e" opacity="0.12"/>
      <circle cx="648" cy="248" r="24" fill="#f0883e" opacity="0.3"/>
      <circle cx="648" cy="248" r="17" fill="#f0883e"/>
      <text class="dot-label-hero" x="630" y="220" text-anchor="end">★ coding agent</text>

      <!-- invoice processing (verif 0.68, horiz 0.85, stakes 0.88) → (773, 152), r=21 -->
      <circle cx="773" cy="152" r="42" fill="#f0883e" opacity="0.15"/>
      <circle cx="773" cy="152" r="30" fill="#f0883e" opacity="0.35"/>
      <circle cx="773" cy="152" r="21" fill="#f0883e"/>
      <text class="dot-label-hero" x="805" y="148">★ invoice processing</text>
      <text class="dot-label-dim" x="805" y="166" fill="#6e7681" font-size="13">↑ today's deep dive</text>

      <!-- =================== STAKES LEGEND =================== -->
      <g transform="translate(220, 650)">
        <text class="ax-spectrum" x="0" y="0">stakes (dot area):</text>

        <circle cx="170" cy="-5" r="8" fill="#8b949e"/>
        <text class="ax-spectrum" x="186" y="0">recoverable</text>

        <circle cx="330" cy="-5" r="14" fill="#8b949e"/>
        <text class="ax-spectrum" x="352" y="0">expensive</text>

        <circle cx="500" cy="-5" r="20" fill="#8b949e"/>
        <text class="ax-spectrum" x="528" y="0">irreversible</text>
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
svg { width: 100%; height: auto; max-height: 92%; }
.q-label {
  font-size: 14px;
  fill: #6e7681;
  font-family: var(--font-mono);
  font-style: italic;
}
.ax-label {
  font-size: 18px;
  fill: var(--accent-blue);
  font-family: var(--font-mono);
  font-weight: 600;
}
.ax-spectrum {
  font-size: 14px;
  fill: var(--text-muted);
  font-family: var(--font-mono);
}
.dot-label-dim {
  font-size: 15px;
  fill: var(--text);
  font-family: var(--font-mono);
}
.dot-label-hero {
  font-size: 17px;
  fill: var(--accent-orange);
  font-family: var(--font-mono);
  font-weight: 700;
}
.caption {
  font-size: 14px;
  color: var(--text-faint);
  text-align: center;
  margin-top: 8px;
}
</style>
