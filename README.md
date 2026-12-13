# Jetzt läuft – TizenBrew-Modul

Vollbild-Anzeige „Jetzt läuft“ für den Samsung-Fernseher. Das Modul leitet nur auf die Seite weiter, die in Home Assistant liegt:

`http://192.168.178.xxx:8123/local/tv-nowplaying/index.html`

Wenn sich die Adresse von Home Assistant ändert, die Variable `TARGET` in `app/index.html` anpassen.

## Installation am Fernseher
TizenBrew öffnen → Module hinzufügen → `ulilaun/tv-nowplaying`

## Nützliche Adressen der Seite
- `…/index.html?setup=1` – Einrichtung erneut öffnen (Token, Player)
- `…/index.html?reset=1` – gespeicherte Einstellungen löschen
- `…/index.html?demo=1` – Demo ohne Home Assistant
