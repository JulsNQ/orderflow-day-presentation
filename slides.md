---
theme: default
title: Traivend Webinar Masterdeck
titleTemplate: '%s'
info: |
  Traivend 3h Webinar — immersives Trading-Erlebnis
class: text-left
transition: slide-left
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

<!--
Ziel: Starker visueller Einstieg statt Textblock.
Kernbotschaft: Das Webinar ist ein Erlebnis mit klarer Struktur.
Reveal: Hero + Motion.
Soll-Dauer: 2 Min.
-->

---
layout: default
transition: slide-left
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

<!--
Ziel: Framing mit visueller Metapher statt Textwand.
Kernbotschaft: Entry ist das Ende der Kette.
Soll-Dauer: 3 Min.
-->

---
layout: default
transition: slide-left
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

<!--
Ziel: Zeitplan visuell statt textlich verankern.
Kernbotschaft: Der Ablauf ist choreografiert.
Soll-Dauer: 2 Min.
-->

---
layout: default
transition: slide-left
class: tv-zone-hook
---

<div style="display:flex;flex-direction:column;width:100%;height:100%;padding:1rem 2rem 0.8rem">
  <div style="text-align:center;margin-bottom:0.5rem">
    <div class="tv-kicker tv-kicker-center"><DeckIcon name="risk" :size="14" tone="soft" />Das eigentliche Problem</div>
    <h2 class="tv-title" style="max-width:none;text-align:center;font-size:2rem">Viele Trader drehen im selben Loop</h2>
  </div>
  <div style="flex:0 0 auto;max-height:40%"><ProblemLoopBoard /></div>
  <div style="margin-top:auto">
    <div style="display:flex;align-items:baseline;gap:0.5rem;margin-bottom:0.6rem">
      <div class="tv-kicker"><DeckIcon name="roadmap" :size="14" tone="soft" />Die 3 Trading-Typen</div>
      <h2 class="tv-title" style="font-size:1.1rem;margin:0">Welcher Typ bist du gerade?</h2>
    </div>
    <div style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:0.8rem;width:100%">
      <div class="tv-check-card" style="margin:0">
        <h4>Reaktiv</h4>
        <p>Handelt ohne Kontext. Jede Bewegung wird als Signal gelesen.</p>
      </div>
      <div class="tv-check-card" style="margin:0">
        <h4>Analytisch</h4>
        <p>Hat Wissen, aber zieht keine saubere Linie zur Execution.</p>
      </div>
      <div class="tv-check-card" style="margin:0">
        <h4>Prozess-getrieben</h4>
        <p>Entscheidet nur, wenn alle Ebenen stimmen. Weniger, aber besser.</p>
      </div>
    </div>
    <div class="tv-note-line" style="margin-top:0.5rem;text-align:center">Das Ziel: vom reaktiven zum prozess-getriebenen Trader.</div>
  </div>
</div>

---
layout: default
transition: slide-left
class: tv-zone-hook
---

<div style="display:flex;flex-direction:column;align-items:center;width:100%;height:100%;padding:1.2rem 2rem 1rem">
  <div class="tv-kicker tv-kicker-center"><DeckIcon name="roadmap" :size="14" tone="soft" />Unser Gegenzug</div>
  <h2 class="tv-title" style="max-width:none;text-align:center;font-size:2rem">Aus Aktivismus wird ein klarer Prozess</h2>
  <div style="width:100%;margin-top:1rem">
    <FlowDiagram
      :steps="[
        { icon: 'bias', title: 'Kontext', detail: 'Wo lohnt Denken ueberhaupt?' },
        { icon: 'market', title: 'Verhalten', detail: 'Was nimmt der Markt wirklich an?' },
        { icon: 'orderflow', title: 'Freigabe', detail: 'Nur bestaetigte Trades bekommen Platz.' }
      ]"
      :cols="3"
    />
  </div>
  <div class="tv-note-line" style="margin-top:0.6rem">Ziel: weniger Trades, bessere Entscheidungen.</div>
  <div style="margin-top:auto;width:100%;text-align:center;padding:1.5rem 3rem;background:rgba(0,0,0,0.3);border-radius:0.75rem">
    <div class="tv-kicker tv-kicker-center"><DeckIcon name="risk" :size="14" tone="soft" />Warum Aktivismus nicht hilft</div>
    <blockquote class="tv-quote" style="margin-top:0.6rem;font-size:1.2rem;max-width:none;text-align:center">
Mehr Analyse fuehrt nicht automatisch zu besseren Trades —
es braucht die richtige Reihenfolge, nicht mehr Signale.
    </blockquote>
    <div class="tv-contract-rail" style="margin-top:0.8rem;justify-content:center">
<span>Bias</span>
<span>Verhalten</span>
<span>Freigabe</span>
    </div>
  </div>
</div>

<!--
Ziel: Schmerz maximal klar mit visualisiertem Loop.
Kernbotschaft: Es geht nicht um mehr Wissen, sondern um Ordnung.
Soll-Dauer: 3 Min.
-->

---
layout: default
transition: slide-left
class: tv-zone-hook
---

<div style="display:flex;width:100%;height:100%;gap:0;overflow:hidden">
  <div style="width:70%;height:100%;position:relative;flex-shrink:0">
    <img src="/assets/selected/kaan-team.avif" alt="Kaan von Traivend" style="width:100%;height:100%;object-fit:cover;object-position:top center;display:block" />
    <div style="position:absolute;bottom:1.2rem;left:1.2rem;display:flex;flex-direction:column;gap:0.4rem">
      <div class="tv-overlay-badge">Gruender</div>
      <p class="tv-slide-note" style="margin-top:0.55rem;color:#fff;text-shadow:0 1px 6px rgba(0,0,0,0.7)">Live-Markttraining mit Fokus auf Struktur statt Hype.</p>
    </div>
  </div>
  <div style="width:30%;display:flex;flex-direction:column;justify-content:center;padding:1.2rem 1.4rem;background:rgba(0,0,0,0.45)">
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

<!--
Ziel: Trust visuell, kompakt, ohne Textflut.
Kernbotschaft: Substanz ist real und laufend.
Soll-Dauer: 3 Min.
-->

---
layout: proof
transition: slide-left
class: tv-zone-hook
---

<div style="display:flex;width:100%;height:100%;gap:1.2rem;padding:1.2rem 2rem;align-items:stretch">
  <div style="width:50%;display:flex;flex-direction:column;justify-content:center;background:rgba(0,0,0,0.3);border-radius:0.75rem;padding:1.5rem 2rem">
    <div class="tv-kicker"><DeckIcon name="proof" :size="14" tone="soft" />Frueher Proof</div>
    <h2 class="tv-title" style="font-size:1.4rem">Traivend in Zahlen</h2>
    <div class="tv-overlay-badge" style="margin-top:0.4rem;align-self:flex-start">Stand 24.03.2026 pruefen vor Livegang</div>
    <div class="tv-kicker" style="margin-top:1.2rem"><DeckIcon name="proof" :size="14" tone="soft" />Hauptmetrik</div>
    <div class="tv-proof-number" style="font-size:2.6rem;margin-top:0.3rem">
ueber 2,4 Mio. €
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
      <p>Markterfahrung im Team als Operating-Rueckgrat</p>
    </article>
    <article class="tv-proof-support-card" style="display:flex;flex-direction:column;justify-content:center;margin:0;border-radius:0.75rem;padding:1rem">
      <div class="tv-review-headline"><DeckIcon name="review" :size="16" /><strong>4 Coaches</strong></div>
      <p>enge Begleitung statt Ein-Mann-Massenkurs</p>
    </article>
  </div>
</div>
<div class="tv-note-line" style="position:absolute;bottom:0.6rem;left:2rem;right:2rem;text-align:center">Das System lebt bereits im echten Markt und in echter Betreuung.</div>

<!--
Ziel: Proof frueh und dosiert setzen.
Kernbotschaft: Traivend ist Substanz, nicht nur Story.
Reveal: Metrics nacheinander.
Soll-Dauer: 2 Min.
CTA/Loop: Rueckfuehrung auf den Lernpfad.
-->

---
layout: default
transition: slide-left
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
<h4>Begleitung vor Ueberforderung</h4>
<p>Gestufter Lernweg, kein Overload.</p>
</div>
</div>
</div>

<!--
Ziel: Marken- und Lehrprinzip verdichten.
Kernbotschaft: Die Methodik ist der eigentliche Differenzierer.
Reveal: drei Saeulen nacheinander.
Soll-Dauer: 2 Min.
CTA/Loop: Vorbereitung auf Lernvertrag.
-->

---
layout: default
transition: slide-left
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
      <p>Groesseren Kontext auswerten, bevor Entry relevant wird.</p>
    </div>
    <div class="tv-check-card" style="margin:0">
      <h4>Marktcharakteristik</h4>
      <p>Dominante Marktdynamik bestimmen und Modell ausrichten.</p>
    </div>
    <div class="tv-check-card" style="margin:0">
      <h4>Price Action</h4>
      <p>Erwartung am Level praezisieren, bevor Orderflow kommt.</p>
    </div>
    <div class="tv-check-card" style="margin:0">
      <h4>A++ Umfeld</h4>
      <p>Reproduzierbares Modell, wann ein A++-Setup entsteht.</p>
    </div>
  </div>
  <div style="display:flex;gap:0.7rem;margin-top:0.5rem;width:100%">
    <article class="tv-proof-support-card" style="flex:1;margin:0">
      <div class="tv-review-headline"><DeckIcon name="proof" :size="15" /><strong>A++-Filter</strong></div>
      <p>Bias, Verhalten und Freigabe muessen gleichzeitig stimmen.</p>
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
Wir suchen ein klares Modell dafuer, wann ueberhaupt ein A++-Umfeld da ist.
    </p>
    <ExecutionPhases />
    <p class="tv-note-line" style="margin-top:0.4rem">
Qualitaet vor Frequenz — das ist die einzige Metrik, die im Review zaehlt.
    </p>
  </div>
</div>

<!--
Ziel: Lernziel glasklar setzen.
Kernbotschaft: Fokus auf reproduzierbares Modell, nicht auf Trade-Anzahl.
Reveal: vier Check-Cards nacheinander per v-click.
Soll-Dauer: 2 Min.
-->

---
layout: default
transition: slide-up
class: tv-zone-bias
---

<div class="tv-two-column">
<div class="tv-dark-band tv-panel-lg">
<div class="tv-kicker"><DeckIcon name="market" :size="14" tone="soft" />Marktlogik</div>
<h2 class="tv-title">Der Markt ist eine Auktion, keine Zufallsmaschine</h2>
<p style="margin-top:0.72rem;font-size:0.86rem;color:rgba(253,247,239,0.8)">
Preise bewegen sich, weil Akzeptanz, Ablehnung und Dynamik staendig neu verhandelt werden.
</p>
<AuctionModel />
</div>
<div class="tv-panel tv-panel-lg">
<div class="tv-overlay-badge">Konsequenz</div>
<blockquote class="tv-quote" style="margin-top:0.85rem">
Wenn du den Markt wie eine Auktion liest, fragst du nicht mehr: "Welches Setup ist das?" —
sondern: "Wo sind wir, was versucht der Markt und was wird gerade angenommen?"
</blockquote>
<div class="tv-contract-rail" style="margin-top: 0.8rem">
<span>Location</span>
<span>Akzeptanz</span>
<span>Ablehnung</span>
<span>Dynamik</span>
</div>
<div class="tv-proof-support-grid" style="margin-top: 0.78rem">
<article class="tv-proof-support-card">
<div class="tv-review-headline"><DeckIcon name="risk" :size="15" /><strong>Falsche Frage</strong></div>
<p>Welches Setup ist das und wo koennte ich schnell rein?</p>
</article>
<article class="tv-proof-support-card">
<div class="tv-review-headline"><DeckIcon name="market" :size="15" /><strong>Richtige Frage</strong></div>
<p>Wo sind wir und was wird an diesem Ort gerade wirklich angenommen?</p>
</article>
</div>
<p class="tv-note-line">
Erst danach kommen Bias, Price Action und Orderflow wirklich in ihre Rollen.
</p>
</div>
</div>

<!--
Ziel: Basismodell des Marktes setzen.
Kernbotschaft: Auktions-Logik ist die Klammer fuer alles Folgende.
Reveal: drei Kernpunkte per v-click.
Soll-Dauer: 4 Min.
-->

---
layout: default
transition: slide-up
class: tv-zone-bias
---

<div style="display:flex;flex-direction:column;align-items:center;justify-content:center;min-height:100%;text-align:center">
<div class="tv-kicker tv-kicker-center"><DeckIcon name="bias" :size="14" tone="soft" />Die drei Arbeitsbausteine</div>
<h2 class="tv-title" style="max-width:none;text-align:center">So denken wir uns von oben nach unten in den Trade</h2>
<div class="tv-pillars" style="margin-top:1.1rem">
<div class="tv-pillar">
<div class="tv-overlay-badge" style="margin-bottom:0.72rem">Layer 1</div>
<h4>Bias</h4>
<p>Wo liegt die wahrscheinlichere Bewegungsrichtung — und welches Umfeld haben wir ueberhaupt?</p>
</div>
<div class="tv-pillar">
<div class="tv-overlay-badge" style="margin-bottom:0.72rem">Layer 2</div>
<h4>Marktcharakteristik &amp; Price Action</h4>
<p>Wie verhaelt sich der Markt an wichtigen Punkten — und wie gesund ist die Bewegung?</p>
</div>
<div class="tv-pillar">
<div class="tv-overlay-badge" style="margin-bottom:0.72rem">Layer 3</div>
<h4>Orderflow</h4>
<p>Bekomme ich im Moment der Entscheidung echte Bestaetigung — oder bleibe ich draussen?</p>
</div>
</div>
</div>

<!--
Ziel: Reihenfolge der Methoden verankern.
Kernbotschaft: Orderflow kommt zuletzt und bestaetigt nur — er fuehrt nicht.
Reveal: drei Pillars nacheinander.
Soll-Dauer: 3 Min.
-->

