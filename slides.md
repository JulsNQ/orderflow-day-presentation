---
theme: default
title: Traivend Webinar Masterdeck
titleTemplate: '%s'
info: |
  Traivend 3h Webinar — immersives Trading-Erlebnis
class: text-left
transition: view-transition
mdc: true
colorSchema: dark
canvasWidth: 1280
aspectRatio: 16/9
download: false
routerMode: history
remoteAssets: false
selectable: true
lineNumbers: false
---

<LandingHeroScene />


---
layout: default
class: tv-zone-hook
---

<div style="display:flex;flex-direction:column;align-items:center;justify-content:center;width:100%;height:100%;padding:1.2rem 2rem 0.8rem">
  <div class="tv-kicker tv-kicker-center"><DeckIcon name="roadmap" :size="14" tone="soft" />Was heute passiert</div>
  <h2 class="tv-title" style="max-width:none;text-align:center;font-size:2.4rem;margin-top:0.4rem">Eine Decision Engine statt 40 Signale</h2>
  <p class="tv-subtitle" style="margin-left:auto;margin-right:auto;text-align:center;font-size:1.1rem">Lesen. Filtern. Freigeben. Sonst kein Trade.</p>
  <DecisionOrbitScene style="flex:1;width:100%;min-height:0;margin-top:0.6rem" />
  <div class="tv-contract-rail" style="padding-top:0.6rem;width:100%;justify-content:center">
<span>weniger Noise</span>
<span>klare Reihenfolge</span>
<span>mehr Ruhe</span>
  </div>
</div>


---
layout: default
class: tv-zone-hook
---

<div style="display:flex;flex-direction:column;width:100%;height:100%;padding:1rem 2rem 0.6rem">
  <div style="display:flex;align-items:baseline;justify-content:space-between;width:100%">
    <div>
      <div class="tv-kicker"><DeckIcon name="timing" :size="14" tone="soft" />180 Minuten Dramaturgie</div>
      <h2 class="tv-title" style="max-width:none">Ein klarer Spannungsbogen mit bewusstem Reset</h2>
    </div>
    <div class="tv-overlay-badge">Presenter Rhythmus</div>
  </div>
  <div class="tv-clean-timeline" style="width:100%;margin-top:0.6rem">
    <article>
      <strong>0-35</strong>
      <span>Hook</span>
    </article>
    <article>
      <strong>35-95</strong>
      <span>Bias</span>
    </article>
    <article>
      <strong>95-145</strong>
      <span>Price Action</span>
    </article>
    <article>
      <strong>145-152</strong>
      <span>Reset</span>
    </article>
    <article>
      <strong>152-180</strong>
      <span>Close</span>
    </article>
  </div>
  <p class="tv-visual-quote" style="margin-top:0.5rem;text-align:center;width:100%">Wir bauen erst Orientierung, dann Timing, dann Execution.</p>
  <div style="flex:1;min-height:0;width:100%;display:flex;flex-direction:column;margin-top:0.5rem;border-radius:0.75rem;overflow:hidden;background:rgba(0,0,0,0.35);padding:0.8rem">
    <div class="tv-kicker"><DeckIcon name="market" :size="14" tone="soft" />Markt in Ebenen</div>
    <h2 class="tv-title" style="font-size:1.1rem">Vom Kontext bis zum Trigger in einem Bild</h2>
    <ParallaxMarketScene style="flex:1;min-height:0;width:100%" />
  </div>
</div>


---
layout: default
class: tv-zone-hook
---

<div style="display:flex;flex-direction:column;align-items:center;justify-content:center;width:100%;height:100%;padding:1.5rem 2rem">
  <div style="text-align:center;margin-bottom:0.8rem">
    <div class="tv-kicker tv-kicker-center"><DeckIcon name="risk" :size="14" tone="soft" />Das eigentliche Problem</div>
    <h2 class="tv-title" style="max-width:none;text-align:center;font-size:2rem">Viele Trader drehen im selben Loop</h2>
  </div>
  <div style="width:100%;max-width:56rem"><ProblemLoopBoard /></div>
  <div class="tv-note-line" style="margin-top:0.8rem;text-align:center">Das Ziel: vom reaktiven zum prozess-getriebenen Trader.</div>
</div>

---
layout: default
class: tv-zone-hook
---

<div style="display:flex;flex-direction:column;align-items:center;width:100%;height:100%;padding:1.2rem 2rem 1rem">
  <div class="tv-kicker tv-kicker-center"><DeckIcon name="roadmap" :size="14" tone="soft" />Unser Gegenzug</div>
  <h2 class="tv-title" style="max-width:none;text-align:center;font-size:2rem">Aus Aktivismus wird ein klarer Prozess</h2>
  <div style="width:100%;margin-top:1rem">
    <FlowDiagram
      :steps="[
        { icon: 'bias', title: 'Kontext', detail: 'Wo lohnt Denken überhaupt?' },
        { icon: 'market', title: 'Verhalten', detail: 'Was nimmt der Markt wirklich an?' },
        { icon: 'orderflow', title: 'Freigabe', detail: 'Nur bestätigte Trades bekommen Platz.' }
      ]"
      :cols="3"
    />
  </div>
  <div class="tv-note-line" style="margin-top:0.6rem">Ziel: weniger Trades, bessere Entscheidungen.</div>
  <div style="margin-top:auto;width:100%;text-align:center;padding:1.5rem 3rem;background:rgba(0,0,0,0.3);border-radius:0.75rem">
    <div class="tv-kicker tv-kicker-center"><DeckIcon name="risk" :size="14" tone="soft" />Warum Aktivismus nicht hilft</div>
    <blockquote class="tv-quote" style="margin-top:0.6rem;font-size:1.2rem;max-width:none;text-align:center">
Mehr Analyse führt nicht automatisch zu besseren Trades —
es braucht die richtige Reihenfolge, nicht mehr Signale.
    </blockquote>
    <div class="tv-contract-rail" style="margin-top:0.8rem;justify-content:center">
<span>Bias</span>
<span>Verhalten</span>
<span>Freigabe</span>
    </div>
  </div>
</div>


---
layout: default
class: tv-zone-hook
---

<div style="display:flex;width:100%;height:100%;gap:0;overflow:hidden">
  <div style="width:65%;height:100%;position:relative;flex-shrink:0;display:flex;align-items:center;justify-content:center;background:rgba(0,0,0,0.3)">
    <img src="/assets/selected/kaan-team.avif" alt="Kaan von Traivend" style="width:100%;height:100%;object-fit:contain;display:block" />
    <div style="position:absolute;bottom:1.2rem;left:1.2rem;display:flex;flex-direction:column;gap:0.4rem">
      <div class="tv-overlay-badge">Gründer</div>
      <p class="tv-slide-note" style="margin-top:0.55rem;color:#fff;text-shadow:0 1px 6px rgba(0,0,0,0.7)">Live-Markttraining mit Fokus auf Struktur statt Hype.</p>
    </div>
  </div>
  <div style="width:35%;display:flex;flex-direction:column;justify-content:center;padding:1.2rem 1.4rem;background:rgba(0,0,0,0.45)">
    <div class="tv-kicker"><DeckIcon name="proof" :size="14" tone="soft" />Warum dieser Ansatz wirkt</div>
    <h2 class="tv-title" style="font-size:1.2rem;margin-top:0.5rem">Erfahrung, Team und Live-Begleitung greifen ineinander</h2>
    <div style="display:flex;flex-direction:column;gap:0.6rem;margin-top:0.9rem">
      <article class="tv-proof-support-card">
        <div class="tv-review-headline"><DeckIcon name="proof" :size="16" /><strong>18+ Jahre</strong></div>
        <p>Markterfahrung im Team</p>
      </article>
      <article class="tv-proof-support-card">
        <div class="tv-review-headline"><DeckIcon name="review" :size="16" /><strong>4 Coaches</strong></div>
        <p>direkte Korrektur im Prozess</p>
      </article>
      <article class="tv-proof-support-card">
        <div class="tv-review-headline"><DeckIcon name="timing" :size="16" /><strong>5x pro Woche</strong></div>
        <p>live statt nur Theorie</p>
      </article>
    </div>
    <div class="tv-note-line" style="margin-top:0.8rem;font-size:0.72rem">Wir zeigen keine Theorie-Show, wir zeigen eine umsetzbare Praxisstruktur.</div>
  </div>
</div>


---
layout: proof
class: tv-zone-hook
---

<div style="display:flex;width:100%;height:100%;gap:1.2rem;padding:1.2rem 2rem;align-items:center;justify-content:center">
  <div style="width:50%;display:flex;flex-direction:column;justify-content:center;background:rgba(0,0,0,0.3);border-radius:0.75rem;padding:1.5rem 2rem">
    <div class="tv-kicker"><DeckIcon name="proof" :size="14" tone="soft" />Früher Proof</div>
    <h2 class="tv-title" style="font-size:1.4rem">Traivend in Zahlen</h2>
    <div class="tv-kicker" style="margin-top:1.2rem"><DeckIcon name="proof" :size="14" tone="soft" />Hauptmetrik</div>
    <div class="tv-proof-number" style="font-size:2.6rem;margin-top:0.3rem">
über 2,4 Mio. €
<small style="display:block;font-size:0.8rem;margin-top:0.3rem">dokumentierte Auszahlungen als sichtbarer Ergebnisanker</small>
    </div>
    <div style="margin-top:0.75rem;display:flex;flex-direction:column;gap:0.38rem">
      <div style="display:flex;align-items:center;gap:0.6rem;font-size:0.72rem;color:var(--tv-text-soft)">
        <span style="flex-shrink:0;width:4rem">2,4 Mio.</span>
        <div style="flex:1;height:0.55rem;border-radius:999px;background:rgba(255,255,255,0.1);overflow:hidden">
          <div style="width:92%;height:100%;border-radius:999px;background:linear-gradient(90deg,var(--tv-carrot),var(--tv-mustard));animation:tv-rise 1.2s both"></div>
        </div>
        <span style="color:var(--tv-carrot);font-weight:700">EUR+</span>
      </div>
      <div style="display:flex;align-items:center;gap:0.6rem;font-size:0.72rem;color:var(--tv-text-soft)">
        <span style="flex-shrink:0;width:4rem">1.158+</span>
        <div style="flex:1;height:0.55rem;border-radius:999px;background:rgba(255,255,255,0.1);overflow:hidden">
          <div style="width:76%;height:100%;border-radius:999px;background:linear-gradient(90deg,var(--tv-jasper),var(--tv-carrot));animation:tv-rise 1.4s both"></div>
        </div>
        <span style="color:var(--tv-mustard);font-weight:700">Trader</span>
      </div>
    </div>
    <div class="tv-note-line" style="margin-top:0.5rem">Sichtbare Umsetzung, kein Marketing.</div>
  </div>
  <div style="width:50%;display:grid;grid-template-columns:1fr 1fr;grid-template-rows:1fr 1fr;gap:0.8rem">
    <article class="tv-proof-support-card" style="display:flex;flex-direction:column;justify-content:center;margin:0;border-radius:0.75rem;padding:1rem">
      <div class="tv-review-headline"><DeckIcon name="community" :size="16" /><strong>1.158+ Trader</strong></div>
      <p>aktive Community statt stiller Videobibliothek</p>
    </article>
    <article class="tv-proof-support-card" style="display:flex;flex-direction:column;justify-content:center;margin:0;border-radius:0.75rem;padding:1rem">
      <div class="tv-review-headline"><DeckIcon name="timing" :size="16" /><strong>5x / Woche live</strong></div>
      <p>laufender Marktbezug statt einmaliger Kurslogik</p>
    </article>
    <article class="tv-proof-support-card" style="display:flex;flex-direction:column;justify-content:center;margin:0;border-radius:0.75rem;padding:1rem">
      <div class="tv-review-headline"><DeckIcon name="proof" :size="16" /><strong>18+ Jahre</strong></div>
      <p>Markterfahrung im Team als Operating-Rückgrat</p>
    </article>
    <article class="tv-proof-support-card" style="display:flex;flex-direction:column;justify-content:center;margin:0;border-radius:0.75rem;padding:1rem">
      <div class="tv-review-headline"><DeckIcon name="review" :size="16" /><strong>4 Coaches</strong></div>
      <p>enge Begleitung statt Ein-Mann-Massenkurs</p>
    </article>
  </div>
</div>


---
layout: default
class: tv-zone-hook
---

<div style="display:flex;flex-direction:column;align-items:center;justify-content:center;min-height:100%;text-align:center">
<div class="tv-kicker tv-kicker-center"><DeckIcon name="market" :size="14" tone="soft" />Traivend-DNA</div>
<h2 class="tv-title" style="max-width:none;text-align:center">Das System basiert auf drei Dingen</h2>
<div class="tv-pillars" style="margin-top:0.9rem">
<div class="tv-pillar">
<h4>Logik vor Magie</h4>
<p>Kontext first, dann Entry.</p>
</div>
<div class="tv-pillar">
<h4>Markt vor Theorie</h4>
<p>Charts, Live-Bezug, Review-Kriterien.</p>
</div>
<div class="tv-pillar">
<h4>Begleitung vor Überforderung</h4>
<p>Gestufter Lernweg, kein Overload.</p>
</div>
</div>
</div>


---
layout: default
class: tv-zone-hook
---

<div style="display:flex;flex-direction:column;width:100%;height:100%;padding:0.8rem 2rem 0">
  <div style="text-align:center;margin-bottom:0.5rem">
    <div class="tv-kicker tv-kicker-center"><DeckIcon name="roadmap" :size="14" tone="soft" />Lernvertrag</div>
    <h2 class="tv-title" style="max-width:none;text-align:center;font-size:1.6rem">Mit diesem Raster gehst du heute raus</h2>
  </div>
  <div style="display:grid;grid-template-columns:1fr 1fr 1fr 1fr;gap:0.7rem;width:100%">
    <div class="tv-check-card" style="margin:0">
      <h4>Bias lesen</h4>
      <p>Grösseren Kontext auswerten, bevor Entry relevant wird.</p>
    </div>
    <div class="tv-check-card" style="margin:0">
      <h4>Marktcharakteristik</h4>
      <p>Dominante Marktdynamik bestimmen und Modell ausrichten.</p>
    </div>
    <div class="tv-check-card" style="margin:0">
      <h4>Price Action</h4>
      <p>Erwartung am Level präzisieren, bevor Orderflow kommt.</p>
    </div>
    <div class="tv-check-card" style="margin:0">
      <h4>A++ Umfeld</h4>
      <p>Reproduzierbares Modell, wann ein A++-Setup entsteht.</p>
    </div>
  </div>
  <div style="display:flex;gap:0.7rem;margin-top:0.5rem;width:100%">
    <article class="tv-proof-support-card" style="flex:1;margin:0">
      <div class="tv-review-headline"><DeckIcon name="proof" :size="15" /><strong>A++-Filter</strong></div>
      <p>Bias, Verhalten und Freigabe müssen gleichzeitig stimmen.</p>
    </article>
    <article class="tv-proof-support-card" style="flex:1;margin:0">
      <div class="tv-review-headline"><DeckIcon name="review" :size="15" /><strong>Review-Fokus</strong></div>
      <p>Bewertet wird die Entscheidungskette, nicht nur das Ergebnis.</p>
    </article>
  </div>
  <div style="flex:1;width:calc(100% + 4rem);margin-left:-2rem;margin-top:0.6rem;padding:0.8rem 2rem;background:rgba(0,0,0,0.4);display:flex;flex-direction:column;justify-content:center">
    <div class="tv-kicker"><DeckIcon name="bias" :size="14" tone="soft" />Wichtig</div>
    <h3 style="font-size:1.42rem;margin-top:0.4rem">Wir suchen heute keine 20 Trades.</h3>
    <p style="margin-top:0.4rem;font-size:0.86rem;color:rgba(253,247,239,0.8)">
