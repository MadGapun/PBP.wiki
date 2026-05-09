# Jobportale

PBP hat **34 Jobportale konfiguriert**. Du brauchst fuer die meisten
keinen Account — Quellen sind oeffentlich zugaenglich. Ausnahmen sind
LinkedIn und XING (Cookie-basiert) sowie einige Workday-Tenants
(Direkt-URL).

> **Wichtig:** Tote oder schweigsame Quellen werden NICHT heimlich
> entfernt. Sie bleiben ausgegraut sichtbar mit Auto-Reactivate-Backoff
> (24h/48h/72h/168h). So weisst du wo der Chrome-Extension-Workaround
> noch gebraucht wird.

## Schnelle Quellen (HTTP/API, parallel, < 10s)

| Quelle | Beschreibung |
|---|---|
| `bundesagentur` | Bundesagentur fuer Arbeit (offizielle API) |
| `arbeitnow` | Arbeitnow (Remote, EU) |
| `remoteok` | RemoteOK (Remote, global) |
| `remotive` | Remotive (Remote, global) |
| `himalayas` | Himalayas (Remote, global) |
| `greenhouse` | Greenhouse Boards (Tech-Firmen) |
| `workable` | Workable Public Postings |
| `personio` | Personio (DACH-Mittelstand) |

## Etablierte Portale (Scraper-basiert)

| Quelle | Schwerpunkt |
|---|---|
| `stepstone` | StepStone — DACH, breite Branchen |
| `monster` | Monster — international |
| `indeed` | Indeed — Aggregator, viele Branchen |
| `xing` | XING — DACH, Tech + Mittelstand |
| `linkedin` | LinkedIn — international, Login noetig |
| `stellenanzeigen_de` | Stellenanzeigen.de — DACH-Allrounder |
| `kimeta` | Kimeta — DACH-Aggregator |
| `jobware` | Jobware — DACH |
| `meinestadt` | meinestadt.de — Regional |

## Tech & Engineering

| Quelle | Schwerpunkt |
|---|---|
| `heise_jobs` | Heise Jobs — IT, Engineering |
| `ingenieur_de` | ingenieur.de (VDI) — Maschinenbau, Engineering |
| `workday_dax` | Workday-DAX-Cluster (#590) — Konzern-Bewerbungen |
| `ferchau` | FERCHAU — Engineering Dienstleister |

## Freelance

| Quelle | Schwerpunkt |
|---|---|
| `freelance_de` | freelance.de — DACH, Tech-lastig |
| `freelancermap` | Freelancermap — DACH, Tech + Engineering |
| `gulp` | GULP — DACH, Tech + Sales |
| `solcom` | SOLCOM — DACH, Tech-Dienstleister |
| `hays` | Hays — Recruitment/Vermittlung |

## Studenten / Praktikum / Berufseinstieg

| Quelle | Schwerpunkt |
|---|---|
| `studentjob` | StudentJob.de — Werkstudent + Praktikum |
| `praktikum_de` | Praktikum.de — Praktika |
| `berufsstart` | Berufsstart.de — Trainees + Junior |

## JobSpy-Aggregator

JobSpy ist eine Python-Library die mehrere Boards parallel abfragt. PBP
nutzt sie als zusaetzlichen Kanal:

| Quelle | Schwerpunkt |
|---|---|
| `jobspy_indeed` | Indeed.de via JobSpy |
| `jobspy_linkedin` | LinkedIn via JobSpy |
| `jobspy_glassdoor` | Glassdoor via JobSpy |
| `jobspy_google` | Google Jobs via JobSpy |

## Browser-only

| Quelle | Schwerpunkt |
|---|---|
| `google_jobs` | Google Jobs (via Chrome Browser-Erweiterung) |

## Profile-Cluster-Empfehlungen (#590)

Die [Profile-Cluster](Profile-Cluster) bestimmen welche Quellen
primaer empfohlen werden:

- **student / service / trade**: Bundesagentur, meinestadt, regionale
- **tech_junior / tech_senior**: Greenhouse, RemoteOK, Workday-DAX,
  StepStone, jobspy_*
- **engineering_senior**: VDI, ingenieur.de, Workday-DAX, Hays
- **freelance**: freelance.de, freelancermap, GULP, SOLCOM
- **executive**: Hays, Personio, LinkedIn, XING

## Auto-Reactivate (#590)

Wenn ein Scraper 3-mal in Folge nichts liefert, wird er pausiert:

- Pause 1: 24h
- Pause 2: 48h
- Pause 3: 72h
- Pause 4+: 168h (1 Woche)

Bei einem erfolgreichen Lauf wird der Counter zurueckgesetzt.

## Chrome-Extension-Fallback

Fuer Quellen die durch Cookie-Walls / Bot-Detection nicht gut scrapbar
sind, gibt es eine Chrome-Browser-Erweiterung. Du oeffnest die
Stellen-Seite manuell, ein Klick zieht die Stelle in PBP.

## Mit Claude

> *„Jobsuche starten"*
> *„Welche Quellen sind aktiv?"*
> *„scraper_diagnose fuer linkedin"*
> *„Empfohlene Quellen fuer mein Profile-Cluster"*
