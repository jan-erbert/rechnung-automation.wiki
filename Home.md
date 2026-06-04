# Rechnung Automation - Dokumentation

Willkommen im Wiki zur **Rechnung Automation**. Das Projekt erstellt PDF-Rechnungen aus HTML-Vorlagen, versendet sie per E-Mail, pflegt einen Rechnungsverlauf und kann erzeugte PDFs zusätzlich archivieren.

Die Dokumentation beschreibt den aktuellen Stand ab Version **1.3.3**.

---

## Was das Tool macht

- PDF-Rechnungen mit WeasyPrint erzeugen
- HTML-Mails mit PDF-Anhang versenden
- Kundendaten, Leistungen und Abrechnungszyklen aus JSON-Dateien lesen
- Rechnungsverläufe pro Jahr pflegen
- Optional PDFs je Kunde archivieren
- Setup und Konfiguration prüfen
- Laufprotokolle in `logs/` schreiben
- Nicht-interaktiv für Cronjobs oder Serverbetrieb laufen

---

## Unterstützte Wege

- **Windows:** Einrichtung über `install/install.ps1`, Start über `rechnung_generieren.ps1`
- **Linux:** Einrichtung über `install/install.sh`, Start über `rechnung_generieren.sh`
- **Server/Cron:** nicht-interaktiver Start über `rechnung_cron.sh`

macOS wird aktuell nicht als offiziell unterstützte Plattform dokumentiert.

---

## Inhaltsverzeichnis

- [Setup & Installation](./Setup-&-Installation)
- [Konfigurationsdateien](./Konfigurationsdateien)
- [Rechnungsgenerierung](./Rechnungsgenerierung)
- [Betrieb, Cron & Logging](./Betrieb-Cron-Logging)
- [Mailversand & BCC](./Mailversand)
- [PDF-Layout & Vorlagen](./PDF-Layout-&-Gestaltung)
- [Updates](./Update-Tool)
- [Archivierung](./Archivierung)
- [Fehlerbehandlung](./Fehlerbehandlung)
- [Lizenz & Mitwirkende](./Lizenz-&-Mitwirkende)

---

## Empfohlener Einstieg

1. Repository klonen.
2. Passendes Installationsskript ausführen.
3. Konfiguration prüfen:

```bash
python tools/check_setup.py
```

4. Testlauf in einer kontrollierten Umgebung durchführen.
5. Für regelmäßige Läufe optional `rechnung_cron.sh` einrichten.
