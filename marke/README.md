# Marke

Unterlagen zur Marke, die nicht Teil der Website sind, aber zu ihr
gehören und sonst in Sitzungsordnern verloren gehen.

## Logo

Die Bildmarke liegt als Vektor direkt in `../index.html` (die drei Pfade
`logo-t`, `logo-h`, `logo-b` im `logo-glyph`-SVG). Sie wird dort sowohl in
der Kopfzeile als auch in der Aufblende verwendet.

Die Wortmarke steht in der Kopfzeile als Text, nicht als Bild:
„Technisches Büro" dunkel, „Horvath" in Gold mit Unterkante.

**Fehlt hier:** die gelieferte Logodatei mit Glanz- und Metalloptik
(schwarzer Grund, Stand 05.12.2026, Schreibung „TECHNISCHES BÜRO"
berichtigt). Sie wurde im Gespräch geschickt, lag aber nie auf der
Platte. Für große Anwendungen — Aufblende auf dunklem Grund, Druck,
Beschriftung — gehört sie hierher.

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

## Freigestelltes Zeichen

`TBH-Monogramm-freigestellt.png` — das Zeichen aus der gelieferten
Logodatei herausgelöst, schwarzer Grund entfernt, 744 × 610 px mit
Transparenz. Daraus stammt auch die WebP-Fassung in der Aufblende der
Website.

**Grenze:** 744 px ist alles, was die Vorlage hergibt. Für Druck,
Beschriftung oder größere Darstellungen auf der Website wird das Logo
als Vektordatei gebraucht (SVG, AI, EPS oder PDF) — dort, wo es
gezeichnet wurde.
