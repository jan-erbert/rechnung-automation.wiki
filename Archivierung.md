# Archivierung von Rechnungen

Neben dem Mailversand kann jede erzeugte PDF-Rechnung lokal archiviert werden.

---

## Archivpfad je Kunde

Der Archivpfad wird in `data/daten.json` pro Kundeneintrag gesetzt:

```json
"archiv_pfad": "C:/Users/DEINNAME/Desktop/Rechnungsarchiv"
```

Unter Linux kann entsprechend ein Linux-Pfad verwendet werden:

```json
"archiv_pfad": "/home/user/rechnungsarchiv"
```

Wenn der Ordner noch nicht existiert, wird er beim Archivieren angelegt.

---

## Dateiname

Der PDF-Anhang und die archivierte Datei verwenden einen aussagekräftigen Namen:

```text
Rechnung_firmenname_MM-YYYY.pdf
```

Der Firmenname wird kleingeschrieben und Leerzeichen werden durch Unterstriche ersetzt.

---

## Wann wird archiviert?

Archiviert wird nur, wenn:

- eine Rechnung tatsächlich erzeugt wurde
- der Mailversand erfolgreich abgeschlossen wurde
- im Kundeneintrag `archiv_pfad` gesetzt ist

Wenn kein Archivpfad gesetzt ist, wird keine lokale Kopie geschrieben.

---

## Hinweise

- Archivierte PDFs sind identisch mit dem Mailanhang.
- Archivpfade sind lokale Daten und gehören nicht ins Repository.
- Fehler beim Archivieren werden geloggt und brechen den gesamten Lauf nicht zwingend ab.

---

Weiter zu [Fehlerbehandlung](./Fehlerbehandlung).
