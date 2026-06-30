# Projekt-Briefing: STRIATION FIELD

## Kontext

Design-Pattern-Projekt für das Modul „Design Pattern". Erster Meilenstein „Plain": drei alternative Sets zweidimensionaler, statischer Muster.

## Zentrale These

Aus der maximal reduzierten Grundform Linie entsteht durch Wiederholung, variable Abstände und feldbasierte Krümmung ein Muster zwischen Ordnung, Tarnung und Verzerrung.

## Gestalterisches System

### Grundform: Linie

- schwarz
- organisch gekrümmt
- variierende Dicke möglich
- Richtung und Krümmung sind zentrale Gestaltungsmittel

### Anwendungsregeln

1. Linien verlaufen grundsätzlich parallel oder leicht diagonal
2. Der Abstand zwischen Linien variiert kontrolliert
3. Linien werden durch Noise oder ein unsichtbares Flow Field gekrümmt
4. Dichte entsteht durch Wiederholung und Nähe
5. Schwarz-Weiß-Kontrast bleibt hart und reduziert
6. Störungen entstehen nicht zufällig, sondern durch definierte Parameter
7. System muss später animierbar sein, für Plain nur statische Bilder

## Drei Pattern-Sets

1. **Band Grammar** — Dichtes Feld leicht organisch gekrümmter Parallellinien
2. **Motion Camouflage** — Stärkere Krümmung, dichtere Streifen, mehr Spannung
3. **Threshold Reveal** — Typografie als unsichtbares Störfeld im Linienmuster (HIDE bei 0.29x)

## Technik

- p5.js (CDN, Instance Mode)
- Perlin Noise für organische Krümmung
- Endloses horizontales Scrolling mit Modulo-Wrapping
- Speed-Control als zentraler Interaktionsparameter
- Textmaske für verstecktes Wort (nur durch Musterveränderung sichtbar)
- Dateistruktur: index.html, style.css, sketch.js, README.md
