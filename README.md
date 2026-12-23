# +WLB+ Studio Organizer — Version 0.5.0

## PWA, Installation und Updates (0.5.0)

- Installierbare Progressive Web App mit Manifest, App-Symbol und Standalone-Darstellung.
- Offline-App-Shell: die zuletzt geladene App-Oberfläche bleibt ohne Verbindung verfügbar.
- Update-Prüfung beim App-Start, beim Zurückkehren in die App, manuell und alle 30 Minuten.
- Neue Versionen werden sichtbar angeboten und erst nach Klick installiert.
- Nach Aktivierung des Updates lädt die App neu; lokale Einträge bleiben über Versionswechsel hinweg im Browser-Speicher erhalten.
- iPhone-Hilfe: Safari → Teilen → Zum Home-Bildschirm.


Eine kleine, persönliche Organizer-App für ein Musikstudio. **Keine zweite Künstler-Website und kein Musikproduktionsprogramm.**

## Funktionen

- **Übersicht:** Anzahl der Songprojekte, Ideen und Geräte sowie die letzten Einträge.
- **Songs:** Arbeitstitel, Status und kurze Notizen zu eigenen Musikprojekten.
- **Ideen:** Textzeilen, Melodie-Ideen, Prompts und spontane Einfälle sammeln.
- **Equipment:** Gitarren, Mischpulte und weitere Geräte bei Bedarf eintragen.
- **Externe Schnelllinks:** Die bestehende Website, Spotify und YouTube werden nur verlinkt; ihre Inhalte werden nicht nachgebaut.

## Speicherung und Datenschutz

Alle Einträge werden lokal im Browser auf dem jeweiligen Gerät gespeichert. Es gibt keine Anmeldung, keinen Server und keine automatische Cloud-Synchronisierung. Die Einträge sind daher nicht automatisch auf anderen Geräten verfügbar. Browserdaten sollten nicht gelöscht werden, wenn die Einträge erhalten bleiben sollen.

## Installation

Die App ist als PWA vorbereitet und kann auf einem iPhone über Safari → Teilen → Zum Home-Bildschirm hinzugefügt werden.

## GitHub Pages

Repository: https://github.com/walub31/WLB-Studio

Die Website-Dateien liegen direkt im Repository-Hauptverzeichnis. GitHub Pages veröffentlicht Änderungen am Branch `main` automatisch aus dem Repository-Root.

App: https://walub31.github.io/WLB-Studio/

## Versionshistorie

### 0.5.0 — PWA und Update-System
- Installations- und Update-Bereich direkt in die App integriert.
- Neue Versionen werden geprüft und als Update angeboten; Installation erfolgt auf Nutzeraktion.
- Service Worker mit kontrolliertem Aktivieren, App-Shell-Caching und Offline-Fallback überarbeitet.
- PWA-Manifest um skalierbares App-Symbol und Installationsmetadaten ergänzt.
- Versionsnummern und Cache auf 0.5.0 aktualisiert; lokale Speicherstruktur unverändert.

### 0.4.0 — WLB-Designsprache
- Schwarz-Weiß-Rot als visuelle Basis und WLB-App-Symbol in der Kopfzeile.
- Dashboard und Formulare in einer markanten, hochwertigen Studio-Optik.
- Organizer-Funktionen und lokale Datenstruktur unverändert.

### 0.3.0 — Eigenständiges App-Design
- Neutrale Graphit-/Petrol-Gestaltung ohne Anlehnung an die Künstler-Website.
- Schlichte App-Kopfzeile statt Künstler-Logo im Interface.
- Bestehende Organizer-Funktionen und lokale Datenstruktur beibehalten.

### 0.2.1 — Wartungsupdate
- Verzeichnis geprüft; alle vorhandenen Dateien werden von App oder GitHub Pages benötigt.
- Versionsnummern und PWA-Cache aktualisiert.
- Navigation lädt bei Internetverbindung zuerst die aktuelle App-Version und nutzt offline den gespeicherten Stand.
- Alte Organizer-Caches werden gezielt entfernt; lokale App-Daten bleiben erhalten.


### 0.2.0 — Organizer statt Künstler-Website
- Künstler-Startseite, Albumdarstellung, Video-Kacheln und Studio-Story entfernt.
- Eigenständige Organizer-Oberfläche mit Übersicht, Songs, Ideen und Equipment erstellt.
- Lokale Speicherung der Einträge im Browser integriert.
- Website, Spotify und YouTube auf kleine externe Schnelllinks reduziert.
- PWA-Cache und sichtbare Versionsnummer aktualisiert.

### 0.1.2 — Original-App-Symbol
- Vom Nutzer ausgewähltes +WLB+-Motiv als App-Symbol integriert.

### 0.1.1 — +WLB+-Branding
- App-Name und Branding vereinheitlicht.
