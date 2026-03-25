<script setup lang="ts">
const scenarios = [
  {
    icon: 'location',
    label: 'Exhaustion',
    body: 'Sweep oder Impuls ohne Folge-Akzeptanz. Ruecknahme kommt schnell und logisch.',
    action: 'Antizipieren nur an starker Location.',
  },
  {
    icon: 'market',
    label: 'Fortsetzung',
    body: 'Impuls wird konstruktiv akzeptiert, Ruecklaeufe bleiben gesund, Teilnahme kommt wieder.',
    action: 'Mitgehen, wenn Raum und Timing sauber sind.',
  },
  {
    icon: 'review',
    label: 'Kein Trade',
    body: 'Ort ist schwach, Reaktion gemischt oder du musst dir die Story zusammenreden.',
    action: 'Markieren, beobachten, nicht erzwingen.',
  },
]
</script>

<template>
  <div class="tv-review-board">
    <div class="tv-kicker">Charakteristik-Read</div>
    <h2 class="tv-title" style="max-width: 12em">Nicht den ersten Push lesen. Die Geschichte danach.</h2>
    <div class="tv-card-stack" style="margin-top: 1rem">
      <article v-for="scenario in scenarios" :key="scenario.label" class="tv-review-card">
        <div class="tv-review-headline">
          <DeckIcon :name="scenario.icon" :size="16" />
          <strong>{{ scenario.label }}</strong>
        </div>
        <p>{{ scenario.body }}</p>
        <div class="tv-review-mini">{{ scenario.action }}</div>
      </article>
    </div>
    <div class="tv-review-footer">
      Location -> Sweep -> Folgebewegung -> Entscheidung. Genau in dieser Reihenfolge.
    </div>
  </div>
</template>
