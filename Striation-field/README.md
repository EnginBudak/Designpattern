# STRIATION FIELD — Speed Reveal

## Konzept

Ein schwarz-weißes Streifenfeld bewegt sich horizontal. Bei einer bestimmten Geschwindigkeit wird ein verborgenes Wort lesbar.

## Grundform

Linie / Streifen — schwarz, organisch gekrümmt, variable Dicke.

## Anwendungsregeln

- Wiederholung: dichtes Feld aus vielen Streifen
- Abstand: variiert kontrolliert
- Krümmung: gesteuert durch Perlin Noise
- Horizontale Bewegung: endloses Scrolling mit Modulo-Wrapping
- Speed-Control: Geschwindigkeit als zentraler Parameter
- Textmaske: verstecktes Wort entsteht nur durch Musterveränderung

## Plain-Sets

### 01 — Band Grammar

Ruhiges schwarz-weißes Streifenfeld aus fast vertikalen Linien. Minimal organisch gekrümmt. Kein Text. Zeigt die Grundgrammatik des Systems.

### 02 — Motion Camouflage

Stärker gekrümmte, dichtere, unruhigere Streifen. Mehr visuelle Spannung und Flimmern. Verdichtung und Verzerrung als Tarnstruktur.

### 03 — Threshold Reveal

Das Wort HIDE ist subtil im Streifenfeld verborgen. Wirkt wie ein eingefrorener Moment bei 0.29x. Lesbarkeit entsteht nur durch Versatz, Krümmung und Phasenverschiebung.

## Game Mode

Speed-Regler verwenden, Zielgeschwindigkeit 0.29x finden, HIDE sichtbar machen. Wenn die Geschwindigkeit länger als 1 Sekunde im Zielbereich bleibt, erscheint „FOUND: 0.29x".

## Bedienung

| Taste | Funktion |
|-------|----------|
| 1 | Band Grammar |
| 2 | Motion Camouflage |
| 3 | Threshold Reveal |
| G | Game Mode |
| S | Screenshot speichern (PNG) |
| R | Neue Variation (neuer Seed) |
| I | Info ein-/ausblenden |
| Pfeil hoch | Geschwindigkeit erhöhen |
| Pfeil runter | Geschwindigkeit verringern |

Zusätzlich: HTML-Slider unten für Speed-Control.

## Setup

```bash
npx serve .
```

Dann `http://localhost:3000` öffnen.

## Ausblick

Für Animated kann die Bewegung weiter ausgearbeitet werden. Für Digital Poster kann das Spiel als interaktives Plakat eingesetzt werden. Die Architektur ist darauf vorbereitet.
