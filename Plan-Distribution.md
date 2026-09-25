# Plan I — Distribution & Installer

> Issue-Level-Detail zu Cluster I aus dem [Master-Plan](Master-Plan).
> Stand: 2026-06-02 (beta.90) — keine Aenderung seit beta.74, weiterhin gueltig.

## Status-Zusammenfassung

7 von 9 Positionen ✅. Offen: **I8 Code-Signing** und **I9 Auto-Updater**.

## Schluessel-Module

| Modul | Pfad | Verantwortung |
|---|---|---|
| Windows-Installer | `INSTALLIEREN.bat` | Doppelklick-Install (Python, Pakete, Chromium, Claude-Desktop-Config) |
| macOS-Installer | `INSTALLIEREN.command` | dito fuer Mac |
| Linux | `installer/install.sh` | dito fuer Linux |
| Deinstaller | `DEINSTALLIEREN.bat` | sauberer Removal mit klarer Abgrenzung |
| Setup-Script | `_setup_claude.py` | Claude-Desktop-Config-Patch |

## Schluessel-Issues

| Issue | Thema | Status |
|---|---|---|
| #639 | Installer-Autostart (PBP nach Installation automatisch starten) | ✅ |
| **#?** | **Code-Signing (Windows + macOS)** | ⬜ |
| **#?** | **Auto-Updater** | ⬜ |

## Offen: I11 — Deinstallations-Wege auf allen Plattformen (#975) — aufgenommen 2026-09-07

Externes Feedback eines fruehen Testers (05.09.2026): *"Ich konnte das
nicht mal von PC und Laptop deinstallieren."* Sehr wahrscheinlich
dasselbe Erlebnis wie der Report in #739.

Vier Befunde, alle am Stand cf83263 geprueft:

1. **Die Gefahrenzone ist ausserhalb von Windows eine Sackgasse.**
   `/api/danger/launch-uninstaller` antwortet mit HTTP 400 und einem
   Repo-Pfad; der UI-Text darueber verspricht auf jeder Plattform
   dasselbe. G23/#927 in Reinform.
2. **Doppelklick-Asymmetrie:** `DEINSTALLIEREN.command` fehlt neben
   `INSTALLIEREN.command`.
3. **Der Unix-Deinstaller laesst mehr liegen, als er sagt** — `.venv`
   und der Playwright-Chromium-Cache (`~/Library/Caches/ms-playwright`
   bzw. `~/.cache/ms-playwright`), den der Installer seit #697
   mitbringt.
4. **Das README kennt das Wort Deinstallation nicht.**

MERKE zur Erstfassung des Issues: sie behauptete, es gebe gar keinen
macOS-Deinstaller und keine Doku. Beides war falsch —
`installer/deinstallieren.sh` existiert seit I4/I5, das Wiki hat den
Abschnitt. Der Befund wurde vor der Umsetzung korrigiert und dabei
kleiner. **Ein Issue ist eine Meldung, keine Diagnose.**

Abgrenzung: #739 (Windows-Deinstaller, Abbruch nach Schritt 1/7) bleibt
offen — dort geht es um den LAUF, hier um die WEGE dorthin. Die
Gegenprobe zu #739 kann nur der Nutzer auf einer echten Installation
liefern.

## Naechste Iteration

**I8 Code-Signing:** ohne Cert (~99 EUR/Jahr) warnt Windows bei jedem Install. Ist das Aufwand wert? der User klaert (siehe [Master-Plan-Optimierung — Annahmen](Master-Plan-Optimierung#annahmen-die-noch-zu-pruefen-sind)).

**I9 Auto-Updater:** PBP ist Python-Backend + Static-Frontend, kein Electron. Squirrel/electron-updater passen nicht. Vorschlag: Custom Bash/Batch der das ZIP entpackt und Python-venv neu macht. Issue muss noch angelegt werden.

---

Wiki-Anchor: [Installation](Installation), [Tab-Einstellungen](Tab-Einstellungen).

## UX-Review 25.09.2026 (#1087)

Positionen aus der Bewertung aus Bewerbersicht; Details, Belege und Akzeptanzkriterien im Master-Plan und im Issue.

| Nr | Funktion | Issue | Status |
|---|---|---|---|
| I15 | Installer-Abschluss sagt die Wahrheit | #1087 | ⬜ |
