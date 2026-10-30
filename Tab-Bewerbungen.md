# Bewerbungen

![Bewerbungen](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/04_bewerbungen.png?v=181)

Zentrale Verwaltung deiner Bewerbungen. Lifecycle, Follow-ups,
Anhaenge — alles an einem Ort.

## Ein Weg für Dashboard und Claude (v1.7.140, #1094, #1100, #1103)

- **Anlegen und Status ändern** laufen im Dashboard durch dieselben Regeln
  wie über Claude: Bewerbungsdatum, Aussortieren der Stelle,
  Nachfass-Erinnerung und veraltete Dokumente.
- **Löschen räumt alle Bezüge ab:** Stellen-Verknüpfungen, Kontakte,
  Kosten und Dokumentversionen. Recherchen zur Firma bleiben und
  verlieren nur die Verknüpfung.
- **`arbeitgeber_ausgefallen`** gilt überall als abgeschlossen —
  Kopfzeile, Mail- und Dokumentzuordnung, Auswertung. Der Hinweis
  „Seit N Tagen keine Aktivität“ nimmt das jüngste Datum.

## Rückweg und Löschen (v1.7.136, G67)

- **Status ändern** speichert sofort; der Hinweis unten bietet
  „Rückgängig“. Wandert die Bewerbung dabei ins Archiv (abgelehnt,
  zurückgezogen, abgelaufen), steht das im Hinweis. Rückgängig setzt den
  vorigen Status, entfernt das Ereignis aus der Timeline und stellt
  geschlossene Nachfassungen wieder her.
- **Kleines** (Notiz, Aufgabe, Referenz) verschwindet sofort; „Rückgängig“
  holt es mit Datum und Kennung zurück.
- **Folgenreiches** (Bewerbung, Kontakt, Dokument, Profil) fragt vorher in
  einem Dialog der Seite.
- Jeder Dialog hat ein **Schließen-Kreuz** und fragt, bevor ungespeicherte
  Eingaben verloren gehen.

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

## Bewerbung anlegen (v1.7.131, G58)

Der Knopf heißt überall **„Bewerbung anlegen“** — im Bewerbungen-Tab,
auf der Stellenkarte, im Stellendetail und im Leerzustand. Das Formular
fragt:

| Feld | Bedeutung |
|---|---|
| Stellentitel | wie in der Anzeige |
| Firma | der Arbeitgeber bzw. der Vermittler |
| Link zur Anzeige | die Adresse der Ausschreibung |
| Wo stehst du? | **Ich will mich bewerben** (Vorgabe) oder schon beworben |
| Beworben am | erscheint erst, wenn die Bewerbung raus ist (Datumsfeld) |

Warum „Ich will mich bewerben“ die Vorgabe ist: nur eine Bewerbung mit
Status „beworben“ startet das automatische Nachfassen. Wer eine Stelle
erst vorbereiten will, legte vor v1.7.131 aus der Stellenkarte
versehentlich „beworben“ an.

**Sprünge in die Timeline:** Aus dem Kalender, aus Dokumenten, aus den
Aufgaben und aus Elwosa-Hinweisen öffnet sich direkt die Timeline der
Bewerbung. Termine lassen sich dort löschen und verschwinden sofort aus
der Ansicht.

## Ein Klick zum Nächsten (v1.8, #1171)

Jeder Schritt einer Bewerbung ist einen Klick vom nächsten entfernt: von
der Stelle zur Bewerbung, vom Nachfassen zur Timeline, von der Timeline
zur Person.