---
layout: default
transition: slide-up
class: tv-zone-bias
---

<div class="tv-two-column">
<div class="tv-panel tv-panel-lg">
<div class="tv-kicker"><DeckIcon name="risk" :size="14" tone="soft" />Der haeufigste Denkfehler</div>
<h2 class="tv-title">Viele Trader starten genau an der falschen Stelle</h2>
<ul class="tv-bullet-list" style="margin-top:1rem">
<li>Wollen sofort einen Entry.</li>
<li>Interpretieren jede Reaktion als Signal.</li>
<li>Lesen Bubbles ohne uebergeordneten Kontext.</li>
<li>Nennen es "verpasst" — obwohl kein sauberer Read da war.</li>
</ul>
</div>
<div class="tv-panel tv-panel-lg">
<div class="tv-overlay-badge">Richtige Reihenfolge</div>
<div class="tv-stage-grid" style="grid-template-columns:1fr 1fr;margin-top:0.9rem">
<div class="tv-stage-card">
<div class="tv-overlay-badge" style="margin-bottom:0.55rem;font-size:0.64rem">Schritt 1</div>
<h4>Wo bin ich?</h4>
<p>Location im groesseren Bild bestimmen.</p>
</div>
<div class="tv-stage-card">
<div class="tv-overlay-badge" style="margin-bottom:0.55rem;font-size:0.64rem">Schritt 2</div>
<h4>Was ist dominant?</h4>
<p>Marktcharakter und Richtung lesen.</p>
</div>
<div class="tv-stage-card">
<div class="tv-overlay-badge" style="margin-bottom:0.55rem;font-size:0.64rem">Schritt 3</div>
<h4>Was erwarte ich?</h4>
<p>Wahrscheinlichstes naechstes Verhalten formulieren.</p>
</div>
<div class="tv-stage-card">
<div class="tv-overlay-badge" style="margin-bottom:0.55rem;font-size:0.64rem">Schritt 4</div>
<h4>Wird das bestaetigt?</h4>
<p>Erst jetzt Orderflow als Bestaetigung lesen.</p>
</div>
</div>
</div>
</div>

<!--
Ziel: Fehlstart entlarven, richtige Reihenfolge verankern.
Kernbotschaft: Ohne Kontext ist jeder Entry zu frueh.
Reveal: linke Liste per v-click, rechte Stage-Cards statisch.
Soll-Dauer: 3 Min.
-->

---
layout: default
transition: slide-up
class: tv-zone-bias
---

<div class="tv-two-column">
<div class="tv-panel tv-panel-lg">
<div class="tv-kicker"><DeckIcon name="roadmap" :size="14" tone="soft" />Entscheidungsschleife</div>
<h2 class="tv-title">Ein sauberer Trade braucht immer dieselbe Reihenfolge</h2>
<div class="tv-stage-grid" style="margin-top:1rem">
<div class="tv-stage-card">
<div class="tv-overlay-badge">1</div>
<h4>Location</h4>
<p>Wo im groesseren Bild stehen wir gerade?</p>
</div>
<div class="tv-stage-card">
<div class="tv-overlay-badge">2</div>
<h4>Erwartung</h4>
<p>Welche Reaktion ist wahrscheinlicher als die Alternativen?</p>
</div>
<div class="tv-stage-card">
<div class="tv-overlay-badge">3</div>
<h4>Bestaetigung</h4>
<p>Zeigen Price Action und Orderflow das, was du brauchst?</p>
</div>
<div class="tv-stage-card">
<div class="tv-overlay-badge">4</div>
<h4>Execution</h4>
<p>Groesse, Risiko und Management folgen dem Kontext.</p>
</div>
</div>
</div>
<div class="tv-dark-band tv-panel-lg">
<div class="tv-kicker"><DeckIcon name="bias" :size="14" tone="soft" />Merksatz</div>
<FlowDiagram
  :cols="1"
  :steps="[
    { icon: 'location', title: 'Location', detail: 'Wo im groesseren Bild stehen wir gerade?' },
    { icon: 'roadmap', title: 'Erwartung', detail: 'Welche Reaktion ist wahrscheinlicher?' },
    { icon: 'review', title: 'Bestaetigung', detail: 'Price Action und Orderflow bestaetigen.' },
    { icon: 'execution', title: 'Execution', detail: 'Groesse, Risiko und Management folgen.' }
  ]"
/>
<p class="tv-note-line" style="margin-top:auto">Dieselbe Reihenfolge — jeden Tag, jeder Trade.</p>
</div>
</div>

<!--
Ziel: Prozessmodell verankern.
Kernbotschaft: Jeder gute Trade ist dieselbe Abfolge mit anderem Inhalt.
Reveal: vier Steps nacheinander.
Soll-Dauer: 3 Min.
-->

---
layout: default
transition: slide-up
class: tv-zone-bias
---

<div class="tv-two-column">
<div class="tv-dark-band tv-panel-lg">
<div class="tv-kicker"><DeckIcon name="bias" :size="14" tone="soft" />Bias</div>
<h2 class="tv-title">Bias ist kein Gefuehl. Bias ist ein strukturiertes Marktmodell.</h2>
<p style="margin-top:0.95rem;font-size:0.96rem;color:rgba(253,247,239,0.78)">
Bias beantwortet: Welche Richtung hat in diesem Umfeld den besseren Rueckenwind?
</p>
<ul class="tv-bullet-list" style="margin-top:1rem">
<li>Bias ist ein strukturell belegtes Szenario, keine Meinung.</li>
<li>Hat immer einen Invalidierungspunkt — sonst ist es Hoffnung.</li>
<li>Reduziert Aktivitaet statt sie zu erhoehen.</li>
</ul>
</div>
<div class="tv-panel tv-panel-lg">
<div class="tv-overlay-badge">Bias in 3 Ebenen</div>
<BiasStackDiagram />
</div>
</div>

<!--
Ziel: Bias sauber definieren.
Kernbotschaft: Bias ist Wahrscheinlichkeitslogik, keine Meinung.
Reveal: drei Bullets nacheinander.
Soll-Dauer: 4 Min.
-->

---
layout: default
transition: slide-up
class: tv-zone-bias
---

<div class="tv-panel tv-panel-lg">
<div class="tv-kicker"><DeckIcon name="bias" :size="14" tone="soft" />Bias-Ebene 1</div>
<h2 class="tv-title">Makro-Bias</h2>
<div class="tv-two-column" style="margin-top:1rem;min-height:auto">
<div>
<ul class="tv-bullet-list">
<li>Hoeherer Zeitrahmen, dominante Struktur, grobe Auktion.</li>
<li>Wo liegen Akzeptanz- und Ablehnungszonen?</li>
<li>Welche Richtung hat Raum, bevor sie in Gegenwehr laeuft?</li>
<li>HTF-Range, Wochenhoch/-tief und Liquiditaetszonen einordnen.</li>
</ul>
<p class="tv-note-line">Makro-Bias definiert das Spielfeld, nicht den Entry.</p>
</div>
<div>
<div class="tv-image-frame tv-image-frame-dark" style="height:100%">
<img src="/assets/selected/chart-bias-context.png" alt="Makro-Bias HTF-Struktur" style="height:100%;object-fit:contain" />
<div class="tv-image-caption">HTF-Kontext: Wo ist Akzeptanz, wo ist Ablehnung?</div>
</div>
</div>
</div>
</div>

<!--
Ziel: Erste Bias-Ebene erklaeren.
Kernbotschaft: Makro-Bias entscheidet nicht ueber den Entry — aber ueber die Seite.
Reveal: vier Bullets nacheinander.
Soll-Dauer: 3 Min.
-->

---
layout: default
transition: slide-up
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
<p>Wochen- und Tagesziel im groesseren Bild — Raum oder Widerstand?</p>
</div>
</div>
</div>
</div>

<!--
Ziel: Zweite Bias-Ebene erklaeren.
Kernbotschaft: Intraday-Bias fokussiert den Tag auf wenige Szenarien.
Reveal: vier Bullets nacheinander.
Soll-Dauer: 3 Min.
-->

---
layout: default
transition: slide-up
class: tv-zone-bias
---

<div class="tv-two-column">
<div class="tv-panel tv-panel-lg">
<div class="tv-kicker"><DeckIcon name="execution" :size="14" tone="soft" />Bias-Ebene 3</div>
<h2 class="tv-title">Live-Bias</h2>
<ul class="tv-bullet-list" style="margin-top:1rem">
<li>Was zeigt der Markt jetzt an diesem Ort?</li>
<li>Szenario bestaetigt oder umdenken noetig?</li>
<li>Entscheidet ueber Geduld, Aggression und Nicht-Handeln.</li>
<li>Delta, Velocity und Absorption liefern die Echtzeit-Korrektur.</li>
</ul>
<p class="tv-note-line">Live-Bias korrigiert, ohne das uebergeordnete Modell zu zerstoeren.</p>
</div>
<div class="tv-dark-band tv-panel-lg">
<div class="tv-kicker"><DeckIcon name="execution" :size="14" tone="soft" />Echtzeit-Filter</div>
<div class="tv-check-grid" style="margin-top:1rem">
<div class="tv-check-card">
<h4>Delta-Shifts</h4>
<p>Kumulativer Delta zeigt, wer Druck aufbaut und wer nachlasst.</p>
</div>
<div class="tv-check-card">
<h4>Absorption</h4>
<p>Grosse Orders werden unsichtbar aufgenommen — Richtung folgt.</p>
</div>
<div class="tv-check-card">
<h4>Hidden Orders</h4>
<p>Eisberg-Verhalten und stille Accumulation an Schluesselzonen erkennen.</p>
</div>
<div class="tv-check-card">
<h4>Velocity</h4>
<p>Tempo der Bewegung signalisiert echte Initiative oder nur Noise.</p>
</div>
</div>
</div>
</div>

<!--
Ziel: Dritte Bias-Ebene erklaeren.
Kernbotschaft: Live-Bias korrigiert — er ersetzt nicht.
Reveal: vier Bullets nacheinander.
Soll-Dauer: 3 Min.
-->

---
layout: default
transition: slide-up
class: tv-zone-bias
---

<div class="tv-two-column">
<div class="tv-panel tv-panel-lg">
<div class="tv-kicker"><DeckIcon name="execution" :size="14" tone="soft" />Bias und Execution</div>
<h2 class="tv-title">Bias veraendert nicht nur die Richtung. Er veraendert dein Verhalten.</h2>
<ul class="tv-bullet-list" style="margin-top:1rem">
<li><strong>Selektivitaet:</strong> Weniger Trades, klarere Seite.</li>
<li><strong>Size:</strong> Mehr Vertrauen, wo Kontext und Reaktion stimmen.</li>
<li><strong>Management:</strong> Gute Trades aushalten, weil der Grund klar ist.</li>
<li><strong>Review:</strong> Prozessfehler von Marktfehlern trennen koennen.</li>
</ul>
<p class="tv-note-line">Guter Bias macht weniger hektisch — nicht aktiver.</p>
</div>
<div class="tv-dark-band tv-panel-lg">
<div class="tv-kicker"><DeckIcon name="bias" :size="14" tone="soft" />Merksatz</div>
<h3 style="font-size:1.6rem;margin-top:0.75rem">Bias soll dich beruhigen, nicht aufladen.</h3>
<div class="tv-check-grid" style="margin-top:1.1rem">
<div class="tv-check-card">
<h4>Bias klar</h4>
<p>Klare Seite, Execution mit Rueckenwind.</p>
</div>
<div class="tv-check-card">
<h4>Bias unklar</h4>
<p>Skalierung reduzieren, abwarten.</p>
</div>
</div>
</div>
</div>

<!--
Ziel: Bias in konkretes Verhalten uebersetzen.
Kernbotschaft: Der eigentliche Hebel ist Verhaltensaenderung, nicht nur Richtungswissen.
Reveal: linke Liste per v-click, rechte Check-Cards statisch.
Soll-Dauer: 3 Min.
-->

---
layout: default
transition: slide-up
class: tv-zone-bias
---

<div class="tv-two-column">
<div class="tv-image-frame tv-image-frame-dark">
<img src="/assets/selected/chart-bias-context.png" alt="Bias Invalidierungspunkt Chart" />
<div class="tv-image-caption">Invalidierungspunkt: Wo wird der Bias ungueltig?</div>
</div>
<div class="tv-panel tv-panel-lg">
<div class="tv-kicker"><DeckIcon name="bias" :size="14" tone="soft" />Chart-Beispiel</div>
<h2 class="tv-title">Ein Bias ist nur so gut wie seine Begruendung</h2>
<ul class="tv-bullet-list" style="margin-top:1rem">
<li>Wo ist der Markt im groesseren Bild ueberdehnt oder gut positioniert?</li>
<li>Welche Reaktion ist an dieser Stelle logisch?</li>
<li>Was muesste passieren, damit dein Bias ungueltig wird?</li>
</ul>
<p class="tv-note-line">Bias ohne Invalidierung ist Hoffnung, keine Analyse.</p>
</div>
</div>

<!--
Ziel: Bias an einem echten Chart verankern.
Kernbotschaft: Jede Bias-Idee braucht Begruendung und Invalidierung.
Reveal: drei Fragen per v-click.
Soll-Dauer: 4 Min.
-->

---
layout: practice
transition: slide-up
class: tv-zone-bias
---

<div class="tv-panel tv-panel-lg">
<div class="tv-kicker"><DeckIcon name="review" :size="14" tone="soft" />Praxisblock 1</div>
<h2 class="tv-title">Bias in 90 Sekunden</h2>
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
<p>Welche Richtung hat in diesem Umfeld den besseren Rueckenwind?</p>
</div>
<div class="tv-stage-card">
<div class="tv-overlay-badge" style="margin-bottom:0.55rem;font-size:0.64rem">Frage 4</div>
<h4>Was killt den Bias?</h4>
<p>Wo liegt der Invalidierungspunkt — konkret, nicht ungefaehr?</p>
</div>
</div>
<p class="tv-note-line">Timer: 90 Sekunden. Danach teilen wir im Raum.</p>
</div>

