# Cupcake Kingdom – installierbare Web-App

## Installation / Veröffentlichung
Diese Version ist als Progressive Web App (PWA) vorbereitet.

1. Lade den kompletten Inhalt dieses Ordners auf einen Webhoster hoch, der HTTPS anbietet
   (z. B. GitHub Pages, Netlify oder einen eigenen Webserver).
2. Öffne die veröffentlichte HTTPS-Adresse auf dem Handy.
3. Android (Chrome/Edge): Menü öffnen → „App installieren“ oder „Zum Startbildschirm hinzufügen“.
4. iPhone (Safari): Teilen → „Zum Home-Bildschirm“ → „Hinzufügen“.

## Lokal testen
Service Worker funktionieren aus Sicherheitsgründen nicht zuverlässig über `file://`.
Nutze zum Testen einen lokalen Webserver oder veröffentliche den Ordner per HTTPS.

## Hinweise
- Spielstände werden lokal im Browser bzw. App-Webspeicher gespeichert.
- Die Spielmechanik läuft offline, sobald die Dateien einmal geladen wurden.
- Die 3D-Ansicht verwendet Three.js von jsDelivr und benötigt beim ersten Laden eine Internetverbindung.
  Nach erfolgreichem Laden kann der Browser die Bibliothek für Offline-Nutzung zwischenspeichern.
- Dies ist eine installierbare Web-App, noch kein natives Android-APK oder iOS-App-Store-Paket.
