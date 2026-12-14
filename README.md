# Shelly-Skript-Scanner (Test)

Experimentelle Seite: sucht Shellys (Gen2 und neuer) im eigenen Heimnetz, zeigt ihre Skripte und vergleicht
Skripte von [datenerfassung-ortsnetz-auslastung](https://github.com/thomaslehmann1234/datenerfassung-ortsnetz-auslastung)
mit dem Stand im Repo. Liest nur, ändert nichts.

Seite: https://florianutz.github.io/shelly-scanner-test/

## Bedienung

1. Netz eintragen (die ersten drei Zahlen der IP-Adressen, z. B. `192.168.178`) und „Shellys suchen“ klicken.
2. Netz unbekannt? „Lokales Netz ermitteln“ sucht den Router. Das Ergebnis lässt sich kopieren oder übernehmen.

Der Browser fragt ggf. nach Zugriff auf das lokale Netzwerk. Sperrt er ihn auf der HTTPS-Seite, die Seite
herunterladen und als Datei öffnen. Geräte mit Passwort werden nicht gelesen.

## Grenzen

- Die Netzsuche prüft nur `192.168.x`; `10.x` und `172.16`–`172.31` von Hand eintragen.
- Höchstens 4 Netze je Durchlauf.
