# Kalender

![Kalender](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/06_kalender.png?v=181)

Termin-Uebersicht fuer alle Bewerbungs-Aktivitaeten. Interviews,
Nachfass-Erinnerungen, Follow-ups — alles auf einer Achse.

## Termine in einer Form

Termine werden als Ortszeit gespeichert; Leerzeichen- und deutsche
Schreibweise werden umgewandelt, ein reines Datum ist ganztägig.
Heutige Termine erscheinen unter „kommende Termine“. **Das Ende eines
Termins** rechnet PBP aus Beginn und Dauer in deiner Ortszeit; ohne Dauer bleibt das Ende leer statt
falsch. Der Kalenderexport
schreibt Zeiten mit Zeitzone richtig, und Einzel- wie Gesamtexport
maskieren Sonderzeichen gleich. Eine unlesbare Terminzeit in einer Mail
kostet nur diesen Termin.

## Termine aus Mails

Importierst du eine Einladung, legt PBP den Termin selbst an, wenn Datum
und Uhrzeit dastehen. Erkannt werden die üblichen Schreibweisen, zum
Beispiel „17.12.2026 um 14:00 Uhr“, „Donnerstag, 17.12.2026, um 14 Uhr“,
„Do., 17.12.26, 14:00 Uhr“, „17. Dezember 2026, 14:00 Uhr“ oder zwei Zeilen
„Datum: …“ und „Uhrzeit: …“. Steht ein Ende dabei („von 14:00 bis 15:30
Uhr“), übernimmt PBP es; sonst rechnet es mit einer Stunde.

Steht in der Mail ein Datum, aber keine Uhrzeit, die PBP lesen kann, sagt der
Import das: „Datum gefunden, Uhrzeit nicht erkannt. Bitte den Termin von Hand
anlegen.“ PBP rät keine Uhrzeit. Termine aus zitierten älteren Mails im
Verlauf („Am … schrieb …“) legt PBP nicht an.

## Termin-Typen

- **Interview** — Erst-/Zweitgespraech aus dem Bewerbungs-Lifecycle
- **Nachfass** — automatisch geplant durch Auto-Followup-Reconciler
- **Frist** — z.B. „bis dahin antworten" / „bis dahin Anschreiben fertig"
- **Sonstiges** — Job-Center-Termin, Beratung, Meetup

## Auto-Followup-Reconciler

**Auto-Engine-Step** `_run_auto_followup_reconciler`:

Nach Default 7 Tagen ohne Antwort auf eine Bewerbung wird automatisch
ein Nachfass-Termin geplant. Konfigurierbar in Settings:

- `followup_default_days` (Default 7)
- Pro Bewerbung individuell ueberschreibbar

Im Kalender erscheint der Nachfass dann als faelliger Termin. Du kannst:

- **Erledigt** abhaken (Nachfass-Mail gesendet)
- **Verschieben** auf einen anderen Tag

**Termin verschoben — was passiert mit meinen Aufgaben?** Die Vorbereitung zum Termin zieht mit, und eine offene
Routine-Nachfrage erledigt sich, weil die Firma ja geantwortet hat.
Bei mehreren Vorbereitungen fragt PBP nach, statt zu raten; bei einer
Absage schlägt es „hinfällig“ vor. Genaueres im
[Aufgaben-Tab](Tab-Aufgaben#verschobener-termin-die-vorbereitung-zieht-mit).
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