Wir suchen ein klares Modell dafür, wann überhaupt ein A++-Umfeld da ist.
    </p>
    <ExecutionPhases />
    <p class="tv-note-line" style="margin-top:0.4rem">
Qualität vor Frequenz — das ist die einzige Metrik, die im Review zählt.
    </p>
  </div>
</div>


---
layout: default
class: tv-zone-bias
---

<div style="display:flex;flex-direction:column;height:100%;padding:1rem 2rem 0.8rem;gap:0.8rem">
  <div style="text-align:center">
    <div class="tv-kicker tv-kicker-center"><DeckIcon name="market" :size="14" tone="soft" />Marktlogik</div>
    <h2 class="tv-title" style="max-width:none;text-align:center;font-size:2rem">Der Markt ist eine Auktion, keine Zufallsmaschine</h2>
    <p style="margin-top:0.5rem;font-size:0.9rem;color:rgba(253,247,239,0.75)">Preise bewegen sich, weil Akzeptanz, Ablehnung und Dynamik ständig neu verhandelt werden.</p>
  </div>
  <div style="flex:1;min-height:0"><AuctionModel /></div>
  <div style="display:grid;grid-template-columns:1fr auto 1fr;gap:1.2rem;align-items:center">
    <blockquote class="tv-quote" style="font-size:0.95rem">Wo sind wir, was versucht der Markt und was wird gerade angenommen?</blockquote>
    <div class="tv-contract-rail" style="flex-direction:column;gap:0.4rem">
      <span>Location</span><span>Akzeptanz</span><span>Ablehnung</span><span>Dynamik</span>
    </div>
    <div style="display:flex;flex-direction:column;gap:0.5rem">
      <article class="tv-proof-support-card" style="margin:0"><div class="tv-review-headline"><DeckIcon name="risk" :size="15" /><strong>Falsche Frage</strong></div><p>Welches Setup ist das?</p></article>
      <article class="tv-proof-support-card" style="margin:0"><div class="tv-review-headline"><DeckIcon name="market" :size="15" /><strong>Richtige Frage</strong></div><p>Was wird hier gerade angenommen?</p></article>
    </div>
  </div>
</div>


---
layout: default
class: tv-zone-bias
---

<div style="display:flex;flex-direction:column;align-items:center;justify-content:center;min-height:100%;text-align:center">
<div class="tv-kicker tv-kicker-center"><DeckIcon name="bias" :size="14" tone="soft" />Die drei Arbeitsbausteine</div>
<h2 class="tv-title" style="max-width:none;text-align:center">So denken wir uns von oben nach unten in den Trade</h2>
<div class="tv-pillars" style="margin-top:1.1rem">
<div class="tv-pillar">
<div class="tv-overlay-badge" style="margin-bottom:0.72rem">Layer 1</div>
<h4>Bias</h4>
<p>Wo liegt die wahrscheinlichere Bewegungsrichtung — und welches Umfeld haben wir überhaupt?</p>
</div>
<div class="tv-pillar">
<div class="tv-overlay-badge" style="margin-bottom:0.72rem">Layer 2</div>
<h4>Marktcharakteristik &amp; Price Action</h4>
<p>Wie verhält sich der Markt an wichtigen Punkten — und wie gesund ist die Bewegung?</p>
</div>
<div class="tv-pillar">
<div class="tv-overlay-badge" style="margin-bottom:0.72rem">Layer 3</div>
<h4>Orderflow</h4>
<p>Bekomme ich im Moment der Entscheidung echte Bestätigung — oder bleibe ich draussen?</p>
</div>
</div>
</div>


---
layout: default
class: tv-zone-bias
---

<div style="display:flex;flex-direction:column;height:100%;padding:1rem 2rem 0.8rem">
  <div style="text-align:center;margin-bottom:0.8rem">
    <div class="tv-kicker tv-kicker-center"><DeckIcon name="risk" :size="14" tone="soft" />Der häufigste Denkfehler</div>
    <h2 class="tv-title" style="max-width:none;text-align:center;font-size:1.8rem">Viele Trader starten genau an der falschen Stelle</h2>
  </div>
  <div style="display:grid;grid-template-columns:0.6fr 0.4fr;gap:1.5rem;flex:1;align-items:center">
    <div style="padding-left:1rem">
      <ul class="tv-bullet-list" style="font-size:1.1rem">
        <li>Wollen sofort einen Entry.</li>
        <li>Interpretieren jede Reaktion als Signal.</li>
        <li>Lesen Bubbles ohne übergeordneten Kontext.</li>
        <li>Nennen es "verpasst" — obwohl kein sauberer Read da war.</li>
      </ul>
    </div>
    <div class="tv-dark-band" style="padding:1.2rem;border-radius:1rem">
      <div class="tv-overlay-badge" style="margin-bottom:0.8rem">Richtige Reihenfolge</div>
      <div style="display:flex;flex-direction:column;gap:0.6rem">
        <div class="tv-stage-card" style="display:flex;align-items:center;gap:0.8rem;padding:0.7rem 0.9rem"><div class="tv-overlay-badge" style="margin:0;flex-shrink:0">1</div><div><h4 style="font-size:0.88rem">Wo bin ich?</h4><p style="font-size:0.72rem;margin-top:0.2rem">Location bestimmen</p></div></div>
        <div class="tv-stage-card" style="display:flex;align-items:center;gap:0.8rem;padding:0.7rem 0.9rem"><div class="tv-overlay-badge" style="margin:0;flex-shrink:0">2</div><div><h4 style="font-size:0.88rem">Was ist dominant?</h4><p style="font-size:0.72rem;margin-top:0.2rem">Charakter lesen</p></div></div>
        <div class="tv-stage-card" style="display:flex;align-items:center;gap:0.8rem;padding:0.7rem 0.9rem"><div class="tv-overlay-badge" style="margin:0;flex-shrink:0">3</div><div><h4 style="font-size:0.88rem">Was erwarte ich?</h4><p style="font-size:0.72rem;margin-top:0.2rem">Nächstes Verhalten formulieren</p></div></div>
        <div class="tv-stage-card" style="display:flex;align-items:center;gap:0.8rem;padding:0.7rem 0.9rem"><div class="tv-overlay-badge" style="margin:0;flex-shrink:0">4</div><div><h4 style="font-size:0.88rem">Wird das bestätigt?</h4><p style="font-size:0.72rem;margin-top:0.2rem">Orderflow bestätigt</p></div></div>
      </div>
    </div>
  </div>
</div>


---
layout: default
class: tv-zone-bias
---

<div style="display:flex;flex-direction:column;align-items:center;justify-content:center;height:100%;padding:1.2rem 2rem">
  <div class="tv-kicker tv-kicker-center"><DeckIcon name="roadmap" :size="14" tone="soft" />Entscheidungsschleife</div>
  <h2 class="tv-title" style="max-width:none;text-align:center;font-size:2rem">Ein sauberer Trade braucht immer dieselbe Reihenfolge</h2>
  <FlowDiagram
    :cols="4"
    :steps="[
      { icon: 'location', title: 'Location', detail: 'Wo im grösseren Bild stehen wir gerade?' },
      { icon: 'roadmap', title: 'Erwartung', detail: 'Welche Reaktion ist wahrscheinlicher?' },
      { icon: 'review', title: 'Bestätigung', detail: 'Price Action und Orderflow bestätigen.' },
      { icon: 'execution', title: 'Execution', detail: 'Grösse, Risiko und Management folgen.' }
    ]"
    style="width:100%;margin-top:1.2rem"
  />
  <div class="tv-dark-band" style="margin-top:1.5rem;width:100%;padding:1rem 2rem;text-align:center;border-radius:0.85rem">
    <p style="font-size:1.3rem;font-weight:600;color:var(--tv-paper)">Dieselbe Reihenfolge — jeden Tag, jeder Trade.</p>
  </div>
</div>


---
layout: default
class: tv-zone-bias
---

<div style="display:grid;grid-template-columns:1fr 1fr;height:100%;gap:0">
  <div style="display:flex;flex-direction:column;justify-content:center;padding:2rem 2.5rem;background:linear-gradient(135deg,rgba(99,102,241,0.06),rgba(139,92,246,0.03))">
    <div class="tv-kicker"><DeckIcon name="bias" :size="14" tone="soft" />Bias</div>
    <h2 class="tv-title" style="font-size:1.8rem">Bias ist kein Gefühl. Bias ist ein strukturiertes Marktmodell.</h2>
    <p style="margin-top:0.8rem;font-size:0.92rem;color:rgba(253,247,239,0.78)">Welche Richtung hat in diesem Umfeld den besseren Rückenwind?</p>
    <ul class="tv-bullet-list" style="margin-top:1rem">
      <li>Ein strukturell belegtes Szenario, keine Meinung.</li>
      <li>Hat immer einen Invalidierungspunkt — sonst ist es Hoffnung.</li>
      <li>Reduziert Aktivität statt sie zu erhöhen.</li>
    </ul>
  </div>
  <div style="display:flex;flex-direction:column;align-items:center;justify-content:center;padding:1.5rem;background:rgba(0,0,0,0.25)">
    <div class="tv-overlay-badge" style="margin-bottom:1rem">Bias in 3 Ebenen</div>
    <BiasStackDiagram />
  </div>
</div>


---
layout: default
class: tv-zone-bias
---

<div style="display:grid;grid-template-columns:0.4fr 0.6fr;height:100%;gap:1rem;align-items:center;padding:1rem 1.5rem">
<div>
  <div class="tv-kicker"><DeckIcon name="bias" :size="14" tone="soft" />Bias-Ebene 1</div>
  <h2 class="tv-title" style="font-size:1.6rem">Makro-Bias</h2>
  <ul class="tv-bullet-list" style="margin-top:0.8rem">
    <li>Höherer Zeitrahmen, dominante Struktur.</li>
    <li>Wo liegen Akzeptanz- und Ablehnungszonen?</li>
    <li>Welche Richtung hat Raum?</li>
  </ul>
  <p class="tv-note-line">Definiert das Spielfeld, nicht den Entry.</p>
</div>
<div class="tv-image-frame tv-image-frame-dark">
  <img src="/assets/selected/chart-bias-context.png" alt="Praxisbeispiel: Makro-Bias" style="width:100%;object-fit:contain" />
  <div class="tv-image-caption">Praxisbeispiel: HTF-Kontext</div>
</div>
</div>


---
layout: default
class: tv-zone-bias
---

<div class="tv-two-column">
<div class="tv-panel tv-panel-lg">
<div class="tv-kicker"><DeckIcon name="timing" :size="14" tone="soft" />Bias-Ebene 2</div>
<h2 class="tv-title">Intraday-Bias</h2>
<ul class="tv-bullet-list" style="margin-top:1rem">
<li>Wie ist das Tagesumfeld gebaut?</li>
<li>Opening Context, Overnight-Positioning und erste Tagesrange einordnen.</li>
<li>Welche Seite bekommt die saubereren Bedingungen?</li>
<li>Balance oder Imbalance — Tagesziel schon erreicht?</li>
</ul>
<p class="tv-note-line">Intraday-Bias reduziert Optionen auf wenige realistische Szenarien.</p>
</div>
<div class="tv-dark-band tv-panel-lg">
<div class="tv-kicker"><DeckIcon name="timing" :size="14" tone="soft" />Tagesfokus-Anker</div>
<div class="tv-check-grid" style="margin-top:1rem">
<div class="tv-check-card">
<h4>Sammelzonen</h4>
<p>POC, Value Area und Overnight-Extrema als Referenzpunkte einordnen.</p>
</div>
<div class="tv-check-card">
<h4>Extrempunkte</h4>
<p>Overnight High / Low und Session-Extrema als Reaktionszonen lesen.</p>
</div>
<div class="tv-check-card">
<h4>Opening Range</h4>
<p>Erste Tagesrange als Akzeptanzrahmen — Breakout oder Ablehnung?</p>
</div>
<div class="tv-check-card">
<h4>HTF-Range</h4>
<p>Wochen- und Tagesziel im grösseren Bild — Raum oder Widerstand?</p>
</div>
</div>
</div>
</div>


---
layout: default
class: tv-zone-bias
---

<div style="display:flex;flex-direction:column;justify-content:center;height:100%;padding:1.2rem 2rem">
  <div style="text-align:center;margin-bottom:0.8rem">
    <div class="tv-kicker tv-kicker-center"><DeckIcon name="execution" :size="14" tone="soft" />Bias-Ebene 3 — Live-Bias</div>
    <h2 class="tv-title" style="max-width:none;text-align:center;font-size:1.8rem">Echtzeit-Korrektur ohne das Modell zu zerstören</h2>
  </div>
  <div style="display:grid;grid-template-columns:repeat(4,1fr);gap:0.7rem">
    <div class="tv-check-card" style="margin:0;text-align:center;padding:1rem"><h4>Delta-Shifts</h4><p>Wer baut Druck auf, wer lässt nach?</p></div>
    <div class="tv-check-card" style="margin:0;text-align:center;padding:1rem"><h4>Absorption</h4><p>Grosse Orders werden unsichtbar aufgenommen.</p></div>
    <div class="tv-check-card" style="margin:0;text-align:center;padding:1rem"><h4>Hidden Orders</h4><p>Stille Accumulation an Schlüsselzonen.</p></div>
    <div class="tv-check-card" style="margin:0;text-align:center;padding:1rem"><h4>Velocity</h4><p>Echte Initiative oder nur Noise?</p></div>
  </div>
  <div class="tv-dark-band" style="margin-top:0.8rem;padding:0.8rem 1.5rem;text-align:center;border-radius:0.85rem">
    <p style="font-size:1.1rem;color:var(--tv-paper)">Bestätigt → weiter. Nicht bestätigt → Geduld. Widerlegt → umdenken.</p>
  </div>
