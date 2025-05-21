# ⚙️ Konfigurationsdateien

In diesem Abschnitt werden alle Konfigurationsdateien beschrieben, die für das Rechnungssystem erforderlich oder optional sind.

---

## 📁 `data/konfiguration.json`

Diese Datei enthält alle **gesetzlich vorgeschriebenen Pflichtangaben** gemäß § 14 UStG für die Rechnungsstellung sowie technische Einstellungen.

### Enthält:
- 🧾 Absenderdaten (Name, Adresse, Telefon, E-Mail)
- 🏦 Bankverbindung (IBAN, BIC, Kontoinhaber)
- ⚖️ Steuerliche Angaben (Steuernummer, Finanzamt, MwSt-Satz oder Kleinunternehmerregelung)
- 📧 Optional: BCC-Adresse für Archivierung per Mail

### Beispiel:
```json
{
  "absender": {
    "name": "Max Mustermann",
    "firma": "Musterfirma GmbH",
    "straße": "Musterstraße 1",
    "plz": "12345",
    "ort": "Musterstadt",
    "telefon": "+49 123 456789",
    "email": "muster.mann@mustermann.de",
    "website": "www.mustermann.de"
  },
  "bank": {
    "bankname": "Sparkasse XY",
    "kontoinhaber": "Max Mustermann",
    "iban": "DE12345678901234567890",
    "bic": "SPKEXY12XXX"
  },
  "finanzen": {
    "steuernummer": "12/345/67890",
    "finanzamt": "Finanzamt Musterstadt",
    "kleinunternehmer": false,
    "mehrwertsteuer_prozent": 19
  },
  "mail": {
    "bcc": "rechnung@mustermann.de"
  }
}
```

---

## 🧾 `data/daten.json`

Diese Datei enthält alle Kunden und deren individuelle Abrechnungsdaten.

### Enthält:
- Kundenstammdaten (Name, Firma, Adresse, E-Mail)
- Leistungsbeschreibung, Betrag, Abrechnungseinheit
- Optionale Felder für Zyklus, Einmaligkeit, Archivpfad, Präfix etc.

### Beispiel:
```json
[
  {
    "name": "Herr Mustermann",
    "firma": "Musterfirma GmbH",
    "email": "kunde@example.com",
    "strasse": "Musterstraße 1",
    "plz": "12345",
    "ort": "Musterstadt",
    "webseite": "www.musterfirma.de",
    "rechnungsnummer": "MF",
    "rechnungsdatum": "07.05.2025",
    "faelligkeit": "14",
    "abrechnungszyklus": 6,
    "letzte_rechnung": "2026-12",
    "hauptleistung": {
      "beschreibung": "Individuelle Beratung",
      "einheit": "Stunde",
      "betrag": "75,00"
    },
    "weitere_leistungen": [
      {
        "beschreibung": "Zusätzliche E-Mail-Adressen",
        "preis": "9,99"
      },
      {
        "beschreibung": "Support inklusive",
        "preis": "Inklusive"
      }
    ],
    "archiv_pfad": "C:/Users/DEINNAME/Desktop/test Archiv"
  }
]
```

📌 Hinweis: Du kannst neue Kunden auch interaktiv mit dem Tool `tools/kunden_anlegen.py` erstellen.

Weiter zu: [🧾 Rechnungsgenerierung](./Rechnungsgenerierung)
