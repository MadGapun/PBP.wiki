# PBP — Persoenliches Bewerbungs-Portal

Willkommen im Wiki des **Persoenlichen Bewerbungs-Portals (PBP)** — einem KI-gestuetzten MCP-Server, der dich durch den gesamten Bewerbungsprozess begleitet: von der Stellensuche ueber die Dokumentenerstellung bis zur Nachverfolgung.

![PBP Dashboard](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/00c_dashboard_vollstaendig.png)

---

## Navigation

| Seite | Beschreibung |
|-------|-------------|
| **[Master-Plan](Master-Plan)** | **Lebendiges Dokument — was schon da ist (✅) und was kommt (⬜). Master-Plan-First-Disziplin seit beta.74.** |
| [Master-Plan-Optimierung](Master-Plan-Optimierung) | Risiken (R1–R14), Trade-offs, Annahmen, Out-of-Scope |
| [Installation](Installation) | Windows, macOS, Linux — Schritt-fuer-Schritt-Anleitungen |
| [Erste Schritte](Erste-Schritte) | Profil erstellen, Suchkriterien festlegen, erste Bewerbung |
| [Tab-Dashboard](Tab-Dashboard) | Workspace-Card mit „naechstem sinnvollen Schritt" |
| [Tab-Profil](Tab-Profil) | Skills mit Zeitraeumen, Profile-Cluster, Vollstaendigkeit |
| [Tab-Stellen](Tab-Stellen) | Treffer, Score, Beschreibung nachladen, Adaptive Hints |
| [Tab-Bewerbungen](Tab-Bewerbungen) | TODOs, Follow-ups, Lifecycle |
| [Tab-Dokumente](Tab-Dokumente) | Auto-Extraktion durch lokale AI |
| [Tab-Kalender](Tab-Kalender) | Termine, Auto-Followup |
| [Tab-Statistiken](Tab-Statistiken) | Charts, Bewerbungsbericht-Export |
| [Tab-Einstellungen](Tab-Einstellungen) | Quellen, Lokale KI, Elwosa, Gefahrenzone |
| [Workflows](Workflows) | Gefuehrte Workflows fuer Standard-Aufgaben |
| [MCP-Tools](MCP-Tools) | Alle 152 Tools nach Modul gegliedert |
| [Jobportale](Jobportale) | 34 konfigurierte Quellen |
| [Stellen-Qualitaet](Stellen-Qualitaet) | URL-Pflege, is_search_url, was Claude fuer dich tun kann (#645) |
| [Elwosa](Elwosa) | Live-Statusanzeige der lokalen AI |
| [Lern-System](Lern-System) | Adaptive UI + Pattern-Analyse |
| [Profile-Cluster](Profile-Cluster) | 9 Cluster fuer zielgruppen-spezifische Empfehlungen |
| [Architektur](Architektur) | Technischer Aufbau fuer Entwickler |
| [FAQ](FAQ) | Haeufige Fragen und Problemloesungen |

---

## Aktuelle Version

| | |
|---|---|
| **Stable** | v1.6.10 (Hotfix Deinstaller, 2026-05-09) |
| **Pre-Release** | v1.7.0-beta.74 |
| **MCP Tools** | 152 |
| **Prompts** | 23 |
| **Quellen** | 34 (davon ~6 aktuell produktiv, siehe [Jobportale](Jobportale)) |
| **Tests** | 1441 |
| **Schema** | v42 |
| **Plattformen** | Windows (empfohlen), macOS, Linux |

### Was ist neu in v1.7 (Beta)

Hauptthema der 1.7-Linie: **die lokale AI wird sichtbar und nuetzlich**.

- **Elwosa** — Live-Statusanzeige der lokalen AI in der Sidebar mit eigener Persoenlichkeit (geschlechtsfrei, britisch ironisch, lakonisch). Kommentiert was die AI gerade tut, gibt Tipps zu Claude-Workflows und PBP-Features. Ueber 200 kuratierte Linien plus kontextuelle Wiki-Snippets pro Page-Wechsel. Siehe [Elwosa](Elwosa).
- **Lern-System** — Pattern-Analyse aus User-Aktivitaet, AdaptiveHintBanner pro Page, opt-in Telemetrie-Sharing. Siehe [Lern-System](Lern-System).
- **Profile-Cluster** — Heuristische Profil-Klassifikation in 9 Cluster (student / service / trade / tech_junior / tech_senior / engineering_senior / freelance / executive / mixed) plus Quellen-Empfehlung pro Cluster. Siehe [Profile-Cluster](Profile-Cluster).
- **Quellen-Strategie** — 10 neue Quellen-Adapter, Auto-Reactivate bei silent failures (24h/48h/72h/168h Backoff), Profile-spezifische Such-Profile, Workday-DAX-Cluster fuer Konzern-Bewerbungen.
- **Stellenbeschreibung nachladen** — Auto-Engine zieht fehlende Beschreibungen nach (max 8/Lauf, Backoff bei 3 Fehlern), Per-Klick-Refetch im Detail-Dialog, MCP-Tool fuer Claude-Workflow.
- **Komplett-Deinstallation aus der Gefahrenzone** — kein Datei-Explorer mehr noetig, sauber abgegrenzt was NICHT mit-deinstalliert wird (Claude Desktop, Ollama).

### Neu seit beta.46

- **#638 Ollama als Hintergrund-KI (beta.62/63/65/66/67)** — Auto-Aussortieren via Profil-Match, Token-Klassen-Anzeige, Ollama-Genauigkeits-Statistik (auto-aussortiert vs. spaeter reaktiviert/beworben), Cold-Start-Fix mit 60min keep-alive, Pre-Warmup vor Bulk-Operationen, Few-Shot-Beispiele aus User-History.
- **#641 Inhalts-Duplikat-Erkennung (beta.64)** — gleicher Titel+Firma auf zwei Quellen wird automatisch als `duplikat` markiert (is_active=0) mit Verweis auf Original-Hash.
- **#639 Installer-Autostart, #640 Doku-Tiefenanalyse (beta.64)** — Installer registriert PBP fuer Auto-Start; tieferes Doku-Parsing fuer Zeugnisse + Sprachen.
- **#642 + #644 Doku-Fixes (beta.70)** — Phantom-Bewerbungen aus CV-Dateinamen verhindert; Mail-Doku-Verknuepfung korrigiert.
- **#645 jobs.url-Regression + Hard-Guard (beta.71-72)** — XING/Stepstone-Scraper schreiben wieder Detail-URLs (Fallback-Kaskade: Detail-Link → jobId-rekonstruiert → Such-URL mit `is_search_url=1`). `stelle_bearbeiten(<hash>, url='...')` erlaubt URL-Nachpflege. `save_jobs` blockt leere URLs aus Scraper-Quellen mit WARN-Log + Auto-Markierung. Siehe [Stellen-Qualitaet](Stellen-Qualitaet).
- **#646 Bulk-Tools-Timeout-Schutz (beta.74)** — `stellen_auto_aussortieren` Hard-Cap 10 Stellen + 180s-Budget mit Teil-Ergebnis statt stillem 4-Min-Timeout; `stellen_bulk_bewerten` 90s-Budget mit klarem `status='timeout'`. Siehe [FAQ](FAQ#646).

Vollstaendige Liste aller Beta-Iterationen: [CHANGELOG.md](https://github.com/MadGapun/PBP/blob/main/CHANGELOG.md)

---

### 🆔 Mit Claude ueber konkrete Eintraege reden

Jedes Objekt in PBP (Stelle, Bewerbung, Dokument, Kontakt) hat eine eindeutige
ID. **Klick auf die ID kopiert sie in die Zwischenablage** — dann
einfach in Claude reinpasten: *"Schau dir Bewerbung 8f3a2b1c an"*. So
weiss Claude exakt welches Objekt du meinst, ohne Verwechslungen mit
aehnlichen Titeln oder Firmen.

Mehr in [Erste Schritte](Erste-Schritte) und [FAQ](FAQ).

---

[← Zurueck zum Repository](https://github.com/MadGapun/PBP) · [README](https://github.com/MadGapun/PBP#readme)
