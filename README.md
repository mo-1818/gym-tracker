# Gymbalaia

Früher «GymLog». Interne Namen (Speicher-Schlüssel `gymlog.v1`, Repository `gym-tracker`) bleiben bewusst gleich, weil die Daten daran hängen.

Private Web-App (PWA) zum Tracken von Gym-Trainings. Läuft offline auf dem Handy, Daten liegen lokal im Browser.

## Wo was liegt

| Was | Ort |
|---|---|
| Arbeitskopien (Quelle) | `C:\Users\manue\Projekte\gym-tracker` und `C:\Users\MYI-IDP5\Projekte\gym-tracker`, vor dem Arbeiten immer `git pull` |
| GitHub-Repository (massgebliche Version) | https://github.com/mo-1818/gym-tracker |
| App online (GitHub Pages) | https://mo-1818.github.io/gym-tracker/ |
| Projektdoku und Zweitkopie | Ordner «Gymbalaia» im privaten Google-Konto, bis 20.12.2026 «Gym Tracker» (Google Doc «Gymbalaia Projektinfo», `01_App`, `02_Backups`, `03_Ideen`) |

## Regeln

- Ins Repository kommen nur die App-Dateien. Keine Backups, keine Trainingsdaten (siehe `.gitignore`).
- Die Adresse der App nicht ändern: Die Trainingsdaten hängen an der Webadresse.
- Vor grösseren Updates in der App ein Backup exportieren.

## Dateien

- `index.html`: die ganze App (HTML, CSS, JavaScript)
- `manifest.webmanifest`: Name, Icon und Farben für die Installation
- `sw.js`: Offline-Betrieb und Updates
- `icon-192.png`, `icon-512.png`: App-Icon

## Stand

- 05.12.2026: Version 1 (Training frei erfassen, eigene Übungen mit Einstellungen, Checkliste Muskelpartien, Fortschritt, Backup, Ideen, Training nachträglich bearbeiten)
- 19.12.2026: Version 2, Name Gymbalaia. Gewicht total oder pro Seite, Übungen links/rechts einzeln (`reps` = links, `repsR` = rechts), Pausentimer 90 s mit Benachrichtigung (Versuch), Sätze pro Muskelpartie (Grafik und Checkliste, Tage einstellbar), Ideen bearbeiten, Knopf «Zurück zur Übersicht»
- 20.12.2026: Version 3. Übungsansicht kompakt ohne Scrollen, Sätze von heute mit Haken, Sync mit Google Sheet (Apps Script im Sheet «Gymbalaia Daten», Code im Drive-Ordner als `Gymbalaia_Sync_AppsScript.txt`; nur ergänzen, neuere Fassung gewinnt; Adresse und Schlüssel nur auf dem Handy)
