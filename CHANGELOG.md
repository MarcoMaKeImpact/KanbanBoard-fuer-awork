# Änderungen

Format angelehnt an [Keep a Changelog](https://keepachangelog.com/de/1.1.0/).

## Unveröffentlicht

## [0.1.0] – 2026-12-09 (Beta)

Erste öffentliche Version.

### Funktionen
- Projektübergreifendes Board mit den Spalten To do, In Bearbeitung, Blockiert, Fertig
- Statuswechsel per Drag & Drop, auch bei langen Listen: Die Zielspalte ergibt sich aus der waagerechten Position, am Mauszeiger steht das Ziel (z. B. „→ Fertig“)
- Aufgaben direkt bearbeiten („Details bearbeiten“): Name, Fälligkeit (Datumswähler), Priorität, Beschriftungen und Zuweisung
- Beschriftungen auf den Karten, die Suche findet auch Beschriftungen
- Stern ★ vor Aufgaben mit Priorität
- Filter nach Person und Projekt, Textsuche
- Farbmarkierung nach Fälligkeit (überfällig, heute, 5 Tage, erledigt)
- Detail-Fenster mit Beschreibung, Checkliste, Zeiten und Link „In awork öffnen“
- Design Hell / Dunkel / Auto
- Automatische Aktualisierung alle 3 Minuten
- Optionaler lokaler CORS-Proxy (`tools/proxy.py`)
- Schritt-für-Schritt-Anleitung zum Anlegen von API-Client und API-Key (`docs/api-client-einrichten.md`)

### Hinweis
- Zum Bearbeiten braucht der API-Key im Bereich *Arbeit* „Lesen und bearbeiten“. Mit reinen Leserechten zeigt das Board weiterhin alles an, Speichern schlägt dann fehl.

## Geplant

- Fehlenden Status „Blockiert“ in einem Projekt erkennen und anbieten, ihn anzulegen
- Feldnamen (Checkliste, Zuweisungen, Kommentare, erfasste Zeit) gegen weitere Workspaces prüfen
- JS und CSS optional aus der HTML-Datei lösen, ohne den Ein-Datei-Download aufzugeben
- Automatisierte Oberflächentests mit simulierter API