</div>


---
layout: default
class: tv-zone-bias
---

<div style="display:flex;flex-direction:column;height:100%;padding:1.2rem 2rem 0.8rem">
  <div style="text-align:center;margin-bottom:0.6rem">
    <div class="tv-kicker tv-kicker-center"><DeckIcon name="execution" :size="14" tone="soft" />Bias und Execution</div>
    <h2 class="tv-title" style="max-width:none;text-align:center;font-size:1.9rem">Bias verändert nicht nur die Richtung. Er verändert dein Verhalten.</h2>
  </div>
  <div style="display:grid;grid-template-columns:repeat(4,1fr);gap:0.8rem;flex:1;align-content:center">
    <div class="tv-stage-card" style="padding:1.2rem;text-align:center"><div class="tv-overlay-badge" style="margin-bottom:0.5rem">Selektivität</div><p>Weniger Trades, klarere Seite.</p></div>
    <div class="tv-stage-card" style="padding:1.2rem;text-align:center"><div class="tv-overlay-badge" style="margin-bottom:0.5rem">Size</div><p>Mehr Vertrauen, wo Kontext stimmt.</p></div>
    <div class="tv-stage-card" style="padding:1.2rem;text-align:center"><div class="tv-overlay-badge" style="margin-bottom:0.5rem">Management</div><p>Gute Trades aushalten, weil der Grund klar ist.</p></div>
    <div class="tv-stage-card" style="padding:1.2rem;text-align:center"><div class="tv-overlay-badge" style="margin-bottom:0.5rem">Review</div><p>Prozessfehler von Marktfehlern trennen.</p></div>
  </div>
  <div class="tv-dark-band" style="padding:1.2rem 2rem;text-align:center;border-radius:0.85rem;margin-top:auto">
    <h3 style="font-size:1.6rem">Bias soll dich beruhigen, nicht aufladen.</h3>
    <div class="tv-contract-rail" style="margin-top:0.8rem;justify-content:center">
      <span style="background:rgba(21,128,61,0.15);border-color:rgba(21,128,61,0.2);color:#4ade80">Bias klar → Execution</span>
      <span style="background:rgba(185,28,28,0.15);border-color:rgba(185,28,28,0.2);color:#f87171">Bias unklar → Abwarten</span>
    </div>
  </div>
</div>


---
layout: default
class: tv-zone-bias
---

<div style="position:relative;height:100%;overflow:hidden">
  <img src="/assets/selected/chart-bias-context.png" alt="Bias Invalidierungspunkt Chart" style="width:100%;height:100%;object-fit:contain;background:rgba(0,0,0,0.3)" />
  <div style="position:absolute;inset:0;background:linear-gradient(to left,rgba(10,9,14,0.92) 35%,rgba(10,9,14,0.3) 65%,transparent);display:flex;align-items:center;justify-content:flex-end">
    <div style="width:38%;padding:2rem 2.5rem 2rem 1.5rem">
      <div class="tv-kicker"><DeckIcon name="bias" :size="14" tone="soft" />Chart-Beispiel</div>
      <h2 class="tv-title" style="font-size:1.5rem">Ein Bias ist nur so gut wie seine Begründung</h2>
      <ul class="tv-bullet-list" style="margin-top:0.8rem">
        <li>Wo ist der Markt überdehnt oder gut positioniert?</li>
        <li>Welche Reaktion ist an dieser Stelle logisch?</li>
        <li>Was killt deinen Bias?</li>
      </ul>
      <p class="tv-note-line">Bias ohne Invalidierung ist Hoffnung, keine Analyse.</p>
    </div>
  </div>
</div>


---
layout: practice
class: tv-zone-bias
---

<div style="display:flex;flex-direction:column;justify-content:center;height:100%;padding:1.5rem 2.5rem">
<div class="tv-kicker"><DeckIcon name="review" :size="14" tone="soft" />Praxisblock 1</div>
<h2 class="tv-title" style="font-size:1.8rem">Bias in 90 Sekunden</h2>
<p style="margin-top:0.85rem;font-size:0.95rem;color:var(--tv-text-soft)">
Schau dir den Chart an. Beantworte diese vier Fragen — in dieser Reihenfolge.
</p>
<div class="tv-stage-grid" style="margin-top:1.1rem">
<div class="tv-stage-card">
<div class="tv-overlay-badge" style="margin-bottom:0.55rem;font-size:0.64rem">Frage 1</div>
<h4>Wo stehen wir?</h4>
<p>Was zeigt der HTF-Chart gerade — Struktur, Range, Extrema?</p>
</div>
<div class="tv-stage-card">
<div class="tv-overlay-badge" style="margin-bottom:0.55rem;font-size:0.64rem">Frage 2</div>
<h4>Wo liegt der Anker?</h4>
<p>Wo sind POC, Value Area und Overnight-Extrema?</p>
</div>
<div class="tv-stage-card">
<div class="tv-overlay-badge" style="margin-bottom:0.55rem;font-size:0.64rem">Frage 3</div>
<h4>Was ist wahrscheinlicher?</h4>
<p>Welche Richtung hat in diesem Umfeld den besseren Rückenwind?</p>
</div>
<div class="tv-stage-card">
<div class="tv-overlay-badge" style="margin-bottom:0.55rem;font-size:0.64rem">Frage 4</div>
<h4>Was killt den Bias?</h4>
<p>Wo liegt der Invalidierungspunkt — konkret, nicht ungefähr?</p>
</div>
</div>
<p class="tv-note-line">Timer: 90 Sekunden. Danach teilen wir im Raum.</p>
</div>


---
layout: default
class: tv-zone-bias
---

<div class="tv-two-column">
<div class="tv-panel tv-panel-lg">
<div class="tv-kicker"><DeckIcon name="review" :size="14" tone="soft" />Debrief</div>
<h2 class="tv-title">Worauf wir im Bias-Review achten</h2>
<div class="tv-check-grid" style="margin-top:1rem">
<div class="tv-check-card">
<div style="display:flex;align-items:center;gap:0.5rem;margin-bottom:0.45rem">
<DeckIcon name="location" :size="16" />
<strong>Ortsbezogen</strong>
</div>
<p>Bias hängt an einer relevanten Zone, nicht nur an einer Richtungsidee.</p>
</div>
<div class="tv-check-card">
<div style="display:flex;align-items:center;gap:0.5rem;margin-bottom:0.45rem">
<DeckIcon name="roadmap" :size="16" />
<strong>Erwartung</strong>
</div>
<p>Beschreibt das nächste logische Verhalten, nicht das Wunschziel.</p>
</div>
<div class="tv-check-card">
<div style="display:flex;align-items:center;gap:0.5rem;margin-bottom:0.45rem">
<DeckIcon name="risk" :size="16" />
<strong>Invalidierung</strong>
</div>
<p>Klar benennen, was die Idee sachlich killt.</p>
</div>
<div class="tv-check-card">
<div style="display:flex;align-items:center;gap:0.5rem;margin-bottom:0.45rem">
<DeckIcon name="review" :size="16" />
<strong>Aktivität</strong>
</div>
<p>Sauberer Bias reduziert Aktivität, macht Nicht-Handeln zur Option.</p>
</div>
</div>
</div>
<div class="tv-dark-band tv-panel-lg">
<div class="tv-kicker"><DeckIcon name="roadmap" :size="14" tone="soft" />Loop 1</div>
<div class="tv-overlay-badge" style="margin-top:0.85rem">Bias Mastery</div>
<h3 style="font-size:1.45rem;margin-top:0.75rem">Bias Mastery ist genau für diesen Schritt gebaut.</h3>
<FlowDiagram
  :cols="1"
  :steps="[
    { icon: 'bias', title: 'Bias lesen', detail: 'Alle drei Ebenen verbinden.' },
    { icon: 'review', title: 'Unsicherheit reduzieren', detail: 'Richtung und Kill-Level klarhalten.' },
    { icon: 'roadmap', title: 'Sauber einsteigen', detail: 'Daraus wird Bias Mastery relevant.' }
  ]"
/>
</div>
</div>



---
layout: section
class: tv-zone-character
---

<div style="display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;height:100%;padding:2rem">
<div class="tv-kicker"><DeckIcon name="market" :size="14" tone="soft" />Kapitel 2</div>
<h1 class="tv-title-xl" style="margin-top:0.5rem;font-size:3.2rem">Marktcharakter&shy;istiken</h1>
<p class="tv-subtitle" style="margin-top:0.72rem;max-width:38rem;font-size:1.3rem">Nicht jede Reaktion meint das Gleiche. Erst die Charakteristik gibt ihr Bedeutung.</p>
<div class="tv-tag-row" style="margin-top:1.4rem;justify-content:center">
<span class="tv-tag"><DeckIcon name="market" :size="14" tone="soft" />Location</span>
<span class="tv-tag"><DeckIcon name="market" :size="14" tone="soft" />Sweep</span>
<span class="tv-tag"><DeckIcon name="timing" :size="14" tone="soft" />Exhaustion</span>
<span class="tv-tag"><DeckIcon name="timing" :size="14" tone="soft" />Opening Range</span>
</div>
<div class="tv-overlay-badge" style="margin-top:1.6rem">Von Bias zu Verhalten</div>
<div style="display:grid;grid-template-columns:repeat(3,1fr);gap:0.85rem;margin-top:1.2rem;max-width:52rem">
<div class="tv-check-card">
<h4>Location</h4>
<p>Wo reagiert der Markt — warum ist das wichtiger als die Grösse?</p>
</div>
<div class="tv-check-card">
<h4>Sweep &amp; Exhaustion</h4>
<p>Breakout echt oder nur ein Test mit Rückzug?</p>
</div>
<div class="tv-check-card">
<h4>Opening Range &amp; OWA</h4>
<p>Wie die erste Tagesrange den ganzen Tag prägt.</p>
</div>
</div>
<div class="tv-note-line" style="margin-top:1.2rem">Jetzt: wie sich der Markt an wichtigen Orten tatsächlich verhält.</div>
</div>


---
layout: default
class: tv-zone-character
---

<div style="display:grid;grid-template-columns:0.7fr 1.3fr;height:100%;gap:0">
<div class="tv-panel tv-panel-lg" style="display:flex;flex-direction:column;justify-content:center;padding:1.5rem">
  <div class="tv-kicker"><DeckIcon name="market" :size="14" tone="soft" />Location</div>
  <h2 class="tv-title" style="font-size:1.35rem">Wo eine Reaktion passiert, ist oft wichtiger als wie gross sie ist</h2>
  <ul class="tv-bullet-list">
<li>Reaktionen an relevanten Zonen sind echte Informationspunkte.</li>
<li>Reaktionen mitten im Nichts sind meistens nur Geräusch.</li>
<li>Location gibt dir erst die Berechtigung, Price Action ernst zu nehmen.</li>
  </ul>
  <div class="tv-note-line">
<strong>Relevante Location-Typen:</strong> VTH / VTL, POC, VWAP, Asia High / Low, Range-Extrema
  </div>
</div>
<div style="position:relative;overflow:hidden">
  <img src="/assets/selected/chart-location-sweep.png" alt="Location und Sweep Chart" style="height:100%;width:100%;object-fit:contain" />
  <div class="tv-image-caption" style="position:absolute;bottom:0.8rem;left:0.8rem;right:0.8rem;background:rgba(0,0,0,0.75);padding:0.5rem 0.8rem;border-radius:0.5rem">Dieselbe Bewegung an zwei verschiedenen Orten ergibt zwei völlig verschiedene Bedeutungen.</div>
</div>
</div>


---
layout: default
class: tv-zone-character
---

<div style="display:flex;flex-direction:column;height:100%;padding:1.5rem 2rem;gap:1rem">
<div style="display:flex;align-items:baseline;gap:1rem">
  <div class="tv-kicker"><DeckIcon name="market" :size="14" tone="soft" />Sweep / Abgriff</div>
</div>
<h2 class="tv-title" style="font-size:1.6rem;margin:0">Liquiditätsabgriff ist keine Richtung — sondern eine Frage der Folge-Reaktion</h2>

<div style="display:grid;grid-template-columns:0.8fr 0.8fr 1.4fr;gap:0.85rem;flex:1">
  <div class="tv-check-card" style="display:flex;flex-direction:column;justify-content:center">
<h4>Was wir sehen wollen</h4>
<p>Level sweepen, Akzeptanz ablehnen, schnelle Rückeroberung oder klare Gegen-Reaktion innerhalb weniger Candles.</p>
  </div>
  <div class="tv-check-card" style="display:flex;flex-direction:column;justify-content:center">
<h4>Was uns warnen sollte</h4>
<p>Sweep feiern, obwohl direkt danach starke Fortsetzung und Akzeptanz in Sweep-Richtung einsetzt.</p>
  </div>
  <div style="position:relative;overflow:hidden;border-radius:0.85rem">
<img src="/assets/selected/chart-location-sweep.png" alt="Sweep Beispiel" style="height:100%;width:100%;object-fit:contain" />
<p class="tv-image-caption" style="position:absolute;bottom:0.5rem;left:0.5rem;right:0.5rem;background:rgba(0,0,0,0.75);padding:0.4rem 0.6rem;border-radius:0.4rem;font-size:0.75rem">Sweep unter dem Low mit Folge-Reaktion</p>
  </div>
</div>

<blockquote class="tv-quote" style="margin:0;font-size:1.2rem">
  Der Sweep ist nur der Anfang der Geschichte. Nicht die Pointe.
</blockquote>
</div>


---
layout: default
class: tv-zone-character
---

<div style="display:grid;grid-template-columns:1.4fr 0.6fr;height:100%;gap:0">
<div style="position:relative;overflow:hidden">
  <img src="/assets/selected/chart-continuation.png" alt="Continuation Chart" style="height:100%;width:100%;object-fit:contain" />
  <div style="position:absolute;bottom:0;left:0;right:0;background:linear-gradient(to top,rgba(0,0,0,0.9),rgba(0,0,0,0.4) 80%,transparent);padding:0.8rem 1.5rem 0.6rem">
    <div class="tv-kicker" style="color:rgba(255,255,255,0.85)"><DeckIcon name="market" :size="14" tone="soft" />Exhaustion vs. Fortsetzung</div>
    <h2 class="tv-title" style="color:#fff;font-size:1.2rem;margin-top:0.3rem;-webkit-text-fill-color:#fff">Die Qualität der Folge-Bewegung entscheidet alles</h2>
  </div>
</div>

<div style="display:flex;flex-direction:column;gap:0;height:100%">
<div class="tv-dark-band" style="padding:1.2rem 1.1rem;flex:1;display:flex;flex-direction:column;justify-content:center">
<h4 style="color: var(--tv-jasper); margin-bottom: 0.45rem; font-size: 0.88rem; letter-spacing: 0.06em; text-transform: uppercase">Exhaustion</h4>
<ul class="tv-bullet-list" style="margin-top: 0">
        <li>Starker Impuls ohne nachfolgende Akzeptanz</li>
        <li>Schnelle Gegenreaktion mit hohem Volumen</li>
        <li>Markt kehrt in die ursprüngliche Range zurück</li>
