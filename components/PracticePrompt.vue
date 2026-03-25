<script setup lang="ts">
defineProps<{
  title: string
  timer?: string
  prompt?: string
  questions: string[]
  anchor?: string
}>()
</script>

<template>
  <div class="tv-panel tv-panel-pad">
    <div class="tv-kicker">Praxisblock</div>
    <div class="tv-section-band">
      <h2 class="tv-title">{{ title }}</h2>
      <div v-if="timer" class="tv-overlay-badge">{{ timer }}</div>
    </div>
    <p v-if="prompt" class="tv-subtitle">{{ prompt }}</p>
    <ul class="tv-bullet-list">
      <li v-for="question in questions" :key="question">{{ question }}</li>
    </ul>
    <div v-if="anchor" class="tv-note-line">Anker: {{ anchor }}</div>
  </div>
</template>
