# Fehlerbehandlung

Das Skript überprüft:

- Pflichtfelder in den JSON-Dateien
- Format der Beträge und Adressen
- Erreichbarkeit des Mailservers (falls aktiviert)
- Pfad zur Archivierung

## Logging

Bei Fehlern wird eine Meldung in der Konsole ausgegeben. Eine spätere Protokollierung als Datei ist geplant.

## Typische Fehlerquellen

- Fehlende Werte in `konfiguration.json`
- Ungültiger E-Mail-Empfänger
- Kein Zugriff auf Archivpfad
