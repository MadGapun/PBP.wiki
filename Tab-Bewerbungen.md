# Bewerbungen

![Bewerbungen](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/04_bewerbungen.png)

Zentrale Verwaltung deiner Bewerbungen. Lifecycle, Follow-ups,
Anhaenge — alles an einem Ort.

## Status-Lifecycle

Bewerbungen durchlaufen einen klar definierten Status-Pfad:

```
beworben
  -> eingangsbestaetigung
    -> interview / zweitgespraech
      -> angenommen / abgelehnt
```

**Auto-Engine-Step** `_run_auto_expire` setzt Bewerbungen mit langer
Inaktivitaet auf `abgelaufen`:

- Default 60 Tage seit `beworben`
- 30 Tage seit `eingangsbestaetigung` (kuerzer, weil Antwort haette kommen muessen)
- Beides in Settings konfigurierbar

## Bewerbungs-Card

Pro Bewerbung siehst du:

- Firma + Stellentitel + Status-Badge
- **ID kopieren** (Klick) — fuer Claude-Workflows
- Beworbenheits-Datum und letzte Statusaenderung
- Verlinkte Dokumente (CV, Anschreiben, Zeugnisse, Mails)
- Notizen + Kontakte + Termine

## Fit-Analyse pro Bewerbung

Du kannst pro Bewerbung eine Fit-Analyse fahren. Hilft beim Anschreiben:
welche Argumente bringen, wo Schwaechen ueberbruecken.

## Follow-up / Nachfass-Reconciler

**Auto-Engine-Step** `_run_auto_followup_reconciler` plant nach
Default 7 Tagen ohne Antwort einen Nachfass — erscheint im
[Kalender](Tab-Kalender) als Termin. Du kannst:

- **Verschieben** auf ein anderes Datum
- **Erledigt** abhaken (Nachfass gesendet)
- **Hinfaellig** markieren (Antwort kam doch)

## Recruiter-Anfragen

Inbound-Recruiting wird separat behandelt. Eine eingehende Anfrage
wird mit Status `recruiter_anfrage` angelegt und kann via
`bewerbung_zu_anfrage_konvertieren` umgewandelt werden, wenn du
tatsaechlich antrittst.

## Kontakte verknuepfen

Pro Bewerbung kannst du Recruiter, Hiring Manager, Inhouse-Empfehler
verknuepfen. Die Kontakte haben eigene Kategorien (Farbcodiert) und
sind im Kontakte-Tab zentral verwaltet (#607).

## ZIP-Export

Komplett-Export pro Bewerbung als ZIP-Archiv:

- bericht.html (Render der Bewerbungs-Card)
- stelle.html (Original-Anzeige falls gespeichert)
- notizen.md
- termine.ics
- mails.md (alle verknuepften Mails)
- dokumente/ (alle verknuepften Dateien)
- mails/ (Original-EML wenn vorhanden)
- INHALT.md (Inhaltsverzeichnis)
- Optional: bericht.pdf via Playwright

## Mit Claude

> *„Bewerbung A-0042 anzeigen"*
> *„Status auf interview setzen fuer A-0042"*
> *„Nachfass planen fuer A-0042 in 5 Tagen"*
> *„Bewerbungsbericht exportieren fuer A-0042 als PDF"*
