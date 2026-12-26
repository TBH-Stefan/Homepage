# Projekt Homepage TBH

Übersicht über alles, was zu dieser Website gehört, und darüber, was
offen ist. Gedacht als Einstiegspunkt: jeder Bereich unten lässt sich
für sich bearbeiten, ohne den Rest zu kennen.

## Wo was liegt

| Ort | Inhalt |
|---|---|
| `index.html` | **Die gesamte Website.** Eine Datei, rund 420 KB, davon der Großteil eingebettete Schriften und das Aufmacherfoto. Kein Build-Schritt. |
| `CNAME` | `www.tbh.co.at` — die Domain für GitHub Pages |
| `README.md` | Aufbau der Datei, Kompatibilität, Veröffentlichen, offene Punkte vor dem Livegang |
| `assets/` | Favicon, App-Symbole und Linkvorschaubild aus dem Onlinepaket |
| `marke/` | Logo als SVG, Visitenkarte, Druckkennwerte — alles, was zur Marke gehört, aber nicht Teil der Website ist |
| `PROJEKT.md` | diese Übersicht |

Die Website ist eine einzige Datei. Das ist Absicht: keine
Abhängigkeiten, kein Build, im Browser zu öffnen und über github.dev
direkt zu bearbeiten. Der Preis sind die eingebetteten Medien.

## Zweige

| Zweig | Stand |
|---|---|
| `main` | was auf www.tbh.co.at ausgeliefert wird |
| `main-tg69cv` | Arbeitszweig — hier entsteht alles Neue |

**`main-tg69cv` liegt derzeit vor `main`.** Die folgenden Änderungen
sind fertig und geprüft, aber noch nicht auf der Website:

- Raster im Aufmacher entfernt
- Titel im Impressum auf „Ing. Stefan Horvath BSc."
- Aufblende beim Öffnen der Startseite
- Datenzeilen in Impressum und Datenschutz für schmale Schirme gestapelt
- Navigation als aufklappende Reiter
- Logo „Gold-Weiß“: dunkle Kopfzeile, Favicon, Linkvorschau
- Farbschema der ganzen Seite nach dem Logo (Anthrazit, Weiß, Textgrau, Gold)

Zum Livegang: `main-tg69cv` in `main` zusammenführen und pushen.

## Bereiche

Jeder Bereich ist für sich bearbeitbar.

### 1. Logo und Marke
Logo aus dem Onlinepaket „Gold-Weiß“ (09.12.2026) eingebaut: Kopfzeile
anthrazit mit dem horizontalen Logo Weiß-Gold, Monogramm in der
Aufblende, Favicon und Linkvorschau. Die ganze Seite folgt dem
Farbschema des Pakets (Anthrazit #111216, Flächen #191B20, Weiß,
Textgrau #B9BEC7, Gold #D6AA45). Details in `marke/README.md`.
Offen: Visitenkarte und Website nennen den Namen
unterschiedlich — die Karte sagt „Stefan Horvath, BSc" und
„Technisches Büro für Elektrotechnik", die Website „Ing. Stefan
Horvath BSc." und „Technisches Büro Horvath".

### 2. Aufmacher
Foto der Photovoltaikanlage, auf die Hero-Palette getont, mit
Verlaufsschleier. Fertig.

### 3. Navigation
Aufklappende Reiter in der Kopfzeile, auf allen Größen. Fertig.

### 4. Inhalte
Leistungen, Projektabwicklung, Über uns, Tätigkeitsfelder, Kontakt.
Stand nach der Marktrecherche. Seit 17.12.2026 eigener Abschnitt
„Projektabwicklung für Auftraggeber“ (Projektleitung Elektrotechnik in
fünf Schritten, eigener Navigationspunkt, Formularoption).

### Bedienanimationen (26.12.2026, nach Stefans Video)
Zehn kleine Bewegungen, im CSS und im Skript nummeriert bzw. benannt:

| Nr. | Bewegung | Stelle |
|---|---|---|
| 1 | Schalter zieht sich in die Länge | Hell/Dunkel in der Kopfzeile |
| 2 | Halten zum Bestätigen | „Zum Leeren halten“ im Formular |
| 3 | Magnetischer Knopf (nur mit Maus) | Aufmacher, Kopfzeile, Absenden |
| 4 | Gleitende Pille | Reiter am Planungstisch |
| 5 | Platzhalter gehen in den Inhalt über | Tätigkeitsfelder |
| 6 | Knopf wird zum Balken | „Anfrage senden“ |
| 7 | Menü wächst aus seinem Knopf | Ansichten am 3D-Modell (•••) |
| 8 | Suche klappt auf | Leistungen; Index entsteht aus den Seitentexten |
| 9 | Wertblase kippt mit dem Tempo | Zoomregler am 3D-Modell |
| 10 | Flüssigkeit steigt | Kästchen „Ich bin kein Roboter“ (statt Herz) |

Bei „Bewegung reduzieren“ entfallen die Bewegungen, alle Funktionen
bleiben. Neue Alltagswörter für die Suche: Liste `ALLTAG` im Skript.

### 5. Kontaktformular
Öffnet derzeit das E-Mail-Programm des Besuchers, kein Serverversand.
Die Stelle im Skript ist markiert. Kommt ein Backend dazu, muss der
Absatz „Kontaktaufnahme" in der Datenschutzerklärung mitwachsen.

### 6. Rechtstexte
Impressum und Datenschutzerklärung. Offene Punkte stehen im `README.md`
unter „Offene Punkte vor dem Livegang".

### 7. Visitenkarte und Druck
Entwurfsdateien in `marke/visitenkarte/`, Kennwerte in
`marke/README.md`. Die Druckdaten wurden geliefert; das
Erzeugungsskript ist nicht mehr vorhanden und müsste für neue
Druckdaten neu geschrieben werden.

## Was nicht im Projekt liegt

Prüf- und Messskripte (Kontrastmessung, Strukturprüfung,
Bildschirmfotos, Druckdatenerzeugung) entstanden jeweils im
Arbeitsordner der Sitzung und sind dort nicht dauerhaft. Sie lassen
sich bei Bedarf neu schreiben. Wenn sie bleiben sollen, gehören sie in
einen Ordner `werkzeug/` — dann sind sie allerdings auch über
www.tbh.co.at abrufbar, weil GitHub Pages alles ausliefert, was im
Zweig liegt. Dasselbe gilt für `marke/`.
