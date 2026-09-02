# Master-Plan

> **Stand:** 2026-09-02 — **v1.7.25 Stable**: Wartungsversion. Der PII-Guard (PreToolUse-Hook) deckt jetzt auch den MCP-Weg ab. Seine Beschraenkung auf `gh`-Aufrufe stand ausdruecklich im Docstring — und ist ein zweites Mal eingetreten: fuenf Issues vom 21./25.08. trugen reale Firmennamen, obwohl alle seit dem 10.05. in der Erkennungsliste stehen. Der Pruefer haette sie gefunden, er wurde nur nie aufgerufen. **MERKE: eine dokumentierte Luecke ist keine Warnung, sondern eine Vorhersage.** Lesende Werkzeuge bleiben bewusst unberuehrt (ein Guard, der das Nachschlagen blockiert, wird abgeschaltet), technische Felder sind ausgenommen. Dazu ein Fehlalarm weniger: eine Rechtsform-Aufzaehlung ist keine Firma. Fuer Nutzer aendert sich an der Funktion nichts. Davor **v1.7.24 Stable**: sieben Praxis-Befunde vom 28.08. und 02.09., roter Faden "Fehler, die wie Erfolg aussehen" — keiner erzeugte je eine Fehlermeldung. C41 ✅ Zwei Rechenwege lieferten zwei Scores fuer dieselbe Stelle, `fit_analyse` schrieb seinen darueber (#963; Ursache waren zwei EIGENE Regeln, die nur in einem der beiden Wege sassen). C42 🟨 Unbekannte Entfernung kostete nichts, die weiteste Stelle stand oben (#965 Befund 1). C43 ✅ Aussortier-Urteile aus Anzeigen-Rumpfen und geschaetzten Gehaeltern wiegen nur noch halb (#966). G24 ✅ 48 Farbklassen im Frontend erzeugten kein CSS, weil ihr Token nicht existiert — Tailwind meldet das nicht (#964). E21 ✅ Eine Stellenausschreibung lag als 'sonstiges' und waere sammelweise als erledigt abgehakt worden (#961). A31 ✅ Der PII-Pruefer meldete Alltagswoerter als Firmentreffer (#962). D41 ✅ Bewerbungsbezug einer Aufgabe nachtraeglich setzbar (#960). Schema v48/v52 unveraendert. Suiten: 2563/2565 (Stable), 2629/2631 (Beta). MCP-Tools 206/219. Davor **v1.7.23 Stable**: sieben Praxis-Befunde, roter Faden "PBP behauptet etwas, das die Daten nicht hergeben". C39 ✅ Anzeigentext wurde in ALLEN 26 Adaptern bei 2000 Zeichen gekappt GESPEICHERT (#952, auch der Refetch kappte), D39 ✅ Ablehnungskategorien nach Inhalt statt nach Datum (#943, 81 % falsch befuellt), D40 ✅ Bericht rechnet richtig (#944, ein JOIN zaehlte Zeilen statt Bewerbungen), D38 ✅ Nachfassungen mit Inhalt und Verfahrensstand (#945), F41 ✅ Elwosa-Wiederholung am Nadeloehr gesperrt (#924), B39 ✅ Health-Check prueft Inhalt (#808), C40 ✅ Abschluss-Erkennung (#955). Davor **v1.7.22**: G23/#927, #940, #941, #942, #946. Davor **v1.7.21 Stable** + **v1.8.0-beta.14**: G23 ✅ Keine Sackgassen im leeren Zustand (#927 — 18 von 53 argumentlosen Tools endeten ohne Wegweiser, jetzt 6; die Meldung 'kein Profil' gab es in 15 Formulierungen), davor **v1.7.20**: Quellen-Durchsicht abgeschlossen — dritte Quelle repariert (Ingenieur-Jobboerse, 404-Pfad + Selektor auf Kategorieseiten, jetzt 24 Stellen) und fuenf tote Quellen mit Begruendung und Pruefdatum ausgegraut statt still mitgeschleppt. Davor **v1.7.19**: B38 ✅ Freelance-Schiene wieder da (#926), B37 ✅ Quelle `ferchau` wiederhergestellt (#925 — die Daten lagen im SSR-Hydration-Payload; 25 Stellen je Abruf, alle mit Detail-URL und echter Gehaltsspanne), A30 ✅ CI-Timeout durch den Budget-Pool behoben (#915-Nachfix, Suite >30 min -> 5:31 min), D37 ✅ Phantom-Termine aus zitierten Mail-Threads (#922), C35-Teil-2 ✅ Abschluss-Erkennung (#918). Davor am selben Tag **v1.7.17/v1.7.18** (`--latest`, Hotfix vom Tag v1.7.16) + **v1.8.0-beta.12**: **Praxis-Welle 18.08.** aus zwei realen Bewerbungs-Nachmittagen (17./18.08.), elf Issues: C34 ✅ Scoring-Regler ueber MCP repariert + Score-Pfade vereinheitlicht (#917, vier Defekte inkl. INVERTIERTEM Entfernungs-Lerneffekt), C35 ✅ Schaetz-Gehalt-Regression in fit_analyse (#918), C36 ✅ EUR/hour (#920), C37 ✅ Entfernung-Gehalt-Kompensation (#910), C38 ✅ Ablehnungsgrund-Vokabular durchgesetzt + dismiss_note (#913), F39 ✅ Lernmodus schaerfer statt aus (#908), A29 ✅ Wall-Clock-Budgets gegen stille 4-Minuten-Haenger + gehaertete pbp_mcp_diagnose (#915), D36 ✅ Termin-Merge ohne Textverlust (#916), G22 ✅ Sidebar-Hoehenkette (#907), B35 ✅ Quellen-Wahrheit/zugriffsart (#906); B36 ⬜ LinkedIn-Voyager-Handoff (#919, v1.8 Welle B), F40 ⬜ Elwosa-Linien-Wiederholung (#924, neu). Schema v48/v52 unveraendert (nur Safety-Nets: scoring_config.set_by_user, jobs.dismiss_note, 4 scraper_health-Spalten). Suiten: 2288/2354 passed. Die PII-Belege der Welle laufen unter stabilen fiktiven Stand-ins (DoD-9; #830 zu #916, #909 zu #917, #911 zu #918, #912 zu #920, #914 zu #919). Dazwischen (parallele Sessions): **v1.7.13–v1.7.16 Stable** (Aufgaben-Deep-Link #846/#853, Paritaets-Guards #896/#857, A28 SQLite-Connection je Thread #900, Sichtbarkeits-Paket Teil L) und **v1.7.12 + beta.11** (Grosse Welle #768/#797/#809-#816/#822-#828). Davor (Stand 2026-08-06): **v1.7.11 Stable** (`--latest`, Hotfix vom Tag v1.7.10): **Stille Ausfaelle** — Fehler, die sich als Erfolg tarnten. B29 ✅ Bundesagentur-Suche lief seit Sommer 2026 auf einem 404-Endpunkt, die produktivste Quelle lag still (#807, jetzt v6; Details bleiben v4). F35 ✅ Lernmodus: synchroner Lauf im Scheduler-Thread blockierte den ganzen MCP-Server, dazu die Korrektur der Doppel-Tabelle aus F28 (#799). A25 ✅ Text-IDs wurden durch NUMERIC-Affinitaet still zu Zahlen bzw. `inf` (#796). D30 ✅ Termin-Dubletten (#804), C31 ✅ Blacklist-Ausnahme je Titel (#790). 193 MCP-Tools, Schema v48 unveraendert, Suite 2082 passed. Offen als B30 ⬜: der Health-Check meldet falsch-gruen, weil HTTP 200 allein nichts ueber gelieferte Stellen aussagt (#808) — das ist der Grund, warum B29 wochenlang unbemerkt blieb. Davor **v1.7.10 Stable** (`--latest`) + **v1.8.0-beta.9**: Stabilisierungswelle aus acht Praxis-Issues (24.07.), strikt getrennt in v1.7-Umsetzung und v1.8-Reste (Label `v1.8`): C29 🟨 Scoring-Kalibrierung (#778, Backtest als Schattenrechnung + IDF-Opt-in + Einzelgewichte), D27 ✅ applied_at-Nachtrag + Status arbeitgeber_ausgefallen (#779), D28 🟨 Recruiter-Historie (#780), D29 🟨 Statistik-Bloecke Zeit/Kanal/Ablehnungs-Kategorien (#781), C30 🟨 Repost-Erkennung (#782), B28 🟨 Suchperformance (#783), F28 🟨 learned_insights-Fundament (#784, Tabelle als Safety-Net OHNE Schema-Bump — v49 bleibt fuer components reserviert), F29 🟨 Elwosa-Dialog via Claude (#774). 192/205 MCP-Tools, Schema v48/v52 unveraendert, Suiten 2045/2111 passed, beide CI gruen. WICHTIG: die Issues #769/#770/#772/#773/#775-#777 wurden DSGVO-geloescht und als #778-#784 anonymisiert neu angelegt (DoD-Punkt 9). Davor **v1.7.9 Stable** (`--latest`, Hotfix vom Tag v1.7.8): **Verfolgbarkeit** — B27 ✅ URL-Qualitaet im Bestand geheilt (#763, `stellen_urls_heilen`; AK5 aus #645 war nie umgesetzt), D25 ✅ `job_hash` ↔ `application_jobs` synchron (#764, `bewerbungs_stellen_abgleichen`; `add_application` legte seit v34 gar keine Junction-Zeile an), D26 ✅ Link zur Anzeige sichtbar und eindeutig (#765), C28 ✅ Anker-Pflicht (#766). 183 MCP-Tools, Schema v48 unveraendert, Suite 1999 passed. Parallel als **v1.8.0-beta.8** in der Beta-Linie (196 Tools, Schema v52). Ausloeser war ein Praxis-Nachmittag am 23.07.: von acht aktiven Stellen hatte KEINE einen nachvollziehbaren Weg zur Original-Ausschreibung. Davor **v1.7.8 Stable** (`--latest`, Hotfix #762 aus Branch vom Tag v1.7.7: Ausschluss-K.o. matchte fuzzy und nullte Scores beim Volltext-Nachpflegen; MERKE: Stable-relevante Fixes gehoeren in die 1.7-Linie, nicht nur in die 1.8-Beta). Davor v1.7.7 (`--latest`): Scoring-Fairness & Praxis-Funde vom 13.07. — C25 ✅ Minus-Wortgrenzen (#755), F25 ✅ Wiedergaenger rollen-sensitiv (#754/#757 Stufe 1), F26 ✅ Beschreibung-zuerst (#756), F27 ✅ Elwosa-Datum (#752), H18 ✅ firma_kontext (#753), E18 ✅ dokument_text_setzen (#750 Teil 1). Offen Richtung v1.8: E19 Auto-OCR, I10 Komponenten-Framework (#751), Plugin-Plattform #504. **v1.8-Planungswelle 2026-07-14 abgeschlossen**: Architektur-Entwurf D1–D5 + Beta-Fahrplan in [Plan-Roadmap-v18](Plan-Roadmap-v18), Beta-Exit-Kriterium v1.8 unten definiert; beta.0-Schnitt = I10+E19 (Komponenten-Framework + Auto-OCR). **v1.8.0-beta.7 veroeffentlicht am 2026-07-22 (Prerelease)** — Scoring-Ehrlichkeit aus dem manuellen Nachpflege-Durchgang (#762, #761): C26 ✅ AUSSCHLUSS-Keywords strikt (der harte K.o. matchte fuzzy und feuerte ausgerechnet beim Volltext-Nachpflegen — deterministisch reproduziert, Schwester von C25/#755), C27 ✅ Kurztext ist keine fachliche Absage mehr (`beschreibung_kurz`/`score_zuverlaessig`) + Detail-URL-Hinweis, B26 ✅ `quellen_health_check` mit Wall-Clock-Budget + Teilergebnis statt MCP-Timeout. Keine Schema-Migration (v52), Suite 2025 passed, CI gruen. Davor **beta.6 (2026-07-16)** — Hotfix A23/#760: Server-Freeze bei grossen Suchlaeufen (stderr-Backpressure) reproduziert und behoben; Console-Logging entkoppelt, Heartbeat vor Log. Davor beta.5 — Welle B: B25 ✅ (Lauf-Historie + Langzeit-Auswertung + Browser-Handoff), B16 ✅ (Custom-Karriereseiten als Handoff-Quellen), B18-Teilschritt (Playwright-Komponente sichtbar; SPA-Selektoren bleiben hinter der Live-Inspection-Bedingung). Schema v52, 194 MCP-Tools. Davor beta.0-4 (I10, E19, A21, J1, C23, B24, J2, J4.1, J5 ✅) · Lebendiges Dokument.
>
> **Arbeitsprinzip:** Master-Plan-First. Neue Ideen werden erst hier eingeordnet (mit Status ⬜ und ggf. Issue), dann nach Plan abgearbeitet — nicht ad-hoc gebaut und spaeter nachgezogen.
>
> **Akzeptanzkriterium:** Eine Position ist nur ✅ wenn **Code im Repo + Tests gruen + Wiki-Eintrag vorhanden** — alle drei. Sonst bleibt sie 🟨 oder ⬜.
>
> _Hinweis fuer Claude: Wie dieser Plan technisch gepflegt wird (Wiki-Klon, Push, Konflikt-Aufloesung), steht in [Wiki-Pflege](Wiki-Pflege)._

PBP ist seit Ende Februar 2026 in Entwicklung (gut drei Monate, Erstrelease v0.0.x → v1.7.0, seit 2026-06-18 Stable — die hohe Versionsnummer spiegelt das schnelle Iterationstempo, nicht die Kalenderzeit). Dieser Plan dokumentiert **was schon da ist** (retroaktiv, ✅) und **was kommt** (⬜). Reihenfolge innerhalb eines Clusters folgt Abhaengigkeit. Reihenfolge zwischen Clustern: A → H → B → C → D → E → F → G → I → J.

**Legende Status:**
- ⬜ geplant / Roadmap
- 🟨 in Arbeit / teilweise umgesetzt
- ✅ fertig (Code + Tests + Wiki)
- ⏸ bewusst zurueckgestellt (Begruendung in [Master-Plan-Optimierung](Master-Plan-Optimierung))
- ⛔ aus Scope rausgenommen / deprecated

Detail-Plaene pro Cluster (Issue-Level):
- [Plan-Datenbasis](Plan-Datenbasis) (A)
- [Plan-Jobsuche](Plan-Jobsuche) (B)
- [Plan-Stellen](Plan-Stellen) (C)
- [Plan-Bewerbungen](Plan-Bewerbungen) (D)
- [Plan-Dokumente](Plan-Dokumente) (E)
- [Plan-Lokale-KI](Plan-Lokale-KI) (F)
- [Plan-Frontend](Plan-Frontend) (G)
- [Plan-MCP-Layer](Plan-MCP-Layer) (H)
- [Plan-Distribution](Plan-Distribution) (I)
- [Plan-Roadmap-v18](Plan-Roadmap-v18) (J)

Risiken / Trade-offs / Annahmen: [Master-Plan-Optimierung](Master-Plan-Optimierung).

---

## Beta-Exit-Kriterium (Definition von „Stable")

> ✅ **ERREICHT am 2026-06-18:** v1.7.0 wurde als Stable (`--latest`)
> veroeffentlicht — promotet aus beta.108 nach mehrtaegigem Realbetrieb und
> ausdruecklichem User-Wort. Release-Gates A1–A3 (#705/#723/#701, K25–K27)
> erfuellt, Migrations-Generalprobe verifiziert, volle Suite gruen. v1.6.10
> bleibt als aelterer Release verfuegbar. Naechster Zyklus: **v1.8** (Cluster J).

**Verbindlich seit 2026-06-09 (User-Vorgabe):** v1.7.0 verlaesst die Beta erst,
wenn das **fertige Produkt fuer komplett unerfahrene Anwender fehlerfrei
laeuft** — Menschen ohne PBP- und ohne KI-Vorwissen. Das ist schaerfer als
„Tests gruen": es zielt auf die End-to-End-Erfahrung beim Erstkontakt.

Konkret muss zutreffen:

1. **Lauffaehige, fehlerfreie Suite** — die volle `pytest`-Suite ist mit den
   vom Installer mitgelieferten Extras (`[docs]`/`[scraper]`) gruen, und der
   CI-Gate (K5) faengt Regressionen automatisch ab.
2. **Kein user-sichtbarer Fehler im Normalpfad** — keine White-Screens, keine
   „Inhalt konnte nicht geladen werden"-Toasts, keine `no such table`-/Schema-
   Crashes in Tools, die ein Erstnutzer ueber Claude oder das Dashboard
   ausloest.
3. **Kern-Workflows ohne Sackgasse** — Ersterfassung → Jobsuche → Bewertung →
   Bewerbung → Dokumente → Nachfass, jeweils ohne Total-Timeout (B21) und mit
   verstaendlichen Fehlermeldungen statt Tracebacks.
4. **Abgeschlossener User-Test** — `--latest` erst nach ausdruecklichem
   User-Wort (siehe CLAUDE.md).

**Offene Beta-Blocker (Stand 2026-06-10, nach beta.101):** die ⬜-Positionen
in B (B13/B15/B16), F (F6/F15), G (G8/G11) und I (I8/I9) — plus der
**Abschlusstest des Users** (Beta-Exit Punkt 4). Alle bekannten Bugs sind
gefixt: #692/#691/#690/#686/#685/#684 (K1-K10), die Neulings-Audit-Befunde
#694-#697 (K11-K15) und die User-Test-Funde #699/#700/#701-Teilfix (K16-K18)
sind in beta.101 enthalten; #668 ist entschaerft (Live-Verifikation durch den
User offen). #687/#688/#689/#698 sind Enhancements (C23/B24/F21/C24) und
**keine** Beta-Blocker; #701-Vollausbau laeuft als A18 (beta.102-Kandidat).
Cluster J ist v1.8 und **kein** Beta-Blocker.

### Teil K — Beta-Stabilisierung (Sweep 2026-06-09)

Gezielter Stabilisierungs-Durchlauf gegen user-sichtbare Fehler, plus der
bisher fehlende automatische Test-Gate.

| Nr | Funktion | Issue | Status |
|---|---|---|---|
| K1 | Prompt-Delegation FastMCP-3.x-robust: `/tipps_und_tricks` + `/profil_sync` luden „Inhalt konnte nicht geladen werden" (FastMCP 3.x kennt `_prompt_manager` nicht mehr, Exception wurde verschluckt). Statische Texte als modul-level Builder (`build_*_prompt`, Single Source), kein Zugriff mehr auf FastMCP-Interna | #692 | ✅ |
| K2 | `kontakt_verknuepfen` Meeting-Link: `link_contact` fragte Tabelle `meetings` statt `application_meetings` ab → `no such table` | #685 | ✅ |
| K3 | `kontakt_verknuepfen` akzeptiert `CON-`-Praefix: `IdKind.CONTACT` ergaenzt, damit `parse_id`/`strip_prefix` die Kontakt-ID entprefixen (Output emittierte `CON-`, Input lehnte es ab) | #684 | ✅ |
| K4 | `stellenbeschreibung_nachladen` kappte bei 2000 Zeichen: `fetch_description_from_detail(max_chars=...)`, explizites Nachladen nutzt 20000 (Bulk-Scraper bleiben bei 2000) | #690 | ✅ |
| K5 | CI-Test-Gate (`.github/workflows/tests.yml`): volle Suite bei push/PR mit `[docs,dev,scraper]`-Extras + Playwright-Chromium. Schliesst die Luecke, dass Regressionen (fehlende Extras, FastMCP-Major-Bump) bisher unbemerkt blieben | — | ✅ |
| K6 | `fastmcp` in `pyproject.toml` auf `>=3.0,<4` begrenzt — ein erneuter Major-Bump kann nicht mehr lautlos Interna brechen | #692 | ✅ |
| K7 | Issue-Hygiene: 14 im Code erledigte, aber offen gebliebene Issues geschlossen (beta.81–100) | — | ✅ |
| K8 | `stellen_auto_aussortieren` (#691): (a) Platzhalter/leere LLM-Begruendung 'KURZBEGRUENDUNG' wird zentral in `_clean_match_reason` bereinigt; (b) Wall-Clock-Budget-Default 180→50s (unter dem ~60s-MCP-Client-Timeout) + die zwei ungeschuetzten DB-Reads abgesichert → schemakonformes `status='teilweise'` statt hartem outputSchema-Validierungsfehler | #691 | ✅ |
| K9 | Jobsuche-Orchestrator (#668): Phase-1 (httpx-Quellen) sammelt Ergebnisse jetzt via `as_completed` statt in Submit-Reihenfolge (Fortschritt bewegt sich mit der schnellsten Quelle, statt bis zu 90-180s an der zuerst-submitteten zu haengen) + globales Phasen-Budget fuer haengende Quellen. Behebt "Jobsuche laeuft komplett in Timeout (0%)". Live verifiziert + Code-Audit beta.105 (K28) | #668 | ✅ |
| K10 | Doku→Bewerbung-Matching (#686): `analyse_plan_erstellen` erkennt Firmen jetzt auch aus dem Dokument-INHALT (`_company_match_key`, Rechtsformen-Stopliste) und matcht gegen bestehende Bewerbungen → neues Feld `bewerbungs_zuordnungen` + Dubletten-Hinweis in der Empfehlung. Regressionstest `test_v17_doku_bewerbung_match_686` | #686 | ✅ |
| K11 | Onboarding-Sackgassen in gefuehrten Prompts: nicht-existentes `anschreiben_generieren` + falsche `fit_analyse`/`lebenslauf_angepasst_exportieren`-Signaturen im Workflow `bewerbung_vorbereitung`; Umlaut-Toolnamen (`skill_hinzufügen`, `bewerbung_status_ändern`, `position_hinzufügen`) in 4 Live-Prompts; `workflow_starten` normalisiert Umlaut-Namen + klarer Fehler statt status='gestartet' bei unbekanntem Workflow; Kein-Profil-Fall im Ersterfassungs-Prompt; willkommen-Quellen-Zahl; faq-Verweis auf Wiki statt unlesbarem docs/FAQ.md; tote Alt-Prompt-Bloecke entfernt | #694 | ✅ (beta.101) |
| K12 | Stille Falsch-Erfolge: Existenz-Guards in `stelle_bewerten` (verhindert Phantom-Statistik) + `bewerbung_status_aendern` (inkl. `APP-`-Praefix-Support + bool-Auswertung); `profil_erstellen` merged Bestandsfelder statt sie mit Leerwerten zu ueberschreiben (Datenverlust-Fix, empirisch belegt); `jobsuche_starten`-Guard ohne Suchkriterien (verhindert BA-Default-Keyword-Flut) | #695 | ✅ (beta.101) |
| K13 | Neulings-Robustheit: ehrliche Leere-DB-Antworten der Dokument-Tools (0 Dokumente ≠ "alle analysiert"; kein_profil mit Handlungsanweisung); `pbp_capabilities`-Sync: kennlerngespraech_abschliessen korrekt beschrieben (Onboarding-Wizard, NICHT Interview-Nachgang), King-Features beta.78-100 ergaenzt (Tasks, Dokument-Lifecycle, stelle_reaktivieren, Wiedergaenger, Ablehnungsgruende-Editor, Minus-Keywords, onboarding_hints) | #696 | ✅ (beta.101) |
| K14 | Installation fuer Neulinge: macOS-Doku ehrlich (Python-Voraussetzung + Gatekeeper-Hinweis in README/Release-Notes-Template/Wiki); Chromium-Install-Schritt in `INSTALLIEREN.command` (Paritaet zu install.sh); `ServicePointManager`-Typo im BAT-PowerShell-Fallback; Release-Notes-Block um Schritt 6/7 ergaenzt (Claude-Desktop-Neustart + Erstbefehl "Starte die Ersterfassung"); ZIP-Unterordner-Hinweis; Linux-Claude-Desktop-Korrektur | #697 | ✅ (beta.101) |
| K15 | Wiki-Sync beta.92-101: User-Doku-Welle (Home, FAQ, Erste-Schritte, MCP-Tools, Workflows, Architektur, Jobportale, Tab-Seiten) + Plan-Begleitseiten (MCP-Layer, Jobsuche B21/B23-Kollision, Bewerbungen D20-D23, Dokumente #643-Dublette) + Zahlen-Normierung (177 Tools, Schema v46, 34 Quellen) | — | ✅ (beta.101) |
| K16 | Blacklist-Schutz fuer laufende Bewerbungen: `blacklist_verwalten(typ='firma')` prueft vor dem Eintragen auf Bewerbungen mit kritischem Status (interview/zweitgespraech/angebot/interview_abgeschlossen) → Warnung mit betroffenen Bewerbungen statt Eintrag; `force=True` uebersteuert. User-Test-Fund 10.06. (beinahe-Verlust einer Interview-Bewerbung) | #699 | ✅ (beta.101) |
| K17 | Auto-Reconciler respektiert Termine: (a) kein Auto-Nachfass wenn fuer die Bewerbung ein zukuenftiger Termin (geplant/bestaetigt) existiert; (b) Dashboard trennt echte Termine (Anstehende Termine) von Follow-up-Erinnerungen (eigener Block) | #700 | ✅ (beta.101) |
| K18 | Zeitdarstellung Teilfix: relative Datums-Labels im Dashboard (heute/morgen/in X Tagen) rechnen auf lokalem Datum statt UTC (Kipp-Fehler um Mitternacht UTC); Vollausbau Timestamp-Standard siehe A18 | #701 | ✅ (beta.101) |
| K19 | Feinschliff-Welle aus der eigenen Dashboard-Tour (beta.101 gegen DB-Kopie, alle 8 Bereiche geklickt, 0 JS-Fehler): nackte React-0 (`is_private`-Integer), stale `hints.json` (v1.6.2-Banner), Follow-ups ohne Uhrzeit statt "02:00", Singular/Plural + n=1-Hinweis bei Gehaltskennzahl, Elwosa-Pick ueberspringt Linien mit leeren Platzhaltern, Wiki-Snippets-Zahlen, Hilfe-Text + MINUS-Keywords, KPI-Label "Faellige Nachfaesse", Quellen-Zahl auf 35 normiert (len(SOURCE_REGISTRY)). Nebenbei live verifiziert: #668 + #701-Teilfix | #702 | ✅ (beta.102) |
| K20 | DB-Lock-Haertung (User-Test 11.06., kritisch): `busy_timeout=5000` auf der Haupt-Connection (fehlte — Write scheiterte sofort statt zu warten) + Rollback-Sicherheitsnetz in der Tool-Middleware (`on_call_tool`: offene Transaktion nach Tool-Ende → rollback + WARNING) + gleiches Netz um Auto-Engine-Zyklen. Vorher liess ein geleakter Write-Lock alle Folge-Writes bis zum Neustart scheitern | #708 | ✅ (beta.103) |
| K21 | Dedup-Gate ehrlich: der in der Fehlermeldung versprochene notes-Override war NIE implementiert → expliziter `force=True`-Parameter; `endkunde`-Parameter in `bewerbung_erstellen`/`bewerbung_bearbeiten` durchgereicht (Spalte existiert seit Schema v14!) und Dedup vergleicht bei gesetztem Endkunden company+endkunde statt nur company+title (Vermittler-Mehrfach-Engagements) | #709 #710 | ✅ (beta.103) |
| K22 | Release-Banner = Update-Hinweis (Regression aus K19-hints.json-Update): Hint nur anzeigen wenn Hint-Version NEUER als installierte Version (Semantik wie 1.6.x); `hints.json` bekommt `version`-Feld, Endpoint filtert per Versionsvergleich | #711 | ✅ (beta.103) |
| K23 | Profil-Datenverlust-Haertung: Migrationen leeren nachweislich keine Felder (ALTER-only) — wahrscheinliche Ursachen des Reports sind der erst in beta.101 gefixte `profil_erstellen`-Bug (User lief beta.99/100) bzw. die Backup-Wiederherstellung vom 10.06.; Haertung trotzdem: Profil-Integritaets-Check nach Migration (warnt wenn vorher gefuellte Pflichtfelder/`informal_notes` leer wurden) + Wiederherstellungs-Weg aus `data/backups` dokumentiert | #705 | ✅ (beta.103) |
| K24 | Jobsuche-Workflow schliesst manuelle Quellen ein: Workflow-Prompt + `jobsuche_starten`-Hinweis weisen Claude an, die in `manuelle_quellen` genannten Portale automatisch via Claude-in-Chrome abzuarbeiten (wenn verbunden) statt auf Nachfrage zu warten | #704 | ✅ (beta.103) |
| K25 | Release-Gate A1 — Datenintegritaet (#705): **Generalprobe Migration** (voll befuelltes 1.6.x-Profil inkl. informal_notes -> aktuelles Schema, Feld- und Tabellen-Zaehler-genauer Vorher/Nachher-Vergleich, kein Datenverlust); belegt dass der reale 1.6.x->1.7-Pfad rein additiv ist (Tabellen-Rebuilds nur fuer Schema < v23); **Pre-Migration-Backup bricht bei Fehler HART ab** statt ohne Netz zu migrieren; Merge-Randfaelle (#695) + Export/Import-Roundtrip (informal_notes). Tests `test_v17_migration_generalprobe_705` | #705 | ✅ (beta.105) |
| K26 | Release-Gate A2 — DB-Schreib-Kontention Dashboard<->MCP (#723): `busy_timeout` 5s->**30s** (`BUSY_TIMEOUT_MS`) auf der geteilten Connection (ueberdauert Bulk-Writes/Auto-Engine-Zyklen, bleibt unter dem 4-Min-Client-Limit); WAL + `rollback_if_stale` (K20) bereits da. **Reproduktionstest** `test_v17_db_contention_723`: contended Write wartet auf Lock-Freigabe und geht durch statt zu haengen | #723 | ✅ (beta.105) |
| K27 | Release-Gate A3 — Zeitanzeige (#701): relative Datumslabels rechnen jetzt **tz-robust in Europe/Berlin** (pure Hilfsfunktion `frontend/src/lib/relativeDate.js`), kippen nicht mehr um Mitternacht UTC; **Kipp-Test** `relativeDate.test.mjs` laeuft in der CI bewusst unter `TZ=UTC`. A18 (UTC-Vollumbau) bleibt bewusst vertagt | #701 | ✅ (Teilfix, beta.105) |
| K28 | Release-Gate verifiziert+geschlossen: #668 (Jobsuche-Timeout — Pro-Scraper-Timeout, Auto-Skip, Teilergebnis, Parallelisierung alle belegt), #724 (E-Mail-Matching ueber ALLE Bewerbungs-Status, kein Aktiv-Filter), #725 (offen-Kachel klickbar mit Zuordnen/Loeschen) | #668 #724 #725 | ✅ (beta.105) |
| K29 | **B2 Scraper-Robustheit** (Feature-Block, Teil B): Fehlerklassifikation statt Pauschal-Deaktivierung. (#720) `classify_scraper_error` -> tot/blockiert/server_weg/kaputt, durchgereicht in `scraper_health.last_status_detail` + neue Spalte `error_class` (Schema v47, additiv). (#721) fail-Pfad nutzt Backoff-/Probe-Mechanik nach Klasse: server_weg/blockiert pausiert-mit-Probe (Retry-After respektiert), tot/kaputt hart; einzelner Aussetzer deaktiviert nicht; fehlende Klasse = Altverhalten. (#722) differenzierte Health-Badges (pausiert/blockiert/tot/kaputt) + Fehlerklasse im Klartext + Probe-Zeitpunkt + letzter Erfolg/Treffer. Generalprobe als Test. 1.8-Roadmap (Claude-Handoff, Playwright-SPA #656, Langzeit-Auswertung) bleibt offen | #719 #720 #721 #722 | ✅ (beta.106) |
| K30 | **Bugfix-Welle beta.107** (5 Issues): (#728) macOS-Installer probiert versionierte Homebrew-Binaries (python3.13/3.12/3.11) zuerst statt nur auf Apples System-Python 3.9 zu fallen; (#729) Blacklist-Check in `stelle_manuell_anlegen` (force ueberbrueckt) + kein doppelter Blacklist-Hinweis nach `stelle_bewerten` (neuer Helfer `is_company_blacklisted`); (#701) relative Labels mit Berliner Uhrzeit ('in 2 Tagen, 14:00 Uhr') + Serverzeit im Footer + tz-robuste `berlinTimeOfDay` — DB-Timestamp-Vollumbau bleibt A18; (#698) Hochschulabschluss-Malus konfigurierbar (Scoring-Regler hochschulabschluss/fehlt, Default -2, ignorierbar; Schema v47->v48 additiv); (#630 Stufe 1) Aktualisieren-Button + 'Letzter Sync' + FAQ | #728 #729 #701 #698 #630 | ✅ (beta.107) |
| K31 | **Bugfix-Welle beta.108** (Datenqualitaet Suche + Stilarchiv): (#732) Geo-Filter — neue konservative `is_non_dach_location` (DACH-Marker gewinnt immer, unbekannte/reine-Remote-Orte bleiben drin) + Hard-Exclude in `save_jobs`: neue Stellen aus Scraper-Quellen mit klar nicht-DACH Ort -> `is_active=0`/`dismiss_reason='zu_weit_entfernt'` (manuelle/Email ausgenommen via `_manual_entry`, umkehrbar via `stelle_reaktivieren`); (#731) Consumer-Tech-False-Positives via Remote-Aggregatoren (z.B. „Brazil" durch MUSS-Keyword „Product Lifecycle") dadurch schon vor dem Scoring geblockt; (#736) `stil_auswertung` zaehlt Interview-Erreichung ueber Status-Verlauf (`application_events`) + `has_reached_interview`-Flag statt finalem Status, neue Aufschluesselung `absage_nach_interview`/`absage_ohne_interview`; (#733) `stelle_manuell_anlegen` gibt `hinweis` wenn Quelle 'manuell' bleibt; (#734) `anschreiben_exportieren` -> Stilarchiv-Autosave (neue `upsert_document_version`, „letzte Version gewinnt"; CV bewusst vertagt). Keine Schema-Migration (v48). Tests `test_v17_beta108_fixes` (35). Begleit: Master-Issue #719 geschlossen, 1.8-Folge als #735 ausgegliedert | #731 #732 #733 #734 #736 | ✅ (beta.108) |

Regressionstests: `test_v167_quickfixes` (#692), `test_v17_kontakt_link_684_685`
(#684/#685), `test_v17_refetch_690` (#690), `test_v17_auto_aussortieren_691` (#691),
`test_v17_doku_bewerbung_match_686` (#686), `test_v17_prompts_workflows_694` (#694),
`test_v17_guards_695` + `test_v17_profil_merge_695` (#695),
`test_v17_doku_leere_db_696` + `test_v17_capabilities_696` (#696),
`test_v17_user_test_699_700` (#699/#700). Volle Suite gruen (Stand beta.101: ueber 1700 Tests).

---

## Beta-Exit-Kriterium v1.8 (Entwurf der Planungswelle 2026-07-14)

v1.8-Betas laufen als GitHub-**Prerelease** neben Stable v1.7.7 (`--latest`
bleibt unangetastet, Hotfix-Pfad: Branch vom Tag v1.7.7 bei Bedarf).
v1.8.0 wird erst Stable (`--latest`), wenn ALLE Punkte erfuellt sind:

1. **Alle beta-Positionen ✅** nach Standard-Akzeptanz (Code + Tests gruen + Wiki).
2. **Ingest-API v1 eingefroren:** zwischen Release-Candidate und Stable keine
   Breaking Changes an `/api/v1/ingest/*` und am Manifest-Schema
   (`pbp-plugin.json`); danach nur additive Aenderungen oder `/api/v2/` parallel.
3. **Komponenten-Pfad verifiziert auf frischem Windows 11 24H2 ohne
   Adminrechte:** Install on-demand, Funktion (OCR end-to-end), Deinstallation —
   der Deinstaller entfernt installierte Komponenten mit (Anschluss an #739;
   dessen Tester-Verifikation zaehlt hier hinein).
4. **Migrations-Generalprobe** v1.7.x → v1.8 auf einer KOPIE der Real-DB
   (BA_DATA_DIR-isoliert), inkl. Backup-Pfad.
5. **Erstkontakt-Kriterium von v1.7 gilt fort:** fehlerfrei fuer komplett
   unerfahrene Anwender ohne PBP-/KI-Vorwissen; neue Flaechen (Erweiterungen-Tab,
   OCR-Angebot) folgen der Benutzerfuehrungs-Leitlinie (naechster logischer
   Schritt, Hover-Hilfen, nie Auto-Install ohne Zustimmung).
6. **User-Wort** — wie bei v1.7.0 entscheidet der User nach Realbetrieb.

---

## Teil A — Datenbasis & Persistenz

Foundation: Schema, Multi-Profil, Skills mit Zeitraeumen, Suchkriterien. Alles Aendern an Stellen/Bewerbungen/Dokumenten laeuft durch DB-Helper mit Lifecycle (Audit, Lerneffekt, Statistik).

| Nr | Funktion | Issue | Wiki | Status |
|---|---|---|---|---|
| A1 | SQLite-Schema mit `_migrate`-Funktion (v1 → v46, ALTER-only) | mehrere | [Architektur](Architektur) | ✅ |
| A2 | Multi-Profil-System (mehrere Karrieren parallel verwalten) | — | [Tab-Profil](Tab-Profil) | ✅ |
| A3 | Skills mit Zeitraeumen (start/end pro Skill) | — | [Tab-Profil](Tab-Profil) | ✅ |
| A4 | Positionen / Ausbildung / Projekte (STAR-Struktur) | — | [Tab-Profil](Tab-Profil) | ✅ |
| A5 | Suchkriterien (MUSS/PLUS/AUSSCHLUSS-Keywords, Regionen, Gewichtungen) | — | [Suchkriterien](Suchkriterien) | ✅ |
| A6 | Profile-Cluster-Klassifikation (9 Cluster) | #590 | [Profile-Cluster](Profile-Cluster) | ✅ |
| A7 | Typisierte IDs (Praefix-System: APP-, JOB-, DOC-) | #505 | — | ✅ |
| A8 | Profil-Importieren / Exportieren | — | [Tab-Profil](Tab-Profil) | ✅ |
| A9 | Hash-Resolve mit Profil-Prefix (`resolve_job_hash`) | — | — | ✅ |
| A10 | Update-Whitelist mit `_ALLOWED_UPDATE_FIELDS` | — | — | ✅ |
| A11 | Hard-Guard `save_jobs` gegen leere URLs aus Scraper-Quellen | #645 | [Stellen-Qualitaet](Stellen-Qualitaet) | ✅ |
| A12 | Inhalts-Duplikat-Erkennung (Titel+Firma → duplikat) | #641 | — | ✅ |
| A13 | DB-Backup-Strategie + automatisches Restore | — | [Architektur](Architektur) | ✅ |
| A14 | Mojibake-Repair fuer doppelt-encodete Strings | — | — | ✅ |
| A15 | SQLite WAL-Mode + busy_timeout fuer Parallel-Reads | — | — | ✅ |
| A16 | Skill-Datenqualitaet: Junk-Heuristik verschaerft (Satzfragmente raus) + `skills_bereinigen`-Tool fuer Altbestand + ehrliches Skill-Loeschen | #681 | [Tab-Profil](Tab-Profil) | ✅ (beta.96) |
| A17 | Informelle Notizen voll editierbar: `profil_bearbeiten(notizen, ...)` kann jetzt `lesen` (strukturiert), `ersetzen` + `loeschen` pro Sektion — vorher nur `anhang`/`aendern` | #680 | [Tab-Profil](Tab-Profil) | ✅ (beta.97) |
| A18 | Einheitlicher Timestamp-Standard (Cross-Cutting, beta.102-Kandidat): alle DB-Timestamps UTC mit Offset (keine naiven/aware-Mischung in application_events/meetings/follow_ups), zentrales "Jetzt" im Backend, Frontend-Relativlabels auf Europe/Berlin, Serverzeit im Dashboard sichtbar. Anzeige-Teil komplett (relative Labels Europe/Berlin + Uhrzeit + Serverzeit, K27/K30, beta.105-107); offen bleibt nur der DB-weite naive/aware-Umbau | #701 | — | ⬜ |
| A19 | Generischer Fresh-Install-Schema-Parity-Test: Doppel-Migrations-Trick (frische DB → `_migrate(1, SCHEMA_VERSION)` → Snapshot-Diff leer) + v31-Fixture-Vergleich (migrierte Alt-DB spaltenidentisch zu Fresh-Install). Sichert die #737-Fehlerklasse (Spalte per Migration, fehlt im CREATE TABLE) dauerhaft in der CI ab. Fund beim Einbau: #737-Restluecke fuer v1.6.x-Fresh-Install-Upgrader → is_imported-Safety-Net in initialize() | #738 | [Plan-Datenbasis](Plan-Datenbasis) | ✅ (v1.7.3) |
| A20 | Umlaut-Restaurierung Altbestand: kuratierte Wortlisten-Korrektur (ae/oe/ue → echte Umlaute) in Profil-/Projekttexten. Neues Tool `profil_umlaute_reparieren(anwenden=False)` nach `skills_bereinigen`-Dry-Run-Muster; Schreiben nur ueber bestehende `db.update_*`-Whitelists (Anti-DB-Bypass #514); ss→ß nie automatisch; technologies-Felder ausgenommen; Pflicht-Backup vor Anwenden; ungemappte Kandidaten als Kuratierungs-Liste | #742 | [Plan-Datenbasis](Plan-Datenbasis) | ✅ (v1.7.5, 179 Tools) |
| A21 | PII-Altbestand-Sweep: reale Firmennamen aus der Bewerbungshistorie in Alt-Tests (test_v120_simulations), Skripten (check_urls_645), CHANGELOG-Alt-Eintrag und Code-Kommentar (email_service) durch fiktive Namen/<FIRMA> ersetzen; Abschluss-Check per grep gegen scrub_pii-Patterns. Neue Artefakte sind seit v1.7.7 per DoD-Punkt 7 (#675) abgedeckt. Ausnahmen dokumentiert: Portale/Vermittler als Quellen, Tchibo-Referenzfall #671 | #758 | — | ✅ (v1.8.0-beta.0) |
| A22 | Test-Infra: benannte pbp-*-Threads + pytest_runtest_teardown-hookwrapper joint sie VOR den Fixture-Finalizern (Linux-CI-Segfault); Zusatz-Fund: modul-globaler Tool-Timing-Ringbuffer im Slow-Calls-Test deterministisch geleert | #759 | — | ✅ (v1.8.0-beta.3) |
| A23 | Praxis-Bug 16.07., lokal REPRODUZIERT: der Such-Thread loggt pro Quelle massiv auf stderr; liest der MCP-Client stderr nicht kontinuierlich (Claude Desktop), laeuft der OS-Pipe-Puffer voll — der Log-write blockiert und haelt den Logging-Lock, die Tool-Middleware im Event-Loop haengt als naechstes daran: kein Tool antwortet mehr, Heartbeat friert ein, Dashboard/DB laufen weiter. Differential-Beweis: 35 Quellen + ungelesenes stderr = Freeze nach ~40 s; identischer Lauf mit gelesenem stderr = stabil. Fix: Console-Logging ueber Drop-on-full-Queue entkoppelt (logging_config.DropOnFullQueueHandler + QueueListener; Log-DATEI behaelt alles), Heartbeat VOR dem Log-Aufruf. Tests: test_v18_logging_backpressure_760.py (4) | #760 | — | ✅ (v1.8.0-beta.6) |

| A24 | **Dashboard blockiert MCP-Server bei Parallelbetrieb** (WAL waechst unbegrenzt, kein Checkpoint, kein erkennbares Fehlerbild; pbp_mcp_diagnose genau dann unerreichbar, wenn man sie braucht). Sofort-Kandidaten: Single-Instance-Lock, busy_timeout mit verstaendlicher Fehlermeldung, Dashboard-Hinweis in Export-Tools korrigieren, WAL-Checkpoint bei Leerlauf | #768 | [FAQ](FAQ) | ✅ (**v1.7.12 Stable** + beta.11: WAL-Hygiene — Checkpoint bei close/Auto-Engine, Diagnose-Sektion; Zweitprozess-Frage braucht den Live-Fall) |

| A25 | **Spalten-Affinitaet bei Text-IDs geheilt**: `documents.linked_application_id` hatte in gewachsenen Bestaenden INTEGER-Affinitaet — eine Hex-ID wie `42061e46` wurde still zu `4.2061e+50`, `1e960980` sogar zu `inf`. Folge: FK-Bruch beim Verknuepfen und, gefaehrlicher, still falsche Zuordnungen (`inf = inf` ist wahr, jede SELECT-Pruefung meldete sie als sauber). Heilung beim Start: Spalte auf TEXT, Werte gegen die ECHTEN IDs zurueckuebersetzt (nicht geraten); nur Mehrdeutiges wird geleert. Frische DBs waren nie betroffen (Schema-Parity-Fehlerklasse wie #738) | #796 | [FAQ](FAQ) | ✅ (**v1.7.11 Stable**) |
| A26 | **PII an der Quelle verhindern** — die DoD-Regel allein hat dreimal versagt (23.07. #763/#766; danach nochmal drei Issues am 31.07./06.08. MIT geltender Regel, eines mit Klarnamen, Mailadresse und zwei Telefonnummern eines Dritten → 07.08. geloescht, anonymisiert neu als #814/#815/#816). Gebaut: PreToolUse-Hook `gh_pii_guard.py` (blockt `gh issue/pr/release create|comment|edit` mit PII, prueft auch `--body-file` und Heredocs, live verifiziert) + Bestands-Sweep `gh_pii_sweep.py` + `FIKTIVE_FIRMEN`-Allowlist + gehaertete Telefon-Erkennung (matchte ueber Zeilenumbrueche und las `2020-2024` als Nummer — 16 von 60 Treffern Fehlalarm). **Offene Luecke: der Hook sieht nur den Bash-Weg, der GitHub-MCP laeuft daran vorbei** — genau dort entstanden alle drei Faelle. Vorschlag: anonymisierter Ausgabemodus in PBP + Server-Instruction | #817 | [FAQ](FAQ) | 🟨 (Hook+Sweep ✅ 07.08., Quellen-Fix offen) |
| A28 | **SQLite-Connection je Thread** (statt einer geteilten je Database-Instanz): execute+commit zweier Threads konnten sich gegenseitig committen/rollbacken, jeder Thread sah uncommittete Zwischenstaende der anderen (Wurzel des #857-Flakes, Naehrboden der A22-Segfault-Klasse). Jetzt threading.local + Registry; rollback_if_stale (#708) wirkt nur noch auf den eigenen Thread; close() checkpointet (#768) und schliesst alle Connections. 4 Isolationstests, die auf der alten Architektur nachweislich fehlschlagen. A27 als Nummer uebersprungen — in CLAUDE.md fuer #768 vergeben | #900 | — | ✅ (PR #901 Beta + **v1.7.15 Stable**) |
| A29 | **Wall-Clock-Budgets gegen stille MCP-Haenger**: schreibende Tools (meeting_hinzufuegen/-bearbeiten, todo_anlegen, dokument_verknuepfen) blieben 4 Minuten stumm bis zum Client-Timeout — ohne Wirkung, ohne Fehlermeldung; busy_timeout (30 s) haette einen SQLite-Lock gemeldet, es kam NICHTS, also Blockade auf Python-Ebene. Jetzt `services/tool_budget.py` (45 s, fester 4er-Pool wg. A28-Connections) mit status='timeout'-Ergebnis inkl. Sperrhalter (DB-freies Register `hintergrund_status.py`, Auto-Engine-Steps + Such-Thread melden sich an) und Idempotenz-Vertrag (erst lesen, dann wiederholen). pbp_mcp_diagnose antwortet auch bei DB-Blockade: einziger DB-Zugriff (Ollama-Genauigkeit) mit eigenem 3s-Kurzbudget | #915 | — | ✅ (**v1.7.17 Stable** + beta.12) |
| A30 | **CI-Timeout durch den Budget-Pool** (#915-Nachfix): die Pool-Worker hiessen `pbp-tool-budget-N` und wurden dadurch vom A22/#759-Test-Drain mit 15 s Timeout gejoint — Pool-Worker sind aber Idle-Dauerlaeufer und beenden sich nie. Folge: 15 s Teardown PRO TEST; die main-Suite lief in ihr 30-Minuten-Limit und wurde abgebrochen, waehrend die kleinere Stable-Suite knapp durchkam (der Fehler war nur auf einer Linie sichtbar). Messung: eine Testdatei 108,96 s -> 3,54 s, volle Suite >30 min -> 5:31 min. Fix: Praefix `pbpbudget-worker` (raus aus dem Drain-Namensraum) + `warte_auf_leerlauf()` — der Drain wartet auf LEERLAUF statt auf den Thread-Tod, was ohnehin die richtige Bedingung ist (ohne laufenden Auftrag haelt kein Worker aktive DB-Arbeit, A22-Segfault-Schutz bleibt) | #915 | — | ✅ (**v1.7.19 Stable** + beta.14) |
| A31 | **PII-Pruefer meldete Alltagswoerter als Firmentreffer** — `issue_text_pruefen` markierte das Wort "alten" mit `unsicher: false` und der Aufforderung, den Text nicht zu veroeffentlichen. Ein Fehlalarm im PFLICHTSCHRITT entwertet die begruendeten Treffer mit; nach dem dritten Mal wird der Hinweis ueberlesen (#825-Logik). MERKE: die im Issue vorgeschlagene Regel (grossgeschrieben = Treffer) traegt im Deutschen nur zur Haelfte — Substantive sind IMMER grossgeschrieben, und gerade Personaldienstleister heissen wie eines. Unterschieden wird deshalb nach dem ARTIKEL davor: ein Gattungsname steht mit Begleiter, eine Firma ohne; ein Rechtsformzusatz schlaegt beides und wird zuerst geprueft. Unsichere Treffer werden gemeldet, aber nie automatisch anonymisiert — ein Adjektiv durch einen Firmenplatzhalter zu ersetzen entstellt den Satz unbemerkt | #962 | — | ✅ (**v1.7.24 Stable**) |

## Teil B — Jobsuche & Quellen

34 Quellen-Adapter, Scraper-Health-System, Auto-Reactivate-Backoff, Profile-Cluster-Empfehlung. Die einzelnen Quellen sind in [Plan-Jobsuche](Plan-Jobsuche) gelistet.

| Nr | Funktion | Issue | Wiki | Status |
|---|---|---|---|---|
| B1 | Scraper-Plugin-Architektur (LegacyAdapter + AdapterResult) | #499 | [Jobportale](Jobportale) | ✅ |
| B2 | 34 Quellen-Adapter (HTTP/API, Browser, JobSpy) | mehrere | [Jobportale](Jobportale) | 🟨 (6 produktiv, 7 defekt, siehe [Health-Stand](Jobportale#health-stand-2026-06)) |
| B3 | Scraper-Health-System mit Auto-Reactivate-Backoff (24h/48h/72h/168h) | #432 | [Jobportale](Jobportale) | ✅ |
| B4 | Aktiver Quellen-Probe via `quellen_health_check` | #624 | — | 🟨 (Probe-URLs teilweise veraltet) |
| B5 | Profile-Cluster-basierte Quellen-Empfehlung | #590 | [Profile-Cluster](Profile-Cluster) | ✅ |
| B6 | Workday-DAX-Cluster fuer Konzern-Bewerbungen | #590 | [Jobportale](Jobportale) | ✅ |
| B7 | Suchprofile (mehrere parallel verwaltbar) | #564 | [Suchkriterien](Suchkriterien) | ✅ |
| B8 | Scoring (6 Kriterien: Skills/Erfahrung/Branche/Standort/Gehalt/Modell) | mehrere | [Tab-Stellen](Tab-Stellen) | ✅ |
| B9 | URL-Pflege-Pipeline (Detail-URL > jobId-rekonstruiert > Such-URL Fallback) | #436, #645 | [Stellen-Qualitaet](Stellen-Qualitaet) | ✅ |
| B10 | Stellenbeschreibung-Auto-Refetch (max 8/Lauf, Backoff bei 3 Fehlern) | #622 | [Tab-Stellen](Tab-Stellen) | ✅ |
| B11 | URL-Aging-Auto-Cleanup (404/expired → dismiss `veraltet_url`) | #645 | [Stellen-Qualitaet](Stellen-Qualitaet) | 🟨 (beta.73 ausgespielt, beta.72 hat es noch nicht) |
| B12 | 7 defekte Quellen — URL-Updates fuer ferchau/ingenieur_de, Deprecation fuer monster/solcom | #653 | [Jobportale](Jobportale) | 🟨 (URL-Fixes + Deprecation ✅ beta.77; gulp/kimeta/heise_jobs in B18) |
| B13 | `quellen_health_check` Probe-URLs aktualisieren: fehlende Probes ingenieur_de + ferchau ergaenzt + Konsistenz-Tests (#747, v1.7.4); Alt-Drift in v1.7.5 geschlossen (#748: Probe == Adapter — bundesagentur X-API-Key, workable v1-Widget-API, personio Adapter-Firma; RSS-Probes waren korrekt) | #747 #748 | [Plan-Jobsuche](Plan-Jobsuche) | ✅ (v1.7.5) |
| B14 | Chrome-Extension-Fallback fuer Login-Wall-Quellen | — | [Jobportale](Jobportale) | ✅ |
| B15 | Quellen-Rotation im job_runner | #590-C.4 | — | ⬜ |
| B16 | Eigene Karriereseiten-URLs als Custom-Quellen: `custom_quelle_hinzufuegen/anzeigen/loeschen`, Health-Ping im quellen_health_check, Browser-Handoff statt Auto-Scraping (bewusst — Karriereseiten sind zu heterogen fuer stabile Selektoren) | #627 | [Plan-Jobsuche](Plan-Jobsuche) | ✅ (v1.8.0-beta.5) |
| B17 | **Neuer Adapter: Adzuna API** (REST, kostenlos, deutsche Stellen) | #654 | [Jobportale](Jobportale) | ✅ |
| B18 | Playwright-SPA-Adapter (gulp/kimeta/heise_jobs): Teilschritt ✅ in beta.5 — Playwright/Chromium als I10-Komponente sichtbar+reparierbar (`playwright install`), Handoff deckt die Recherche; die portalspezifischen Selektoren bleiben ZURUECKGESTELLT bis Live-Browser-Inspection (Bedingung aus [Master-Plan-Optimierung](Master-Plan-Optimierung), JSON-API-Reverse-Engineering bevorzugt) | #656 | [Plan-Roadmap-v18](Plan-Roadmap-v18) | 🟨 (Komponente ✅ beta.5; Adapter ⏸ mit Bedingung) |
| B19 | Minus-Keywords: weiche Score-Abwertung zusaetzlich zu harten Ausschluss-Keywords (Backend: Tools + Scoring) | #667 | — | ✅ |
| B20 | Minus-Keywords Frontend-Sektion + Gewicht-Slider | #667 | — | ✅ (Backend beta.84, Frontend beta.89) |
| B21 | Scraper-Auto-Skip bei `consecutive_failures >= 5` (Total-Timeout-Bugfix) | #668 | — | ✅ |
| B22 | `stelle_manuell_anlegen` Duplikat-Erkennung verfeinern (Titel-Aehnlichkeit statt nur Firma+Keyword, URL als starkes Signal, `force=true`-Override statt hartem Block) | #670 | — | ✅ |
| B23 | Interne Jobsuche nach Zeitplan (taeglich/woechentlich/alle 3 Tage; nur Scraper-Quellen, Browser-Quellen bleiben manuell). Teil des Automatik-Schedulers | #678 | [Tab-Einstellungen](Tab-Einstellungen) | ✅ (beta.94) |
| B24 | Snapshot-Nachhol-Trigger: Auto-Engine-Step `snapshot_backfill` zieht den Bestand nach (DB-only, deterministisch; HTTP-Refetch beschreibungsloser Stellen laeuft im bestehenden #622-Step); Flag `auto_snapshot_backfill` | #688 | [Plan-Roadmap-v18](Plan-Roadmap-v18) | ✅ (v1.8.0-beta.2) |
| B25 | Scraper-Ausbau: `quelle_handoff` (langlebige Such-URLs + DOM-agnostisches Extraktions-JS, google_jobs_url-Muster) + `scraper_runs`-Historie (v52, Append je Lauf) + `quellen_langzeit_auswertung` (Trefferquote/Trend/Fehlerklassen/Empfehlung) | #735 | [Plan-Jobsuche](Plan-Jobsuche) | ✅ (v1.8.0-beta.5) |
| B26 | `quellen_health_check` mit hartem Wall-Clock-Budget (`budget_sekunden`, Default 90s) + **Teilergebnis** (`abgebrochen`, `nicht_geprueft`) statt 4-Minuten-MCP-Timeout ("No result received"); haengende Probes werden nicht mehr abgewartet (`shutdown(wait=False, cancel_futures=True)`), Custom-Pings haengen ebenfalls am Budget. Analog zu den Budget-Caps bei `stellen_auto_aussortieren`. Voraussetzung fuer den wiederkehrenden Quellen-Sweep (#761) | #762 #761 | [Jobportale](Jobportale) | ✅ (**v1.7.8 Stable** + v1.8.0-beta.7) |

| B27 | **URL-Qualitaet im Bestand heilen** (AK5 aus #645 war nie umgesetzt — der Scraper-Fix wirkte nur auf NEUE Laeufe). `is_search_result_url` erkannte pfadbasierte Such-URLs ohne Query nicht, darunter ausgerechnet die Form, die PBP fuer den Portal-Aufruf selbst baut (`stepstone.de/jobs/{keyword}`); Detail-Marker werden jetzt gegen den PFAD statt die ganze URL geprueft, sonst reisst `xing.com/jobs/<slug>-123456` mit. Neues Tool `stellen_urls_heilen` reklassifiziert in BEIDEN Richtungen und traegt bei leerer URL eine Such-URL nach. **Ehrliche Grenze:** echte Detail-URLs sind nicht rekonstruierbar — die Portal-IDs wurden beim INSERT nie persistiert | #763 (DSGVO-geloescht 23.07.) | [Jobportale](Jobportale) | ✅ (**v1.7.9 Stable** + v1.8.0-beta.8) |
| B28 | **Suchlauf-Tracking**: welche Suche fuehrt zu Bewerbungen? v1.7-Teil: `suchperformance_auswerten()` rueckwirkend aus Bestandsdaten (jobs.source × applications — Bewerbungsquote je Portal statt Trefferzahl). v1.8-Teil: `search_runs`/`search_run_jobs`-Tabellen, `suchlauf_protokollieren` fuer manuelle Laeufe, Query-Ebene, Ollama-Kontext (Beta-Linie hat mit B25 `scraper_runs` bereits die Lauf-Historie) | #783 | [Jobportale](Jobportale) | 🟨 (v1.7-Teil ✅ **v1.7.10** + beta.9: `suchperformance_auswerten` aus Bestandsdaten; v1.8-Rest: search_runs/Query-Ebene) |

| B29 | **Bundesagentur-Suche lief ins Leere**: Adapter fragte `pc/v4/jobs` ab — seit Sommer 2026 HTTP 404. Die produktivste Quelle lag still (zuletzt 3.732 Rohtreffer/Lauf). Live geprueft 06.08.: Suche v6 ✅, Details bleiben v4 (v5/v6 dort 403). v6 hat alle Feldnamen umbenannt, ein reiner Endpunkt-Tausch haette leere Stellen ergeben. Nach Umbau verifiziert: 100 Stellen, 0 unvollstaendig. Health-Probe zog denselben toten Endpunkt — jetzt per Regressionstest gekoppelt | #807 | [Jobportale](Jobportale) | ✅ (**v1.7.11 Stable**) |
| B30 | **Health-Check meldet falsch-gruen**: HTTP 200 allein beweist nicht, dass eine Quelle Stellen liefert. Drei belegte Muster: Probe auf demselben (toten) Endpunkt wie der Adapter; SPA-Catch-all liefert 200 mit HTML statt JSON; leere ATS-Liste bei falschem Firmen-Slug ist ebenfalls 200. Vorschlag: Content-Type- und Trefferzahl-Pruefung, dritter Status `verdaechtig`, Probe-Endpunkt aus dem Adapter ableiten | #808 | [Jobportale](Jobportale) | ⬜ |
| B31 | **Adzuna: fertige Quelle ohne Bedienweg** — Adapter seit #654 funktionsfaehig, liefert aber nie etwas, weil `adzuna_app_id`/`adzuna_app_key` fehlen und es KEIN Eingabefeld gibt (null Frontend-Treffer fuer `adzuna`). Free-Tier-API mit deutschen Stellen, war als zweite Generalquelle neben der Bundesagentur gedacht — nach #807 besonders relevant. Vorschlag: Eingabefeld + Testabruf beim Speichern + Status `konfiguration_fehlt` statt stiller 0 | #809 | [Jobportale](Jobportale) | ✅ (**v1.7.12 Stable** + beta.11: Eingabe+Testabruf; Rest-UI mit #808) |
| B32 | **kimeta wird gegen robots.txt gescrapt** — live geprueft 06.08.: `User-agent: *` → `Disallow: /` (namentliche Ausnahmen nur fuer Suchmaschinen/KI-Crawler, PBP steht nicht darauf; Adapter sendet zudem Browser-UA). Nicht reparieren, sondern entfernen oder auf Handoff (B25) umstellen. Dazu einmaliger Sweep ueber ALLE HTML-scrapenden Quellen mit dokumentiertem robots.txt-Stand je Adapter (Muster: API-Versions-Kommentar aus #807) und Aufnahmekriterium fuer neue Quellen | #810 | [Jobportale](Jobportale) | 🟨 (kimeta-Stopp ✅ **v1.7.12**; Rest: robots.txt-Sweep + Aufnahmekriterium) |
| B33 | **ATS-Quellen fragen fremde Firmen ab** — `DEFAULT_COMPANIES` ist eine statische Liste ohne Bezug zu Branche, Region oder Bewerbungshistorie des Nutzers. Live 06.08.: Greenhouse mit gueltigem Slug 200/188 Stellen ✅; SmartRecruiters + Workable 200 mit 0 Eintraegen; **Personio mit frei erfundenem Slug: 200 + 1,7 MB Marketing-Seite per Redirect, kein `<position>`** — schwerster #808-Fall, faellt auch durch eine Groessen-Plausibilisierung. Vorschlag: Slugs aus eigenem Bestand (Bewerbungen/Stellen/Kontakte) ableiten + speichern, Slug-Gueltigkeit inhaltlich und ueber die Ziel-Domain pruefen, Wunscharbeitgeber ergaenzbar (B16-Muster) | #811 | [Jobportale](Jobportale) | ⬜ |
| B34 | **GULP liefert nichts mehr** — live 06.08.: Projektliste 200 mit 9 KB Huelle (Projekte erst im Browser nachgeladen), hinterlegte JSON-API 404. Playwright-Weg existiert, ist aber I10-abhaengig und eine kurzlebige DOM-Wette (B18-Lehre) — fuer eine einzelne Freelance-Boerse unverhaeltnismaessig. Vorschlag: auf Handoff (B25) umstellen, vorher pruefen ob eine offizielle Projekt-Schnittstelle existiert; keine stille Fuehrung als aktive Quelle | #812 | [Jobportale](Jobportale) | ✅ (**v1.7.12**: Handoff; offene Recherche offizielle API) |
| B35 | **Quellen-Wahrheit**: 'deprecated' verdeckte erreichbare APIs (drei Quellen HTTP 200, standen als tot — sich selbst bestaetigender Zustand, weil deaktivierte Quellen nie wieder laufen); Freelance-Schiene komplett aus ohne Hinweis; Chrome-Quellen verrieten die Konto-Pflicht nicht. Jetzt `zugriffsart` je Quelle (api/browser/browser_login) + konto_url/login_hinweis, Aktivierungs-Dialog + 'Wartet auf dich'-Badge, `deaktiviert_am/-grund` + `letzte_probe_am/-status` als Spalten, quellen_health_check hebt erreichbare deaktivierte auf 'pruefen' (`wieder_erreichbar`), jobsuche_starten warnt bei Stellentyp ohne laufende Quelle (`STELLENTYP_QUELLEN`) | #906 | [Jobportale](Jobportale) | ✅ (**v1.7.17 Stable** + beta.12) |
| B36 | **LinkedIn-Voyager-Handoff**: am 17.08. erprobter Weg ueber die interne Voyager-API im eingeloggten Chrome (511 Rohtreffer, 59 Volltexte, CSRF aus JSESSIONID) — als Adapter-Vorlage dokumentiert. Umsetzung in der v1.8-Handoff-Architektur (B25/quelle_handoff, B18-Kontext); v1.7.17-Vorarbeit: linkedin ist browser_login mit Konto-Hinweis | #919 | [Jobportale](Jobportale) | ⬜ (v1.8, Welle B) |
| B37 | **Quelle `ferchau` wiederhergestellt** — stand als deprecated und lieferte 0 Stellen, obwohl die Seite 25 pro Abruf ausliefert. Der Parser suchte JSON-LD im DOM (dort steht nur ein Organization-Block); die Daten liegen escaped im SSR-Hydration-Payload. NEU `job_scraper/hydration.py` (jsonld_aus_hydration, liste_aus_hydration, entweiche_trennzeichen) — Scanner statt Regex, das Escaping ist mehrstufig. Der Adapter nutzt jetzt das plattform-eigene Offers-Array: Detail-Slug (Anker-Pflicht #766), ECHTE Gehaltsspanne (salary_estimated=False, zaehlt seit #918 wieder), Ort, Arbeitsmodell. Ein Abruf statt acht (der search-Parameter wirkt serverseitig nicht mehr, drei Begriffe lieferten identische 25 Stellen). MERKE: Soft-Hyphens (\u00ad) MITTEN im Wort waren der stille Killer — ohne Bereinigung matcht kein Keyword, von 25 Stellen kamen nur 7 durch. Live verifiziert 18.08.: 25/25 mit URL und echtem Gehalt. Uebertragbar auf weitere SPA-Karriereseiten | #925 | [Jobportale](Jobportale) | ✅ (**v1.7.19 Stable** + beta.14) |
| B38 | **Freelance-Schiene wiederhergestellt** — im Bestand standen alle vier Projektboersen auf deaktiviert, eine ohne einen einzigen Erfolg seit Bestehen, waehrend das Suchprofil Freelance mit Tages-/Stundensatz fuehrt (Befund 2 aus #906, jetzt mit Zahlen). Live-Test ALLER 16 deaktivierten Adapter: einer liefert 45 Projekte mit Link und Volltext — er lief nur nie. Ursache: `SEARCH_URLS` enthielt Slug-FRAGMENTE statt URLs; der Fallback greift genau ohne Suchkriterien (frisches Profil) -> null Treffer -> Auto-Deaktivierung -> nie wieder (#906-Zirkel). Mit Fix 87 Projekte allein ueber den Fallback. Guard-Test gegen Fragment-Fallbacks. MERKE: bei beiden reparierten Quellen ist der Query-Parameter tot und die THEMEN-Seite lebt. Statustabelle der uebrigen 15 im Issue | #926 | [Jobportale](Jobportale) | ✅ (**v1.7.19 Stable** + beta.14) |
| B39 | **Health-Check meldete falsch-gruen** — geprueft wurde nur der HTTP-Status. `scraper_diagnose` zeigte 93-98 % Erfolg fuer Quellen, die seit Wochen nichts lieferten; solange die Zahl nicht misst, was sie behauptet, ist sie schlimmer als keine Zahl. NEU `bewerte_inhalt()` mit drei Status: Content-Type (JSON-Quelle liefert HTML = SPA-Fallback), Trefferzahl (0 = `leer`, meist falscher Firmen-Slug), und eine unbekannte Struktur wird NICHT verurteilt. Beide Sonderstatus sind bewusst kein Fehler — eine echte Flaute darf keine Quelle abschalten. Eine Quelle gilt nur noch als wiederbelebt (#906), wenn sie auch Inhalt liefert | #808 | [Jobportale](Jobportale) | ✅ (**v1.7.23 Stable**) |

## Teil C — Stellen-Lifecycle & Bewertung

| Nr | Funktion | Issue | Wiki | Status |
|---|---|---|---|---|
| C1 | `stellen_anzeigen` mit Filter/Score/Quellen | — | [Tab-Stellen](Tab-Stellen) | ✅ |
| C2 | `stelle_bewerten` (Score) mit Ablehnungsgruende-Whitelist | #108 | — | ✅ |
| C3 | `stellen_bulk_bewerten` mit Filtern (#514 Anti-DB-Bypass) | #514 | [MCP-Tools](MCP-Tools) | ✅ |
| C4 | `stellen_bulk_bewerten` 90s-Wall-Clock-Budget | #646 | [FAQ](FAQ#646) | ✅ |
| C5 | `stellen_auto_aussortieren` via Lokaler AI (Profil-Match) | #586 | [Lokale-KI](Lokale-KI) | ✅ |
| C6 | `stellen_auto_aussortieren` Hard-Cap + Wall-Clock-Budget | #646 | [FAQ](FAQ#646) | ✅ |
| C7 | `stelle_manuell_anlegen` (LinkedIn/XING via Chrome-Extension) | #160 | — | ✅ |
| C8 | `stelle_bearbeiten` mit `url=`-Parameter (Backfill) | #645 | [Stellen-Qualitaet](Stellen-Qualitaet) | ✅ |
| C9 | `stelle_vergleichen` (Skills + Score + Gehalt + Standort) | #580 | — | ✅ |
| C10 | `stelle_mergen` (Master + Duplikat zusammenfuehren) | #470 | — | ✅ |
| C11 | `aehnliche_stellen_finden` (Token-Overlap) | #580 | — | ✅ |
| C12 | `fit_analyse` mit MUSS/PLUS-Hits + Risiko-Faktoren | mehrere | [Tab-Stellen](Tab-Stellen) | ✅ |
| C13 | `scoring_konfigurieren` (Slider fuer Gewichtungen) | — | [Suchkriterien](Suchkriterien) | ✅ |
| C14 | `stellen_qualitaet_pruefen` (URL-Health + Beschreibungs-Vollstaendigkeit) | #645 | [Stellen-Qualitaet](Stellen-Qualitaet) | 🟨 (beta.73, beta.72 noch nicht) |
| C15 | Adaptive Hints "Score unsicher / Beschreibung fehlt" | #594 | [Lern-System](Lern-System) | ✅ |
| C16 | Pin / Unpin von Top-Kandidaten | — | [Tab-Stellen](Tab-Stellen) | ✅ |
| C18 | `fit_analyse` mit 3-Stufen-Empfehlung (EMPFOHLEN/BEDINGT/NICHT_EMPFOHLEN) + k.o.-Kriterien | #662 | [Plan-Stellen](Plan-Stellen) | ✅ |
| C19 | `scoring_vorschau` robust gegen Bracket-Keys mit Einheit (`50km`) | #661 | — | ✅ |
| C20 | Ablehnungsgruende editierbar: dyn. Whitelist + 4 MCP-Tools + `is_active`-Spalte + Frontend-Tab | #663 | — | ✅ (Backend beta.85, Frontend beta.90) |
| C21 | `stelle_reaktivieren` MCP-Tool (Anti-DB-Bypass-Lueckenschluss) | #664 | — | ✅ |
| C22 | Ablehnungsgruende loeschen (mit Pflicht-Neuzuordnung) + umbenennen (Cascade auf jobs, Merge) + `ablehnungsgrund_loeschen`-Tool. User-Test-Fix | #663 | [Tab-Einstellungen](Tab-Einstellungen) | ✅ (beta.92) |
| C17 | Outcome-Signal in `fit_analyse` (Warnung bei aussortierten Aehnlichen) | #648 | [Tab-Stellen](Tab-Stellen) | ✅ |
| C23 | Volltext-Snapshot beim Anlegen einer Stelle (unveraenderliches Feld `description_snapshot` + Quelle/Zeitstempel, Schema v50; fit_analyse-Fallback bei weggebrochener Live-Beschreibung; kein Setter kann ueberschreiben) | #687 | [Plan-Roadmap-v18](Plan-Roadmap-v18) | ✅ (v1.8.0-beta.2) |
| C24 | Hochschulabschluss-Malus konfigurierbar: als Scoring-Dimension (Default -2 rueckwaertskompatibel, ignorierbar, wirkt bei `scores_neu_berechnen`). Umgesetzt in beta.107 mit Schema v48 (`scoring_config`-Eintrag, Migration `if from_ver < 48`); Status war hier nur nicht nachgezogen (Plan-Hygiene 2026-07-03) | #698 | — | ✅ (beta.107, Tests: test_v17_hochschul_malus_698.py) |
| C25 | MINUS-Keyword-Matching mit Wortgrenzen + Phrasen-Match fuer Mehrwort-Keywords ('Product Manager' darf nicht in 'Project Manager'-Stellen feuern, -12-Punkte-Fehlabwertung) | #755 | v1.7.7 | ✅ |
| C26 | **AUSSCHLUSS-Keywords strikt** (Schwester von C25): der HARTE K.o. matchte fuzzy und war damit lockerer als die weiche MINUS-Abwertung. Bei Mehrwort-Keywords genuegte, dass die Einzelwoerter irgendwo im Text stehen — je laenger der Text, desto wahrscheinlicher der Fehlalarm, also ausgerechnet beim empfohlenen Volltext-Nachpflegen (3x belegt: 59/39/15 -> 0). Deterministisch reproduziert: 'Product Manager' feuerte auf einem PLM-Volltext ('product lifecycle' + 'manager der Fachabteilung'). Jetzt `_strict_keyword_match`; zusaetzlich nennt `stelle_bearbeiten` den K.o.-Grund statt kommentarlos 0. NICHT die im Issue vermutete Ursache (Recompute-Reihenfolge in `stelle_bearbeiten` war korrekt) | #762 | [Suchkriterien](Suchkriterien) | ✅ (**v1.7.8 Stable** + v1.8.0-beta.7) |
| C27 | Volltext-Workflow ehrlich: `fit_analyse` liefert `beschreibung_kurz` + `score_zuverlaessig` — ein reiner Kurztext (typisch nach `stelle_manuell_anlegen`) ist ausdruecklich KEINE fachliche Absage mehr statt „NICHT_EMPFOHLEN — Gap zu gross"; `stelle_manuell_anlegen` weist aktiv auf fehlende Detail-URL (sonst blockiert `stellenbeschreibung_nachladen`) und zu kurzen Text hin | #762 | [Tab-Stellen](Tab-Stellen) | ✅ (**v1.7.8 Stable** + v1.8.0-beta.7) |

| C28 | **Anker-Pflicht: keine Stelle ohne Verfolgbarkeit.** Praxis-Fall 23.07.: von acht aktiven Stellen hatte KEINE einen nachvollziehbaren Weg zur Ausschreibung; mehrere waren mit einer zusammenfassenden Notiz statt der echten Anzeige angelegt. Neuer Helper `services/stellen_anker.py` — mindestens einer von drei Ankern (Detail-URL, verknuepftes Dokument, Ansprechpartner). Eine Such-URL zaehlt bewusst NICHT, eine lange `description` auch nicht (genau die Claude-Zusammenfassung liest sich wie eine Anzeige). Wirksam in `stelle_manuell_anlegen` (`anker_warnung` + neue Kontakt-Parameter), `stellen_anzeigen` (Markierung) und `bewerbung_erstellen` (Pruefpunkt vor den Unterlagen). Kein harter Block — die Eingaben zu verwerfen waere schlimmer als der fehlende Anker | #766 (DSGVO-geloescht 23.07.) | [Tab-Stellen](Tab-Stellen) | ✅ (**v1.7.9 Stable** + v1.8.0-beta.8) |
| C29 | **Scoring-Kalibrierung**: `kalibrierung_backtest()` als reine SCHATTENRECHNUNG (nie scores_neu_berechnen; Schwellen-Vorschlag = niedrigster Bewerbungs-Score × 0,8; Warnung wenn historische Bewerbung unter die Schwelle fiele), IDF-Seltenheitsgewichtung + Top-5-Deckelung als Opt-in (Default aus, Backtest vergleicht beide Modi), Einzelgewichte pro Keyword, DE/EN-Paar-Hinweis fuer Ausschluss-Klassiker. v1.8-Teil: Kalibrierungs-Schleife im Automatik-Lernzyklus | #778 | [Suchkriterien](Suchkriterien) | 🟨 (Teil 1-3 ✅ **v1.7.10** + beta.9: Backtest/IDF-Opt-in/Einzelgewichte; Teil 4 Automatik-Lernzyklus = v1.8) |
| C30 | **Repost-Erkennung**: neu gefundene Stelle entspricht bereits beworbener Bewerbung (Firma+Titel-Aehnlichkeit gegen applications, compute-on-read ohne Schema-Bump) → Warnung in stellen_anzeigen/fit_analyse/firma_kontext, NIE Auto-Aussortierung; Ablehnungsgrund-Rueckfrage bei status='abgelehnt'; rekonstruierte Bewerbungen gekennzeichnet (abgeleitet). v1.8-Teil: cv_path-Textextraktion ins Stilarchiv | #782 | [Tab-Stellen](Tab-Stellen) | 🟨 (v1.7-Teil ✅ **v1.7.10** + beta.9: Repost-Warnung 3x, Grund-Rueckfrage, Rekonstruiert-Kennzeichen; v1.8-Rest: cv_path-Stilarchiv) |

| C31 | **Blacklist-Ausnahme je Titel**: Ein Firmen-Block wirkt pauschal, seine Begruendung stammt aber fast immer aus der Bewertung EINER Stelle — bei Personaldienstleistern wirft das die fachlich passenden Treffer mit weg (belegt: Block mit Begruendung „kein PLM-Fit" blockte eine PLM-Stelle). Neu `ausser_wenn_titel_enthaelt`: Firma bleibt geblockt, Fachrollen kommen durch. Wirkt beim Anlegen, im Scraper-Pfad und retroaktiv in `blacklist_anwenden` | #790 | [Suchkriterien](Suchkriterien) | ✅ (**v1.7.11 Stable**) |
| C32 | **Scoring: Boilerplate-Treffer + Doppelzaehlung + Empfehlung ohne Wirkung** (belegter Fall: fachfremde Servicetechniker-Stelle Score 36 ueber einer Zielprofil-Rolle — alle 8 Keyword-Treffer im Firmen-Werbeabsatz; PLM/Product Lifecycle in MUSS UND PLUS doppelt gewertet; Wiedergaenger-k.o. korrekt erkannt, aber stellen_anzeigen sortiert rein nach Score). Fix: Abschnitts-/Wir-Absatz-Erkennung mit Abwertung (Faktor 0.25, Gate bleibt bestanden, Flag `_treffer_nur_firmenabsatz`), MUSS/PLUS-Dedup auf normalisierten Begriffen, `empfehlung` compute-on-read in stellen_anzeigen + NICHT_EMPFOHLEN sinkt + `nur_empfohlen`, geschaetzte Gehaelter neutral statt halbiert | #827 | [Suchkriterien](Suchkriterien) | ✅ (**v1.7.12 Stable** + beta.11) |
| C33 | **Blacklist-Eintraege aenderbar/deaktivierbar** (analog Ablehnungsgruende C20/#663): `aendern`/`deaktivieren`/`aktivieren`, entry_id im hinzufuegen-Result, created_at bleibt, `updated_at`+`grund_vorher` als Safety-Net-Spalten. ACHTUNG: Deaktiv-Filter muss in ALLE drei Wirkorte (is_company_blacklisted, Sofort-Deaktivierung, blacklist_anwenden) — sonst #807/#808-Klasse. Kategorienurteil-Hinweis beim Anlegen (belegt: Einzelfall-Erfahrung als Gattungsurteil formuliert verzerrte zwei unbeteiligte Bewertungen) | #828 | [Suchkriterien](Suchkriterien) | ✅ (**v1.7.12 Stable** + beta.11) |
| C34 | **Scoring-Regler ueber MCP repariert + Score-Pfade vereinheitlicht** (4 Defekte): (A) 'setzen' legte Dubletten an — Altzeile samt ignore_flag unerreichbar, jetzt echtes UPSERT + Aktion 'loeschen' + set_by_user (Automatik unantastbar); (B) Tie-Break deterministisch (Profil-Zeile gewinnt) + Dubletten-Migration; (C) Entfernungs-Lerneffekt INVERTIERT — '50km' traf via Ziffern-Extraktion das Bracket 50 (= Stellen BIS 50 km, -10 auf nahe, -8 auf 600 km), jetzt Lern-Malus in Stufe 999, Altzeilen migriert, Bracket-Semantik dokumentiert; (D) fit_analyse wendete keywords_ausschluss NICHT an (Score 0 und 88 gleichzeitig, je nach Pfad) — jetzt strikt + notiz-bereinigt in beiden Pfaden, scores_neu_berechnen nennt Gruende (`auffaellige_aenderungen`), #603-Konvention in Tool-Docstrings + Trenner-Warnung | #917 | [Suchkriterien](Suchkriterien) | ✅ (**v1.7.17 Stable** + beta.12) |
| C35 | **Zwei Metadaten-Fehler im Basis-Score** — (1, v1.7.17) **Schaetz-Gehalt-Regression**: der #827-Fix sass nur im Listen-Score — fit_analyse vergab weiter +8 fuer geschaetzte Spannen (18 % des Belegfall-Scores fuer eine Anzeige ohne Gehaltsangabe). Beide Pfade neutral mit transparentem 0-Eintrag. (2, v1.7.18) **Hochschulabschluss-Erkennung lag in BEIDE Richtungen falsch**: sie lief ueber den GESAMTEN Datensatz — die LinkedIn-Bewerberstatistik ('21 % haben den Abschluss Master') ist eine Aussage ueber ANDERE Bewerber und loeste den ATS-Risiko-Alarm bei einer Anzeige ohne Abschluss-Anforderung aus; umgekehrt fehlten die englischen Muster komplett ('Educational Background: Bachelor's degree' wurde NICHT erkannt, echtes Risiko verschwiegen). Jetzt: Notizen + Statistik-Zeilen raus, englische Muster + Oeffnungsklauseln ergaenzt, Whitespace-Glaettung (Anzeigen brechen mitten in der Phrase um — ohne Glaettung griff ausgerechnet die Oeffnungsklausel nicht). Fixtures nach beiden realen Anzeigen | #918 | [Suchkriterien](Suchkriterien) | ✅ (**v1.7.17/v1.7.18 Stable** + beta.12/13) |
| C36 | **EUR/hour als Tagessatz gelesen**: englische Stundensatz-Formate ('Rate: 100 EUR/hour', 'EUR 90 per hour') im Extraktor + eigener stuendlich-Zweig in fit_analyse/scoring_service — min_stundensatz wurde vorher NIE ausgewertet, passende Freelance-Stellen verschwanden lautlos (Faktor 8) | #920 | [Suchkriterien](Suchkriterien) | ✅ (**v1.7.17 Stable** + beta.12) |
| C37 | **Entfernung-Gehalt-Kompensation** ('km sind ein Malus, der durch Verdienst behoben werden kann'): Dimension `entfernung_gehalt_kompensation/spanne` (EUR/Jahr, Default 0 = aus) — echtes Gehalt ueber Wunsch reduziert den Entfernungs-Malus linear, bei Wunsch+Spanne auf 0; NIE mit Schaetzungen (#827-Regel); identisch in calculate_score, fit_analyse (Basis/Grad/Gutschrift getrennt) und den Brackets | #910 | [Suchkriterien](Suchkriterien) | ✅ (**v1.7.17 Stable** + beta.12) |
| C38 | **Ablehnungsgrund-Vokabular durchgesetzt**: 101 Freitext-Gruende in 182 Datensaetzen, die drei haeufigsten Signale ohne Lerneffekt, fuenf Schreibweisen fuer 'duplikat'. Zentrales Vokabular `services/ablehnungsgruende.py`, Schreibschutz in db.dismiss_job (dem Nadeloehr ALLER Pfade inkl. auto:-Prefix), Freitext in die neue Spalte `jobs.dismiss_note`, Bestands-Migration mit Bericht (Original bleibt als Note), NEU regulaer: `falsches_system` (Plattform) + `falsche_branche` (Branche) | #913 | [Suchkriterien](Suchkriterien) | ✅ (**v1.7.17 Stable** + beta.12) |
| C39 | **Anzeigentext wurde bei 2000 Zeichen gekappt GESPEICHERT** — 38 Stellen in 26 Adaptern, drei davon im Browser-JS. Die Grenze sass in der ABLAGE statt in der AUSGABE und traf systematisch den Anforderungsteil: Stellenanzeigen beginnen mit der Unternehmensvorstellung, Abschluss/Berufsjahre/Sprachen/Befristung stehen am Ende. MERKE: `fetch_description_from_detail` hatte `max_chars=2000` als DEFAULT — damit kappte ausgerechnet der REFETCH, der duenne Beschreibungen heilen soll; die Kette aus #622/#756 lief deshalb ins Leere, und `set_description_snapshot_if_empty` zementierte den halben Text als unveraenderlichen Snapshot. Der Fehler war stumm (`status: ok`), und eine nie angelegte Stelle taucht in KEINER Statistik auf. NEU `job_scraper/textgrenzen.py` (SPEICHER_MAX als Notbremse, AUSGABE_MAX fuer Antworten), Guard-Test gegen Rueckfall, `beschreibungen_nachladen_bestand` fuer den Altbestand | #952 | [Jobportale](Jobportale) | ✅ (**v1.7.23 Stable**) |
| C40 | **Abschluss-Erkennung uebersah beschreibende Formulierungen** — "Dein Studium bildet die Ausgangsbasis" galt als 'kein Abschluss gefordert'. Die Richtung des Fehlers ist die unangenehme: nicht erkannt heisst `false`, und das ist ein k.o.-Kriterium. MERKE zum Ueberschiessen: die erste Fassung meldete zwei von fuenf Studierenden-Anzeigen faelschlich als abschlusspflichtig — dort ist 'Studium' die ZIELGRUPPE. Auch ein BESTEHENDES Muster war betroffen. Geloest ueber den Kontext: bei Werkstudent/Praktikum/dual zaehlen nur noch ausdruecklich ABGESCHLOSSENE Formulierungen. Aufgefallen ist das durch die Gegenprobe, nicht durch Nachdenken | #955 | — | ✅ (**v1.7.23 Stable**) |
| C41 | **Zwei Rechenwege, zwei Scores fuer dieselbe Stelle** — `scoring_vorschau` meldete 3,0, `fit_analyse` unmittelbar danach 20,8 und schrieb die 20 in die DB; welcher Wert in der Liste stand, hing davon ab, welches Tool zuletzt lief. Gemessene Divergenz bis 6 Punkte auf 21. Ursache waren ZWEI EIGENE Regeln, die nur in `calculate_score` sassen: das MUSS-Tor (#940) und der Rahmen-Deckel (#942). MERKE: eine Regel in einen von zwei parallelen Rechenwegen einzubauen verschiebt die Divergenz nur. `fit_analyse` trug den Kommentar "dieselbe Logik wie calculate_score" FUENFMAL (#762/#778/#827/#910/#917) — ein Kommentar haelt nichts zusammen, ein Guard-Test ueber zehn Faelle schon. Zusaetzlich: `fit_analyse` schreibt nicht mehr als Nebenwirkung (#539 umgekehrt), Abweichungen werden BENANNT | #963 | [MCP-Tools](MCP-Tools) | ✅ (**v1.7.24 Stable**) |
| C42 | **Unbekannte Entfernung wirkte wie Naehe** — von vier aktiven Stellen trug genau eine keine Entfernung: die weiteste (~230 km). `if dist is not None:` uebersprang die Dimension, der Malus entfiel, und sie stand mit dem hoechsten Score oben. MERKE: ein stiller Bonus fuer schlechte Datenqualitaet ist das Gegenteil dessen, was ein Scoring leisten soll. Ausloeser war ein Klammerzusatz im Ortsstring, an dem das Geocoding scheiterte — Orte werden jetzt vor dem Geocoding bereinigt, ein Fehlschlag wird in `scoring_vorschau` und `stellen_qualitaet_pruefen` benannt statt verschwiegen. Bewusst OHNE Ersatzzahl. Nebenbefund: HTML-Entities werden in `save_jobs` aufgeloest (Nadeloehr-Muster wie #913/#924) — ein Titel mit `&amp;` wird von keinem Keyword mit Und-Zeichen gefunden | #965 | [Jobportale](Jobportale) | 🟨 (Befund 1 ✅ **v1.7.24**; Befund 2 Reisewiderstand offen, Feature) |
| C43 | **Aussortier-Urteil wog mehr als seine Grundlage** — eine Stelle wurde abgewertet, weil dieselbe Rolle zweimal mit `gehalt_zu_niedrig` verworfen worden war; beide Male an einem Anzeigen-Rumpf von rund 160 Zeichen und auf Basis einer GESCHAETZTEN Spanne. #827 hatte die Regel (geschaetztes Gehalt zaehlt neutral) schon gezogen — sie wirkte nur nach vorn. Gruende tragen jetzt eine Guete, schwache zaehlen halb, der Hinweistext nennt die Grundlage. Kein Auto-Fix. MERKE zur Abgrenzung: textabhaengig sind nur Gruende, die WIRKLICH nur im Anzeigentext stehen — eine zu breite Liste liess den Mechanismus verstummen (zehn rote Alt-Tests), und ein FEHLENDES Feld ist 'unbekannt', nicht 'schwach'. Nebenbefund: `fit_analyse` und `firma_kontext` zaehlten dieselben Gruende verschieden, jetzt beide Stellen je Grund | #966 | [MCP-Tools](MCP-Tools) | ✅ (**v1.7.24 Stable**) |

## Teil D — Bewerbungs-Lifecycle

| Nr | Funktion | Issue | Wiki | Status |
|---|---|---|---|---|
| D1 | Bewerbungs-Wizard (Anschreiben + Doku-Zuordnung + Status) | — | [Tab-Bewerbungen](Tab-Bewerbungen) | ✅ |
| D2 | Status-Lifecycle (offen → beworben → interview → angenommen/abgelehnt) | — | [Tab-Bewerbungen](Tab-Bewerbungen) | ✅ |
| D3 | Event-Timeline pro Bewerbung (jedes Status-Update als Event) | — | [Tab-Bewerbungen](Tab-Bewerbungen) | ✅ |
| D4 | Follow-up / Nachfass mit Auto-Reminder | — | [Workflows](Workflows) | ✅ |
| D5 | Recruiter-Inbound-Workflow (Anfrage → optional ablehnen oder anlegen) | — | [MCP-Tools](MCP-Tools) | ✅ |
| D6 | Bewerbung ↔ Stelle n:m-Verknuepfung (eine Stelle → mehrere Varianten) | #472 | — | ✅ |
| D7 | Bewerbungs-Bericht-Export (PDF/XLSX/ZIP) | #313 | — | ✅ |
| D8 | Bewerbungs-Print-Layout (HTML-Protokoll mit Timeline+Doku) | #313 | — | ✅ |
| D9 | `bewerbung_event_datum_setzen` (Status-Datum nachtraeglich korrigieren) | #631 | [MCP-Tools](MCP-Tools) | ✅ |
| D10 | Kontakte-System (Recruiter, Hiring Manager, ...) mit Kategorien | #607 | — | ✅ |
| D11 | Kontakte aus Bestand importieren (Bewerbungen + Mails durchsuchen) | #563 | — | ✅ |
| D12 | Phantom-Bewerbungen aus CV-Dateinamen verhindern | #642 | [FAQ](FAQ) | ✅ |
| D13 | Mail-Doku-Verknuepfung (`email_verknuepfen` mit getrennten ID-Raeumen) | #644 | — | ✅ |
| D14 | Interview-Reflexion (eigene Notizen pro Interview-Termin) | — | — | ✅ |
| D15 | Nachfass-Trigger bei Status ohne Update >7 Tage (Adaptive Hint + Elwosa) | #650 | [Tab-Bewerbungen](Tab-Bewerbungen) | ✅ |
| D17 | `nachfass_planen` Dubletten-Check (MCP-Teil) | #665 | — | ✅ |
| D18 | `nachfass_planen` Frontend: Direkt-Abhaken-Button in "Offene Aktionen" | #665 | — | ✅ (Backend beta.85, Frontend beta.90) |
| D19 | Generisches Task/Todo-System: Schema v45 + 4 MCP-Tools + REST-API + Frontend-Sektion | #666 | — | ✅ (Backend beta.85, Frontend beta.90) |
| D20 | `recherche_speichern` Bugfix: Bewerbung-Recherche landete in `applications.fit_analyse` (Kollision + unsichtbar) — jetzt ins anzeigbare `research_notes` der verknuepften Stelle geroutet, Dedupe, klare Meldung ohne Stelle | #672 | [Tab-Bewerbungen](Tab-Bewerbungen) | ✅ (beta.97) |
| D21 | Recherchen in Timeline/Details sichtbar machen (eigener Abschnitt, alle Kategorien) | #673 | [Tab-Bewerbungen](Tab-Bewerbungen) | ✅ (beta.98 — `recherchen`-Abschnitt in `bewerbung_details` + Detail-Dialog, auf-/zuklappbar pro Kategorie) |
| D22 | Ein-Schritt-Persistenz fuer Recherche-Tools + Kategorie-Routing (eigene Tabelle `research_notes`, Schema v46) | #674 | [MCP-Tools](MCP-Tools) | ✅ (beta.98 — Tabelle research_notes + add/get-Helper; firmen_recherche/branchen_trends/skill_gap_analyse persistieren optional direkt) |
| D23 | Aufgaben mit „Erledigt bis"-Datum (Frontend-Datumsfeld) + prominente Dashboard-Warnung bei Ueberfaelligkeit (`get_overdue_tasks` → Workspace-Summary) | #683 | [Tab-Bewerbungen](Tab-Bewerbungen) | ✅ (beta.100) |
| D24 | Kontakte-Untermenue „Referenzen": Kontakte als Referenz markieren (Art aus Whitelist + Zeitraum + Bemerkung, optional Bewerbungs-/Projektbezug), Filter + Referenzliste-Export (DOCX/PDF). Eigene Tabelle `contact_references` (Migration: naechste freie Schema-Nummer bei Umsetzung — v49 ist fuer die `components`-Tabelle aus beta.0 reserviert; in `_migrate` UND `SCHEMA_SQL` — A19-Parity beachten); Verhaeltnis zur bestehenden System-Kategorie `referenz` definieren (Tabelle = Quelle der Wahrheit) | #740 | [Tab-Kontakte](Tab-Kontakte) | ⬜ (Welle D) |

| D25 | **`applications.job_hash` und `application_jobs` synchron halten.** Belegter Fall: Bewerbung auf einen Repost umgehaengt, Junction korrekt, Legacy-Spalte blieb auf der alten Stelle — die UI liest `job_hash` und zeigte weiter die tote Anzeige mit altem Score. `add_application` legte ueberhaupt keine Junction-Zeile an, seit v34 lief sie strukturell leer. Junction ist jetzt fuehrend, Legacy-Spalte wird mitgezogen (beim Entknuepfen der primaeren Stelle rueckt die naechste nach). Neues Tool `bewerbungs_stellen_abgleichen` heilt den Bestand | #764 | [Tab-Bewerbungen](Tab-Bewerbungen) | ✅ (**v1.7.9 Stable** + v1.8.0-beta.8) |
| D26 | **Link zur Original-Anzeige sichtbar und eindeutig.** Stellendetail zeigte bei leerer URL kommentarlos nichts; in der Bewerbungs-Timeline standen zwei identisch beschriftete Links („Stellenanzeige oeffnen“) auf verschiedene URLs. Jetzt immer eine sichtbare Aussage (Link / Suchseiten-Hinweis / „kein Link hinterlegt“) und genau ein Link je Bedeutung („Anzeige zum Bewerbungszeitpunkt“ vs. „Aktuelle Ausschreibung“). Die Frontend-Klassifikation spiegelt das Backend, ein CI-Schritt prueft dieselben Faelle auf beiden Seiten | #765 | [Tab-Bewerbungen](Tab-Bewerbungen) | ✅ (**v1.7.9 Stable** + v1.8.0-beta.8) |
| D27 | **applied_at-Nachtrag + Status `arbeitgeber_ausgefallen`**: Statuswechsel, die eine Bewerbung voraussetzen, tragen leeres applied_at aus dem aeltesten Event nach; statistiken_abrufen weist Ausgeschlossene aus statt sie zu verschlucken; pbp_diagnose-Check mit auto_fix; neuer Status fuer arbeitgeberseitigen Ausfall (Insolvenz etc.) getrennt von zurueckgezogen, offer_rate zaehlt vorher vorliegende Angebote | #779 | [Tab-Bewerbungen](Tab-Bewerbungen) | ✅ (**v1.7.10** + v1.8.0-beta.9) |
| D28 | **Recruiter-Historie**: `kontakt_historie(suchbegriff)` (Name/E-Mail/Telefon inkl. Freitextfelder, Fuzzy) + `vermittler_historie(firma)` (Anfragen/Ausgaenge/Endkunden/Ansprechpartner/Zeitraum). v1.8-Teil: Auto-Kontakt-Anlage bei bewerbung_erstellen + Bestands-Migration des ansprechpartner-Freitexts | #780 | [Tab-Kontakte](Tab-Kontakte) | 🟨 (v1.7-Teil ✅ **v1.7.10** + beta.9: kontakt_historie + vermittler_historie; v1.8-Rest: Auto-Anlage + Migration) |
| D29 | **Statistik & Bericht erweitert**: zeitliche_kennzahlen (Median+Mittel, getrennt nach Ausgang), kanal_auswertung (Interview-Quote je Kanal), ablehnungs_kategorien (still/automatisch/nach Interview/eigene/Vermittler/extern — Quote bereinigt um externe Faelle), Vor-PBP-Fussnote (rekonstruierte Zeitraeume = Untergrenze), Notizfeld-Gespraeche-Check in pbp_diagnose (Liste, kein Auto-Anlegen), Aufwand in den Bericht | #781 | [Tab-Bewerbungen](Tab-Bewerbungen) | 🟨 (v1.7-Teil ✅ **v1.7.10** + beta.9: 3 Statistik-Bloecke, Bericht-Abschnitte, Fussnoten, Notiz-Check; v1.8-Rest: PDF-Diagramme) |

| D30 | **Termin-Dubletten**: `meeting_hinzufuegen` prueft jetzt auf bestehende Termine derselben Bewerbung im Zeitfenster (+/- 30 min) — bei Stellen (#670) und Nachfassungen (#665) gab es das laengst. Im belegten Fall ergaenzten sich die Dubletten sogar (einer Video-Link, einer Kontext). `wenn_dublette`: melden (Default) / zusammenfuehren (fuellt nur LEERE Felder) / trotzdem_neu; `termin_dubletten_bereinigen` fuer den Bestand | #804 | [Tab-Bewerbungen](Tab-Bewerbungen) | ✅ (**v1.7.11 Stable**) |
| D31 | **Interview-Nachbereitung vollwertig**: Reflexion im Frontend (REST + Formular, alle Felder optional, nachtraeglich editierbar), MEHRERE Reflexionen je Bewerbung (Upsert-Semantik war die 1:1-Bindung, kein Schema-Constraint), `meeting_id`-Bezug, Teilnehmer als Kontakte via contact_links (target_kind='meeting', role-Feld existiert seit #563), `interview_reflexion_loeschen`, `interview_lehren_auswerten` (Antwortarchiv, wiederkehrende Selbstkritik/Ueberraschungen mit Fallzahl-Regel min 4, Gefuehl-gegen-Ausgang; Beobachtung statt Urteil). Offener Rest: Reflexion ohne Bewerbungsbezug (mit #815 gemeinsam entscheiden) | #824 | [Tab-Bewerbungen](Tab-Bewerbungen) | 🟨 (Kern ✅ **v1.7.12** + beta.11; Rest: Reflexion ohne Bewerbungsbezug, #815-Muster) |
| D32 | **Vollstaendigkeits-Check Interview-Verfahren** in pbp_diagnose: nur-Vermittler-Kontakte (Guard: normalize_company gegen Bewerbungs-Firma), Interview-Termin ohne Teilnehmer/ohne Reflexion (braucht D31), Bewerbung ohne Kontakt jenseits beworben, Gespraech nur in Notizen (#781/6 integriert). KEIN auto_fix, jeder Befund einzeln dauerhaft abweisbar (profile_settings-JSON, Onboarding-Hints-Muster), Deeplinks im pbp://-Schema | #825 | [MCP-Tools](MCP-Tools) | ✅ (**v1.7.12 Stable** + beta.11) |
| D33 | **Transkript → Gedaechtnisprotokoll** (v1.8): Upload als doc_type interview_transkript (Text/MD/VTT/SRT), lokaler Verdichtungs-Vorschlag (TaskKind SUMMARIZE_TRANSCRIPT, [LOCAL, MANUAL], abschnittsweise wegen num_ctx #787), feldweise Bestaetigung, gefuehl NIE automatisch, Namen stets unbestaetigt + Kontakt-Abgleich, Provenienz-Vermerk (#750-Muster), Quelle danach loeschbar (Merker: auch Vektorindex #788), Stapel mit Einzelbestaetigung. Rechtlicher Rahmen dokumentiert (kein Aufforderungs-Text zum Mitschneiden) | #826 | [Plan-Bewerbungen](Plan-Bewerbungen) | ⬜ (v1.8, nach D31-Port) |
| D34 | **Offene Aktionen sagen WAS zu tun ist** (Nachfassungen ohne Inhalt — 8 von 9 templates leer, weil kein Aufrufweg sie befuellte; naechste_aktionen status-generisch: Interview-Vorschlaege ohne je ein Interview, 'zurueckgezogen' bei Funkstille, doppelte Prioritaeten). Auto-Nachfassungen mit fallbezogenem Inhalt (Ansprechpartner+Mail+Kanal aus dem Datensatz), `follow_up_bearbeiten`, Aktionen fallbezogen + 'abgelaufen' statt 'zurueckgezogen' + deterministische Rangfolge | #816 | [Tab-Bewerbungen](Tab-Bewerbungen) | ✅ (**v1.7.12 Stable** + beta.11) |
| D35 | **Aufgaben vollwertig bedienbar**: eigener Menuepunkt mit Gesamtsicht (drei Toepfe: Todos/Nachfassungen/Termine, Faelligkeits-Gruppen, Zeilen-Bedienung), Aufgaben OHNE Bewerbungsbezug (tasks.application_id nullable via writable_schema-Muster #796), `todo_bearbeiten`/`todo_hinfaellig`/`todo_details`/`aufgaben_uebersicht` + REST, Dashboard-Warnung direkt abhakbar, Erledigt-Haken als erkennbare Schaltflaeche (Befund: als Statussymbol gelesen) | #814 #815 | [Tab-Bewerbungen](Tab-Bewerbungen) | ✅ (**v1.7.12 Stable** + beta.11; Rest: Ruecklink Bewerbung→Aufgaben, pbp://-Aufloesung) |
| D36 | **Termin-Merge verwarf Texte**: beim Dubletten-Zusammenfuehren ging der Duplikat-Titel verloren — dort standen die einzigen Gespraechspartner-Namen. Abweichende Texte wandern als 'Alternative Bezeichnung' in die Notizen (nie ueberschreiben), Master-Wahl nach Informationsgehalt (Eigennamen-Signal 50x), `verlust_ohne_uebernahme` im Report | #916 | [Tab-Bewerbungen](Tab-Bewerbungen) | ✅ (**v1.7.17 Stable** + beta.12) |
| D37 | **Phantom-Termine aus zitierten Mail-Threads**: der Import EINER Mail mit Antwortverlauf legte VIER Termine an — die Sendezeiten der zitierten Vorgaengermails ('Am 28.07. um 17:17 schrieb ...'), alle als 'interview' mit erfundenen 60 Minuten. Der Extraktor lief ueber den kompletten Mailtext; ein Datum-Zeit-Treffer im Fliesstext genuegte. Folge: vermuellter Kalender, verfaelschte Aufwands-Statistik und — am schwersten — firma_kontext berichtete fuenf Interviews statt einem (die Regel 'nie aus dem Gedaechtnis, immer aus PBP' setzt voraus, dass PBP stimmt). Jetzt: `strip_quoted_reply` schneidet Zitatbloecke ab (Marker + '>'-Quotes), ein Datum allein genuegt NICHT mehr (Beleg noetig: ICS, Konferenzlink oder Terminvokabular im eigenen Text), kein pauschales 'interview' fuer Text-Ableitungen, plus Bestandsheilung `phantom_termine_bereinigen` (Report mit Begruendung, Loeschen nur nach Bestaetigung) | #922 | [Tab-Bewerbungen](Tab-Bewerbungen) | ✅ (**v1.7.18 Stable** + beta.13) |
| D38 | **Nachfassungen waren inhaltsleer** — fuenf von sieben ohne Beschreibung; wer sie oeffnete, sah Firma und Datum und musste den Rest suchen. Der Baustein existierte seit #816, wurde aber nur an ZWEI von VIER Anlagestellen benutzt, und der Bestand wurde nie nachgezogen. NEU `services/nachfass_text.py`, zusaetzlich beim LESEN erzeugt (eine Migration koennte den Text fuer geloeschte Bewerbungen ohnehin nicht rekonstruieren). Ueberholte Nachfassungen (Gespraech laeuft, Termin steht) werden automatisch hinfaellig — als eigener Automatik-Schritt VOR dem Reconciler, sonst legt dieser an, was der Aufraeumer im selben Lauf schliesst. Sortierung nach Verfahrensstand statt nur nach Datum. Fertiger Claude-Auftrag je Aufgabe | #945 | [FAQ](FAQ) | ✅ (**v1.7.23 Stable**) |
| D39 | **Statistik klassifizierte nach Datum statt nach Inhalt** — 'automatische Ablehnung' war zu 81 % falsch befuellt: die Kategorie entstand ALLEIN aus dem Zeitabstand, und bei rekonstruierten Altbewerbungen stehen Bewerbungs- und Absagedatum am selben Tag. 13 Faelle trugen woertlich 'Keine Rueckmeldung' — das Gegenteil. Die Kategorien fuehren zu ENTGEGENGESETZTEN Handlungen (Unterlagen pruefen gegen frueher nachfassen). Dasselbe Artefakt erzeugte den Median 0,0 Tage bei 'Zeit bis erste Reaktion'. MERKE: der Ausschluss gehoert auf den NULL-ABSTAND, nicht pauschal auf 'wenige Events' — eine echte Absage nach zwei Tagen hat oft nur zwei Ereignisse. Dazu: Ablehnung und Versanden getrennt, Sicherheitsgrad (belegt/vermutet/eigene Wertung), drei neue Auswertungen (Score-Band, Nachfass-Wirksamkeit, Trend) | #943 | [Statistiken](Statistiken) | ✅ (**v1.7.23 Stable**) |
| D40 | **Bewerbungsbericht: drei Ablehnungszahlen, falsche Summen** — der Bericht geht an die Arbeitsagentur. `get_rejection_patterns` machte einen LEFT JOIN auf `application_events` und zaehlte ZEILEN: eine Bewerbung mit zwei 'abgelehnt'-Ereignissen zaehlte doppelt (60 in der Statusverteilung, 64 im Fliesstext). Die Aufwandstabelle addierte sichtbar falsch, weil 'Gesamt' alle Dokumentarten summierte und die Spalten nur vier abdeckten. Abschnitt 9 listete Fehltreffer des Filters als 'versaeumte Gelegenheiten' — der Bericht machte einen Softwarefehler zu einem Vorwurf an den Nutzer. MERKE: ein Vokabular-Wert mit Schlusspunkt fiel aus der Whitelist und erschien doppelt als Kategorie; behoben im Normalisierer selbst. Dazu lesbare Bewerbungsliste, vollstaendiges Protokoll, Sternchen-Legende, Stoppwortliste, einheitliche Quellen-Taxonomie | #944 | — | ✅ (**v1.7.23 Stable**) |
| D41 | **Bewerbungsbezug einer Aufgabe nicht nachtraeglich setzbar** — seit #815 sind freie Aufgaben ohne Bezug erlaubt (richtig), damit ist der vergessene Bezug aber der haeufigste Fehlerfall, und die einzige Reparatur war Neuanlage plus hinfaellig: zwei Datensaetze fuer eine Aufgabe. `todo_bearbeiten` nimmt jetzt `bewerbung_id` ('-' loest den Bezug, wie bei `faellig_am`); eine erfundene ID wird abgewiesen statt still uebernommen | #960 | [MCP-Tools](MCP-Tools) | ✅ (**v1.7.24 Stable**) |

## Teil E — Dokumenten-Pipeline

| Nr | Funktion | Issue | Wiki | Status |
|---|---|---|---|---|
| E1 | Dokumenten-Upload + Auto-Klassifikation (CV/Anschreiben/Zeugnis/Mail/...) | — | [Tab-Dokumente](Tab-Dokumente) | ✅ |
| E2 | Lokale-AI-Profil-Extraktion (Skills, Stationen aus CV/Zeugnis) | — | [Profil-aus-Dokumenten](Profil-aus-Dokumenten) | ✅ |
| E3 | `/dokumente_verarbeiten`-Prompt (Routing: Profil/Mail/Anhang/Termin) | #634 | [Profil-aus-Dokumenten](Profil-aus-Dokumenten) | ✅ |
| E4 | Tiefenanalyse nach Basis-Extraktion (`basis_analysiert` weiterprozessieren) | #640 | — | ✅ |
| E5 | Bewerbungs-Anhang-Erkennung (`bewerbungs_dokumente_erkennen`) | — | [Tab-Dokumente](Tab-Dokumente) | ✅ |
| E6 | Lebenslauf-/Anschreiben-Generierung + Export (DOCX/PDF) | — | — | ✅ |
| E7 | Mail-Import (.msg/.eml/IMAP) + Auto-Status-Erkennung | — | — | ✅ |
| E8 | Mail-Anhang-Auto-Extract zu Dokumenten + Verknuepfung | — | — | ✅ |
| E9 | Auto-Klassifikation eingehender Mails via Lokale AI | — | [Lokale-KI](Lokale-KI) | ✅ |
| E10 | Doku-Integrity-Check (DB-Eintrag vs. Datei auf Disk + Auto-Fix) | #441 | — | ✅ |
| E11 | Dokumente verarbeiten — alle bewerbungsrelevanten Typen (Einladungen/Absagen/Termine) | #643 | [Plan-Dokumente](Plan-Dokumente) | ✅ |
| E12 | Auto-Tiefenanalyse-Step fuer `basis_analysiert`-Dokumente (max N/Lauf) | #651 | — | ✅ |
| E13 | Few-Shot fuer Recruiter-Anfrage-Klassifikator (Recall-Problem fixen) | #649 | — | ✅ |
| E14 | Doku-Typen erweitern + Per-Typ-Handler-System | #655 | [Profil-aus-Dokumenten](Profil-aus-Dokumenten) | ✅ |
| E15 | Dokument-Lifecycle Reparatur: `basis_analysiert` → `angewendet` fuer Korrespondenz entkoppeln | #658 | [Plan-Dokumente](Plan-Dokumente) | ✅ |
| E16 | Lifecycle-Spalte `aktiv`/`archiviert`/`veraltet` + Auto-Veralten | #657 | [Plan-Dokumente](Plan-Dokumente) | ✅ |
| E17 | Dokument-/E-Mail-Auto-Matching haerten: Bewerbungen mit Archiv-Status (abgelehnt/zurueckgezogen/abgelaufen) nie auto-verknuepfen (nur Vorschlag); Dateiname-Matcher `auto_assign_document` Schwelle 0.7→0.9 (Angleich an #523 „im Zweifel unverknuepft"); Ambiguitaets-Check bei Domain-Signalen (Vermittler-Agenturen, Liste `RECRUITER_DOMAIN_KEYWORDS`); Warnhinweis im Analyse-Plan (#686) bei abgeschlossenen Bewerbungen | #743 | [Plan-Dokumente](Plan-Dokumente) | ✅ (v1.7.3) |
| E18 | `dokument_text_setzen`: extracted_text nachtraeglich per MCP setzen (OCR-Ergebnisse) mit Provenienz-Pflicht — schliesst den Direkt-SQL-Bypass aus #750 | #750 | v1.7.7 | ✅ |
| E19 | Auto-OCR beim Import fuer gescannte PDFs (Tesseract via I10-Komponente, pypdfium2-Rendering, deu+eng, OSD-Rotation, Provenienz-Header, `dokument_ocr_ausfuehren` fuer Altbestand) — setzt E18 (✅ v1.7.7) voraus | #750 | [Plan-Roadmap-v18](Plan-Roadmap-v18) | ✅ (v1.8.0-beta.0) |
| E20 | **Lose/falsch verknuepfte Dokumente auffindbar** (48 von 223 lose, 9 gehoerten zu Bewerbungen, Antwort nur per Direkt-SQL = #514-Verstoss; drei FALSCH verknuepfte — unsichtbarer als fehlende): `dokumente_ohne_bewerbung` mit drei Verdachtssignalen (Thread-Geschwister hoch, Firmenname mittel, Vorgangs-Typ), Diagnose-Sektion, kaputte Verknuepfungen kritisch. KEIN auto_fix | #797 | [MCP-Tools](MCP-Tools) | 🟨 (v1.7-Teil ✅ **v1.7.12** + beta.11; v1.8-Rest: thread_key am Import-Pfad) |
| E21 | **Stellenangebot lag als 'sonstiges' und waere still abgehakt worden** — eine Recruiter-Mail mit vollstaendiger Stellenbeschreibung wurde als `sonstiges` klassifiziert; `dokumente_korrespondenz_abschliessen` setzt genau diese Dokumente sammelweise auf `angewendet`. Der Vorgang waere aus dem Analyse-Plan verschwunden und als erledigt gefuehrt, ohne dass je eine Stelle entsteht — der #833-Ausfallmodus: kein Fehler, der auffaellt, sondern einer, der wie Erfolg aussieht. MERKE: die Typ-Erkennung arbeitet fast nur am DATEINAMEN; der Text wird geladen, aber nur gegen feste Formulierungen geprueft. NEU `services/stellenangebot_erkennung.py` erkennt an der STRUKTUR (Rolle plus zwei Ausschreibungs-Merkmale), bewusst als LETZTER Schritt vor 'sonstiges'. `sonstiges` ist aus der Korrespondenz-Whitelist heraus; 'stellenanzeige'/'bewerbungsantwort' haben Handler; NEU `dokument_typen_nachziehen` fuer den Altbestand ('email' ist ein Transportweg, kein Dokumenttyp) | #961 | [Dokumente](Dokumente) | ✅ (**v1.7.24 Stable**) |

## Teil F — Lokale KI & Elwosa

| Nr | Funktion | Issue | Wiki | Status |
|---|---|---|---|---|
| F1 | LLM-Service-Routing (LOCAL/CLAUDE/MANUAL, TaskKind-Tabelle) | #512 | [Lokale-KI](Lokale-KI) | ✅ |
| F2 | Ollama-Integration mit Status-Caching + Auto-Detect | #591 | [Lokale-KI](Lokale-KI) | ✅ |
| F3 | Ollama-Modell-Selection mit `models_detail` (Name, Size, Family) | #592 | [Lokale-KI](Lokale-KI) | ✅ |
| F4 | Ollama Cold-Start-Fix (keep_alive 60min, Pre-Warmup) | #638 | [Lokale-KI](Lokale-KI) | ✅ |
| F5 | Ollama als permanente KI-Backbone fuer Hintergrund-Tasks | #638 | [Lokale-KI](Lokale-KI) | ✅ |
| F6 | Token-Klassen-Anzeige + Pre-Flight-Schaetzung pro Tool | #632 | — | 🟨 (Stufe 1 ✅, Pre-Flight-Schaetzung ⬜ Welle F) |
| F7 | Ollama-Genauigkeits-Statistik (auto-aussortiert vs. spaeter reaktiviert/beworben) | #638 | [Lokale-KI](Lokale-KI) | ✅ |
| F8 | Few-Shot-Beispiele aus User-History fuer match_job_to_skills | #638 | — | ✅ |
| F9 | `validate_job_quality` TaskKind (Stelle vollstaendig genug?) | #645 | [Stellen-Qualitaet](Stellen-Qualitaet) | 🟨 (beta.73, beta.72 noch nicht) |
| F10 | Ollama aus PBP heraus starten (wenn gestoppt) | #637 | — | ✅ |
| F11 | Elwosa Live-Statusanzeige mit Persoenlichkeit | #599 | [Elwosa](Elwosa) | ✅ |
| F12 | Elwosa Tonfall-Modi (aus/sachlich/minimal/humorvoll) | #612 | [Elwosa](Elwosa) | ✅ |
| F13 | Elwosa Varianz-Pools (Same-Day-Anti-Repeat) | #614 | [Elwosa](Elwosa) | ✅ |
| F14 | Elwosa Wiki-Snippets pro Page-Wechsel | #594 | [Elwosa](Elwosa) | ✅ |
| F15 | Elwosa Ollama-Live-Generierung + Claude-Eskalation (Ebene 1/2) | #669 | — | ⬜ (Welle F) |
| F17 | Elwosa KI-freies Safety-Net: Validierungs-Retry + Tageslebenszeichen-Garantie (rotierender Pool) | #669 | — | ✅ |
| F16 | Wiedergaenger-Erkenner: KI-freier DB-Check (Ebene 0) + Claude-Kontext in fit_analyse (Ebene 2). Firma+Domaene schon X-mal mit Grund Y verworfen. v1.7.7: rollen-sensitiv (F25) | #671 | — | ✅ (Ebene 0+2, Issue 2026-07-14 geschlossen; optionale Ollama-Ebene 1 als Rest-⬜ in Welle F) |
| F22 | Lern-System: Pattern-Analyse aus User-Aktivitaet (LLM, opt-in Telemetrie) — war faelschlich als zweites F15 nummeriert | #594 | [Lern-System](Lern-System) | ✅ |
| F21 | Transparenz + Steuerung der lokalen KI: Bereich "Was wurde aussortiert" + Lernprotokoll in den Einstellungen (Teil 1, beta.104); Insight-Stummschalten je Eintrag + kompletter Reset (POST /api/learning/insights/reset, Doppel-Klick-Bestaetigung) seit v1.7.6 | #689 | — | ✅ (v1.7.6) |
| F23 | Empfehlungs-Kanal: Ollama-Erkenntnisse, Empfehlungen-an-Claude und Bug-/Feature-Kandidaten sammeln + anzeigen; pro Eintrag auf User-Klick als GitHub-Issue (PII-gescrubbt) oder Mail an den Maintainer melden — nie automatisch; baut auf H17/problem_melden (v1.7.4) auf | #714 | — | ⬜ (Welle F) |
| F24 | Ollama-gestuetzte Keyword- und Jobtitel-Vorschlaege: neue TaskKinds EXTRACT_KEYWORDS/SUGGEST_JOB_TITLES (LOCAL bevorzugt, Heuristik-Fallback unveraendert), `keyword_vorschlaege` auch auf Profil-Basis (0 Bewerbungen), Quelle in Response gekennzeichnet, Feature-Gate ki_features. Zubringer fuer G17 | #745 | [Plan-Lokale-KI](Plan-Lokale-KI) | ✅ (v1.7.4) |
| F25 | Wiedergaenger rollen-sensitiv (#757 Stufe 1): k.o.-Warnung nur bei Rollen-Aehnlichkeit zu frueheren Aussortierungen derselben Firma — eine Firma kann passende UND unpassende Rollen ausschreiben (Praxis-Fall 13.07.) | #754 #757 | v1.7.7 | ✅ |
| F26 | Beschreibung-zuerst-Regel: keine fachliche Auto-Aussortierung ohne Stellenbeschreibung (erst nachladen), Score 0 ohne Beschreibung als 'unbewertet' kennzeichnen statt als Urteil | #756 | v1.7.7 | ✅ |
| F27 | Elwosa-Trigger-Engine bekommt Datums-Kontext: saisonale Linien monatsgenau (August-Linie nie im Juli), paused_until-Berechnung korrigiert | #752 | v1.7.7 | ✅ |
| F24 | Elwosa: nutzungsbasierte, anklickbare Feature-Tipps — user_activity_events erkennt selten/nie genutzte Funktionen, Elwosa stellt sie gezielt vor ([link:]-Markup zur Navigation bzw. copyPrompt fuer den fertigen Claude-Prompt). Spielt endlich die onboarding_hints (#652/G11) aus | #713 | — | ✅ (beta.104) |
| F18 | Ollama-Lern-Automatik: Pattern-Analyse + Doku-Lernen laeuft periodisch (Intervall einstellbar) statt nur bei offenem Dashboard. Teil des Automatik-Schedulers | #677 | [Tab-Einstellungen](Tab-Einstellungen) | ✅ (beta.94) |
| F19 | Elwosa nennt die echte Uhrzeit: `{zeit}`-Platzhalter (`format_uhrzeit`) statt fester Zeiten im Linientext | #679 | [Elwosa](Elwosa) | ✅ (beta.95) |
| F20 | Ollama-Zeitkontext: aktuelles Datum vor jeden lokalen LLM-Prompt (`_run_local`), damit Zeitraeume/Aktualitaet gegen das echte Jahr gerechnet werden | #679 | — | ✅ (beta.96) |

| F28 | **learned_insights-Fundament**: Tabelle (idempotentes Safety-Net OHNE Schema-Bump — v49 ist fuer components reserviert!), `erkenntnisse_ableiten(dry_run)` regelbasiert mit Evidenz+Konfidenz, `erkenntnisse_anzeigen`, `erkenntnis_bestaetigen` (Widerspruch = -1, nie erneut vorschlagen). GRUNDSATZ: keine Erkenntnis wird ohne Nutzerbestaetigung wirksam. v1.8-Teil: Anbindung an stellen_auto_aussortieren, LLM-gestuetzte Ableitung, Dashboard-Kuratierung, Automatik-Hook | #784 | [Lokale-KI](Lokale-KI) | 🟨 (Fundament ✅ **v1.7.10** + beta.9: Tabelle als Safety-Net, ableiten/anzeigen/bestaetigen; v1.8-Rest: LLM-Ableitung, Anbindung, Dashboard) |
| F29 | **Elwosa ueber Claude ansprechbar**: `elwosa_fragen(frage, roh)` mit PBP-Kontext-Injektion (Timeout = ehrliche Meldung, kein Claude-Fallback), `elwosa_prompt_kopieren(zweck)` liefert den Prompt ohne Ausfuehrung; Dialog-Log in elwosa_messages. Elwosa ist auskunftsfaehig, nicht urteilsfaehig. v1.8-Teil: Dashboard-Einsicht | #774 | [Elwosa](Elwosa) | 🟨 (Fundament ✅ **v1.7.10** + beta.9: elwosa_fragen + elwosa_prompt_kopieren('freie_frage'); v1.8-Rest: weitere Zwecke, Dashboard) |

| F30 | **Modell-Katalog aktuell halten**: Refresh auf die aktuelle Generation (qwen3-Reihe), `stand`-Datum am Katalog + UI-Anzeige, Pflege als Release-Checklisten-Punkt (release_check warnt bei Katalog aelter 6 Monate), Nachfolger-Hinweis fuer Bestandsnutzer (Mapping alt→neu, kein Auto-Download). Katalog liegt in `dashboard.py::api_llm_recommended_models` | #785 | [Lokale-KI](Lokale-KI) | ⬜ |
| F31 | **Hardware-Erkennung + beste Klasse je Rechner**: VRAM-first-Empfehlung (vram_gb_voll vs. ram_gb_offload — 14B auf 8-GB-Karte laeuft nur gedrosselt, das muss ehrlich dastehen), Anzeige im Lokale-KI-Tab, Elwosa-Tipp bei Unternutzung (gedrosselt, dismissbar, keine Automatik). Gilt pro Maschine — PBP laeuft auf verschieden starken Rechnern | #786 | [Lokale-KI](Lokale-KI) | ⬜ |
| F32 | **Ollama-Technik**: num_ctx-Quickfix (fehlt komplett — lange Prompts werden STILL gekuerzt, 1.7-Kandidat!), Structured Outputs (JSON-Schema statt der 10 Regex-Parser), Modell-Routing pro Aufgabentyp (heute: names[0] fuer alles), KV-Cache/Flash-Attention-Doku | #787 | [Lokale-KI](Lokale-KI) | ⬜ |
| F33 | **Semantisches Gedaechtnis**: lokale Embeddings (qwen3-embedding:0.6b) + sqlite-vec als I10-Komponente — Score-Zweitmeinung (Keyword sagt ja, Semantik sagt nein: der Score-91-Fehlleitungsfall), Repost/Wiedergaenger semantisch, echte Aehnlichkeitssuche, Anbindung an kalibrierung_backtest (#778) | #788 | [Lokale-KI](Lokale-KI) | ⬜ |
| F34 | **Vision-Modell** (qwen2.5-vl als I10-Komponente): Anzeigen-Screenshot → Volltext+Felder → stelle_manuell_anlegen mit echtem Text + Dokument-Anker (#766-Luecke bei Bot-geschuetzten Portalen); Scan-Verstaendnis als E19-Ergaenzung. Modellwahl nach VRAM (7B/3B), Zustimmungspflicht | #789 | [Lokale-KI](Lokale-KI) | ⬜ |

| F35 | **Lernmodus liefert wieder etwas**: (1) Der `lernen`-Lauf lief SYNCHRON im Scheduler-Thread samt Ollama-Aufruf — bei geteilter SQLite-Connection blockierte das den gesamten MCP-Server. Jetzt eigener Thread + `background_jobs`-Eintrag (vorher hinterliess er nicht einmal eine Spur). (2) KORREKTUR des eigenen Fehlers aus F28/#784: `learned_insights` war eine Doppelanlage neben `learning_insights` (#594) — migriert und entfernt, die Alt-Tabelle gewinnt. (3) Fuenf regelbasierte Erkenntnis-Arten OHNE lokale KI, mit Evidenz + Konfidenz, Wall-Clock-Budget mit Teilergebnis, Trennung `strategie` gegen `bedienung` | #799 | [Lokale-KI](Lokale-KI) | ✅ (**v1.7.11 Stable**) |
| F36 | **Elwosa-Frequenz repariert**: Kern-Bug = Klassen-Mapping — can_post_class prueft `world`, gefeuert wird mit holiday_summer/late_night/... → fiel durch ALLE Limits (deshalb stuendliche Wiederholung, wirkungsloses `sachlich`, verdraengte Ereignis-Trigger). Fix: Kind→Klasse-Zuordnung + harte Sperrfristen (Linie 24h/Kind 12h, kein Pool-Fallback = Ziehen ohne Zuruecklegen), Tageskontingent, Ereignis vor Ambiente (Ambiente max 1/Tag), Anwesenheitspflicht fuer anredende Trigger (user_activity_events #594), Ruhezeit unterdrueckt Ambiente ohne Praesenz, read_at-Aufruf im Frontend (Endpoint existierte ungenutzt) | #822 | [Elwosa](Elwosa) | ✅ (**v1.7.12 Stable** + beta.11) |
| F37 | **Elwosa-Inhaltskanaele** (nach F36): Provider-Interface + link_url/link_label (Safety-Net), Kanal Changelog (Added/Fixed der neuesten Version, max 3 Linien verteilt), Kanal Feature-Tipps (existiert halb als _feature_tipp_linien F24/#713 — fehlt geteilter Dismiss in beide Richtungen), Kanal Betriebslage (ohne_anker #766, Quellen-Ausfall, Repost, Score-Sprung nach Refetch), Kanal Statistik (statistik_erweitert #781, nur die vier Anlaesse, Fallzahl-Regel), Rueckschlag-Sperre fuer Scherzlinien. Kanal Wiki (Variante A offline) + Lernprotokoll (#794) zurueckgestellt | #823 | [Elwosa](Elwosa) | 🟨 (Provider+Links+Kanaele 1/4/6 ✅ **v1.7.12** + beta.11; Rest: Kanaele 2/3/5/7) |
| F38 | **F36-Nachfix: unbegrenzt-Vertrag hergestellt** — das Ambiente-Tageskontingent (ein KONTINGENT, keine Sperrfrist) stand VOR dem `frequency='unbegrenzt'`-Shortcut; Folge war zusaetzlich ein tageszeitabhaengig roter CI (Test datiert 13h zurueck, nach 13:00 UTC selber UTC-Tag → Kontingent blockt). Pruefung hinter den Shortcut verschoben; Kind-Sperre/Ruhezeit/Rueckschlag/Ungelesen-Daempfung unveraendert davor. MERKE: Tests, die relativ zurueckdatieren, muessen Tagesgrenzen-fest sein | #853 | [Elwosa](Elwosa) | ✅ (PR #854; 140 Elwosa-Tests gruen) |
| F39 | **Lernmodus schaerfer statt aus**: LEARN_MAP setzte fuer 3 von 4 Gruenden ignore_flag (blendet die STELLENART aus — Gegenteil von Recall-vor-Praezision) und der haeufigste Grund (falsches_fachgebiet, 1200+) lernte NICHTS. Jetzt (start,max)-Malusse (zu_weit -2..-10 auf Stufe 999, zeitarbeit -2..-8, befristet -2..-6), Eskalation linear 5..155 Nennungen (vorher Deckel ab ~13), zu_junior raus aus der Stellenart-Achse (MINUS-Hinweis), falsches_fachgebiet liefert `minus_kandidaten_fachgebiet` in keyword_vorschlaege (Belege: Trefferzahl + Beispiel-Titel), kein 'Komplett Ignorieren'-Hinweis mehr, Alt-Flags per Safety-Net zurueckgenommen, suchkriterien_setzen dedupliziert | #908 | [Suchkriterien](Suchkriterien) | ✅ (**v1.7.17 Stable** + beta.12) |
| F40 | **Elwosa wiederholt Ambiente-Linien**: dieselbe Linie dreimal wortgleich (3:07/4:07/5:07), stuendlicher Heartbeat — ein Pfad umgeht die Sperrfrist (Verdacht: Klassen-Mapping-Muster aus F36/#822). Aus #907 ausgekoppelt | #924 | [Elwosa](Elwosa) | ⬜ |
| F41 | **Elwosa wiederholte dieselbe Linie stuendlich** — dreimal wortgleich (3:07, 4:07, 5:07). `pick_line` war unschuldig: die Sperrfrist dort ist seit #822 korrekt. Mehrere Pfade schreiben aber DIREKT (Wiki-Hints, Provider, Claude-Schreibzugriff). Die Sperre sitzt jetzt in `db.add_elwosa_message` — dasselbe Nadeloehr-Muster wie `dismiss_job` (#913). Rueckgabe 0 statt Ausnahme; `erlaube_wiederholung=True` fuer den bewussten Fall. MERKE zum Nebenfund: in `_pick_valid_line` enthielt `seen` die GEFUELLTE Linie, gefiltert wurde der ROHE Pool — bei Vorlagen mit Platzhaltern lief der Ausschluss leer und eine kaputte Vorlage konnte alle Versuche aufbrauchen (= Schweigen) | #924 | [Elwosa](Elwosa) | ✅ (**v1.7.23 Stable**) |

## Teil G — Frontend & Dashboard

| Nr | Funktion | Issue | Wiki | Status |
|---|---|---|---|---|
| G1 | 8-Tab-Layout (Dashboard / Profil / Stellen / Bewerbungen / Dokumente / Kalender / Statistiken / Einstellungen) | — | [Dashboard](Dashboard) | ✅ |
| G2 | Dashboard mit Workspace-Card "naechster sinnvoller Schritt" | — | [Tab-Dashboard](Tab-Dashboard) | ✅ |
| G3 | AdaptiveHintBanner pro Page (#594 Stufe 4) | #594 | [Lern-System](Lern-System) | ✅ |
| G4 | Split-View Festanstellung / Freelance | — | [Tab-Stellen](Tab-Stellen) | ✅ |
| G5 | Verwaltungsnummern (S-/B-/D-/K-Praefix, Klick = in Zwischenablage kopieren) | — | [Erste-Schritte](Erste-Schritte) | ✅ |
| G6 | Statistik-Charts + Bewerbungsbericht-Export | — | [Tab-Statistiken](Tab-Statistiken) | ✅ |
| G7 | Gefahrenzone (DB-Reset, Komplett-Deinstallation) | — | [Tab-Einstellungen](Tab-Einstellungen) | ✅ |
| G8 | Live-Updates Frontend zeigt Claude-Aenderungen ohne Refresh | #630 | — | ⬜ |
| G9 | Sidebar-Menue-Vorrang-Fix | #625 | — | ✅ |
| G10 | Ollama-Leistung-Card in Einstellungen | #638 | [Lokale-KI](Lokale-KI) | ✅ |
| G11 | Onboarding-Hints fuer ungenutzte Features — Backend seit beta.76, Frontend seit v1.7.5: REST-Endpoints + `OnboardingHintBanner` auf 4 Tabs, Hover-Erklaerungen, persistentes Dismiss (REST↔MCP synchron), neuer Hint `g11_erste_suche_starten` (G17-Anschluss) | #652 | [MCP-Tools](MCP-Tools) | ✅ (v1.7.5) |
| G12 | App-weite ErrorBoundary (ein Tab-Crash blankt nie die ganze App, Sidebar bleibt) + White-Screen-Fix (fehlender `SelectInput`-Import im Datenschutz-Tab) + Telemetrie-MCP (`telemetrie_status`/`_setzen`) als Recovery. User-Test-Fix | #676 | [Tab-Einstellungen](Tab-Einstellungen) | ✅ (beta.93) |
| G16 | Interview-Vorbereitung direkt aus der Bewerbung: Button in Uebersicht + Timeline (Status interview/zweitgespraech), kopiert die vorbefuellte Anleitung (Stelle+Firma) fuer Claude Desktop; Anleitung legt Todo mit Faelligkeit an (Meeting-Datum). Unterbau: /api/workflow-prompt nimmt signatur-geprueft Query-Args | #706 | — | ✅ (v1.7.6) |
| G17 | Gefuehrte Einsteiger-Kette (CV-Upload → Profil → Keywords → erste Suche): Wizard-Phase 5 (keyword_vorschlaege → suchkriterien_setzen → quellen_health_check + Smart-Default-Quellen bundesagentur/arbeitnow/jobspy_indeed → jobsuche_starten → Treffer-Vorschau), 0-Treffer-Diagnostik, Ollama-fehlt-Hinweis; UI: CV-Upload prominent im Welcome; Quellen-Defekt-Badges existierten bereits (SourceSelectionList) | #744 | [Erste-Schritte](Erste-Schritte) | ✅ (v1.7.4) |
| G18 | Erster-Start-Verbindungscheck: Claude-Desktop-Status prominent auf dem Welcome-Screen (gruen: loslegen; amber: 3-Schritte-Anleitung komplett-beenden→neu-starten→auto-gruen + jetzt-pruefen-Button). Datenquelle: bestehender Heartbeat mcp_connection | #749 | [FAQ](FAQ) | ✅ (v1.7.6) |
| G13 | Outcome-Quoten (expired/rejection/withdrawal) + Segmentierung am PBP-Startdatum (gesamt/seit_pbp/vor_pbp) in `get_statistics`; Statistik-Kachel mit Umschalter. Aktiv-vs-Inbound-Schnitt bewusst offen (kein zuverlaessiger Marker) | #682 | [Tab-Statistiken](Tab-Statistiken) | ✅ (beta.99) |

| G19 | **Tab-Registrierung mechanisch abgesichert** (#846-Nachfix): `aufgaben` fehlte in PAGE_IDS — exakt der `kontakte`-Fehler aus beta.21, beim Anlegen des Tabs (#814/#815) erneut passiert. Deep-Link/Reload fiel aufs Dashboard, erster Sidebar-Klick prallte ab. Fix in v1.7.13 (Stable-Hotfix vom Tag v1.7.12, inkl. Cherry-Pick des F38/#853-Elwosa-Fixes) UND Beta-Linie (PR #895). Guard-Test `test_frontend_page_ids_846.py` liest TAB_CONFIG + PAGE_IDS aus beiden Quelldateien — beim naechsten neuen Tab unmoeglich. Rest-Drift als #896 | #846 | — | ✅ (**v1.7.13 Stable** + Beta) |
| G20 | **Frontend-Drift-Reste aus #846**: STATUS_OPTIONS bot mit `entwurf`/`warte_auf_rueckmeldung` Backend-unbekannte Status an; die Einstellungen-Subnav listete `erweiterungen` (beta.0) und `bewerten` (#663) nicht — Tabs existierten, waren per Sidebar unerreichbar. Beides behoben + Paritaets-Guards `test_frontend_paritaet_896.py` (STATUS_OPTIONS ⊆ VALID_STATUSES, Subnav == SettingsPage-Tabs) | #896 | — | ✅ (PR #898 Beta + **v1.7.14 Stable**) |
| G21 | **Testhaerte Smart-Default-Quellen** (#744-Suite): `_wait_job_beendet` wartete nur auf den Job-Status — `run_search` setzt 'fertig', danach laeuft `_maybe_auto_dismiss_after_search` im selben pbp-Thread auf der GETEILTEN SQLite-Connection nach; parallele Asserts sahen sporadisch fremde Transaktionszustaende (CI-Flake). Jetzt joint der Helfer zusaetzlich alle pbp-Threads (Muster conftest-Drain A22/#759). MERKE: geteilte Connection = execute+commit zweier Threads koennen sich gegenseitig committen/rollbacken — Architektur-Thema, dokumentiert | #857 | — | ✅ (PR #898 Beta + **v1.7.14 Stable**) |
| G22 | **Sidebar-Hoehenkette**: Jobsuche-Badge + Elwosa-Header scrollten mit dem Chat weg — Scroll-Container eine Ebene zu weit aussen UND maxHeight:100% gegen height:auto (in CSS unaufloesbar = none, der innere Scroller scrollte nie). Jetzt genau EIN Scroll-Container (Nachrichtenliste): Footer overflow-hidden als Flex-Column, footerSlot h-full min-h-0, Elwosa-Wurzel Flex mit shrink-0-Header, relative flex-1 min-h-0 + h-full; 'X neu'-Button (#611) wieder im sichtbaren Bereich, 180px-Magic-Number weg. Struktur-Invarianten-Test nach dem jobLink-Muster (#765) | #907 | [Elwosa](Elwosa) | ✅ (**v1.7.17 Stable** + beta.12) |
| G23 | **Keine Sackgassen im leeren Zustand**: gemessen ueber ALLE 53 argumentlos aufrufbaren Tools auf frischer DB — **18 endeten in einer Sackgasse**, technisch korrekt (`{"anzahl": 0}`, `{}`) aber ohne Antwort auf die Frage, die der Nutzer wirklich hat. Die MESSUNG ist der Wert: sie deckte auf, dass die Meldung 'kein Profil' in **15 verschiedenen Formulierungen** existierte (mal `profil_erstellen()`, mal `/ersterfassung`, mal ohne Hinweis). Groesste Einzelwirkung `suchkriterien_anzeigen`: gab `{}` zurueck — die Grundlage JEDER Jobsuche fehlte, und die Suche lief danach ins Leere, ohne dass irgendwo stand warum. NEU `services/nutzerfuehrung.py` (`kein_profil`/`leer`) als zentrale Tonlage. **18 -> 6**; die restlichen 6 bleiben BEWUSST ('0 Euro erfasst' erklaert sich selbst, ein Pflichtargument meldet sich bereits). Guard-Test ruft JEDES argumentlose Tool auf der leeren DB auf. MERKE: Skript-Patches am return-Statement loeschten zweimal den Normalpfad (`None` statt Dict, erst von der vollen Suite gefunden) | #927 | [FAQ](FAQ) | ✅ (**v1.7.21 Stable** + beta.14) |
| G24 | **Farbklassen ohne Deklaration — Tailwind meldet das nicht** — das Detail-Overlay im Aufgaben-Tab war durchscheinend, weil es `bg-bg` trug; das Token existiert nicht, also entsteht keine Regel UND kein Fehler. Der Build ist gruen, die Klasse steht im HTML, und sie tut nichts. Statt einer Einzelkorrektur ein GUARD ueber das ganze Frontend: 47 weitere Stellen in neun Dateien, darunter die Fehlermeldungen mehrerer Seiten. MERKE: Projekt-Tokens sind FLACHE Farben — sobald `amber` in `extend.colors` eine Zeichenkette ist, verdraengt es Tailwinds Abstufungen, und `bg-amber-400` loest ebenfalls ins Leere auf (am gebauten CSS gegengeprueft). Dazu: qualifizierte kopierbare Kennung ('Aufgabe cf8dffcf' — Aufgaben- und Nachfass-IDs sind beide achtstellig hex), Bearbeiten im Overlay (offene Zusage aus #814) mit Endpunkt-Routing je Herkunft | #964 | [Tab-Aufgaben](Tab-Aufgaben) | ✅ (**v1.7.24 Stable**) |

## Teil H — MCP-Layer & Diagnose

| Nr | Funktion | Issue | Wiki | Status |
|---|---|---|---|---|
| H1 | FastMCP-Server-Setup mit 11 Tool-Modulen | — | [MCP-Tools](MCP-Tools) | ✅ |
| H2 | 177 MCP-Tools (volle UI-Parity) | mehrere | [MCP-Tools](MCP-Tools) | ✅ |
| H3 | 24 Prompts (vorgefertigte Workflow-Starter) | — | [MCP-Tools](MCP-Tools) | ✅ |
| H4 | `pbp_capabilities` (kuratierte Tool-Uebersicht) | #514 | — | ✅ |
| H5 | `pbp_diagnose` (Gesundheits-Check + Auto-Fix) | mehrere | — | ✅ |
| H6 | `pbp_mcp_diagnose` (Tool-Call-Telemetrie fuer Timeout-Diagnose) | #636 | [MCP-Tools](MCP-Tools) | ✅ |
| H7 | `pbp_grenze_melden` (Edge-Case-Reporter) | #514 | — | ✅ |
| H8 | `scraper_diagnose` mit Reaktivierungs-Tool | #432 | — | ✅ |
| H9 | Anti-DB-Bypass-Pattern (Claude darf nicht direkt in SQLite) | #514 | — | ✅ |
| H10 | Slow-Call-WARNING ins Server-Log (>= 5s) | #636 | — | ✅ |
| H11 | Wall-Clock-Budget fuer Bulk-Tools (90s/180s) | #646 | [FAQ](FAQ#646) | ✅ |
| H12 | `pbp_capabilities` Tool-Count-Sync (gesamt 152 vs. kuratiert 95 transparent) | #647 | — | ✅ |
| H13 | `profil_bearbeiten`: Umlaut-Normalisierung fuer aktion/bereich | #659 | — | ✅ |
| H15 | informal_notes aktiv pflegen: Prompt-Guidance in ersterfassung (Regel 6b) + willkommen (sofort via profil_bearbeiten(notizen) speichern), Onboarding-Hint g11_notizen_pflegen auf dem Profil-Tab (Notizen leer/kurz), Hilfetext + Hover am Feld | #707 | [FAQ](FAQ) | ✅ (v1.7.6) |
| H14 | CLAUDE.md: hartes Verbot eigener Ablehnungsgruende + Fit-Verdict-Stil | #663 #662 | — | ✅ |
| H16 | `projekte_anzeigen`: STAR-Volltext aller Projekte als strukturierte Profil-Abfrage (+ Projekt-IDs fuer `profil_bearbeiten`, `is_confidential`-Maskierung, `position_id`-Filter). Schliesst die Luecke, dass `profil_zusammenfassung` kuerzt und kein Tool Volltext liefert; Prompt-Guidance in `bewerbung_schreiben` + Workflow-Prompts | #741 | [MCP-Tools](MCP-Tools) | ✅ (v1.7.3) |
| H17 | Melde-Hilfe: Prompt `problem_melden` — Claude versucht erst eine Sofortloesung, formuliert dann den PII-gescrubbten Bug-/Feature-Report fuer den Anwender (24→25 Prompts); Wiki-Guidance in FAQ + Erste-Schritte. Leichtgewichtige Vorstufe zu F23/#714 | #746 | [FAQ](FAQ) | ✅ (v1.7.4) |
| H18 | `firma_kontext(firmenname)`: kompletter dokumentierter Stand zu einer Firma in EINEM Call (Bewerbungen+Status, aktive/aussortierte Stellen, Wiedergaenger-Historie) + verschaerfte Regel: bewerteter Firmenname → ZUERST Lookup, nie aus Gedaechtnis (Praxis-Fall 13.07.) | #753 | v1.7.7 | ✅ |

## Teil I — Distribution & Installer

| Nr | Funktion | Issue | Wiki | Status |
|---|---|---|---|---|
| I1 | `INSTALLIEREN.bat` (Windows, Doppelklick-Install) | — | [Installation](Installation) | ✅ |
| I2 | `INSTALLIEREN.command` (macOS) | — | [Installation](Installation) | ✅ |
| I3 | `installer/install.sh` (Linux) | — | [Installation](Installation) | ✅ |
| I4 | `DEINSTALLIEREN.bat` mit klarer Abgrenzung (Claude Desktop bleibt) | — | [Installation](Installation) | ✅ |
| I5 | Komplett-Deinstallation aus der Gefahrenzone (UI-getrieben) | — | [Tab-Einstellungen](Tab-Einstellungen) | ✅ |
| I6 | Installer-Autostart (PBP nach Installation automatisch starten) | #639 | — | ✅ |
| I7 | Cross-Platform-Build-Pipeline (GitHub Actions) | — | — | ✅ |
| I8 | Code-Signing (Win + macOS) | — | — | ⬜ |
| I9 | Auto-Updater | — | — | ⬜ |
| I10 | Optionale-Komponenten-Framework: nachinstallierbare Module (OCR/Tesseract wie Ollama) mit Registry, Settings-Tab „Erweiterungen", On-Demand-Angebot, Status je Komponente, manueller Pfad, Deinstaller-Symmetrie — nie Auto-Install ohne Zustimmung; Abgrenzung zu Plugins: D2 in [Plan-Roadmap-v18](Plan-Roadmap-v18) | #751 | [Plan-Roadmap-v18](Plan-Roadmap-v18) | ✅ (v1.8.0-beta.0; Real-Install-Verifikation = Beta-Exit Punkt 3) |

## Teil J — Roadmap v1.8 (Plugin-Plattform & Integrationen)

Explizit User-Vorgabe: das soll als Plug-Ins kommen, nicht als Kern-Code.

| Nr | Funktion | Issue | Wiki | Status |
|---|---|---|---|---|
| J1 | Plugin-Plattform (Capability-Manifest, Ingest-API v1, Pairing statt Code-Loading — Architektur D1–D4) | #504 | [Plugins](Plugins) | ✅ (v1.8.0-beta.2; API-v1-Freeze mit Stable = Beta-Exit Punkt 2) |
| J2 | Thunderbird-Add-On "An PBP senden" (MailExtension, Thread via Mehrfachauswahl, byte-treuer .eml-Transfer, Options-Seite mit Verbindungstest) | #478 | [Plugins](Plugins) | ✅ (v1.8.0-beta.3) |
| J3 | Outlook-Office-Add-In "An PBP senden" | #480 | — | ⬜ |
| J4 | Calendar-Sync: J4.1 ics-Export ✅ (Basis #310, beta.3: RFC-5545-Escaping/Folding + MCP-Tool `termine_ics_exportieren`); J4.2 CalDAV + J4.3 Graph opportunistisch | #481 | [Plugins](Plugins) | 🟨 (J4.1 ✅ v1.8.0-beta.3) |
| J5 | Newsletter-Ingest: Erkennung (Portal-Sender + Betreff + gelernte Quellen, `newsletter_sources` v51), KI-freie Link-Extraktion, optionaler Ollama-Fallback, Auto-Uebernahme beim Mail-Eingang, Tools `newsletter_quelle_markieren`/`newsletter_verarbeiten` | #525 | [Plugins](Plugins) | ✅ (v1.8.0-beta.4) |
| J6 | Interview-Training-Arc (eigener PBP-Bereich) | #452 | — | ⬜ |
| J7 | Community-Tagesimpulse (User koennen Sprueche beisteuern) | #513 | — | ⬜ |
| J8 | Branchen-Radar & Tools-News (gemeinsame Recherche-Engine, 2 Kanaele: Dossier-Abschnitt on-demand + erinnerungsbasierter Radar als Dauerwert) | #718 (Master), #716, #717 | <Plan-Roadmap-v18> | ⬜ |
| J9 | **Umzug nach ELWOSA** (User-Ziel v1.8): Sammelstelle mit fuenf Klaerungspunkten (Issues-Bestand, Release-Kanal/Windows-ZIP, GitHub als read-only Schaufenster, Screenshot-Hotlinks, Doku-Kette). Entscheidungsgrundlage je Punkt liegt als Kommentar im Issue; Entscheidungen beim User. Wird erst zum Umzug geschlossen | #852 | — | ⬜ (Sammelstelle) |

---

## Teil L — Sichtbarkeit & Aussendarstellung (Initiative 2026-08-11)

Repo-Schaufenster fuer zwei Ziele: Nutzer im DACH-Raum gewinnen und als
Karriere-Nachweis in 90 Sekunden ueberzeugen. Arbeit laeuft ausschliesslich
ueber Issues + PRs (kein Direkt-Commit auf main). Auswahl-Entscheidungen
(Einstiegs-Variante, Repo-Beschreibung, Topic-Liste, Social-Preview-Upload)
liegen beim User. Harte Regel: Dateinamen unter `docs/screenshots/` bleiben
unveraendert — das Profil-README des Users bindet sie per raw-URL ein.

| Nr | Funktion | Issue | Wiki | Status |
|---|---|---|---|---|
| L1 | README-Einstieg: vier Ton-Varianten auf dem Anker „Bewerbungs-Helfer" (nuechtern / erzaehlend / plakativ / Originalsprache LinkedIn), Auswahl beim User | #834 | — | ✅ (Variante D + A-Schlusszeile, gemergt via #849; Varianten dokumentiert in docs/internal/einstieg-varianten.md via #835) |
| L2 | Musterprofile Bob und Anna in voller Tiefe (Stationen, STAR-Projekte, Skills, Bewerbungsverlauf mit Ausgang, Brueche), reproduzierbar als Seed-Modul | #840 | — | ✅ (PR #845 gemergt; 9 neue Tests) |
| L3 | Screenshots v1.7.12+ nur mit Musterdaten, Aufgaben-Ansicht neu, unter 200 KB; Dateinamen stabil | #841 | — | ✅ (PR #856 gemergt, ersetzt #847; Frontend-Bug-Fund #846 offen) |
| L4 | README-Umbau: Produkt vor Installation, Hero + Galerie 4 + Rest eingeklappt, max 5 Badges, Changelog gekuerzt | #842 | — | ✅ (PR #849 gemergt, inkl. gewaehltem Einstieg Variante D) |
| L5 | Repo-Metadaten: Social Preview 1280x640, Homepage=Wiki, Beschreibung (Variante 2) + Topic-Liste gesetzt (User-Entscheid 12.08.) | #843 | — | ✅ (PR #848 gemergt; Beschreibung V2 + Topics gesetzt, Social Preview hochgeladen 12.08.) |
| L6 | docs/ aufgeraeumt: 21 interne Arbeitsdokumente nach docs/internal/ | #836 | — | ✅ (PR #837 gemergt) |
| L7 | README.en.md — englischer Einstieg, ehrliche DACH-Abgrenzung, Fork-Einladung | #838 | — | ✅ (PR #839 gemergt) |
| L8 | Deutsche Suchphrasen natuerlich im README-Fliesstext; Wiki-Startseite in Bewerber-Sprache | #844 | — | ✅ (PR #850 gemergt; Wiki-Startseite in Bewerber-Sprache aktualisiert) |
| L9 | elwosa.de-Vorbereitung: docs/assets/web/ (webtaugliche Bilder) + zentrale Textquelle docs/assets/texte.md | — | — | ✅ (docs/assets/web/ + texte.md, gemergt via #856 + #848) |
| L10 | PII-Altbestand-Triage (12.08.2026): 47 Issues gesichtet — 36 nach DoD-9 geloescht und anonymisiert neu angelegt (Mapping #858–#893, jedes neue Issue traegt den Ersetzt-Hinweis), 11 bleiben als dokumentierte Quellen-Ausnahme; 4 Release-Notes bereinigt (keine oeffentliche Edit-Historie), 15 Releases als Ausnahme. Sweep meldet seither nur Abweichungen von festgeschriebenen Treffer-Sets (AUSNAHMEN in gh_pii_sweep.py); bot.xing.com als Roboter-Domain in scrub_pii. Lokales Voll-Backup beim User | PR #894 | — | ✅ (Voll-Sweep: 965 Artefakte, 0 Funde) |
| L11 | ELWOSA-Verweis sichtbar: beide "An ELWOSA Project"-Kleintexte verlinken auf elwosa.de, Abschnitt "PBP und ELWOSA" am README-Ende (nach Schnellstart, keine "liegt bereits dort"-Behauptung) | #851 | — | ✅ |
| L12 | **Sichtbarkeits-Arbeit in die Stable-Linie gebracht** (v1.7.16): bis v1.7.15 lagen neues README, README.en, Musterprofile, frische Screenshots und die docs/internal-Aufraeumung NUR auf main — das ausgelieferte Stable-ZIP zeigte Alt-Doku und Demo-Daten mit REALEN Firmennamen. Screenshots auf dem 1.7-Stand neu erzeugt (zeigen jetzt die richtige Version). Dabei zwei Pruefer-Fehler gefunden und behoben: der Musterprofil-Guard verglich das erste Zeichen statt des Praefix (blind), und die fiktiven 555-Rufnummern schlugen als echte an. MERKE: Schaufenster-Arbeit auf main ist erst beim Nutzer, wenn sie in der Stable-Linie ist | — | — | ✅ (**v1.7.16 Stable**; Pruefer-Fix auf main via PR #904) |

---

## Reihenfolge-Logik

**Warum Datenbasis (A) und MCP-Layer (H) zuerst, dann Domains (B-G)?**
Schema + MCP-Layer sind Querschnitts-Module. Jede neue Domain ist von ihnen abhaengig. Wenn das Schema sich aendert nachdem 5 Domains drauf bauen, ist es teurer als wenn 5 Domains an einem fertigen Schema dranhaengen.

**Warum Jobsuche (B) vor Stellen-Lifecycle (C) vor Bewerbungen (D)?**
Pipeline-Reihenfolge. Erst kommt die Stelle ueber Scraping rein (B), dann wird sie bewertet/aussortiert (C), dann wird daraus eine Bewerbung (D). Wer B fixed muss nicht zwingend C/D anfassen.

**Warum Lokale KI (F) als eigener Cluster, nicht in einzelne Tools verteilt?**
Weil das Ollama-Routing in `services/llm_service.py` zentral ist. Jeder Task-Typ (Doku-Klassifikation, Profil-Match, Stelle-Validierung, ...) nutzt dieselbe Routing-Tabelle. Aenderung dort wirkt ueberall.

**Warum Elwosa in F und nicht in G (Frontend)?**
Elwosa ist konzeptuell Persoenlichkeit + Trigger-Engine, nicht UI. Die UI in der Sidebar ist nur das Frontend einer Backend-Logik die selber Lokale AI nutzen kann. G ist nur die Anzeige.

**Warum Plugin-Plattform (J) erst nach allem anderen?**
Weil Plugins gegen eine stabile Ingest-API andocken. Erst muss die API stabil sein, dann darf sie nach aussen geoeffnet werden. Andersrum entsteht Wildwuchs.

---

## Was nicht im Plan steht (bewusst aus Scope)

PBP ist **kein**:

- **Job-Search-Aggregator-Hosting** — wir scrapen lokal, kein Backend-Cache, kein "PBP-Cloud-Service".
- **ATS-System** — keine Recruiter-Tools fuer Firmen.
- **Karriere-Coaching-Service** — die KI gibt Sparring, ist aber kein Coach-Ersatz.
- **CV-Builder-fuer-andere** — kein Multi-User-Hosting, jede Installation ist persoenlich.
- **Direkt-Bewerbungs-Versender** — PBP traegt Anschreiben + CV bei, der User schickt selbst (keine Auto-Send-Funktion).
- **Headhunter-Marktplatz** — keine Verbindung Recruiter ↔ User-Profile.
- **Gehalts-Statistik-Datenbank** — wir nutzen externe Daten (Stepstone-Gehaltsanalyse etc.), bauen keine eigene.

---

## Akzeptanzkriterium pro Position

Eine Position gilt nur als ✅ wenn **alle drei** zutreffen:

1. **Code** ist im Repo, lauffaehig.
2. **Tests** sind gruen — die jeweils relevanten in `tests/`.
3. **Wiki-Eintrag** existiert mit:
   - Kurzbeschreibung der Funktion
   - Wie nutzt man sie (Beispiel-Call oder UI-Screenshot)
   - Welche Parameter / Optionen gibt es
   - Bekannte Einschraenkungen
   - Verweis auf Issue + relevante Code-Pfade

Solange ein Punkt fehlt, bleibt die Position 🟨 oder ⬜. Diese Disziplin ist ab `beta.74` verbindlich (siehe [CLAUDE.md](https://github.com/MadGapun/PBP/blob/main/CLAUDE.md)).

---

## Was wird getrackt

- **Plan-Fortschritt:** Status-Spalten oben werden mit jedem Schritt aktualisiert.
- **Wiki-Vollstaendigkeit:** Stub-Verweise werden ergaenzt sobald die Position fertig ist.
- **Issue-Verlinkung:** Jede Position verweist auf das relevante GitHub-Issue (wenn vorhanden).
- **Test-Anzahl:** wird im CI gemessen (aktuell **1679 passed, 1 skipped** — Stand Beta-Stabilisierung 2026-06-09, +7 Regressionstests; automatischer Gate via K5).
- **MCP-Tool-Count:** aktuell **177 Tools, 24 Prompts**, `pbp_capabilities` ist die kuratierte Uebersicht.
- **QA-Selbsttest (beta.90):** voller Test-Lauf + Migration v43→v45 auf einer Real-DB-Kopie + 10/10 REST-Endpoints (FastAPI-TestClient) gruen. Wiki-Drift (beta.74→beta.90) korrigiert, beta.78-90-Features user-seitig dokumentiert. Details: [`docs/QA-Audit-beta90.md`](https://github.com/MadGapun/PBP/blob/main/docs/internal/QA-Audit-beta90.md).
- **Beta-Stabilisierung (2026-06-09):** FastMCP-3.x-Prompt-Bug (#692), `kontakt_verknuepfen` Meeting+CON-Praefix (#685/#684), Nachlade-Cap (#690), auto_aussortieren-Schema+Begruendung (#691) gefixt — je mit Regressionstest; Jobsuche-Timeout (#668) entschaerft; CI-Test-Gate eingefuehrt (K5); fastmcp gepinnt (K6); 14 im Code erledigte Issues geschlossen (Hygiene). Volle Suite gruen (1679 passed). Siehe Teil K.

---

## Naechste Schritte

**v1.8-Beta-Linie (seit 2026-07-14):** beta.0 = I10 + E19 (Komponenten-Framework
+ Auto-OCR, Schema v49), beta.1 = J1 Ingest-API v1, beta.2 = J2 Thunderbird +
J4.1 ics-Export, beta.3 = J5 Newsletter — Fahrplan und Architektur-Entwurf
D1–D5 in [Plan-Roadmap-v18](Plan-Roadmap-v18), Reihenfolge-Begruendung und
Risiken in [Master-Plan-Optimierung](Master-Plan-Optimierung) (Abschnitt v1.8).

### Zuordnung ALLER offenen Issues zur v1.8-Linie (Stand 2026-07-14)

Jedes offene Issue hat eine Position und eine Welle. Beta-Zuschnitte sind
verbindlicher Vorschlag; die Reihenfolge der Kern-Wellen B/F/D/J8 entscheidet
der User unterwegs.

| Welle | Positionen (Issues) | Charakter |
|---|---|---|
| **beta.0 — Fundament** | I10 (#751), E19 (#750-T2), Beipack A21 (#758) | Komponenten-Framework + Auto-OCR end-to-end, Schema v49; PII-Altbestand als Repo-Hygiene nebenher |
| **beta.1 — Ingest-API + Daten-Haertung** | J1.1–J1.6 (#504); C23 (#687), B24 (#688) | API v1 + Pairing + Referenz-Plugin; Snapshot-Duo ist unabhaengig und schuetzt die Datenbasis |
| **beta.2 — Erste Integrationen** | J2 (#478), J4.1 (#481) | Thunderbird-Add-on, ics-Export |
| **beta.3 — Newsletter** | J5 (#525) | Sender-Lernen + Extraktion via Lokale KI |
| **Welle B — Quellen** | B18 (#656, Playwright als 2. Komponente), B25 (#735, Claude-Handoff + Langzeit-Auswertung), B16 (#627, Custom-Sources) | braucht beta.0 (Komponenten); Scraper-Zukunft |
| **Welle F — Lokale KI sichtbar & sparsam** | F15 (#669, Elwosa-Live), F23 (#714, Empfehlungs-Kanal auf H17-Basis), F6-Rest (#632, Pre-Flight-Schaetzung), F16-Rest (optionale Ollama-Ebene 1 aus #671) | mehr Ollama-Automatik, Kosten-Transparenz, Melde-DNA |
| **Welle D — Bewerbungs-Mehrwert** | D24 (#740, Referenzen; Schema-Nummer NACH v49), J6 (#452, Interview-Arc — Kern-Feature per D5) | direkte Bewerber-Features |
| **Welle J8 — Branchen-Radar (zuletzt)** | J8.1–J8.8 (#718 Master, #716, #717) | braucht reife Lokale-KI-Schicht (Welle F zuerst) |
| **Opportunistisch / klein** | J7 (#513, Community-Tagesimpulse); J3 (#480, Outlook nach Thunderbird-Lessons); J4.2/J4.3 (#481-Rest, CalDAV/Graph) | ohne festen Slot, wenn es passt |
| **Dauerlaeufer** | #675 (DoD, bleibt offen); #739 (Deinstaller-Verifikation, im Beta-Exit-Kriterium Punkt 3 verankert) | kein Feature-Slot |

Priorisierung + Zeitschaetzung in [Master-Plan-Optimierung](Master-Plan-Optimierung).
