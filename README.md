# Slengine Android

Android-App für [Slesdrafts Slengine](https://slesdrafts.com): Slengine als App plus **schwebendes Fenster über Brawl Stars**.

## Installieren (kostenlos, ohne Play Store)
1. `Slengine.apk` aus dem Release **android-latest** auf dem Handy herunterladen.
2. Öffnen und „Unbekannte Apps installieren“ für den Browser erlauben.
3. In Slengine auf **Schwebendes Fenster** tippen und „Über anderen Apps einblenden“ erlauben.

Neue Versionen lassen sich direkt über die alte installieren (fester Signatur-Schlüssel).

## Stand
- Vollbild-App mit slesdrafts.com
- Schwebendes Fenster: verschiebbar (an der Kopfzeile ziehen), zwei Größen, zur Blase einklappbar
- Noch **keine** automatische Draft-Erkennung vom Bildschirm (kommt als nächster Schritt)

## Build
GitHub Actions (`.github/workflows/build-apk.yml`) baut bei jedem Push. Nur Builds auf `main` aktualisieren das Release `android-latest`.
Der Schlüssel `app/slengine-hobby.jks` ist ein reiner Hobby-Schlüssel für Direktinstallation, nicht für den Play Store.
