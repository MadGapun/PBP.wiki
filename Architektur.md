# Architektur

## Systemuebersicht

PBP laeuft als lokaler MCP-Server, der ueber das `stdio`-Protokoll mit Claude Desktop kommuniziert. Das Web-Dashboard bietet eine Browser-Oberflaeche fuer Visualisierung und Interaktion.

```
Claude Desktop / claude.ai
    |
    | stdio (MCP Protocol)
    v
server.py (FastMCP, Composition Root)
    |
    |---> tools/            <-- 92 Tools in 8 Modulen
    |---> prompts.py        <-- 18 Prompts (Workflows)
    |---> resources.py      <-- 6 Resources
    |
    |---> services/         <-- Service-Layer (Profil, Suche, Workspace, E-Mail, Geocoding, Scoring)
    |---> database.py       <-- SQLite (33 Tabellen, WAL, Schema v28)
    |---> dashboard.py      <-- FastAPI :8200, 100+ API-Endpoints
    |---> export.py         <-- Lebenslauf + Anschreiben (PDF/DOCX)
    +---> job_scraper/      <-- 24 Quellen (17 aktiv liefernd)
              |-- bundesagentur.py       (REST API)
              |-- stepstone.py           (Playwright)
              |-- hays.py                (Sitemap + JSON-LD)
              |-- freelancermap.py       (httpx + Playwright Fallback)
              |-- freelance_de.py        (HTML Scraping)
              |-- indeed.py              (Playwright)
              |-- monster.py             (Playwright)
              |-- ingenieur_de.py        (HTML Scraping)
              |-- heise_jobs.py          (HTML + JSON-LD)
              |-- gulp.py                (HTML + JSON-LD)
              |-- solcom.py              (HTML + JSON-LD)
              |-- stellenanzeigen_de.py  (HTML + JSON-LD)
              |-- jobware.py             (HTML + JSON-LD)
              |-- ferchau.py             (HTML + JSON-LD)
              +-- kimeta.py              (HTML Scraping)
```

### Kernkomponenten

