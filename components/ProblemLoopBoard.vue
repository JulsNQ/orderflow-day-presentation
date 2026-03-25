<script setup lang="ts">
const traps = [
  {
    title: 'Zu viele Setups',
    body: 'Zu viele Trigger erzeugen keine Klarheit, sondern nur mehr Moeglichkeiten fuer Fehlstarts.',
  },
  {
    title: 'Zu wenig Kontext',
    body: 'Ohne Location und Auktionslogik fuehlt sich jede Reaktion wie ein neues Problem an.',
  },
  {
    title: 'Zu fruehe Hoffnung',
    body: 'Der Entry wird gesucht, bevor Erwartung und Bestaetigung ueberhaupt stehen.',
  },
  {
    title: 'Zu viel Aktivismus',
    body: 'Am Ende wird Trading mit Bewegung verwechselt und Nicht-Handeln als Fehler erlebt.',
  },
]
</script>

<template>
  <div class="tv-problem-loop">
    <div class="tv-problem-grid">
      <article v-for="trap in traps" :key="trap.title" class="tv-problem-card">
        <div class="tv-review-headline">
          <DeckIcon name="risk" :size="16" />
          <strong>{{ trap.title }}</strong>
        </div>
        <p>{{ trap.body }}</p>
      </article>
    </div>
    <div class="tv-problem-center">
      <div class="tv-overlay-badge">Teufelskreis</div>
      <h4>Input ohne Marktlogik macht Entscheidungen lauter, nicht besser.</h4>
      <p>Unser Job heute: aus Chaos wieder eine reproduzierbare Entscheidungsfolge machen.</p>
    </div>
  </div>
</template>
