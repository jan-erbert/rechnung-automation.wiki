# Rechnungsgenerierung

Die Rechnungsgenerierung ist der produktive Kern des Projekts. Ein Lauf kann PDFs erzeugen, E-Mails versenden, Archivdateien schreiben und den Rechnungsverlauf aktualisieren.

---

## Vor dem ersten Lauf

Prüfe zuerst die lokale Einrichtung:

```bash
python tools/check_setup.py
```

Der Check ist ungefährlich und startet keine Rechnungserzeugung.

---

## Starten unter Windows

```powershell
.\rechnung_generieren.ps1
```

Das Skript nutzt die Python-Umgebung aus `.venv` und startet `src/main.py`.

---

## Starten unter Linux

```bash
./rechnung_generieren.sh
```

Das Skript wechselt in das Projektverzeichnis und nutzt `.venv/bin/python`.

---

## Direkter Start

```bash
python src/main.py
```

Dieser Befehl ist produktiv und sollte nur bewusst ausgeführt werden.

Für automatisierte Läufe gibt es zusätzlich:

```bash
./rechnung_cron.sh
```

Details dazu stehen auf [Betrieb, Cron & Logging](./Betrieb-Cron-Logging).

---

## Ablauf eines Rechnungslaufs

1. Projekteinstellungen aus `config/settings.yaml` laden
2. Logging initialisieren
3. Kundendaten aus `data/daten.json` laden
4. SMTP-Daten aus `.env` laden
5. eigene Rechnungskonfiguration aus `data/konfiguration.json` laden
6. Rechnungsverlauf für aktuelles Jahr und ggf. Vorjahr laden
7. pro Kunde prüfen, ob eine Rechnung fällig ist
8. Leistungen und Abrechnungszeitraum berechnen
9. Mail- und PDF-HTML aus den Vorlagen rendern
10. PDF mit WeasyPrint erzeugen
11. E-Mail mit PDF-Anhang senden
12. Verlauf aktualisieren
13. PDF optional im kundenspezifischen Archivpfad speichern
14. einmalige oder beendete Kunden im interaktiven Lauf optional entfernen

---

## Fälligkeit und Verlauf

Das Tool verhindert doppelte Rechnungen über den Jahresverlauf:

- pro Jahr wird `data/verlauf-YYYY.json` genutzt
- bei mehrmonatigen Zyklen wird bei Bedarf auch das Vorjahr betrachtet
- einmalige Rechnungen werden nach erfolgtem Verlaufseintrag nicht erneut erzeugt

---

## Stundenbasierte Rechnungen

Für Stundenabrechnung wird `hauptleistung.einheit` auf `Stunde` gesetzt.

Die Stunden werden aus Dateien im Ordner `stunden/` gelesen, z. B.:

```text
stunden/stunden_2026_05.json
```

Wenn im interaktiven Lauf keine Stunden gefunden werden, fragt das Tool nach einer manuellen Eingabe. Im nicht-interaktiven Cronmodus wird nicht gefragt; fehlende Stunden werden als `0` behandelt.

---

## Einmalige Rechnungen

Ein Kundeneintrag kann mit folgendem Feld als einmalig markiert werden:

```json
"einmalig": true
```

Nach erfolgreichem Lauf wird die Rechnung im Verlauf erkannt und nicht erneut erzeugt. Im interaktiven Lauf kann der Kunde anschließend aus `data/daten.json` entfernt werden.

---

Weiter zu [Betrieb, Cron & Logging](./Betrieb-Cron-Logging).
