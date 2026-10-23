# Tab „Aufgaben"

Der Aufgaben-Tab ist die Gesamtsicht über alles, was ansteht — aus drei
getrennten Töpfen zusammengeführt:

| Herkunft | Woher | Kennung im Chat |
|---|---|---|
| **Aufgabe** | frei angelegte Todos (`todo_anlegen`) | `Aufgabe cf8dffcf` |
| **Nachfass** | entstehen automatisch beim Statuswechsel einer Bewerbung | `Nachfass 0053b363` |
| **Termin** | Gespräche und Kennenlerntermine | `Termin …` |

Warum drei Töpfe und eine Liste: bis v1.7.12 hatte PBP zwar Aufgaben,
aber keinen Ort, an dem sie leben — kein Menü, keine Gesamtsicht, kein
Anlegen ohne Bewerbung. Fünf Aufgaben auf 94 Bewerbungen war kein
Nutzungsmuster, sondern ein Zugangsproblem: die beiden am längsten
festhängenden Bewerbungen waren genau die mit den ältesten
**unsichtbaren** Nachfassungen (#814/#815).

## Die eine Arbeitsliste (v1.7.134, G64)

Der Aufgaben-Tab ist **die** Liste für alles, was ansteht. Das Dashboard
(Block „Offen“) und der Bewerbungen-Tab („Offene Aktionen“) zeigen nur
eine **Vorschau von höchstens fünf Zeilen** — überfällig zuerst — und einen
Knopf „Alle Aufgaben (n weitere)“. Der Kalender zeigt nur noch **echte
Termine**; Nachfassungen stehen dort als Verweis „n Nachfassungen stehen
unter Aufgaben“.

## Wörter statt Rohwerte (v1.7.134, G65)

Aufgabentexte, Statistik und Einstellungen zeigen Wörter statt
gespeicherter Schlüssel: „Beworben mit Unterlagen“ statt
„Beworben per: mit_dokumenten“, „04.09.2026“ statt „2026-09-04“,
„Indeed.de (via JobSpy)“ statt „jobspy_indeed“, „Falsche Branche“ statt
„falsche_branche“. Die gespeicherten Werte selbst ändern sich nicht. Eine
Aufgabe vom Typ Vorbereitung trägt das Abzeichen „Vorbereitung“ (vorher
„?“).

## Gruppierung

Die Liste ist nach Fälligkeit gruppiert: **Überfällig**, **Heute**,
**Diese Woche**, **Später**, **Ohne Fälligkeit**. Innerhalb der Gruppen
wird nach Dringlichkeit sortiert, nicht nur nach Datum — eine Nachfrage
nach einem abgeschlossenen Gespräch ist dringender als eine
Routinenachfrage nach zwanzig Tagen Stille (#945).

## Was du in der Zeile tun kannst

- **Erledigen** — Haken setzen.
- **Verschieben** — Fälligkeitsdatum direkt in der Zeile ändern.
- **Kopieren** — legt die qualifizierte Kennung in die Zwischenablage,
  bei Nachfassungen zusätzlich einen fertigen Claude-Auftrag für die
  Mail.
- **Löschen** — nur bei frei angelegten Aufgaben.
- **Zur Bewerbung** (ab 1.8, #1171) — gehört die Aufgabe zu einer
  Bewerbung, öffnet dieser Knopf direkt deren Timeline, ohne den Umweg
  über die Detail-Ansicht.

Die Kennung ist bewusst **qualifiziert** („Aufgabe cf8dffcf" statt
„cf8dffcf"): Aufgaben- und Nachfass-IDs sind beide achtstellig
hexadezimal und damit nicht unterscheidbar. Ohne die Herkunft ließe sich
nicht ableiten, ob `todo_bearbeiten` oder `follow_up_bearbeiten`
zuständig ist (#964).

## Detail-Ansicht

Ein Klick auf die Zeile öffnet die Details: Beschreibung, Stand,
Ansprechpartner, Verknüpfung zur Bewerbung. Titel und Beschreibung sind
dort **änderbar**; bei Nachfassungen ist der Titel aus Bewerbung und
Firma abgeleitet, änderbar ist der Text.

Termine werden im [Kalender-Tab](Tab-Kalender) bearbeitet.

## Nachfassungen mit Inhalt

Bis v1.7.23 hatten automatisch erzeugte Nachfassungen ein leeres
Beschreibungsfeld — wer sie öffnete, sah einen Firmennamen und ein Datum
und musste sich den Rest zusammensuchen. Seither enthält jede
Nachfassung, was zum Handeln nötig ist: an wen, über welchen Kanal,
worauf Bezug nehmend, in welchem Ton (#945).

**Überholte Nachfassungen** werden automatisch auf `hinfällig` gesetzt:
läuft bereits ein Gespräch oder steht ein Termin, ist eine
Routine-Nachfrage gegenstandslos. Sie wird nicht gelöscht — die Historie
bleibt.

### Wenn du mit der Firma gesprochen hast, fragt PBP nicht mehr nach (v1.7.142, #1123)

Wer heute mit dem Arbeitgeber gesprochen hat und das PBP meldet, muss
morgen nicht nach dem Sachstand fragen. Bis v1.7.141 stand die
Erinnerung trotzdem weiter da — als „überfällig“ und im roten Zähler.
Jetzt erledigt sie sich **sofort**, sobald du einen dieser Kontakte
meldest:

- der **Status** wechselt, weil die Firma geantwortet hat
  (Eingangsbestätigung, Interview, Zweitgespräch, Angebot),
- ein **Termin** wird vereinbart oder verschoben,
- du meldest eine **Notiz als Kontakt** (Telefonat, Rückmeldung; Claude setzt dafür `art="kontakt"`),
- eine **E-Mail** wird der Bewerbung zugeordnet.

Die Erinnerung wird nicht gelöscht, sondern auf `hinfällig` gesetzt; an
der Bewerbung steht ein Verlaufseintrag „Nachfrage erledigt (…)“.

Drei Grenzen, die dabei gelten:

- **Eine interne Notiz ist kein Kontakt (seit v1.7.158, #1232).** Recherche, Vorbereitung,
  eine Abgrenzung zu anderen Stellen oder die eigene Einschätzung lassen die Erinnerung
  stehen. Bis v1.7.157 schloss jede Notiz die Erinnerung: wer eine Bewerbung anlegte und
  gleich danach eine Notiz ergänzte, verlor den automatischen Nachfass nach Minuten. Claude
  wählt die Art der Notiz: `intern` (Vorgabe), `kontakt` (Gespräch, Telefonat, Antwort des
  Arbeitgebers: die Erinnerung wird hinfällig) oder `nachfrage` (du hast selbst nachgefragt:
  die Erinnerung gilt als erledigt). Die Antwort nennt, was gespeichert wurde, und wie du
  eine Erinnerung zurückholst: mit „Nachfass planen“ legst du eine neue an.
- **Was du selbst danach einplanst, bleibt.** Wer nach dem Gespräch
  bewusst „in zwei Wochen nachfragen“ einplant, behält genau diese
  Erinnerung.
- **Nur Nachfragen.** Eine Danke-Mail oder eine Interview-Erinnerung ist
  keine Nachfrage nach dem Sachstand und bleibt stehen.

Die Wartezeit beginnt danach von vorn: Bleibt die Bewerbung im Stand
„beworben“ oder „Eingangsbestätigung“, plant PBP die nächste Nachfrage
frühestens 7 Tage nach dem letzten Kontakt (Einstellung
`followup_default_days`; das geschieht bei geöffnetem Dashboard). Nach
einem abgeschlossenen Interview gilt die eigene Nachfrage nach dem
Gesprächsergebnis.

### Verschobener Termin: die Vorbereitung zieht mit (v1.7.142, #1123)

Verschiebt die Firma ein Interview, passt PBP die Aufgabe „Interview
vorbereiten“ an — im Dashboard und über Claude gleich:

- Gibt es **genau eine** offene Vorbereitung zur Bewerbung, wandert ihre
  Fälligkeit um dieselbe Zahl Tage mit. Sie steht dann nicht mehr als
  „überfällig“ da, obwohl der Termin noch eine Woche entfernt ist.
- An die Beschreibung kommt eine Zeile „Termin verschoben von … auf …“.
  **Titel und Beschreibung schreibt PBP nicht um** — das ist dein Text.
  Nennt der Titel noch das alte Datum, sagt PBP es dir.
- Gibt es **mehrere** Vorbereitungen, rät PBP nicht, sondern nennt sie
  dir zur Prüfung.
- Wird ein Termin **abgesagt oder gelöscht**, schlägt PBP vor, die
  Vorbereitung auf „hinfällig“ zu setzen. Es macht das nicht allein.

Die Diagnose (`pbp_diagnose`) meldet außerdem Vorbereitungen, deren Titel
ein Datum nennt, das zu keinem kommenden Termin mehr passt.

### Lange Titel schieben die Knöpfe nicht mehr aus dem Fenster (v1.7.142, #1122)

Bei langen Titeln und Beschreibungen ohne Umbruchstelle (E-Mail-Adressen,
Kennungen) wurde die Aufgabenliste breiter als das Fenster. Die Knöpfe
rechts (Verschieben, Hinfällig, Kopieren) lagen außerhalb, und ein
Scrollbalken war nicht zu sehen. Jetzt bleibt die Zeile im Fenster, der
Titel wird gekürzt (ganz zu sehen im Detail, Klick auf die Zeile) und die
Beschreibung bricht um.

Zwei Kleinigkeiten aus demselben Fund:

- **`&amp;` im Titel** („PLM Dokumentenmanager &amp; Prozessmanager“)
  wird zu „&“ — bei neuen Bewerbungen sofort, im Bestand einmalig beim
  nächsten Start.
- **Nachfass-Texte sind sendefertig.** Ein Text wie „ich habe mich am
  {applied_at} …“ enthielt den Platzhalter wörtlich. Jetzt steht dort
  das Datum deiner Bewerbung und der Name des Ansprechpartners; fehlt
  einer, fällt die Wendung weg statt eine Lücke zu lassen.

## Über den Chat

| Was | Aufruf |
|---|---|
| Gesamtsicht | `aufgaben_uebersicht()` |
| Aufgabe anlegen | `todo_anlegen(titel=…, bewerbung_id=…)` |
| Aufgabe ändern | `todo_bearbeiten(todo_id, titel=…, bewerbung_id=…)` |
| Bezug lösen | `todo_bearbeiten(todo_id, bewerbung_id='-')` |
| Nachfassung ändern | `follow_up_bearbeiten(…)` |
| Erledigt | `todo_erledigen(…)` / `follow_up_erledigen(…)` |
| Gegenstandslos | `todo_hinfaellig(…)` / `follow_up_hinfaellig(…)` |

Der Bewerbungsbezug lässt sich seit v1.7.24 **nachträglich** setzen
(#960). Eine Aufgabe ohne Bezug taucht in `bewerbung_details` nicht auf
und ist damit genau dort unsichtbar, wo man sie sucht; vorher war die
einzige Reparatur Neuanlage plus `hinfällig` — zwei Datensätze für eine
Aufgabe.

## Siehe auch

- [Tab-Bewerbungen](Tab-Bewerbungen) — dort erscheinen verknüpfte Aufgaben
- [Tab-Kalender](Tab-Kalender) — Termine
- [MCP-Tools](MCP-Tools) — vollständige Tool-Liste


## Verschieben und Hinfaellig (Korrektur v1.7.31, #980)

Bis v1.7.30 waren zwei Zeilen-Aktionen fuer **Nachfassungen** kaputt:

- **Verschieben** endete in „HTTP 404". Die Oberflaeche rief eine Route
  auf, die es nie gab; das Datum blieb, wie es war. Bei Aufgaben (Todos)
  hat das Verschieben immer funktioniert.
- **Hinfaellig** wurde still als **erledigt** gespeichert. Keine
  Fehlermeldung, falscher Datensatz — und die Nachfassung zaehlte
  danach in den [Statistiken](Statistiken) als durchgefuehrt.

Beides ist ab v1.7.31 behoben.

**Wenn du den Aufgaben-Tab zwischen v1.7.12 und v1.7.30 benutzt hast:**
Nachfassungen, die du damals als hinfaellig markiert hast, stehen in der
Datenbank als „erledigt". Das laesst sich nicht automatisch
zurueckdrehen — die Datensaetze halten nicht fest, ueber welchen Weg sie
gesetzt wurden. `pbp_diagnose` listet erledigte Nachfassungen ohne
Erledigt-Notiz als Anhaltspunkt zum Durchsehen; wo es nicht stimmt,
korrigiert `follow_up_hinfaellig(id)`. Die Liste ist ein Anhaltspunkt,
kein Befund — sie enthaelt auch echte Erledigungen.

## Dieselbe Liste auf dem Dashboard

Seit v1.7.31 zeigt das [Dashboard](Tab-Dashboard) den Block „Offen" aus
derselben Quelle wie dieser Tab (`aufgaben_uebersicht`) — dort allerdings
nur bis sieben Tage voraus. Alles Weitere steht hier.

