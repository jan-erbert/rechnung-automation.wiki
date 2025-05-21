# 📧 Mailversand & BCC

Nach der Generierung wird die Rechnung automatisch per E-Mail an den Kunden versendet – als professionell gestaltete HTML-Mail mit PDF-Anhang.

---

## ✅ Voraussetzungen

- **SMTP-Zugangsdaten** müssen in `data/environment.env` hinterlegt sein:

```env
MAIL_SERVER=smtp.example.com
MAIL_PORT=587
MAIL_USER=deine@email.de
MAIL_PASS=dein_passwort
```

- Das HTML-Template `vorlagen/mail_template.html` muss existieren (wird bei Setup automatisch erstellt oder aktualisiert).

---

## 📤 Versanddetails

- Die PDF-Rechnung wird als Anhang mit einem aussagekräftigen Namen versendet, z. B.:
  `Rechnung_musterfirma_05-2025.pdf`
- Die **BCC-Adresse** aus `konfiguration.json` wird automatisch hinzugefügt, wenn angegeben:
  ```json
  "mail": {
    "bcc": "archiv@example.com"
  }
  ```

⚠️ Hinweis: Für Unternehmen besteht nach § 14 UStG eine Pflicht zur Aufbewahrung elektronischer Rechnungen – BCC kann hier zur Archivierung genutzt werden.

---

## 🔄 Platzhalter im Mail-Template

Du kannst folgende Platzhalter im HTML-Template `mail_template.html` verwenden:

| Platzhalter            | Beschreibung                      |
|------------------------|-----------------------------------|
| `{{ name }}`           | Name des Kunden                   |
| `{{ firma }}`          | Firmenname                        |
| `{{ rechnungsnummer }}`| Automatisch generierte Nummer     |
| `{{ rechnungsdatum }}` | Datum der Rechnung                |
| `{{ faelligkeit }}`    | Zahlungsziel                      |
| `{{ logo_base64 }}`    | Eingebettetes Logo (Base64)       |
| `{{ leistungen }}`     | Liste der Leistungszeilen         |
| `{{ brutto_betrag }}`  | Gesamtbetrag inkl. MwSt.          |

---

## ❌ Fehlerbehandlung

Wenn der Mailversand scheitert (z. B. wegen falscher SMTP-Daten oder fehlender Internetverbindung):

- Die Rechnung wird **trotzdem lokal erstellt** und gespeichert.
- Der Fehler wird mit vollständiger Info in der Konsole ausgegeben.

---

Weiter zu: [🎨 PDF-Layout & Vorlagen](./PDF-Layout-&-Gestaltung)
