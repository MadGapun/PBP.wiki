# Jobportale

PBP durchsucht **15 Jobportale** gleichzeitig mit einer einzigen Suche. Du brauchst nirgends einen Account -- alle Quellen sind oeffentlich zugaenglich.

![Stellen-Tab mit Suchergebnissen](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/03_stellen.png)

---

## Schnelle Quellen (HTTP/API)

Diese Quellen liefern Ergebnisse in wenigen Sekunden:

| Portal | Methode | Typ | Tempo |
|--------|---------|-----|-------|
| Bundesagentur fuer Arbeit | REST API | Festanstellung | Schnell |
| Hays | Sitemap + JSON-LD | Festanstellung | Schnell |
| ingenieur.de (VDI) | HTML Scraping | Festanstellung | Schnell |
| Heise Jobs | HTML + JSON-LD | Festanstellung | Schnell |
| Stellenanzeigen.de | HTML + JSON-LD | Festanstellung | Schnell |
| Jobware | HTML + JSON-LD | Festanstellung | Schnell |
| FERCHAU | HTML + JSON-LD | Festanstellung | Schnell |
| Kimeta (Aggregator) | HTML Scraping | Festanstellung | Schnell |
| freelance.de | HTML Scraping | Freelance | Schnell |
| GULP | HTML + JSON-LD | Freelance | Schnell |
| SOLCOM | HTML + JSON-LD | Freelance | Schnell |

---

## Browser-Quellen (Playwright)

Diese Quellen benoetigen Chromium und brauchen etwas laenger, weil die Portale einfache HTTP-Anfragen blockieren und einen echten Browser erfordern:

| Portal | Methode | Typ | Tempo |
|--------|---------|-----|-------|
| StepStone | Playwright (Browser) | Festanstellung | 1-3 Min |
| Indeed | Playwright (Browser) | Festanstellung | 30-90s |
| Monster | Playwright (Browser) | Festanstellung | 30-90s |
| Freelancermap | HTML + Browser-Fallback | Freelance | 30-60s |

---

## Wenn Browser-Quellen nicht funktionieren

Browser-Quellen koennen gelegentlich in einen Timeout laufen. Das ist kein Fehler von PBP -- die Portale aendern regelmaessig ihre Schutzmanahmen. Es gibt zwei Alternativen:

### Claude suchen lassen

Bitte Claude, direkt auf dem Portal zu suchen. Zum Beispiel:

> *"Suche auf stepstone.de nach Python-Stellen in Hamburg"*

Claude oeffnet die Seite, liest die Ergebnisse und uebernimmt sie mit `stelle_manuell_anlegen()`.

### Selbst suchen

Oeffne das Portal im Browser, finde interessante Stellen und teile Claude den Link. Er liest die Stellenanzeige und uebernimmt den Rest.

---

## Token-Kontingent: Free vs. Pro

Die Suche ueber viele Quellen gleichzeitig verbraucht entsprechend Token-Kontingent bei Claude.

| Plan | Empfehlung |
|------|------------|
| **Free** | Zunaechst nur 2-3 schnelle Quellen aktivieren (z.B. Bundesagentur + Hays + Kimeta) |
| **Pro** ($20/Monat) | Keine Einschraenkung -- alle Quellen gleichzeitig durchsuchen |

> **Tipp:** In den **Einstellungen** im Dashboard kannst du frei waehlen, welche Quellen aktiv sein sollen. Die Einstellungen zeigen dir per Badge an, welche Quellen schnell und welche langsam sind.

---

## Accounts bei Jobportalen

Fuer das **Finden** von Stellen brauchst du bei keinem Portal einen Account. PBP durchsucht ausschliesslich oeffentlich zugaengliche Stellenanzeigen:

| Portal | Account noetig? | Details |
|--------|----------------|---------|
| Bundesagentur fuer Arbeit | Nein | Oeffentliche REST API |
| StepStone | Nein | Oeffentlich einsehbare Stellenanzeigen |
| Hays | Nein | Oeffentliche Sitemap + strukturierte Daten |
| Monster | Nein | Oeffentlich einsehbare Stellenanzeigen |
| Indeed | Nein | Oeffentlich einsehbare Stellenanzeigen |
| Freelancermap | Nein | Oeffentlich einsehbare Projektlisten |
| freelance.de | Nein | Oeffentlich einsehbare Projektlisten |
| GULP | Nein | Oeffentlich einsehbare Projektlisten |
| SOLCOM | Nein | Oeffentlich einsehbares Projektportal |
| ingenieur.de (VDI) | Nein | Oeffentliche Engineering-Jobboerse |
| Heise Jobs | Nein | Oeffentlicher IT-Stellenmarkt |
| Stellenanzeigen.de | Nein | Oeffentlich einsehbare Stellenanzeigen |
| Jobware | Nein | Oeffentlich einsehbare Stellenanzeigen |
| FERCHAU | Nein | Oeffentliche Stellenangebote |
| Kimeta | Nein | Oeffentlicher Job-Aggregator |

> **Hinweis:** Die Tabelle bezieht sich auf das **Finden** von Stellen. Fuer die **Bewerbung selbst** kann es sein, dass das jeweilige Portal einen eigenen Account verlangt -- z.B. freelance.de, Freelancermap oder StepStone. Du siehst die Stelle und alle Details in PBP, aber um dich dort zu bewerben, brauchst du ggf. ein Konto beim Portal. Das ist kein PBP-Limit, sondern eine Regel der Stellenboersen selbst.

---

## Rechtliche Einordnung

PBP ist ein **persoenliches Werkzeug**, das in deinem Namen auf oeffentlich zugaengliche Jobportale zugreift -- vergleichbar damit, dass du selbst im Browser suchst.

### Was PBP tut

- Durchsucht oeffentlich zugaengliche Stellenanzeigen
- Speichert Stellendaten **nur lokal** auf deinem Rechner

### Was PBP NICHT tut

- Keine Daten anderer Nutzer scrapen (nur Stellenanzeigen)
- Keine Accounts anlegen oder Passwoerter speichern
- Keine Daten an Dritte weitergeben

### Deine Verantwortung

- Die Bundesagentur fuer Arbeit stellt eine **offizielle REST API** bereit, die zur Nutzung vorgesehen ist.
- StepStone, Hays, Monster, Indeed, Freelancermap, freelance.de, GULP, SOLCOM, ingenieur.de, Heise Jobs, Stellenanzeigen.de, Jobware, FERCHAU und Kimeta werden ueber oeffentlich zugaengliche Seiten durchsucht.

---

## Quellen konfigurieren

In den **Einstellungen** im Dashboard (Tab "Einstellungen") kannst du:

- Einzelne Quellen aktivieren oder deaktivieren
- Geschwindigkeits-Badges zeigen dir an, welche Quellen schnell (HTTP/API) und welche langsam (Browser) sind
- Mit dem Free-Plan empfehlen wir, mit wenigen schnellen Quellen zu starten
- Mit Claude Pro kannst du alle 15 Quellen gleichzeitig nutzen
