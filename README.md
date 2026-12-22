# +WLB+ Studio — Version 0.1.1

Eine kleine, mobile-freundliche Künstler-App für +WLB+. Sie ist bewusst kein Musikproduktionsprogramm und keine große Verwaltungssoftware.

## Inhalt

- Direkter Zugang zur offiziellen Website, zum Spotify-Künstlerprofil und zum YouTube-Kanal.
- Spotify-Player wird erst nach einem Klick geladen.
- Ausgewählte YouTube-Titel und Link zum offiziellen Kanal.
- Kurzer Überblick über den beschriebenen kreativen Ablauf: Text, Gitarre, DAW und KI als Werkzeug.
- Lokales Songideen-Notizfeld.
- PWA-Grundausstattung mit App-Manifest und Offline-Cache.
- Eigenes +WLB+-App-Symbol mit Gitarre und roter Audio-Waveform.

## Root-Struktur

`index.html` liegt direkt im Repository-Hauptverzeichnis. Auch `styles.css`, `app.js`, `manifest.json`, `sw.js`, `icons/` und `.github/workflows/` liegen direkt an den vorgesehenen Root-Pfaden. Es gibt keinen zusätzlichen Projekt-Unterordner.

## GitHub Pages

Repository: https://github.com/walub31/WLB-Studio

Unter Settings → Pages → Build and deployment → Source einmalig GitHub Actions auswählen, falls noch nicht gesetzt. Danach veröffentlicht `.github/workflows/deploy.yml` automatisch bei Pushes auf `main`.

Erwartete App-Adresse: https://walub31.github.io/WLB-Studio/

## Hinweise

- Spotify und YouTube sind externe Dienste.
- Der Spotify-Player wird erst nach bewusster Betätigung geladen.
- Notizen werden nur lokal auf diesem Gerät gespeichert und nicht synchronisiert.
- Die App ist statisch und benötigt keine Zugangsdaten, API-Schlüssel oder ein Backend.
- Künstlerfotos sowie Album- und Videografiken werden von https://wlb-music.com geladen.

## Versionshistorie

### 0.1.1 — Neues +WLB+-Branding
- App-Name vereinheitlicht.
- Neues App-Symbol und passende PWA-Icon-Größen integriert.
- Cache-Version aktualisiert.

### 0.1.0 — Erste Basisversion
- +WLB+ Startseite im dunklen Studio-Look.
- Spotify-Künstlerprofil und zustimmungsbasierter Player.
- Ausgewählte YouTube-Titel und offizieller Kanal.
- Kreativer Studio-Bereich und lokale Songideen-Notiz.
- PWA-Manifest, Offline-Grundcache und GitHub-Pages-Workflow.
