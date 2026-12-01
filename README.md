# Artikel-Basar – Verkaufszähler

Schlanke Web-App zum Zählen verkaufter Artikel, getrennt nach **Bar** und **PayPal**.

## Reiter
- **Erfassen** – pro Artikel eine Zeile mit zwei Tasten: Bar +1 und PayPal +1. Vertippt? Die „−“-Taste neben jeder Zähltaste zieht 1 ab, „Rückgängig“ unten macht die letzte Buchung rückgängig.
- **Ergebnis** – Tabelle mit Bar, PayPal und Gesamt pro Artikel plus Summen, Export als **PDF** oder CSV und Zurücksetzen.

## Artikel
- „Artikel bearbeiten“: anlegen, umbenennen, löschen und Zählerstände direkt korrigieren
- „Import“: Excel (.xlsx/.xls), CSV oder aus Excel kopierte Zellen.
  Vorlage: [`artikel-vorlage.xlsx`](artikel-vorlage.xlsx) – eine Spalte **Artikel** (ohne Überschrift wird Spalte A genommen).
  Ein früherer Export mit den Spalten Bar/PayPal übernimmt auch die Zählerstände.
  Für den Excel-Import (SheetJS) und den PDF-Export (jsPDF) werden beim ersten Gebrauch Bibliotheken von cdnjs geladen (Internet nötig).

## Benutzung
`index.html` im Browser öffnen – keine Installation, kein Server nötig. Die Daten werden im Browser (localStorage) gespeichert.
Mit GitHub Pages (Settings → Pages → Branch `main`) ist die App direkt auf dem Handy erreichbar.
