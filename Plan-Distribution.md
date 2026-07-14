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

## Naechste Iteration

**I8 Code-Signing:** ohne Cert (~99 EUR/Jahr) warnt Windows bei jedem Install. Ist das Aufwand wert? der User klaert (siehe [Master-Plan-Optimierung — Annahmen](Master-Plan-Optimierung#annahmen-die-noch-zu-pruefen-sind)).

**I9 Auto-Updater:** PBP ist Python-Backend + Static-Frontend, kein Electron. Squirrel/electron-updater passen nicht. Vorschlag: Custom Bash/Batch der das ZIP entpackt und Python-venv neu macht. Issue muss noch angelegt werden.

---

Wiki-Anchor: [Installation](Installation), [Tab-Einstellungen](Tab-Einstellungen).
