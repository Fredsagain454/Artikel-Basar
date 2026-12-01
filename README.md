# Artikel-Basar – Verkaufszähler

Kleine Web-App zum Zählen verkaufter Artikel, getrennt nach **Bar** und **PayPal**.

## Funktionen
- Pro Artikel zwei große Zähltasten (Bar +1 / PayPal +1) mit „− 1“ zum Korrigieren
- Summen für Bar, PayPal und gesamt – mit Umsatz, wenn ein Preis hinterlegt ist
- Artikel anlegen, umbenennen, Preis ändern, löschen
- Rückgängig für die letzten Buchungen
- Import von Artikeln aus Excel (.xlsx/.xls), CSV oder direkt aus Excel kopierten Zellen
- Export als CSV (Semikolon, öffnet direkt in Excel)
- Zähler zurücksetzen (Artikel bleiben erhalten)

## Benutzung
`index.html` im Browser öffnen – keine Installation, kein Server nötig.
Die Daten werden im Browser (localStorage) gespeichert.

Tipp: Mit GitHub Pages (Settings → Pages → Branch `main`) ist die App direkt im Browser und auf dem Handy erreichbar.

## Artikel importieren
Vorlage: [`artikel-vorlage.xlsx`](artikel-vorlage.xlsx) – Spalte **Artikel**, Spalte **Preis** (optional).
Ohne Überschrift gilt Spalte A = Artikel, Spalte B = Preis. Ein früherer Export mit den Spalten Bar/PayPal übernimmt auch die Zählerstände.
Beim Import wählst du „Zu bestehenden hinzufügen“ (gleichnamige Artikel bekommen den neuen Preis) oder „Alle Artikel ersetzen“.
Zum Lesen von Excel-Dateien wird beim ersten Import die Bibliothek SheetJS von cdnjs geladen (Internet nötig).
