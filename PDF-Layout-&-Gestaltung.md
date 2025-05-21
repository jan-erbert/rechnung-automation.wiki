# 🎨 PDF-Layout & Vorlagen

Die generierte Rechnung im PDF-Format orientiert sich optisch an einem klassischen Geschäftsbrief – modern, strukturiert und klar lesbar.

---

## 📄 Aufbau der Rechnung (PDF)

- **Oben links:** Absenderadresse in kleiner Schrift
- **Darunter:** Empfängeradresse wie bei einem Fensterumschlag
- **Oben mittig (links):** Firmenname groß + Unterzeile (z. B. „Web Development“)
- **Oben rechts:** Grauer Block mit Logo + Kontaktdaten (Telefon, E-Mail, Website)
- **Hauptbereich:**
  - Titel „Rechnung“ (fett)
  - Rechnungsnummer, -datum, Abrechnungszeitraum
  - Leistungsübersicht mit Beschreibung und Beträgen
  - Optional: Zwischensumme, MwSt-Zeile und Gesamtbetrag
- **Unten:** Hinweis auf Steuerregelung + Zahlungsziel
- **Fußzeile:** Vier Spalten mit Unternehmensinfo, Bankverbindung, IBAN/BIC, Steuerdaten

---

## 🖌️ Stil & Gestaltung

- Schriftart: systemabhängig (z. B. sans-serif), optional Open Sans
- Farben: neutral (Blau/Grau), dezent hervorgehoben
- Logo: wird automatisch eingebettet, falls `img/logo.png` vorhanden ist
- Einheitliche Gestaltung über CSS innerhalb der HTML-Vorlage

---

## 🧩 Vorlage bearbeiten

Das PDF wird mit `wkhtmltopdf` aus einer HTML-Datei erzeugt.  
Du kannst sie frei anpassen:

📄 `vorlagen/rechnung_template.html`

Dort kannst du:
- Farben und Schriftarten ändern
- Tabellenstruktur anpassen
- Zusätzliche Felder ergänzen
- Fußzeile mit weiteren Daten erweitern

> Vorsicht: Platzhalter wie `{{ rechnungsnummer }}`, `{{ leistungen }}` und `{{ brutto_betrag }}` müssen erhalten bleiben.

---

Weiter zu: [🔄 Update-Tool](./Update-Tool)
