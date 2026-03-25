<script setup lang="ts">
const layers = [
  {
    image: '/assets/selected/chart-bias-context.png',
    label: 'Kontext',
  },
  {
    image: '/assets/selected/chart-location-sweep.png',
    label: 'Reaktion',
  },
  {
    image: '/assets/selected/chart-orderflow-bubbles.png',
    label: 'Freigabe',
  },
]
</script>

<template>
  <section class="tv-parallax-scene">
    <div class="tv-parallax-stack">
      <figure
        v-for="(layer, index) in layers"
        :key="layer.label"
        class="tv-parallax-card"
        :style="{ '--tv-depth': `${index}` }"
      >
        <img :src="layer.image" :alt="`Market Layer ${layer.label}`" />
        <figcaption>{{ layer.label }}</figcaption>
      </figure>
    </div>

    <div class="tv-parallax-legend">
      <span v-for="layer in layers" :key="layer.label">{{ layer.label }}</span>
    </div>
  </section>
</template>
