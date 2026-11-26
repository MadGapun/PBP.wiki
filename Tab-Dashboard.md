# Dashboard

![Dashboard](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/01_dashboard.png?v=181)

Erste Anlaufstelle nach dem Start. **Seit v1.7.35 bestimmst du selbst,
was hier steht** — welche Bereiche erscheinen, in welcher Reihenfolge
und ob offen oder eingeklappt. Voreinstellung sind **Offen** (was zu
tun ist) und **Schnellzugriff**.

## Die Suche oben (ab v1.7.155, #1177)

Das Suchfeld oben findet Bewerbungen, Kontakte, Stellen, Dokumente, E-Mails, Termine und Skills des aktiven Profils. Kontakte findest du über Name, Firma, Position, Mailadresse oder Notiz (ab 1.8.13). Ein **Klick auf einen Treffer öffnet das Objekt**:

| Treffer | Was aufgeht |
|---|---|
| Bewerbung | die Timeline der Bewerbung |
| Kontakt | die Kontakte-Seite mit der geöffneten Person |
| Stelle | die Details der Stelle (auch eine aussortierte) |
| Dokument | die Dokumente-Seite; das Dokument ist aufgeklappt, sein Name steht im Suchfeld der Seite (das × daneben zeigt wieder alle Dokumente) |
| E-Mail | das Fenster der Mail auf der Dokumente-Seite (Absender, Text, „Bewerbung zuordnen“) — auch wenn sie noch zu keiner Bewerbung gehört |
| Termin | gehört er zu einer Bewerbung: deren Timeline; sonst der Kalender mit dem geöffneten Termin |
| Skill | das Profil, die Skills-Liste auf den Namen gefiltert (ab sieben Skills) |

Das gilt auch, wenn du schon auf der Zielseite bist. Bis v1.7.154 passierte beim Klick nichts.

## Nur das aktive Profil (v1.7.140, #1106)

Heatmap, Rückschau, Suche, Datenauskunft, Stil-Auswertung,
Schwellen-Regler und weitere Stellen zeigen nur noch Daten des aktiven
Profils. Heatmap und Rückschau fragten dazu Spalten ab, die es nicht
gab, und blieben still leer.

## Die Suche oben (ab 1.7.155, #1177)

Das Suchfeld oben findet Bewerbungen, Kontakte, Stellen, Dokumente, E-Mails, Termine und Skills des aktiven Profils. Kontakte findest du über Name, Firma, Position, Mailadresse oder Notiz (ab 1.8.13). Ein **Klick auf einen Treffer öffnet das Objekt**:

| Treffer | Was aufgeht |
|---|---|
| Bewerbung | die Timeline der Bewerbung |
| Kontakt | die Kontakte-Seite mit der geöffneten Person |
| Stelle | die Details der Stelle |
| Dokument | die Dokumente-Seite; das Dokument ist aufgeklappt, sein Name steht im Suchfeld der Seite (das × daneben zeigt wieder alle Dokumente) |
| E-Mail | das Fenster der Mail auf der Dokumente-Seite (Absender, Text, „Bewerbung zuordnen“) — auch wenn sie noch zu keiner Bewerbung gehört |
| Termin | gehört er zu einer Bewerbung: deren Timeline, am Abschnitt „Termine“; sonst der Kalender mit dem geöffneten Termin |
| Skill | das Profil, die Skills-Liste auf den Namen gefiltert (ab sieben Skills) |

Das gilt auch, wenn du schon auf der Zielseite bist. Bis v1.7.154 passierte beim Klick nichts. Dieselben Ziele erreichst du über Links, die Claude nennt
(`#dokumente/<Kennung>`, `#kalender/<Kennung>`, `#profil/skills`).

## Heller Modus und Bedienung ohne Maus (v1.7.137, G71)

- **Lesbar in beiden Modi.** Jede Farbvoreinstellung erreicht für Lesetext
  auf allen Flächen mindestens 4,5:1; Suche, Auswahllisten und Menüs
  nehmen ihre Fläche aus dem Farbschema statt aus festen dunklen Werten.
  Schrift ist mindestens 12 px groß (Abzeichen ausgenommen).
