<template>
  <div class="tv-bias-stack">
    <article class="tv-bias-step" style="animation-delay: 0ms">
      <h4>
        <DeckIcon name="market" :size="16" tone="soft" />
        Makro-Bias
      </h4>
      <p>Das grobe Spielfeld und die uebergeordnete Richtung mit dem besten Rueckenwind.</p>
    </article>
    <article class="tv-bias-step" style="animation-delay: 120ms">
      <h4>
        <DeckIcon name="structure" :size="16" tone="soft" />
        Intraday-Bias
      </h4>
      <p>Der Tagesfokus: Location, Opening Context, Overnight-Positioning und Wahrscheinlichkeiten.</p>
    </article>
    <article class="tv-bias-step" style="animation-delay: 240ms">
      <h4>
        <DeckIcon name="orderflow" :size="16" tone="soft" />
        Live-Bias
      </h4>
      <p>Die Echtzeit-Korrektur: bleibt die Idee intakt oder musst du direkt umdenken?</p>
    </article>
  </div>
</template>
