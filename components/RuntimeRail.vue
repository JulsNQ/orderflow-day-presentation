<script setup lang="ts">
const phases = [
  {
    icon: 'roadmap',
    time: '0-35',
    title: 'Hook & Klarheit',
    detail: 'Problem, Orientierung, erste Logik',
  },
  {
    icon: 'bias',
    time: '35-95',
    title: 'Bias & Charakteristik',
    detail: 'Markt lesen plus kurze Basisanalyse',
  },
  {
    icon: 'market',
    time: '95-145',
    title: 'Price Action & Orderflow',
    detail: 'Qualitaet, Bestaetigung, Timing',
  },
  {
    icon: 'reset',
    time: '145-152',
    title: 'Reset',
    detail: 'Atem, Wasser, Re-Entry',
  },
  {
    icon: 'call',
    time: '152-180',
    title: 'System, Bonus & Close',
    detail: 'Transformation, Proof, CTA',
  },
]

const beats = ['verstehen', 'verdichten', 'anwenden', 'entscheiden']
</script>

<template>
  <div class="tv-runtime-board">
    <div class="tv-runtime-strip">
      <article
        v-for="(phase, index) in phases"
        :key="phase.title"
        class="tv-runtime-phase"
        :class="{ 'is-reset': phase.icon === 'reset', 'is-final': index === phases.length - 1 }"
      >
        <div class="tv-runtime-head">
          <DeckIcon :name="phase.icon" :size="16" />
          <span>{{ phase.time }} Min.</span>
        </div>
        <h4>{{ phase.title }}</h4>
        <p>{{ phase.detail }}</p>
      </article>
    </div>
    <div class="tv-runtime-beats">
      <span v-for="beat in beats" :key="beat">{{ beat }}</span>
    </div>
  </div>
</template>
