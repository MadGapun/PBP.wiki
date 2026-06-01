# Plan E — Dokumenten-Pipeline

> Issue-Level-Detail zu Cluster E aus dem [Master-Plan](Master-Plan).
> Stand: 2026-06-01 (beta.74).

## Status-Zusammenfassung

10 von 11 Positionen ✅. Offen: **E11 — alle bewerbungsrelevanten Dokumenttypen abdecken (#643)**.

## Schluessel-Module

| Modul | Pfad | Verantwortung |
|---|---|---|
| Dokumenten-Tools | `tools/dokumente.py` | Upload + Klassifikation + Verknuepfung |
| Profil-Extraktion | `tools/profil.py` + `services/llm_service.py` | Skills/Stationen aus CV via Ollama |
| Mail-Service | `services/email_service.py` | .msg/.eml-Parser, IMAP-Polling |
| Auto-Klassifikation | `dashboard.py:_run_auto_classify_emails` + `_run_auto_classify_documents` | Hintergrund-Step |

## Schluessel-Issues

| Issue | Thema | Status |
|---|---|---|
| #441 | Doku-Integrity-Check mit Auto-Fix | ✅ |
| #606 | Auto-Extract Kontakte | ✅ |
| #634 | `/dokumente_verarbeiten` Routing-Prompt | ✅ |
| #640 | Tiefenanalyse nach Basis-Extraktion | ✅ |
| #642 | Phantom-Bewerbungen aus CV-Dateinamen verhindert | ✅ |
| #644 | `email_verknuepfen` mit getrennten ID-Raeumen | ✅ |
| **#643** | **Doku-Routing: alle bewerbungsrelevanten Typen (Einladungen/Absagen/Termine)** | ⬜ |
| #649 | Few-Shot fuer Recruiter-Anfrage-Klassifikator (E13) | ✅ |
| #651 | Auto-Tiefenanalyse-Step (E12) | ✅ |
| #655 | Doku-Typen erweitern + Per-Typ-Handler-System (E14) | ✅ |

## Tests

- `tests/test_v17_phantom_applications_642.py`
- `tests/test_v17_email_verknuepfen_644.py`
- `tests/test_v170_beta22_*.py`

## Naechste Iteration

E11 (#643) ist der naechste konkrete Schritt: `/dokumente_verarbeiten` soll auch Einladungen, Absagen, Termin-Bestaetigungen routen — nicht nur Profildaten.

---

Wiki-Anchor: [Tab-Dokumente](Tab-Dokumente), [Profil-aus-Dokumenten](Profil-aus-Dokumenten).
