# 🛠️ Setup & Installation

## ✅ Voraussetzungen

- Python 3.10 oder neuer
- Internetverbindung (für Mailversand und Installation)
- PDF-Generator: `wkhtmltopdf` (liegt bereits im Ordner `bin/` für Windows)
- Optional: Git (für Klonen des Repositories)

---

## 📥 Repository klonen

```bash
git clone https://github.com/jan-erbert/rechnung-automation.git
cd rechnung-automation
```

---

## ⚙️ Einrichtungsvarianten

### 🪟 Windows (PowerShell oder CMD)

```powershell
install\install.ps1
```
oder alternativ:

```cmd
install\install.bat
```

➡️ Erstellt automatisch `.venv`, installiert alle Pakete und fragt dich nach allen gesetzlich erforderlichen Daten (Name, Adresse, Steuernummer etc.).  
Am Ende wird eine Desktop-Verknüpfung für den Schnellstart eingerichtet.

---

### 🐧 Linux / 🍏 macOS (Bash)

```bash
sh install/install.sh
```

➡️ Führt dieselben Schritte durch wie unter Windows – inklusive validierter Konfigurationsabfrage und `.venv`-Erstellung.

---

## 📦 Inhalt des Setups

- Aktiviert virtuelle Umgebung `.venv`
- Installiert Abhängigkeiten aus `requirements.txt`
- Erzeugt die Datei `data/konfiguration.json` mit deinen Angaben
- Legt Beispieldateien an (`daten.json`, `environment.env`)
- Prüft auf fehlende Verzeichnisse und legt sie an

---

📌 Weiter zu [⚙️ Konfiguration & Pflichtfelder](./Konfigurationsdateien)
