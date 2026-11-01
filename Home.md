<!-- Quelle: docs/index.md; lokal mit tools/build_wiki.py erzeugt. -->

# Handbuch: Rechnung-Automation

Rechnung-Automation erzeugt Rechnungen aus YAML-Kundenakten, rendert PDFs und
versendet sie per SMTP. CLI, Cron und optionale Windmill-Flows teilen sich die
Python-Anwendungslogik. Windmill und OpenBao sind keine Voraussetzung.

Dieses Handbuch beschreibt **Version 2.0.0**. Änderungen und Hinweise zu Updates
stehen im [Changelog](https://github.com/jan-erbert/rechnung-automation/blob/main/CHANGELOG.md).
Vor dem Wechsel von 1.4.1 die [Umstellung der Kundenkontakte](Kunden) beachten.

## Einrichtung in sinnvoller Reihenfolge

1. [Installation vorbereiten](Installation) und virtuelle Umgebung einrichten.
2. [Absender, SMTP und Design konfigurieren](Konfiguration).
3. [Kunden und Fälligkeiten pflegen](Kunden). Ein aktiver Kunde ohne Verlauf
   kann bereits beim nächsten Lauf fällig sein.
4. Setup prüfen, Dry-Run ansehen und erst danach einen echten
   [Rechnungslauf oder Zeitplan](Betrieb) freigeben.
5. Bei Bedarf [ZUGFeRD](ZUGFeRD) oder [Windmill](Windmill) ergänzen.

## Themen

| Anleitung | Was dort steht |
| --- | --- |
| [Installation](Installation) | Voraussetzungen, Installer, Updates und Migration |
| [Konfiguration](Konfiguration) | Dateien, SMTP, Branding und Vorlagen |
| [Kunden](Kunden) | Anreden, Leistungsarten, Stunden und Änderungen |
| [Betrieb](Betrieb) | Versand, Scheduler, Logs, Fehlerberichte und Sicherungen |
| [ZUGFeRD](ZUGFeRD) | PDF mit eingebetteter XML und lokale Prüfungen |
| [Windmill](Windmill) | Gemeinsame Logik als Flow und Kundenformulare |
| [Entwicklung](Entwicklung) | Tests, Dokumentation und Releaseprozess |

## Quellcode und private Laufdaten

| Verzeichnis | Aufgabe |
| --- | --- |
| `src/`, `templates/`, `integrations/` | Python-Logik, HTML und optionale Adapter |
| `config/settings.yaml` | Versionierte technische Voreinstellungen |
| `sample/` | Öffentliche Vorlagen mit fiktiven Daten |
| `customers/`, `hours/`, `data/` | Private Kunden, Stunden und Versandzustände |
| `config/invoice.yaml`, `config/notifications.yaml`, `.env` | Private Konfiguration |
| `backup/`, `logs/`, konfigurierte Archive | Laufdaten und Sicherungen |
| `docs/`, `mkdocs.yml` | Handbuch und Backstage-Anbindung |

Die HTML-Dokumentation und die Wikis werden aus `docs/` erzeugt; sie sind kein
zusätzliches Rechnungssystem. Eigene NAS-Pfade, Zugänge und konkrete Zeitpläne
gehören in die Betriebsdokumentation der jeweiligen Installation.

Projektlizenz: [LICENSE.md](https://github.com/jan-erbert/rechnung-automation/blob/main/LICENSE.md). Komponenten und Symbole:
[THIRD_PARTY_NOTICES.md](https://github.com/jan-erbert/rechnung-automation/blob/main/THIRD_PARTY_NOTICES.md).
