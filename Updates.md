# Updates

Die Anwendung prüft automatisch auf **verfügbare Updates** (z. B. über GitHub Releases) und kann im Header eine Benachrichtigung anzeigen.

## Update-Tool (Admin)

- Über **„Einstellungen“** → **„Update Tool“** (nur für angemeldete Admins) kann das integrierte Update-Tool geöffnet werden.
- Dort siehst du die aktuelle Version und verfügbare Releases und kannst ein Update durchführen (sofern vom Update-Mechanismus unterstützt).

## Manuelles Update

1. **Backup** von Datenbank (`db/`), `config/config.php` und ggf. `uploads/` anlegen.
2. Neue Dateien aus dem [Repository](https://github.com/denni95112/drone-mission-mapper) (Release oder main) überschreiben – **ohne** `config/config.php` zu überschreiben.
3. [Datenbank-Update](Datenbank-Update) ausführen, falls angegeben.
4. Anwendung im Browser testen.

Versionsnummer und Changelog findest du in der Anwendung unter **Über** bzw. **Changelog**.