- **Dialoge** sind als Dialog ausgezeichnet: der Fokus geht beim Öffnen
  hinein, Tab bleibt im Dialog, Escape schließt, und danach steht der
  Fokus wieder dort, wo er war.
- **Hinweise unten rechts** werden von Bildschirmlesern vorgelesen, ohne
  den Fokus zu nehmen.
- **Auswahlfelder** lassen sich mit den Pfeiltasten, Pos1/Ende, Enter und
  Escape bedienen.
- **Knöpfe mit Symbol** tragen einen Namen; Aktionen erscheinen nicht erst
  beim Überfahren mit der Maus.
- **Auf dem Handy** (unter 768 px) öffnet das Lupen-Symbol oben die Suche.
- Ein Dashboard-Bereich, der gerade nichts zu zeigen hat, zeigt auch
  keinen Einklapp-Pfeil.

## Kennzahlen mit fester Bedeutung (v1.7.136, G61)

- **Bewerbungen pro Woche** ist der Durchschnitt seit der ersten
  Bewerbung. Der beschriftete Umschalter zeigt stattdessen die letzten 30
  Tage. Ohne Bewerbung steht „—“.
- **Top-Stellen** folgen denselben Regeln wie der Stellen-Tab (ohne
  Blacklist, ohne ausgeblendete) und zeigen nur Stellen mit Punkten über
  0.
- **Gehalt**: fehlt eine Angabe, steht „—“ mit dem Grund statt „0 EUR“.
- **Zahlen in der Seitenleiste** stehen nur, wenn etwas deine
  Aufmerksamkeit braucht (bei Bewerbungen: fällige Nachfassungen), und
  tragen ab 1.8.0 ihr **Wort** — Profil „8 Lücken“, Stellen „143 aktiv“,
  Bewerbungen „2 fällig“, Einstellungen „1 Hinweis“; beim Zeigen steht,
  was genau sie zählen.

## Kopieren für Claude (v1.7.134, G72)

Jeder Knopf, der eine Anleitung für Claude in die Zwischenablage legt,
trägt dasselbe Symbol und endet auf **„mit Claude“** — „Lebenslauf mit
Claude“, „Recherche mit Claude“, „Bewerten mit Claude“. So ist
sichtbar, ob ein Klick etwas im Dashboard tut oder etwas für Claude
bereitlegt.

