# Plan J — Roadmap v1.8 (Plugin-Plattform & Integrationen)

> Issue-Level-Detail zu Cluster J aus dem [Master-Plan](Master-Plan).
> Stand: 2026-06-02 (beta.90) — keine Aenderung seit beta.74, weiterhin gueltig.
>
> **Explizit User-Vorgabe (in CLAUDE.md):** Diese Features sollen als **Plug-Ins** kommen, nicht als Kern-Code. Erst muss die Plugin-Plattform stehen (J1), dann werden die einzelnen Integrationen drauf gebaut.

## Status-Zusammenfassung

Alle 7 Positionen ⬜ (Roadmap). v1.8 ist die naechste Major-Linie nach v1.7-Stabilisierung.

## J1 — Plugin-Plattform v1.7

| Sub | Funktion | Issue | Status |
|---|---|---|---|
| J1.1 | Capability-Manifest-Format (`pbp-plugin.json` Schema) | #504 | ⬜ |
| J1.2 | Stabile Ingest-API mit Semver | #504 | ⬜ |
| J1.3 | Plugin-Discovery + Loading-Mechanismus | #504 | ⬜ |
| J1.4 | Plugin-Sandbox (kein Direkt-DB-Zugriff, nur via Ingest-API) | #504 | ⬜ |
| J1.5 | Plugin-Registry-UI in Settings | #504 | ⬜ |
| J1.6 | 1-2 Reference-Plugins als Beispiele | #504 | ⬜ |

## J2 — Thunderbird-Add-On

| Sub | Funktion | Issue | Status |
|---|---|---|---|
| J2.1 | Thunderbird-WebExtension "An PBP senden" | #478 | ⬜ |
| J2.2 | Thread-Upload (komplette Konversation, nicht nur einzelne Mail) | #478 | ⬜ |
| J2.3 | Alternativen evaluiert: Watch-Folder / IMAP-Polling / BCC | #478 | ⬜ |

## J3 — Outlook-Office-Add-In

| Sub | Funktion | Issue | Status |
|---|---|---|---|
| J3.1 | Office.js-Add-In mit Manifest | #480 | ⬜ |
| J3.2 | "An PBP senden"-Button im Ribbon | #480 | ⬜ |
| J3.3 | Thread-Upload | #480 | ⬜ |

## J4 — Calendar-Sync

| Sub | Funktion | Issue | Status |
|---|---|---|---|
| J4.1 | iCalendar-Export (`.ics`) — eigene PBP-Termine zu OS-Kalender | #481 | ⬜ |
| J4.2 | CalDAV-Client (Apple/Google/Nextcloud-Kalender) | #481 | ⬜ |
| J4.3 | Microsoft-Graph-Sync (Outlook 365) | #481 | ⬜ |

## J5 — Newsletter-Ingest

| Sub | Funktion | Issue | Status |
|---|---|---|---|
| J5.1 | User markiert Mail einmal als "Job-Newsletter von <Source>" | #525 | ⬜ |
| J5.2 | System lernt Sender + Subject-Muster | #525 | ⬜ |
| J5.3 | Newsletter-Stellen-Extraktion via Lokale AI | #525 | ⬜ |
| J5.4 | Quellen: StepStone-Newsletter, JobLeads, freelance.de-Newsletter, LinkedIn-Job-Alerts, XING-Job-Alerts | #525 | ⬜ |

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

---

## Akzeptanzkriterium

Pro Sub-Position gilt:
1. Code im Repo (Pfad in Tabelle).
2. Tests gruen (Test-Datei in Tabelle wo relevant).
3. Wiki-Eintrag in einer dedizierten Plugin-Doku-Seite (noch zu erstellen).

## Naechste Schritte

J1 (Plugin-Plattform) ist Voraussetzung fuer alle anderen. Reihenfolge danach: **J2 (Thunderbird, FOSS, einfachster)** → **J5 (Newsletter)** → **J4 (Calendar)** → **J3 (Outlook)** → **J6 (Interview)** → **J7 (Community)**.
