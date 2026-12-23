# Changelog

## 0.5.0 — 23.12.2026
- Installationshilfe und Update-Verwaltung direkt in der Übersicht ergänzt.
- Update-Prüfung beim Start, bei Rückkehr in die App, manuell und im 30-Minuten-Intervall.
- Neue Service-Worker-Version bleibt zunächst wartend und wird erst nach Bestätigung aktiviert.
- App-Shell-Caching und Offline-Fallback für Navigation verbessert.
- PWA-Manifest mit App-Metadaten und zusätzlichem skalierbarem Symbol erweitert.
- Sichtbare App-Version und Cache auf 0.5.0 aktualisiert.
- Bestehende localStorage-Schlüssel und Datenstruktur unverändert; kein Löschen von Songs, Ideen oder Equipment.


## 0.4.0 — 23.12.2026
- WLB-Designsprache in Schwarz, Weiß und markantem Rot umgesetzt.
- Originales WLB-App-Symbol wieder in die App-Kopfzeile integriert.
- Dashboard-Karten, Navigation, Statusflächen und Aktionen optisch vereinheitlicht.
- Organizer-Funktionen und bestehende lokale Speicherstruktur beibehalten.
- Versionsnummer und PWA-Cache auf 0.4.0 aktualisiert.


## 0.3.0 — 23.12.2026
- Eigenständige Organizer-Optik eingeführt: neutrales Graphit-/Petrol-Farbsystem statt Künstler-Website-Anmutung.
- Website-Logo aus der App-Kopfzeile entfernt; neutrale App-Kennzeichnung und funktionale Studio-Navigation.
- Übersicht, Songs, Ideen und Equipment bleiben die zentralen Arbeitsbereiche.
- Versionsnummer und PWA-Cache auf 0.3.0 aktualisiert.


## 0.2.1 — 23.12.2026
- Repository-Verzeichnis geprüft; keine ungenutzten Dateien gefunden, die gefahrlos entfernt werden können.
- Versionsnummer in App und PWA-Manifest auf 0.2.1 erhöht.
- Service Worker lädt Seitenaufrufe online zuerst frisch und fällt offline auf den Cache zurück.
- Cache-Bereinigung auf eigene Organizer-Caches begrenzt, damit fremde Caches nicht gelöscht werden.
- Bestehende localStorage-Daten und Songnotiz-Migration unverändert gelassen.

## 0.2.0 — 23.12.2026
- Künstler-Website-Darstellung vollständig aus der App entfernt.
- Schlichte Organizer-App mit Übersicht, Songprojekten, Ideenbuch und Equipment-Liste erstellt.
- Projekte können angelegt, im Status geändert und gelöscht werden.
- Songideen können gespeichert und gelöscht werden.
- Equipment kann nach Kategorien erfasst und gelöscht werden.
- Einträge werden lokal auf dem Gerät gespeichert; keine Anmeldung und keine Cloud.
- Website, Spotify und YouTube bleiben kleine externe Schnelllinks.
- PWA-Manifest und Offline-Cache auf 0.2.0 aktualisiert.
- Doppelte Deploy-Automation entfernt; GitHub Pages nutzt den aktiven Repository-Deploy für `main`.

## 0.1.2 — 23.12.2026
- Vom Nutzer ausgewähltes Originalmotiv als +WLB+-App-Symbol übernommen.

## 0.1.1 — 23.12.2026
- +WLB+-Branding und PWA-App-Symbol integriert.

## 0.1.0 — Erste Basisversion
- Erste App-Grundlage mit Links zu Musik und lokaler Notizfunktion.
