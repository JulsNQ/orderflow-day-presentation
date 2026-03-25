<script setup lang="ts">
defineProps<{
  value: string
  label: string
  detail?: string
  kicker?: string
}>()
</script>

<template>
  <div class="tv-metric-card">
    <div v-if="kicker" class="tv-small tv-copy-dim">{{ kicker }}</div>
    <div class="tv-metric-value tv-number">{{ value }}</div>
    <div class="tv-metric-label">{{ label }}</div>
    <div v-if="detail" class="tv-note-line">{{ detail }}</div>
  </div>
</template>
