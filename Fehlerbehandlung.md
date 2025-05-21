# 🧯 Fehlerbehandlung

Das Skript überprüft viele typische Problemquellen bereits zur Laufzeit und bricht den Prozess bei kritischen Fehlern sicher ab.

---

## 🔍 Automatische Prüfungen

Vor und während der Rechnungserstellung werden u. a. folgende Punkte validiert:

- Pflichtfelder in `konfiguration.json` und `daten.json`
- Format der Beträge (z. B. „49,99“ statt „49.99“ oder ungültige Zeichen)
- Gültigkeit von E-Mail-Adressen (einfache Plausibilitätsprüfung)
- SMTP-Verbindung (Erreichbarkeit & Login)
- Existenz und Schreibrechte des Archivpfads
- Vorhandensein und Lesbarkeit von `stunden_YYYY_MM.json` bei Stundenabrechnung

---

## 📣 Fehlerausgabe

- Alle Fehler werden klar und farblich markiert in der Konsole ausgegeben.
- Bei schwerwiegenden Fehlern (z. B. beschädigte JSON-Dateien) wird ein Wiederherstellungsdialog angeboten.
- Bei Problemen mit dem Mailversand wird die PDF trotzdem lokal erstellt und gespeichert.

---

## 🪵 Logging (geplant)

- In einer zukünftigen Version wird eine Fehler-Logdatei (z. B. `log/error.log`) automatisch angelegt.
- Dort sollen technische Details, Zeitstempel und betroffene Kundeneinträge nachvollziehbar gespeichert werden.

---

## ⚠️ Typische Fehlerquellen

| Fehlerursache                      | Beschreibung                                              |
|-----------------------------------|-----------------------------------------------------------|
| Fehlende Felder in `konfiguration.json` | Z. B. keine Steuernummer oder unvollständige Adresse       |
| Fehlerhafte Betragsangaben        | z. B. „49,9a“ statt „49,99“                               |
| Leere oder fehlerhafte Stundenliste | Datei fehlt oder enthält ungültige Werte                 |
| E-Mail-Adresse falsch formatiert  | z. B. `kunde@` oder Leerzeichen enthalten                |
| Kein Zugriff auf Archivpfad       | z. B. wegen fehlender Rechte oder ungültigem Pfad        |

---

Weiter zu: [📜 Lizenz & Mitwirkende](./Lizenz-&-Mitwirkende)
