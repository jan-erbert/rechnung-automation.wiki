# Konfigurationsdateien

Das Projekt trennt bewusst zwischen nicht-sensitiven Projekteinstellungen, lokalen Zugangsdaten und fachlichen Rechnungsdaten.

---

## `config/settings.yaml`

Diese Datei wird versioniert und enthält nicht-sensitive Einstellungen:

```yaml
paths:
  data_dir: data
  templates_dir: vorlagen
  image_dir: img
  hours_dir: stunden
  backup_dir: backup

pdf:
  engine: weasyprint

runtime:
  locale: de_DE.UTF-8

logging:
  enabled: true
  directory: logs
  level: INFO
```

Wichtige Punkte:

- `pdf.engine` ist aktuell fest auf `weasyprint` ausgelegt.
- `logging.enabled: false` deaktiviert Logdateien.
- `logging.directory` legt den Logordner fest.
- Pfade können relativ zum Projektroot oder absolut angegeben werden.

---

## `.env`

Die Datei `.env` enthält lokale SMTP-Zugangsdaten und wird nicht versioniert:

```env
MAIL_SERVER=smtp.example.com
MAIL_PORT=587
MAIL_USER=deine@email.de
MAIL_PASS=dein_passwort
```

Diese Werte dürfen nicht veröffentlicht oder committed werden.

---

## `data/konfiguration.json`

Diese Datei enthält die eigenen Rechnungs-, Bank- und Steuerdaten. Sie wird lokal genutzt und nicht versioniert.

Beispiel:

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
    "steuer_id_typ": "steuernummer",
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

Für Rechnungen muss entweder die Steuernummer oder die USt-IdNr. konfiguriert werden. Der Installer fragt ab, welche Variante verwendet werden soll:

```json
"steuer_id_typ": "steuernummer",
"steuernummer": "12/345/67890"
```

Alternativ:

```json
"steuer_id_typ": "ust_id",
"ust_id": "DE123456789"
```

Der Wert von `steuer_id_typ` entscheidet, welche Nummer im Rechnungsfuß angezeigt wird.

---

## `data/daten.json`

Diese Datei enthält die Kundendaten und Abrechnungslogik je Kunde.

Beispiel:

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
    "faelligkeit": "14",
    "abrechnungszyklus": 3,
    "letzte_rechnung": "2026-12",
    "hauptleistung": {
      "beschreibung": "Individuelle Beratung",
      "einheit": "Monat",
      "betrag": "65,00"
    },
    "weitere_leistungen": [
      {
        "beschreibung": "Zusätzliche E-Mail-Adressen",
        "preis": "9,99"
      }
    ],
    "archiv_pfad": "C:/Users/DEINNAME/Desktop/test Archiv"
  }
]
```

Wichtige Felder:

- `abrechnungszyklus`: Abstand in Monaten, Standard ist `1`
- `einmalig`: optional `true` für einmalige Rechnungen
- `letzte_rechnung`: optionaler Endmonat im Format `YYYY-MM`
- `archiv_pfad`: optionaler Speicherort für PDF-Kopien
- `hauptleistung.einheit`: `Monat`, `Stunde` oder `pauschal`

Neue Kunden können interaktiv mit `tools/kunden_anlegen.py` ergänzt werden.

---

## `data/verlauf-YYYY.json`

Der Rechnungsverlauf wird automatisch pro Jahr gepflegt, z. B. `data/verlauf-2026.json`.

Er dient dazu:

- doppelte Rechnungen im gleichen Zeitraum zu vermeiden
- einmalige Rechnungen nicht erneut zu erzeugen
- Abrechnungszyklen nachvollziehbar zu halten

Diese Datei wird lokal erzeugt und nicht versioniert.

---

Weiter zu [Rechnungsgenerierung](./Rechnungsgenerierung).
