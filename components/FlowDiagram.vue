<script setup lang="ts">
defineProps<{
  steps: Array<{
    icon: string
    title: string
    detail: string
  }>
  cols?: number
}>()
</script>

<template>
  <div class="tv-flow-diagram" :style="{ '--tv-flow-cols': cols || Math.min(Math.max(steps.length, 1), 6) }">
    <article
      v-for="(step, index) in steps"
      :key="`${step.title}-${index}`"
      class="tv-flow-step"
      :style="{ animationDelay: `${index * 110}ms` }"
    >
      <div class="tv-flow-meta">
        <DeckIcon :name="step.icon" />
        <div class="tv-flow-index">{{ index + 1 }}</div>
      </div>
      <h4>{{ step.title }}</h4>
      <p>{{ step.detail }}</p>
    </article>
  </div>
</template>