<!--
Ziel: Bias-Leseprozess aktiv einueben.
Kernbotschaft: Der Prozess ist immer derselbe — der Inhalt aendert sich taeglich.
Reveal: vier Stage-Cards per v-click.
Soll-Dauer: 6 Min (2 Erklaerung + 3 Praxis + 1 Ueberleitung).
-->

---
layout: default
transition: slide-up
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
<p>Bias haengt an einer relevanten Zone, nicht nur an einer Richtungsidee.</p>
</div>
<div class="tv-check-card">
<div style="display:flex;align-items:center;gap:0.5rem;margin-bottom:0.45rem">
<DeckIcon name="roadmap" :size="16" />
<strong>Erwartung</strong>
</div>
<p>Beschreibt das naechste logische Verhalten, nicht das Wunschziel.</p>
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
<strong>Aktivitaet</strong>
</div>
<p>Sauberer Bias reduziert Aktivitaet, macht Nicht-Handeln zur Option.</p>
</div>
</div>
</div>
<div class="tv-dark-band tv-panel-lg">
<div class="tv-kicker"><DeckIcon name="roadmap" :size="14" tone="soft" />Loop 1</div>
<div class="tv-overlay-badge" style="margin-top:0.85rem">Bias Mastery</div>
<h3 style="font-size:1.45rem;margin-top:0.75rem">Bias Mastery ist genau fuer diesen Schritt gebaut.</h3>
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

<!--
Ziel: Debrief-Kriterien setzen und sanften ersten Produkt-Loop einleiten.
Kernbotschaft: Gute Bias-Arbeit reduziert Aktivitaet und macht Invalidierung explizit.
Reveal: vier Check-Cards per v-click, rechte Seite statisch.
Soll-Dauer: 4 Min.
CTA/Loop: Sanfter erster Produkt-Loop ohne Hard Pitch.
-->


---
layout: section
transition: slide-left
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
<p>Wo reagiert der Markt — warum ist das wichtiger als die Groesse?</p>
</div>
<div class="tv-check-card">
<h4>Sweep &amp; Exhaustion</h4>
<p>Breakout echt oder nur ein Test mit Rueckzug?</p>
</div>
<div class="tv-check-card">
<h4>Opening Range &amp; OWA</h4>
<p>Wie die erste Tagesrange den ganzen Tag praegt.</p>
</div>
</div>
<div class="tv-note-line" style="margin-top:1.2rem">Jetzt: wie sich der Markt an wichtigen Orten tatsaechlich verhaelt.</div>
</div>

<!--
Ziel: Neuen Block oeffnen und Lernziel setzen.
Kernbotschaft: Charakteristik operationalisiert Bias.
Reveal: statisch.
Soll-Dauer: 2 Min.
CTA/Loop: Einstieg in Location.
-->

---
layout: default
transition: slide-left
class: tv-zone-character
---

<div style="display:grid;grid-template-columns:0.7fr 1.3fr;height:100%;gap:0">
<div class="tv-panel tv-panel-lg" style="display:flex;flex-direction:column;justify-content:center;padding:1.5rem">
  <div class="tv-kicker"><DeckIcon name="market" :size="14" tone="soft" />Location</div>
  <h2 class="tv-title" style="font-size:1.35rem">Wo eine Reaktion passiert, ist oft wichtiger als wie gross sie ist</h2>
  <ul class="tv-bullet-list">
<li>Reaktionen an relevanten Zonen sind echte Informationspunkte.</li>
<li>Reaktionen mitten im Nichts sind meistens nur Geraeusch.</li>
<li>Location gibt dir erst die Berechtigung, Price Action ernst zu nehmen.</li>
  </ul>
  <div class="tv-note-line">
<strong>Relevante Location-Typen:</strong> VTH / VTL, POC, VWAP, Asia High / Low, Range-Extrema
  </div>
</div>
<div style="position:relative;overflow:hidden">
  <img src="/assets/selected/chart-location-sweep.png" alt="Location und Sweep Chart" style="height:100%;width:100%;object-fit:contain" />
  <div class="tv-image-caption" style="position:absolute;bottom:0.8rem;left:0.8rem;right:0.8rem;background:rgba(0,0,0,0.75);padding:0.5rem 0.8rem;border-radius:0.5rem">Dieselbe Bewegung an zwei verschiedenen Orten ergibt zwei voellig verschiedene Bedeutungen.</div>
</div>
</div>

<!--
Ziel: Location als Primat setzen.
Kernbotschaft: Kontext ist ortsbezogen — gleiche Bewegung, andere Bedeutung.
Reveal: Bullet-Punkte und Note nacheinander.
Soll-Dauer: 4 Min.
CTA/Loop: Sweep als naechstes Muster.
-->

---
layout: default
transition: slide-left
class: tv-zone-character
---

<div style="display:flex;flex-direction:column;height:100%;padding:1.5rem 2rem;gap:1rem">
<div style="display:flex;align-items:baseline;gap:1rem">
  <div class="tv-kicker"><DeckIcon name="market" :size="14" tone="soft" />Sweep / Abgriff</div>
</div>
<h2 class="tv-title" style="font-size:1.6rem;margin:0">Liquiditaetsabgriff ist keine Richtung — sondern eine Frage der Folge-Reaktion</h2>

<div style="display:grid;grid-template-columns:0.8fr 0.8fr 1.4fr;gap:0.85rem;flex:1">
  <div class="tv-check-card" style="display:flex;flex-direction:column;justify-content:center">
<h4>Was wir sehen wollen</h4>
<p>Level sweepen, Akzeptanz ablehnen, schnelle Rueckeroberung oder klare Gegen-Reaktion innerhalb weniger Candles.</p>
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

<!--
Ziel: Sweep entmystifizieren.
Kernbotschaft: Ein Sweep ohne Folge-Reaktion ist bedeutungslos.
Reveal: zwei Karten + Quote nacheinander.
Soll-Dauer: 4 Min.
CTA/Loop: Exhaustion vs. Continuation.
-->

---
layout: default
transition: slide-left
class: tv-zone-character
---

<div style="display:grid;grid-template-columns:1.4fr 0.6fr;height:100%;gap:0">
<div style="position:relative;overflow:hidden">
  <img src="/assets/selected/chart-continuation.png" alt="Continuation Chart" style="height:100%;width:100%;object-fit:contain" />
  <div style="position:absolute;inset:0;background:linear-gradient(to right,rgba(0,0,0,0.6),rgba(0,0,0,0.15));display:flex;flex-direction:column;justify-content:center;padding:2rem 2.5rem">
    <div class="tv-kicker" style="color:rgba(255,255,255,0.85)"><DeckIcon name="market" :size="14" tone="soft" />Exhaustion vs. Fortsetzung</div>
    <h2 class="tv-title" style="color:#fff;font-size:1.7rem;margin-top:0.5rem">Die Qualitaet der Folge-Bewegung entscheidet alles</h2>
    <div class="tv-note-line" style="color:rgba(255,255,255,0.8);margin-top:1rem">
      Entscheide nicht beim Impuls. Entscheide bei der Folge.
    </div>
  </div>
  <div class="tv-image-caption" style="position:absolute;bottom:0.6rem;left:0.8rem;background:rgba(0,0,0,0.7);padding:0.4rem 0.7rem;border-radius:0.4rem">Fortsetzung erkennst du nicht am ersten Push, sondern an der Folge-Akzeptanz.</div>
</div>

<div style="display:flex;flex-direction:column;gap:0;height:100%">
<div class="tv-dark-band" style="padding:1.2rem 1.1rem;flex:1;display:flex;flex-direction:column;justify-content:center">
<h4 style="color: var(--tv-jasper); margin-bottom: 0.45rem; font-size: 0.88rem; letter-spacing: 0.06em; text-transform: uppercase">Exhaustion</h4>
<ul class="tv-bullet-list" style="margin-top: 0">
        <li>Starker Impuls ohne nachfolgende Akzeptanz</li>
        <li>Schnelle Gegenreaktion mit hohem Volumen</li>
        <li>Markt kehrt in die urspruengliche Range zurueck</li>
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

<!--
Ziel: Kerndifferenz zwischen Exhaustion und Continuation erklaeren.
Kernbotschaft: Folge-Akzeptanz entscheidet ueber Exhaustion oder Trendfortsetzung.
Reveal: beide Kaestchen + Note nacheinander.
Soll-Dauer: 4 Min.
CTA/Loop: Opening Range.
-->

---
layout: default
transition: slide-left
class: tv-zone-character
---

<div style="display:grid;grid-template-columns:1.5fr 0.5fr;height:100%;gap:0">
<div class="tv-panel tv-panel-lg" style="display:flex;flex-direction:column;justify-content:center;padding:2rem 2.5rem">
  <div class="tv-kicker"><DeckIcon name="timing" :size="14" tone="soft" />Opening Range</div>
  <h2 class="tv-title" style="font-size:1.7rem">Die erste Tagesrange ist ein Referenzrahmen, kein Entry-Signal</h2>
  <ul class="tv-bullet-list" style="font-size:1.05rem">
<li>Zeigt, wo fruehe Marktteilnehmer Akzeptanz gefunden haben.</li>
<li>Breakouts mit Positioning und Teilnahme sind wertvoll — ohne Kontext nicht.</li>
<li>Retests sind oft informativer als der erste Impuls.</li>
<li>Eng = komprimierte Energie. Weit = bereits verteilte Energie.</li>
  </ul>
</div>

<div class="tv-dark-band" style="display:flex;flex-direction:column;justify-content:center;padding:1.5rem;height:100%">
  <div class="tv-kicker"><DeckIcon name="timing" :size="14" tone="soft" />Arbeitsfrage</div>
  <h3 style="font-size:1.3rem;line-height:1.2;margin-top:0.5rem">
    Wird die fruehe Tagesrange bestaetigt, verworfen oder nur kurz liquidiert?
  </h3>
  <div class="tv-note-line" style="margin-top: 1rem; padding-top: 0.9rem">
    Die Antwort darauf formt deinen Tagesplan.
  </div>
</div>
</div>

<!--
Ziel: Opening Range einordnen — nicht als Entry, sondern als Kontext.
Kernbotschaft: Die Range ist Referenz, nicht Trigger.
Reveal: vier Punkte + Arbeitsfrage nacheinander.
Soll-Dauer: 3 Min.
CTA/Loop: Premarket-Kontext.
-->

---
layout: default
transition: slide-left
class: tv-zone-character
---

<div style="display:flex;flex-direction:column;height:100%;padding:1.5rem 2rem;gap:1.2rem">
<div>
  <div class="tv-kicker"><DeckIcon name="bias" :size="14" tone="soft" />Pre-Market</div>
  <h2 class="tv-title" style="font-size:1.65rem;margin-top:0.3rem">Ueberdehnung vor dem Open veraendert den Charakter des Tages</h2>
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
      Je spaeter du kommst,<br />desto sauberer muss<br />dein Read sein.
    </h3>
  </div>
  <div>
    <div class="tv-note-line" style="margin:0">Premarket als Kontext fuer den Open lesen, nicht als Chart.</div>
    <div class="tv-note-line" style="margin-top:0.6rem">
      Fruehe Trader arbeiten mit Unsicherheit. Spaete Trader muessen Qualitaet voraussetzen.
    </div>
  </div>
</div>
</div>

<!--
Ziel: Premarket-Effekt auf Tagescharakter einordnen.
Kernbotschaft: Vorbewegung aendert Wahrscheinlichkeiten und Tagesqualitaet.
Reveal: drei Punkte + Note + Timing-Note nacheinander.
Soll-Dauer: 3 Min.
CTA/Loop: OWA/Fakeouts.
-->

---
layout: default
transition: slide-left
class: tv-zone-character
---

<div style="display:grid;grid-template-columns:1fr 1fr;height:100%;gap:0">
<div style="position:relative;overflow:hidden">
<img src="/assets/selected/chart-continuation.png" alt="OWA und Fakeout Beispiel" style="height:100%;width:100%;object-fit:contain" />
<p class="tv-image-caption" style="position:absolute;bottom:0.6rem;left:0.5rem;right:0.5rem;background:rgba(0,0,0,0.75);padding:0.4rem 0.7rem;border-radius:0.4rem;font-size:0.75rem">Fakeout: kurzer Stich ohne Folge-Akzeptanz — Markt kehrt in die Range zurueck.</p>
</div>
<div class="tv-panel tv-panel-lg" style="padding:1.5rem 2rem;display:flex;flex-direction:column;justify-content:center">
<div class="tv-kicker"><DeckIcon name="market" :size="14" tone="soft" />OWA / Fakeouts</div>
<h2 class="tv-title" style="font-size:1.5rem">Nicht jeder Breakout ist eine Initiative. Manche sind nur ein Test mit Rueckzug.</h2>

<div class="tv-check-grid" style="margin-top:1.1rem;display:grid;grid-template-columns:1fr 1fr;gap:0.7rem">
  <div class="tv-check-card">
<h4>Echter Ausbruch</h4>
<p>Akzeptanz, konstruktiver Retest, erneute Teilnahme. Der Markt laesst dich einsteigen.</p>
  </div>
  <div class="tv-check-card">
<h4>Fakeout / OWA</h4>
<p>Kurzer Stich, keine Folge-Akzeptanz, schnelle Rueckkehr in die Range.</p>
  </div>
  <div class="tv-check-card">
<h4>Die drei Fragen</h4>
<p>Wo sind wir? Wie reagiert der Markt nach dem Break? Nimmt Partizipation zu?</p>
  </div>
  <div class="tv-check-card">
<h4>Kein Indikator-Wirrwarr</h4>
<p>Saubere Beobachtung der Folge-Reaktion — keine zehn Tools noetig.</p>
  </div>
</div>

