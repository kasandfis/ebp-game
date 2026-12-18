# Weihnachts-Rangliste

Die Weihnachtsausgabe von «Ring frei.» nutzt dieselbe SharePoint-Liste `Ring frei Rangliste` und denselben Flow wie bisher. Zur Saison wird die Liste geleert; danach beginnen alle bei null.

## Neue Saison starten
1. Optional als Andenken: in der Liste **Exportieren → In CSV exportieren**.
2. Alle Zeilen markieren (Häkchen oben links in der Liste) → **Löschen**.

Mehr braucht es nicht. Flow und Adresse bleiben, wie sie sind.

## Was das Spiel dazu tut
- Jeder Eintrag der Weihnachtsausgabe trägt im Ausbaustand den Vorsatz `Weihnacht · `, und die Weihnachts-Rangliste zeigt nur solche Zeilen (ohne den Vorsatz). Alte Zeilen, die noch nicht gelöscht sind, erscheinen also nicht. Einstellung: `boardTag` in `src/config.js`.
- Solange alte Zeilen in der Liste stehen, speichert der Flow einen Weihnachtswert nur, wenn er den alten Bestwert dieses Kürzels übertrifft. Nach dem Leeren entfällt das.
- Die persönliche Bestleistung der Weihnachtsausgabe liegt im Browser getrennt von der normalen.
- Gezählte Partien (`Ring frei Partien`) tragen das Feld `"ed":"xmas"`.

## Nach der Saison
GitHub Pages wieder auf den Branch `main` stellen. Die Zeilen mit `Weihnacht · ` im Ausbaustand bei Bedarf löschen, damit die normale Rangliste wieder leer startet.
