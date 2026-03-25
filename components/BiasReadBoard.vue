<script setup lang="ts">
const checks = [
  {
    icon: 'market',
    label: 'Makro',
    body: 'Wo ist die uebergeordnete Auktion ueberdehnt, unausgeglichen oder mit dem besseren Rueckenwind?',
    anchor: 'Grobes Spielfeld zuerst.',
  },
  {
    icon: 'location',
    label: 'Intraday',
    body: 'An welcher Zone wird der Bias heute ueberhaupt relevant: Opening Context, Overnight-Positioning, fruehe Tagesstruktur?',
    anchor: 'Ort vor Aktion.',
  },
  {
    icon: 'orderflow',
    label: 'Live',
    body: 'Welche Echtzeit-Reaktion muss auftauchen, damit du nicht nur eine Meinung, sondern eine handelbare Idee hast?',
    anchor: 'Teilnahme statt Fantasie.',
  },
  {
    icon: 'risk',
    label: 'No Trade',
    body: 'Was genau muesste passieren, damit du die Idee sofort kleiner machst oder komplett streichst?',
    anchor: 'Invalidierung ist Pflicht.',
  },
]
</script>

<template>
  <div class="tv-review-board">
    <div class="tv-kicker">Bias-Read</div>
    <h2 class="tv-title" style="max-width: 12em">Vier Checks, bevor ein Bias Gewicht bekommt</h2>
    <div class="tv-review-grid" style="margin-top: 1rem">
      <article v-for="check in checks" :key="check.label" class="tv-review-card">
        <div class="tv-review-headline">
          <DeckIcon :name="check.icon" :size="16" />
          <strong>{{ check.label }}</strong>
        </div>
        <p>{{ check.body }}</p>
        <div class="tv-review-mini">{{ check.anchor }}</div>
      </article>
    </div>
    <div class="tv-review-footer">
      Wenn einer dieser vier Layer fehlt, wird aus Analyse schnell nur Richtungshoffnung.
    </div>
  </div>
</template>