<blockquote class="tv-quote" style="margin-top:0.8rem">
  Der Chart muss dir hinterher erklaeren koennen, warum du draussen geblieben bist — oder drin.
</blockquote>
</div>
</div>

<!--
Ziel: Fakeouts von echter Initiative trennen.
Kernbotschaft: Folge-Akzeptanz ist die einzige Trennlinie.
Reveal: Karten nacheinander + Quote.
Soll-Dauer: 4 Min.
CTA/Loop: Kombination der Merkmale.
-->

---
layout: default
transition: slide-left
class: tv-zone-character
---

<div style="display:flex;flex-direction:column;align-items:center;justify-content:center;height:100%;padding:2rem 3rem;text-align:center">
  <div class="tv-kicker"><DeckIcon name="market" :size="14" tone="soft" />Kombination</div>
  <h2 class="tv-title" style="font-size:1.8rem;margin-top:0.5rem">So liest du Marktcharakteristik im Verbund</h2>
  <div style="display:grid;grid-template-columns:repeat(4,1fr);gap:1rem;margin-top:1.5rem;width:100%;text-align:left">
<div class="tv-check-card" style="padding:1.2rem"><h4 style="font-size:1.1rem"><strong>Bias</strong></h4><p>sagt, auf welcher Seite du arbeiten willst.</p></div>
<div class="tv-check-card" style="padding:1.2rem"><h4 style="font-size:1.1rem"><strong>Location</strong></h4><p>sagt, ob der Ort Informationswert hat.</p></div>
<div class="tv-check-card" style="padding:1.2rem"><h4 style="font-size:1.1rem"><strong>Charakteristik</strong></h4><p>sagt, welche Geschichte dort laeuft.</p></div>
<div class="tv-check-card" style="padding:1.2rem;background:var(--tv-dark-band,rgba(255,255,255,0.04))"><h4 style="font-size:1.1rem">Alle drei zusammen</h4><p>ergeben eine Entscheidung.</p></div>
  </div>
  <div class="tv-note-line" style="margin-top:1.4rem">Fehlt ein Layer, handelst du mit Luecke.</div>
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

<!--
Ziel: Bisherigen Block verdichten.
Kernbotschaft: Bias + Location + Verhalten = vollstaendige Story.
Reveal: linke Liste + Note + dunkle Box nacheinander.
Soll-Dauer: 3 Min.
CTA/Loop: CharacterDecisionBoard als Operationalisierung.
-->

---
layout: default
transition: slide-left
class: tv-zone-character
---

<div style="display:grid;grid-template-columns:1fr;grid-template-rows:auto 1fr;height:100%;gap:0">
<div style="padding:1.2rem 2rem 0.8rem">
<CharacterDecisionBoard />
</div>
<div style="position:relative;overflow:hidden">
  <img src="/assets/selected/chart-location-sweep.png" alt="Location und Sweep" style="height:100%;width:100%;object-fit:contain" />
  <div class="tv-image-caption" style="position:absolute;bottom:0.8rem;left:1rem;right:1rem;background:rgba(0,0,0,0.78);padding:0.6rem 1rem;border-radius:0.5rem;font-size:0.85rem">Ein Sweep ist nur der Startpunkt. Erst die Folgebewegung entscheidet: antizipieren, bestaetigen lassen oder gar nichts tun.</div>
</div>
</div>

<!--
Ziel: Charakteristik-Matrix operationalisieren — visuell und interaktiv.
Kernbotschaft: Marktcharakteristik ist nur mit Entscheidungslogik wertvoll.
Reveal: blockhaft, ohne Einzelklicks.
Soll-Dauer: 4 Min.
CTA/Loop: Praxisblock 2 — direkt anwenden.
-->

---
layout: practice
transition: slide-left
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
      :timer="90"
      :questions="[
        'Welche Location ist hier relevant — und warum genau diese?',
        'Siehst du einen Sweep? Wenn ja: was sagt die Folge-Reaktion?',
        'Handelt es sich eher um Exhaustion oder Fortsetzung?',
        'Welche Entscheidung wuerdest du daraus ableiten: antizipieren, bestaetigen oder auslassen?'
      ]"
    />

<div class="tv-note-line">
      Es gibt keine Musterloesung — nur gute und schlechte Begruendungen.
</div>
  </div>
</div>
</div>

<!--
Ziel: Aktive Anwendung der Charakteristik-Konzepte am Chart.
Kernbotschaft: Sehen + Benennen + Entscheiden als Einheit trainieren.
Reveal: statisch, Timer laeuft.
Soll-Dauer: 3 Min. Uebung + 2 Min. Vorstellen.
CTA/Loop: Debrief direkt danach.
-->

---
layout: default
transition: slide-left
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
<p>Beobachtung endet in konkreter Handlung: antizipieren, bestaetigen oder auslassen.</p>
</article>

<article class="tv-check-card">
<div style="display: flex; align-items: center; gap: 0.5rem; margin-bottom: 0.4rem">
        <DeckIcon name="risk" :size="16" />
        <strong>Kein Trade okay</strong>
</div>
<p>Gute Antworten muessen keinen Zwangs-Entry produzieren.</p>
</article>
  </div>
</div>

<div class="tv-dark-band tv-panel-lg tv-loop-panel" style="display:flex;flex-direction:column;justify-content:center;padding:1.2rem;height:100%">
  <div class="tv-kicker"><DeckIcon name="roadmap" :size="14" tone="soft" />Loop 2</div>
  <h3 style="font-size:1.25rem;line-height:1.15;margin-top:0.5rem">
    Wenn du Qualitaet erkennst, fehlt nur noch die Bestaetigungsebene.
  </h3>

  <FlowDiagram
    :cols="1"
    :steps="[
      { icon: 'market', title: 'Charakteristik lesen', detail: 'Sweep, Exhaustion und Fortsetzung unterscheiden.' },
      { icon: 'orderflow', title: 'Bestaetigung filtern', detail: 'Orderflow an Schluesselstellen ernst nehmen.' },
      { icon: 'execution', title: 'Execution verdichten', detail: 'Daraus wird Orderflow Mastery logisch.' }
    ]"
    style="margin-top: 0.9rem"
  />
</div>
</div>

<!--
Ziel: Praxis auswerten, Qualitaetskriterien verankern und zweiten Produkt-Loop setzen.
Kernbotschaft: Gute Antworten muenden in Entscheidungen — und Charakteristik-Lesen ist der Weg dorthin.
Reveal: vier Karten nacheinander.
Soll-Dauer: 4 Min.
CTA/Loop: Sanfter Loop 2 auf Orderflow Mastery.
-->

---
layout: section
transition: slide-up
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
<h4>Staerke lesen</h4>
<p>Starke vs. schwache Struktur — und warum das CRV veraendert.</p>
</div>
<div class="tv-check-card">
<h4>Execution-Kette</h4>
<p>Vom Big Picture zum Entry in einer klaren Reihenfolge.</p>
</div>
</div>
<div class="tv-note-line" style="margin-top:1.2rem">Price Action zeigt, ob der Markt seine Geschichte sauber fortsetzt oder schwach wird.</div>
</div>

<!--
Ziel: Price-Action-Block oeffnen.
Kernbotschaft: Price Action uebersetzt Verhalten in Erwartung.
Reveal: statisch.
Soll-Dauer: 2 Min.
CTA/Loop: 4-Linsen-Framework.
-->

---
layout: default
transition: slide-left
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
<p>Grundmodus: Balance, Trend, Exhaustion, Ausbruch oder Ruecklauf?</p>
</div>
<div class="tv-stage-card" style="display:flex;flex-direction:column;justify-content:center;padding:1.3rem">
<div class="tv-overlay-badge">2</div>
<h4 style="font-size:1.1rem">Kontext</h4>
<p>Passt die Bewegung zum Ort und zur uebergeordneten Idee?</p>
</div>
<div class="tv-stage-card" style="display:flex;flex-direction:column;justify-content:center;padding:1.3rem">
<div class="tv-overlay-badge">3</div>
<h4 style="font-size:1.1rem">Erwartung</h4>
<p>Was sollte als naechstes passieren, wenn die Idee stimmt?</p>
</div>
<div class="tv-stage-card" style="display:flex;flex-direction:column;justify-content:center;padding:1.3rem">
<div class="tv-overlay-badge">4</div>
<h4 style="font-size:1.1rem">Dynamik</h4>
<p>Wie sauber, impulsiv, konstruktiv oder muede ist die Bewegung?</p>
</div>
</div>
</div>

<!--
Ziel: Price-Action-Framework etablieren.
Kernbotschaft: Price Action ist diagnostisch, nicht dekorativ.
Reveal: vier Karten nacheinander.
Soll-Dauer: 4 Min.
CTA/Loop: 60-Prozent-Regel.
-->

---
layout: default
transition: slide-left
class: tv-zone-pa
---

<div style="display:grid;grid-template-columns:0.5fr 1.5fr;height:100%;gap:0">
<div class="tv-panel tv-panel-lg" style="display:flex;flex-direction:column;justify-content:center;padding:1.5rem">
  <div class="tv-kicker"><DeckIcon name="timing" :size="14" tone="soft" />60%-Regel</div>
  <h2 class="tv-title" style="font-size:1.3rem">Wenn der Markt schon zu viel vom Weg gemacht hat, sinkt dein Vorteil</h2>
  <ul class="tv-bullet-list">
<li>Gute Ideen werden oft schlecht gehandelt, weil der Einstieg zu spaet kommt.</li>
<li>Je weiter die Bewegung gelaufen, desto wichtiger der verbleibende Raum.</li>
<li>Price Action hilft, Ort und Zeitpunkt besser einzuschaetzen.</li>
  </ul>
  <div class="tv-chip-card" style="margin-top:1rem">
<h4>Schluesselfrage</h4>
<p>Bin ich noch frueh genug, um einen konstruktiven Trade zu bekommen, oder jage ich nur noch hinterher?</p>
  </div>
</div>
<div style="position:relative;overflow:hidden">
  <img src="/assets/selected/chart-continuation.png" alt="60%-Regel Chart" style="height:100%;width:100%;object-fit:contain" />
  <div class="tv-image-caption" style="position:absolute;bottom:0.8rem;left:0.8rem;right:0.8rem;background:rgba(0,0,0,0.75);padding:0.5rem 0.8rem;border-radius:0.5rem">Korrekturen ueber 60% signalisieren Unstimmigkeit</div>
</div>
</div>

<!--
Ziel: Timing-Sensibilitaet setzen.
Kernbotschaft: Gute Idee plus spaeter Einstieg bleibt oft ein schlechter Trade.
Reveal: drei Punkte nacheinander.
Soll-Dauer: 3 Min.
CTA/Loop: Strukturbruch nuancieren.
-->

---
layout: default
transition: slide-left
class: tv-zone-pa
---

<div style="display:grid;grid-template-columns:1fr;grid-template-rows:auto 1fr;height:100%;gap:0">
<div class="tv-panel tv-panel-lg" style="padding:1.5rem 2.5rem">
  <div class="tv-kicker"><DeckIcon name="market" :size="14" tone="soft" />Strukturbruch</div>
  <h2 class="tv-title" style="font-size:1.6rem">Ein Break in der Struktur ist Information. Noch kein Trade.</h2>
  <ul class="tv-bullet-list" style="display:grid;grid-template-columns:repeat(3,1fr);gap:1rem;margin-top:0.8rem">
<li>Struktur kann brechen und trotzdem sofort wieder zurueckerobert werden.</li>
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

<!--
Ziel: naiven Structure-Break-Trigger vermeiden.
Kernbotschaft: Kontext + Folge-Verhalten bleiben Pflicht.
Reveal: linke Liste nacheinander.
Soll-Dauer: 3 Min.
CTA/Loop: starke vs schwache PA.
-->

---
layout: default
transition: slide-left
class: tv-zone-pa
---

<div style="display:grid;grid-template-columns:1.4fr 0.6fr;height:100%;gap:0">
<div class="tv-panel tv-panel-lg" style="padding:1.5rem 2rem;display:flex;flex-direction:column;justify-content:center">
<div class="tv-kicker"><DeckIcon name="review" :size="14" tone="soft" />Staerke lesen</div>
<h2 class="tv-title" style="font-size:1.5rem">Starke und schwache Price Action unterscheiden</h2>
<ul class="tv-bullet-list" style="margin-top:1rem;font-size:1.05rem">
<li>Starke PA: Impulse klar, Pullbacks geordnet, Folge-Teilnahme sichtbar.</li>
<li>Schwache PA: Muehsam, tiefe Ruecklaeufe, schlechte Anschlusskaeufe.</li>
<li>Schwaeche im richtigen Kontext kann Chance sein — im falschen ist sie Warnung.</li>
</ul>
<p class="tv-note-line" style="font-size:1rem">Beschreibe PA in Qualitaetsworten, nicht nur Richtungsworten.</p>
</div>
<div style="display:flex;flex-direction:column;gap:0;height:100%">
<div class="tv-dark-band" style="flex:1;padding:0.8rem 1rem;display:flex;flex-direction:column;justify-content:center">
<div class="tv-kicker"><DeckIcon name="market" :size="14" tone="soft" />Qualitaets-Check</div>
</div>
<div class="tv-check-card" style="flex:1;display:flex;flex-direction:column;justify-content:center;border-radius:0">
<h4>Starkes High</h4>
<p>Klare Teilnahme, konstruktiver Pullback, Kaeufer kommen zurueck.</p>
</div>
<div class="tv-check-card" style="flex:1;display:flex;flex-direction:column;justify-content:center;border-radius:0;border-top:1px solid rgba(255,255,255,0.06)">
<h4>Schwaches High</h4>
<p>Viele Anlaeufe, ueberproportionale Gegenreaktion, muehsame Fortsetzung.</p>
</div>
<div class="tv-check-card" style="flex:1;display:flex;flex-direction:column;justify-content:center;border-radius:0;border-top:1px solid rgba(255,255,255,0.06)">
<h4>Starkes Low</h4>
<p>Klares Ablehnen, schnelle Rueckeroberung, Kaeufer in Kontrolle.</p>
</div>
<div class="tv-check-card" style="flex:1;display:flex;flex-direction:column;justify-content:center;border-radius:0;border-top:1px solid rgba(255,255,255,0.06)">
<h4>Schwaches Low</h4>
<p>Zaghaftes Halten, wenig Gegendruck, droht erneut getestet zu werden.</p>
</div>
</div>
</div>

