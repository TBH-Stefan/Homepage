# Marke

Unterlagen zur Marke, die nicht Teil der Website sind, aber zu ihr
gehören und sonst in Sitzungsordnern verloren gehen.

## Logo

**Maßgeblich seit 09.12.2026: Onlinepaket „Gold-Weiß“** in `onlinepaket/`
(SVG-Logos, Styleguide-PDF, README des Pakets). Hauptfassung *dark* =
Weiß-Gold auf Anthrazit (#111216), Gold #D6AA45. Die *light*-Fassung
(#111216 / #87641E) ist nur für helle Flächen gedacht.

Auf der Website (`../index.html`):

- **Kopfzeile:** `tbh-horizontal-dark.svg` 1:1 als Inline-SVG, in zwei
  Teile geschnitten (Monogramm `logo-glyph`, Trennstrich und Schriftzug
  `logo-sub`), die ohne Abstand aneinanderstoßen. Die Kopfzeile ist dafür
  anthrazit (#111216). Auf schmalen Schirmen steht nur das Monogramm.
- **Aufblende:** das Monogramm der dark-Fassung, fliegt auf das Monogramm
  im Kopf.
- **Favicon / Apple-Touch:** `favicon.svg` und `icon-180.png` eingebettet;
  die Dateien liegen zusätzlich in `../assets/`.
- **Linkvorschau:** `og:image` zeigt auf
  `https://www.tbh.co.at/assets/social-preview-1200x630.png`.

Frühere Stände: `TBH_Monogramm_2D.svg` und `TBH_Monogramm_Metall.svg`
(05.12.2026, auf Wunsch wieder ausgebaut) und
`TBH-Monogramm-freigestellt.png` (Pixelbild, 744 px) sind überholt.

Eine frühere Fassung trug den Schreibfehler „TECHNISCHE BÜRO"
(fehlendes S). Sie ist bewusst **nicht** abgelegt.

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
