# Setup & Installation

Diese Seite beschreibt die Einrichtung des Projekts auf Windows und Linux.

---

## Voraussetzungen

- Python 3.10 oder neuer
- Internetverbindung für die Paketinstallation und den späteren SMTP-Mailversand
- Git, wenn das Repository per `git clone` bezogen wird
- Für die PDF-Erzeugung wird WeasyPrint verwendet

Unter Linux können je nach Distribution zusätzliche Systembibliotheken oder Fonts für WeasyPrint nötig sein. Die Python-Abhängigkeiten werden über `install/requirements.txt` installiert.

---

## Repository klonen

```bash
git clone https://github.com/jan-erbert/rechnung-automation.git
cd rechnung-automation
```

---

## Windows

Die Einrichtung erfolgt über PowerShell:

```powershell
.\install\install.ps1
```

Das Skript:

- erstellt `.venv`, falls noch nicht vorhanden
- installiert die Runtime-Abhängigkeiten aus `install/requirements.txt`
- erstellt `.env`, falls noch nicht vorhanden
- erstellt `data/konfiguration.json`, falls noch nicht vorhanden
- fragt die eigenen Rechnungsdaten inklusive Steuernummer oder USt-IdNr. ab
- erstellt eine Desktop-Verknüpfung auf `rechnung_generieren.ps1`

Gestartet wird später mit:

```powershell
.\rechnung_generieren.ps1
```

---

## Linux

Die Einrichtung erfolgt über das Shell-Skript:

```bash
./install/install.sh
```

Das Skript:

- erstellt `.venv`, falls noch nicht vorhanden
- installiert die Runtime-Abhängigkeiten aus `install/requirements.txt`
- erstellt `.env`, falls noch nicht vorhanden
- erstellt `data/konfiguration.json`, falls noch nicht vorhanden
- fragt die eigenen Rechnungsdaten inklusive Steuernummer oder USt-IdNr. ab
- bereitet den Shell-Start vor

Gestartet wird später mit:

```bash
./rechnung_generieren.sh
```

---

## Setup prüfen

Nach der Einrichtung sollte der ungefährliche Setup-Check ausgeführt werden:

```bash
python tools/check_setup.py
```

Der Check erzeugt keine Rechnungen, keine PDFs und keine E-Mails. Er prüft nur, ob die erwarteten Dateien und Pflichtfelder vorhanden sind.

---

## Entwickler-Abhängigkeiten

Nur für Entwicklung und statische Prüfungen:

```bash
source .venv/bin/activate
python -m pip install -r install/requirements-dev.txt
```

Empfohlene Prüfungen:

```bash
python -m black --check src tools tests
python -m flake8 src tools tests --jobs 1
python -m pytest
```

---

Weiter zu [Konfigurationsdateien](./Konfigurationsdateien).