<!--
Ziel: Price-Action-Qualitaet beschreibbar machen.
Kernbotschaft: Stark und schwach sind beobachtbare Eigenschaften.
Reveal: Karten nacheinander.
Soll-Dauer: 4 Min.
CTA/Loop: Hochs und Tiefs.
-->

---
layout: default
transition: slide-left
class: tv-zone-pa
---

<div style="display:grid;grid-template-columns:1fr;grid-template-rows:auto 1fr;height:100%;gap:0">
<div class="tv-panel tv-panel-lg" style="padding:1.3rem 2.5rem">
  <div class="tv-kicker"><DeckIcon name="market" :size="14" tone="soft" />Hochs und Tiefs</div>
  <h2 class="tv-title" style="font-size:1.55rem">Nicht jedes neue High ist wirklich stark. Nicht jedes neue Low ist wirklich schwach.</h2>
  <ul class="tv-bullet-list" style="display:flex;gap:2rem;margin-top:0.6rem">
<li>Starke Hochs entstehen mit klarer Teilnahme und respektieren Ruecklaeufe konstruktiv.</li>
<li>Schwache Hochs "kleben" am Level und brauchen zu viele Anlaeufe.</li>
<li>Dasselbe gilt spiegelbildlich fuer Tiefs.</li>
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
<p>Muehsame Fortsetzung, zu viele Anlaeufe, ueberproportionale Gegenreaktion.</p>
  </div>
  <div class="tv-check-card" style="border-radius:0;display:flex;flex-direction:column;justify-content:center;padding:1.2rem;border-left:1px solid rgba(255,255,255,0.06)">
<h4>Starkes Low</h4>
<p>Klares Ablehnen, schnelle Rueckeroberung, Kaeufer nehmen Kontrolle auf.</p>
  </div>
  <div class="tv-check-card" style="border-radius:0;display:flex;flex-direction:column;justify-content:center;padding:1.2rem;border-left:1px solid rgba(255,255,255,0.06)">
<h4>Schwaches Low</h4>
<p>Zaghaftes Halten, wenig Gegendruck, droht erneut getestet zu werden.</p>
  </div>
</div>
</div>

<!--
Ziel: Hoch-/Tiefqualitaet differenzieren.
Kernbotschaft: Angriffssignatur ist wichtiger als das reine Erreichen des Levels.
Reveal: drei Punkte nacheinander.
Soll-Dauer: 3 Min.
CTA/Loop: Mikrostruktur.
-->

---
layout: default
transition: slide-left
class: tv-zone-pa
---

<div style="display:grid;grid-template-columns:1.5fr 0.5fr;height:100%;gap:0">
<div style="position:relative;overflow:hidden">
  <img src="/assets/selected/chart-orderflow-bubbles.png" alt="Mikrostruktur Chart" style="height:100%;width:100%;object-fit:contain" />
  <div style="position:absolute;inset:0;background:linear-gradient(to right,rgba(0,0,0,0.65),rgba(0,0,0,0.1));display:flex;flex-direction:column;justify-content:center;padding:2rem 2.5rem">
    <div class="tv-kicker" style="color:rgba(255,255,255,0.85)"><DeckIcon name="execution" :size="14" tone="soft" />Mikrostruktur</div>
    <h2 class="tv-title" style="color:#fff;font-size:1.7rem;margin-top:0.5rem;max-width:28rem">Die kleinen Strukturen zeigen oft frueher als der grosse Chart, ob eine Idee traegt</h2>
  </div>
</div>
<div class="tv-dark-band" style="display:flex;flex-direction:column;height:100%;padding:1.5rem">
  <ul class="tv-bullet-list" style="flex:1;display:flex;flex-direction:column;justify-content:center;gap:0.8rem">
<li>Reclaim, Retest, Failed Push, enge Konsolidierung oder ploetzlicher Kontrollverlust.</li>
<li>Mikrostruktur ist besonders wertvoll, wenn Makro- und Intraday-Bias schon sauber stehen.</li>
<li>Sie hilft dir, nicht jeden Entry ueber Orderflow loesen zu wollen.</li>
  </ul>
  <div style="border-top:1px solid rgba(255,255,255,0.08);padding-top:1rem;margin-top:auto">
    <div class="tv-kicker"><DeckIcon name="timing" :size="14" tone="soft" />Merksatz</div>
    <h3 style="font-size:1.2rem;margin-top:0.3rem">Mikrostruktur ist die Uebersetzung von Kontext in Timing.</h3>
  </div>
</div>
</div>

<!--
Ziel: Mikrostruktur richtig positionieren.
Kernbotschaft: Mikrostruktur verbindet Kontext und Timing.
Reveal: linke Liste nacheinander.
Soll-Dauer: 3 Min.
CTA/Loop: Price-Action-Checkliste.
-->

---
layout: default
transition: slide-left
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
<p>Oder sehe ich mehr Muedigkeit als gesunde Fortsetzung?</p>
</div>
<div class="tv-check-card">
<h4>Was muesste jetzt passieren?</h4>
<p>Wenn ich keine klare Antwort habe, ist die Idee nicht reif genug.</p>
</div>
</div>

<div style="position:relative;overflow:hidden">
  <img src="/assets/selected/chart-continuation.png" alt="Price Action Beispiel" style="height:100%;width:100%;object-fit:contain" />
  <div class="tv-image-caption" style="position:absolute;bottom:0.8rem;left:1rem;right:1rem;background:rgba(0,0,0,0.78);padding:0.6rem 1rem;border-radius:0.5rem">Konstruktive Price Action: klare Impulse, geordnete Ruecklaeufe, gesunde Fortsetzung.</div>
</div>
</div>

<!--
Ziel: Price Action in operative Fragen uebersetzen.
Kernbotschaft: Jede Idee braucht eine klare naechste Erwartung.
Reveal: Karten nacheinander.
Soll-Dauer: 3 Min.
CTA/Loop: Bruecke zu Orderflow.
-->


---
layout: default
transition: slide-left
class: tv-zone-pa
---

<div style="display: grid; grid-template-columns: 1fr; gap: 0;">
  <div class="tv-panel tv-panel-lg" style="padding-bottom: 0.6rem">
    <div class="tv-kicker"><DeckIcon name="orderflow" :size="14" tone="soft" />Bruecke</div>
    <h2 class="tv-title" style="max-width: none">Wenn Bias, Charakteristik und Price Action stehen, dann erst kommt Orderflow.</h2>
    <p class="tv-subtitle" style="margin-top: 0.9rem">
      Orderflow soll nicht die Idee erzeugen. Er soll bestaetigen, dass sie jetzt tatsaechlich lebt.
    </p>
    <div class="tv-overlay-badge" style="margin-top: 1rem">Uebergang</div>
    <p class="tv-subtitle" style="margin-top: 0.7rem">
      Damit wechseln wir von der Frage "Was ist wahrscheinlich?" zu "Ist das gerade wirklich aktiv?".
    </p>
  </div>
  <div class="tv-dark-band tv-panel-lg" style="padding-top: 0.8rem">
    <div class="tv-tag-row"><span class="tv-tag">Bias steht</span><span class="tv-tag">Charakteristik passt</span><span class="tv-tag">Price Action sauber</span><span class="tv-tag">→ Orderflow bestaetigt</span></div>
  </div>
</div>

<!--
Ziel: Orderflow sauber einleiten.
Kernbotschaft: Orderflow hat eine dienende Rolle.
Reveal: statisch.
Soll-Dauer: 2 Min.
CTA/Loop: Orderflow-Kapitel starten.
-->

---
layout: section
transition: slide-up
class: tv-zone-orderflow
---

<div style="display: grid; grid-template-columns: 1fr; gap: 0">
  <div style="padding: 0 1rem">
    <div class="tv-kicker"><DeckIcon name="orderflow" :size="14" tone="soft" />Kapitel 4</div>
    <h1 class="tv-title-xl">Orderflow</h1>
    <p class="tv-subtitle">Nicht fuehren lassen. Bestaetigen lassen.</p>
    <div class="tv-tag-row" style="margin-top:1rem">
<span class="tv-tag"><DeckIcon name="orderflow" :size="14" tone="soft" />Bestaetigung</span>
<span class="tv-tag"><DeckIcon name="timing" :size="14" tone="soft" />Timing</span>
<span class="tv-tag"><DeckIcon name="market" :size="14" tone="soft" />Absorption</span>
<span class="tv-tag"><DeckIcon name="execution" :size="14" tone="soft" />Delta</span>
    </div>
    <div style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 0.8rem; margin-top: 1.2rem">
<div class="tv-check-card">
<h4>Bestaetigung</h4>
<p>Orderflow zeigt, ob die vorbereitete Idee gerade lebt oder stirbt.</p>
</div>
<div class="tv-check-card">
<h4>Timing</h4>
<p>Wann Orderflow am meisten Wert hat — und wann er taeuscht.</p>
</div>
<div class="tv-check-card">
<h4>Nicht-Bestaetigung</h4>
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
<span class="tv-tag"><DeckIcon name="execution" :size="14" tone="soft" />Retest-Qualitaet</span>
<span class="tv-tag"><DeckIcon name="risk" :size="14" tone="soft" />Scheitern erkennen</span>
    </div>
  </div>
</div>

<!--
Ziel: Orderflow-Block oeffnen.
Kernbotschaft: Orderflow ist Execution-Layer.
Reveal: statisch.
Soll-Dauer: 2 Min.
CTA/Loop: Definition.
-->

---
layout: default
transition: slide-left
class: tv-zone-orderflow
---

<div style="display: grid; grid-template-columns: 1fr; gap: 0">
  <div class="tv-panel tv-panel-lg">
    <div class="tv-kicker"><DeckIcon name="orderflow" :size="14" tone="soft" />Definition</div>
    <h2 class="tv-title" style="max-width: none">Was Orderflow ist und was er nicht ist</h2>
    <ul class="tv-bullet-list" style="font-size: 1.15rem; line-height: 2.1">
<li><strong>Ist:</strong> Echtzeit-Information ueber Teilnahme, Reaktion und Durchsetzungsfaehigkeit.</li>
<li><strong>Ist nicht:</strong> ein magischer Trigger ohne Kontext.</li>
<li><strong>Ist:</strong> ein Filter, der gute Ideen enger und schlechte Ideen frueher killt.</li>
    </ul>
  </div>
  <div class="tv-dark-band tv-panel-lg" style="margin-top: 0">
    <div class="tv-kicker"><DeckIcon name="risk" :size="14" tone="soft" />Gefahr</div>
    <h3 style="font-size: 1.45rem">Wer nur auf Bubbles und Prints schaut, tradet haeufig das lauteste Geraeusch.</h3>
  </div>
</div>

<!--
Ziel: Orderflow definieren.
Kernbotschaft: Orderflow ist Echtzeitfilter, kein Ersatz fuer Kontext.
Reveal: drei Punkte nacheinander.
Soll-Dauer: 3 Min.
CTA/Loop: wann er wirklich relevant ist.
-->

---
layout: default
transition: slide-left
class: tv-zone-orderflow
---

<div class="tv-panel tv-panel-lg">
  <div class="tv-kicker"><DeckIcon name="timing" :size="14" tone="soft" />Timing</div>
  <h2 class="tv-title">Wann Orderflow am meisten Wert hat</h2>
  <div style="display: grid; grid-template-columns: repeat(4, 1fr); gap: 0.9rem; margin-top: 1rem">
<div class="tv-stage-card"><div class="tv-overlay-badge">1</div><h4>An Schluessel-Location</h4><p>Dort, wo Location und Bias bereits Interesse erzeugen.</p></div>
<div class="tv-stage-card"><div class="tv-overlay-badge">2</div><h4>Im Retest</h4><p>Wenn du sehen willst, ob Akzeptanz oder Ablehnung wirklich lebt.</p></div>
<div class="tv-stage-card"><div class="tv-overlay-badge">3</div><h4>Nach dem Sweep</h4><p>Um Exhaustion von echter Fortsetzung zu trennen.</p></div>
<div class="tv-stage-card"><div class="tv-overlay-badge">4</div><h4>Vor der Aggression</h4><p>Damit Groesse und Timing begruendbar bleiben.</p></div>
  </div>
</div>

<!--
Ziel: Einsatzbereich von Orderflow konkretisieren.
Kernbotschaft: Orderflow ist an Schluesselmomenten am wertvollsten.
Reveal: vier Karten nacheinander.
Soll-Dauer: 3 Min.
CTA/Loop: Bestaetigungsmerkmale.
-->

---
layout: default
transition: slide-left
class: tv-zone-orderflow
---

<div style="display: grid; grid-template-columns: 1fr; gap: 0">
  <div class="tv-panel tv-panel-lg" style="padding-bottom: 0.5rem">
    <div class="tv-kicker"><DeckIcon name="orderflow" :size="14" tone="soft" />Gesuchte Bestaetigungen</div>
    <h2 class="tv-title" style="max-width: none">Woran Teilnahme fuer dich wirklich zaehlt</h2>
    <ul class="tv-bullet-list" style="margin-top: 0.2rem">
<li>Initiative in die erwartete Richtung</li>
<li>Absorption oder Scheitern auf der Gegenseite</li>
<li>konstruktiver Retest ohne sofortigen Kontrollverlust</li>
<li>erneute Teilnahme nach dem ersten Signal</li>
    </ul>
    <div class="tv-contract-rail" style="margin-top: 0.72rem">
