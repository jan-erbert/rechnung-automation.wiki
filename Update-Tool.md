# 🔄 Update-Tool

Das Update-Tool `tools/update_tool.py` prüft automatisch, ob eine neue Version auf GitHub verfügbar ist, und lädt diese bei Bedarf herunter und installiert sie.

---

## 🚀 Funktionen

- ✅ Vergleicht lokale Version (aus `version.py`) mit der aktuellsten GitHub-Release-Version
- 🔽 Lädt das ZIP-Archiv vom Release herunter
- ♻️ Entpackt und ersetzt nur relevante Dateien (z. B. `main.py`, `vorlagen/*.html`, `requirements.txt`)
- 🛡️ Belässt persönliche Dateien wie `daten.json`, `stunden/`, `verlauf-*.json`, `environment.env` unangetastet
- 📦 Automatische Versionserkennung und Konsolen-Feedback

---

## ▶️ Nutzung

```bash
python tools/update_tool.py
```

> Eine Internetverbindung ist erforderlich.

---

## ⚠️ Hinweise

- Persönliche oder sensible Dateien werden **nicht** überschrieben.
- Templates (`mail_template.html`, `rechnung_template.html`) werden **nur ersetzt**, wenn du es bestätigst.
- Bei lokalen Änderungen an z. B. `main.py` solltest du vor dem Update ein Backup erstellen.

---

Weiter zu: [🗂️ Archivierung von Rechnungen](./Archivierung)
