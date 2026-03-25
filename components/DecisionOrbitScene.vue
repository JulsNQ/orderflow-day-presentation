<script setup lang="ts">
const rings = [
  {
    icon: 'bias',
    title: 'Bias',
    body: 'Richtung',
  },
  {
    icon: 'market',
    title: 'Charakteristik',
    body: 'Verhalten',
  },
  {
    icon: 'structure',
    title: 'Price Action',
    body: 'Aufbau',
  },
  {
    icon: 'orderflow',
    title: 'Orderflow',
    body: 'Freigabe',
  },
]
</script>

<template>
  <section class="tv-orbit-board">
    <div class="tv-orbit-core">
      <div class="tv-overlay-badge">Decision Engine</div>
      <h3>Nur wenn alle Layer passen, wird gehandelt</h3>
      <p>Das Entry-Signal ist das Ende des Prozesses, nicht der Start.</p>
    </div>

    <div v-for="(ring, index) in rings" :key="ring.title" class="tv-orbit-node" :class="`is-${index}`">
      <DeckIcon :name="ring.icon" :size="14" />
      <strong>{{ ring.title }}</strong>
      <small>{{ ring.body }}</small>
    </div>
  </section>
</template>