<span>Initiative</span><span>Absorption</span><span>Retest</span><span>Wiederteilnahme</span>
    </div>
    <div class="tv-kicker" style="margin-top: 1.1rem"><DeckIcon name="execution" :size="14" tone="soft" />Was das fuer dich bedeutet</div>
    <h2 class="tv-title" style="max-width: none">Du brauchst Aktivierung, keine Perfektion</h2>
    <p class="tv-subtitle" style="margin-top: 0.8rem">
      Du wartest nicht auf Perfektion. Aber du wartest auf genug Beweise, dass dein Szenario gerade
      nicht nur moeglich, sondern aktiv wird.
    </p>
  </div>
  <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; padding: 0 1.2rem 1.2rem">
<article class="tv-proof-support-card"><div class="tv-review-headline"><DeckIcon name="proof" :size="15" /><strong>Signal da</strong></div><p>Das vorbereitete Szenario bekommt echte Teilnahme und verdient Aufmerksamkeit.</p></article>
<article class="tv-proof-support-card"><div class="tv-review-headline"><DeckIcon name="risk" :size="15" /><strong>Signal fehlt</strong></div><p>Dann bleibt Geduld eine bessere Leistung als ein erzwungener Klick.</p></article>
  </div>
</div>

<!--
Ziel: Positive Orderflow-Signale sammeln.
Kernbotschaft: Orderflow muss das Szenario aktivieren.
Reveal: linke Liste nacheinander.
Soll-Dauer: 3 Min.
CTA/Loop: No-trade-Signale.
-->

---
layout: default
transition: slide-left
class: tv-zone-orderflow
---

<div style="display: grid; grid-template-columns: 1.5fr 0.8fr; gap: 1rem; height: 100%">
  <div class="tv-panel tv-panel-lg">
    <div class="tv-kicker"><DeckIcon name="risk" :size="14" tone="soft" />Nicht-Bestaetigung</div>
    <h2 class="tv-title">Wann Orderflow ein klares Nein bleibt</h2>
    <ul class="tv-bullet-list" style="margin-top: 0.2rem">
<li>starke Reaktion gegen dich direkt am Schluesselpunkt</li>
<li>fehlende Teilnahme nach dem vermeintlichen Signal</li>
<li>sofortige Ruecknahme und erneute Akzeptanz gegen deine Idee</li>
<li>unsaubere Reads, bei denen du dir die Story zusammenwuenschen musst</li>
    </ul>
    <div class="tv-contract-rail" style="margin-top: 0.72rem">
<span>Rejection</span><span>keine Teilnahme</span><span>Ruecknahme</span><span>Story-Friktion</span>
    </div>
    <div class="tv-proof-support-grid" style="margin-top: 0.78rem">
<article class="tv-proof-support-card"><div class="tv-review-headline"><DeckIcon name="timing" :size="15" /><strong>Wait</strong></div><p>Kein Greenlight ohne Teilnahme.</p></article>
<article class="tv-proof-support-card"><div class="tv-review-headline"><DeckIcon name="review" :size="15" /><strong>Re-check</strong></div><p>Neu lesen statt dir die Story zusammenzuwuenschen.</p></article>
    </div>
  </div>
  <div class="tv-dark-band tv-panel-lg" style="display: flex; flex-direction: column; justify-content: center; text-align: center">
    <div class="tv-kicker"><DeckIcon name="risk" :size="14" tone="soft" />Merksatz</div>
    <h3 style="font-size: 1.45rem">Kein Signal ist auch ein Signal.</h3>
    <p class="tv-subtitle" style="margin-top: 0.8rem">Viele schlechte Trades waeren nie entstanden, wenn Nicht-Bestaetigung gleich ernst genommen worden waere.</p>
    <div class="tv-note-line">Keine Bestaetigung ist auch eine Antwort. Geduld ist Teil der Edge.</div>
  </div>
</div>

<!--
Ziel: No-trade-Disziplin staerken.
Kernbotschaft: Nicht-Bestaetigung muss Handlungsfolge haben.
Reveal: linke Liste nacheinander.
Soll-Dauer: 3 Min.
CTA/Loop: Chart-Beispiel.
-->

---
layout: default
transition: slide-left
class: tv-zone-orderflow
---

<div style="display: grid; grid-template-columns: 1.8fr 0.7fr; gap: 0.8rem; height: 100%">
  <div class="tv-image-frame tv-image-frame-dark" style="height: 100%; display: flex; flex-direction: column">
    <img src="/assets/selected/chart-orderflow-bubbles.png" alt="Orderflow Bubbles Beispiel" style="flex: 1; object-fit: contain; min-height: 0" />
    <div class="tv-image-caption">Bubble-/Orderflow-Beispiel aus dem Webinar-Masterdeck als bestaetigender Layer.</div>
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

<!--
Ziel: Orderflow visuell verankern.
Kernbotschaft: Die Frage ist immer Teilnahme vs. Scheitern.
Reveal: Fragen nacheinander.
Soll-Dauer: 4 Min.
CTA/Loop: komplette Execution-Kette.
-->

---
layout: default
transition: slide-left
class: tv-zone-orderflow
---

<div class="tv-panel tv-panel-lg">
  <div class="tv-kicker"><DeckIcon name="execution" :size="14" tone="soft" />Execution-Kette</div>
  <h2 class="tv-title">Vom Big Picture bis zum Entry in sechs Schritten</h2>
  <div style="display: grid; grid-template-columns: repeat(6, 1fr); gap: 0.7rem; margin-top: 1rem">
<div class="tv-stage-card"><div class="tv-overlay-badge">1</div><h4>Makro-Bias</h4><p>grobes Spielfeld und dominant bessere Seite</p></div>
<div class="tv-stage-card"><div class="tv-overlay-badge">2</div><h4>Intraday-Kontext</h4><p>Tagesidee, Location und Prioritaet</p></div>
<div class="tv-stage-card"><div class="tv-overlay-badge">3</div><h4>Marktcharakteristik</h4><p>welche Story spielt sich gerade ab?</p></div>
<div class="tv-stage-card"><div class="tv-overlay-badge">4</div><h4>Price Action</h4><p>ist die Erwartung gesund und konstruktiv?</p></div>
<div class="tv-stage-card"><div class="tv-overlay-badge">5</div><h4>Orderflow</h4><p>lebt die Idee jetzt wirklich?</p></div>
<div class="tv-stage-card"><div class="tv-overlay-badge">6</div><h4>Entry &amp; Management</h4><p>saubere Groesse, Risiko und Exit-Logik</p></div>
  </div>
  <div class="tv-contract-rail" style="margin-top: 1rem">
<span>Bias</span><span>Location</span><span>Story</span><span>Qualitaet</span><span>Bestaetigung</span><span>Disziplin</span>
  </div>
</div>

<!--
Ziel: Gesamtprozess verdichten.
Kernbotschaft: Entry ist Ende einer Denkstrecke, nicht Anfang.
Reveal: sechs Steps nacheinander.
Soll-Dauer: 4 Min.
CTA/Loop: Risiko und Invalidierung.
-->

---
layout: default
transition: slide-left
class: tv-zone-orderflow
---

<div style="display: grid; grid-template-columns: 0.85fr 1.15fr; gap: 1rem; height: 100%">
  <div class="tv-panel tv-panel-lg">
    <div class="tv-section-band">
<div>
<div class="tv-kicker"><DeckIcon name="risk" :size="14" tone="soft" />Risiko</div>
<h2 class="tv-title">Invalidierung und Management muessen schon vor dem Klick stehen</h2>
</div>
<div class="tv-overlay-badge">Pre-Trade Gate</div>
    </div>
    <div class="tv-step-ladder" style="margin-top: 1rem">
<div class="tv-step-tile"><div class="tv-step-count">1</div><div><strong>Idee killen koennen</strong><p>Wo ist die Idee kaputt — was ist nur Rauschen?</p></div></div>
<div class="tv-step-tile"><div class="tv-step-count">2</div><div><strong>Groesse begrenzen</strong><p>Wie gross bei solider, aber nicht perfekter Bestaetigung?</p></div></div>
<div class="tv-step-tile"><div class="tv-step-count">3</div><div><strong>Management vordenken</strong><p>Disziplin entsteht vor dem Klick, nicht danach.</p></div></div>
    </div>
  </div>
  <div class="tv-filter-gate" style="display: flex; flex-direction: column; justify-content: center; padding: 2rem; height: 100%">
<h4>Management ist vorher definierte Disziplin.</h4>
<p>Deshalb wird Risiko als Gate behandelt, nicht als Nachtrag.</p>
<div class="tv-phase-items" style="margin-top: 0.9rem"><span>Kill-Level</span><span>Size</span><span>Exit-Logik</span></div>
  </div>
</div>

<!--
Ziel: Risikoebene sauber machen.
Kernbotschaft: Management gehoert in den Plan, nicht in die Emotion.
Reveal: drei Punkte nacheinander.
Soll-Dauer: 3 Min.
CTA/Loop: End-to-End-Beispiel.
-->

---
layout: default
transition: slide-left
class: tv-zone-orderflow
---

<div class="tv-panel tv-panel-lg">
  <div class="tv-section-band">
<div>
<div class="tv-kicker"><DeckIcon name="bias" :size="14" tone="soft" />End-to-End-Beispiel</div>
<h2 class="tv-title">So wuerde ein sauberer A++-Trade gelesen werden</h2>
</div>
<div class="tv-overlay-badge">A++ Filter</div>
  </div>
  <div style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 0.8rem; margin-top: 1rem">
<div class="tv-step-tile"><div class="tv-step-count">1</div><div><strong>Makro sagt Seite</strong><p>hier liegt die dominante Wahrscheinlichkeitsrichtung</p></div></div>
<div class="tv-step-tile"><div class="tv-step-count">2</div><div><strong>Intraday bringt Location</strong><p>der Tag fuehrt uns an eine relevante Zone</p></div></div>
<div class="tv-step-tile"><div class="tv-step-count">3</div><div><strong>Sweep zeigt Erschoepfung</strong><p>die Gegenseite verliert an Durchsetzung</p></div></div>
<div class="tv-step-tile"><div class="tv-step-count">4</div><div><strong>Price Action bleibt konstruktiv</strong><p>die Erwartung bleibt gesund und lesbar</p></div></div>
<div class="tv-step-tile"><div class="tv-step-count">5</div><div><strong>Orderflow bestaetigt Teilnahme</strong><p>die vorbereitete Idee wird jetzt wirklich aktiv</p></div></div>
<div class="tv-step-tile"><div class="tv-step-count">6</div><div><strong>Entry folgt logisch</strong><p>Risiko, Groesse und Management sind bereits geklaert</p></div></div>
  </div>
  <div class="tv-filter-gate" style="margin-top: 1.2rem; padding: 1.2rem">
<h4>Die Wiederholbarkeit der Leselogik ist die Edge.</h4>
<p>Erst wenn alle Layer gruen sind, verdient das Setup Aufmerksamkeit.</p>
<div class="tv-phase-items" style="margin-top: 0.9rem"><span>Bias passt</span><span>Location passt</span><span>Flow passt</span></div>
  </div>
</div>

<!--
Ziel: alles an einem Beispiel zusammenfuehren.
Kernbotschaft: Reproduzierbare Leselogik ist die Edge.
Reveal: Steps nacheinander.
Soll-Dauer: 4 Min.
CTA/Loop: System-Blueprint vor Abschluss verdichten.
-->

---
layout: default
transition: slide-left
class: tv-zone-orderflow
---

<div style="display: grid; grid-template-columns: 1.4fr 0.6fr; gap: 1rem; height: 100%">
  <div class="tv-panel tv-panel-lg">
    <div class="tv-section-band">
<div>
<div class="tv-kicker"><DeckIcon name="execution" :size="14" tone="soft" />Freigabe-Blueprint</div>
<h2 class="tv-title">Wann ein Setup wirklich gruen wird</h2>
</div>
<div class="tv-overlay-badge">Readiness statt Bauchgefuehl</div>
    </div>
    <div class="tv-image-frame tv-image-frame-dark" style="margin-top: 1rem">
        <img src="/assets/selected/hero-orderflow.png" alt="Orderflow und Entry" />
        <div class="tv-image-caption">Der Entry ist das letzte Glied der Kette, nicht der Anfang der Idee.</div>
    </div>
    <div class="tv-contract-rail" style="margin-top: 0.9rem">
<span>Bias</span><span>Price Action</span><span>Orderflow</span><span>Greenlight</span>
    </div>
  </div>
  <div style="display: flex; align-items: center"><SetupScoreboard /></div>
</div>

<!--
Ziel: Alle Layer vor dem Close in einen sauberen Freigabe-Blueprint uebersetzen.
Kernbotschaft: Gute Trades bekommen erst nach sauberer Pruefung ueberhaupt Aufmerksamkeit.
Reveal: blockhaft, ohne Einzelklicks.
Soll-Dauer: 4 Min.
CTA/Loop: Debrief und Verknuepfung ins Angebotssystem.
-->

---
layout: default
transition: slide-left
class: tv-zone-orderflow
---

<div style="display: grid; grid-template-columns: 1fr; gap: 0">
  <div class="tv-panel tv-panel-lg" style="padding-bottom: 0.5rem">
    <div class="tv-kicker"><DeckIcon name="review" :size="14" tone="soft" />Debrief</div>
    <h2 class="tv-title" style="max-width: none">Woran du merkst, dass das System sitzt</h2>
    <div style="display: grid; grid-template-columns: repeat(4, 1fr); gap: 0.8rem; margin-top: 1rem">
