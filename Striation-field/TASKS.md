# TASKS — Animated Meilenstein

**Ziel:** Animated-Präsentation am 10.06.2026
**Fokus:** Polierte Animation mit Interaktion, sauberes Reveal-Moment, organischer Charakter beibehalten

---

## Phase 1: Fundament sichern (26.05 – 28.05)

### T1 — Code-Architektur aufräumen
- **Status:** erledigt (26.05)
- **Was:** sketch.js auf saubere Animated-Basis bringen. Aktuell funktioniert die Animation schon (Scrolling, Spawning), aber der Code ist als "spielerischer Prototyp" strukturiert. Für die Prüfung muss er robust und erweiterbar sein.
- **Details:**
  - Klare Trennung: Config/Settings oben, Logic in der Mitte, Rendering unten
  - SETTINGS-Objekt erweitern für Animated-spezifische Parameter
  - Instance Mode sauber einbauen (laut CLAUDE.md vorgesehen, noch nicht umgesetzt)
  - Sicherstellen, dass `noiseSeed` und `randomSeed` konsistente Ergebnisse liefern
- **Ergebnis:** Gleiche visuelle Ausgabe wie vorher, aber sauberer Code als Basis

### T2 — Bewegungsqualität verfeinern
- **Status:** übersprungen — Bewegung wirkt schon gut so wie sie ist, Speed-Variation stört den Charakter
- **Was:** Die horizontale Bewegung soll organisch und flüssig wirken — nicht mechanisch
- **Details:**
  - Linien sollen sich leicht asynchron bewegen (nicht alle exakt gleiche Geschwindigkeit)
  - Minimale vertikale Micro-Bewegung durch zeitbasiertes Noise (Linien "atmen" leicht)
  - Frame-unabhängige Bewegung (deltaTime statt fester Pixel-pro-Frame)
  - Performance prüfen: bei 60fps flüssig auf normalem Laptop
- **Ergebnis:** Die Animation wirkt lebendig und organisch, nicht wie ein starrer Schieberegler

---

## Phase 2: Reveal-Mechanik (29.05 – 02.06)

### T3 — Threshold-Reveal polieren
- **Status:** offen
- **Was:** Das Wort "HIDE" soll nur bei einer bestimmten Geschwindigkeit (ca. 0.29x) kurz erkennbar werden — nicht zu offensichtlich, nicht zu versteckt
- **Details:**
  - Lesbarkeit testen und Difficulty-Parameter fein justieren
  - Textmaske-Verzerrung kalibrieren: bei 0.29x gerade erkennbar, bei anderen Speeds unsichtbar
  - Übergang soll weich sein (nicht binär an/aus, sondern graduell)
  - Test: jemand anderes soll es finden können (aber nicht sofort)
- **Ergebnis:** Sweet Spot gefunden, bei dem das Wort "entdeckbar" ist

### T4 — Visuelles Feedback bei Reveal
- **Status:** offen
- **Was:** Wenn der User den Sweet Spot trifft, soll es ein subtiles visuelles Signal geben
- **Details:**
  - Kein plumpes UI-Overlay — muss ins Muster passen
  - Ideen: leichte Verdichtung der Linien, kurzer Puls in der Krümmung, minimale Kontraständerung
  - Muss organisch wirken (Prof-Feedback: organisch beibehalten!)
  - Optional: sehr dezenter Partikeleffekt oder Lichtblitz im Pattern-Stil
- **Ergebnis:** Der Moment fühlt sich belohnend an, ohne den gestalterischen Charakter zu brechen

---

## Phase 3: Interaktion & Polish (03.06 – 06.06)

### T5 — UI/UX für Animated überarbeiten
- **Status:** offen
- **Was:** Das UI muss zur Animation passen und die Interaktion intuitiv machen
- **Details:**
  - Speed-Slider als Hauptinteraktion — groß genug, klar sichtbar
  - Aktueller Difficulty-Slider: rausschmeißen oder verstecken (nur für Calibration nützlich)
  - Keyboard-Shortcuts beibehalten (1/2, Pfeiltasten, S für Screenshot, R für Reseed)
  - Mobile-Touch-Support prüfen (falls Präsentation auf Tablet gezeigt wird)
  - Visuelles Theming: UI soll sich organisch anfühlen (abgerundete Ecken, reduziert, sw)
- **Ergebnis:** Sauberes, minimales UI das nicht vom Muster ablenkt

### T6 — Modi-Konzept für Präsentation
- **Status:** offen
- **Was:** Klare Trennung der beiden Modi für die Präsentation definieren
- **Details:**
  - Modus 1 "Ruhiges Streifenfeld": reines Muster in Bewegung (kein verstecktes Wort)
  - Modus 2 "Verstecktes Wort": Textmaske aktiv, Reveal-Mechanik greift
  - Umschalten per Taste (1/2) — flüssiger Übergang oder harter Cut?
  - Jeder Modus soll für sich alleine funktionieren und zeigbar sein
- **Ergebnis:** Zwei sauber getrennte, präsentierbare Erfahrungen

---

## Phase 4: Präsentation vorbereiten (07.06 – 09.06)

### T7 — Performance & Edge Cases
- **Status:** offen
- **Was:** Sicherstellen, dass alles robust läuft
- **Details:**
  - Verschiedene Bildschirmgrößen testen (Beamer-Auflösung!)
  - Canvas-Größe responsiv oder feste Größe für Präsentation?
  - Kein Memory-Leak bei langer Laufzeit (Lines-Array wächst nicht endlos)
  - Browser-Kompatibilität: Chrome + Firefox mindestens
- **Ergebnis:** Läuft stabil auf dem Präsentationsrechner

### T8 — Präsentationsfolien & Narrative
- **Status:** offen
- **Was:** Folien für die Animated-Präsentation vorbereiten
- **Details:**
  - Aufbau: System erklären → Live-Demo → Designentscheidungen begründen
  - Transformation zeigen: von Plain (statisch) → Animated (Bewegung + Interaktion)
  - Prof-Feedback aufgreifen: "organisch" als roten Faden
  - Screenshots/Recordings als Backup falls Live-Demo scheitert
  - Doku-Anteil: Herausforderungen, Entscheidungen, Teamarbeit
- **Ergebnis:** Fertige Präsentation die den Animated-Meilenstein klar kommuniziert

---

## Notizen

- **Organisch beibehalten** — das ist das Alleinstellungsmerkmal und Prof-Feedback
- **Kein Over-Engineering** — kein Level-System für Animated, das kommt ggf. im Digital Poster
- **Prototyp existiert schon** — wir bauen auf dem bestehenden Code auf, nicht von Null
- **Teamarbeit:** Lawend + Engin — Aufgabenverteilung noch abstimmen
