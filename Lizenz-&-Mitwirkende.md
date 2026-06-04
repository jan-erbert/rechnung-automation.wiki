# Lizenz & Mitwirkende

## Lizenz

Dieses Projekt steht unter der MIT-Lizenz. Details stehen in `LICENSE.md` im Repository.

Die Software wird ohne Gewährleistung bereitgestellt. Vor produktiver Nutzung sollten Konfiguration, Rechnungstexte, steuerliche Angaben und Versandverhalten geprüft werden.

---

## Drittkomponenten

Das Projekt nutzt Python-Abhängigkeiten aus `install/requirements.txt`, unter anderem WeasyPrint für die PDF-Erzeugung.

WeasyPrint wird nicht als Binärdatei im Repository mitgeführt, sondern bei der Installation über `pip` installiert.

---

## Autor

Jan Erbert  
https://www.jan-erbert.de

---

## Mitwirken

Beiträge sind willkommen:

- Issue oder Verbesserungsidee beschreiben
- Branch erstellen
- Änderungen klein und nachvollziehbar halten
- keine `.env`, `data/`, Logs, PDFs oder Zugangsdaten committen
- relevante Checks ausführen

Empfohlene Checks:

```bash
python tools/check_setup.py
python -m black --check src tools tests
python -m flake8 src tools tests --jobs 1
python -m pytest
```
