# MCP-Tools — Die 152 Werkzeuge von PBP

## Was ist MCP?

Das **Model Context Protocol (MCP)** ist ein offener Standard, der es
KI-Assistenten wie Claude ermoeglicht, auf lokale Werkzeuge und
Datenquellen zuzugreifen. PBP nutzt MCP um Claude Desktop mit **152
spezialisierten Tools** auszustatten — von der Profilverwaltung ueber
die Jobsuche bis hin zum Bewerbungs-Tracking.

Ergaenzt um **23 Prompts** (vorgefertigte Workflow-Starter wie
`ersterfassung_starten`, `kennlerngespraech_abschliessen`).

## Tool-Module

PBP teilt seine Tools in 11 Domain-Module auf:

| Modul | Tools | Schwerpunkt |
|---|---|---|
| **profil** | 16 | Profil-Verwaltung, Skills mit Zeitraeumen, Cluster |
| **dokumente** | 11 | Upload, Auto-Klassifikation, CV-Varianten |
| **jobs** | 16 | Stellen-Verwaltung, Scoring, Refetch |
| **bewerbungen** | 16 | Lifecycle, Status, Notizen |
| **suche** | 5 | Suchprofile, Suchkriterien, Blacklist |
| **kontakte** | 12 | Recruiter, Hiring Manager, Kategorien |
| **export_tools** | 6 | PDF/DOCX/ZIP/Bericht-Export |
| **analyse** | 18 | Fit, Keyword, Gehalt, Patterns |
| **workflows** | 4 | Workflow-Starter und Erfassung |
| **elwosa** | 6 | Live-Statusanzeige der lokalen AI |
| **system** | 3 | Capabilities, Diagnose, Grenze melden |

## Tools nach Funktion (Auswahl der wichtigsten)

### Profil

- `profil_status`, `profil_zusammenfassung`, `profil_bearbeiten`
- `profile_auflisten`, `profil_wechseln`, `neues_profil_erstellen`
- `skill_hinzufuegen`, `skill_zeitraum_hinzufuegen`, `skill_zeitraeume_anzeigen`
- `position_hinzufuegen`, `ausbildung_hinzufuegen`, `projekt_hinzufuegen`
- `profil_exportieren`, `profil_importieren`
- `profil_report_exportieren`

### Stellen