</ul>
</div>

<div class="tv-dark-band" style="padding:1.2rem 1.1rem;flex:1;display:flex;flex-direction:column;justify-content:center;border-top:1px solid rgba(255,255,255,0.06)">
<h4 style="color: var(--tv-mustard); margin-bottom: 0.45rem; font-size: 0.88rem; letter-spacing: 0.06em; text-transform: uppercase">Fortsetzung</h4>
<ul class="tv-bullet-list" style="margin-top: 0">
        <li>Impuls + konstruktive Konsolidierung</li>
        <li>Erneute Teilnahme und steigendes Engagement</li>
        <li>Markt akzeptiert neue Preisbereiche</li>
</ul>
</div>
</div>
</div>


---
layout: default
class: tv-zone-character
---

<div style="display:grid;grid-template-columns:1.5fr 0.5fr;height:100%;gap:0">
<div class="tv-panel tv-panel-lg" style="display:flex;flex-direction:column;justify-content:center;padding:2rem 2.5rem">
  <div class="tv-kicker"><DeckIcon name="timing" :size="14" tone="soft" />Opening Range</div>
  <h2 class="tv-title" style="font-size:1.7rem">Die erste Tagesrange ist ein Referenzrahmen, kein Entry-Signal</h2>
  <ul class="tv-bullet-list" style="font-size:1.05rem">
<li>Zeigt, wo frühe Marktteilnehmer Akzeptanz gefunden haben.</li>
<li>Breakouts mit Positioning und Teilnahme sind wertvoll — ohne Kontext nicht.</li>
<li>Retests sind oft informativer als der erste Impuls.</li>
<li>Eng = komprimierte Energie. Weit = bereits verteilte Energie.</li>
  </ul>
</div>

<div class="tv-dark-band" style="display:flex;flex-direction:column;justify-content:center;padding:1.5rem;height:100%">
  <div class="tv-kicker"><DeckIcon name="timing" :size="14" tone="soft" />Arbeitsfrage</div>
  <h3 style="font-size:1.3rem;line-height:1.2;margin-top:0.5rem">
    Wird die frühe Tagesrange bestätigt, verworfen oder nur kurz liquidiert?
  </h3>
  <div class="tv-note-line" style="margin-top: 1rem; padding-top: 0.9rem">
    Die Antwort darauf formt deinen Tagesplan.
  </div>
</div>
</div>


---
layout: default
class: tv-zone-character
---

<div style="display:flex;flex-direction:column;height:100%;padding:1.5rem 2rem;gap:1.2rem">
<div>
  <div class="tv-kicker"><DeckIcon name="bias" :size="14" tone="soft" />Pre-Market</div>
  <h2 class="tv-title" style="font-size:1.65rem;margin-top:0.3rem">Überdehnung vor dem Open verändert den Charakter des Tages</h2>
</div>
<div style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:0.85rem;flex:1">
  <div class="tv-check-card" style="display:flex;flex-direction:column;justify-content:center">
<p style="font-size:1.05rem">Starke Vorbewegung kann Tages-Energie vorwegnehmen.</p>
  </div>
  <div class="tv-check-card" style="display:flex;flex-direction:column;justify-content:center">
<p style="font-size:1.05rem">Je weiter gelaufen, desto wichtiger: Fortsetzung vs. Mean Reversion.</p>
  </div>
  <div class="tv-check-card" style="display:flex;flex-direction:column;justify-content:center">
<p style="font-size:1.05rem">Overstretch ohne Folge-Teilnahme ist ein Warnsignal.</p>
  </div>
</div>
<div class="tv-dark-band" style="padding:1.2rem 1.5rem;border-radius:0.85rem;display:grid;grid-template-columns:1fr 1fr;gap:2rem;align-items:center">
  <div>
    <div class="tv-kicker"><DeckIcon name="timing" :size="14" tone="soft" />Timing-Regel</div>
    <h3 style="font-size:1.45rem;line-height:1.15;margin-top:0.5rem">
      Je später du kommst,<br />desto sauberer muss<br />dein Read sein.
    </h3>
  </div>
  <div>
    <div class="tv-note-line" style="margin:0">Premarket als Kontext für den Open lesen, nicht als Chart.</div>
    <div class="tv-note-line" style="margin-top:0.6rem">
      Frühe Trader arbeiten mit Unsicherheit. Späte Trader müssen Qualität voraussetzen.
    </div>
  </div>
</div>
</div>


---
layout: default
class: tv-zone-character
---

<div style="display:grid;grid-template-columns:1fr 1fr;height:100%;gap:0">
<div style="position:relative;overflow:hidden">
<img src="/assets/selected/chart-continuation.png" alt="OWA und Fakeout Beispiel" style="height:100%;width:100%;object-fit:contain" />
<p class="tv-image-caption" style="position:absolute;bottom:0.6rem;left:0.5rem;right:0.5rem;background:rgba(0,0,0,0.75);padding:0.4rem 0.7rem;border-radius:0.4rem;font-size:0.75rem">Fakeout: kurzer Stich ohne Folge-Akzeptanz — Markt kehrt in die Range zurück.</p>
</div>
<div class="tv-panel tv-panel-lg" style="padding:1.5rem 2rem;display:flex;flex-direction:column;justify-content:center">
<div class="tv-kicker"><DeckIcon name="market" :size="14" tone="soft" />OWA / Fakeouts</div>
<h2 class="tv-title" style="font-size:1.5rem">Nicht jeder Breakout ist eine Initiative. Manche sind nur ein Test mit Rückzug.</h2>

<div class="tv-check-grid" style="margin-top:1.1rem;display:grid;grid-template-columns:1fr 1fr;gap:0.7rem">
  <div class="tv-check-card">
<h4>Echter Ausbruch</h4>
<p>Akzeptanz, konstruktiver Retest, erneute Teilnahme. Der Markt lässt dich einsteigen.</p>
  </div>
  <div class="tv-check-card">
<h4>Fakeout / OWA</h4>
<p>Kurzer Stich, keine Folge-Akzeptanz, schnelle Rückkehr in die Range.</p>
  </div>
  <div class="tv-check-card">
<h4>Die drei Fragen</h4>
<p>Wo sind wir? Wie reagiert der Markt nach dem Break? Nimmt Partizipation zu?</p>
  </div>
  <div class="tv-check-card">
<h4>Kein Indikator-Wirrwarr</h4>
<p>Saubere Beobachtung der Folge-Reaktion — keine zehn Tools nötig.</p>
  </div>
</div>

<blockquote class="tv-quote" style="margin-top:0.8rem">
  Der Chart muss dir hinterher erklären können, warum du draussen geblieben bist — oder drin.
</blockquote>
</div>
</div>


---
layout: default
class: tv-zone-character
---

<div style="display:flex;flex-direction:column;align-items:center;justify-content:center;height:100%;padding:2rem 3rem;text-align:center">
  <div class="tv-kicker"><DeckIcon name="market" :size="14" tone="soft" />Kombination</div>
  <h2 class="tv-title" style="font-size:1.8rem;margin-top:0.5rem">So liest du Marktcharakteristik im Verbund</h2>
  <div style="display:grid;grid-template-columns:repeat(4,1fr);gap:1rem;margin-top:1.5rem;width:100%;text-align:left">
<div class="tv-check-card" style="padding:1.2rem"><h4 style="font-size:1.1rem"><strong>Bias</strong></h4><p>sagt, auf welcher Seite du arbeiten willst.</p></div>
<div class="tv-check-card" style="padding:1.2rem"><h4 style="font-size:1.1rem"><strong>Location</strong></h4><p>sagt, ob der Ort Informationswert hat.</p></div>
<div class="tv-check-card" style="padding:1.2rem"><h4 style="font-size:1.1rem"><strong>Charakteristik</strong></h4><p>sagt, welche Geschichte dort läuft.</p></div>
<div class="tv-check-card" style="padding:1.2rem;background:var(--tv-dark-band,rgba(255,255,255,0.04))"><h4 style="font-size:1.1rem">Alle drei zusammen</h4><p>ergeben eine Entscheidung.</p></div>
  </div>
  <div class="tv-note-line" style="margin-top:1.4rem">Fehlt ein Layer, handelst du mit Lücke.</div>
  <div class="tv-dark-band" style="margin-top:1.4rem;padding:1.3rem 2rem;border-radius:0.85rem;max-width:40rem">
    <div class="tv-kicker"><DeckIcon name="market" :size="14" tone="soft" />Merksatz</div>
    <h3 style="font-size:1.55rem;line-height:1.12;margin-top:0.5rem">
      Ein guter Trader liest nicht nur Bewegung.<br />Er liest Verhalten.
    </h3>
    <div class="tv-note-line" style="margin-top:1rem;padding-top:0.9rem">
      Bias ist das Warum. Location ist das Wo. Charakteristik ist das Wie.
    </div>
  </div>
</div>


---
layout: default
class: tv-zone-character
---

<div style="display:grid;grid-template-columns:1.3fr 0.7fr;height:100%;gap:0.8rem;padding:0.8rem 1.5rem;align-items:center">
<div><CharacterDecisionBoard /></div>
<div class="tv-image-frame tv-image-frame-dark">
  <img src="/assets/selected/chart-location-sweep.png" alt="Location und Sweep" style="width:100%;object-fit:contain" />
  <div class="tv-image-caption">Sweep → Folgebewegung → Entscheidung.</div>
</div>
</div>


---
layout: practice
class: tv-zone-character
---

<div style="display:grid;grid-template-columns:1.4fr 0.6fr;height:100%;gap:0">
<div style="position:relative;overflow:hidden">
  <img src="/assets/selected/chart-continuation.png" alt="Praxis Chart Block 2" style="height:100%;width:100%;object-fit:contain" />
  <div class="tv-image-caption" style="position:absolute;bottom:0.8rem;left:0.8rem;right:0.8rem;background:rgba(0,0,0,0.75);padding:0.5rem 0.8rem;border-radius:0.5rem">Analysiere diesen Chart mit den Werkzeugen aus Block D.</div>
</div>

<div class="tv-panel tv-panel-lg" style="display:flex;flex-direction:column;justify-content:center;padding:1.5rem">
  <div class="tv-kicker"><DeckIcon name="review" :size="14" tone="soft" />Praxisblock 2</div>
  <h2 class="tv-title" style="font-size:1.3rem">Lies diesen Chart — 90 Sekunden</h2>

  <div>
<PracticePrompt
      :timer="0"
      :questions="[
        'Welche Location ist hier relevant — und warum genau diese?',
        'Siehst du einen Sweep? Wenn ja: was sagt die Folge-Reaktion?',
        'Handelt es sich eher um Exhaustion oder Fortsetzung?',
        'Welche Entscheidung würdest du daraus ableiten: antizipieren, bestätigen oder auslassen?'
      ]"
    />

<div class="tv-note-line">
      Es gibt keine Musterlösung — nur gute und schlechte Begründungen.
</div>
  </div>
</div>
</div>


---
layout: default
class: tv-zone-character
---

<div style="display:grid;grid-template-columns:1.6fr 0.4fr;height:100%;gap:0">
<div class="tv-panel tv-panel-lg" style="padding:1.5rem 2rem;display:flex;flex-direction:column;justify-content:center">
  <div class="tv-kicker"><DeckIcon name="review" :size="14" tone="soft" />Debrief</div>
  <h2 class="tv-title" style="font-size:1.6rem">Woran gute Antworten zu erkennen sind</h2>

  <div class="tv-check-grid" style="margin-top:1rem;display:grid;grid-template-columns:1fr 1fr;gap:0.75rem">
<article class="tv-check-card">
<div style="display: flex; align-items: center; gap: 0.5rem; margin-bottom: 0.4rem">
        <DeckIcon name="location" :size="16" />
        <strong>Ort benannt</strong>
</div>
<p>Nennt die Zone, nicht nur den Candle-Moment.</p>
</article>

<article class="tv-check-card">
<div style="display: flex; align-items: center; gap: 0.5rem; margin-bottom: 0.4rem">
        <DeckIcon name="market" :size="16" />
        <strong>Folge gelesen</strong>
</div>
<p>Beschreibt, was nach Sweep oder Push mit Akzeptanz passiert ist.</p>
</article>

<article class="tv-check-card">
<div style="display: flex; align-items: center; gap: 0.5rem; margin-bottom: 0.4rem">
        <DeckIcon name="execution" :size="16" />
        <strong>Entscheidung gebaut</strong>
</div>
<p>Beobachtung endet in konkreter Handlung: antizipieren, bestätigen oder auslassen.</p>
</article>

<article class="tv-check-card">
<div style="display: flex; align-items: center; gap: 0.5rem; margin-bottom: 0.4rem">
        <DeckIcon name="risk" :size="16" />
        <strong>Kein Trade okay</strong>
</div>
<p>Gute Antworten müssen keinen Zwangs-Entry produzieren.</p>
</article>
  </div>
</div>

<div class="tv-dark-band tv-panel-lg tv-loop-panel" style="display:flex;flex-direction:column;justify-content:center;padding:1.2rem;height:100%">
  <div class="tv-kicker"><DeckIcon name="roadmap" :size="14" tone="soft" />Loop 2</div>
  <h3 style="font-size:1.25rem;line-height:1.15;margin-top:0.5rem">
    Wenn du Qualität erkennst, fehlt nur noch die Bestätigungsebene.
  </h3>

  <FlowDiagram
    :cols="1"
    :steps="[
      { icon: 'market', title: 'Charakteristik lesen', detail: 'Sweep, Exhaustion und Fortsetzung unterscheiden.' },
      { icon: 'orderflow', title: 'Bestätigung filtern', detail: 'Orderflow an Schlüsselstellen ernst nehmen.' },
      { icon: 'execution', title: 'Execution verdichten', detail: 'Daraus wird Orderflow Mastery logisch.' }
    ]"
    style="margin-top: 0.9rem"
  />
</div>
</div>


---
layout: section
class: tv-zone-pa
---

