<script setup lang="ts">
const metrics = ['2,4 Mio. EUR+ dokumentierte Payouts', '1.158+ aktive Trader', '5x pro Woche live']
</script>

<template>
  <section class="tv-cinema-hero">
    <img class="tv-cinema-bg" src="/assets/selected/community-day.avif" alt="Traivend Community" />
    <div class="tv-cinema-shade" />
    <div class="tv-cinema-grid" />

    <div class="tv-cinema-content tv-cinema-content-center">
      <div class="tv-brand-lockup tv-brand-lockup-center">
        <img src="/assets/selected/logo-traivend.png" alt="Traivend" />
        <span>Traivend Live Webinar</span>
      </div>
      <div class="tv-kicker tv-kicker-center" style="margin-top: 0.7rem">
        <DeckIcon name="roadmap" :size="14" tone="soft" />
        3 Stunden Live
      </div>
      <h1 class="tv-cinema-title">Klarheit vor Klick</h1>
      <p class="tv-cinema-subline">Bias lesen. Verhalten verstehen. Nur dann ausfuehren.</p>
      <div class="tv-cinema-kpi-line">
        <span v-for="metric in metrics" :key="metric">{{ metric }}</span>
      </div>
    </div>
  </section>
</template>
