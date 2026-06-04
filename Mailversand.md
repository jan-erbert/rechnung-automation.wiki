# Mailversand & BCC

Nach der PDF-Erzeugung versendet das Tool die Rechnung per SMTP als HTML-Mail mit PDF-Anhang.

---

## SMTP-Konfiguration

Die SMTP-Zugangsdaten stehen in `.env` im Projektroot:

```env
MAIL_SERVER=smtp.example.com
MAIL_PORT=587
MAIL_USER=deine@email.de
MAIL_PASS=dein_passwort
```

Diese Datei enthält sensible Zugangsdaten und wird nicht versioniert.

---

## BCC

Eine optionale BCC-Adresse wird in `data/konfiguration.json` gepflegt:

```json
"mail": {
  "bcc": "rechnung@mustermann.de"
}
```

Wenn der Wert gesetzt ist, wird die Adresse automatisch als BCC-Empfänger hinzugefügt. Das kann für eigene Ablage oder Mailarchivierung hilfreich sein.

---

## Mail-Template

Das Mail-HTML liegt in:

```text
vorlagen/mail_template.html
```

Wichtige Platzhalter:

| Platzhalter | Beschreibung |
| --- | --- |
| `{{ name }}` | Name oder Ansprechpartner des Kunden |
| `{{ firma }}` | Firma des Kunden |
| `{{ rechnungsnummer }}` | generierte Rechnungsnummer |
| `{{ rechnungsdatum }}` | Rechnungsdatum |
| `{{ faelligkeit }}` | Zahlungsziel |
| `{{ leistungen }}` | Leistungspositionen |
| `{{ brutto_betrag }}` | Gesamtbetrag |
| `{{ logo_base64 }}` | optional eingebettetes Logo |

---

## Fehler beim Versand

Typische Ursachen:

- falscher SMTP-Server
- falscher Port
- falsche Zugangsdaten
- fehlende Internetverbindung
- blockierter SMTP-Zugriff durch den Anbieter

Fehler werden im Lauf geloggt. Bei aktivem Logging stehen Details zusätzlich in `logs/rechnung-YYYYMMDD-HHMMSS.log`.

---

Weiter zu [PDF-Layout & Vorlagen](./PDF-Layout-&-Gestaltung).
