<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'

const page = ref(1)

onMounted(() => {
  // Mouse tracking for 21st-style spotlight effects
  document.addEventListener('mousemove', (e: MouseEvent) => {
    const cards = document.querySelectorAll('.tv-spotlight-card, .tv-proof-hero, .tv-chip-card, .tv-stage-card, .tv-check-card, .tv-pillar, .tv-route-card, .tv-proof-support-card')
    cards.forEach((card) => {
      const rect = (card as HTMLElement).getBoundingClientRect()
      const x = e.clientX - rect.left
      const y = e.clientY - rect.top
      ;(card as HTMLElement).style.setProperty('--mouse-x', `${x}px`)
      ;(card as HTMLElement).style.setProperty('--mouse-y', `${y}px`)
    })
  })

  // Track slide changes via URL hash or slide container
  const update = () => {
    const el = document.querySelector('.slidev-page.slidev-layout')
    const match = document.querySelector('[data-slidev-no]')
    if (match) {
      page.value = parseInt(match.getAttribute('data-slidev-no') || '1', 10)
    } else {
      // Fallback: parse from URL
      const hash = window.location.hash || window.location.pathname
      const num = parseInt(hash.replace(/\D/g, '') || '1', 10)
      page.value = num || 1
    }
  }

  update()
  // Use MutationObserver to detect slide changes
  const observer = new MutationObserver(update)
  observer.observe(document.body, { childList: true, subtree: true, attributes: true })

  // Also listen to hash/popstate
  window.addEventListener('hashchange', update)
  window.addEventListener('popstate', update)
})

const pattern = computed(() => ((page.value - 1) % 8) + 1)

// Each pattern defines which shapes appear and their positions
const shapes = computed(() => {
  const p = pattern.value
  const configs = {
    1: [ // Spinning rings + floating dots
      { type: 'ring', x: 88, y: 12, size: 120, delay: 0, anim: 'spin' },
      { type: 'ring', x: 8, y: 82, size: 80, delay: 2, anim: 'spin-reverse' },
      { type: 'dot', x: 92, y: 78, size: 6, delay: 0.5, anim: 'breathe' },
      { type: 'dot', x: 15, y: 18, size: 4, delay: 1.2, anim: 'breathe' },
      { type: 'dot', x: 50, y: 5, size: 5, delay: 0.8, anim: 'breathe' },
      { type: 'cross', x: 75, y: 88, size: 16, delay: 0, anim: 'spin-slow' },
    ],
    2: [ // Drawing triangles + pulse circles
      { type: 'triangle', x: 90, y: 8, size: 60, delay: 0, anim: 'draw' },
      { type: 'triangle', x: 5, y: 75, size: 40, delay: 1.5, anim: 'draw' },
      { type: 'pulse-ring', x: 85, y: 85, size: 100, delay: 0, anim: 'pulse-out' },
      { type: 'dot', x: 12, y: 12, size: 5, delay: 0.3, anim: 'float' },
      { type: 'dot', x: 70, y: 50, size: 3, delay: 1, anim: 'float' },
    ],
    3: [ // Hexagon grid + scanning line
      { type: 'hexagon', x: 88, y: 15, size: 50, delay: 0, anim: 'morph' },
      { type: 'scan-line', x: 0, y: 50, size: 100, delay: 0, anim: 'scan' },
      { type: 'dot', x: 8, y: 90, size: 6, delay: 0.6, anim: 'breathe' },
      { type: 'dot', x: 45, y: 8, size: 4, delay: 1.4, anim: 'breathe' },
      { type: 'ring', x: 5, y: 20, size: 60, delay: 1, anim: 'spin' },
    ],
    4: [ // Morphing blobs + crosses
      { type: 'blob', x: 85, y: 80, size: 80, delay: 0, anim: 'morph-blob' },
      { type: 'cross', x: 90, y: 10, size: 20, delay: 0.5, anim: 'spin-slow' },
      { type: 'cross', x: 10, y: 85, size: 14, delay: 1, anim: 'spin-slow' },
      { type: 'dot', x: 50, y: 92, size: 5, delay: 0.2, anim: 'float' },
      { type: 'ring', x: 8, y: 15, size: 90, delay: 0, anim: 'spin-reverse' },
    ],
    5: [ // Diamond cascade + expanding circles
      { type: 'diamond', x: 92, y: 20, size: 30, delay: 0, anim: 'spin-slow' },
      { type: 'diamond', x: 88, y: 75, size: 20, delay: 0.8, anim: 'spin-slow' },
      { type: 'pulse-ring', x: 10, y: 50, size: 120, delay: 0, anim: 'pulse-out' },
      { type: 'dot', x: 50, y: 10, size: 4, delay: 0.5, anim: 'breathe' },
      { type: 'dot', x: 30, y: 88, size: 6, delay: 1.2, anim: 'breathe' },
    ],
    6: [ // Orbiting dots + arc
      { type: 'orbit', x: 88, y: 50, size: 80, delay: 0, anim: 'orbit' },
      { type: 'arc', x: 8, y: 12, size: 100, delay: 0, anim: 'draw-arc' },
      { type: 'dot', x: 92, y: 92, size: 5, delay: 0.4, anim: 'float' },
      { type: 'dot', x: 15, y: 60, size: 3, delay: 0.9, anim: 'breathe' },
      { type: 'triangle', x: 50, y: 90, size: 30, delay: 0.6, anim: 'draw' },
    ],
    7: [ // Grid pattern + floating squares
      { type: 'square', x: 90, y: 8, size: 24, delay: 0, anim: 'spin-slow' },
      { type: 'square', x: 85, y: 80, size: 18, delay: 1.2, anim: 'spin-slow' },
      { type: 'ring', x: 10, y: 50, size: 100, delay: 0, anim: 'spin' },
      { type: 'dot', x: 50, y: 5, size: 5, delay: 0.7, anim: 'breathe' },
      { type: 'scan-line', x: 0, y: 30, size: 100, delay: 2, anim: 'scan' },
    ],
    8: [ // Constellation + triangle field
      { type: 'triangle', x: 88, y: 12, size: 45, delay: 0, anim: 'draw' },
      { type: 'triangle', x: 82, y: 72, size: 30, delay: 1, anim: 'draw' },
      { type: 'triangle', x: 10, y: 85, size: 35, delay: 2, anim: 'draw' },
      { type: 'pulse-ring', x: 50, y: 50, size: 140, delay: 0.5, anim: 'pulse-out' },
      { type: 'dot', x: 20, y: 15, size: 4, delay: 0.3, anim: 'float' },
      { type: 'dot', x: 70, y: 40, size: 3, delay: 0.8, anim: 'breathe' },
    ],
  }
  return configs[p as keyof typeof configs] || configs[1]
})
</script>

