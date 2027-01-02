# ADR-0034: Textfeld mit mehrzeiligem Fließtext

- **Status:** Vorgeschlagen (gilt mit dem Merge als akzeptiert)
- **Datum:** 2027-01-02
- **Entscheider:** Christian Klingler (asolvo / ASI-Tirol)
- **Umgesetzt in:** 2027.01.0005
- **Bezug:** [ADR-0011](0011-in-app-dialoge-statt-prompt.md) (Bearbeiten-Dialog),
  [ADR-0022](0022-import-validierung.md) (Import), [ADR-0023](0023-schild-konfigurierbar.md) (Schild)

## Kontext

Texte wurden in einem einzeiligen Feld eingegeben und auf der Skizze in einer Zeile
gezeichnet. Längere Anmerkungen liefen aus dem Bild. Beim Schild musste für eine neue
Zeile `\n` getippt werden.

## Entscheidung

- **Eingabefeld mit 5 Zeilen** für Textfeld und Schild, längerer Text scrollt. `Enter`
  oder OK übernimmt, `Umschalt+Enter` macht eine neue Zeile. Auf Touch-Geräten macht
  `Enter` die neue Zeile, weil Bildschirmtastaturen kein `Umschalt+Enter` kennen.
  Geschwindigkeit und Bemaßung bleiben einzeilig, dort übernimmt `Enter` wie bisher.
- **Darstellung:** mehrzeilig und linksbündig. Zeilen werden spätestens nach der 20-fachen
  Schriftgröße umbrochen, auf schmalen Bildschirmen früher.
- **Datenmodell:** `height` ist die Höhe des ganzen Textblocks, die Schriftgröße wird aus
  Höhe und Zeilenzahl berechnet. Bei einer Zeile ist sie wie bisher gleich der Höhe.
  `wrap` ist die Umbruchbreite in Schriftgrößen; Zoomen ändert den Umbruch deshalb nicht.
- **Länge:** bis 1000 Zeichen je Textfeld, in Eingabe und Import gleich. Schilder bleiben
  bei 500.

## Konsequenzen

**Positiv**
- Anmerkungen passen auf die Skizze, auch im PNG-Export.
- Bestehende Skizzen sehen unverändert aus. Ohne `wrap` wird nicht automatisch umbrochen;
  das Feld kommt erst beim Bearbeiten dazu.

**Negativ / Risiken**
- Ältere App-Versionen zeichnen mehrzeilige Texte in einer Zeile und zu groß.
- Die Umbrüche im Eingabefeld und auf der Skizze stimmen nicht genau überein, weil
  Schriftart und Breite verschieden sind.

## Alternativen

- **Nur an getippten Zeilenumbrüchen trennen:** verworfen — Fließtext ohne `Enter` liefe
  weiter aus dem Bild.
- **Textbreite frei ziehbar machen:** zurückgestellt — bräuchte einen neuen Anfasser, den
  kein anderes Objekt hat.
