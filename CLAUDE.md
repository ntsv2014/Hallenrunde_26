# NTSV 7. D · Hallenmeisterschaft 2026/27

Öffentliche Übersicht (GitHub Pages): https://ntsv2014.github.io/Hallenrunde_26/

- Alle Daten stehen in `index.html` (Konstanten `MATCHES`, `TABLES`, `SPIELTAGE`, `TURNIERBEGINN`, `DATA_STAND`).
- **Nach jeder Datenänderung** die Kalenderdateien neu erzeugen und mit committen:
  `node tools/mkics.js` (schreibt `cal/*.ics`).
- Zweitfassung auf claude.ai (Artifact-Slug `9a1dfc62-ddfb-4b81-8f0d-bcbb4ffa609f`, öffentlich geteilt) mit denselben Datenänderungen per `edit_version` aktuell halten.
- Keine personenbezogenen Daten (Spielernamen, Zu-/Absagen) veröffentlichen.
- „Alstertal-Langenhorn“ immer als „SCALA“, „Eintracht“ als „Eintr.“.
- Tabellen/Ergebnisse kommen automatisch per GitHub-Workflow `fussball.de abrufen` (`tools/fetch_fd.py`, Start über den Button auf der Info-Seite mit Schlüssel, inkl. Ansetzungs-Abgleich). Tabellenkopf: `spieltag`, `played`/`total` (Live-Stand, null = komplett). „SV Groß Borstel“ als „SV Gr. Borstel“, „Nordlichter im NSV“ als „Nordlichter i. NSV“.
- Neue/geänderte Ansetzungen: täglicher Workflow `Ansetzungen prüfen` (`tools/ansetzungen.py`) übernimmt Spiele in `MATCHES`, legt neue Turniertage in `SPIELTAGE` mit der Halle von fussball.de an (`quelle:"fd"`, Treffzeit/Ende `null`) und schreibt Hinweise (Treffzeit/Ende fehlen, abweichende Halle) nach `checks/ansetzungen.md`. Beim Abgleich mit SpielerPlus Treffzeit/Ende/Ort/Fahrt ergänzen und `quelle:"fd"` entfernen – SpielerPlus hat Vorrang: weicht fussball.de danach ab, schreibt das Skript `fd_halle`/`fd_adresse` dazu; der Admin sieht am Ort ein ⚠, kann per Klick beide Hallen vergleichen und eine festlegen (`saveVenue`; SpielerPlus behalten → `fd_ok`, wird nicht erneut markiert). Reine Schreibvarianten (13/15 vs. 13-15, Eingang-Zusatz) gelten nicht als Abweichung.
- Admin (nur mit GitHub-Token im localStorage, `#eingabe`/`#abmelden`): Ergebnisse eintragen (leere Felder), Abruf-Button. Handeinträge zählen per `liveTb()` in Tabelle und x/y; `fd:true` = Ergebnis von fussball.de, gesperrt und bereits in `TABLES`.
- Größere Umbauten erst nur für den Nutzer sichtbar schalten (Schalter `BETA`, z. B. an Admin-Schlüssel koppeln), nach Freigabe für alle.
- Darstellung vor dem Abschluss mit Headless-Chrome prüfen (Handy- und Desktop-Breite). Senkrechte Zentrierung: `text-box: trim-both cap alphabetic`; bei `overflow` zusätzlich `overflow:clip; overflow-clip-margin`.
- Ausführliche Übergabe: Projektdatei „NTSV-7D-Hallenrunde-Uebergabe.md“ (claude.ai-Projekt „Alltagshelfer“).