<div style="display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;height:100%;padding:2rem">
<div class="tv-kicker"><DeckIcon name="market" :size="14" tone="soft" />Kapitel 3</div>
<h1 class="tv-title-xl" style="margin-top:0.5rem;font-size:3.4rem">Price Action</h1>
<p class="tv-subtitle" style="margin-top:0.72rem;font-size:1.3rem;max-width:30rem">Jetzt wird aus Beobachtung eine Erwartung.</p>
<div class="tv-tag-row" style="margin-top:1.4rem;justify-content:center">
<span class="tv-tag"><DeckIcon name="bias" :size="14" tone="soft" />Kontext</span>
<span class="tv-tag"><DeckIcon name="timing" :size="14" tone="soft" />Raum</span>
<span class="tv-tag"><DeckIcon name="market" :size="14" tone="soft" />Strukturbruch</span>
<span class="tv-tag"><DeckIcon name="execution" :size="14" tone="soft" />Mikrostruktur</span>
</div>
<div class="tv-overlay-badge" style="margin-top:1.6rem">Von Verhalten zu Struktur</div>
<div style="display:grid;grid-template-columns:repeat(3,1fr);gap:0.85rem;margin-top:1.2rem;max-width:52rem">
<div class="tv-check-card">
<h4>4er-Framework</h4>
<p>Charakteristik, Kontext, Erwartung und Dynamik in einem Blick.</p>
</div>
<div class="tv-check-card">
<h4>Stärke lesen</h4>
<p>Starke vs. schwache Struktur — und warum das CRV verändert.</p>
</div>
<div class="tv-check-card">
<h4>Execution-Kette</h4>
<p>Vom Big Picture zum Entry in einer klaren Reihenfolge.</p>
</div>
</div>
<div class="tv-note-line" style="margin-top:1.2rem">Price Action zeigt, ob der Markt seine Geschichte sauber fortsetzt oder schwach wird.</div>
</div>


---
layout: default
class: tv-zone-pa
---

<div style="display:flex;flex-direction:column;height:100%;padding:1.5rem 2rem;gap:1rem">
<div>
<div class="tv-kicker"><DeckIcon name="market" :size="14" tone="soft" />4er-Framework</div>
<h2 class="tv-title" style="font-size:1.65rem;margin-top:0.3rem">Price Action lesen wir durch vier Linsen</h2>
</div>
<div style="display:grid;grid-template-columns:repeat(4,1fr);gap:0.85rem;flex:1">
<div class="tv-stage-card" style="display:flex;flex-direction:column;justify-content:center;padding:1.3rem">
<div class="tv-overlay-badge">1</div>
<h4 style="font-size:1.1rem">Charakteristik</h4>
<p>Grundmodus: Balance, Trend, Exhaustion, Ausbruch oder Rücklauf?</p>
</div>
<div class="tv-stage-card" style="display:flex;flex-direction:column;justify-content:center;padding:1.3rem">
<div class="tv-overlay-badge">2</div>
<h4 style="font-size:1.1rem">Kontext</h4>
<p>Passt die Bewegung zum Ort und zur übergeordneten Idee?</p>
</div>
<div class="tv-stage-card" style="display:flex;flex-direction:column;justify-content:center;padding:1.3rem">
<div class="tv-overlay-badge">3</div>
<h4 style="font-size:1.1rem">Erwartung</h4>
<p>Was sollte als nächstes passieren, wenn die Idee stimmt?</p>
</div>
<div class="tv-stage-card" style="display:flex;flex-direction:column;justify-content:center;padding:1.3rem">
<div class="tv-overlay-badge">4</div>
<h4 style="font-size:1.1rem">Dynamik</h4>
<p>Wie sauber, impulsiv, konstruktiv oder müde ist die Bewegung?</p>
</div>
</div>
</div>


---
layout: default
class: tv-zone-pa
---

<div style="display:grid;grid-template-columns:0.5fr 1.5fr;height:100%;gap:0">
<div class="tv-panel tv-panel-lg" style="display:flex;flex-direction:column;justify-content:center;padding:1.5rem">
  <div class="tv-kicker"><DeckIcon name="timing" :size="14" tone="soft" />60%-Regel</div>
  <h2 class="tv-title" style="font-size:1.3rem">Wenn der Markt schon zu viel vom Weg gemacht hat, sinkt dein Vorteil</h2>
  <ul class="tv-bullet-list">
<li>Gute Ideen werden oft schlecht gehandelt, weil der Einstieg zu spät kommt.</li>
<li>Je weiter die Bewegung gelaufen, desto wichtiger der verbleibende Raum.</li>
<li>Price Action hilft, Ort und Zeitpunkt besser einzuschätzen.</li>
  </ul>
  <div class="tv-chip-card" style="margin-top:1rem">
<h4>Schlüsselfrage</h4>
<p>Bin ich noch früh genug, um einen konstruktiven Trade zu bekommen, oder jage ich nur noch hinterher?</p>
  </div>
</div>
<div style="position:relative;overflow:hidden">
  <img src="/assets/selected/chart-continuation.png" alt="60%-Regel Chart" style="height:100%;width:100%;object-fit:contain" />
  <div class="tv-image-caption" style="position:absolute;bottom:0.8rem;left:0.8rem;right:0.8rem;background:rgba(0,0,0,0.75);padding:0.5rem 0.8rem;border-radius:0.5rem">Korrekturen über 60% signalisieren Unstimmigkeit</div>
</div>
</div>


---
layout: default
class: tv-zone-pa
---

<div style="display:grid;grid-template-columns:1fr;grid-template-rows:auto 1fr;height:100%;gap:0">
<div class="tv-panel tv-panel-lg" style="padding:1.5rem 2.5rem">
  <div class="tv-kicker"><DeckIcon name="market" :size="14" tone="soft" />Strukturbruch</div>
  <h2 class="tv-title" style="font-size:1.6rem">Ein Break in der Struktur ist Information. Noch kein Trade.</h2>
  <ul class="tv-bullet-list" style="display:grid;grid-template-columns:repeat(3,1fr);gap:1rem;margin-top:0.8rem">
<li>Struktur kann brechen und trotzdem sofort wieder zurückerobert werden.</li>
<li>Wirklich wertvoll wird der Bruch erst mit Folge-Verhalten und Kontext.</li>
<li>Der Fehler ist nicht, Struktur zu beachten. Der Fehler ist, sie isoliert zu handeln.</li>
  </ul>
</div>

<div style="position:relative;overflow:hidden">
<img src="/assets/selected/chart-continuation.png" alt="Strukturbruch am Chart" style="height:100%;width:100%;object-fit:contain" />
<div style="position:absolute;bottom:1rem;right:1rem;background:rgba(0,0,0,0.82);padding:1rem 1.4rem;border-radius:0.75rem;max-width:22rem">
<div class="tv-kicker"><DeckIcon name="risk" :size="14" tone="soft" />Merksatz</div>
<h3 style="font-size:1.3rem;margin-top:0.3rem">Ein Chart schuldet dir nach einem Break noch keine Fortsetzung.</h3>
</div>
</div>
</div>


---
layout: default
class: tv-zone-pa
---

<div style="display:grid;grid-template-columns:1.4fr 0.6fr;height:100%;gap:0">
<div class="tv-panel tv-panel-lg" style="padding:1.5rem 2rem;display:flex;flex-direction:column;justify-content:center">
<div class="tv-kicker"><DeckIcon name="review" :size="14" tone="soft" />Stärke lesen</div>
<h2 class="tv-title" style="font-size:1.5rem">Starke und schwache Price Action unterscheiden</h2>
<ul class="tv-bullet-list" style="margin-top:1rem;font-size:1.05rem">
<li>Starke PA: Impulse klar, Pullbacks geordnet, Folge-Teilnahme sichtbar.</li>
<li>Schwache PA: Mühsam, tiefe Rückläufe, schlechte Anschlusskäufe.</li>
<li>Schwäche im richtigen Kontext kann Chance sein — im falschen ist sie Warnung.</li>
</ul>
<p class="tv-note-line" style="font-size:1rem">Beschreibe PA in Qualitätsworten, nicht nur Richtungsworten.</p>
</div>
<div style="display:flex;flex-direction:column;gap:0;height:100%">
<div class="tv-dark-band" style="flex:1;padding:0.8rem 1rem;display:flex;flex-direction:column;justify-content:center">
<div class="tv-kicker"><DeckIcon name="market" :size="14" tone="soft" />Qualitäts-Check</div>
</div>
<div class="tv-check-card" style="flex:1;display:flex;flex-direction:column;justify-content:center;border-radius:0">
<h4>Starkes High</h4>
<p>Klare Teilnahme, konstruktiver Pullback, Käufer kommen zurück.</p>
</div>
<div class="tv-check-card" style="flex:1;display:flex;flex-direction:column;justify-content:center;border-radius:0;border-top:1px solid rgba(255,255,255,0.06)">
<h4>Schwaches High</h4>
<p>Viele Anläufe, überproportionale Gegenreaktion, mühsame Fortsetzung.</p>
</div>
<div class="tv-check-card" style="flex:1;display:flex;flex-direction:column;justify-content:center;border-radius:0;border-top:1px solid rgba(255,255,255,0.06)">
<h4>Starkes Low</h4>
<p>Klares Ablehnen, schnelle Rückeroberung, Käufer in Kontrolle.</p>
</div>
<div class="tv-check-card" style="flex:1;display:flex;flex-direction:column;justify-content:center;border-radius:0;border-top:1px solid rgba(255,255,255,0.06)">
<h4>Schwaches Low</h4>
<p>Zaghaftes Halten, wenig Gegendruck, droht erneut getestet zu werden.</p>
</div>
</div>
</div>


---
layout: default
class: tv-zone-pa
---

<div style="display:grid;grid-template-columns:1fr;grid-template-rows:auto 1fr;height:100%;gap:0">
<div class="tv-panel tv-panel-lg" style="padding:1.3rem 2.5rem">
  <div class="tv-kicker"><DeckIcon name="market" :size="14" tone="soft" />Hochs und Tiefs</div>
  <h2 class="tv-title" style="font-size:1.55rem">Nicht jedes neue High ist wirklich stark. Nicht jedes neue Low ist wirklich schwach.</h2>
  <ul class="tv-bullet-list" style="display:flex;gap:2rem;margin-top:0.6rem">
<li>Starke Hochs entstehen mit klarer Teilnahme und respektieren Rückläufe konstruktiv.</li>
<li>Schwache Hochs "kleben" am Level und brauchen zu viele Anläufe.</li>
<li>Dasselbe gilt spiegelbildlich für Tiefs.</li>
  </ul>
  <p class="tv-note-line">Du liest nicht nur, ob ein Level angegriffen wird, sondern wie dieser Angriff gebaut ist.</p>
</div>
<div style="display:grid;grid-template-columns:1fr 1fr 1fr 1fr;gap:0;flex:1">
  <div class="tv-check-card" style="border-radius:0;display:flex;flex-direction:column;justify-content:center;padding:1.2rem">
<h4>Starkes High</h4>
<p>Klare Teilnahme, konstruktiver Pullback, erneute Kaufbereitschaft sichtbar.</p>
  </div>
  <div class="tv-check-card" style="border-radius:0;display:flex;flex-direction:column;justify-content:center;padding:1.2rem;border-left:1px solid rgba(255,255,255,0.06)">
<h4>Schwaches High</h4>
<p>Mühsame Fortsetzung, zu viele Anläufe, überproportionale Gegenreaktion.</p>
  </div>
  <div class="tv-check-card" style="border-radius:0;display:flex;flex-direction:column;justify-content:center;padding:1.2rem;border-left:1px solid rgba(255,255,255,0.06)">
<h4>Starkes Low</h4>
<p>Klares Ablehnen, schnelle Rückeroberung, Käufer nehmen Kontrolle auf.</p>
  </div>
  <div class="tv-check-card" style="border-radius:0;display:flex;flex-direction:column;justify-content:center;padding:1.2rem;border-left:1px solid rgba(255,255,255,0.06)">
<h4>Schwaches Low</h4>
<p>Zaghaftes Halten, wenig Gegendruck, droht erneut getestet zu werden.</p>
  </div>
</div>
</div>


---
layout: default
class: tv-zone-pa
---

<div style="display:grid;grid-template-columns:1.5fr 0.5fr;height:100%;gap:0">
<div style="position:relative;overflow:hidden">
  <img src="/assets/selected/chart-orderflow-bubbles.png" alt="Mikrostruktur Chart" style="height:100%;width:100%;object-fit:contain" />
  <div style="position:absolute;bottom:0;left:0;right:0;background:linear-gradient(to top,rgba(0,0,0,0.9),rgba(0,0,0,0.4) 80%,transparent);padding:0.8rem 1.5rem 0.6rem">
    <div class="tv-kicker" style="color:rgba(255,255,255,0.85)"><DeckIcon name="execution" :size="14" tone="soft" />Mikrostruktur</div>
    <h2 class="tv-title" style="color:#fff;font-size:1.15rem;margin-top:0.3rem;-webkit-text-fill-color:#fff">Die kleinen Strukturen zeigen oft früher als der große Chart, ob eine Idee trägt</h2>
  </div>
</div>
<div class="tv-dark-band" style="display:flex;flex-direction:column;height:100%;padding:1.5rem">
  <ul class="tv-bullet-list" style="flex:1;display:flex;flex-direction:column;justify-content:center;gap:0.8rem">
<li>Reclaim, Retest, Failed Push, enge Konsolidierung oder plötzlicher Kontrollverlust.</li>
<li>Mikrostruktur ist besonders wertvoll, wenn Makro- und Intraday-Bias schon sauber stehen.</li>
<li>Sie hilft dir, nicht jeden Entry über Orderflow lösen zu wollen.</li>
  </ul>
  <div style="border-top:1px solid rgba(255,255,255,0.08);padding-top:1rem;margin-top:auto">
    <div class="tv-kicker"><DeckIcon name="timing" :size="14" tone="soft" />Merksatz</div>
    <h3 style="font-size:1.2rem;margin-top:0.3rem">Mikrostruktur ist die Übersetzung von Kontext in Timing.</h3>
  </div>
</div>
</div>


---
layout: default
class: tv-zone-pa
---

<div style="display:grid;grid-template-columns:1fr;grid-template-rows:auto auto 1fr;height:100%;gap:0">
<div style="padding:1.3rem 2.5rem 0.5rem">
  <div class="tv-kicker"><DeckIcon name="review" :size="14" tone="soft" />Checkliste</div>
  <h2 class="tv-title" style="font-size:1.6rem;margin-top:0.3rem">Die Price-Action-Fragen vor jedem Entry</h2>
</div>
<div style="display:grid;grid-template-columns:1fr 1fr 1fr 1fr;gap:0.7rem;padding:0.5rem 2.5rem">
<div class="tv-check-card">
<h4>Passt die Bewegung zum Ort?</h4>
<p>Oder lese ich nur Action ohne Kontext?</p>
</div>
<div class="tv-check-card">
<h4>Ist noch Raum da?</h4>
<p>Oder laufe ich einer bereits gemachten Bewegung hinterher?</p>
</div>
<div class="tv-check-card">
<h4>Ist die Dynamik konstruktiv?</h4>
<p>Oder sehe ich mehr Müdigkeit als gesunde Fortsetzung?</p>
</div>
<div class="tv-check-card">
<h4>Was müsste jetzt passieren?</h4>
<p>Wenn ich keine klare Antwort habe, ist die Idee nicht reif genug.</p>
</div>
</div>

