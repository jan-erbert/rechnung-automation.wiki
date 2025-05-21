# 🗂️ Archivierung von Rechnungen

Zusätzlich zum Mailversand kann jede generierte Rechnung automatisch lokal archiviert werden.

---

## 📁 Speicherort festlegen

Der Speicherort für die Archivierung wird **kundenspezifisch** in `data/daten.json` angegeben – im Feld `archiv_pfad`.

### Beispiel:
```json
"archiv_pfad": "C:/Users/DEINNAME/Desktop/Archiv/"
```

Wenn dieses Feld vorhanden ist, wird die generierte PDF zusätzlich an diesem Pfad gespeichert. Falls der Ordner nicht existiert, wird er **nicht** automatisch angelegt.

---

## 📝 Dateiname der Rechnung

```text
Rechnung_firmenname_YYYY_MM.pdf
```

- Der **Firmenname** wird dabei kleingeschrieben und Leerzeichen durch Unterstriche ersetzt.
- Das **Datum** ergibt sich aus dem Rechnungsmonat.
- Die **Dateiendung** ist immer `.pdf`.

### Beispielausgabe:
```text
Rechnung_musterfirma_2025_05.pdf
```

---

## 💡 Hinweise

- Archivierte PDFs sind identisch mit den versendeten Versionen.
- Ideal für lokale Ablage, Backup oder Weiterverarbeitung.
- Der Speicherort ist pro Kunde definierbar – für maximale Flexibilität.

---

Weiter zu: [🧯 Fehlerbehandlung](./Fehlerbehandlung)