| Du bist … | und willst … | dann klickst du … |
|---|---|---|
| im Dashboard, Block „Offen“ | bei einer Bewerbung nachfassen | auf die Zeile „Nachfassen: …“ — die Timeline der Bewerbung öffnet sich (früher: nur die Aufgabenliste) |
| bei einer Stelle | dich bewerben | „Bewerbung anlegen“, dann „Bewerbung speichern“ — die neue Bewerbung liegt offen vor dir, im Fuß stehen „Lebenslauf mit Claude“ und „Anschreiben mit Claude“ (solange sie in Vorbereitung ist) |
| in der Timeline | wissen, wer der Ansprechpartner ist | auf den Namen unter „Beteiligte Personen“ — die Karte der Person öffnet sich |
| bei einer Person | wissen, wozu sie gehört | oben steht „Verknüpft mit“: „Bewerbung: Titel bei Firma“ führt zurück zur Timeline |
| auf einer Bewerbungskarte | die Stelle dazu sehen | „Zur Stelle“ |
| in den Aufgaben | zur Bewerbung der Aufgabe | „Zur Bewerbung“ in der Zeile |
| in einer Firma | die Stelle oder die Person ansehen | „Stelle öffnen“ bzw. „Kontakt öffnen“ öffnen die Stelle bzw. die Person selbst (nicht nur die Liste) |
| im Dashboard, „Top-Stellen“ | die Stelle ansehen | auf die Zeile — die Details öffnen sich |

**Die Weg-Leiste (ab 1.8.0).** Timeline, Stelle, Person und Firma tragen oben dieselbe feste Leiste: links der Rückweg („‹ Zurück zu …“, dorthin, woher du
kamst), in der Mitte die anderen Ansichten desselben Falls mit Zahl, rechts der nächste Schritt je Stand — bei einem Gespräch „Gespräch vorbereiten“, bei
einer Absage „Aus der Absage lernen“, bei einem Angebot „Angebot prüfen“; ist die Bewerbung zu Ende, steht dort kein Schritt. Die Zurück-Taste der Maus
(Alt + ←) schließt den obersten Dialog, statt die Seite zu verlassen. Alles dazu: [Wege durch PBP](Wege-durch-PBP).

**Der Kopf der Liste.** Wie bei den Stellen beginnt die Liste mit einer Zeile („4 aktive Bewerbungen · 1 Nachfassung fällig“) mit dem einen Hinweis und
seinem Knopf; ein Klick klappt die vier Kennzahlen auf. Die Karte „Offene Aktionen“ steht, wenn es etwas Offenes gibt, vor der Liste — sie ist die Arbeit
des Tages.

**Sprungleiste in der Timeline.** Der Dialog ist lang (Stelle, Dokumente,
Personen, Aufgaben, Termine, Verlauf). Oben steht „Springe zu: Status ·
Stelle · Dokumente · Personen · Aufgaben · Termine · Verlauf“. Die Leiste
bleibt beim Scrollen stehen, markiert den Abschnitt, in dem du gerade
bist, und ein Klick legt einen Abschnitt direkt unter sie — ohne zu
scrollen und zu suchen. Abschnitte, die es für diese Bewerbung nicht gibt
(zum Beispiel Termine), fehlen in der Leiste.

**Claude schreibt, du liest weiter.** Hat Claude etwas gespeichert, während du die Timeline offen hast (eine Notiz, einen Termin, eine
Mail, eine Aufgabe), erscheint es nach ein bis drei Sekunden im offenen Fenster. Du musst es nicht schließen und neu öffnen, die Leseposition bleibt, nichts flackert.

**Der Link aus dem Chat.** `#bewerbungen/<Kennung>` öffnet die Timeline,
`#stellen/<Kennung>` die Stelle, `#kontakte/firma:Name` die Firma —
dieselben Wege, die dir die Klicks oben gehen.

## Fit-Analyse pro Bewerbung

Du kannst pro Bewerbung eine Fit-Analyse fahren. Hilft beim Anschreiben:
welche Argumente bringen, wo Schwaechen ueberbruecken.

## Datums-Editing in der Timeline (seit beta.60 / #631)

Bewerbungen haben zwei Arten von Datumsangaben:

