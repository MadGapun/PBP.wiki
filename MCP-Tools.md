# MCP-Tools -- Die 73 Werkzeuge von PBP

## Was ist MCP?

Das **Model Context Protocol (MCP)** ist ein offener Standard, der es KI-Assistenten wie Claude ermoeglicht, auf lokale Werkzeuge und Datenquellen zuzugreifen. PBP nutzt MCP, um Claude Desktop mit 73 spezialisierten Tools auszustatten -- von der Profilverwaltung ueber die Jobsuche bis hin zum Bewerbungs-Tracking.

### So funktioniert es

1. PBP registriert seine Tools beim Start als MCP-Server
2. Claude Desktop verbindet sich automatisch ueber das `stdio`-Protokoll
3. Wenn du mit Claude sprichst, waehlt Claude **selbststaendig** die passenden Tools aus -- du musst keine Befehle kennen

> **Wichtig:** Du rufst Tools niemals manuell auf. Sage einfach, was du moechtest -- z.B. *"Zeig mir mein Profil"* oder *"Suche Python-Stellen in Hamburg"* -- und Claude nutzt automatisch die richtigen Werkzeuge.

---

## 92 Tools in 8 Modulen

### Profilverwaltung (16 Tools)

Profil, Multi-Profil, Erfassung, Jobtitel

| Tool | Beschreibung |
|------|-------------|
| `profil_status` | Profilstatus und Uebersicht |
| `profil_zusammenfassung` | Vollstaendige Profilzusammenfassung |
| `profil_erstellen` | Profil anlegen oder aktualisieren |
| `profil_bearbeiten` | Einzelne Bereiche bearbeiten (hinzufuegen, aendern, loeschen) |
| `position_hinzufuegen` | Berufserfahrung hinzufuegen |
| `projekt_hinzufuegen` | STAR-Projekt zu einer Position |
| `ausbildung_hinzufuegen` | Ausbildungseintrag anlegen |
| `skill_hinzufuegen` | Kompetenz mit Level und Kategorie |
| `profile_auflisten` | Alle Profile auflisten |
| `profil_wechseln` | Aktives Profil wechseln |
| `neues_profil_erstellen` | Neues leeres Profil anlegen |
| `profil_loeschen` | Profil loeschen (mit Auto-Switch) |
| `erfassung_fortschritt_lesen` | Ersterfassungs-Fortschritt |
| `erfassung_fortschritt_speichern` | Fortschritt pro Bereich speichern |
| `jobtitel_vorschlagen` | Passende Jobtitel aus Profil ableiten |
| `jobtitel_verwalten` | Jobtitel bearbeiten/loeschen/deaktivieren |

---

### Dokumente (12 Tools)

Upload, Extraktion, Import/Export

| Tool | Beschreibung |
|------|-------------|
| `dokument_profil_extrahieren` | Profildaten aus Dokument extrahieren |
| `dokumente_zur_analyse` | Analysierbare Dokumente auflisten |
| `extraktion_starten` | Dokument-Analyse starten |
| `extraktion_ergebnis_speichern` | Ergebnis zwischenspeichern |
| `extraktion_anwenden` | Daten auf Profil anwenden |
| `extraktions_verlauf` | Historie aller Extraktionen |
| `analyse_plan_erstellen` | Vorab-Plan fuer Batch-Analyse |
| `dokumente_batch_analysieren` | Effiziente Batch-Analyse |
| `dokumente_bulk_markieren` | Bulk-Markierung als analysiert |
| `bewerbungs_dokumente_erkennen` | Firmen aus Dateinamen erkennen |
| `profil_exportieren` | Profil als JSON-Backup |
| `profil_importieren` | Profil aus JSON-Backup |

---

### Jobsuche (6 Tools)

Suche, Bewertung, Analyse

| Tool | Beschreibung |
|------|-------------|
| `jobsuche_starten` | Multi-Quellen Stellensuche |
| `jobsuche_status` | Suchfortschritt abfragen |
| `stellen_anzeigen` | Jobs mit Filter und Scoring |
| `stelle_bewerten` | Job als passend/unpassend markieren |
| `fit_analyse` | Detaillierte Fit-Analyse |
| `stelle_manuell_anlegen` | Stelle manuell anlegen (z.B. von externen Portalen) |

