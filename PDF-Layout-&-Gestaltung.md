# PDF-Layout & Vorlagen

Die Rechnung wird aus einer HTML-Vorlage gerendert und mit WeasyPrint als PDF erzeugt.

---

## PDF-Engine

Aktuell wird ausschließlich WeasyPrint verwendet:

```yaml
pdf:
  engine: weasyprint
```

`wkhtmltopdf` und `pdfkit` werden nicht mehr unterstützt.

---

## Rechnungsvorlage

Die produktive Vorlage liegt hier:

```text
vorlagen/rechnung_template.html
```

Eine Sample-Version liegt hier:

```text
sample/rechnung_template.sample.html
```

---

## Aufbau der Rechnung

- Absender- und Empfängerbereich
- Rechnungsnummer, Rechnungsdatum und Fälligkeit
- optionaler Abrechnungszeitraum
- Leistungsübersicht
- Netto-/Steuer-/Bruttobeträge
- Hinweis zur Kleinunternehmerregelung, falls aktiv
- Fußbereich mit Unternehmensdaten, Bankdaten und gewählter Steuernummer oder USt-IdNr.

---

## Logo

Wenn vorhanden, wird das Logo aus folgendem Pfad eingebettet:

```text
img/logo.png
```

Fehlt das Logo, wird die Rechnung ohne Logo erzeugt. Das ist kein kritischer Fehler.

---

## Platzhalter

Wichtige Platzhalter in der Vorlage:

| Platzhalter | Beschreibung |
| --- | --- |
| `{{ rechnungsnummer }}` | Rechnungsnummer |
| `{{ rechnungsdatum }}` | Rechnungsdatum |
| `{{ faelligkeit }}` | Fälligkeitsdatum |
| `{{ abrechnungszeitraum }}` | Abgerechneter Zeitraum |
| `{{ leistungen }}` | Leistungspositionen |
| `{{ netto_betrag }}` | Nettobetrag |
| `{{ steuerbetrag }}` | Steuerbetrag |
| `{{ brutto_betrag }}` | Gesamtbetrag |
| `{{ absender }}` | eigene Absenderdaten |
| `{{ bank }}` | Bankdaten |
| `{{ finanzen }}` | Steuerdaten inklusive Steuernummer oder USt-IdNr. |

---

## Hinweise zur Anpassung

- HTML und CSS können direkt in der Vorlage angepasst werden.
- Platzhalter sollten nicht entfernt werden, wenn sie vom Code erwartet werden.
- Änderungen am Layout sollten mit einem echten PDF-Test geprüft werden.
- Für WeasyPrint sind saubere CSS-Regeln wichtig, besonders bei Seitenrändern und Fußbereichen.

---

Weiter zu [Updates](./Update-Tool).
