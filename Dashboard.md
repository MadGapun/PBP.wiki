# Web-Dashboard

Das PBP-Dashboard ist die Browser-Oberflaeche, die automatisch auf **[http://localhost:8200](http://localhost:8200)** startet, sobald PBP laeuft. Es bietet 8 Tabs und eine globale Sidebar fuer die Navigation.

---

## Globale Sidebar

Die Sidebar ist auf jeder Seite sichtbar und enthaelt:

- **Versionsnummer** — Zeigt die aktuell installierte PBP-Version an
- **MCP-Status** — Verbindungsstatus zu Claude Desktop (verbunden/getrennt)
- **Profil-Navigation** — Schnellzugriff auf den Multi-Profil-Wechsler (siehe [Multi-Profil](#multi-profil))
- **Tab-Navigation** — Zugang zu allen 8 Tabs

---

## Die 8 Tabs im Detail

### 1. Dashboard

![Dashboard-Tab](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/01_dashboard.png)

Der Dashboard-Tab ist die Startseite und gibt einen sofortigen Ueberblick ueber den aktuellen Stand deiner Bewerbungsaktivitaeten.

**Layout:**
- **Links (2/3):** "Im Fluss" + "Heute fuer dich" — Zeigt aktive Bewerbungen, aktuelle Statusaenderungen und personalisierte Empfehlungen
- **Rechts (1/3):** Schnellimport — E-Mails (.msg/.eml) per Drag & Drop oder Upload-Button importieren

**Weitere Elemente:**
- **Anstehende Termine** — Direkt unter "Im Fluss" werden die naechsten Termine angezeigt (max. 5), mit Countdown und direktem "Beitreten"-Button fuer Meeting-Links (Teams, Zoom, Google Meet, WebEx). Klick navigiert zum Kalender-Tab.
- **Follow-ups** — Faellige und anstehende Nachfass-Erinnerungen auf einen Blick
- **Top-Stellen** — Zeigt alle aktiven Stellen sortiert nach Score
- **Workspace-Guidance** — Zeigt den naechsten sinnvollen Schritt an, z.B. "Profil vervollstaendigen", "Suchkriterien anlegen" oder "Follow-up faellig"
- **Aktivitaetslog** — Zeigt die neuesten Workspace-Aktionen

### 2. Profil

![Profil-Tab](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/02_profil.png)

Im Profil-Tab verwaltest du alle Daten, die PBP ueber dich kennt. Jedes Feld ist per Klick auf das Bearbeitungs-Icon editierbar.

**Bereiche:**
- **Persoenliche Daten** — Name, Kontakt, Standort
- **Berufserfahrung** — Positionen mit Zeitraeumen, Aufgaben und Verantwortlichkeiten
- **Projekte** — Im STAR-Format (Situation, Task, Action, Result) strukturiert
- **Skills** — Mit Level (1-5), Kategorie und Aktualitaet
- **Ausbildung** — Abschluesse, Zertifikate, Weiterbildungen
- **Jobtitel-Vorschlaege** — Automatische Vorschlaege basierend auf deinem Profil
- **Praeferenzen** — Gehalt, Remote, Teilzeit, Reisebereitschaft

**Multi-Profil-Wechsler:**
In der Sidebar steht der Profil-Wechsler, mit dem du direkt zwischen verschiedenen Profilen umschalten kannst (siehe [Multi-Profil](#multi-profil)).

### 3. Stellen

![Stellen-Tab](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/03_stellen.png)

Der Stellen-Tab zeigt alle gefundenen und manuell angelegten Stellenangebote, bewertet und sortiert.

**Split-View:**
- **Linke Spalte:** Festanstellung
- **Rechte Spalte:** Freelance/Projekt
- Umschaltbar auf Listen-Ansicht per Knopfdruck

**Scoring:**
Jede Stelle erhaelt einen automatischen Score basierend auf:
- Entfernung (30/50/100/200km-Stufen)
- Keywords (MUSS/PLUS/AUSSCHLUSS-Kriterien)
- Gehalt (Vergleich mit deiner Gehaltsvorstellung, Tagessatz und Jahresgehalt automatisch normalisiert)
- Remote-Level (Remote/Hybrid-Differenzierung)
- Kompetenzen-Match (deine Skills vs. Stellenanforderungen)
- Bewerbungs-Signal (aehnliche Stellen zu bisherigen Bewerbungen werden hoeher bewertet)

Die Scoring-Regler sind in den Einstellungen konfigurierbar.

**Weitere Funktionen:**
- **Sortierung** — Nach Entfernung (Standard), Score, Gehalt oder Datum
- **Paginierung** — Mit frei waehlbarer Seitengroesse
- **Quellen-Badges** — Zeigt an, von welchem Jobportal die Stelle stammt
- **Pin/Unpin** — Interessante Stellen anpinnen, damit sie oben bleiben
- **Fit-Analyse** — Per Klick eine detaillierte Analyse starten, die dein Profil Punkt fuer Punkt mit der Stellenbeschreibung vergleicht
- **Bewerbungs-Wizard** — Direkt aus der Stellenanzeige eine Bewerbung starten
- **Duplikat-Erkennung** — Gleiche Stelle auf mehreren Portalen wird erkannt und zusammengefuehrt

### 4. Bewerbungen

![Bewerbungen-Tab](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/04_bewerbungen.png)

Der Bewerbungen-Tab zeigt die gesamte Bewerbungs-Pipeline und alle zugehoerigen Details.

**Pipeline-Ansicht:**
Bewerbungen durchlaufen die Statusfolge: offen -> beworben -> Interview -> Angebot -> angenommen/abgelehnt/abgelaufen. Filterbar nach Status mit Paginierung (30er Seiten).

**Follow-ups ueber der Liste:**
Faellige und geplante Follow-ups werden als 2/3+1/3-Grid direkt ueber der Bewerbungsliste angezeigt.

**Detailansicht (Dossier):**
Ein Klick auf eine Bewerbung oeffnet die vollstaendige Detailansicht:
- **Stellendetails** — Beschreibung (aufklappbar), Fit-Score, Quelle, Gehalt, Standort, Remote-Level
- **Kontaktdaten** — Ansprechpartner und E-Mail
- **Verknuepfte Dokumente** — Lebenslauf, Anschreiben, Zeugnisse direkt zuordnen und einsehen
- **Chronologischer Verlauf** — Timeline aller Statusaenderungen mit Zeitstempeln
- **Gespraechsnotizen** — Telefonnotizen, Interview-Feedback, Vorbereitung hinzufuegen, bearbeiten und loeschen (mit Zeitstempeln, visuell getrennt von Statusaenderungen)
- **E-Mails** — Verknuepfte E-Mails mit Absender, Betreff und erkanntem Status, als Download-Links
- **Termine** — Anstehende und vergangene Meetings mit Plattform-Badge und "Beitreten"-Button; Termine koennen auch manuell erstellt werden (Titel, Datum, Uhrzeit, Meeting-URL)

**Archiv:**
Abgelehnte, zurueckgezogene und abgelaufene Bewerbungen werden in einer eingeklappten Sektion gesammelt, damit die aktive Liste uebersichtlich bleibt.

**Weitere Funktionen:**
- Follow-up-Erinnerungen (automatisch geplant)
- PDF-Bewerbungsbericht (Arbeitsamt-tauglich mit Executive Summary)
- Excel-Export

### 5. Dokumente

![Dokumente-Tab](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/05_dokumente.png)

Der Dokumente-Tab verwaltet alle hochgeladenen Unterlagen.

**Upload:**
- **Drag & Drop** — Dateien (PDF, DOCX, etc.) einfach ins Fenster ziehen
- **Ordner-Import** — Ganze Ordner auf einmal importieren; PBP scannt rekursiv alle Dateien, erkennt Dokumenttypen automatisch und verarbeitet alles in einem Durchgang
- **OCR-Fallback** — Gescannte PDFs werden per OCR (pytesseract) erkannt; `.doc`-Dateien via antiword unterstuetzt

**Verwaltung:**
- **Bewerbungs-Verknuepfung** — Dokumente koennen direkt einer Bewerbung zugeordnet werden, mit durchsuchbaren Dropdowns
- **Bewerbungs-Querverweis** — Firma und Jobtitel pro Dokument sichtbar
- **Textvorschau** — Extrahierter Text direkt im Tab einsehbar
- **Analyse-Status** — Zeigt den Fortschritt der Dokumentenanalyse (z.B. ob ein Dokument bereits verarbeitet und ins Profil uebernommen wurde)
- **Loeschbar** — Dokumente koennen im Tab und per API geloescht werden
- **Paginierung** — Bei vielen Dokumenten uebersichtlich blaettern
- **SHA256-Duplikat-Erkennung** — Verhindert doppelte Uploads

### 6. Kalender

![Kalender-Tab](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/06_kalender.png)

Der Kalender-Tab bietet eine grafische Terminuebersicht mit voller CRUD-Funktionalitaet.

**Ansichten:**
- **Monats-Grid** — 7-Spalten-Tagesraster (Mo-So) als Hauptansicht
- **Wochen-Ansicht** — Detailansicht fuer die aktuelle Woche
- **Quartal-Ansicht** — Kompaktes Mini-Grid fuer 3 Monate
- **Halbjahres-Ansicht** — Kompaktes Mini-Grid fuer 6 Monate

**Kalender-Sidebar:**
Navigations-Sidebar mit Ansicht, Zeitraum und Filter-Kontrollen (Alle/Kommende/Vergangene).

**Termine verwalten (CRUD):**
- Termine erstellen, bearbeiten und loeschen mit Dauer, Kategorie und optionaler Bewerbungs-Verknuepfung
- Bestaetigungsdialog vor dem Loeschen

**Kategorien:**
- **System-Kategorien:** Bewerbung, Interview, Privat (vordefiniert)
- **Benutzerdefinierte Kategorien:** Frei erstellbar mit eigener Farbe und Einstellung, ob sie in Statistiken sichtbar sein sollen

**Navigation:**
- Klick auf einen Bewerbungstermin oeffnet das Dossier im Bewerbungen-Tab
- Klick auf einen privaten Termin oeffnet den Bearbeitungsdialog

**Weitere Funktionen:**
- **Kollisionserkennung** — Warnung bei ueberlappenden Terminen
- **.ics-Export** — Einzelne Termine oder alle Termine exportieren (RFC-5545-kompatibel, z.B. fuer Google Calendar, Outlook)
- **Private Eintraege** — Werden als "Geblockt" angezeigt und erscheinen nicht in Statistiken oder Aktivitaetslog

### 7. Statistiken

![Statistiken-Tab](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/07_statistiken.png)

Der Statistiken-Tab visualisiert deine Bewerbungsaktivitaeten mit 5 interaktiven Charts (Chart.js).

**Die 5 Charts:**
1. **Bewerbungs-Timeline** — Zeitlicher Verlauf deiner Bewerbungen
2. **Status-Donut** — Verteilung nach aktuellem Status (offen, beworben, Interview, Angebot, etc.)
3. **Quellen-Vergleich** — Welche Jobportale liefern die meisten Treffer/Bewerbungen?
4. **Fit-Score-Verteilung** — Wie gut passen die Stellen zu deinem Profil?
5. **Quellen-Detailvergleich** — Tiefere Analyse der einzelnen Quellen

**Unabhaengige Kontrollen:**
- **Gruppierung** — Taeglich, Woechentlich oder Monatlich (unabhaengig vom Zeitraum waehlbar)
- **Zeitraum** — 30 Tage, 90 Tage, 6 Monate, 12 Monate oder Alles

Beide Kontrollen sind unabhaengig voneinander einstellbar, sodass du z.B. woechentliche Gruppierung ueber 6 Monate oder taegliche Gruppierung ueber 30 Tage anzeigen kannst.

### 8. Einstellungen

![Einstellungen-Tab](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/08_einstellungen.png)

Der Einstellungen-Tab enthaelt alle Konfigurationsoptionen und Systemfunktionen.

**Bereiche:**

- **Quellen** — Aktive Jobportale auswaehlen und deaktivieren. Jede Quelle hat ein Geschwindigkeits-Badge (schnell/langsam), damit du weisst, welche Portale eine Browser-Automatisierung benoetigen.

- **System-Info** — Health-Dashboard mit Systemstatus, Versionsinfo und Laufzeitdaten

- **Datenschutz** — Datenfluss-Uebersicht: Wo werden welche Daten gespeichert? Welche Daten gehen an Claude? Transparente DSGVO-konforme Darstellung der Speicherorte.

- **Export & Backup:**
  - Komplett-Export als ZIP-Datei
  - Datenbank-Backup (SQLite)
  - Profil-Export und -Import (JSON) — zum Uebertragen auf einen anderen Rechner

- **Logs** — Runtime-Logs einsehen, um bei Problemen den Verlauf nachzuvollziehen

- **Gefahrenzone:**
  - Factory Reset — Setzt PBP komplett zurueck
  - Profil loeschen — Entfernt ein einzelnes Profil mit allen zugehoerigen Daten
  - Daten loeschen (DSGVO) — Gezielte Datenlöschung

---

## Multi-Profil

PBP unterstuetzt mehrere Profile auf einem Rechner. Jedes Profil hat eigene Daten — Berufserfahrung, Bewerbungen, Dokumente, Stellen und Einstellungen sind vollstaendig isoliert.

**Im Dashboard:**
Der Profil-Wechsler steht direkt in der Sidebar/Navigationsleiste. Ein Klick genuegt, um zwischen Profilen umzuschalten.

**Ueber Claude:**
- *"Zeige alle Profile"* — Profile auflisten
- *"Wechsle zu Profil XY"* — Aktives Profil wechseln
- *"Erstelle ein neues Profil fuer Anna"* — Neues Profil anlegen

Alle Endpunkte (Dokumente, Meetings, Bewerbungen, E-Mails, CV-Daten) pruefen das aktive Profil — ein Cross-Profile-Zugriff ist nicht moeglich.
