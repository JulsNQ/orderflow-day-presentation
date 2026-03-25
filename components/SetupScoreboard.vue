<script setup lang="ts">
const layers = [
  {
    icon: 'bias',
    title: 'Bias',
    verdict: 'steht',
    body: 'Die Seite ist begruendet und hat definierte Invalidierung.',
  },
  {
    icon: 'location',
    title: 'Location',
    verdict: 'relevant',
    body: 'Der Markt ist an einem Ort, an dem Reaktion Bedeutung hat.',
  },
  {
    icon: 'structure',
    title: 'Price Action',
    verdict: 'konstruktiv',
    body: 'Die Folgebewegung schuetzt deine Idee statt sie direkt zu sabotieren.',
  },
  {
    icon: 'orderflow',
    title: 'Orderflow',
    verdict: 'bestaetigt',
    body: 'Teilnahme und Retest-Verhalten ziehen in dieselbe Richtung.',
  },
  {
    icon: 'risk',
    title: 'Risk',
    verdict: 'klar',
    body: 'Entry, Stop und Groesse sind vor dem Klick sachlich definiert.',
  },
]
</script>

<template>
  <div class="tv-score-board">
    <div class="tv-kicker">A++-Blueprint</div>
    <h2 class="tv-title" style="max-width: 12em">Der Trade wird nicht gesucht. Er wird freigegeben.</h2>
    <div class="tv-score-stack">
      <article v-for="layer in layers" :key="layer.title" class="tv-score-row">
        <div class="tv-review-headline">
          <DeckIcon :name="layer.icon" :size="16" />
          <strong>{{ layer.title }}</strong>
        </div>
        <div class="tv-score-status">{{ layer.verdict }}</div>
        <p>{{ layer.body }}</p>
      </article>
    </div>
    <div class="tv-review-footer">
      Erst wenn alle Layer tragfaehig sind, bekommt der Entry ueberhaupt das Recht auf Aufmerksamkeit.
    </div>
  </div>
</template>
