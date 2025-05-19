# Konfigurationsdateien

## `config/konfiguration.json`

Legt fest:
- Absenderinformationen
- Steuerstatus (z. B. Kleinunternehmerregelung)
- Standard-Mailtext
- Formatoptionen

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

## `data/daten.json`

Hier werden alle Rechnungsdaten eingetragen: Kunde, Leistungen, Nummern etc.

Beispiel:
```jsonc
[
  {
    "name": "Herr Mustermann",
    "firma": "Musterfirma GmbH",
    "email": "kunde@example.com",
    "strasse": "Musterstraße 1",
    "plz": "12345",
    "ort": "Musterstadt",
    "webseite": "www.musterfirma.de",
    "rechnungsnummer": "MF",                 // optionaler Präfix
    "rechnungsdatum": "07.05.2025",          // optional, sonst automatisch -> empfehlung: weglassen!
    "faelligkeit": "14",                     // optional (Tage), Standard: 14
    "abrechnungszyklus": 6,                  // optional, in Monaten (Standard: 1)
    "letzte_rechnung": "2026-12",            // optional, Datum der letzten Rechnung welche erstellt werden darf im Format YYYY-MM
    // "einmalig": true,                     // optional – setzt den Modus auf „einmalige Rechnung“ Standard: false
    "hauptleistung": {
      "beschreibung": "Individuelle Beratung",
      "einheit": "Stunde",                   // optional, "Stunde" oder "Monat" oder "pauschal" -> Standard: Monat
      //                                     // Für Stundenabrechnung: erstelle Dateien im Format stunden_YYYY_MM.json (siehe README)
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
    "archiv_pfad": "C:/Users/DEINNAME/Desktop/test Archiv" //Speicherort für das generierte PDF
  }
]
```
