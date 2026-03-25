<script setup lang="ts">
const routes = [
  {
    icon: 'bias',
    stage: 'Stufe 1',
    title: 'Bias Mastery',
    fit: 'Wenn dir vor allem Marktlogik und Orientierung fehlen.',
  },
  {
    icon: 'orderflow',
    stage: 'Stufe 2',
    title: 'Orderflow Mastery',
    fit: 'Wenn dir fuer replizierbare Execution die operative Bestaetigung fehlt.',
  },
  {
    icon: 'community',
    stage: 'Stufe 3',
    title: 'Mastermind / Excellence',
    fit: 'Wenn du Begleitung, Live-Korrektur und Wiederholung im Alltag brauchst.',
  },
  {
    icon: 'proof',
    stage: 'Intensiv',
    title: 'Bootcamp',
    fit: 'Wenn du eine verdichtete Vor-Ort-Erfahrung mit enger Gruppe suchst.',
  },
]

const ladder = ['Orientierung', 'Bestaetigung', 'Begleitung', 'Intensivierung']
</script>

<template>
  <div class="tv-routing-map">
    <div class="tv-routing-grid">
      <article
        v-for="(route, index) in routes"
        :key="route.title"
        class="tv-routing-card"
        :class="{ 'is-primary': index < 2 }"
      >
        <div class="tv-route-top">
          <DeckIcon :name="route.icon" />
          <div>
            <div class="tv-overlay-badge">{{ route.stage }}</div>
            <h4 style="margin-top: 0.7rem">{{ route.title }}</h4>
          </div>
        </div>
        <p>{{ route.fit }}</p>
      </article>
    </div>
    <div class="tv-routing-ladder">
      <span v-for="step in ladder" :key="step">{{ step }}</span>
    </div>
  </div>
</template>