| Komponente | Aufgabe |
|-----------|---------|
| **server.py** | Composition Root -- startet den MCP-Server, registriert Tools, Prompts und Resources |
| **tools/** | 92 MCP-Tools in 8 Modulen (Profil, Dokumente, Jobsuche, Bewerbungen, Analyse, Export, Suche, Workflows) |
| **services/** | Geschaeftslogik -- Profilverwaltung, Stellensuche, Workspace, E-Mail-Parsing, Geocoding, Scoring |
| **database.py** | SQLite-Zugriff mit WAL-Mode, Schema-Migration, 33 Tabellen |
| **dashboard.py** | FastAPI-Webserver auf Port 8200 mit 100+ REST-Endpoints fuer das React-Frontend |
| **export.py** | Dokumenten-Export: Lebenslauf und Anschreiben als PDF, DOCX, Markdown oder Klartext |
| **job_scraper/** | 24 Scraper-Adapter (REST API, HTML Scraping, Playwright, JSON-LD) |

---

## Technologie-Stack

| Komponente | Technologie |
|-----------|-------------|
| **MCP Framework** | [FastMCP](https://github.com/jlowin/fastmcp) >= 2.0 |
| **Web Framework** | [FastAPI](https://fastapi.tiangolo.com/) >= 0.115 |
| **ASGI Server** | [Uvicorn](https://www.uvicorn.org/) >= 0.30 |
| **Datenbank** | SQLite (WAL Mode) |
| **PDF Export** | [fpdf2](https://github.com/py-pdf/fpdf2) >= 2.7 |
| **Word Export** | [python-docx](https://python-docx.readthedocs.io/) >= 1.1 |
| **PDF Import** | [pypdf](https://github.com/py-pdf/pypdf) >= 4.0 |
| **Geocoding** | [geopy](https://geopy.readthedocs.io/) >= 2.4 (Nominatim/OpenStreetMap) |
| **HTTP Client** | [httpx](https://www.python-httpx.org/) >= 0.27 |
| **HTML Parsing** | [BeautifulSoup4](https://www.crummy.com/software/BeautifulSoup/) >= 4.12 |
| **Browser Automation** | [Playwright](https://playwright.dev/python/) >= 1.40 |
| **E-Mail Parsing (.msg)** | [extract-msg](https://github.com/TeamMsgExtractor/msg-extractor) >= 0.48 |
| **Kalender Parsing (.ics)** | [icalendar](https://github.com/collective/icalendar) >= 5.0 |
| **Laufzeit** | Python >= 3.11 |

---

## Datenbank

**SQLite** mit WAL-Mode, **33 Tabellen**, **Schema v28**.

Alle Daten werden lokal in einer einzigen Datei (`pbp.db`) gespeichert. Kein Server, kein Cloud-Speicher.

### Tabellen-Uebersicht

| Tabelle | Beschreibung |
|---------|-------------|
| `profile` | Bewerberprofil + Praeferenzen (Multi-Profil-faehig) |
| `positions` | Berufserfahrung |
| `projects` | STAR-Projekte (verknuepft mit positions) |
| `education` | Ausbildung |
| `skills` | Kompetenzen (5 Kategorien, Level, Aktualitaet) |
| `documents` | Hochgeladene Dokumente (auto-verknuepfbar mit Bewerbungen) |
| `extraction_history` | Extraktions-Verlauf |
| `jobs` | Stellenangebote (15+ Quellen, `is_pinned`, `lat`/`lon` fuer Geocoding) |
| `applications` | Bewerbungen (11 Status-Stufen inkl. `in_vorbereitung`, `source`) |
| `application_events` | Bewerbungs-Timeline + Gespraechsnotizen + Dokument-Events |
| `application_emails` | Importierte E-Mails mit Parsing-Ergebnis und Status-Erkennung |
| `application_meetings` | Termine mit Datum, Meeting-URL, Plattform-Erkennung |
| `search_criteria` | Suchfilter (inkl. `standort_lat`/`standort_lon` fuer Geocoding) |
| `blacklist` | Ausschlussliste (nur `firma`/`keyword`) |
| `background_jobs` | Async-Tasks |
| `follow_ups` | Nachfass-Erinnerungen |
| `user_preferences` | Benutzereinstellungen |
| `suggested_job_titles` | Vorgeschlagene Jobtitel |
| `settings` | Konfiguration |
| `dismiss_reasons` | Ablehnungsgruende (lernend, mit Nutzungszaehler) |
| `scoring_config` | Konfigurierbare Scoring-Regler |
| `meeting_categories` | Benutzerdefinierte Termin-Kategorien mit Farbe |

> **Hinweis:** Die Tabelle zeigt 22 der 33 Tabellen. Die restlichen sind interne Verwaltungstabellen (Schema-Versioning, Migrationen etc.).

---

## Datenspeicherung

Die Daten werden plattformabhaengig in folgenden Verzeichnissen gespeichert:

### Windows

```
%LOCALAPPDATA%\BewerbungsAssistent\
|-- python\          <-- Embedded Python (vom Installer)
|-- src\             <-- PBP Source Code (vom Installer)
|-- pbp.db           <-- Datenbank (Profil, Jobs, Bewerbungen)
|-- dokumente\       <-- Hochgeladene Dokumente
|-- export\          <-- Generierte Lebenslaeufe und Anschreiben
+-- logs\            <-- Protokolle
```

### macOS / Linux

```
~/.bewerbungs-assistent/
|-- pbp.db           <-- Datenbank
|-- dokumente\       <-- Hochgeladene Dokumente
|-- export\          <-- Generierte Lebenslaeufe und Anschreiben
+-- logs\            <-- Protokolle
```

---

## Tests

PBP hat eine umfangreiche Testsuite mit **537 Tests**, die in ca. 40 Sekunden durchlaufen.

### Tests ausfuehren

```bash
# Setup (einmalig)
pip install -e ".[all,dev]"
playwright install chromium

# Alle Tests ausfuehren
python -m pytest tests/ -v

# 537 Tests, ~40 Sekunden
```

### Was getestet wird

- **Unit Tests** -- Einzelne Tools, Services und Datenbank-Operationen
- **Integrationstests** -- Zusammenspiel von Tools, Services und Datenbank
- **Scraper-Tests** -- Jobportal-Anbindungen mit Mock-Responses
- **Export-Tests** -- PDF/DOCX-Generierung
- **Dashboard-Tests** -- API-Endpoints des FastAPI-Servers
