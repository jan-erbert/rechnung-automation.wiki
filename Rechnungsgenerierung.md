# Rechnungsgenerierung

## Starten

```bash
rechnung_generieren.ps1
```

## Was passiert?

1. `konfiguration.json` und `daten.json` werden eingelesen.
2. Alle Daten werden überprüft (Pflichtfelder, Format).
3. Die PDF-Rechnung wird auf Basis der HTML-Vorlage erstellt.
4. Die Rechnung wird gespeichert und archiviert.
5. Optional: Versand per Mail.

## Besondere Funktionen

- Automatische Formatierung von Adressen
- Monatliche Zusatzleistungen werden automatisch multipliziert
- Rechnungsnummer & Leistungsdatum können dynamisch befüllt werden
