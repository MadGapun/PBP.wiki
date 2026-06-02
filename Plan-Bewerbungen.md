# Plan D — Bewerbungs-Lifecycle

> Issue-Level-Detail zu Cluster D aus dem [Master-Plan](Master-Plan).
> Stand: 2026-06-02 (beta.90).

## Status-Zusammenfassung

Alle Positionen ✅ (D1-D19). Bewerbungs-Lifecycle ist stabil und produktiv (~92 Bewerbungen in der Real-DB). D17-D19 sind aus beta.83-90.

### Ergaenzungen seit beta.74

| Nr | Funktion | Issue | Beta | Code |
|---|---|---|---|---|
| D17 | `nachfass_planen` Dubletten-Check — kein zweiter Termin pro Bewerbung am selben Tag | #665 | 83 | `tools/bewerbungen.py` |
| D18 | Follow-up Direkt-Abhaken-Button in „Offene Aktionen" / Timeline | #665 | 85/90 | `ApplicationsPage.jsx` (`completeFollowUp`) |
| D19 | Generisches Task/Todo-System: `tasks`-Tabelle (Schema v45) + 4 MCP-Tools + REST-API + Frontend-Sektion | #666 | 85/90 | `tools/tasks.py`, `database.py`, `ApplicationsPage.jsx` |

## Schluessel-Module

| Modul | Pfad | Verantwortung |
|---|---|---|
| Bewerbungs-Tools | `tools/bewerbungen.py` (~1800 LOC) | CRUD + Status-Lifecycle + Notizen |
| Bewerbungs-Wizard | `tools/workflows.py` | Anschreiben + Doku + Status in einem Rutsch |
| Export | `tools/export_tools.py`, `export.py`, `export_report.py` | PDF/DOCX/ZIP/HTML-Protokoll |
| Kontakte | `tools/kontakte.py` (~600 LOC), `services/contact_colors.py` | Recruiter/Hiring-Manager mit Kategorien |
| Mail-Auto-Klassifikation | `services/email_service.py` | Auto-Status-Erkennung (eingehende Mails) |

## Schluessel-Issues

| Issue | Thema | Status |
|---|---|---|
| #313 | Bewerbungs-Bericht-Export (PDF/XLSX/HTML-Protokoll) | ✅ |
| #317 | Duplikat-Pruefung beim Anlegen (2-stufig) | ✅ |
| #446 | `stelle_bearbeiten` | ✅ |
| #471 | Stellenangebot-vs.-Bewerbung-Duplikat | ✅ |
| #472 | n:m Bewerbung ↔ Stelle | ✅ |
| #563 | Kontakte aus Bewerbungen + Mails extrahieren | ✅ |
| #567 | Nur laufende Bewerbungen blocken bei Duplikat-Pruefung | ✅ |
| #607 | Kontakt-Kategorien | ✅ |
| #631 | `bewerbung_event_datum_setzen` | ✅ |
| #642 | Phantom-Bewerbungen aus CV-Dateinamen verhindert | ✅ |
| #650 | Nachfass-Trigger bei Status ohne Update >7d (D15) | ✅ |

## Tests

- `tests/test_v17_phantom_applications_642.py`
- Zahlreiche in `tests/test_v16*_*.py` und `tests/test_v170_*.py`

## Naechste Iteration

Issue-Level-Detail pro Status-Uebergang ist Roadmap. Aktuell ist der Cluster stabil und produktiv im Einsatz.

---

Wiki-Anchor: [Tab-Bewerbungen](Tab-Bewerbungen), [Workflows](Workflows).
