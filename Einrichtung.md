# Einrichtung

Die Erstkonfiguration erfolgt über die **Setup-Seite**, die automatisch angezeigt wird, wenn noch keine Konfiguration existiert.

## Voraussetzungen

- PHP 7.4 oder höher
- SQLite3 (PDO, PDO_SQLITE)
- Webserver (Apache, Nginx, etc.)
- Schreibrechte für `config/`, `db/`, `logs/`, `tmp/exports/`, `uploads/logos/`

## Setup durchführen

1. Öffne die Anwendung im Browser (z. B. `http://localhost/drone-mission-mapper/` oder deine Domain).
2. Du wirst zum Setup weitergeleitet.
3. Fülle das Formular aus:
   - **Anwendungsname** – z. B. „Drohnen-Missions-Mapper“
   - **Passwort** – Login-Passwort für die Anwendung
   - **Datenbankpfad** – optional; Standard: `db/mission-mapper-database.sqlite`
   - **Standard-Kartenposition** – Breitengrad, Längengrad, Zoom-Level (z. B. 51.0, 10.0, 6)
   - **Zeitzone** – z. B. `Europe/Berlin`
4. Speichere die Konfiguration.

Nach dem Setup wird die **Login-Seite** angezeigt. Siehe [Anmeldung (Login)](Anmeldung-Login).

## Berechtigungen (Linux/Unix)

```bash
chmod -R 755 .
# Schreibrechte für Verzeichnisse, die die App anlegt/benutzt:
mkdir -p db logs tmp/exports uploads/logos config
chmod -R 777 db logs tmp config
chmod -R 777 uploads
```

Die Datei `config/config.php` wird beim Setup erstellt und enthält die gespeicherten Einstellungen.
