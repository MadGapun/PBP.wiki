# Bewerbungen

![Bewerbungen](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/04_bewerbungen.png)

Der Bewerbungen-Tab ist das Kernstuck von PBP — hier verfolgst du den gesamten Lebenszyklus jeder Bewerbung, von der ersten Kontaktaufnahme bis zur finalen Entscheidung.

---

## Verwaltungsnummer

Jede Bewerbung hat eine **kurze Verwaltungsnummer** (z.B. `B-0017`), die du per Klick kopieren und in Claude einfuegen kannst — Claude weiss dann sofort, welche Bewerbung gemeint ist. Kein umstaendliches Beschreiben noetig.

---

## Pipeline

Jede Bewerbung durchlaeuft eine klare Pipeline mit folgenden Status-Stufen:

| Status | Bedeutung |
|--------|-----------|
| **Offen** | Stelle identifiziert, Bewerbung noch nicht abgeschickt |
| **Beworben** | Bewerbung wurde eingereicht |
| **Interview** | Einladung zum Gespraech erhalten |
| **Angebot** | Jobangebot liegt vor |
| **Angenommen** | Angebot akzeptiert |
| **Abgelehnt** | Absage erhalten oder selbst zurueckgezogen |

Der aktuelle Status wird visuell hervorgehoben, sodass du den Fortschritt jeder Bewerbung sofort erkennst.

---

## Follow-ups

Oberhalb der Bewerbungsliste werden **faellige Follow-ups** angezeigt — Bewerbungen, bei denen du nachfassen solltest, weil eine Rueckmeldung aussteht oder ein Termin ansteht.

---

## Sortierung

Die Bewerbungsliste kann sortiert werden nach:

- **Neueste** — chronologisch nach Erstellungsdatum
- **Status** — gruppiert nach Pipeline-Stufe
- **Firma** — alphabetisch nach Unternehmen

---

## Dossier (Detailansicht)

![Dossier](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/04b_dossier.png)

Ein Klick auf den Titel einer Bewerbung oeffnet die vollstaendige **Dossier-Ansicht**. Hier findest du alle Informationen zu einer einzelnen Bewerbung an einem Ort:

### Stellenbeschreibung

Die vollstaendige Stellenbeschreibung — aufklappbar, damit sie nicht zu viel Platz einnimmt, aber jederzeit einsehbar ist.

### Fit-Score

Der berechnete Fit-Score fuer diese Stelle, basierend auf deinem aktiven Profil.

### Kontaktinformationen

Ansprechpartner, E-Mail-Adressen und Telefonnummern — sofern aus der Stellenausschreibung oder deiner Kommunikation bekannt.

### Verknuepfte Dokumente

Alle Dokumente, die mit dieser Bewerbung verbunden sind (Anschreiben, Lebenslauf, Zeugnisse etc.), direkt zugaenglich.

### Chronologische Timeline

Ein vollstaendiges, chronologisches Protokoll aller Ereignisse dieser Bewerbung — Statusaenderungen, E-Mails, Meetings, Notizen. So siehst du die komplette Geschichte auf einen Blick.

### Notizen

Du kannst Notizen zu jeder Bewerbung hinzufuegen, bearbeiten und loeschen. Ideal fuer persoenliche Anmerkungen, Gespraechsnotizen oder Erinnerungen.

### E-Mails

Alle zur Bewerbung gehoerenden E-Mails werden hier angezeigt und sind **einzeln herunterladbar**.

### Meetings

Termine, die mit dieser Bewerbung verknuepft sind — jeweils mit **"Beitreten"-Button** fuer Online-Meetings (Teams, Zoom etc.). Du kannst auch **manuell Meetings erstellen**, wenn ein Termin z.B. telefonisch vereinbart wurde.

---

## Archiv

Abgeschlossene oder abgelehnte Bewerbungen wandern ins Archiv. Sie bleiben erhalten und koennen jederzeit eingesehen werden, belasten aber nicht mehr die aktive Uebersicht.

---

## Export

- **PDF-Report** — Ein druckfertiger Bericht ueber deine Bewerbungen
- **Excel-Export** — Alle Bewerbungsdaten als Excel-Tabelle fuer eigene Auswertungen
- **Bewerbungs-ZIP-Export** (neu in v1.6.0, #474) — kompletter Export einer einzelnen Bewerbung als ZIP-Datei. Enthaelt:
  - `bericht.html` — Hauptprotokoll mit Timeline
  - `stelle.html` — Stellenbeschreibung im Originalwortlaut
  - `notizen.md` — alle erfassten Notizen
  - `termine.ics` — Termine als RFC-5545-Kalenderdatei
  - `mails.md` — Zusammenfassung der zugeordneten Mails
  - `dokumente/` — verknuepfte Lebenslaeufe, Anschreiben, Zeugnisse
  - `mails/` — Original-`.eml`/`.msg`-Dateien
  - `INHALT.md` — Inhaltsverzeichnis
  - **ZIP+PDF-Variante** — zusaetzlich `bericht.pdf` ueber Playwright-Chromium (falls installiert)

  Ideal fuer Bewerbungs-Coaches, Berater oder als persoenliches Backup. Drei Footer-Buttons in der Bewerbungs-Detailansicht: **Protokoll drucken**, **Als ZIP**, **ZIP + PDF**.

---

## 🆔 ID kopieren — mit Claude ueber konkrete Bewerbungen reden

Jede Bewerbung hat eine eindeutige ID. Klick auf die ID an der
Bewerbungs-Karte (oder im Detail-Dialog) kopiert sie in die
Zwischenablage. Diese ID kannst du in Claude reinpasten:

> *"Status von Bewerbung 8f3a2b1c aendern auf eingeladen."*
> *"Welche Notizen habe ich zu Bewerbung a1b2c3d4?"*
> *"Bereite Interview fuer Bewerbung f9e8d7c6 vor."*

Besonders nuetzlich wenn du mehrere Bewerbungen bei der gleichen Firma
oder mit aehnlichen Titeln hast — die ID ist eindeutig, der Titel
oft nicht.
