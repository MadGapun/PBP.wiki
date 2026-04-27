# PBP — Persoenliches Bewerbungs-Portal

Willkommen im Wiki des **Persoenlichen Bewerbungs-Portals (PBP)** — einem KI-gestuetzten MCP-Server, der dich durch den gesamten Bewerbungsprozess begleitet: von der Stellensuche ueber die Dokumentenerstellung bis zur Nachverfolgung.

![PBP Dashboard](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/00c_dashboard_vollstaendig.png)

---

## Navigation

| Seite | Beschreibung |
|-------|-------------|
| [Installation](Installation) | Windows, macOS, Linux — Schritt-fuer-Schritt-Anleitungen |
| [Erste Schritte](Erste-Schritte) | Profil erstellen, Suchkriterien festlegen, erste Bewerbung |
| [Dashboard](Dashboard) | Alle 8 Tabs erklaert: Dashboard, Profil, Stellen, Bewerbungen, Dokumente, Kalender, Statistiken, Einstellungen |
| [Workflows](Workflows) | Die 18 gefuehrten Workflows im Detail |
| [MCP Tools](MCP-Tools) | Alle 92 Tools nach Modul gegliedert |
| [Jobportale](Jobportale) | 24 konfigurierte Quellen — 17 aktiv liefernd, 7 mit Chrome-Workaround |
| [FAQ & Troubleshooting](FAQ) | Haeufige Fragen und Problemloesungen |
| [Architektur](Architektur) | Technischer Aufbau fuer Entwickler |

---

## Aktuelle Version

| | |
|---|---|
| **Version** | v1.6.2 (Foundation-Release) |
| **MCP Tools** | 92 |
| **Prompts** | 18 |
| **Tests** | 537 |
| **Schema** | v28 |
| **Plattformen** | Windows (empfohlen), macOS, Linux |

### Was ist neu in v1.6.2?

- **Linke Sidebar-Navigation** (#508) — Layout-Refactor mit Hover-to-Expand-Overlay, Status-Block (Version + MCP-Heartbeat), Sub-Navigation pro Bereich, Path-Breadcrumb in der Top-Bar
- **Bewerbungs-ZIP-Export** (#474) — kompletter Export pro Bewerbung als ZIP: bericht.html, stelle.html, notizen.md, termine.ics, mails.md, dokumente/, mails/, INHALT.md, optional bericht.pdf via Playwright
- **Scraper reanimiert** — Adapter v2 mit AdapterStatus + scraper_health, Silent-Detection. JobSpy als Core-Dependency: Indeed/LinkedIn/Glassdoor/Google ohne API-Key. Greenhouse + Arbeitnow als neue DACH-Adapter. Tote Quellen sichtbar ausgegraut mit Chrome-Extension-Fallback
- **Skill-Datenmodell** — Schema v28 mit `start_year`, `end_year`, `level_current`. Skill-Editor mit Punkt-Visualisierung (5 Dots), Skill-Karte zeigt echten Datumsbereich
- **Keyword-Vorschlaege ueberarbeitet** — Stopwords erweitert, TF-IDF Specificity, applied vs dismissed Datasource, strikte Exklusion. Frontend-Endpoint und MCP-Tool synchron
- **Statistik ISO-Wochen** — Python-basierte Aggregation (SQLite kennt `%V` nicht), current-period nicht mehr ausgefiltert
- **Eigenes PBP-Icon** — multi-resolution `assets/pbp.ico`, Desktop-Verknuepfung mit PBP-Logo
- **Konfigurierbare Hints-URL** — `PBP_HINTS_URL` ENV fuer Tests und Screenshots

Vollstaendige Liste aller 35 Beta-Iterationen: [CHANGELOG.md](https://github.com/MadGapun/PBP/blob/main/CHANGELOG.md)

---

### 🆔 Mit Claude ueber konkrete Eintraege reden

Jedes Objekt in PBP (Stelle, Bewerbung, Dokument) hat eine eindeutige
ID. **Klick auf die ID kopiert sie in die Zwischenablage** — dann
einfach in Claude reinpasten: *"Schau dir Bewerbung 8f3a2b1c an"*. So
weiss Claude exakt welches Objekt du meinst, ohne Verwechslungen mit
aehnlichen Titeln oder Firmen.

Mehr in [Erste Schritte](Erste-Schritte) und [FAQ](FAQ).

---

[← Zurueck zum Repository](https://github.com/MadGapun/PBP) · [README](https://github.com/MadGapun/PBP#readme)
