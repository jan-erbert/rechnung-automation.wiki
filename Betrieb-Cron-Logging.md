# Betrieb, Cron & Logging

Diese Seite beschreibt den Betrieb des Tools auf einem Server oder in automatisierten Abläufen.

---

## Logging

Logging wird über `config/settings.yaml` gesteuert:

```yaml
logging:
  enabled: true
  directory: logs
  level: INFO
```

Wenn Logging aktiv ist, erzeugt jeder Rechnungslauf eine Datei:

```text
logs/rechnung-YYYYMMDD-HHMMSS.log
```

Der Ordner `logs/` wird nicht versioniert.

Logging deaktivieren:

```yaml
logging:
  enabled: false
  directory: logs
  level: INFO
```

---

## Nicht-interaktiver Lauf

Für Cronjobs und Serverbetrieb gibt es:

```bash
./rechnung_cron.sh
```

Das Skript startet:

```bash
.venv/bin/python src/main.py --non-interactive
```

Der nicht-interaktive Modus stellt sicher, dass der Lauf nicht auf Eingaben wartet.

Wichtige Unterschiede:

- bei fehlenden Stunden wird `0` angenommen
- beendete oder einmalige Kunden werden nicht interaktiv aus `data/daten.json` entfernt
- fehlerhafte Verlaufsdateien führen zu einem klaren Abbruch statt zu einem Rückfragedialog

---

## Beispiel-Cronjob

Monatlicher Lauf am ersten Tag um 08:00 Uhr:

```cron
0 8 1 * * cd /pfad/rechnung-automation && ./rechnung_cron.sh
```

Der Python-Prozess schreibt seine Logdatei selbst. Eine zusätzliche Umleitung ist normalerweise nicht nötig.

Optional kann die Cron-Ausgabe trotzdem separat abgelegt werden:

```cron
0 8 1 * * cd /pfad/rechnung-automation && ./rechnung_cron.sh >> logs/cron-output.log 2>&1
```

---

## Empfehlung für Serverbetrieb

- Vor dem ersten Cronlauf `python tools/check_setup.py` ausführen.
- Den ersten produktionsnahen Lauf manuell testen.
- Sicherstellen, dass `.env` und `data/` auf dem Server vorhanden sind.
- SMTP-Zugangsdaten und Archivpfade prüfen.
- Regelmäßig prüfen, ob `logs/` wächst und ggf. eigene Logrotation einrichten.

---

Weiter zu [Mailversand & BCC](./Mailversand).