Ab 1.8.0 (#1170 U10) heißt der Knopf überall **„Mit Claude“**, und „Gespräch mit Claude starten“ kopiert den **Satz „Starte die Ersterfassung“**
(den Claude Desktop kennt); die ausführliche Anleitung bleibt auf Wunsch als „Ausführliche Anleitung kopieren“ daneben. Updates, Speicher & Downloads,
Firmen und die Quellenliste haben je einen „… erklären mit Claude“-Knopf; er legt einen Auftrag in die Zwischenablage, der nichts ändert, ohne dich zu
fragen.

Verweigert der Browser die Zwischenablage, erscheint der Text in einem
Fenster **zum Selbstkopieren** (markieren, Strg+C) — vorher stand dort
eine englische Browsermeldung, und der Text war weg.

## Die Hinweiszone: hoechstens ein Hinweis (v1.7.133, G60)

Vor dem Inhalt steht **hoechstens ein** Hinweis, und nur auf dem
Dashboard — die anderen Tabs beginnen direkt mit ihrem Inhalt. Welcher,
bestimmt eine feste Reihenfolge, das Dringendste zuerst:

| Stufe | Wann | Beispiel |
|---|---|---|
| 1 | Profil da, aber Claude Desktop nicht verbunden | „Claude Desktop ist nicht verbunden“ |
| 2 | keine Jobboersen ausgewaehlt | „Noch keine Jobboersen ausgewaehlt“ |
| 3 | noch nie gesucht oder letzte Suche vor 7 Tagen oder mehr | „Letzte Jobsuche vor 9 Tagen“ |
| 4 | ein Update ist bekannt | „Neue Version verfuegbar“ |
| 5 | Ollama ist installiert, der Einstieg ist fertig | „Lokale KI verfuegbar (optional)“ |

Ist die Zone leer, kommt hoechstens ein weiterer Hinweis (Einstieg,
gelernter Hinweis, Ankuendigung). Eine Suche von gestern ist kein Anlass
fuer Rot — die Erinnerung kommt erst nach sieben Tagen.

**Die Seitenleiste** nennt, was nicht verbunden ist („Claude Desktop:
nicht verbunden“, rot nur mit Profil) und faerbt Optionales grau
(„Lokale KI: nicht eingerichtet (optional)“). Hat keine Update-Quelle
geantwortet, steht leise „Update-Stand unbekannt“ unter der Version —
kein gelbes Banner mehr ueber jedem Tab. Ist eine neue Linie erschienen
(zum Beispiel 1.8), steht dort „Version 1.8 ist erschienen“ mit Link zur
Anleitung (v1.7.152, #1168); der Wechsel geht einmal von Hand.

## Ohne Profil: ein Einstieg (v1.7.133, G59)

Ohne Profil zeigt das Dashboard **einen** Einstieg — kein zweites
Fenster darueber: der Kasten „So arbeiten Dashboard und Claude
zusammen“, dann 1. Lebenslauf hochladen, 2. „Gespraech mit Claude
starten“. Der zweite Knopf kopiert die Anleitung fuer Claude; auf „laeuft“
springt der Einstieg erst, wenn Claude das Gespraech wirklich begonnen
hat. Stellen- und Bewerbungen-Tab sagen ohne Profil „Zuerst dein Profil“
und fuehren zum Einstieg (G63).

## Dein Dashboard zusammenstellen (v1.7.35, #985)

Rechts oben das Zahnrad **"Dashboard anpassen"** (seit v1.7.67 ein
Symbol ohne Text, siehe unten):

* **An und aus** — jeder Bereich hat einen Haken. Was du abwaehlst,
  verschwindet vom Bildschirm; die Funktion bleibt und ist ueber ihren
  eigenen Tab weiter erreichbar.
* **Reihenfolge** — Pfeile nach oben und unten. Bewusst keine
  Maus-Ziehen-Geste: mit acht Eintraegen ist ein Pfeil schneller und
  auf dem Handy ueberhaupt bedienbar.
* **Einklappen** — jeder Bereich hat einen Pfeil rechts in seiner
  Ueberschrift. Manche wollen die Top-Stellen dauerhaft sehen, manche
  nur bei Bedarf.

Alle drei Einstellungen haengen **am Profil, nicht am Browser**
(`profile_settings`). Sie ueberleben den Rechnerwechsel und stehen nach
einem Profil-Import wieder so, wie du sie gesetzt hast.

**Offen laesst sich nicht abschalten.** Es ist der eine Block, der
sagt, was zu tun ist — ohne ihn ist das Dashboard eine Sammlung von
Zahlen. Ist nichts offen, ist es eine einzige Zeile ("Nichts offen"),
also ohnehin kein Platzverbrauch.

Dahinter steht dasselbe Muster wie beim Prompt-Katalog (#979):
**der Katalog gibt die Voreinstellung, der Mensch weicht ab.** Neue
Bereiche aus kuenftigen Versionen erscheinen automatisch am Ende deiner
Liste; entfernte fallen still heraus. Deine Reihenfolge bleibt.

Zuruecksetzen geht im selben Dialog — danach steht wieder die
Voreinstellung.

### Symbole statt Textzeilen (v1.7.67, #1013)

Rueckmeldung eines Testers nach Ansicht der Screenshots: die
Bedienelemente **einer** Karte standen an zwei Orten und in zwei
Formen — die Erklaerung als volle Zeile ueber dem Inhalt, die Auswahl
als Knopf mit Text in der Ecke. Zwei gleichartige Funktionen lasen sich
dadurch wie zwei verschiedene Dinge.

Alle Meta-Bedienelemente einer Karte — **Erklaerung, Auswaehlen,
anpassen, einklappen** — stehen jetzt als gleich grosse Symbole
nebeneinander in der Kopfzeile. Der Inhalt beginnt wieder oben.

Dabei gilt:

* **Jedes Symbol traegt seinen Namen mit** (`aria-label` und Tooltip) —
  ohne Text waere der Knopf fuer Tastatur- und Screenreader-Bedienung
  namenlos.
* **Die Trefferflaeche bleibt fingergross.** Zwei Knoepfe nebeneinander
  in einer engen Kopfzeile sind genau der Fall, in dem Ziele auf dem
  Handy zu klein geraten.
* **Die Erklaerung wandert, sie verschwindet nicht.** Ein Klick auf das
  ⓘ klappt sie auf, und der einmal gewaehlte Zustand bleibt erhalten.

### Was v1.7.35 umgeraeumt hat

Aus der Nutzerdurchsicht vom 07.09.2026, drei Umzuege:

* **"Was hat sich getan"** ist kein eigener Block mehr. Was seit deinem
  letzten Besuch dazugekommen ist, steht als Marke **an der Zeile** in
  "Offen". Ein eigener Block nahm viel Platz fuer wenig Inhalt — und
  wer wissen will, was neu ist, will es dort sehen, wo die Aufgabe
  steht. Als "letzter Besuch" zaehlt erst eine Pause von vier Stunden,
  sonst waere nach jedem Seitenwechsel nichts mehr neu.
* **E-Mails** stehen jetzt bei den [Dokumenten](Tab-Dokumente),
  **"Was PBP gelernt hat"** bei den Statistiken. Beides ist zum
  Nachschlagen da, nicht zum Handeln — auf dem Dashboard war es eine
  Karte ohne Funktion.
* **Top-Stellen** ruecken nach unten und stehen dafuer zweispaltig.

## Was das Dashboard zeigt — und was nicht

Seit v1.7.31 gilt eine Regel, die vorher nur Gewohnheit war (#984):

> **Eine Information hat einen Ort.** Eine Dashboard-Zeile besteht aus
> Titel, Datum oder Zahl und Herkunft. Ein erklaerender Satz steht nur
> dort, wo er etwas sagt, das im Titel nicht steht.

Der Anlass: ein externer Design-Review fand dieselbe Lage dreimal auf
einem Bildschirm, in drei Zaehlweisen — eine rote Karte "2 Aufgaben
ueberfaellig", darunter "Es gibt ueberfaellige Nachfassaktionen",
darunter "Bei 2 Bewerbung(en) solltest du nachhaken". Fachlich sind
das zwei verschiedene Toepfe. Fuer dich ist es eine Frage.

**Einen Schalter zum Ausblenden von Hilfetexten gibt es nicht**, und es
wird auch keiner gebaut. Zeilen, die einen braeuchten, gehoeren
stattdessen weg. Was bleiben darf, hat sein eigenes Wegklicken: die
Onboarding-Hints ([#652](https://github.com/MadGapun/PBP/issues/652))
und der Tagesimpuls.

## Offen (v1.7.31, #976/#982/#983)

Der erste Block. Alles, was du tun oder wahrnehmen musst, in EINER
Liste — gruppiert nach **ueberfaellig**, **heute**, **diese Woche**:

- **Aufgaben** aus dem Bewerbungs-Detail (Todos mit Faelligkeit)
- **Nachfassungen**, die anstehen
- **Termine** der naechsten sieben Tage, mit Uhrzeit
- **Vorbereitungszeilen** zu Gespraechsterminen

An jeder Zeile steht die **Herkunft**. Das ist der Punkt: es ersetzt
die frueheren getrennten Bloecke „Anstehende Termine" und „Offene
Erinnerungen", ohne sie zu vermischen. Eine Nachfassung traegt nie eine
Uhrzeit — sie ist eine Erinnerung, kein Termin
([#700](https://github.com/MadGapun/PBP/issues/700)).

Aufgaben und Nachfassungen hakst du direkt in der Zeile ab. Ein Klick
auf den Titel springt zur Aufgabe, zum Kalender oder in die
Interview-Anleitung. Seit 1.8 (#1171) führt eine Aufgabe oder
Nachfassung, die zu einer Bewerbung gehört, **direkt in deren Timeline**
(Ansprechpartner, Stelle, Lebenslauf, Verlauf) statt nur auf die
Aufgabenliste. Eine Aufgabe ohne Bewerbung bleibt in der Aufgabenliste.
Auch eine **Top-Stelle** öffnet beim Klick ihre Details, statt nur in der
Stellenliste zu blättern.

**Rot ist nur das Überfällige** (1.8, #1174). Die Karte selbst bleibt ruhig,
auch wenn etwas überfällig ist. Rot sind die Überschrift „Überfällig“ und das
Datum der Zeilen darunter; „Heute“ und „Diese Woche“ sehen normal aus. (In der Stable-Linie bis
1.7.157 färbt eine einzige überfällige Zeile die ganze Karte rot.)

**Dieselbe Quelle wie der Aufgaben-Tab.** Der Block liest
`aufgaben_uebersicht` — was du hier siehst, siehst du dort auch, und
Claude sieht es ebenfalls. Was weiter als sieben Tage weg ist, steht
im [Aufgaben-Tab](Tab-Aufgaben) und im Kalender; der Knopf oben rechts
sagt, wie viel das ist.

**Ist nichts offen**, steht dort eine Zeile: *Nichts offen*. Kein
leerer Rahmen, keine Erklaerung.

**Neu seit deinem letzten Besuch** (v1.7.35, #985): Zeilen, die seit
deinem letzten Besuch dazugekommen sind, tragen eine Marke. Damit ist
der frueher eigenstaendige Block "Was hat sich getan" ueberfluessig
geworden. Als Besuch zaehlt erst eine Pause von vier Stunden — sonst
waere nach jedem Seitenwechsel nichts mehr neu.

## Stellen zu prüfen (1.8, #1187)

Nach einem Suchlauf — vor allem nach einem Lauf über die Browser-Quellen —
ist der nächste Schritt in PBP, nicht im Chat. Die Karte unter „Offen“
nennt, was auf dich wartet:

- **N neue Stellen warten auf dein Urteil** (Stellen der letzten 14 Tage,
  dahinter in Klammern alle ungeprüften). *Stellen prüfen* öffnet die
  Liste mit dem Filter „Prüfstand: nur ungeprüfte“. Dieselbe Regel wie
  der Filter: ohne laufende Bewerbungen, ohne Firmen auf der Blacklist,
  ohne Stellen, die schon beurteilt oder angesehen wurden.
- **N Stellen hat Claude nach dem Lesen aussortiert — stimmt das?**
  *Ansehen* klappt die neuesten Einträge auf, je Zeile mit Titel, Firma
  und Grund und einem Knopf *Zurückholen*. Die Stelle ist danach wieder
  aktiv und wartet auf dein Urteil. *In der Liste öffnen* zeigt alle unter
  Stellen › Aussortiert (Herkunft „von Claude gelesen und aussortiert“).

Wartet nichts, gibt es die Karte nicht.

## Naechster sinnvoller Schritt (Workspace-Card)

Ein Status-Badge, eine Aussage, ein Knopf. Beispiele:

- **Profil vervollstaendigen** — wenn Pflichtfelder fehlen
- **Quellen aktivieren** — wenn die Jobsuche noch nicht startbereit ist
- **Jobsuche erneuern** — wenn die letzte Suche zu lange her ist
- **Jetzt bewerben** — wenn passende Stellen da sind, aber keine Bewerbung
- **Nachfassen** — wenn Nachfassungen ueberfaellig sind
- **Alles bereit** — wenn nichts Konkretes ansteht

Die Karte **zaehlt nicht**, was im Block „Offen" schon steht. Sie sagt,
worauf es als Naechstes ankommt, und bietet den Weg dorthin an.

**Profil-Fortschritt erscheint hier nur, solange er etwas zu tun gibt**
(#974): in den Onboarding-Stufen, oder wenn das Profil unvollstaendig
ist. Bei 100 Prozent und Status „Nachfassen" hat die Zahl mit der
Aufgabe nichts zu tun und steht deshalb nicht da. Ihr Ort ist der
[Profil-Tab](Tab-Profil).

## Empfehlungen

Unter der Karte stehen bis zu drei Vorschlaege mit Aktion-Knopf. Sie
sind **nicht nummeriert**. Bis v1.7.30 trug jeder Vorschlag ein festes
Etikett „Prioritaet 1-3" je Aufgabentyp — fehlte der Typ, begann die
Liste sichtbar bei 2 und du hast nach einer 1 gesucht, die es nicht
gab. Die Reihenfolge sagt bereits, was zuerst kommt.

## AdaptiveHintBanner (#594)

Kontextueller Banner. Das Lern-System merkt sich Muster aus deinem
Verhalten — wenn du dreimal hintereinander manuell aussortiert hast,
wird `stellen_auto_aussortieren` empfohlen. Mehr im
[Lern-System](Lern-System).

## Kennzahlen

Kachel-Reihe mit den wichtigsten Zahlen. Jede Kachel nennt einen Wert
einmal und mischt keine Entitaeten: Bewerbungen stehen in der
Bewerbungs-Kachel, Stellen in der Stellen-Kachel.

## Tagesimpuls

Ein Satz pro Tag, deterministisch aus deiner Lage gewaehlt und ueber
den Tag stabil. Abschaltbar.

**Der Impuls kennt die Lage** (v1.7.31, #977). Die Reihenfolge, in der
er entscheidet:

1. Ist etwas ueberfaellig oder faellig? Dann kein Ruhe-Satz — auch
   nicht am Wochenende.
2. Ist Wochenende und nichts offen? Dann darf es stiller sein.
3. Sonst nach Lage: erste Schritte, Profil, Quellen, frische Suche,
   Stellen ohne Bewerbung.

Vorher gewann das Wochenende immer. Am Samstag stand oben „2 Aufgaben
ueberfaellig" und unten „Heute darf es stiller sein" — auf demselben
Bildschirm.

## Recap-Card

Wochen-Rueckblick: wie viele Stellen geprueft, wie viele Bewerbungen
geschrieben, welche Antworten kamen. Rollend ueber sieben Tage.

Seit v1.7.35 **standardmaessig aus** — ueber das Zahnrad
"Dashboard anpassen" einzuschalten.

## Mit Claude (Schnellzugriff)

Karten mit vorbereiteten Prompts. Ein Klick kopiert den Prompt in die
Zwischenablage — danach in Claude Desktop einfuegen und absenden.

**Du bestimmst, welche Karten hier stehen** (seit v1.7.33). Das
Zahnrad-Symbol oben rechts oeffnet den ganzen Katalog mit Haken je Eintrag, nach
Kategorie gruppiert. Was du abwaehlst, verschwindet nur vom Dashboard —
in der Prompt-Liste unter Hilfe & Support bleibt es. „Voreinstellung"
stellt den Auslieferungszustand wieder her, und die Auswahl ueberlebt
Neustart und Update.

Ueber Claude geht es auch: `schnellzugriff_setzen()` zeigt den Katalog
mit der aktuellen Auswahl, `schnellzugriff_setzen(prompts='faq,willkommen')`
setzt sie, `prompts='standard'` stellt die Voreinstellung wieder her.

Zwei Eintraege koennen auf denselben Workflow zeigen: „Lebenslauf" und
„Anschreiben" fuehren beide auf **Bewerbungsunterlagen**, nur mit
festgelegtem Umfang. Im Standard steht der eine Eintrag, der nachfragt.

Der Link im Hilfetext oeffnet die vollstaendige Liste direkt. Bis
v1.7.32 stand dort nur ein Satz, der sie erwaehnte — und die Liste
zeigte 16 von 25 Prompts, obwohl sie sich „vollstaendig" nannte.

Unabhaengig davon kannst du jederzeit frei mit Claude reden:

> *„Top 5 neue Stellen"*
> *„Wochenrueckblick"*
> *„Was steht heute an?"*

Claude liest denselben Stand wie das Dashboard.
