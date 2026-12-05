# GymLog

Private Web-App (PWA) zum Tracken von Gym-Trainings. Läuft offline auf dem Handy, Daten liegen lokal im Browser.

## Wo was liegt

| Was | Ort |
|---|---|
| Arbeitskopie (Quelle) | `C:\Users\manue\Projekte\gym-tracker` |
| GitHub-Repository (massgebliche Version) | https://github.com/mo-1818/gym-tracker |
| App online (GitHub Pages) | https://mo-1818.github.io/gym-tracker/ |
| Projektdoku und Zweitkopie | Ordner «Gym Tracker» im privaten Google-Konto (`GymLog_Projektinfo.md`, `01_App`, `02_Backups`, `03_Ideen`) |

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
- Geplant: Synchronisierung mit Google Sheet (nach zwei Wochen Testbetrieb)
