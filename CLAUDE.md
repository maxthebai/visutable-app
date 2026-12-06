# VisuTable-App – Hinweise für Claude

Web-App (PWA) der Schülerfirma **Dispektrum** am Robert-Bosch-Gymnasium Langenau: Dokumentenkamera für den VisuTable, optimiert für den Beamer. Live unter https://visu.infra-max.de (GitHub Pages, Deploy über `.github/workflows/pages.yml` bei jedem Push auf `main`).

## Aufbau
- `index.html`, `style.css`, `app.js` – die ganze App, reines HTML/CSS/JavaScript ohne Build-Schritt und ohne Abhängigkeiten
- `sw.js` – Offline-Cache, `manifest.webmanifest` – PWA, `impressum.html`, `logo.png`, `icons/`
- `CNAME` – eigene Domain, nicht ändern

## Regeln
- Oberfläche, Texte, Kommentare und Commit-Nachrichten auf **Deutsch**
- Keine Frameworks, keine npm-Pakete, kein Build – die App muss als statische Dateien laufen
- Dispektrum-Stil beibehalten: Gelb `#F8B933`, Blau `#3786D4`, dunkle Oberfläche, Logo
- Bedienung muss am iPad (Touch, Safari) **und** mit Maus/Tastatur funktionieren; große Bedienelemente für den Beamer
- Wenn Dateien geändert werden: in `sw.js` die Versionsnummer von `CACHE` erhöhen, damit installierte Apps das Update bekommen
- Keine Daten an Server senden; alles bleibt lokal im Browser (siehe Datenschutz im Impressum)
- `impressum.html` und `CNAME` nur ändern, wenn das Issue es ausdrücklich verlangt
- In Commits, Pull Requests und Code **keine Namen von Personen** (z. B. Lehrkräfte) nennen – neutral formulieren, z. B. „auf Feedback“
- Größere Änderungen als Pull Request vorschlagen und kurz beschreiben, was sich für Nutzer ändert

## Issues aufteilen (Sub-Issues)
- Wenn ein Issue aufgeteilt werden soll: für jede Teilaufgabe mit `gh issue create` ein eigenes Issue anlegen (klarer Titel, kurze Beschreibung, passende vorhandene Labels)
- Jedes neue Issue als **echtes Sub-Issue** verknüpfen: `gh issue edit <neu> --parent <eltern>` – nicht nur „Teil von #…“ in den Text schreiben
- Falls `--parent` nicht verfügbar ist: `gh api repos/{owner}/{repo}/issues/<eltern>/sub_issues -X POST -F sub_issue_id=$(gh api repos/{owner}/{repo}/issues/<neu> --jq .id)`
- Danach im Eltern-Issue kurz kommentieren, welche Sub-Issues angelegt wurden; keine Teilaufgaben gleich mit umsetzen, außer es wird verlangt
