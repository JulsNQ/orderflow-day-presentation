<script setup lang="ts">
const phases = [
  {
    kicker: 'Phase 1',
    title: 'Kontext',
    items: ['Makro-Bias', 'Intraday-Fokus'],
  },
  {
    kicker: 'Phase 2',
    title: 'Bestaetigung',
    items: ['Charakteristik', 'Price Action', 'Orderflow'],
  },
  {
    kicker: 'Phase 3',
    title: 'Execution',
    items: ['Entry', 'Risk', 'Management'],
  },
]
</script>

<template>
  <div class="tv-phase-board">
    <article v-for="phase in phases" :key="phase.title" class="tv-phase-card">
      <div class="tv-overlay-badge">{{ phase.kicker }}</div>
      <h4>{{ phase.title }}</h4>
      <div class="tv-phase-items">
        <span v-for="item in phase.items" :key="item">{{ item }}</span>
      </div>
    </article>
  </div>
</template>
