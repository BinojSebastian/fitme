# Fit-Me

Persönliche Web-App für 12 Minuten Morgentraining: Muskeln, Fitness und ein beweglicher Nacken. **Version 3.0.0** vom 25. Dezember 2026.

## Dateien

| Datei | Inhalt |
| --- | --- |
| `index.html` | Gesamte App: Oberfläche, Logik, Übungen, Programme, Tipps, Töne, Figuren, Diagramme |
| `sw.js` | Service Worker für Offline-Betrieb und automatische Updates |
| `manifest.json` | App-Name, Icons, Vollbildmodus, Farben |
| `icon-180.png`, `icon-512.png` | App-Icons |
| `README.md` | Diese Anleitung (optional) |

## Neu in Version 3.0.0

1. **Drei Schwerpunkte mit Wochenmix:** Muskelaufbau & Fettverbrennung, Nacken & Haltung, Allgemeine Fitness. Die App mischt daraus fünf Einheiten pro Woche aus Kraft A, Kraft B, Fitness und Nacken.
2. **Fester Takt:** jede Einheit 11:45 Minuten – 60 s Warm-up, 10 Sätze zu 40 s mit 20 s Pause, 40 s Dehnen.
3. **Kraft in Stufen:** Übungen bleiben gleich. Erst steigen die Wiederholungen, dann schlägt die App die nächste Stufe vor.
4. **Wiederholungen und Rekorde:** Eingabe in der Pause, Liegestütz-Rekordsatz in Woche 1, 4, 8 und 12.
5. **„Satz fertig“:** Die Restzeit wandert in die Pause, die Gesamtdauer bleibt gleich.
6. **Arm-Check** vor jeder Einheit mit Ersatzübungen im Schonmodus.
7. **Hilfsmittel optional:** Kurzhanteln und leichte Gewichte erst in hohen Stufen und nur, wenn sie in den Einstellungen aktiviert sind. „Du brauchst: …“ steht vor dem Start.
8. **13 neue Übungen** mit Figur, zum Beispiel Split-Kniebeuge, enger Liegestütz und einarmiges Rudern.
9. **Verlauf „Kraft“** mit Kurve, Sätzen pro Muskelgruppe und Rekordliste. Der Kalender zeigt K, N oder F.

Einheiten, Bewertungen, Serie, Profile und Backups aus 1.x und 2.0 bleiben erhalten. Das neue Programm startet bei Woche 1. Der alte Datenstand wird beim ersten Start zusätzlich auf dem Gerät gesichert.

## Update auf GitHub Pages

1. Zur Sicherheit in der App **Einstellungen › Als JSON speichern**.
2. Im Repository `fitme` **Add file › Upload files**, `index.html` und `sw.js` hineinziehen (gleiche Namen werden ersetzt), **Commit changes**.
3. Nach 1–2 Minuten `https://binojsebastian.github.io/fitme/` einmal mit Internet öffnen. Die App lädt sich selbst neu.

## Auf iPhone und iPad installieren

1. Den Link in **Safari** öffnen.
2. **Teilen › Zum Home-Bildschirm**, „Als Web-App öffnen“ eingeschaltet lassen, **Hinzufügen**.
3. Einmal mit Internet öffnen. Danach funktioniert die App offline.

Daten liegen nur auf dem jeweiligen Gerät. Zum Übertragen: **Als JSON speichern** und auf dem anderen Gerät **Backup einspielen**.

## Inhalte ändern

In `index.html` stehen die Daten getrennt von der Logik:

- `FM.EX` – Übungen mit Hinweisen und Tempo
- `FM.LEITER` – Stufen und Zielbereiche für Kraft A und B
- `FM.BLOECKE` – Übungen für Fitness und Nacken je 4-Wochen-Block
- `FM.SCHWERPUNKTE` – Wochenmix je Schwerpunkt
- `FM.SCHON` – Ersatzübungen im Schonmodus (vorsichtige Auswahl, keine Leitlinie)
- `FM.SATZ_SEK`, `FM.PAUSE_SEK`, `FM.DEHNEN_SEK` – Zeiten

## Geprüft

- Rund 7.000 automatische Prüfungen: Wochenmix und Dauer aller Einheiten über 12 Wochen und alle Schwerpunkte, Schonmodus, Stufen, Rekorde, Umstieg von 2.0, Backup.
- Browser-Tests in iPhone- und iPad-Größe: komplette Einheit, Eingabe, Pause im Hintergrund, Abbruch, Tausch, Hanteln, Offline-Start und automatisches Update von 2.0 auf 3.0.
- Nur auf echten Geräten prüfbar: Töne, Bildschirm-Wachhalten und der Start vom Home-Bildschirm unter iOS.