<div style="position:relative;overflow:hidden">
  <img src="/assets/selected/chart-continuation.png" alt="Price Action Beispiel" style="height:100%;width:100%;object-fit:contain" />
  <div class="tv-image-caption" style="position:absolute;bottom:0.8rem;left:1rem;right:1rem;background:rgba(0,0,0,0.78);padding:0.6rem 1rem;border-radius:0.5rem">Konstruktive Price Action: klare Impulse, geordnete Rückläufe, gesunde Fortsetzung.</div>
</div>
</div>



---
layout: default
class: tv-zone-pa
---

<div style="display:flex;flex-direction:column;justify-content:center;height:100%">
  <div class="tv-panel tv-panel-lg" style="padding-bottom: 0.6rem">
    <div class="tv-kicker"><DeckIcon name="orderflow" :size="14" tone="soft" />Brücke</div>
    <h2 class="tv-title" style="max-width: none">Wenn Bias, Charakteristik und Price Action stehen, dann erst kommt Orderflow.</h2>
    <p class="tv-subtitle" style="margin-top: 0.9rem">
      Orderflow soll nicht die Idee erzeugen. Er soll bestätigen, dass sie jetzt tatsächlich lebt.
    </p>
    <div class="tv-overlay-badge" style="margin-top: 1rem">Übergang</div>
    <p class="tv-subtitle" style="margin-top: 0.7rem">
      Damit wechseln wir von der Frage "Was ist wahrscheinlich?" zu "Ist das gerade wirklich aktiv?".
    </p>
  </div>
  <div class="tv-dark-band tv-panel-lg" style="padding-top: 0.8rem">
    <div class="tv-tag-row"><span class="tv-tag">Bias steht</span><span class="tv-tag">Charakteristik passt</span><span class="tv-tag">Price Action sauber</span><span class="tv-tag">→ Orderflow bestätigt</span></div>
  </div>
</div>


---
layout: section
class: tv-zone-orderflow
---

<div style="display: grid; grid-template-columns: 1fr; gap: 0">
  <div style="padding: 0 1rem">
    <div class="tv-kicker"><DeckIcon name="orderflow" :size="14" tone="soft" />Kapitel 4</div>
    <h1 class="tv-title-xl">Orderflow</h1>
    <p class="tv-subtitle">Nicht führen lassen. Bestätigen lassen.</p>
    <div class="tv-tag-row" style="margin-top:1rem">
<span class="tv-tag"><DeckIcon name="orderflow" :size="14" tone="soft" />Bestätigung</span>
<span class="tv-tag"><DeckIcon name="timing" :size="14" tone="soft" />Timing</span>
<span class="tv-tag"><DeckIcon name="market" :size="14" tone="soft" />Absorption</span>
<span class="tv-tag"><DeckIcon name="execution" :size="14" tone="soft" />Delta</span>
    </div>
    <div style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 0.8rem; margin-top: 1.2rem">
<div class="tv-check-card">
<h4>Bestätigung</h4>
<p>Orderflow zeigt, ob die vorbereitete Idee gerade lebt oder stirbt.</p>
</div>
<div class="tv-check-card">
<h4>Timing</h4>
<p>Wann Orderflow am meisten Wert hat — und wann er täuscht.</p>
</div>
<div class="tv-check-card">
<h4>Nicht-Bestätigung</h4>
<p>Kein Signal ist auch ein Signal. Geduld als Teil der Edge.</p>
</div>
    </div>
  </div>

  <div class="tv-dark-band tv-panel-lg" style="margin-top: 1rem">
    <div class="tv-overlay-badge">Execution-Layer</div>
    <p class="tv-subtitle" style="margin-top: 0.7rem">
      Jetzt geht es um Teilnahme, Absorption, Initiative und das Timing des Moments.
    </p>
    <div class="tv-tag-row">
<span class="tv-tag"><DeckIcon name="orderflow" :size="14" tone="soft" />Teilnahme</span>
<span class="tv-tag"><DeckIcon name="market" :size="14" tone="soft" />Absorption</span>
<span class="tv-tag"><DeckIcon name="execution" :size="14" tone="soft" />Retest-Qualität</span>
<span class="tv-tag"><DeckIcon name="risk" :size="14" tone="soft" />Scheitern erkennen</span>
    </div>
  </div>
</div>


---
layout: default
class: tv-zone-orderflow
---

<div style="display:flex;flex-direction:column;justify-content:center;height:100%">
  <div class="tv-panel tv-panel-lg">
    <div class="tv-kicker"><DeckIcon name="orderflow" :size="14" tone="soft" />Definition</div>
    <h2 class="tv-title" style="max-width: none">Was Orderflow ist und was er nicht ist</h2>
    <ul class="tv-bullet-list" style="font-size: 1.15rem; line-height: 2.1">
<li><strong>Ist:</strong> Echtzeit-Information über Teilnahme, Reaktion und Durchsetzungsfähigkeit.</li>
<li><strong>Ist nicht:</strong> ein magischer Trigger ohne Kontext.</li>
<li><strong>Ist:</strong> ein Filter, der gute Ideen enger und schlechte Ideen früher killt.</li>
    </ul>
  </div>
  <div class="tv-dark-band tv-panel-lg" style="margin-top: 0">
    <div class="tv-kicker"><DeckIcon name="risk" :size="14" tone="soft" />Gefahr</div>
    <h3 style="font-size: 1.45rem">Wer nur auf Bubbles und Prints schaut, tradet häufig das lauteste Geräusch.</h3>
  </div>
</div>


---
layout: default
class: tv-zone-orderflow
---

<div style="display:flex;flex-direction:column;justify-content:center;height:100%"><div class="tv-panel tv-panel-lg">
  <div class="tv-kicker"><DeckIcon name="timing" :size="14" tone="soft" />Timing</div>
  <h2 class="tv-title">Wann Orderflow am meisten Wert hat</h2>
  <div style="display: grid; grid-template-columns: repeat(4, 1fr); gap: 0.9rem; margin-top: 1rem">
<div class="tv-stage-card"><div class="tv-overlay-badge">1</div><h4>An Schlüssel-Location</h4><p>Dort, wo Location und Bias bereits Interesse erzeugen.</p></div>
<div class="tv-stage-card"><div class="tv-overlay-badge">2</div><h4>Im Retest</h4><p>Wenn du sehen willst, ob Akzeptanz oder Ablehnung wirklich lebt.</p></div>
<div class="tv-stage-card"><div class="tv-overlay-badge">3</div><h4>Nach dem Sweep</h4><p>Um Exhaustion von echter Fortsetzung zu trennen.</p></div>
<div class="tv-stage-card"><div class="tv-overlay-badge">4</div><h4>Vor der Aggression</h4><p>Damit Grösse und Timing begründbar bleiben.</p></div>
  </div>
</div></div>


---
layout: default
class: tv-zone-orderflow
---

<div style="display:flex;flex-direction:column;justify-content:center;height:100%">
  <div class="tv-panel tv-panel-lg" style="padding-bottom: 0.5rem">
    <div class="tv-kicker"><DeckIcon name="orderflow" :size="14" tone="soft" />Gesuchte Bestätigungen</div>
    <h2 class="tv-title" style="max-width: none">Woran Teilnahme für dich wirklich zählt</h2>
    <ul class="tv-bullet-list" style="margin-top: 0.2rem">
<li>Initiative in die erwartete Richtung</li>
<li>Absorption oder Scheitern auf der Gegenseite</li>
<li>konstruktiver Retest ohne sofortigen Kontrollverlust</li>
<li>erneute Teilnahme nach dem ersten Signal</li>
    </ul>
    <div class="tv-contract-rail" style="margin-top: 0.72rem">
<span>Initiative</span><span>Absorption</span><span>Retest</span><span>Wiederteilnahme</span>
    </div>
    <div class="tv-kicker" style="margin-top: 1.1rem"><DeckIcon name="execution" :size="14" tone="soft" />Was das für dich bedeutet</div>
    <h2 class="tv-title" style="max-width: none">Du brauchst Aktivierung, keine Perfektion</h2>
    <p class="tv-subtitle" style="margin-top: 0.8rem">
      Du wartest nicht auf Perfektion. Aber du wartest auf genug Beweise, dass dein Szenario gerade
      nicht nur möglich, sondern aktiv wird.
    </p>
  </div>
  <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; padding: 0 1.2rem 1.2rem; margin-top: 1.2rem">
<article class="tv-proof-support-card"><div class="tv-review-headline"><DeckIcon name="proof" :size="15" /><strong>Signal da</strong></div><p>Das vorbereitete Szenario bekommt echte Teilnahme und verdient Aufmerksamkeit.</p></article>
<article class="tv-proof-support-card"><div class="tv-review-headline"><DeckIcon name="risk" :size="15" /><strong>Signal fehlt</strong></div><p>Dann bleibt Geduld eine bessere Leistung als ein erzwungener Klick.</p></article>
  </div>
</div>


---
layout: default
class: tv-zone-orderflow
---

<div style="display: grid; grid-template-columns: 1.5fr 0.8fr; gap: 1rem; height: 100%; align-items: center">
  <div class="tv-panel tv-panel-lg" style="display:flex;flex-direction:column;justify-content:center">
    <div class="tv-kicker"><DeckIcon name="risk" :size="14" tone="soft" />Nicht-Bestätigung</div>
    <h2 class="tv-title">Wann Orderflow ein klares Nein bleibt</h2>
    <ul class="tv-bullet-list" style="margin-top: 0.2rem">
<li>starke Reaktion gegen dich direkt am Schlüsselpunkt</li>
<li>fehlende Teilnahme nach dem vermeintlichen Signal</li>
<li>sofortige Rücknahme und erneute Akzeptanz gegen deine Idee</li>
<li>unsaubere Reads, bei denen du dir die Story zusammenwünschen musst</li>
    </ul>
    <div class="tv-contract-rail" style="margin-top: 0.72rem">
<span>Rejection</span><span>keine Teilnahme</span><span>Rücknahme</span><span>Story-Friktion</span>
    </div>
    <div class="tv-proof-support-grid" style="margin-top: 0.78rem">
<article class="tv-proof-support-card"><div class="tv-review-headline"><DeckIcon name="timing" :size="15" /><strong>Wait</strong></div><p>Kein Greenlight ohne Teilnahme.</p></article>
<article class="tv-proof-support-card"><div class="tv-review-headline"><DeckIcon name="review" :size="15" /><strong>Re-check</strong></div><p>Neu lesen statt dir die Story zusammenzuwünschen.</p></article>
    </div>
  </div>
  <div class="tv-dark-band tv-panel-lg" style="display: flex; flex-direction: column; justify-content: center; text-align: center">
    <div class="tv-kicker"><DeckIcon name="risk" :size="14" tone="soft" />Merksatz</div>
    <h3 style="font-size: 1.45rem">Kein Signal ist auch ein Signal.</h3>
    <p class="tv-subtitle" style="margin-top: 0.8rem">Viele schlechte Trades wären nie entstanden, wenn Nicht-Bestätigung gleich ernst genommen worden wäre.</p>
    <div class="tv-note-line">Keine Bestätigung ist auch eine Antwort. Geduld ist Teil der Edge.</div>
  </div>
</div>


---
layout: default
class: tv-zone-orderflow
---

<div style="display: grid; grid-template-columns: 1.8fr 0.7fr; gap: 0.8rem; height: 100%">
  <div class="tv-image-frame tv-image-frame-dark" style="height: 100%; display: flex; flex-direction: column">
    <img src="/assets/selected/chart-orderflow-bubbles.png" alt="Orderflow Bubbles Beispiel" style="flex: 1; object-fit: contain; min-height: 0" />
    <div class="tv-image-caption">Bubble-/Orderflow-Beispiel aus dem Webinar-Masterdeck als bestätigender Layer.</div>
  </div>
  <div class="tv-panel tv-panel-lg" style="display: flex; flex-direction: column; justify-content: center">
    <div class="tv-kicker"><DeckIcon name="orderflow" :size="14" tone="soft" />Beispiel</div>
    <h2 class="tv-title">Orderflow lesen wir nur noch gegen die vorbereitete Idee</h2>
    <ul class="tv-bullet-list">
<li>Wo sehe ich echte Teilnahme?</li>
<li>Wo kippt die Gegenseite weg?</li>
<li>Bleibt der Retest gesund oder bricht die Idee sofort zusammen?</li>
    </ul>
    <div class="tv-contract-rail" style="margin-top: 0.72rem">
<span>Prepared idea</span><span>Participation</span><span>Retest</span><span>Failure?</span>
    </div>
  </div>
</div>


---
layout: default
class: tv-zone-orderflow
---

<div style="display:flex;flex-direction:column;justify-content:center;height:100%"><div class="tv-panel tv-panel-lg">
  <div class="tv-kicker"><DeckIcon name="execution" :size="14" tone="soft" />Execution-Kette</div>
  <h2 class="tv-title">Vom Big Picture bis zum Entry in sechs Schritten</h2>
  <div style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 0.6rem; margin-top: 0.8rem">
<div class="tv-stage-card" style="padding:0.7rem"><div class="tv-overlay-badge">1</div><h4>Makro-Bias</h4><p>Spielfeld + Seite</p></div>
<div class="tv-stage-card" style="padding:0.7rem"><div class="tv-overlay-badge">2</div><h4>Intraday</h4><p>Tagesidee + Location</p></div>
<div class="tv-stage-card" style="padding:0.7rem"><div class="tv-overlay-badge">3</div><h4>Charakteristik</h4><p>Welche Story?</p></div>
<div class="tv-stage-card" style="padding:0.7rem"><div class="tv-overlay-badge">4</div><h4>Price Action</h4><p>Erwartung gesund?</p></div>
<div class="tv-stage-card" style="padding:0.7rem"><div class="tv-overlay-badge">5</div><h4>Orderflow</h4><p>Idee lebt?</p></div>
<div class="tv-stage-card" style="padding:0.7rem"><div class="tv-overlay-badge">6</div><h4>Entry</h4><p>Größe + Risiko</p></div>
  </div>
  <div class="tv-contract-rail" style="margin-top: 1rem">
<span>Bias</span><span>Location</span><span>Story</span><span>Qualität</span><span>Bestätigung</span><span>Disziplin</span>
  </div>
</div></div>


---
layout: default
class: tv-zone-orderflow
---