<article class="tv-review-card"><div class="tv-review-headline"><strong>Erklaerbar</strong></div><p>Du kannst eine Idee in klaren Saetzen erklaeren, ohne sie herbeizureden.</p><div class="tv-review-mini">Story sitzt</div></article>
<article class="tv-review-card"><div class="tv-review-headline"><strong>Nicht erzwungen</strong></div><p>Der Entry fuehlt sich freigegeben an und nicht wie ein spaetes Hinterherspringen.</p><div class="tv-review-mini">Kein Zwangs-Trade</div></article>
<article class="tv-review-card"><div class="tv-review-headline"><strong>Saubere Grenze</strong></div><p>Invalidierung, Stop und Groesse sind vorher klar und nicht improvisiert.</p><div class="tv-review-mini">Grenzen stehen</div></article>
<article class="tv-review-card"><div class="tv-review-headline"><strong>Review-faehig</strong></div><p>Nach dem Trade kannst du Prozessfehler von Marktfehlern sauber trennen.</p><div class="tv-review-mini">Lernen statt raten</div></article>
    </div>
  </div>
  <div class="tv-dark-band tv-panel-lg tv-loop-panel">
    <div class="tv-kicker"><DeckIcon name="roadmap" :size="14" tone="soft" />Loop 3</div>
    <h3 style="font-size: 1.5rem">Die eigentliche Entwicklung passiert dann in der Wiederholung und Begleitung.</h3>
    <p class="tv-subtitle" style="margin-top: 0.8rem">Genau dort werden Mastermind, Excellence oder Bootcamp relevant.</p>
    <FlowDiagram :cols="1" :steps="[
      { icon: 'community', title: 'Wiederholung', detail: 'Dieselben Standards taeglich einhalten.' },
      { icon: 'review', title: 'Begleitung', detail: 'Fehler sichtbar machen, solange sie klein sind.' },
      { icon: 'proof', title: 'Intensivierung', detail: 'Daraus werden Mastermind, Excellence und Bootcamp relevant.' }
    ]" />
  </div>
</div>

<!--
Ziel: Systemreife definieren und dritten Loop setzen.
Kernbotschaft: Entwicklung heisst Wiederholung unter Begleitung.
Reveal: Liste nacheinander.
Soll-Dauer: 4 Min.
CTA/Loop: Reset vorbereiten.
-->

---
layout: center
transition: fade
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
<div class="tv-check-card"><div class="tv-review-headline"><strong>Bewegen</strong></div><p>Aufstehen, Blick vom Screen loesen.</p></div>
<div class="tv-check-card"><div class="tv-review-headline"><strong>Wasser holen</strong></div><p>Energie aufladen vor dem Close-Run.</p></div>
<div class="tv-check-card"><div class="tv-review-headline"><strong>Neu fokussieren</strong></div><p>Dann folgen Transformation, Routing und finaler CTA.</p></div>
</div>
  </div>
</div>

<!--
Ziel: Reset-Slide fuer echten 3h-Flow.
Kernbotschaft: Energie bewusst steuern.
Reveal: statisch.
Soll-Dauer: 8 Min.
CTA/Loop: Wiedereinstieg in Transformation und Close.
-->

---
layout: default
transition: slide-left
class: tv-zone-close
---

<div style="display: grid; grid-template-columns: 1fr; gap: 0">
  <div class="tv-dark-band tv-panel-lg" style="padding-bottom: 0.6rem">
    <div class="tv-kicker"><DeckIcon name="roadmap" :size="14" tone="soft" />Transformation</div>
    <h2 class="tv-title" style="max-width: none">Der eigentliche Sprung ist nicht mehr Mut. Es ist mehr Klarheit.</h2>
    <p class="tv-subtitle" style="margin-top: 0.8rem">Trader scheitern daran, dass sie kein stabiles Modell haben, auf das sie sich stuetzen koennen.</p>
    <div class="tv-note-line">Klarheit senkt Aktivitaet und macht aus Input ein System.</div>
  </div>
  <div style="display: grid; grid-template-columns: repeat(4, 1fr); gap: 0.8rem; padding: 1rem 1.2rem">
<article class="tv-review-card"><div class="tv-review-headline"><strong>von impulsiv zu selektiv</strong></div><p>Warten auf klare Freigaben statt jedem Setup hinterherjagen.</p></article>
<article class="tv-review-card"><div class="tv-review-headline"><strong>von Setup-Suche zu Marktlesen</strong></div><p>Erst Story lesen, dann Trigger suchen.</p></article>
<article class="tv-review-card"><div class="tv-review-headline"><strong>von Ueberforderung zu Priorisierung</strong></div><p>Wichtiges bleibt sichtbar, Rauschen verliert Gewicht.</p></article>
<article class="tv-review-card"><div class="tv-review-headline"><strong>von Einsamkeit zu Begleitung</strong></div><p>Wiederholung und Feedback verankern Standards.</p></article>
  </div>
</div>

<!--
Ziel: nach dem Reset emotional verdichten.
Kernbotschaft: Die Kerntransformation ist Klarheit, nicht Motivation.
Reveal: vier Punkte nacheinander.
Soll-Dauer: 3 Min.
CTA/Loop: Produktlogik anschliessen.
-->

---
layout: offer
transition: slide-left
class: tv-zone-close
---

<div class="tv-panel tv-panel-lg">
  <div class="tv-section-band">
<div><div class="tv-kicker"><DeckIcon name="roadmap" :size="14" tone="soft" />Produkt-Fit</div><h2 class="tv-title">Welcher naechste Schritt fuer wen Sinn macht</h2></div>
<div class="tv-overlay-badge">Routing statt Bauchladen</div>
  </div>
  <p class="tv-subtitle" style="margin-top: 0.8rem">Jedes Format loest eine andere Luecke. Die Frage ist, was heute dein naechster sauberer Schritt ist.</p>
  <ProductRoutingMap />
  <div class="tv-note-line">Bias schafft Orientierung. Orderflow schafft Bestaetigung. Begleitung schafft Wiederholung. Bootcamp schafft Verdichtung.</div>
</div>

<!--
Ziel: konkrete Produkt-Routen zeigen.
Kernbotschaft: Jede Route loest ein anderes Entwicklungsproblem.
Reveal: Routen nacheinander.
Soll-Dauer: 4 Min.
CTA/Loop: Bonus-Strecke oeffnen.
-->

---
layout: offer
transition: slide-left
class: tv-zone-close
---

<BonusBundleSlide kicker="Bonuspaket 1" title="Die ersten drei Boni geben dir sofort Struktur fuer die taegliche Vorbereitung" intro="Diese Extras sind nicht Deko. Sie sorgen dafuer, dass Analyse und Vorbereitung sofort sauberer werden." badge="Nur im Live-Launch" summary="Routine, Journal und Analyse-Templates sorgen dafuer, dass nicht nur Wissen da ist, sondern ein taeglicher Prozess." :items="[
    { icon: 'review', title: 'Workbook', body: 'Deine taegliche Bias-Routine Schritt fuer Schritt fuer Vorbereitung und Review.' },
    { icon: 'roadmap', title: 'Trade Tracer', body: 'Das begleitende Journal, damit aus Analyse ein sauberer Prozess wird.' },
    { icon: 'structure', title: 'Muster-Analyse-Protokolle', body: 'Beispiele und Templates, damit gute Analysen reproduzierbar werden.' }
  ]" />

<!--
Ziel: erste Bonus-Haelfte als sofortigen Strukturgewinn zeigen.
Kernbotschaft: Die ersten Boni verbessern Routine, Tracking und Analysequalitaet.
Reveal: statisch.
Soll-Dauer: 2 Min.
CTA/Loop: Bonus-Haelfte zwei.
-->

---
layout: offer
transition: slide-left
class: tv-zone-close
---

<BonusBundleSlide kicker="Bonuspaket 2" title="Die zweite Bonus-Haelfte bringt Wiederholung, Nacharbeit und mehr Marktnaehe" intro="Hier geht es um Verankerung: nacharbeiten, vertiefen und nicht wieder in altes Chaos zurueckfallen." badge="Nur fuer Webinar-Teilnehmer" summary="Aufzeichnung, Intensiv-Webinar und Community-/Live-Input sorgen dafuer, dass das Gelernte nicht nach dem Webinar verpufft." :items="[
    { icon: 'timing', title: 'Webinar-Aufzeichnung', body: 'Zum jederzeitigen Nacharbeiten, damit kein wichtiger Teil verloren geht.' },
    { icon: 'bias', title: '4h BIAS Workshop', body: 'Ein exklusives Vertiefungs-Webinar, das Routinen, Checklisten und Bias-Logik noch klarer macht.' },
    { icon: 'community', title: 'Community & Live-Updates', body: 'Mehr Marktnaehe durch taeglichen Input, Updates und Live-Beispiele.' }
  ]" />

<!--
Ziel: zweite Bonus-Haelfte als Umsetzungs- und Wiederholungshebel zeigen.
Kernbotschaft: Die Boni sind fuer Verankerung gebaut, nicht nur fuer mehr Material.
Reveal: statisch.
Soll-Dauer: 2 Min.
CTA/Loop: Gesamtbild der Bonus-Logik.
-->

---
layout: offer
transition: slide-left
class: tv-zone-close
---

<div class="tv-panel tv-panel-lg">
  <div class="tv-kicker"><DeckIcon name="proof" :size="14" tone="soft" />Bonuspaket komplett</div>
  <h2 class="tv-title">6 Bausteine, die aus Wissen echte Umsetzung machen</h2>
  <div class="tv-overlay-badge" style="margin-top: 0.6rem; margin-bottom: 1.1rem">Webinar-exklusiv</div>
  <div style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 0.9rem">
<div class="tv-route-card is-warm"><div class="tv-route-top"><div><h4>Workbook</h4><p>Taegliche Bias-Routine. Schritt fuer Schritt, jeden Morgen einsetzbar.</p></div></div></div>
<div class="tv-route-card is-signal"><div class="tv-route-top"><div><h4>Trade Tracer</h4><p>Sauberes Journal fuer den taeglichen Prozess und Review.</p></div></div></div>
<div class="tv-route-card"><div class="tv-route-top"><div><h4>Analyse-Protokolle</h4><p>Templates und Beispiel-Reads fuer reproduzierbare Analysen.</p></div></div></div>
<div class="tv-route-card"><div class="tv-route-top"><div><h4>Aufzeichnung</h4><p>Jeder Teil jederzeit wiederholbar. Kein Inhaltsblock geht verloren.</p></div></div></div>
<div class="tv-route-card is-gold"><div class="tv-route-top"><div><h4>4h BIAS Workshop</h4><p>Exklusives Vertiefungswebinar direkt nach dem Launch.</p></div></div></div>
<div class="tv-route-card is-soft"><div class="tv-route-top"><div><h4>Community &amp; Live</h4><p>Taeglicher Input, Updates und Live-Beispiele fuer mehr Marktnaehe.</p></div></div></div>
  </div>
</div>

<!--
Ziel: Bonus-Gesamtbild verdichten.
Kernbotschaft: Die Boni bilden zusammen eine Umsetzungsumgebung.
Reveal: alle 6 Karten nacheinander.
Soll-Dauer: 2 Min.
CTA/Loop: Proof kurz vor finalem CTA.
-->

---
layout: proof
transition: slide-left
class: tv-zone-close
---

<ProofWallSlide />

<!--
Ziel: Proof vor dem finalen Close.
Kernbotschaft: Umsetzung und Resultate sind sichtbar und dokumentiert.
Reveal: statisch.
Soll-Dauer: 4 Min.
CTA/Loop: finaler Offer-Run.
-->

---
layout: offer
transition: slide-left
class: tv-zone-close
---

<FinalCtaSlide />

<!--
Ziel: finalen CTA klar und ruhig platzieren.
Kernbotschaft: Das Erstgespraech ist die einzige primaere Handlung.
Reveal: Benefits nacheinander, dann CTA.
Soll-Dauer: 4 Min.
CTA/Loop: final.
-->

---
layout: default
transition: slide-left
class: tv-zone-close
---

<div style="display: grid; grid-template-columns: 1fr; gap: 0">
  <div class="tv-panel tv-panel-lg" style="padding-bottom: 0.5rem">
    <div class="tv-kicker"><DeckIcon name="review" :size="14" tone="soft" />Scripted FAQ</div>
    <h2 class="tv-title" style="max-width: none">Die drei haeufigsten Fragen</h2>
    <div style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 1rem; margin-top: 1rem">
<div class="tv-chip-card"><h4>Ist das fuer Anfaenger?</h4><p>Ja, wenn du bereit bist, Marktlogik sauber von Grund auf zu lernen.</p></div>
<div class="tv-chip-card"><h4>Was, wenn ich schon mehrere Programme gemacht habe?</h4><p>Dann ist saubere Ordnung zwischen Bias und Execution oft der groesste Hebel.</p></div>
<div class="tv-chip-card"><h4>Wird mir im Gespraech direkt etwas verkauft?</h4><p>Nein. Erst Klarheit ueber Status und sinnvollsten Weg.</p></div>
    </div>
  </div>
  <div class="tv-dark-band tv-panel-lg">
    <div class="tv-kicker"><DeckIcon name="call" :size="14" tone="soft" />Abschluss</div>
    <h3 style="font-size: 1.55rem">Wenn dir heute Struktur gefehlt hat, ist jetzt der richtige Zeitpunkt.</h3>
    <p class="tv-subtitle" style="margin-top: 0.8rem">QR scannen oder direkt auf traivend.com/kontakt gehen.</p>
    <div class="tv-cta-row"><div class="tv-button">Jetzt Gespraech sichern</div><p class="tv-slide-note" style="margin-top: 0.6rem">30 Minuten. Unverbindlich. Kein Pitch.</p></div>
  </div>
</div>

<!--
Ziel: Close mit FAQ absichern.
Kernbotschaft: Einwaende ruhig beantworten und CTA stabil halten.
Reveal: FAQ-Karten nacheinander, dann CTA.
Soll-Dauer: 5 Min.
CTA/Loop: finaler Abschluss.
-->

---
layout: section
transition: slide-left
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
  <div class="tv-overlay-badge">Einwaende, Proof, Zusatzcases</div>
  <p class="tv-subtitle" style="margin-top: 0.7rem">Diese Slides sind fuer Verlaengerung, Rueckfragen oder den Call-Support gedacht.</p>
  <div class="tv-tag-row">
