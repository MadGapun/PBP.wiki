# PBP — Persoenliches Bewerbungs-Portal

Willkommen im Wiki des **Persoenlichen Bewerbungs-Portals (PBP)** — einem KI-gestuetzten MCP-Server, der dich durch den gesamten Bewerbungsprozess begleitet: von der Stellensuche ueber die Dokumentenerstellung bis zur Nachverfolgung.

![PBP Dashboard](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/00c_dashboard_vollstaendig.png)

---

## Navigation

| Seite | Beschreibung |
|-------|-------------|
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
| [MCP-Tools](MCP-Tools) | Alle 139 Tools nach Modul gegliedert |
| [Jobportale](Jobportale) | 34 konfigurierte Quellen |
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
| **Pre-Release** | v1.7.0-beta.45 |
| **MCP Tools** | 139 |
| **Prompts** | 23 |
| **Quellen** | 34 |
| **Tests** | 1188 |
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

Vollstaendige Liste aller Beta-Iterationen: [CHANGELOG.md](https://github.com/MadGapun/CHANGELOG.md)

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
