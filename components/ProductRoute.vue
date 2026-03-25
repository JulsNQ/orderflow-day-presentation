<script setup lang="ts">
defineProps<{
  product: string
  fit: string
  format: string
  nextStep: string
  icon?: string
  stage?: string
  tone?: 'warm' | 'signal' | 'soft' | 'gold'
  featured?: boolean
}>()
</script>

<template>
  <article
    class="tv-route-card"
    :class="[
      tone ? `is-${tone}` : '',
      featured ? 'is-featured' : '',
    ]"
  >
    <div class="tv-route-top">
      <DeckIcon :name="icon || 'roadmap'" />
      <div>
        <div class="tv-overlay-badge">{{ stage || 'Routing' }}</div>
        <h4 style="margin-top: 0.7rem">{{ product }}</h4>
      </div>
    </div>
    <p><strong>Fit:</strong> {{ fit }}</p>
    <p><strong>Format:</strong> {{ format }}</p>
    <p class="tv-note-line"><strong>Nächster Schritt:</strong> {{ nextStep }}</p>
  </article>
</template>