<span class="tv-tag"><DeckIcon name="proof" :size="14" tone="soft" />Proof</span>
<span class="tv-tag"><DeckIcon name="bias" :size="14" tone="soft" />Bias Cases</span>
<span class="tv-tag"><DeckIcon name="market" :size="14" tone="soft" />Sweep Backup</span>
<span class="tv-tag"><DeckIcon name="orderflow" :size="14" tone="soft" />Orderflow Backup</span>
<span class="tv-tag"><DeckIcon name="call" :size="14" tone="soft" />CTA Support</span>
  </div>
</div>

<!--
Ziel: Appendix vom Hauptdeck abgrenzen.
Kernbotschaft: Backup ist optional.
Reveal: statisch.
Soll-Dauer: 1 Min.
CTA/Loop: none.
-->

---
layout: default
transition: slide-left
class: tv-zone-close
---

<div style="display: grid; grid-template-columns: 1fr; gap: 0">
  <div class="tv-panel tv-panel-lg" style="padding-bottom: 0.4rem">
    <div class="tv-kicker"><DeckIcon name="proof" :size="14" tone="soft" />Proof Backup</div>
    <h2 class="tv-title" style="max-width: none">Zusatzargumente fuer Vertrauen</h2>
    <div style="display: grid; grid-template-columns: repeat(4, 1fr); gap: 0.8rem; margin-top: 1rem">
<div class="tv-stage-card"><div class="tv-overlay-badge">Community</div><h4>1.158+ Trader</h4><p>Aktive Family mit regelmaessigem Austausch und gemeinsamen Analysen.</p></div>
<div class="tv-stage-card"><div class="tv-overlay-badge">Live</div><h4>5x / Woche Live</h4><p>Livetrading und FAQ-Webinare als laufender Trading-Anker.</p></div>
<div class="tv-stage-card"><div class="tv-overlay-badge">Tiefe</div><h4>4 Coaches</h4><p>Keine anonyme Content-Plattform, sondern mehrere Ansprechpartner mit echtem Track Record.</p></div>
<div class="tv-stage-card"><div class="tv-overlay-badge">Ergebnis</div><h4>ueber 2,4 Mio. EUR</h4><p>Dokumentierte Auszahlungen laut Website. Nachvollziehbar und oeffentlich.</p></div>
    </div>
  </div>
  <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 1.5rem; padding: 0.8rem 1.2rem 1.2rem">
    <div class="tv-image-frame" style="width: 100%"><img src="/assets/selected/proof-payout-certificate.jpg" alt="Payout-Zertifikat" style="width: 100%; object-fit: contain" /><div class="tv-image-caption">Dokumentierte Auszahlung &mdash; Beispiel aus der Community</div></div>
    <div class="tv-image-frame" style="width: 100%"><img src="/assets/selected/proof-rise-email.jpg" alt="RISE-Konfirmation" style="width: 100%; object-fit: contain" /><div class="tv-image-caption">RISE-Bestaetigung &mdash; externer Nachweis</div></div>
  </div>
</div>

<!--
Ziel: Backup-Proof parat halten.
Kernbotschaft: Vertrauensargumente sind mehrfach belegbar.
Reveal: statisch.
Soll-Dauer: 2 Min.
CTA/Loop: none.
-->

---
layout: default
transition: slide-left
class: tv-zone-close
---

<div style="display: grid; grid-template-columns: 1.6fr 0.7fr; gap: 0.8rem; height: 100%">
  <div class="tv-image-frame tv-image-frame-dark" style="height: 100%; display: flex; flex-direction: column">
<img src="/assets/selected/chart-bias-context.png" alt="Bias Backup Chart" style="flex: 1; object-fit: contain; min-height: 0" />
<div class="tv-image-caption">Bias-Backup fuer Rueckfragen zur konkreten Einordnung.</div>
  </div>
  <div class="tv-panel tv-panel-lg" style="display: flex; flex-direction: column; justify-content: center">
<div class="tv-kicker"><DeckIcon name="bias" :size="14" tone="soft" />Bias Backup</div>
<h2 class="tv-title">Haeufige Bias-Rueckfragen</h2>
<ul class="tv-bullet-list">
<li>Welche Zeitebene traegt den Read?</li>
<li>Welche Location macht den Bias interessant?</li>
<li>Was muss live bestaetigt werden?</li>
<li>Wo waere der Bias eindeutig kaputt?</li>
</ul>
<div class="tv-note-line">Ein guter Bias-Read beantwortet alle vier Fragen, bevor der Markt oeffnet.</div>
  </div>
</div>

<!--
Ziel: Bias-Rueckfragen beantworten koennen.
Kernbotschaft: Bias bleibt immer ein begruendetes Modell.
Reveal: statisch.
Soll-Dauer: 2 Min.
CTA/Loop: none.
-->

---
layout: default
transition: slide-left
class: tv-zone-close
---

<div style="display: grid; grid-template-columns: 0.7fr 1.6fr; gap: 0.8rem; height: 100%">
  <div class="tv-panel tv-panel-lg" style="display: flex; flex-direction: column; justify-content: center">
<div class="tv-kicker"><DeckIcon name="market" :size="14" tone="soft" />Sweep Backup</div>
<h2 class="tv-title">Sweep-Fragen im Detail</h2>
<ul class="tv-bullet-list">
<li>Wo fand der Sweep statt?</li>
<li>Kam sofortige Rueckeroberung oder Akzeptanz darueber / darunter?</li>
<li>Ist das eine Exhaustion-Chance oder ein Fortsetzungszeichen?</li>
</ul>
<div class="tv-note-line">Die Folge-Reaktion nach dem Sweep ist das entscheidende Signal &mdash; nicht der Sweep selbst.</div>
  </div>
  <div class="tv-image-frame tv-image-frame-dark" style="height: 100%; display: flex; flex-direction: column">
<img src="/assets/selected/chart-location-sweep.png" alt="Sweep Backup Chart" style="flex: 1; object-fit: contain; min-height: 0" />
<div class="tv-image-caption">Backup-Visual fuer Sweep, Location und Folge-Reaktion.</div>
  </div>
</div>

<!--
Ziel: Charakteristik-Rueckfragen absichern.
Kernbotschaft: Folge-Reaktion entscheidet.
Reveal: statisch.
Soll-Dauer: 2 Min.
CTA/Loop: none.
-->

---
layout: default
transition: slide-left
class: tv-zone-close
---

<div style="display: grid; grid-template-columns: 1.7fr 0.65fr; gap: 0.8rem; height: 100%">
  <div class="tv-image-frame tv-image-frame-dark" style="height: 100%; display: flex; flex-direction: column">
<img src="/assets/selected/chart-orderflow-bubbles.png" alt="Orderflow Backup Chart" style="flex: 1; object-fit: contain; min-height: 0" />
<div class="tv-image-caption">Backup fuer operative Rueckfragen zu Teilnahme und Nicht-Bestaetigung.</div>
  </div>
  <div class="tv-panel tv-panel-lg" style="display: flex; flex-direction: column; justify-content: center">
<div class="tv-kicker"><DeckIcon name="orderflow" :size="14" tone="soft" />Orderflow Backup</div>
<h2 class="tv-title">Operative Orderflow-Fragen</h2>
<ul class="tv-bullet-list">
<li>Wer wird gerade absorbiert?</li>
<li>Wo kommt Initiative durch?</li>
<li>Wird der Retest gesund oder bricht die Idee sofort?</li>
</ul>
<div class="tv-note-line">Orderflow zeigt nicht, was kommen wird &mdash; sondern wer gerade die Kontrolle haelt.</div>
  </div>
</div>

<!--
Ziel: Orderflow-Rueckfragen absichern.
Kernbotschaft: Teilnahme und Scheitern sichtbar machen.
Reveal: statisch.
Soll-Dauer: 2 Min.
CTA/Loop: none.
-->

---
layout: default
transition: slide-left
class: tv-zone-close
---

<div class="tv-panel tv-panel-lg">
  <div class="tv-kicker"><DeckIcon name="roadmap" :size="14" tone="soft" />Produktvergleich</div>
  <h2 class="tv-title">Wann welches Format typischerweise passt</h2>
  <table class="tv-outline-table" style="margin-top: 1rem; width: 100%">
<thead><tr><th>Format</th><th>Passt, wenn ...</th><th>Kern-Ziel</th><th>Typischer Stand</th></tr></thead>
<tbody>
<tr><td><strong>Bias Mastery</strong></td><td>du kein klares Marktmodell hast</td><td>Orientierung und Struktur</td><td>Einsteiger bis fruehes Zwischenlevel</td></tr>
<tr><td><strong>Orderflow Mastery</strong></td><td>du Kontext hast, aber Execution nicht konsistent ist</td><td>Bestaetigung und operative Tiefe</td><td>Fortgeschrittene mit Luecke in der Umsetzung</td></tr>
<tr><td><strong>Mastermind / Excellence</strong></td><td>du Begleitung und Live-Korrektur brauchst</td><td>Wiederholung und Umsetzung</td><td>Fortgeschrittene mit Stabilitaetsproblem</td></tr>
<tr><td><strong>Bootcamp Dubai</strong></td><td>du Intensivpraxis vor Ort suchst</td><td>Verdichtung und Fokus</td><td>Erfahrene Trader, die beschleunigen wollen</td></tr>
</tbody>
  </table>
  <div class="tv-note-line">Kein Format ersetzt das andere &mdash; jedes loest ein anderes Entwicklungsproblem.</div>
</div>

<!--
Ziel: Produktfit tabellarisch absichern.
Kernbotschaft: Jede Stufe loest ein anderes Problem.
Reveal: statisch.
Soll-Dauer: 2 Min.
CTA/Loop: none.
-->

---
layout: default
transition: slide-left
class: tv-zone-close
---

<div style="display: grid; grid-template-columns: 1.6fr 0.7fr; gap: 0.8rem; height: 100%">
  <div class="tv-image-frame" style="height: 100%; display: flex; flex-direction: column">
<img src="/assets/selected/community-day.avif" alt="Bootcamp Dubai Community Day" style="flex: 1; object-fit: cover; min-height: 0" />
<div class="tv-image-caption">Bootcamp Dubai &mdash; Community und Intensivpraxis vor Ort.</div>
  </div>
  <div class="tv-panel tv-panel-lg" style="display: flex; flex-direction: column; justify-content: center">
<div class="tv-kicker"><DeckIcon name="community" :size="14" tone="soft" />Bootcamp Backup</div>
<h2 class="tv-title">Dubai &mdash; 5 Tage maximale Verdichtung</h2>
<ul class="tv-bullet-list">
<li>Taeglich strukturierter Ablauf, maximale Praxisdichte</li>
<li>Kleine Gruppe — jeder wird gesehen und korrigiert</li>
<li>Intensivierung fuer Fortgeschrittene, kein Ersatz fuer Grundlagen</li>
<li>Begrenzte Plaetze — Bewerbung erforderlich</li>
</ul>
<div class="tv-note-line">Erfahrungsbeschleunigung, keine Einfuehrung.</div>
<div class="tv-overlay-badge" style="margin-top: 0.8rem">Naechste Runde: Anfrage im Gespraech</div>
  </div>
</div>

<!--
Ziel: Bootcamp-Rueckfragen beantworten.
Kernbotschaft: Bootcamp ist Intensivierung, nicht Einstieg.
Reveal: statisch.
Soll-Dauer: 2 Min.
CTA/Loop: none.
-->

---
layout: offer
transition: slide-left
class: tv-zone-close
---

<div style="display: grid; grid-template-columns: 1.4fr 0.6fr; gap: 1rem; align-items: start; height: 100%">
  <div class="tv-panel tv-panel-lg">
<div class="tv-kicker"><DeckIcon name="call" :size="14" tone="soft" />Call-Ablauf</div>
<h2 class="tv-title">Was im Erstgespraech passiert</h2>
<div style="display: grid; grid-template-columns: repeat(4, 1fr); gap: 0.8rem; margin-top: 1rem">
<div class="tv-stage-card"><div class="tv-overlay-badge">1</div><h4>Status</h4><p>Wo stehst du wirklich?</p></div>
<div class="tv-stage-card"><div class="tv-overlay-badge">2</div><h4>Luecke</h4><p>Orientierung, Execution oder Stabilitaet?</p></div>
<div class="tv-stage-card"><div class="tv-overlay-badge">3</div><h4>Routing</h4><p>Welches Format passt zu deinem Stand?</p></div>
<div class="tv-stage-card"><div class="tv-overlay-badge">4</div><h4>Naechster Schritt</h4><p>Konkreter, realistischer Weg.</p></div>
</div>
<div class="tv-note-line">Das Gespraech ist Diagnose und Routing &mdash; kein aggressiver Push.</div>
  </div>
  <div class="tv-dark-band tv-panel-lg" style="display: flex; flex-direction: column; justify-content: center; align-items: center; height: 100%">
<div class="tv-kicker"><DeckIcon name="call" :size="14" tone="soft" />Backup CTA</div>
<h2 class="tv-title" style="text-align: center">QR scannen oder URL eingeben</h2>
<p class="tv-subtitle" style="margin-top: 0.6rem; text-align: center">Fallback fuer alle, die den Live-Close verpasst haben oder spaeter handeln moechten.</p>
<div class="tv-image-frame" style="max-width: 14rem; margin: 1rem 0"><img src="/assets/selected/qr-erstgespraech.png" alt="QR Code Backup CTA" /></div>
<div class="tv-cta-row"><div class="tv-button">traivend.com/kontakt</div></div>
<div class="tv-note-line">Der Kontaktweg bleibt einfach und sichtbar &mdash; auch nach dem Webinar.</div>
  </div>
</div>

<!--
Ziel: Call-Angst reduzieren und letzten Backup-CTA platzieren.
Kernbotschaft: Das Gespraech ist Diagnose und Routing, kein aggressiver Push. Kontaktweg bleibt einfach.
Reveal: statisch.
Soll-Dauer: 3 Min.
CTA/Loop: final.
-->