---

### Bewerbungen (8 Tools)

Tracking, Bearbeitung und Statistiken

| Tool | Beschreibung |
|------|-------------|
| `bewerbung_erstellen` | Neue Bewerbung anlegen (inkl. manueller Job-Eintrag) |
| `bewerbung_status_aendern` | Status aktualisieren |
| `bewerbung_bearbeiten` | Bewerbung bearbeiten (Firma, Stelle, Status, Notizen) |
| `bewerbung_loeschen` | Bewerbung loeschen (mit Bestaetigung) |
| `bewerbung_notiz` | Gespraechsnotiz hinzufuegen |
| `bewerbung_details` | Detailansicht mit Timeline und Stellenbeschreibung |
| `bewerbungen_anzeigen` | Alle Bewerbungen mit Statistiken |
| `statistiken_abrufen` | Conversion Rates und Uebersicht |

---

### Analyse (13 Tools)

Gehalt, Trends, Skill-Gap, Follow-ups, Coaching, Scoring

| Tool | Beschreibung |
|------|-------------|
| `gehalt_extrahieren` | Gehalt aus Stellenbeschreibung |
| `gehalt_marktanalyse` | Gehaltsstatistiken ueber alle Stellen |
| `firmen_recherche` | Firmendaten aggregieren |
| `branchen_trends` | Gefragte Skills und Technologien |
| `nachfass_planen` | Follow-up-Erinnerung planen |
| `nachfass_anzeigen` | Alle Follow-ups zeigen |
| `bewerbung_stil_tracken` | A/B-Tracking fuer Anschreiben |
| `skill_gap_analyse` | Skill-Gap zwischen Profil und Stelle |
| `ablehnungs_muster` | Ablehnungs-Analyse und Empfehlungen |
| `antwort_formulieren` | Kontext fuer Recruiter-Antwort generieren |
| `dokument_verknuepfen` | Dokument mit Bewerbung verknuepfen |
| `scoring_konfigurieren` | Scoring-Regler einstellen (Stellentyp, Remote, Entfernung, Gehalt) |
| `scoring_vorschau` | Score-Berechnung fuer eine Stelle im Detail anzeigen |

---

### Export (5 Tools)

Lebenslauf, Analyse, Anschreiben, Bericht

| Tool | Beschreibung |
|------|-------------|
| `lebenslauf_exportieren` | Standard-CV als PDF/DOCX/MD/TXT |
| `lebenslauf_angepasst_exportieren` | Stellenspezifischer ATS-konformer CV |
| `lebenslauf_bewerten` | 3-Perspektiven-Analyse (Personalberater, ATS, Recruiter) |
| `anschreiben_exportieren` | Anschreiben als PDF/DOCX/MD/TXT |
| `bewerbungsbericht_exportieren` | Professioneller Bericht mit Executive Summary und PBP-Branding |

---

### Suche & Einstellungen (4 Tools)

| Tool | Beschreibung |
|------|-------------|
| `suchkriterien_setzen` | Keywords, Filter und Standort konfigurieren (inkl. Geocoding) |
| `suchkriterien_bearbeiten` | Einzelne Keywords hinzufuegen/entfernen |
| `suchkriterien_anzeigen` | Aktuelle Suchkriterien anzeigen |
| `blacklist_verwalten` | Firmen/Keywords ausschliessen |

---

### Workflows (3 Tools)

Workflow-Starter

| Tool | Beschreibung |
|------|-------------|
| `workflow_starten` | Universeller Workflow-Starter (alle 16 Workflows) |
| `jobsuche_workflow_starten` | Direkter Einstieg Jobsuche |
| `ersterfassung_starten` | Direkter Einstieg Ersterfassung |

---

## 6 Resources

Resources sind schreibgeschuetzte Datenquellen, die Claude automatisch abrufen kann, um Kontext zu erhalten:

| URI | Beschreibung |
|-----|-------------|
| `profil://aktuell` | Vollstaendiges Bewerberprofil |
| `jobs://aktiv` | Aktive Stellenangebote (nach Score) |
| `jobs://aussortiert` | Aussortierte Jobs mit Begruendung |
| `bewerbungen://alle` | Alle Bewerbungen mit Status |
| `bewerbungen://statistik` | Bewerbungsstatistiken |
| `config://suchkriterien` | Aktuelle Sucheinstellungen |

