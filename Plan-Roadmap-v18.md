# Plan J — Roadmap v1.8 (Plugin-Plattform & Integrationen)

> Issue-Level-Detail zu Cluster J aus dem [Master-Plan](Master-Plan).
> Stand: 2026-07-14 — **v1.8-Planungswelle**: Architektur-Entwurf (Entscheidungen D1–D5),
> J1 auf das Externe-Prozesse-Modell praezisiert, Beta-Fahrplan beta.0–beta.3,
> Komponenten-Framework (I10/E19) als beta.0-Schnitt verlinkt. Davor: 2026-06-13 (J8 aufgenommen).
>
> **Neuzuschnitt vom 02.10.2026:** Version 1.8 ist jetzt das **Auto-Update-Release** (#1093), die ELWOSA-Linie heißt **Version 2.0**. Dieser Plan beschreibt die Plugin-Plattform und die Integrationen, die in den 1.8.0-Betas geliefert wurden (J1, J2, J4.1, J5, I10, E19, Quellen-Welle) — das bleibt 1.8, ebenso J13 (#1275). Die noch offenen Punkte dieses Plans (J3, J4.2/J4.3, J6, J7, J8, J9) liegen jetzt in **v2.0**. Gültige Zuordnung: Abschnitt „Neuzuschnitt 1.8 / 2.0“ im [Master-Plan](Master-Plan).
>
> **Explizit User-Vorgabe (in CLAUDE.md):** Diese Features sollen als **Plug-Ins** kommen, nicht als Kern-Code. Erst muss die Plugin-Plattform stehen (J1), dann werden die einzelnen Integrationen drauf gebaut.

## Status-Zusammenfassung

**beta.0–beta.4 sind veroeffentlicht (2026-07-14):** I10 + E19 + A21 ✅ (beta.0/1), J1 + C23 + B24 ✅ (beta.2), J2 + J4.1 ✅ (beta.3), **J5 ✅ (beta.4)** — alle J-Feature-Betas des Fahrplans geliefert; Doku: [Plugins](Plugins). Weiter geht es mit den Kern-Wellen (B/F/D/J8) nach User-Prio. v1.7.7 ist Stable — v1.8 laeuft als Beta-Linie
(GitHub-**Prerelease**, `--latest` bleibt auf v1.7.7). Erster Schritt war die
**Planungswelle 2026-07-14** (dieses Dokument + [Master-Plan-Optimierung](Master-Plan-Optimierung)
Abschnitt v1.8): erst Architektur festziehen, dann beta.0 schneiden.

---

## Architektur-Entscheidungen (Entwurf 2026-07-14 — zur Diskussion in #504/#751)

Diese fuenf Entscheidungen sind der Vorschlag aus der Planungswelle. Sie werden
erst mit dem ersten beta-Release verbindlich; Einwaende bitte in den Issues.

### D1 — Plugins sind EXTERNE Prozesse gegen eine versionierte Ingest-API. Kein Code-Loading.

PBP laedt niemals fremden Code in den eigenen Prozess (kein `import`-Plugin-System,
kein Marketplace-Code-Download). Ein „Plugin" ist ein externes Programm — ein
Thunderbird-Add-on, ein Outlook-Add-in, ein Watch-Folder-Skript — das ueber eine
**versionierte lokale REST-API** (`/api/v1/ingest/...`) mit PBP spricht.

- **Sandbox by architecture** (J1.4): kein Direkt-DB-Zugriff ist keine Policy,
  sondern physisch unmoeglich — Plugins kennen nur die API.
- Absturz/Fehlverhalten eines Plugins kann PBP nicht mitreissen.
- Sprachfrei: Add-ons in JS, Skripte in Python/PowerShell — egal.
- Konsequenz: „Plugin-Discovery + Loading" (alt J1.3) wird zu **Registrierung/Pairing** (neu, siehe D3).

### D2 — Komponenten (I10) sind NICHT Plugins (J1). Zwei Mechaniken, eine UI-Heimat.

| | Komponente (I10, #751) | Plugin (J1, #504) |
|---|---|---|
| Was | Lokales Binary/Runtime/Modell, das eine PBP-**Kern**-Funktion freischaltet | Externes Programm, das PBP **zubringt** oder von PBP **abnimmt** |
| Beispiele | Tesseract-OCR (E19), perspektivisch Playwright-Browser (#656) | Thunderbird-Add-on (J2), Outlook (J3), Newsletter-Skript (J5) |
| Richtung | PBP ruft die Komponente auf (subprocess) | Das Plugin ruft PBP auf (REST) |
| Installation | PBP bietet Download **on-demand** an, nie ohne Zustimmung | User installiert extern (Add-on-Store, Skript), koppelt per Pairing |
| Praezedenzfall | Ollama (bleibt eigenstaendig verwaltet, wird in der UI nur mit-angezeigt) | — |

Gemeinsame UI-Heimat: **Settings-Tab „Erweiterungen"** mit zwei Sektionen
(Komponenten / Gekoppelte Plugins). Getrennte Mechanik, ein Ort fuer den User.

### D3 — Kopplung per API-Key-Pairing statt Discovery.

Plugin-Registrierung laeuft wie Geraete-Kopplung: User erzeugt in den
Einstellungen einen **Pairing-Code/API-Key** (lokal generiert, pro Plugin),
traegt ihn im Plugin ein, fertig. Die „Erweiterungen"-UI zeigt pro Key:
Name, Capabilities, letzter Ingest, Widerruf-Button. Die API bindet an
`127.0.0.1` (wie das Dashboard) — kein Netz-Exposure.

### D4 — Capability-Manifest + Semver auf der Ingest-API.

Jedes Plugin deklariert sich beim Pairing mit einem **Manifest** (`pbp-plugin.json`):
`name`, `version`, `ingest_api: "^1"`, `capabilities` (z.B. `ingest:email`,
`ingest:job`, `export:calendar`), `beschreibung`. PBP prueft die API-Major-Version
beim Pairing UND bei jedem Call. Die Ingest-API `v1` wird mit dem 1.8-Stable
**eingefroren** — Breaking Changes danach nur als `/api/v2/` parallel.

### D5 — Ehrliche Einordnung: J6/J8 sind Kern-Features, J7 ist Content-Pipeline.

Interview-Training (J6) und Branchen-Radar (J8) docken tief an Profil, Stellen
und Lokale-KI-Routing an — als „Plugin" wuerden sie nur eine kuenstliche API-Schicht
erzwingen. Sie bleiben Kern-Features und bekommen eigene Wellen. J7
(Community-Tagesimpulse) ist eine Content-Pipeline ueber GitHub-Issues, kein
Code-Plugin. Die User-Vorgabe „als Plug-Ins, nicht Kern-Code" zielt auf die
**Mail-/Kalender-/Newsletter-Integrationen (J2–J5)** — und genau die laufen ueber D1.

---

## Beta-Fahrplan (Entwurf — jede Beta ist ein GitHub-Prerelease, `--latest` bleibt 1.7.7)

| Beta | Inhalt | Positionen |
|---|---|---|
| **beta.0** ✅ 2026-07-14 | **Komponenten-Framework + Auto-OCR end-to-end**: Schema v49 (`components`-Status), Registry, REST+MCP-Tools (185), Settings-Tab „Erweiterungen", On-Demand-Angebot beim Scan-PDF-Import, Tesseract als erste Komponente (+deu-Sprachpaket automatisch), `dokument_ocr_ausfuehren`, Deinstaller entfernt Komponenten mit; Beipack: PII-Altbestand-Sweep | I10 (#751) ✅, E19 (#750-T2) ✅, A21 (#758) ✅ |
| **beta.2** ✅ 2026-07-14 (Tag beta.2; „beta.1" war der PDFium-Hotfix) | **Ingest-API v1 + Pairing**: `/api/v1/ingest/ping\|email\|job`, Manifest-Format (^1-Semver), API-Key sha256 + Einmal-Anzeige + Widerruf in „Erweiterungen", Referenz-Plugin Watch-Folder (deckt J2.3-Alternative ab), MCP `plugins_anzeigen`; parallel Daten-Haertung: Volltext-Snapshot (C23) + Nachhol-Step (B24), Schema v50. Doku: [Plugins](Plugins) | J1.1–J1.6 (#504) ✅, C23 (#687) ✅, B24 (#688) ✅ |
| **beta.3** ✅ 2026-07-14 | **Erste echte Integrationen**: Thunderbird-Add-on „An PBP senden" (`plugins/thunderbird-pbp/`, Thread via Mehrfachauswahl, byte-treu, Options+Ping); ics-Export RFC-5545-gehaertet (Escaping+Folding, `services/ics_service.py`) + MCP `termine_ics_exportieren` | J2 (#478) ✅, J4.1 (#481) ✅ |
| **beta.4** ✅ 2026-07-14 | **Newsletter-Ingest**: Erkennung (Portal-Sender/Betreff/gelernte Quellen, Schema v51), KI-freie Link-Extraktion (StepStone/LinkedIn/XING/Indeed/Arbeitsagentur/freelance.de/JobLeads, Tracking-Param-Dedup), Ollama nur als Fallback, Auto-Uebernahme beim Eingang + Archivierung der Mail, `newsletter_quelle_markieren`/`newsletter_verarbeiten` | J5 (#525) ✅ |
| danach | **Kern-Wellen nach User-Prio** — Welle B: Playwright-Komponente + Claude-Handoff + Custom-Sources; Welle F: Elwosa-Live + Empfehlungs-Kanal + Pre-Flight-Schaetzung; Welle D: Referenzen + Interview-Arc; Welle J8 zuletzt. Opportunistisch: J3 Outlook, J4.2/4.3 CalDAV/Graph, J7 Community. Volltabelle: [Master-Plan → Naechste Schritte](Master-Plan) | #656 #735 #627 · #669 #714 #632 · #740 #452 · #718 #716 #717 · #480 #481 #513 |

Beta-Exit-Kriterium v1.8: siehe [Master-Plan](Master-Plan) (eigene Sektion) —
u.a. Ingest-API-`v1`-Freeze, Komponenten-Install ohne Adminrechte auf frischem
Win11-24H2 verifiziert, Deinstaller-Symmetrie (#739-Anschluss), Migrations-Generalprobe 1.7→1.8.

---

## J1 — Plugin-Plattform (praezisiert nach D1–D4)

| Sub | Funktion | Issue | Status |
|---|---|---|---|
| J1.1 | Capability-Manifest-Format (`pbp-plugin.json` Schema, `ingest_api`-Semver-Anforderung) | #504 | ✅ (beta.2) |
| J1.2 | Ingest-API v1 (`/api/v1/ingest/ping\|email\|job`; 127.0.0.1-bound; Freeze mit Stable) | #504 | ✅ (beta.2) |
| J1.3 | Pairing/Registrierung: API-Key (sha256, Einmal-Anzeige) pro Plugin, Manifest-Pruefung beim Koppeln | #504 | ✅ (beta.2) |
| J1.4 | Sandbox by architecture: Plugins sind externe Prozesse, kein Direkt-DB-Zugriff moeglich (D1) | #504 | ✅ (beta.2) |
| J1.5 | Settings-Tab „Erweiterungen": Komponenten + gekoppelte Plugins (Name, Capabilities, letzter Ingest, Widerruf) | #504 | ✅ (beta.2) |
| J1.6 | Referenz-Plugin: Watch-Folder-Skript (`plugins/watch-folder/`, README = API-Doku, J2.3-Alternative) | #504 | ✅ (beta.2) |

## J2 — Thunderbird-Add-On

| Sub | Funktion | Issue | Status |
|---|---|---|---|
| J2.1 | Thunderbird-MailExtension "An PBP senden" (Kontextmenue in der Nachrichtenliste) | #478 | ✅ (beta.3) |
| J2.2 | Thread-Upload: Mehrfachauswahl der Thread-Nachrichten -> jede geht einzeln an die Ingest-API, PBP matcht sie auf dieselbe Bewerbung | #478 | ✅ (beta.3) |
| J2.3 | Alternativen: Watch-Folder geliefert (beta.2, Drag&Drop aus TB); IMAP-Polling/BCC bewusst nicht — Add-on + Ordner decken die Faelle | #478 | ✅ (beta.2/3) |

## J3 — Outlook-Office-Add-In

| Sub | Funktion | Issue | Status |
|---|---|---|---|
| J3.1 | Office.js-Add-In mit Manifest | #480 | ⬜ |
| J3.2 | "An PBP senden"-Button im Ribbon | #480 | ⬜ |
| J3.3 | Thread-Upload | #480 | ⬜ |

## J4 — Calendar-Sync

| Sub | Funktion | Issue | Status |
|---|---|---|---|
| J4.1 | iCalendar-Export (`.ics`) — Basis seit #310; beta.3: RFC-5545-Escaping+Folding (`ics_service.py`) + MCP-Tool `termine_ics_exportieren` | #481 | ✅ (beta.3) |
| J4.2 | CalDAV-Client (Apple/Google/Nextcloud-Kalender) | #481 | ⬜ |
| J4.3 | Microsoft-Graph-Sync (Outlook 365) | #481 | ⬜ |

## J5 — Newsletter-Ingest

| Sub | Funktion | Issue | Status |
|---|---|---|---|
| J5.1 | `newsletter_quelle_markieren`: Mail einmal markieren, Quelle wird gelernt + direkt verarbeitet | #525 | ✅ (beta.4) |
| J5.2 | Lern-Mechanik: Sender-Domain + Betreff-Prefix in `newsletter_sources` (Schema v51), Erkennung beim Eingang | #525 | ✅ (beta.4) |
| J5.3 | Extraktion: Ebene 0 KI-frei (Portal-Link-Muster + Titel/Firma aus Linktext); Ollama NUR als Fallback bei leerem Ebene-0-Ergebnis (TaskKind extract_newsletter_jobs) | #525 | ✅ (beta.4) |
| J5.4 | Portale eingebaut: StepStone, LinkedIn-Alerts, XING, Indeed, Arbeitsagentur, freelance.de, JobLeads; Rest per Lern-Mechanik | #525 | ✅ (beta.4) |

## J6 — Interview-Training-Arc

| Sub | Funktion | Issue | Status |
|---|---|---|---|
| J6.1 | Eigener PBP-Bereich "Interview-Vorbereitung" | #452 | ⬜ |
| J6.2 | Strukturierter Workflow: STAR-Geschichten + Fragen-Banks + Mock-Interviews | #452 | ⬜ |
| J6.3 | Claude als Interviewer-Simulator | #452 | ⬜ |
| J6.4 | Aufzeichnung + Reflexion + Score | #452 | ⬜ |

## J7 — Community-Tagesimpulse

| Sub | Funktion | Issue | Status |
|---|---|---|---|
| J7.1 | GitHub-Issues mit Label `tagesimpuls` als Sammelpunkt | #513 | ⬜ |
| J7.2 | Periodischer Sync ins Wiki | #513 | ⬜ |
| J7.3 | Daily-Impulse-Service nutzt Pool | #513 | ⬜ |

## J8 — Branchen-Radar & Tools-News

> Master: #718. Konsolidiert #716 (Tools-News im Dossier) + #717 (Branchen-Newsletter).
> Ausloeser: ECTR-"abgekuendigt"-Patzer in einem Interview am 12.06.2026. Wer eine Stelle sucht, verliert den taeglichen Branchenkontakt genau dann, wenn er ihn im Fachgespraech am dringendsten braucht.
> Kernprinzip: **eine gemeinsame Recherche- und Bewertungs-Engine, zwei duenne Ausgabe-Kanaele.** Nicht zwei parallele Pipelines.

| Sub | Funktion | Issue | Status |
|---|---|---|---|
| J8.1 | Recherche-Schicht: aktuelles, herstellernahes Rohmaterial holen (Feeds, Hersteller-Blogs, gezielte Suchen) | #718 | ⬜ |
| J8.2 | Ollama als Tuersteher: Rohmaterial gegen Skill-Profil filtern + verdichten (nicht Autor — Ollama hat keinen Web-Zugang/aktuellen Stand) | #718 | ⬜ |
| J8.3 | Claude als Kurator: lesbare Endfassung + tiefere Rueckfragen | #718 | ⬜ |
| J8.4 | Skill-Steuerung: Haken pro Profil-Skill, danach aufklappend Tiefe/Aspekte/Grund (Progressive Disclosure) | #717 | ⬜ |
| J8.5 | Kanal A — Tools-News-Abschnitt im Interview-Dossier (on-demand, pro Bewerbung; Tool-Liste aus Stellenbeschreibung + Profil-Skills + Firmenrecherche) | #716 | ⬜ |
| J8.6 | Kanal B — Branchen-Radar mit konfigurierbarer Erinnerung (1/2/4 Wochen), Generierung nur auf aktives Ja (Trigger wie Jobsuche, kein Auto-Versand) | #717 | ⬜ |
| J8.7 | Zustellung Kanal B: Dashboard / Download (PDF/MD) / optional Mail | #717 | ⬜ |
| J8.8 | Dauerwert-Charakter: traegt auch in Festanstellung (Tool-Aktualitaet im Alltag), nicht nur Suchphasen-Kruecke | #718 | ⬜ |

Abgrenzung zu J5: J5 (#525) ingestiert Job-Postings in den jobs-Pool. J8 liefert fachliche Tool-/Skill-News, keine Stellen. Verschiedene Pipelines.

---

## Akzeptanzkriterium

Pro Sub-Position gilt:
1. Code im Repo (Pfad in Tabelle).
2. Tests gruen (Test-Datei in Tabelle wo relevant).
3. Wiki-Eintrag in einer dedizierten Plugin-Doku-Seite (entsteht mit beta.1).

## Naechste Schritte

**beta.0 ist NICHT J1**, sondern das Komponenten-Framework (I10 + E19, Cluster I/E) —
Begruendung und Risiken in [Master-Plan-Optimierung](Master-Plan-Optimierung)
(Abschnitt v1.8). Reihenfolge innerhalb J danach unveraendert:
**J1 (Plattform)** → **J2 (Thunderbird, FOSS, einfachster)** → **J5 (Newsletter)** → **J4 (Calendar)** → **J3 (Outlook)**.
J6/J8 als Kern-Wellen (D5), Termin nach User-Prio.

J8 bewusst spaet: der harte Teil ist die Recherche-/Bewertungs-Schicht (J8.1/J8.2), die auf reifer Lokaler-KI-Infrastruktur (Cluster F, Local LLM Phase C+D) aufsetzt. Nicht vorziehen.
