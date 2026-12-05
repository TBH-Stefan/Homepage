# Marke

Unterlagen zur Marke, die nicht Teil der Website sind, aber zu ihr
gehören und sonst in Sitzungsordnern verloren gehen.

## Logo

Das Zeichen liegt als Vektor vor (geliefert 05.12.2026):

| Datei | Inhalt |
|---|---|
| `TBH_Monogramm_2D.svg` | flache Fassung: T und B `#252729`, H `#B88B38` — für helle Gründe, Kopfzeile, Druck |
| `TBH_Monogramm_Metall.svg` | Metallfassung mit Verläufen (Stahl, Gold) — für dunkle Gründe, Aufblende |

Beide Dateien haben dieselbe Zeichenfläche (1280 × 1000) und dieselben
Pfade. In `../index.html` stecken sie direkt im Code: die flache Fassung
im `logo-glyph`-SVG der Kopfzeile und im `intro-glyph`, die Metallfassung
im `intro-bild` der Aufblende. Die Farben der flachen Fassung stehen dort
als `--marke-dunkel` und `--marke-gold`.

Die Wortmarke steht in der Kopfzeile als Text, nicht als Bild:
„Technisches Büro" dunkel, „Horvath" in Gold mit Unterkante. „Horvath"
nimmt dabei die Akzentfarbe der Seite (`#7a6740`), nicht das Logo-Gold:
`#B88B38` erreicht als Schrift auf dem Papierton nur 2,8 : 1 Kontrast,
`#7a6740` knapp 5 : 1.

Eine frühere Fassung trug den Schreibfehler „TECHNISCHE BÜRO"
(fehlendes S). Sie ist bewusst **nicht** abgelegt, damit sie niemand
versehentlich verwendet.

## Visitenkarte

`visitenkarte/` enthält die Entwurfsdateien der Designleinwand:

| Datei | Inhalt |
|---|---|
| `Main.dc.html` | Vorderseite, 321 × 208 px (= 85 × 55 mm bei 96 px/Zoll) |
| `Rueckseite.dc.html` | Rückseite |
| `canvas.json` | Anordnung der beiden Artboards |

Die Dateien tragen die Schriften als base64 in sich und sind damit
eigenständig. Bearbeitet werden sie in der veröffentlichten
Designleinwand; diese Kopie ist die Sicherung.

Die Druckdaten (PDF, 91 × 61 mm = Endformat 85 × 55 mm plus 3 mm
Anschnitt ringsum, TrimBox und BleedBox gesetzt) sind daraus erzeugt und
wurden als Datei geliefert. Das Erzeugungsskript lag in einem
Sitzungsordner und ist nicht mehr vorhanden; für neue Druckdaten ist es
neu zu schreiben. Die geprüften Kennwerte der letzten Lieferung:

| | |
|---|---|
| Endformat | 85,03 × 55,02 mm (bei 2400 dpi nachgemessen) |
| Anschnitt | 2,98 – 2,99 mm auf allen vier Seiten |
| Sicherheitsabstand | vorne 5,3 mm, hinten 11,1 mm |
| Schriften | IBM Plex Sans in Kurven, IBM Plex Mono eingebettet |
| Farbe | RGB — die Druckerei rechnet um |

## Freigestelltes Zeichen (überholt)

`TBH-Monogramm-freigestellt.png` — das Zeichen aus der ersten, nur als
Pixelbild gelieferten Logodatei, 744 × 610 px. Wird auf der Website
nicht mehr verwendet; maßgeblich sind die SVG-Dateien oben.