---

## Hinweise

- **Keine manuelle Bedienung noetig** -- Claude waehlt die passenden Tools automatisch basierend auf deinen Anfragen aus
- Alle Tools arbeiten mit der lokalen SQLite-Datenbank -- deine Daten verlassen niemals deinen Rechner
- Die Tools sind ueber das MCP-Protokoll (`stdio`) mit Claude Desktop verbunden
- PBP stellt zusaetzlich 18 vorgefertigte Workflows (Prompts) bereit, die komplexe Ablaeufe wie Interview-Simulation oder gefuehrte Bewerbung als Gesamtpaket starten

---

## v1.6.3 / #514 — Anti-DB-Bypass-Pattern

Drei Tools die verhindern dass Claude bei groesseren Datenmengen die PBP-Lifecycle-Logik durch direkte SQLite-Writes umgeht.

### `stellen_bulk_bewerten`

Filter-basiertes Bulk-Aussortieren mit `dry_run=True` Default. Real-Case: 500 Stellen, hunderte mit falschem Fachgebiet — anstatt 200 Einzelaufrufe in einem Tool-Call.

**Filter (kombinierbar mit AND-Logik):**

| Parameter | Bedeutung |
|---|---|
| `min_score` / `max_score` | Score-Bereich |
| `min_alter_tage` / `max_alter_tage` | Relativ zu `found_at` |
| `quelle` | Quelle als String (z.B. `bundesagentur`) |
| `firma` | Case-insensitive Substring-Match |
| `titel_enthaelt` | AND-Liste — Titel muss ALLE Begriffe enthalten |
| `titel_enthaelt_nicht` | NOR-Liste — Titel darf KEINEN davon enthalten |
| `beschreibung_enthaelt_nicht` | NOR-Liste fuer Description (Fachgebiets-Aussortierung) |
| `max_treffer` | Harter Cap auf die Anzahl Treffer |

**Beispiel:**

```
stellen_bulk_bewerten(
    bewertung='passt_nicht',
    gruende=['falsches_fachgebiet'],
    titel_enthaelt_nicht=['Pflege', 'Vertrieb'],
    dry_run=True   # erst pruefen!
)
```

**dry_run=True ist Default** und bewusst nicht verhandelbar — bei Bulk-Operationen trifft der Filter sonst zu viel. Workflow ist immer: erst `dry_run=True`, Vorschau pruefen, dann `dry_run=False`.

### `pbp_capabilities`

Read-only Meta-Tool das eine kuratierte Uebersicht aller PBP-Faehigkeiten in 10 Kategorien liefert: profil, jobsuche, bewerbungen, dokumente, kalender, analyse, export, workflows, einstellungen, system.

```
pbp_capabilities()                 # Uebersicht aller Kategorien
pbp_capabilities('jobsuche')       # Konkrete Tool-Liste der Kategorie
```

Verhindert dass Claude auf Filesystem/sqlite-MCP/Direct-DB ausweicht weil unklar ist was PBP kann.

### `pbp_grenze_melden`

Wenn PBP fuer einen Use-Case kein passendes Tool hat — anstatt still durch DB-Bypass „loesen" — wird die Grenze hier strukturiert gemeldet:

1. Loggt nach `data/limitations.log`
2. Liefert vorausgefuellten GitHub-Issue-Body
3. Schlaegt sauberen Workaround vor (meist: „im Dashboard manuell durchfuehren")

```
pbp_grenze_melden(
    was_versucht='Alle Bewerbungen aus 2024 archivieren',
    warum_pbp_nicht_passt='bewerbungen_bulk_status_aendern existiert nicht',
    vorschlag='Bulk-Status mit Filter aelter_als'
)
```

Damit wird jede unbedeckte Tool-Luecke ueber Zeit zu einem GitHub-Issue und damit zu einem zukuenftigen Tool.

### Server-Instructions

PBP-MCP sendet beim Initialize-Handshake an Claude einen knappen Anti-Bypass-Prompt mit Verweis auf die zwei Discovery-Tools. Damit ist der Hinweis Teil des System-Kontextes fuer den PBP-MCP, nicht erst Reaktion auf einen Workaround-Versuch.