<template>
  <div class="tv-deco-layer" :data-pattern="pattern">
    <template v-for="(shape, i) in shapes" :key="`${pattern}-${i}`">
      <!-- RING -->
      <svg
        v-if="shape.type === 'ring'"
        class="tv-deco-shape"
        :class="`tv-anim-${shape.anim}`"
        :style="{
          left: shape.x + '%', top: shape.y + '%',
          width: shape.size + 'px', height: shape.size + 'px',
          animationDelay: shape.delay + 's',
        }"
        viewBox="0 0 100 100"
      >
        <circle cx="50" cy="50" r="45" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="6 4" />
      </svg>

      <!-- TRIANGLE -->
      <svg
        v-if="shape.type === 'triangle'"
        class="tv-deco-shape"
        :class="`tv-anim-${shape.anim}`"
        :style="{
          left: shape.x + '%', top: shape.y + '%',
          width: shape.size + 'px', height: shape.size + 'px',
          animationDelay: shape.delay + 's',
        }"
        viewBox="0 0 100 100"
      >
        <polygon points="50,8 92,88 8,88" fill="none" stroke="currentColor" stroke-width="1" stroke-dasharray="280" stroke-dashoffset="280" class="tv-draw-path" />
      </svg>

      <!-- DOT -->
      <div
        v-if="shape.type === 'dot'"
        class="tv-deco-shape tv-deco-dot"
        :class="`tv-anim-${shape.anim}`"
        :style="{
          left: shape.x + '%', top: shape.y + '%',
          width: shape.size + 'px', height: shape.size + 'px',
          animationDelay: shape.delay + 's',
        }"
      />

      <!-- CROSS -->
      <svg
        v-if="shape.type === 'cross'"
        class="tv-deco-shape"
        :class="`tv-anim-${shape.anim}`"
        :style="{
          left: shape.x + '%', top: shape.y + '%',
          width: shape.size + 'px', height: shape.size + 'px',
          animationDelay: shape.delay + 's',
        }"
        viewBox="0 0 100 100"
      >
        <line x1="50" y1="10" x2="50" y2="90" stroke="currentColor" stroke-width="1.5" />
        <line x1="10" y1="50" x2="90" y2="50" stroke="currentColor" stroke-width="1.5" />
      </svg>

      <!-- PULSE RING -->
      <div
        v-if="shape.type === 'pulse-ring'"
        class="tv-deco-shape tv-deco-pulse-ring"
        :class="`tv-anim-${shape.anim}`"
        :style="{
          left: shape.x + '%', top: shape.y + '%',
          width: shape.size + 'px', height: shape.size + 'px',
          animationDelay: shape.delay + 's',
        }"
      />

      <!-- HEXAGON -->
      <svg
        v-if="shape.type === 'hexagon'"
        class="tv-deco-shape"
        :class="`tv-anim-${shape.anim}`"
        :style="{
          left: shape.x + '%', top: shape.y + '%',
          width: shape.size + 'px', height: shape.size + 'px',
          animationDelay: shape.delay + 's',
        }"
        viewBox="0 0 100 100"
      >
        <polygon points="50,5 93,27.5 93,72.5 50,95 7,72.5 7,27.5" fill="none" stroke="currentColor" stroke-width="0.8" />
      </svg>

      <!-- SCAN LINE -->
      <div
        v-if="shape.type === 'scan-line'"
        class="tv-deco-shape tv-deco-scan"
        :class="`tv-anim-${shape.anim}`"
        :style="{ animationDelay: shape.delay + 's' }"
      />

      <!-- BLOB -->
      <div
        v-if="shape.type === 'blob'"
        class="tv-deco-shape tv-deco-blob"
        :class="`tv-anim-${shape.anim}`"
        :style="{
          left: shape.x + '%', top: shape.y + '%',
          width: shape.size + 'px', height: shape.size + 'px',
          animationDelay: shape.delay + 's',
        }"
      />

      <!-- DIAMOND -->
      <svg
        v-if="shape.type === 'diamond'"
        class="tv-deco-shape"
        :class="`tv-anim-${shape.anim}`"
        :style="{
          left: shape.x + '%', top: shape.y + '%',
          width: shape.size + 'px', height: shape.size + 'px',
          animationDelay: shape.delay + 's',
        }"
        viewBox="0 0 100 100"
      >
        <polygon points="50,5 95,50 50,95 5,50" fill="none" stroke="currentColor" stroke-width="1" />
      </svg>

      <!-- ORBIT (dot on circular path) -->
      <div
        v-if="shape.type === 'orbit'"
        class="tv-deco-shape tv-deco-orbit"
        :class="`tv-anim-${shape.anim}`"
        :style="{
          left: shape.x + '%', top: shape.y + '%',
          width: shape.size + 'px', height: shape.size + 'px',
          animationDelay: shape.delay + 's',
        }"
      />

      <!-- ARC -->
      <svg
        v-if="shape.type === 'arc'"
        class="tv-deco-shape"
        :class="`tv-anim-${shape.anim}`"
        :style="{
          left: shape.x + '%', top: shape.y + '%',
          width: shape.size + 'px', height: shape.size + 'px',
          animationDelay: shape.delay + 's',
        }"
        viewBox="0 0 100 100"
      >
        <path d="M 10 80 Q 50 10 90 80" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="200" stroke-dashoffset="200" class="tv-draw-path" />
      </svg>

      <!-- SQUARE -->
      <svg
        v-if="shape.type === 'square'"
        class="tv-deco-shape"
        :class="`tv-anim-${shape.anim}`"
        :style="{
          left: shape.x + '%', top: shape.y + '%',
          width: shape.size + 'px', height: shape.size + 'px',
          animationDelay: shape.delay + 's',
        }"
        viewBox="0 0 100 100"
      >
        <rect x="10" y="10" width="80" height="80" fill="none" stroke="currentColor" stroke-width="1" rx="4" />
      </svg>
    </template>
  </div>
