<script setup lang="ts">
defineProps<{
  icon: string
  kicker: string
  title: string
  body: string
}>()
</script>

<template>
  <article class="tv-signal-card">
    <div class="tv-signal-head">
      <DeckIcon :name="icon" />
      <div class="tv-overlay-badge">{{ kicker }}</div>
    </div>
    <h4>{{ title }}</h4>
    <p>{{ body }}</p>
  </article>
</template>
