# Datenbank-Update

Bei Updates der Anwendung können **Datenbank-Migrationen** nötig sein (neue Tabellen, Spalten oder Indizes).

## Über die Weboberfläche

1. Im Menü **„Einstellungen“** → **„Datenbank Update“** (oder direkt `migrations.php`) aufrufen.
2. Die Seite zeigt an, welche Migrationen ausstehen.
3. **„Migrationen ausführen“** (bzw. vergleichbare Schaltfläche) startet die ausstehenden Migrationen.

Die Migrationen liegen im Ordner `migrations/` (z. B. `001_create_schema_migrations_table.php`). Sie werden in Reihenfolge ausgeführt; bereits ausgeführte werden nicht erneut ausgeführt.

## Hinweise

- Vor dem Ausführen von Migrationen sollte ein **Backup** der Datenbank (`db/*.sqlite`) erstellt werden.
- Schreibrechte auf das Datenbankverzeichnis und die Datenbankdatei sind erforderlich.