</template>

<style>
.tv-deco-layer {
  position: fixed;
  inset: 0;
  z-index: 0;
  pointer-events: none;
  color: rgba(222, 88, 66, 0.14);
  overflow: hidden;
}

/* Unified color — same subtle orange on all slides */

.tv-deco-shape {
  position: absolute;
  transform: translate(-50%, -50%);
  opacity: 0.7;
  transition: opacity 0.8s ease;
  filter: blur(0.3px);
}

/* ── Dot ── */
.tv-deco-dot {
  border-radius: 999px;
  background: currentColor;
}

/* ── Pulse ring ── */
.tv-deco-pulse-ring {
  border-radius: 50%;
  border: 1px solid currentColor;
  opacity: 0;
}

/* ── Scan line ── */
.tv-deco-scan {
  left: 0 !important;
  top: 0 !important;
  width: 100% !important;
  height: 1px !important;
  background: linear-gradient(90deg, transparent, currentColor, transparent);
  transform: none !important;
  opacity: 0.3;
}

/* ── Blob ── */
.tv-deco-blob {
  border-radius: 40% 60% 55% 45% / 55% 40% 60% 45%;
  background: currentColor;
  opacity: 0.06;
  filter: blur(20px);
}

/* ── Orbit ── */
.tv-deco-orbit {
  border-radius: 50%;
  border: 1px dashed currentColor;
  opacity: 0.15;
}

