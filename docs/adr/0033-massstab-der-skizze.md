# ADR-0033: Maßstab für die Skizze, Maßzahlen aus der Länge

- **Status:** Vorgeschlagen (gilt mit dem Merge als akzeptiert)
- **Datum:** 2026-12-31
- **Entscheider:** Christian Klingler (asolvo / ASI-Tirol)
- **Umgesetzt in:** 2026.12.0001
- **Bezug:** [ADR-0016](0016-vform-konstante-linienbreite.md) (Bemaßung nur in der Länge),
  [ADR-0022](0022-import-validierung.md) (Import), [ADR-0024](0024-szenario-metadaten-legende.md)
  (Szenario), [ADR-0029](0029-ki-fernsteuerung-mcp.md) (KI-Brücke)

## Kontext

Die Maßzahl der Bemaßung war freier Text. Wurde die Linie länger gezogen, stand dort
weiter „5,0 m". Zwei Bemaßungen einer Skizze konnten sich widersprechen, ohne dass es
auffiel.

## Entscheidung

- **Ein Maßstab pro Skizze:** `sceneMeta.pxPerM` (Pixel pro Meter), `null` = ohne Maßstab.
  Er liegt bei den Szenario-Daten und läuft damit durch Speichern, Undo und Autosave.
- **Maßzahl aus der Länge:** Eine Bemaßung mit `auto: true` zeigt Länge ÷ Maßstab, mit
  höchstens zwei Nachkommastellen. `text` wird mitgeführt, damit ältere App-Versionen und
  die KI-Brücke die Zahl sehen.
- **Eingabe:** Im Bearbeiten-Dialog setzt eine Länge in Metern die Linie auf diese Länge.
  Mit „Maßstab der Skizze nach dieser Linie festlegen" bleibt die Linie, und der Maßstab
  ändert sich. „Eigener Text" (`auto: false`) bleibt möglich.
- **Szenario-Dialog:** Maßstab ein/aus und dargestellte Breite in Metern.
- **Maßstabsleiste** unten rechts, auch im PNG-Export; „In Skizze anzeigen" blendet sie
  zusammen mit der Legende aus.

## Annahmen

- **Bestehende Skizzen** laden ohne Maßstab, ihre Beschriftungen bleiben wie eingetragen.
  Wird ein Maßstab gesetzt, rechnen nur die Bemaßungen damit, die auf „Aus Maßstab" stehen.
- **Standard neuer Skizzen: 50 px = 1 m.** Die Ski der Personen-Figuren sind damit rund
  1,8 m lang. Die Bemaßung startet mit 250 statt 200 px, also weiter mit „5,0 m".
- **Figuren und Objekte ändern ihre Größe nicht**, wenn sich der Maßstab ändert. Sie sind
  Symbole. Fahrzeuge, Bäume und Zaun sind auch beim Standard nicht maßstäblich.

## Konsequenzen

**Positiv**
- Maßzahlen einer Skizze sind untereinander stimmig; Längen lassen sich exakt eingeben.

**Negativ / Risiken**
- Bei einem anderen Maßstab als dem Standard passen Figuren und Leiste nicht zusammen.
- Eine Maßzahl mit zwei Nachkommastellen kann genauer wirken als die Skizze ist.
- Ältere App-Versionen verwerfen den Maßstab beim Laden; die Maßzahlen bleiben als Text.

## Alternativen

- **Figuren mit dem Maßstab skalieren:** zurückgestellt — bei großen Flächen wären
  Personen kaum noch erkennbar.
- **Alte Skizzen automatisch umrechnen:** verworfen — von Hand eingetragene Maße würden
  still überschrieben.
- **Neue Skizzen ohne Maßstab beginnen:** verworfen — die Zahl bliebe bis zum Einrichten
  so beliebig wie bisher.

## Nachtrag (2027.01.0006): Beschriftung bleibt lesbar

Die Zahl von Bemaßung und Geschwindigkeits-Vektor drehte sich mit und stand bei einem
Pfeil nach links auf dem Kopf. Jetzt wird sie an ihrer Stelle um 180° gedreht, sobald das
Objekt zwischen 90° und 270° steht. Senkrecht liest sie sich immer von unten nach oben,
wie in technischen Zeichnungen üblich.

- Die Zahl bleibt auf ihrer Seite der Linie. So ändert sich in gespeicherten Skizzen nur
  die Leserichtung, und die Seite lässt sich weiter über die Drehung wählen.
- Textfeld und Schild drehen sich unverändert mit, ihre Drehung ist gewollt.
- **Verworfen:** Zahl immer über der Linie; in gespeicherten Skizzen könnte sie dadurch
  auf ein anderes Objekt springen.
