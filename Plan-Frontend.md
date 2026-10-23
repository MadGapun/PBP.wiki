# Plan G — Frontend & Dashboard

> Issue-Level-Detail zu Cluster G aus dem [Master-Plan](Master-Plan).
> Stand: 2026-06-02 (beta.90).

## Status-Zusammenfassung

9 von 10 Kern-Positionen ✅. Offen: **G8 — Live-Updates ohne Page-Refresh (#630)**.

### Frontend-Sektionen seit beta.74 (Cluster B/C/D, Frontend-Teil)

In beta.89/90 kamen vier neue React-Sektionen dazu (Backend war frueher
fertig, Frontend wurde nachgezogen — bewusst „blind gebaut", User-Test
folgt):

| Sektion | Funktion | Issue | Datei |
|---|---|---|---|
| B20 | MINUS-Keywords-Tag-Editor + „MINUS-Abzug"-Slider | #667 | `ProfilePage.jsx` |
| C20 | Ablehnungsgruende-Editor (Tab „Bewertung") | #663 | `SettingsPage.jsx` |
| D18 | Follow-up Direkt-Abhaken-Buttons | #665 | `ApplicationsPage.jsx` |
| D19 | Tasks/TODOs pro Bewerbung (Timeline-Dialog) | #666 | `ApplicationsPage.jsx` |

## Schluessel-Module

| Modul | Pfad | Verantwortung |
|---|---|---|
| Frontend-Build | `frontend/` (Vite/React/TypeScript) | UI-Code, Build-Pipeline |
| Built-Assets | `src/bewerbungs_assistent/static/dashboard/assets/` (committed) | Was tatsaechlich ausgeliefert wird |
| Dashboard-Backend | `dashboard.py` (~7700 LOC) | FastAPI-Endpoints + Auto-Engine-Hooks |
| Workspace-Card | Frontend-Komponente | "Naechster sinnvoller Schritt" |
| Sidebar | Frontend | Elwosa + Navigation |

## Schluessel-Issues

| Issue | Thema | Status |
|---|---|---|
| #594 | AdaptiveHintBanner + Pattern-Analyse | ✅ |
| #625 | Sidebar-Menue-Vorrang | ✅ |
| #630 | Live-Updates ohne Refresh (Server-Sent-Events?) | ⬜ |
| #638 | Ollama-Leistung-Card in Settings | ✅ |
| #652 | Onboarding-Hints fuer ungenutzte Features (G11) — Backend ✅, Frontend folgt | 🟨 |
| #974 | G26 Onboarding-KPI nur im Onboarding (Readiness-Karte wertet `stage` aus, Regel in AGENTS.md) |✅ |
| #976 | G27 Dashboard ohne Wiederholung (ein Block "Offen", eine Aussage je Karte, Nummerierung ab 1) |✅ |
| #977 | G28 Tagesimpuls kennt Ueberfaelligkeit (Wochenende schlaegt sie nicht mehr, Ruhe-Saetze nicht mehr `default`) |✅ |
| #979 | G29 Prompt-Katalog als einzige Quelle, Schnellzugriff konfigurierbar, Hilfe verlinkt |✅ |
| #982 | G30 Vorbereitungszeile aus dem Termin statt Status-Zaehlung |✅ |
| #983 | G31 Termine im Block "Offen" (Nutzerentscheidung) |✅ |
| #984 | G32 Zeilenregel, Guard gegen Doppeltexte, leerer Zustand "Nichts offen" |✅ |

## Epic #978 — Dashboard-Klarheit (externer Design-Review 05./06.09.2026)

Sieben Befunde an EINEM Bildschirm. Der rote Faden ist nicht Optik,
sondern Zustaendigkeit: dieselbe Lage wird an drei Stellen in drei
Zaehlweisen genannt, eine Empfehlung nennt eine Zahl statt einer
Handlung, und Onboarding-Information steht ausserhalb des Onboardings.
Leitsatz des Epics: **eine Information hat einen Ort.**

Reihenfolge (aus #978): G28 → G26 → G32 → G31 → G30 → G27 → G29.
Die Regeln (G32) kommen bewusst vor dem Umbau (G27), damit der Umbau
sie einhaelt statt sie nachtraeglich zu verletzen.

## Tests

- `tests/test_dashboard_browser.py` (Playwright-Smoke)
- `tests/test_v170_beta12.py` etc.

## Naechste Iteration

G8 (#630) ist die einzige offene Position. Vorschlag: Server-Sent-Events (SSE) statt WebSocket — einfacher, Reverse-Proxy-freundlich, keine Bidirectional-State-Synchronisierung noetig.

---

Wiki-Anchor: [Dashboard](Dashboard), [Tab-Dashboard](Tab-Dashboard).

## UX-Review 25.09.2026 (#1087)

Positionen aus der Bewertung aus Bewerbersicht; Details, Belege und Akzeptanzkriterien im Master-Plan und im Issue.

| Nr | Funktion | Issue | Status |
|---|---|---|---|
| G57 | Vier verifizierte Defekte im Kernweg | #1087 | ✅ |
| G58 | Bewerbungs-Formulare in Bewerber-Sprache | #1087 | ✅ |
| G59 | Ein Einstieg statt drei | #1087 | ✅ |
| G60 | Hinweiszone statt Hinweis-Stapel | #1087 | ✅ |
| G61 | Kennzahlen mit fester Bedeutung | #1087 | ✅ |
| G62 | Stellenkarte und Filterleiste entschlacken | #1087 | ✅ |
| G63 | Ein Status je Seite, Leerzustaende nach Onboarding-Stufe | #1087 | ✅ |
| G64 | Eine Arbeitsliste fuer Offenes | #1087 | ✅ |
| G65 | Anzeigenamen statt Rohwerte im UI | #1087 | ✅ |
| G66 | Ein Wort je Begriff, echte Umlaute | #1087 | ✅ |
| G67 | Rueckweg und Loeschmuster | #1087 | ✅ |
| G68 | Hilfe-Dialog stimmt und deckt alle Tabs | #1087 | ✅ |
| G69 | Profil-Tab entflechten | #1087 | ✅ |
| G70 | Einstellungen: Grundlagen und Erweitert | #1087 | ✅ |
| G71 | Heller Modus und Barrierefreiheit | #1087 | ✅ |
| G72 | Kopieren fuer Claude: ein Muster, Klartext bei Fehlern | #1087 | ✅ |
| G73 | Echte Umlaute auch in den Server-Texten | #1088 | ✅ |
| G74 | Eine eingetragene 0 wird still zu einem anderen Wert | #1091 | ⬜ |
| G85 | Wege durch PBP: jeder nächste Schritt einen Klick entfernt, überall gleich angeordnet, ohne Scrollen zum Klicken | #1171 | 🟨 |
| G86 | Speicher & Downloads: den eigenen Ordner für Lebensläufe und Anschreiben dort ändern können | #1173 | 🟨 |
| G87 | Dashboard › Offen: nur das Überfällige rot hervorheben, der Rest normal | #1174 | 🟨 |
| G88 | Globale Suche: ein Klick auf einen Treffer öffnet das Objekt (statt nichts zu tun) | #1177 | 🟨 |
| G89 | Update-Hinweis für Vorabversionen: ein Weg statt „Aktuell“ und kein Knopf | #1179 | 🟨 |
| G90 | Auto-Update auch für Vorabversionen (opt-in `auto_update_vorab`): eine installierte Vorab zieht die nächste Vorab derselben Linie; stabile Installation nie, Signatur/Selbsttest Pflicht (v1.8.0-rc.3) | #1199 | ✅ |
| G98 | Oberfläche aus dem zweiten Anwender-Review (B1 in 1.8.0) | #1200 | ⬜ |
