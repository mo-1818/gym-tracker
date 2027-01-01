# Gymbalaia

Web-App (PWA) zum Tracken von Gym-Trainings. Läuft offline auf dem Handy, Daten liegen lokal im Browser.

Früher «GymLog». Interne Namen (Speicher-Schlüssel `gymlog.v1`, Repository `gym-tracker`) bleiben gleich, weil die Daten daran hängen.

App: https://mo-1818.github.io/gym-tracker/

## Regeln

- **Dieses Repository ist öffentlich.** Hierher kommt nur allgemeiner App-Code. Keine Trainingspläne, Gewichte, Gesundheitshinweise, Trainingsdaten, Backups, Pfade oder Links auf private Dokumente, auch nicht in Commit-Nachrichten.
- Trainingspläne stehen im privaten Google Sheet (Blatt «Plan») und kommen per Sync in die App.
- Die Adresse der App nicht ändern: Die Trainingsdaten hängen an der Webadresse.
- Vor grösseren Updates in der App ein Backup exportieren.

## Dateien

- `index.html`: die ganze App (HTML, CSS, JavaScript)
- `manifest.webmanifest`: Name, Icon und Farben für die Installation
- `sw.js`: Offline-Betrieb und Updates
- `icon-192.png`, `icon-512.png`: App-Icon
