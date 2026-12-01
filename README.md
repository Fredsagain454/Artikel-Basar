# Artikel-Basar – Verkaufszähler

Schlanke Web-App zum Zählen verkaufter Artikel, getrennt nach **Bar** und **PayPal**.

## Reiter (Umschalter unten)
- **Erfassen** – pro Artikel eine Zeile mit zwei Tasten: Bar +1 und PayPal +1. Vertippt? Die „−“-Taste neben jeder Zähltaste zieht 1 ab.
- **Ergebnis** – Tabelle mit Bar, PayPal und Gesamt pro Artikel plus Summen, Export als **PDF** oder CSV und Zurücksetzen.
- **Optionen** – Artikel anlegen, umbenennen, löschen, Zählerstände korrigieren, Import und „Über die App“ (Version, Updates).

## Import (Reiter Optionen)
- Excel (.xlsx/.xls), CSV oder aus Excel kopierte Zellen.
  Liste des Weihnachtsbasars: [`artikel-vorlage.xlsx`](artikel-vorlage.xlsx) – eine Spalte **Artikel** (ohne Überschrift wird Spalte A genommen).
  Ein früherer Export mit den Spalten Bar/PayPal übernimmt auch die Zählerstände.
  Für den Excel-Import (SheetJS) und den PDF-Export (jsPDF) werden beim ersten Gebrauch Bibliotheken von cdnjs geladen (Internet nötig).

## Logo
`logo.svg` ist das Stauder-Logo (aus der EPS-Vorlage als Vektor umgewandelt). Es steht in der Kopfzeile, im PDF-Export und – nur das Wappen – im App-Icon.

## Benutzung
Mit GitHub Pages (Settings → Pages → Branch `main`) ist die App unter `https://fredsagain454.github.io/Artikel-Basar/` erreichbar.
Die Daten werden im Browser (localStorage) gespeichert.

**Als App installieren:** iPhone: in Safari öffnen → Teilen → „Zum Home-Bildschirm“. Android: in Chrome → Menü → „App installieren“.
Danach funktioniert die App auch offline (nur Excel-Import und PDF-Export brauchen beim ersten Mal Internet).
Achtung: Die Home-Bildschirm-App hat auf dem iPhone einen eigenen Speicher, getrennt von Safari.

## Versionen
Die App zählt Versionen im Format **X.Y.Z**:
- **Z** (1.4.**1**) – kleine Korrekturen
- **Y** (1.**5**.0) – neue Funktionen
- **X** (**2**.0.0) – große Umbauten

Die aktuelle Version steht in der App unter **Optionen → Über die App**, dort auch „Was ist neu?“.
Ist eine neuere Version online, erscheint oben ein oranger Balken **„Aktualisieren“**. Die Daten bleiben dabei erhalten.

Bei einer neuen Version anpassen: `<meta name="app-version">` und `CHANGELOG` in `index.html` sowie `CACHE` in `sw.js`.

| Version | Neu |
|---|---|
| 1.6.1 | Artikelliste des Weihnachtsbasars fest eingetragen |
| 1.6.0 | Stauder-Logo in der App, im PDF und als App-Icon |
| 1.5.0 | Versionsnummern, „Was ist neu?“, Update-Hinweis, als App installierbar (offline) |
| 1.4.1 | Löschen mit Rückfrage, leerer Name stellt alten Namen wieder her |
| 1.4.0 | Reiter Optionen: Artikel bearbeiten und Import |
| 1.3.1 | Umschalter Erfassen/Ergebnis unten |
| 1.3.0 | Export als PDF |
| 1.2.2 | Kompaktere Zeilen für 20–25 Artikel |
| 1.2.1 | Minustasten zum Korrigieren |
| 1.2.0 | Reiter Erfassen und Ergebnis, Preise entfernt |
| 1.1.0 | Import aus Excel, CSV oder kopierten Zellen |
| 1.0.0 | Erste Version |