.tv-deco-orbit::after {
  content: '';
  position: absolute;
  width: 6px; height: 6px;
  border-radius: 50%;
  background: currentColor;
  top: -3px; left: calc(50% - 3px);
  opacity: 0.8;
}

/* ── SVG draw animation ── */
.tv-draw-path {
  animation: tv-deco-draw 3s ease forwards infinite;
}

@keyframes tv-deco-draw {
  0% { stroke-dashoffset: 280; }
  40% { stroke-dashoffset: 0; }
  60% { stroke-dashoffset: 0; }
  100% { stroke-dashoffset: -280; }
}

/* ── ANIMATION CLASSES ── */

.tv-anim-spin {
  animation: tv-deco-spin 20s linear infinite;
}

.tv-anim-spin-reverse {
  animation: tv-deco-spin 25s linear infinite reverse;
}

.tv-anim-spin-slow {
  animation: tv-deco-spin 35s linear infinite;
}

.tv-anim-breathe {
  animation: tv-deco-breathe 3s ease-in-out infinite;
}

.tv-anim-float {
  animation: tv-deco-float 6s ease-in-out infinite;
}

.tv-anim-pulse-out {
  animation: tv-deco-pulse-out 4s ease-out infinite;
}

.tv-anim-morph {
  animation: tv-deco-spin 30s linear infinite, tv-deco-breathe 5s ease-in-out infinite;
}

.tv-anim-morph-blob {
  animation: tv-deco-morph-blob 8s ease-in-out infinite;
}

.tv-anim-scan {
  animation: tv-deco-scan 6s ease-in-out infinite;
}

.tv-anim-orbit {
  animation: tv-deco-spin 15s linear infinite;
}

.tv-anim-draw {
  /* Handled by .tv-draw-path inside */
}

.tv-anim-draw-arc {
  /* Handled by .tv-draw-path inside */
}

/* ── KEYFRAMES ── */

@keyframes tv-deco-spin {
  from { transform: translate(-50%, -50%) rotate(0deg); }
  to { transform: translate(-50%, -50%) rotate(360deg); }
}

@keyframes tv-deco-breathe {
  0%, 100% { transform: translate(-50%, -50%) scale(1); opacity: 0.5; }
  50% { transform: translate(-50%, -50%) scale(1.8); opacity: 0.15; }
}

@keyframes tv-deco-float {
  0%, 100% { transform: translate(-50%, -50%) translateY(0); opacity: 0.5; }
  50% { transform: translate(-50%, -50%) translateY(-15px); opacity: 0.3; }
}

@keyframes tv-deco-pulse-out {
  0% { transform: translate(-50%, -50%) scale(0.3); opacity: 0.4; }
  100% { transform: translate(-50%, -50%) scale(1.2); opacity: 0; }
}

@keyframes tv-deco-morph-blob {
  0%, 100% { border-radius: 40% 60% 55% 45% / 55% 40% 60% 45%; }
  25% { border-radius: 55% 45% 40% 60% / 40% 55% 45% 60%; }
  50% { border-radius: 45% 55% 60% 40% / 60% 45% 55% 40%; }
  75% { border-radius: 60% 40% 45% 55% / 45% 60% 40% 55%; }
}

@keyframes tv-deco-scan {
  0% { transform: translateY(0vh); opacity: 0; }
  10% { opacity: 0.3; }
  90% { opacity: 0.3; }
  100% { transform: translateY(100vh); opacity: 0; }
}
</style>