<div style="display:flex;flex-direction:column;justify-content:center;height:100%;padding:1.5rem 2rem">
  <div style="display:flex;align-items:baseline;gap:1rem;margin-bottom:0.8rem">
    <div class="tv-kicker"><DeckIcon name="risk" :size="14" tone="soft" />Risiko</div>
    <div class="tv-overlay-badge">Pre-Trade Gate</div>
  </div>
  <h2 class="tv-title" style="font-size:1.8rem">Invalidierung und Management müssen schon vor dem Klick stehen</h2>
  <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:0.8rem;margin-top:1.2rem">
    <div class="tv-stage-card" style="padding:1.2rem"><div class="tv-overlay-badge" style="margin-bottom:0.5rem">1</div><h4>Idee killen können</h4><p>Wo ist die Idee kaputt — was ist nur Rauschen?</p></div>
    <div class="tv-stage-card" style="padding:1.2rem"><div class="tv-overlay-badge" style="margin-bottom:0.5rem">2</div><h4>Größe begrenzen</h4><p>Wie groß bei solider, aber nicht perfekter Bestätigung?</p></div>
    <div class="tv-stage-card" style="padding:1.2rem"><div class="tv-overlay-badge" style="margin-bottom:0.5rem">3</div><h4>Management vordenken</h4><p>Disziplin entsteht vor dem Klick, nicht danach.</p></div>
  </div>
  <div class="tv-dark-band" style="margin-top:1rem;padding:0.8rem 1.5rem;text-align:center;border-radius:0.85rem">
    <p style="font-size:1.1rem;color:var(--tv-paper)">Management ist vorher definierte Disziplin — nicht nachträgliche Improvisation.</p>
    <div class="tv-phase-items" style="margin-top:0.6rem;justify-content:center"><span>Kill-Level</span><span>Size</span><span>Exit-Logik</span></div>
  </div>
</div>


---
layout: default
class: tv-zone-orderflow
---

<div class="tv-panel tv-panel-lg">
  <div class="tv-section-band">
<div>
<div class="tv-kicker"><DeckIcon name="bias" :size="14" tone="soft" />End-to-End-Beispiel</div>
<h2 class="tv-title">So würde ein sauberer A++ Trade gelesen werden</h2>
</div>
<div class="tv-overlay-badge">A++ Filter</div>
  </div>
  <div style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 0.8rem; margin-top: 1rem">
<div class="tv-step-tile"><div class="tv-step-count">1</div><div><strong>Makro sagt Seite</strong><p>hier liegt die dominante Wahrscheinlichkeitsrichtung</p></div></div>
<div class="tv-step-tile"><div class="tv-step-count">2</div><div><strong>Intraday bringt Location</strong><p>der Tag führt uns an eine relevante Zone</p></div></div>
<div class="tv-step-tile"><div class="tv-step-count">3</div><div><strong>Sweep zeigt Erschöpfung</strong><p>die Gegenseite verliert an Durchsetzung</p></div></div>
<div class="tv-step-tile"><div class="tv-step-count">4</div><div><strong>Price Action bleibt konstruktiv</strong><p>die Erwartung bleibt gesund und lesbar</p></div></div>
<div class="tv-step-tile"><div class="tv-step-count">5</div><div><strong>Orderflow bestätigt Teilnahme</strong><p>die vorbereitete Idee wird jetzt wirklich aktiv</p></div></div>
<div class="tv-step-tile"><div class="tv-step-count">6</div><div><strong>Entry folgt logisch</strong><p>Risiko, Grösse und Management sind bereits geklärt</p></div></div>
  </div>
  <div class="tv-filter-gate" style="margin-top: 1.2rem; padding: 1.2rem">
<h4>Die Wiederholbarkeit der Leselogik ist die Edge.</h4>
<p>Erst wenn alle Layer grün sind, verdient das Setup Aufmerksamkeit.</p>
<div class="tv-phase-items" style="margin-top: 0.9rem"><span>Bias passt</span><span>Location passt</span><span>Flow passt</span></div>
  </div>
</div>


---
layout: default
class: tv-zone-orderflow
---

<div style="display: grid; grid-template-columns: 1.4fr 0.6fr; gap: 1rem; height: 100%">
  <div class="tv-panel tv-panel-lg" style="display:flex;flex-direction:column">
    <div class="tv-section-band">
      <div>
        <div class="tv-kicker"><DeckIcon name="execution" :size="14" tone="soft" />Freigabe-Blueprint</div>
        <h2 class="tv-title" style="font-size:1.3rem">Wann ein Setup wirklich grün wird</h2>
      </div>
      <div class="tv-overlay-badge">Readiness statt Bauchgefühl</div>
    </div>
    <div class="tv-image-frame tv-image-frame-dark" style="flex:1;margin-top:0.6rem;display:flex;flex-direction:column">
      <img src="/assets/selected/hero-orderflow.png" alt="Orderflow und Entry" style="flex:1;min-height:0;object-fit:contain;width:100%" />
    </div>
    <div class="tv-contract-rail" style="margin-top: 0.6rem">
      <span>Bias</span><span>Price Action</span><span>Orderflow</span><span>Greenlight</span>
    </div>
  </div>
  <div style="display: flex; align-items: center"><SetupScoreboard /></div>
</div>


---
layout: default
class: tv-zone-orderflow
---

<div style="display:flex;flex-direction:column;justify-content:center;height:100%">
  <div class="tv-panel tv-panel-lg" style="padding-bottom: 0.5rem">
    <div class="tv-kicker"><DeckIcon name="review" :size="14" tone="soft" />Debrief</div>
    <h2 class="tv-title" style="max-width: none">Woran du merkst, dass das System sitzt</h2>
    <div style="display: grid; grid-template-columns: repeat(4, 1fr); gap: 0.6rem; margin-top: 0.8rem">
<article class="tv-review-card" style="padding:0.7rem"><div class="tv-review-headline"><strong>Erklärbar</strong></div><p style="font-size:0.72rem">Idee in klaren Sätzen erklären können.</p></article>
<article class="tv-review-card" style="padding:0.7rem"><div class="tv-review-headline"><strong>Nicht erzwungen</strong></div><p style="font-size:0.72rem">Entry fühlt sich freigegeben an.</p></article>
<article class="tv-review-card" style="padding:0.7rem"><div class="tv-review-headline"><strong>Saubere Grenze</strong></div><p style="font-size:0.72rem">Stop und Größe vorher klar.</p></article>
<article class="tv-review-card" style="padding:0.7rem"><div class="tv-review-headline"><strong>Review-fähig</strong></div><p style="font-size:0.72rem">Prozess- von Marktfehlern trennen.</p></article>
    </div>
  </div>
  <div class="tv-dark-band tv-panel-lg tv-loop-panel" style="padding:0.8rem 1rem">
    <div class="tv-kicker"><DeckIcon name="roadmap" :size="14" tone="soft" />Loop 3</div>
    <h3 style="font-size: 1.2rem">Die eigentliche Entwicklung passiert in Wiederholung und Begleitung.</h3>
    <p class="tv-subtitle" style="margin-top: 0.5rem;font-size:0.82rem">Genau dort werden Mastermind, Excellence oder Bootcamp relevant.</p>
  </div>
</div>


---
layout: center
class: tv-zone-reset
---

<div class="tv-reset" style="width: 100%">
  <div class="tv-dark-band tv-panel-lg tv-center-note" style="width: 100%">
<div class="tv-section-band">
<div>
        <div class="tv-kicker"><DeckIcon name="reset" :size="14" tone="soft" />Reset</div>
        <h1 class="tv-title" style="max-width: none">8 Minuten Kopf frei machen</h1>
</div>
<div class="tv-overlay-badge">Re-Entry danach: Transformation &rarr; Routing &rarr; CTA</div>
</div>
<p>Kurz aufstehen, Wasser holen, Schultern lockern. Danach wird aus Marktlogik wieder Produktlogik.</p>
<div style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 1rem; margin-top: 1rem; text-align: left">
<div class="tv-check-card"><div class="tv-review-headline"><strong>Bewegen</strong></div><p>Aufstehen, Blick vom Screen lösen.</p></div>
<div class="tv-check-card"><div class="tv-review-headline"><strong>Wasser holen</strong></div><p>Energie aufladen vor dem Close-Run.</p></div>
<div class="tv-check-card"><div class="tv-review-headline"><strong>Neu fokussieren</strong></div><p>Dann folgen Transformation, Routing und finaler CTA.</p></div>
</div>
  </div>
</div>


---
layout: default
class: tv-zone-close
---

<div style="display:flex;flex-direction:column;justify-content:center;height:100%">
  <div class="tv-dark-band tv-panel-lg" style="padding-bottom: 0.6rem">
    <div class="tv-kicker"><DeckIcon name="roadmap" :size="14" tone="soft" />Transformation</div>
    <h2 class="tv-title" style="max-width: none">Der eigentliche Sprung ist nicht mehr Mut. Es ist mehr Klarheit.</h2>
    <p class="tv-subtitle" style="margin-top: 0.8rem">Trader scheitern daran, dass sie kein stabiles Modell haben, auf das sie sich stützen können.</p>
    <div class="tv-note-line">Klarheit senkt Aktivität und macht aus Input ein System.</div>
  </div>
  <div style="display: grid; grid-template-columns: repeat(4, 1fr); gap: 0.8rem; padding: 1rem 1.2rem">
<article class="tv-review-card"><div class="tv-review-headline"><strong>von impulsiv zu selektiv</strong></div><p>Warten auf klare Freigaben statt jedem Setup hinterherjagen.</p></article>
<article class="tv-review-card"><div class="tv-review-headline"><strong>von Setup-Suche zu Marktlesen</strong></div><p>Erst Story lesen, dann Trigger suchen.</p></article>
<article class="tv-review-card"><div class="tv-review-headline"><strong>von Überforderung zu Priorisierung</strong></div><p>Wichtiges bleibt sichtbar, Rauschen verliert Gewicht.</p></article>
<article class="tv-review-card"><div class="tv-review-headline"><strong>von Einsamkeit zu Begleitung</strong></div><p>Wiederholung und Feedback verankern Standards.</p></article>
  </div>
</div>


---
layout: offer
class: tv-zone-close
---

<div class="tv-panel tv-panel-lg">
  <div class="tv-section-band">
<div><div class="tv-kicker"><DeckIcon name="roadmap" :size="14" tone="soft" />Produkt-Fit</div><h2 class="tv-title">Welcher nächste Schritt für wen Sinn macht</h2></div>
<div class="tv-overlay-badge">Routing statt Bauchladen</div>
  </div>
  <p class="tv-subtitle" style="margin-top: 0.8rem">Jedes Format löst eine andere Lücke. Die Frage ist, was heute dein nächster sauberer Schritt ist.</p>
  <ProductRoutingMap />
  <div class="tv-note-line">Bias schafft Orientierung. Orderflow schafft Bestätigung. Begleitung schafft Wiederholung. Bootcamp schafft Verdichtung.</div>
</div>


---
layout: offer
class: tv-zone-close
---

<BonusBundleSlide kicker="Bonuspaket 1" title="Die ersten drei Boni geben dir sofort Struktur für die tägliche Vorbereitung" intro="Diese Extras sind nicht Deko. Sie sorgen dafür, dass Analyse und Vorbereitung sofort sauberer werden." badge="Nur im Live-Launch" summary="Routine, Journal und Analyse-Templates sorgen dafür, dass nicht nur Wissen da ist, sondern ein täglicher Prozess." :items="[
    { icon: 'review', title: 'Workbook', body: 'Deine tägliche Bias-Routine Schritt für Schritt für Vorbereitung und Review.' },
    { icon: 'roadmap', title: 'Trade Tracer', body: 'Das begleitende Journal, damit aus Analyse ein sauberer Prozess wird.' },
    { icon: 'structure', title: 'Muster-Analyse-Protokolle', body: 'Beispiele und Templates, damit gute Analysen reproduzierbar werden.' }
  ]" />


---
layout: offer
class: tv-zone-close
---

<BonusBundleSlide kicker="Bonuspaket 2" title="Die zweite Bonus-Hälfte bringt Wiederholung, Nacharbeit und mehr Marktnähe" intro="Hier geht es um Verankerung: nacharbeiten, vertiefen und nicht wieder in altes Chaos zurückfallen." badge="Nur für Webinar-Teilnehmer" summary="Aufzeichnung, Intensiv-Webinar und Community-/Live-Input sorgen dafür, dass das Gelernte nicht nach dem Webinar verpufft." :items="[
    { icon: 'timing', title: 'Webinar-Aufzeichnung', body: 'Zum jederzeitigen Nacharbeiten, damit kein wichtiger Teil verloren geht.' },
    { icon: 'bias', title: '4h BIAS Workshop', body: 'Ein exklusives Vertiefungs-Webinar, das Routinen, Checklisten und Bias-Logik noch klarer macht.' },
    { icon: 'community', title: 'Community & Live-Updates', body: 'Mehr Marktnähe durch täglichen Input, Updates und Live-Beispiele.' }
  ]" />


---
layout: offer
class: tv-zone-close
---

<div class="tv-panel tv-panel-lg">
  <div class="tv-kicker"><DeckIcon name="proof" :size="14" tone="soft" />Bonuspaket komplett</div>
  <h2 class="tv-title">6 Bausteine, die aus Wissen echte Umsetzung machen</h2>
  <div class="tv-overlay-badge" style="margin-top: 0.6rem; margin-bottom: 1.1rem">Webinar-exklusiv</div>
  <div style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 0.9rem">
<div class="tv-route-card is-warm"><div class="tv-route-top"><div><h4>Workbook</h4><p>Tägliche Bias-Routine. Schritt für Schritt, jeden Morgen einsetzbar.</p></div></div></div>
<div class="tv-route-card is-signal"><div class="tv-route-top"><div><h4>Trade Tracer</h4><p>Sauberes Journal für den täglichen Prozess und Review.</p></div></div></div>
<div class="tv-route-card"><div class="tv-route-top"><div><h4>Analyse-Protokolle</h4><p>Templates und Beispiel-Reads für reproduzierbare Analysen.</p></div></div></div>
<div class="tv-route-card"><div class="tv-route-top"><div><h4>Aufzeichnung</h4><p>Jeder Teil jederzeit wiederholbar. Kein Inhaltsblock geht verloren.</p></div></div></div>
<div class="tv-route-card is-gold"><div class="tv-route-top"><div><h4>4h BIAS Workshop</h4><p>Exklusives Vertiefungswebinar direkt nach dem Launch.</p></div></div></div>
<div class="tv-route-card is-soft"><div class="tv-route-top"><div><h4>Community &amp; Live</h4><p>Täglicher Input, Updates und Live-Beispiele für mehr Marktnähe.</p></div></div></div>
  </div>
</div>


---
layout: proof
class: tv-zone-close
---

<ProofWallSlide />


---
layout: offer
class: tv-zone-close
---

<FinalCtaSlide />


---
layout: default
class: tv-zone-close
---

