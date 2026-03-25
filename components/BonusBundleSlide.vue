<script setup lang="ts">
defineProps<{
  kicker: string
  title: string
  intro: string
  badge?: string
  summary: string
  items: Array<{
    icon: string
    title: string
    body: string
  }>
}>()
</script>

<template>
  <div class="tv-panel tv-panel-lg">
    <div class="tv-section-band">
      <div>
        <div class="tv-kicker">{{ kicker }}</div>
        <h2 class="tv-title">{{ title }}</h2>
      </div>
      <div v-if="badge" class="tv-overlay-badge">{{ badge }}</div>
    </div>
    <p class="tv-subtitle" style="margin-top: 0.8rem">{{ intro }}</p>

    <div class="tv-bonus-grid" :class="{ 'is-six': items.length > 3 }">
      <article v-for="item in items" :key="item.title" class="tv-bonus-card">
        <div class="tv-review-headline">
          <DeckIcon :name="item.icon" :size="16" />
          <strong>{{ item.title }}</strong>
        </div>
        <p>{{ item.body }}</p>
      </article>
    </div>

    <div class="tv-note-line">{{ summary }}</div>
  </div>
</template>
