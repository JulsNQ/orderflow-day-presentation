<script setup lang="ts">
const nodes = [
  {
    icon: 'location',
    title: 'Location',
    body: 'An welchen Zonen wird Akzeptanz oder Ablehnung ueberhaupt relevant?',
  },
  {
    icon: 'market',
    title: 'Akzeptanz vs. Ablehnung',
    body: 'Wird ein Preisbereich angenommen oder sauber abgelehnt?',
  },
  {
    icon: 'timing',
    title: 'Dynamik',
    body: 'Kommt Initiative durch oder wird die Bewegung wieder eingesammelt?',
  },
]

const questions = ['Wo sind wir?', 'Was versucht der Markt?', 'Was wird angenommen?']
</script>

<template>
  <div class="tv-auction-board">
    <div class="tv-auction-grid">
      <article v-for="node in nodes" :key="node.title" class="tv-auction-node">
        <div class="tv-review-headline">
          <DeckIcon :name="node.icon" :size="16" />
          <strong>{{ node.title }}</strong>
        </div>
        <p>{{ node.body }}</p>
      </article>
    </div>
    <div class="tv-auction-questions">
      <span v-for="question in questions" :key="question">{{ question }}</span>
    </div>
  </div>
</template>