<div style="display:flex;flex-direction:column;justify-content:center;height:100%">
  <div class="tv-panel tv-panel-lg" style="padding-bottom: 0.5rem">
    <div class="tv-kicker"><DeckIcon name="review" :size="14" tone="soft" />Scripted FAQ</div>
    <h2 class="tv-title" style="max-width: none">Die drei häufigsten Fragen</h2>
    <div style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 1rem; margin-top: 1rem">
<div class="tv-chip-card"><h4>Ist das für Anfänger?</h4><p>Ja, wenn du bereit bist, Marktlogik sauber von Grund auf zu lernen.</p></div>
<div class="tv-chip-card"><h4>Was, wenn ich schon mehrere Programme gemacht habe?</h4><p>Dann ist saubere Ordnung zwischen Bias und Execution oft der grösste Hebel.</p></div>
<div class="tv-chip-card"><h4>Wird mir im Gespräch direkt etwas verkauft?</h4><p>Nein. Erst Klarheit über Status und sinnvollsten Weg.</p></div>
    </div>
  </div>
  <div class="tv-dark-band tv-panel-lg">
    <div class="tv-kicker"><DeckIcon name="call" :size="14" tone="soft" />Abschluss</div>
    <h3 style="font-size: 1.55rem">Wenn dir heute Struktur gefehlt hat, ist jetzt der richtige Zeitpunkt.</h3>
    <p class="tv-subtitle" style="margin-top: 0.8rem">QR scannen oder direkt auf traivend.com/kontakt gehen.</p>
    <div class="tv-cta-row"><div class="tv-button">Jetzt Gespräch sichern</div><p class="tv-slide-note" style="margin-top: 0.6rem">30 Minuten. Unverbindlich. Kein Pitch.</p></div>
  </div>
</div>


---
layout: section
class: tv-zone-close
---

<div>
  <div class="tv-kicker"><DeckIcon name="roadmap" :size="14" tone="soft" />Appendix</div>
  <h1 class="tv-title-xl">Backup-Slides</h1>
  <p class="tv-subtitle">Nur bei Bedarf. Nicht ungefragt in den Hauptfluss ziehen.</p>
  <div class="tv-tag-row" style="margin-top:1rem">
<span class="tv-tag"><DeckIcon name="proof" :size="14" tone="soft" />Proof</span>
<span class="tv-tag"><DeckIcon name="bias" :size="14" tone="soft" />Bias</span>
<span class="tv-tag"><DeckIcon name="market" :size="14" tone="soft" />Sweep</span>
<span class="tv-tag"><DeckIcon name="orderflow" :size="14" tone="soft" />Orderflow</span>
<span class="tv-tag"><DeckIcon name="roadmap" :size="14" tone="soft" />Produktvergleich</span>
<span class="tv-tag"><DeckIcon name="community" :size="14" tone="soft" />Bootcamp</span>
  </div>
</div>

<div class="tv-dark-band tv-panel-lg" style="margin-top: 1.2rem">
  <div class="tv-overlay-badge">Einwände, Proof, Zusatzcases</div>
  <p class="tv-subtitle" style="margin-top: 0.7rem">Diese Slides sind für Verlängerung, Rückfragen oder den Call-Support gedacht.</p>
  <div class="tv-tag-row">
<span class="tv-tag"><DeckIcon name="proof" :size="14" tone="soft" />Proof</span>
<span class="tv-tag"><DeckIcon name="bias" :size="14" tone="soft" />Bias Cases</span>
<span class="tv-tag"><DeckIcon name="market" :size="14" tone="soft" />Sweep Backup</span>
<span class="tv-tag"><DeckIcon name="orderflow" :size="14" tone="soft" />Orderflow Backup</span>
<span class="tv-tag"><DeckIcon name="call" :size="14" tone="soft" />CTA Support</span>
  </div>
</div>


---
layout: default
class: tv-zone-close
---

<div style="display: grid; grid-template-columns: 1fr; gap: 0">
  <div class="tv-panel tv-panel-lg" style="padding-bottom: 0.4rem">
    <div class="tv-kicker"><DeckIcon name="proof" :size="14" tone="soft" />Proof Backup</div>
    <h2 class="tv-title" style="max-width: none">Zusatzargumente für Vertrauen</h2>
    <div style="display: grid; grid-template-columns: repeat(4, 1fr); gap: 0.8rem; margin-top: 1rem">
<div class="tv-stage-card"><div class="tv-overlay-badge">Community</div><h4>1.158+ Trader</h4><p>Aktive Family mit regelmässigem Austausch und gemeinsamen Analysen.</p></div>
<div class="tv-stage-card"><div class="tv-overlay-badge">Live</div><h4>5x / Woche Live</h4><p>Livetrading und FAQ-Webinare als laufender Trading-Anker.</p></div>
<div class="tv-stage-card"><div class="tv-overlay-badge">Tiefe</div><h4>4 Coaches</h4><p>Keine anonyme Content-Plattform, sondern mehrere Ansprechpartner mit echtem Track Record.</p></div>
<div class="tv-stage-card"><div class="tv-overlay-badge">Ergebnis</div><h4>über 2,4 Mio. EUR</h4><p>Dokumentierte Auszahlungen laut Website. Nachvollziehbar und öffentlich.</p></div>
    </div>
  </div>
  <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 1.5rem; padding: 0.8rem 1.2rem 1.2rem">
    <div class="tv-image-frame" style="width: 100%"><img src="/assets/selected/proof-payout-certificate.jpg" alt="Payout-Zertifikat" style="width: 100%; object-fit: contain" /><div class="tv-image-caption">Dokumentierte Auszahlung &mdash; Beispiel aus der Community</div></div>
    <div class="tv-image-frame" style="width: 100%"><img src="/assets/selected/proof-rise-email.jpg" alt="RISE-Konfirmation" style="width: 100%; object-fit: contain" /><div class="tv-image-caption">RISE-Bestätigung &mdash; externer Nachweis</div></div>
  </div>
</div>


---
layout: default
class: tv-zone-close
---

<div style="display: grid; grid-template-columns: 1.6fr 0.7fr; gap: 0.8rem; height: 100%">
  <div class="tv-image-frame tv-image-frame-dark" style="height: 100%; display: flex; flex-direction: column">
<img src="/assets/selected/chart-bias-context.png" alt="Bias Backup Chart" style="flex: 1; object-fit: contain; min-height: 0" />
<div class="tv-image-caption">Bias-Backup für Rückfragen zur konkreten Einordnung.</div>
  </div>
  <div class="tv-panel tv-panel-lg" style="display: flex; flex-direction: column; justify-content: center">
<div class="tv-kicker"><DeckIcon name="bias" :size="14" tone="soft" />Bias Backup</div>
<h2 class="tv-title">Häufige Bias-Rückfragen</h2>
<ul class="tv-bullet-list">
<li>Welche Zeitebene trägt den Read?</li>
<li>Welche Location macht den Bias interessant?</li>
<li>Was muss live bestätigt werden?</li>
<li>Wo wäre der Bias eindeutig kaputt?</li>
</ul>
<div class="tv-note-line">Ein guter Bias-Read beantwortet alle vier Fragen, bevor der Markt öffnet.</div>
  </div>
</div>


---
layout: default
class: tv-zone-close
---

<div style="display: grid; grid-template-columns: 0.7fr 1.6fr; gap: 0.8rem; height: 100%">
  <div class="tv-panel tv-panel-lg" style="display: flex; flex-direction: column; justify-content: center">
<div class="tv-kicker"><DeckIcon name="market" :size="14" tone="soft" />Sweep Backup</div>
<h2 class="tv-title">Sweep-Fragen im Detail</h2>
<ul class="tv-bullet-list">
<li>Wo fand der Sweep statt?</li>
<li>Kam sofortige Rückeroberung oder Akzeptanz darüber / darunter?</li>
<li>Ist das eine Exhaustion-Chance oder ein Fortsetzungszeichen?</li>
</ul>
<div class="tv-note-line">Die Folge-Reaktion nach dem Sweep ist das entscheidende Signal &mdash; nicht der Sweep selbst.</div>
  </div>
  <div class="tv-image-frame tv-image-frame-dark" style="height: 100%; display: flex; flex-direction: column">
<img src="/assets/selected/chart-location-sweep.png" alt="Sweep Backup Chart" style="flex: 1; object-fit: contain; min-height: 0" />
<div class="tv-image-caption">Backup-Visual für Sweep, Location und Folge-Reaktion.</div>
  </div>
</div>


---
layout: default
class: tv-zone-close
---

<div style="display: grid; grid-template-columns: 1.7fr 0.65fr; gap: 0.8rem; height: 100%">
  <div class="tv-image-frame tv-image-frame-dark" style="height: 100%; display: flex; flex-direction: column">
<img src="/assets/selected/chart-orderflow-bubbles.png" alt="Orderflow Backup Chart" style="flex: 1; object-fit: contain; min-height: 0" />
<div class="tv-image-caption">Backup für operative Rückfragen zu Teilnahme und Nicht-Bestätigung.</div>
  </div>
  <div class="tv-panel tv-panel-lg" style="display: flex; flex-direction: column; justify-content: center">
<div class="tv-kicker"><DeckIcon name="orderflow" :size="14" tone="soft" />Orderflow Backup</div>
<h2 class="tv-title">Operative Orderflow-Fragen</h2>
<ul class="tv-bullet-list">
<li>Wer wird gerade absorbiert?</li>
<li>Wo kommt Initiative durch?</li>
<li>Wird der Retest gesund oder bricht die Idee sofort?</li>
</ul>
<div class="tv-note-line">Orderflow zeigt nicht, was kommen wird &mdash; sondern wer gerade die Kontrolle hält.</div>
  </div>
</div>


---
layout: default
class: tv-zone-close
---

<div class="tv-panel tv-panel-lg">
  <div class="tv-kicker"><DeckIcon name="roadmap" :size="14" tone="soft" />Produktvergleich</div>
  <h2 class="tv-title">Wann welches Format typischerweise passt</h2>
  <table class="tv-outline-table" style="margin-top: 1rem; width: 100%">
<thead><tr><th>Format</th><th>Passt, wenn ...</th><th>Kern-Ziel</th><th>Typischer Stand</th></tr></thead>
<tbody>
<tr><td><strong>Bias Mastery</strong></td><td>du kein klares Marktmodell hast</td><td>Orientierung und Struktur</td><td>Einsteiger bis frühes Zwischenlevel</td></tr>
<tr><td><strong>Orderflow Mastery</strong></td><td>du Kontext hast, aber Execution nicht konsistent ist</td><td>Bestätigung und operative Tiefe</td><td>Fortgeschrittene mit Lücke in der Umsetzung</td></tr>
<tr><td><strong>Mastermind / Excellence</strong></td><td>du Begleitung und Live-Korrektur brauchst</td><td>Wiederholung und Umsetzung</td><td>Fortgeschrittene mit Stabilitätsproblem</td></tr>
<tr><td><strong>Bootcamp Dubai</strong></td><td>du Intensivpraxis vor Ort suchst</td><td>Verdichtung und Fokus</td><td>Erfahrene Trader, die beschleunigen wollen</td></tr>
</tbody>
  </table>
  <div class="tv-note-line">Kein Format ersetzt das andere &mdash; jedes löst ein anderes Entwicklungsproblem.</div>
</div>


---
layout: default
class: tv-zone-close
---

<div style="display: grid; grid-template-columns: 1.6fr 0.7fr; gap: 0.8rem; height: 100%">
  <div class="tv-image-frame" style="height: 100%; display: flex; flex-direction: column">
<img src="/assets/selected/community-day.avif" alt="Bootcamp Dubai Community Day" style="flex: 1; object-fit: contain; min-height: 0; background: rgba(0,0,0,0.3)" />
<div class="tv-image-caption">Bootcamp Dubai &mdash; Community und Intensivpraxis vor Ort.</div>
  </div>
  <div class="tv-panel tv-panel-lg" style="display: flex; flex-direction: column; justify-content: center">
<div class="tv-kicker"><DeckIcon name="community" :size="14" tone="soft" />Bootcamp Backup</div>
<h2 class="tv-title">Dubai &mdash; 5 Tage maximale Verdichtung</h2>
<ul class="tv-bullet-list">
<li>Täglich strukturierter Ablauf, maximale Praxisdichte</li>
<li>Kleine Gruppe — jeder wird gesehen und korrigiert</li>
<li>Intensivierung für Fortgeschrittene, kein Ersatz für Grundlagen</li>
<li>Begrenzte Plätze — Bewerbung erforderlich</li>
</ul>
<div class="tv-note-line">Erfahrungsbeschleunigung, keine Einführung.</div>
<div class="tv-overlay-badge" style="margin-top: 0.8rem">Nächste Runde: Anfrage im Gespräch</div>
  </div>
</div>


---
layout: offer
class: tv-zone-close
---

<div style="display: grid; grid-template-columns: 1.4fr 0.6fr; gap: 1rem; align-items: start; height: 100%">
  <div class="tv-panel tv-panel-lg">
<div class="tv-kicker"><DeckIcon name="call" :size="14" tone="soft" />Call-Ablauf</div>
<h2 class="tv-title">Was im Erstgespräch passiert</h2>
<div style="display: grid; grid-template-columns: repeat(4, 1fr); gap: 0.8rem; margin-top: 1rem">
<div class="tv-stage-card"><div class="tv-overlay-badge">1</div><h4>Status</h4><p>Wo stehst du wirklich?</p></div>
<div class="tv-stage-card"><div class="tv-overlay-badge">2</div><h4>Lücke</h4><p>Orientierung, Execution oder Stabilität?</p></div>
<div class="tv-stage-card"><div class="tv-overlay-badge">3</div><h4>Routing</h4><p>Welches Format passt zu deinem Stand?</p></div>
<div class="tv-stage-card"><div class="tv-overlay-badge">4</div><h4>Nächster Schritt</h4><p>Konkreter, realistischer Weg.</p></div>
</div>
<div class="tv-note-line">Das Gespräch ist Diagnose und Routing &mdash; kein aggressiver Push.</div>
  </div>
  <div class="tv-dark-band tv-panel-lg" style="display: flex; flex-direction: column; justify-content: center; align-items: center; height: 100%">
<div class="tv-kicker"><DeckIcon name="call" :size="14" tone="soft" />Backup CTA</div>
<h2 class="tv-title" style="text-align: center">QR scannen oder URL eingeben</h2>
<p class="tv-subtitle" style="margin-top: 0.6rem; text-align: center">Fallback für alle, die den Live-Close verpasst haben oder später handeln möchten.</p>
<div class="tv-image-frame" style="max-width: 14rem; margin: 1rem 0"><img src="/assets/selected/qr-erstgespraech.png" alt="QR Code Backup CTA" /></div>
<div class="tv-cta-row"><div class="tv-button">traivend.com/kontakt</div></div>
<div class="tv-note-line">Der Kontaktweg bleibt einfach und sichtbar &mdash; auch nach dem Webinar.</div>
  </div>
</div>