- `stellen_anzeigen`, `stelle_bearbeiten`, `stelle_manuell_anlegen`
  - **beta.71 (#645):** `stelle_bearbeiten` akzeptiert jetzt `url=...` —
    setzt `is_search_url` automatisch via `is_search_result_url()`.
- `stelle_bewerten` (Score), `stellen_bulk_bewerten`
  - **beta.74 (#646):** `stellen_bulk_bewerten` hat ein 90s-Wall-Clock-
    Budget mit `status='timeout'` statt stillem Haengen.
- `stellen_auto_aussortieren` (Profil-Match)
  - **beta.74 (#646):** Hard-Cap auf 10 Stellen/Lauf (war 50), 180s-
    Budget mit `status='teilweise'` und Teil-Ergebnis. Idempotent
    fortsetzbar — einfach erneut aufrufen.
- `stellenbeschreibung_nachladen` (#622, v1.7.0-beta.44)
  - **beta.71 (#645):** Sauberer Fehler-Pfad wenn URL fehlt oder
    Such-URL ist — verweist auf `stelle_bearbeiten(..., url=...)`.
- `stelle_vergleichen`, `stelle_mergen`, `aehnliche_stellen_finden`
- `fit_analyse`, `scoring_konfigurieren`, `scores_neu_berechnen`
- `jobsuche_starten`, `jobsuche_status`, `jobsuche_workflow_starten`

### Bewerbungen

- `bewerbung_erstellen`, `bewerbung_bearbeiten`, `bewerbung_loeschen`
- `bewerbung_status_aendern`, `bewerbung_notiz`
- `bewerbungen_anzeigen`, `bewerbung_details`
- `bewerbung_stelle_verknuepfen` / `entknuepfen`
- `bewerbung_zu_anfrage_konvertieren` (Recruiter-Inbound)
- `bewerbungsbericht_exportieren` (PDF/XLSX)
- `nachfass_planen`, `nachfass_anzeigen`
- `follow_up_erledigen`, `follow_up_verschieben`, `follow_up_hinfaellig`
- `kennlerngespraech_abschliessen`, `recruiter_anfrage_ablehnen`

### Dokumente

- `dokumente_zur_analyse`, `dokumente_batch_analysieren`
- `dokument_profil_extrahieren` (lokale AI extrahiert Skills/Stationen)
- `dokument_verknuepfen`, `dokument_entverknuepfen`, `dokument_loeschen`
- `dokumente_bulk_markieren`, `dokument_status_setzen`
- `bewerbungs_dokumente_erkennen`
- `lebenslauf_exportieren`, `lebenslauf_angepasst_exportieren`
- `anschreiben_exportieren`

### Kontakte (#607)

- `kontakt_anlegen`, `kontakt_bearbeiten`, `kontakt_loeschen`
- `kontakte_auflisten`, `kontakt_anzeigen`
- `kontakt_verknuepfen`, `kontakt_entknuepfen`, `kontakte_zu_bewerbung`
- `kontakt_kategorie_anlegen` / `bearbeiten` / `loeschen` / `auflisten`
- `kontakte_aus_bestand_importieren`

### Suche & Profile

- `suchkriterien_setzen`, `suchkriterien_anzeigen`, `suchkriterien_bearbeiten`
- `suchprofil_aktualisieren`, `suchprofil_lesen`, `suchprofile_auflisten`
- `blacklist_anwenden`, `blacklist_verwalten`
- `keyword_vorschlaege`, `jobtitel_verwalten`, `jobtitel_vorschlagen`
- `linkedin_browser_search`, `google_jobs_url`

### Analyse & Recherche

- `fit_analyse`, `skill_gap_analyse`, `lebenslauf_bewerten`
- `analyse_plan_erstellen`, `antwort_formulieren`
- `firmen_recherche`, `recherche_speichern`
- `branchen_trends`, `gehalt_extrahieren`, `gehalt_marktanalyse`
- `stilarchiv_speichern`, `stilarchiv_kontext`, `stilarchiv_outcome_setzen`
- `stil_auswertung`, `bewerbung_stil_tracken`

### Auto-Engine & Diagnose

- `pbp_capabilities`, `pbp_diagnose`, `pbp_grenze_melden`
- `scraper_diagnose`
- `extraktion_starten`, `extraktion_anwenden`,
  `extraktion_ergebnis_speichern`, `extraktions_verlauf`
- `erfassung_fortschritt_lesen`, `erfassung_fortschritt_speichern`
- `ersterfassung_starten`

### Mails

- `emails_anzeigen`, `email_verknuepfen`, `email_loeschen`

### Termine & Aufwand

- `meetings_anzeigen`, `meeting_hinzufuegen`, `meeting_bearbeiten`,
  `meeting_loeschen`
- `meeting_aufwand_setzen`, `aufwand_uebersicht`
- `kosten_erfassen`, `kosten_anzeigen`, `kosten_loeschen`

### Statistik & Vorschau

- `statistiken_abrufen`
- `scoring_vorschau`

### Elwosa (lokale AI Persoenlichkeit)

- `elwosa_lesen` — letzte Nachrichten lesen
- `elwosa_schreiben` — eine Linie posten (Tonfall-validiert)
- `elwosa_pause` — fuer X Minuten ruhig stellen
- `elwosa_tonfall` — Tonfall-Modus aendern
- `elwosa_linie_vorschlagen` — neue Linie zum Pool vorschlagen
- `elwosa_status` — Stimmung + Trigger-State

Mehr Details: [Elwosa](Elwosa).

### Workflow-Starter

- `workflow_starten` — generischer Start mit Workflow-ID
- `ablehnungs_muster` — Aussortier-Muster anwenden

### KI-Steuerung (seit beta.56 / #425)

- `ki_features_lesen` — aktueller Stand aller 8 KI-Feature-Toggles
  (Master + 7 Sub-Toggles)
- `ki_features_setzen(master=..., jobsuche=..., ...)` — partielles
  Update einzelner oder mehrerer Toggles

Beispiel: *„Schalt Coaching ab"* -> `ki_features_setzen(coaching=False)`.
Mehr unter [Lokale KI & KI-Steuerung](Lokale-KI).

### Diagnose & Telemetrie (seit beta.60 / #636)

- `pbp_diagnose` — Gesundheitscheck Profil/Suchkriterien/Stellen
- `pbp_mcp_diagnose(limit, nur_langsame, threshold_sec)` — letzte
  MCP-Tool-Calls + Dauer + Status + PID. Hilft bei Timeout-/Hang-
  Diagnose: wenn ein Tool in Claude Desktop in einen Timeout laeuft,
  hier nachsehen ob der Server den Call ueberhaupt empfangen hat und
  wie lange er gebraucht hat. Slow-Calls (>= 5s) werden zusaetzlich
  als WARNING ins Server-Log geschrieben.
- `pbp_grenze_melden` — Edge-Case-Reporter wenn Claude ein nicht-
  existierendes Tool braucht

### Bewerbungs-Datums-Editing (seit beta.60 / #631)

- `bewerbung_event_datum_setzen(event_id, neues_datum, bewerbung_id)`
  — Korrigiert das Datum eines Status-Wechsel-Events nachtraeglich
  (z.B. „abgelehnt am 15.04." statt „abgelehnt am heute"). Akzeptiert
  YYYY-MM-DD, DD.MM.YYYY und ISO-Timestamps.

### Doku-Verarbeitung (seit beta.58 / #634)

Neuer Sammel-Prompt **`/dokumente_verarbeiten`** der klassifiziert
und routet:
- A) Profil-relevant (CV/Zeugnis) -> Profil-Erweiterung
- B) Mail-Korrespondenz (Absage/Einladung) -> Status-Update +
  Verknuepfung
- C) Bewerbungs-Anhang (firmen-spezifisches Anschreiben) -> verknuepfen
- D) Termin-Bestaetigung -> Termin anlegen

`/profil_erweiterung` bleibt fuer reine Profil-Power-User. Mehr unter
[Profil aus Dokumenten](Profil-aus-Dokumenten).

## Ablebnungs-Muster und Bulk-Ops (#514 Anti-DB-Bypass)

Claude darf NICHT direkt in die SQLite schreiben. Alle Mutationen
laufen ueber MCP-Tools, damit Lifecycle (Audit, dismiss_counts,
Lerneffekt, Statistik) konsistent durchlaeuft.

`pbp_capabilities` und `pbp_grenze_melden` decken Edge-Cases ab —
wenn Claude eine Operation ausfuehren will fuer die es kein Tool gibt,
meldet es das ueber `pbp_grenze_melden` zurueck und wir ergaenzen das
Tool.

## Mit Claude

> *„Welche Tools hast du?"*
> *„pbp_capabilities"*
> *„Verwende stelle_bewerten fuer S-0042"*
