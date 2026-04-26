# Jobportale

PBP hat **24 Jobportale konfiguriert**. Davon liefern aktuell **17 aktiv** Ergebnisse, **7 sind als „defekt" sichtbar markiert** mit Chrome-Extension-Fallback. Du brauchst nirgends einen Account — alle Quellen sind oeffentlich zugaenglich.

> **Wichtig:** Tote Quellen werden nicht entfernt, sondern sichtbar ausgegraut, damit du den Chrome-Extension-Workaround sehen kannst.

---

## Aktive Quellen (liefern Treffer)

### International ueber JobSpy (seit v1.6.0-beta.16, #500)

JobSpy aggregiert grosse internationale Boards ohne API-Key, ohne Login, ohne Kosten:

| Portal | Tempo | Hinweis |
|--------|-------|---------|
| Indeed (DE / AT / CH) | Mittel | Multi-Country via `country_indeed=None` |
| LinkedIn | Mittel | Login-frei via JobSpy |
| Glassdoor | Mittel | Neu in v1.6.0 |
| Google Jobs | Schnell | Neu in v1.6.0 |
| ZipRecruiter | Schnell | Eher US/UK |

### DACH-spezifisch (eigene Adapter)

| Portal | Methode | Typ | Tempo |
|--------|---------|-----|-------|
| Bundesagentur fuer Arbeit | REST API | Festanstellung | Schnell |
| Hays | Sitemap + JSON-LD | Festanstellung | Schnell |
| Stepstone | HTML/Playwright | Festanstellung | 1-3 Min |
| Stellenanzeigen.de | HTML + JSON-LD | Festanstellung | Schnell |
| Jobware | HTML + JSON-LD | Festanstellung | Schnell |
| Arbeitnow (NEU v1.6.0-beta.17) | REST API | Aggregator EU | Schnell |
| Greenhouse (NEU v1.6.0-beta.17) | Boards API | Tech-Companies | Schnell |
| BA-Jobboerse | REST API | Festanstellung | Schnell |
| Xing | HTML | Festanstellung | Mittel |

### Freelance

| Portal | Methode | Tempo |
|--------|---------|-------|
| freelance.de | HTML Scraping | Schnell |
| Freelancermap | HTML + Browser-Fallback | 30-60s |
| Twago | HTML | Mittel |

---

## Sichtbar ausgegraut (defekt-markiert)

Diese Quellen sind im Code drin, werden aber wegen Captcha/Cloudflare/404 aktuell nicht abgefragt. Im Stellen-Tab erscheinen sie als ausgegrauter Punkt mit Hinweis. Workaround: **Chrome-Extension** liefert die Ergebnisse direkt aus dem Browser.

| Portal | Defekt-Grund |
|--------|--------------|
| ingenieur.de (VDI) | Cloudflare-Block |
| Heise Jobs | Cloudflare-Block |
| GULP | Captcha |
| SOLCOM | Captcha |
| FERCHAU | Layout-Aenderung |
| Kimeta | Captcha |
| Monster | Captcha |

---

## Diagnose

**MCP-Tool:**
```
Pruefe alle Scraper
```
Listet pro Quelle: Status, success_rate, last_run, Error-Message, Chrome-Workaround-URL.

**Dashboard:**
- **Stellen-Tab** zeigt 3-Wege-Aufschluesselung: „mit Bewerbung / aussortiert / ausgefiltert"
- **JobsucheStatusBadge** in Sidebar-Footer als Live-Status

---

## Greenhouse-Custom-Companies

Du kannst eigene Greenhouse-Slugs in den Suchkriterien hinterlegen:

```
keywords_muss: ["Python"]
greenhouse_companies: ["airbnb", "stripe", "github"]
```

PBP fragt dann diese Boards zusaetzlich ab, region-tolerant fuer DACH.

---

[← Home](Home) · [Architektur](Architektur) · [FAQ](FAQ)