- **`applied_at`** = Bewerbungsdatum — schon laenger editierbar via
  Inline-Klick auf der Bewerbungs-Karte (#529)
- **Event-Datum** in der Status-Wechsel-Timeline (`abgelehnt am`,
  `interview am`, `angebot am` ...) — seit beta.60 ebenfalls editierbar

Praktisch wenn die Statusaenderung zeitversetzt eingetragen wird
(z.B. heute den Absage-Status geklickt, aber die Mail kam schon vor
einer Woche). Klick aufs Datum im Bewerbungs-Detail oeffnet ein
`<input type="date">`, Enter speichert, Escape bricht ab.

Auch via MCP-Tool `bewerbung_event_datum_setzen(event_id, neues_datum,
bewerbung_id)` aus dem Chat:

> *"Setze das Absage-Datum von der Bewerbung bei ACME auf 15.04.2026."*

Wirkt sich auf Statistik (Reaktionszeit etc) aus, ist also nicht nur
kosmetisch.

## Follow-up / Nachfass-Reconciler

**Auto-Engine-Step** `_run_auto_followup_reconciler` plant nach
Default 7 Tagen ohne Antwort einen Nachfass — erscheint im
[Kalender](Tab-Kalender) als Termin. Du kannst:

- **Verschieben** auf ein anderes Datum
- **Erledigt** abhaken (Nachfass gesendet)
- **Hinfaellig** markieren (Antwort kam doch)

**Direkt-Abhaken (#665, beta.85):** Follow-ups lassen sich jetzt
direkt in der Bewerbungs-/Timeline-Liste mit einem Haken-Button
erledigen — kein Umweg ueber den Kalender mehr noetig.

**Dubletten-Schutz (#665, beta.83):** `nachfass_planen` legt keinen
zweiten Termin fuer dieselbe Bewerbung am selben Tag an. Ein versehentlich
doppelt ausgeloester Nachfass wird still uebersprungen statt zu
duplizieren.

## TODOs pro Bewerbung (#666, beta.85/90)

Neben den terminierten Nachfass-Aktionen gibt es jetzt **freie
Aufgaben** pro Bewerbung — fuer alles, was kein Kalender-Termin ist:
„Arbeitsprobe vorbereiten", „Gehaltsvorstellung recherchieren",
„Referenz anrufen".

| Begriff | Was es ist |
|---|---|
| **TODO / Task** | Freie Aufgabe, optional mit Faelligkeit. Status `offen` / `erledigt` / `hinfaellig`. |
| **Follow-up** | Terminierte Nachfass-Aktion, vom Reconciler geplant. |

Im Bewerbungs-Detail-Dialog gibt es eine eigene **Aufgaben-Sektion**:
neue Aufgabe anlegen, abhaken, wieder oeffnen, loeschen. Per MCP:
`todo_anlegen`, `todos_anzeigen`, `todo_erledigen`, `todo_reaktivieren`.

**Faelligkeit (seit beta.100, #683):** Beim Anlegen gibt es ein
„Erledigt bis"-Datumsfeld. Ueberfaellige Aufgaben werden in der
Aufgaben-Liste rot markiert („ueberfaellig: ...") — und das Dashboard
zeigt zusaetzlich eine Warnkarte, sobald offene Aufgaben ihr
Faelligkeitsdatum ueberschritten haben (siehe
[Tab-Dashboard](Tab-Dashboard)).

## Recherchen pro Bewerbung (beta.98, #673/#674)

Firmen-Recherche, Branchen-Trends und Skill-Gap-Analysen werden
strukturiert gespeichert (eigene Tabelle `research_notes`) und im
Bewerbungs-Detail angezeigt — pro Eintrag Kategorie und Datum, der
Text ist auf-/zuklappbar.

Speichern geht direkt im Tool-Aufruf: `firmen_recherche`,
`branchen_trends` und `skill_gap_analyse` nehmen optional eine
`bewerbung_id` und legen das Ergebnis im selben Aufruf an der
richtigen Stelle ab — kein separater `recherche_speichern`-Schritt
mehr noetig.

### Reihenfolge im Dialog (v1.7.57, #958)

Die **gespeicherten Recherchen stehen oben**, das Eingabefeld darunter und
zugeklappt ("Eigene Notiz hinzufuegen"). Vorher war es umgekehrt: ein leeres,
sechszeiliges Feld ganz oben, die Recherchen erst nach dem Scrollen. Wer
nachsehen wollte, sah zuerst eine leere Flaeche — und legte die Recherche im
Zweifel erneut an. Der Normalfall ist Nachlesen, nicht Tippen.

Der Knopf daneben heisst **"Prompt kopieren"** und legt

```
/firmen_recherche firma="…" bewerbung_id="…"
```

in die Zwischenablage. Die `bewerbung_id` ist der Grund, warum der Knopf
ueberhaupt etwas bewirkt: ohne sie ist `firmen_recherche` ein reiner
Lesevorgang, das Ergebnis bleibt im Chat und kommt in PBP nie an. Bis
v1.7.56 fehlte sie, und der Knopf hiess trotzdem "Mit Claude aktualisieren".

Der Knopf fuehrt den Prompt **nicht aus** — er kopiert ihn. Einfuegen und
abschicken machst du selbst.

## Recruiter-Anfragen

Inbound-Recruiting wird separat behandelt. Eine eingehende Anfrage
wird mit Status `recruiter_anfrage` angelegt und kann via
`bewerbung_zu_anfrage_konvertieren` umgewandelt werden, wenn du
tatsaechlich antrittst.

**Achtung, das löscht die Bewerbung:** samt Verlauf, Terminen, Aufgaben und
Reflexionen. Von ihr bleibt nur ein Notiztext (Status, Notizen, Absagegrund,
höchstens 500 Zeichen) an der aussortierten Stelle. Seit v1.7.147 (#1145)
zeigt der erste Aufruf nur die Vorschau mit Zahlen; erst
`bestaetigung=True` wandelt um, und die Bewerbung wird nur gelöscht, wenn
die Stelle vorher sicher aussortiert ist. Soll die Bewerbung bleiben, ist
`bewerbung_status_aendern(…, 'zurueckgezogen')` der richtige Weg.

### Nach Status fragen (v1.7.147, #1146)

`bewerbungen_anzeigen(status_filter=…)` nimmt die Status-Wörter von
`bewerbung_status_aendern`. Groß- und Kleinschreibung, Umlaute
(„Zweitgespräch“) und Leerzeichen („in Vorbereitung“) sind gleich. Ein Wort,
das kein Status ist („Absage“, „eingeladen“), wird mit der Liste der
gültigen beantwortet; bei den häufigen Umgangswörtern nennt PBP den meist
gemeinten Status als Vorschlag und wendet ihn nicht von selbst an. Ein
gültiger Filter ohne Treffer sagt „Keine Bewerbung für diesen Filter. Du
hast N insgesamt“ statt „Noch keine Bewerbungen erfasst“ (das würde zum
Anlegen doppelter Einträge einladen).

## Welcher Link fuehrt zur Anzeige? (v1.7.9, #765/#764)

In der Bewerbungs-Timeline standen frueher **zwei Buttons mit derselben
Beschriftung** „Stellenanzeige oeffnen" — einer im Bewerbungsblock, einer im
Stellendetail-Block darunter — die auf **verschiedene** URLs zeigten. Welcher
der richtige war, liess sich nicht erkennen; einer fuehrte teils auf eine tote
Anzeige.

Seit v1.7.9 gilt:

- **Gleiche URL** → genau **ein** Link.
- **Verschiedene URLs** → beide, aber eindeutig beschriftet:
  „**Anzeige zum Bewerbungszeitpunkt**" (was beim Erfassen hinterlegt wurde)
  und „**Aktuelle Ausschreibung**" (die aktuell verknuepfte Stelle, z. B. nach
  einem Repost).
- **Keine URL** → ein sichtbarer Hinweis statt eines leeren Felds.
- **Nur eine Suchseite** → sie wird als solche benannt, nicht als Anzeige
  ausgegeben.

### Warum die beiden Links auseinanderliefen

Dahinter steckte ein echter Datenfehler (#764): PBP fuehrt Bewerbung↔Stelle in
einer Verknuepfungstabelle, hielt aber zusaetzlich eine alte Einzelspalte. Wer
eine Bewerbung auf einen Repost **umhaengte**, aktualisierte nur die Tabelle —
die Oberflaeche las die alte Spalte und zeigte weiter die veraltete Stelle mit
altem Score. Seit v1.7.9 ist die Verknuepfungstabelle fuehrend und die alte
Spalte wird automatisch mitgezogen.

### Was Claude fuer dich macht

> *„Gleich die Bewerbungs-Verknuepfungen ab."*

Claude ruft `bewerbungs_stellen_abgleichen()` — erst als Vorschau. Das Tool
findet fehlende Verknuepfungen, leere Verweise, Divergenzen nach dem Umhaengen
und verwaiste Eintraege. Passt die Vorschau, mit `dry_run=False` anwenden.
Danach zeigen Oberflaeche und `bewerbung_stellen_anzeigen()` garantiert
dieselbe Stelle.

## Netzwerk-Bewerbungen und Arbeitgeber-Ausfall (v1.7.10, #779)

Wer ueber einen persoenlichen Kontakt in einen Prozess kommt, ueberspringt
oft den Status „beworben" — frueher fiel so eine Bewerbung komplett aus der
Statistik (kein `applied_at`). Seit v1.7.10:

- Statuswechsel, die eine Bewerbung voraussetzen (Interview, Angebot, …),
  tragen das Datum automatisch aus dem aeltesten Timeline-Event nach.
- Die Statistik weist Bewerbungen ohne Datum sichtbar aus
  (`ausgeschlossen`-Block) statt sie still zu verschlucken;
  `pbp_diagnose(auto_fix=True)` heilt den Bestand.
- Neuer Status **„Arbeitgeber ausgefallen"** fuer Insolvenz,
  Stellenstreichung oder Einstellungsstopp: zaehlt NICHT als Rueckzug,
  und ein vorher vorliegendes Angebot bleibt in der Angebots-Quote.
  Der Prozess endete ohne dein Zutun — die Statistik sagt das jetzt auch.

## Was weiss PBP ueber eine Firma? (v1.7.130, #1080)

Frag Claude "kenne ich die Firma X?" — Claude ruft `firma_kontext` auf
und antwortet nur aus deinem Bestand. Gefunden wird die Firma in jeder
Rolle, in der sie vorkommt:

| Rolle | Wo es steht | Details oeffnen mit |
|---|---|---|
| Bewerbungsziel, Endkunde, Vermittler | Bewerbungen › Timeline | `bewerbung_details` |
| frueherer / aktueller Arbeitgeber | Profil › Berufserfahrung | `positionen_anzeigen` |
| Projektkunde | Profil › Berufserfahrung | `projekte_anzeigen` |
| Kontakt | Kontakte | `kontakt_anzeigen` |
| Anfrage, Korrespondenz, Stellenanzeige | Docs | `dokument_lesen` |
| aktive oder aussortierte Stelle | Stellen | `fit_analyse` |
| Blacklist | Profil › Blacklist | `blacklist_verwalten` |

Jeder Treffer ist eine Zeile mit Verweis — die Details holt Claude nur,
wenn die Frage sie braucht. Auch eine aussortierte Stelle steht mit
ihrem Grund da: sie zeigt, welche Rollen die Firma ausschreibt.

**Doppelvorstellung.** Laeuft eine Bewerbung ueber einen Vermittler bei
dieser Firma, steht die Warnung ganz oben: eine direkte Bewerbung oder
ein zweiter Vermittler waere eine Doppelvorstellung. Nennen nur die
Notizen die Firma, kommt ein Pruefhinweis — trag den Endkunden dann in
der Bewerbung nach, damit PBP ihn kennt. Ist ein Endkunde eingetragen,
gilt nur er; eine andere Firma in den Notizen warnt nicht mehr
(v1.7.158, #1198).

**Schreibweisen.** Rechtsform, Umlaut, Bindestrich und Grossschreibung
spielen keine Rolle; ein Namensteil findet die ganze Firma, aber nur
als ganzes Wort. `firmen_bestand_pruefen()` listet, wo derselbe Name
verschieden geschrieben steht und wo ein Endkunde nur in den Notizen
genannt ist. Es aendert nichts.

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
> *„Leg mir eine Aufgabe an: Arbeitsprobe fuer A-0042 bis Freitag"*
> *„Welche offenen TODOs habe ich noch?"*
> *„Bewerbungsbericht exportieren fuer A-0042 als PDF"*


## Unterlagen erstellen (v1.7.32, #981)

Bewerbungen im Status **In Vorbereitung** tragen zwei Knoepfe:
**Lebenslauf** und **Anschreiben**. Ein Klick legt die vorbefuellte
Anleitung in die Zwischenablage — Stelle, Firma und die Bewerbung
selbst stehen darin. In Claude Desktop einfuegen, fertig.

Die Anleitung ergaenzt die **bestehende** Bewerbung um die
Dokumentpfade, statt eine zweite anzulegen. Und sie liest das
Stilarchiv: was in frueheren Unterlagen gut ankam, wird
wiederverwendet statt neu erfunden.

Der jeweilige Knopf verschwindet, sobald das Dokument haengt oder der
Status auf „Beworben" steht — danach waere er eine Einladung zur
Dublette. Neben ihm steht bei Interview-Status weiterhin der Knopf fuer
die **Interview-Vorbereitung** (v1.7.6).

## Firmen-Recherche liegt an EINEM Ort (v1.7.70, #956)

PBP hielt Recherche in **zwei** Speichern: einem Freitextfeld an der
STELLE (seit #463) und der Tabelle `research_notes` an der BEWERBUNG
(seit #673). Sichtbar wurde das daran, dass ueber gespeicherten
Recherchen ein LEERES Eingabefeld stand — wer das sah, schloss daraus,
es sei nichts gespeichert.

Seit v1.7.70 gibt es nur noch einen Ort. Was das im Alltag aendert:

* **Du kannst jetzt auch ohne verknuepfte Stelle recherchieren.** Vorher
  wies der Server das mit einem Fehler ab — und **44 von 99
  Bewerbungen** haben gar keine Stelle. Fuer fast die Haelfte war der
  Eingabeweg damit gesperrt, nicht bloss versteckt.
* **Jede Notiz ist ein eigener Eintrag**, kein ueberschriebenes Feld.
  Was du schreibst, steht danach in derselben Liste wie die Recherchen,
  die Claude anlegt.

### Den Altbestand umziehen

`recherche_notizen_zusammenfuehren()` zeigt zuerst nur, was es gaebe —
geschrieben wird erst mit `dry_run=False`. Ein zweiter Lauf findet
danach nichts mehr.

Der Lauf trennt dabei **zwei Sorten**, die in derselben Spalte lagen:

| Sorte | Beispiel | Neuer Ort |
|---|---|---|
| Recherche | "Firma baut seit zwei Jahren ein Team auf" | Recherche-Liste |
| Aussortier-Protokoll | "[Auto-Aussortierung] falsches Fachgebiet" | Aussortier-Notiz |

Gemessen am eigenen Bestand: 143 Eintraege, davon **107 Recherche und
36 Protokoll**. Beides in die Recherche-Liste zu schieben waere kein
Aufraeumen gewesen, sondern eine zweite Verwechslung.

## Steht deine Notiz doppelt? (v1.7.70, #957)

Beim Anlegen einer Bewerbung landet die Notiz an **zwei** Orten: im
Notizfeld und als erster Eintrag in der Zeitleiste (seit #224). Beim
Anlegen sind beide gleich — spaetere Korrekturen aendern aber nur das
FELD, und der Zeitleisten-Eintrag bleibt unmarkiert stehen.

`bewerbung_notiz_drift()` sagt dir, wie verbreitet das in deinem
Bestand ist. Es **schreibt nichts** und gibt **keine Notiztexte**
heraus — nur die Kennung und die Groessenordnung.

Am eigenen Bestand gemessen: von 97 Bewerbungen mit Notiz tragen **23
zwei verschiedene Fassungen**. Welche davon gilt, kann kein Programm
entscheiden — und die Drift geht in beide Richtungen, mal ist die
Zeitleiste laenger, mal das Feld. Deshalb bleibt der zweite Schritt
(welcher Ort fuehrt) ausdruecklich eine Entscheidung des Menschen.

## Notizen zusammenfuehren (v1.7.76, #957 Stufe 2)

Beim Anlegen einer Bewerbung landet die Notiz an **zwei Orten**: im Feld
und als Timeline-Eintrag. Spaetere Aenderungen betreffen nur das Feld —
danach gibt es zwei Fassungen derselben Notiz.

Gemessen im Bestand: **23 von 97 Bewerbungen** trugen zwei verschiedene
Fassungen, und die Abweichung ging in **beide Richtungen**. Mal war das
Feld laenger, mal der Timeline-Eintrag. Eine Regel „die neuere gilt"
gibt es also nicht — das Feld hat gar keinen verlaesslichen Zeitstempel.

### Was `bewerbung_notizen_zusammenfuehren()` tut

**Es wirft nichts weg.** Bei einer Abweichung stehen danach beide
Fassungen im Notizfeld:

```
Die zuletzt gepflegte Fassung.

--- frueherer Stand (aus dem Anlage-Eintrag) ---
Die aeltere Fassung.
```

Der Timeline-Eintrag bleibt unangetastet — er belegt, woher der untere
Teil stammt.

Vorgabe ist **Vorschau** (`dry_run=True`): erst zaehlen, dann
entscheiden. Der Lauf ist idempotent; ein zweiter findet nichts mehr,
weil eine verkettete Notiz den Anlage-Eintrag ja bereits enthaelt.

### Was bewusst liegen bleibt

Notizen, die **nur** im Anlage-Eintrag stehen (das Feld ist leer). Da
gibt es keine zwei Fassungen, sondern eine an einem anderen Ort. Sie
ins Feld zu schieben waere ein Umzug und damit eine eigene
Entscheidung — der Lauf zaehlt sie und benennt sie, mehr nicht.

### Der Drift-Report kennt fuenf Zustaende

`bewerbung_notiz_drift()` unterscheidet: *identisch*, *abweichend*,
**zusammengefuehrt**, *nur_feld*, *nur_timeline*. Der dritte kam mit
Stufe 2 dazu — ohne ihn haette der Report nach dem Zusammenfuehren
weiter „abweichend" gemeldet. Technisch richtig, in der Sache falsch:
beide Fassungen liegen dann ja an einem Ort. Ein Hinweis, der bei
korrektem Zustand erscheint, wird nach dem zweiten Mal ignoriert.

## Der aktuelle Stand zuerst (v1.7.146, #1153)

Über Claude zeigt `bewerbung_details` jetzt **zuerst** den Block
`aktueller_stand`: Status, nächster Termin mit Datum und seinem Status
(geplant, bestätigt, abgesagt), letzter Eintrag im Verlauf, offene
Aufgaben und offene Nachfassungen. Danach folgen die Termine (kommende und
vergangene), der Verlauf mit dem **Neuesten zuerst** und ganz am Ende die
Notizen mit dem Hinweis, dass sie älter sein können.

- **Termine im Verlauf:** Wird ein Termin verschoben, bestätigt oder
  abgesagt (im Dashboard oder über Claude), steht eine Zeile im Verlauf der
  Bewerbung (`termin_verschoben`, `termin_bestaetigt`, `termin_abgesagt`).
  Ältere Einträge, die etwas als „offen“ schildern, bekommen danach den
  Hinweis „möglicherweise überholt“; ihr Text bleibt unverändert.
- **Vorschläge passen zur Zeit:** Liegt das Gespräch vor dir, geht es um die
  Vorbereitung (nicht um die Nachbereitung eines Gesprächs, das noch nicht
  war). Ohne Termin steht „kein Termin hinterlegt“ mit dem Angebot, ihn
  einzutragen. Mit einem kommenden Termin kommt kein „Wartest du seit … Tagen
  auf Antwort“.
