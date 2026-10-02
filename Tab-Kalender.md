# Kalender

![Kalender](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/06_kalender.png?v=175)

Termin-Uebersicht fuer alle Bewerbungs-Aktivitaeten. Interviews,
Nachfass-Erinnerungen, Follow-ups — alles auf einer Achse.

## Termine in einer Form (v1.7.140, #1102)

Termine werden als Ortszeit gespeichert; Leerzeichen- und deutsche
Schreibweise werden umgewandelt, ein reines Datum ist ganztägig.
Heutige Termine erscheinen unter „kommende Termine“. **Das Ende eines
Termins** rechnet PBP aus Beginn und Dauer in deiner Ortszeit (bis
v1.7.145 rechnete das Formular in UTC: aus „14:00, 60 Minuten“ wurde im
Sommer das Ende 13:00, und die Kalenderdatei sowie die Kollisionsprüfung
stimmten nicht, #1140). Termine, die das alte Formular schon gespeichert
hat, korrigiert PBP beim Start einmal; ohne Dauer bleibt das Ende leer statt
falsch. Der Kalenderexport
schreibt Zeiten mit Zeitzone richtig, und Einzel- wie Gesamtexport
maskieren Sonderzeichen gleich. Eine unlesbare Terminzeit in einer Mail
kostet nur diesen Termin.

## Termin-Typen

- **Interview** — Erst-/Zweitgespraech aus dem Bewerbungs-Lifecycle
- **Nachfass** — automatisch geplant durch Auto-Followup-Reconciler
- **Frist** — z.B. „bis dahin antworten" / „bis dahin Anschreiben fertig"
- **Sonstiges** — Job-Center-Termin, Beratung, Meetup

## Auto-Followup-Reconciler

**Auto-Engine-Step** `_run_auto_followup_reconciler` (v1.7.0-beta.20):

Nach Default 7 Tagen ohne Antwort auf eine Bewerbung wird automatisch
ein Nachfass-Termin geplant. Konfigurierbar in Settings:

- `followup_default_days` (Default 7)
- Pro Bewerbung individuell ueberschreibbar

Im Kalender erscheint der Nachfass dann als faelliger Termin. Du kannst:

- **Erledigt** abhaken (Nachfass-Mail gesendet)
- **Verschieben** auf einen anderen Tag

**Termin verschoben — was passiert mit meinen Aufgaben?** (ab v1.7.142,
#1123) Die Vorbereitung zum Termin zieht mit, und eine offene
Routine-Nachfrage erledigt sich, weil die Firma ja geantwortet hat.
Bei mehreren Vorbereitungen fragt PBP nach, statt zu raten; bei einer
Absage schlägt es „hinfällig“ vor. Genaueres im
[Aufgaben-Tab](Tab-Aufgaben#verschobener-termin-die-vorbereitung-zieht-mit-v17142-1123).
- **Hinfaellig** markieren (Antwort kam doch)

## ICS-Export

Termine lassen sich als `.ics`-Datei exportieren — Import in Outlook,
Thunderbird, Google Calendar, Apple Calendar.

## Aufwand pro Termin

Du kannst pro Termin den Aufwand tracken (geplante Dauer + tatsaechliche
Dauer). Ueber `aufwand_uebersicht` siehst du die Summe ueber alle
Bewerbungen — hilft beim Verstehen wie viel Zeit reingegangen ist.

## Mit Claude

> *„Was steht diese Woche an?"*
> *„Nachfass planen fuer A-0042 in 5 Tagen"*
> *„Termin verschoben — neues Datum: 15.05."*
> *„Aufwand-Uebersicht der letzten 30 Tage"*
