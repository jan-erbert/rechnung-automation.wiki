# Mailversand

Die generierte Rechnung kann direkt per Mail verschickt werden.

## Voraussetzungen

- HTML-Vorlage: `mail/mail_vorlage.html`
- SMTP-Zugang im Skript hinterlegt (derzeit lokal konfiguriert)

## Features

- PDF wird als Anhang gesendet
- BCC-Adresse wird berücksichtigt (z.B. für interne Ablage)
- Automatische Platzhalter im HTML-Template:
  - `{{ rechnungsnummer }}`
  - `{{ empfaenger_name }}`
  - `{{ absender_name }}`

## Fehlerbehandlung

- Wenn kein Mailversand möglich ist, wird die Rechnung trotzdem gespeichert.
