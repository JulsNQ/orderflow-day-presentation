<script setup lang="ts">
import { onMounted } from 'vue'
const metrics = ['2,4 Mio. EUR+ dokumentierte Payouts', '1.158+ aktive Trader', '5x pro Woche live']

onMounted(() => {
  // Remove padding from parent slidev-layout so hero is truly fullscreen
  const layout = document.querySelector('.slidev-page.slidev-layout, .slidev-layout')
  if (layout) {
    ;(layout as HTMLElement).style.padding = '0'
    ;(layout as HTMLElement).style.overflow = 'hidden'
  }
})
</script>

<template>
  <section class="tv-cinema-hero">
    <img class="tv-cinema-bg" src="/assets/selected/community-day.avif" alt="Traivend Community" />
    <div class="tv-cinema-shade" />

    <div class="hero-center-box">
      <div class="tv-brand-lockup tv-brand-lockup-center">
        <img src="/assets/selected/logo-traivend.png" alt="Traivend" class="hero-logo" />
        <span>Traivend Live Webinar</span>
      </div>
      <div class="tv-kicker tv-kicker-center" style="margin-top: 0.7rem">
        <DeckIcon name="roadmap" :size="14" tone="soft" />
        3 Stunden Live
      </div>
      <h1 class="tv-cinema-title">Klarheit vor Klick</h1>
      <p class="tv-cinema-subline">Bias lesen. Verhalten verstehen. Nur dann ausführen.</p>
      <div class="hero-divider" />
      <div class="tv-cinema-kpi-line">
        <span v-for="metric in metrics" :key="metric">{{ metric }}</span>
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero-logo {
  object-fit: contain !important;
  background: none !important;
  width: 6.4rem !important;
  height: auto !important;
}

.hero-center-box {
  position: relative;
  z-index: 2;
  background: rgba(8, 7, 12, 0.6);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 1.5rem;
  padding: 2rem 3rem 1.8rem;
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
  animation: hero-box-in 1s cubic-bezier(0.16, 1, 0.3, 1) 0.2s both;
}

.hero-divider {
  width: 5rem;
  height: 2px;
  margin: 0.6rem 0;
  background: linear-gradient(90deg, transparent, var(--tv-carrot), var(--tv-mustard), transparent);
  border-radius: 999px;
  animation: hero-div-in 1.2s ease 0.8s both;
}

@keyframes hero-box-in {
  0% { opacity: 0; transform: translateY(30px) scale(0.95); }
  100% { opacity: 1; transform: translateY(0) scale(1); }
}

@keyframes hero-div-in {
  0% { opacity: 0; width: 0; }
  100% { opacity: 1; width: 5rem; }
}
</style>
