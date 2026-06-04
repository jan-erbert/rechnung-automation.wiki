# Fehlerbehandlung

Das Projekt prüft typische Fehlerquellen an mehreren Stellen: vor dem Lauf mit `tools/check_setup.py` und während der Rechnungsgenerierung über Validierungen und Logging.

---

## Setup-Check

Vor produktiven Läufen empfohlen:

```bash
python tools/check_setup.py
```

Der Check prüft unter anderem:

- `.env` vorhanden und Pflichtkeys gesetzt
- `MAIL_PORT` numerisch
- `config/settings.yaml` gültig
- PDF-Engine korrekt konfiguriert
- WeasyPrint importierbar
- `data/konfiguration.json` strukturell vollständig
- `data/daten.json` gültig und als Liste aufgebaut
- Templates vorhanden
- Archivpfade als Warnung, falls sie noch nicht existieren

Der Check gibt keine `.env`-Werte und keine Kundendaten aus.

---

## Laufzeitfehler

Während eines Rechnungslaufs werden relevante Ereignisse geloggt. Bei aktivem Logging steht die Logdatei unter:

```text
logs/rechnung-YYYYMMDD-HHMMSS.log
```

Typische Fehlerquellen:

| Fehlerursache | Wirkung |
| --- | --- |
| fehlende `.env` | Mailkonfiguration kann nicht geladen werden |
| ungültiger SMTP-Port | Abbruch beim Laden der Mailkonfiguration |
| fehlende Pflichtfelder in `konfiguration.json` | fehlerhafte oder unvollständige Rechnungsdaten |
| ungültiges JSON in `daten.json` oder Verlauf | Abbruch oder Rückfragedialog im interaktiven Modus |
| fehlende Stundenlisten | Rückfrage im interaktiven Modus, 0 Stunden im Cronmodus |
| SMTP-Fehler | Versand schlägt fehl und wird geloggt |
| Archivpfad nicht schreibbar | Archivierung schlägt fehl und wird geloggt |

---

## Interaktiver Modus

Der normale Start kann bei bestimmten Problemen Rückfragen stellen, z. B. bei defekten Verlaufsdateien oder fehlenden Stunden.

Start:

```bash
python src/main.py
```

oder über das passende Startskript.

---

## Nicht-interaktiver Modus

Der Cronmodus wartet nie auf Eingaben:

```bash
./rechnung_cron.sh
```

Wenn ein Problem nicht automatisch lösbar ist, wird der Lauf mit Fehlermeldung beendet. Das ist für Serverbetrieb gewollt.

---

Weiter zu [Lizenz & Mitwirkende](./Lizenz-&-Mitwirkende).
