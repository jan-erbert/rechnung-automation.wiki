# Updates

Das frühere Self-Update-Tool `tools/update_tool.py` wurde entfernt. Updates erfolgen jetzt bewusst über Git.

---

## Update per Git

Im Projektverzeichnis:

```bash
git pull
```

Danach Abhängigkeiten prüfen bzw. aktualisieren:

```bash
source .venv/bin/activate
python -m pip install -r install/requirements.txt
```

Unter Windows entsprechend in PowerShell:

```powershell
.\.venv\Scripts\python.exe -m pip install -r install\requirements.txt
```

---

## Nach dem Update prüfen

```bash
python tools/check_setup.py
python -m pytest
```

Wenn sich Python-Abhängigkeiten geändert haben, sollte zusätzlich geprüft werden:

```bash
python -m flake8 src tools tests --jobs 1
```

---

## Lokale Daten

Folgende lokale Daten werden nicht versioniert und sollten durch `git pull` nicht überschrieben werden:

- `.env`
- `data/`
- `stunden/`
- `logs/`
- generierte PDFs
- lokale Archive

Vor größeren Updates ist trotzdem ein Backup der lokalen Daten sinnvoll.

---

## Releases

GitHub stellt automatisch Quellcode-Archive pro Release bereit. Ein separates lokales Release-ZIP-Skript wird aktuell nicht gepflegt.

---

Weiter zu [Archivierung](./Archivierung).
