# Archivierung

Jede generierte Rechnung wird zusätzlich im Archiv gespeichert.

## Speicherort

Wird in `daten.json` unter `archivpfad` angegeben.

Beispiel:

```json
"archivpfad": "./data/archiv/"
```

## Dateiname

```text
Rechnung_firma_2025_05.pdf
```

- Firmenname wird kleingeschrieben und Leerzeichen durch Unterstriche ersetzt.
- Automatisch generiert auf Basis von Rechnungsnummer & Empfängername.
