# Stellen

![Stellen](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/03_stellen.png?v=181)

Der Stellen-Tab ist deine zentrale Uebersicht fuer alle gesammelten
Stellenangebote — importiert, bewertet und organisiert.

## Der Kopf der Liste (ab 1.8.0, #1171, #1170)

Die Liste beginnt mit **einer Zeile**: „8 aktive Stellen · Ø 14 Punkte“, daneben der eine Hinweis mit seinem Knopf und der Suchstand („Aktualisiert
heute“, „Jobsuche läuft (40 %)“, „Noch nie gesucht“). Ein Klick auf die Zeile klappt die vier Kennzahlen (aktive Stellen, Gehaltsdurchschnitt,
Gehaltsbandbreite, Durchschnitt Punkte) und die Erklärung auf; PBP merkt sich die Wahl je Liste. „Zuletzt aktualisiert“ steht in der Filterkarte.
Die erste Stelle samt ihren Knöpfen liegt bei 1366 × 768 und bei 1920 × 1080 **ohne Scrollen** im Bild. → [Wege durch PBP](Wege-durch-PBP)

Nennt keine Stelle ein Gehalt, steht in beiden Gehaltskacheln **„Keine Angabe“** — bis 1.8.0 stand auf dieser Seite „0 EUR“ bzw. „0 – 0 EUR“
(#1200 B1). Stellen-Seite und Dashboard rechnen die Kacheln mit derselben Funktion.

Die Karte „Diese Quellen laufen nur über den Browser“ steht nur noch, wenn du **Browser-Quellen gewählt** hast; die vier Kennzahlen stehen ab 1024 Pixeln in
einer Zeile.

Ab 1.8.13 ist diese Karte **eingeklappt**; ein Klick auf die Kopfzeile klappt sie auf, PBP merkt sich deine Wahl. Aufgeklappt steht bei
jeder Quelle **„Begriffe pflegen“**, darunter **„Suchbegriffe pflegen“** (öffnet die Einstellungen) und **„Suche pflegen mit Claude“** (kopiert
einen fertigen Auftrag für Claude). Nutzt eine Quelle keine eigenen Begriffe, steht dort nur, wie viele Begriffe aus deinen Suchkriterien sie bekommt.

## Eigene Ansichten und Regeln (ab 1.8.2)

Du kannst einen Filter mit Namen speichern, damit du ihn nicht jedes Mal neu zusammenstellst.

- **Ansicht:** zeigt nur die passenden Stellen, aussortiert wird nichts. Gespeicherte Ansichten wählst du oben in der Liste unter **„Ansicht“**. Zum Anlegen sag Claude zum Beispiel: „Speichere mir eine Ansicht ‚Nur Remote‘, die nur Stellen mit remote im Titel zeigt.“
- **Regel:** sortiert passende **neue** Stellen nach jeder Suche und nach jeder Übernahme aus dem Browser von selbst aus, mit dem Grund, den du wählst. Beim Anlegen wird noch nichts aussortiert. Du siehst erst, welche vorhandenen Stellen die Regel treffen würde.
- **Was eine Regel nie aussortiert:** Stellen, die du selbst zurückgeholt hast, Stellen mit einer gelesenen Bewertung („empfohlen“, „bedingt“) und Stellen, auf die du dich beworben hast.
- **Wo du Regeln findest:** unter **Einstellungen › Automatik › Eigene Regeln für neue Treffer**. Dort schaltest du sie an und aus, löschst sie oder wendest sie auf die vorhandenen Stellen an. Bevor etwas aussortiert wird, zeigt PBP, wie viele Stellen es trifft. Im Aussortier-Protokoll steht bei jeder Stelle, welche Regel sie aussortiert hat. Unter **Stellen › Aussortiert** holst du jede Stelle zurück.

Eine Regel ändern geht noch nicht. Lösch sie und leg sie neu an.

## Sprache der Anzeige (ab 1.8.2)

PBP erkennt, ob eine Anzeige deutsch, englisch, gemischt oder in einer anderen Sprache geschrieben ist. Oben in der Liste wählst du unter **„Sprache“**:

- **Ohne rein englische:** blendet rein englische Anzeigen aus und behält alle anderen, auch die ohne erkennbare Sprache.
- **Nur Deutsch**, **Nur Englisch** oder **Sprache unbekannt**.

Englische Anzeigen tragen ein kleines Abzeichen. Verlangt eine englische Anzeige Deutschkenntnisse, steht **„verlangt Deutsch“** dabei.

**Sprache unbekannt** heißt: Die Anzeige hat keinen oder nur einen sehr kurzen Text. Manche Portale liefern nur ein paar Zeilen. Solche Stellen trifft kein Sprachfilter und keine Regel. Sie werden also nie aussortiert, nur weil PBP die Sprache nicht erkennen konnte.

**Englische Anzeigen dauerhaft aussortieren:** unter **Einstellungen › Automatik** eine **„Neue Regel nach der Sprache der Anzeige“** anlegen. Passt keiner der Gründe, lege unter Einstellungen › Ablehnungsgründe einen eigenen an, zum Beispiel „englischsprachig“.

## Anstellungsform und Remote korrigieren (ab 1.8.2)

Steht bei einer Stelle die falsche Anstellungsform (Festanstellung statt Freelance) oder die falsche Remote-Angabe, öffne die Stelle und klick auf **„Bearbeiten“**. Dort wählst du **Anstellungsform**, **Umfang** und **Remote**.

- Die Anstellungsform bestimmt die Entfernungsgrenze und den Gehaltsvergleich. Für Freelance gilt zum Beispiel eine viel größere Entfernung als für eine Festanstellung.
- **„Remote“** hebt die Entfernungsgrenze auf.
- Was du von Hand einstellst, bleibt: Keine spätere Suche überschreibt es. Die Punkte werden sofort neu gerechnet.

Mit Claude geht das genauso: „Die Stelle ist ein Freelance-Projekt und voll remote, bitte korrigieren.“

## Deine Notizen zur Stelle (ab 1.8.3)

Öffne eine Stelle: unter **„Deine Notizen zur Stelle“** hältst du fest, was du dir zu ihr überlegst — eine Rechnung, offene Fragen, was dir ein
Bekannter über die Firma erzählt hat. Das geht auch, bevor du dich bewirbst.

- Jede Notiz zeigt, wann sie entstand und ob sie von dir oder von Claude stammt. Du kannst sie ändern und löschen.
- Claude kann auch selbst etwas notieren: „Notier an der Stelle, dass der Tagessatz verhandelbar ist.“
- Notizen gehören nicht zur Anzeige: Sie zählen nie in die Punkte, und wenn PBP den Anzeigentext neu lädt, bleiben sie stehen.
- Legst du aus der Stelle eine Bewerbung an, stehen die Notizen in deren Verlauf.

Hast du früher Notizen hinter eine Zeile „---“ in die Beschreibung geschrieben, zeigt die Stelle einen Hinweis mit dem Knopf
**„In die Notizen verschieben“**. Erst dein Klick verschiebt den Teil, vorher siehst du, was verschoben wird.

## Eine Farbe je Anstellungsform (ab 1.8.3)

Jede Anstellungsform hat überall dieselbe Farbe — auf der Stellenkarte, in den Details, auf der Bewerbungskarte:

| Farbe | Anstellungsform |
|---|---|
| Blau | Festanstellung |
| Grün | Freelance |
| Violett | Zeitarbeit |
| Orange | Praktikum |
| Gelb | Werkstudent |
| Braun | Ausbildung |
| Grau | unbekannt |

Auf jeder Karte steht die Form zusätzlich beim Namen, du musst dir die Farben also nicht merken. Stimmt die Form nicht, korrigierst du sie wie oben beschrieben.

## Entfernung: gleitend, Luftlinie vorn, Fahrstrecke nur mit Haken (v1.7.140, #1036, #1037, #1090)

- **Standort:** Ist kein eigener gesetzt, gilt der Wohnort aus dem
  Profil. Die Entfernungen ziehen nach, sobald er da ist. Der Hinweis
  „Standort fehlt“ kommt erst, wenn Stellen mit Ort eine Entfernung
  brauchen.
- **Nähe-Punkte gleitend bis zur Grenze:** je näher, desto mehr, bis zur
  Grenze der Anstellungsform. Leer heißt Vorgabe, **0 heißt nur am
  Wohnort oder remote** — die 0 bleibt 0. Profil und Filter nutzen
  dieselben Formen und dieselben Vorgaben.
- **Luftlinie ist die Hauptangabe.** Die echte Fahrstrecke gilt nur mit
  dem Haken **„Echte Fahrstrecke und Fahrzeit verwenden (nur Auto)“**
  und einem Routing-Schlüssel. Ohne Haken rechnet PBP überall mit der
  Luftlinie. Wer vor v1.7.140 schon einen Schlüssel hatte, bekam den
  Haken einmal gesetzt.

### Orte, die es mehrfach gibt (v1.7.159, #1235)

Heißt ein Ort in Deutschland mehrfach gleich („Rosengarten“, „Neustadt“, „Lichtenau“), **rät PBP nicht mehr**, welcher gemeint ist:

- **Keine Entfernung statt einer geratenen.** Liegt ein zweiter Ort desselben Namens mehr als 50 km entfernt und wiegt fast so viel, steht die Entfernung der Stelle auf „unbekannt“. `herkunft.entfernung` nennt den Grund und die Orte, die der Name meint. Frankfurt, Halle oder Offenbach haben einen klaren Spitzenreiter und bleiben aufgelöst.
- **PLZ oder Bundesland klären es.** Nennt die Anzeige direkt hinter dem Namen eine PLZ („74538 Rosengarten“) oder ein Bundesland („Rosengarten, Baden-Württemberg“), fragt PBP damit noch einmal: im Suchlauf, bei der Anlage von Hand, beim Nachladen des Anzeigentexts, bei „Ort ändern“ und bei der Reparatur der Karten. Fehlt die Angabe, trage die PLZ im Ort der Stelle ein (`stelle_bearbeiten`) oder setze die Entfernung von Hand.
- **Dein Wohnort kann mehrdeutig sein.** Dann nennt die Karte „Standort“ die Orte, die der Name meint, und den Ausweg: die PLZ davor.
- **Alte Zahlen werden geprüft.** Nach jeder Suche fragt PBP bis zu 40 Orte ohne PLZ neu; von dir gesetzte Entfernungen bleiben. Bis ein Ort an der Reihe war, steht an seinen Stellen noch die alte Zahl.

## Aussortieren und Bearbeiten wirken wie über Claude (v1.7.140, #1095)

Aussortieren im Dashboard zählt jetzt für die Statistik und den
Lerneffekt wie über Claude; eine bearbeitete Stelle wird neu berechnet.

## Anzeigentexte nach der Suche nachgeladen (v1.7.140, #1038)

Stellen ohne Anzeigentext bekommen ihn nach der Suche im Hintergrund,
höchstens 60 je Lauf und nur für Treffer, die den Filter passiert haben.

## Liste abgleichen mit Claude (v1.7.140, #1112)

Über der Stellenliste startet „Liste abgleichen“ den Prompt
`stellen_abgleich`: Claude geht die neuen Stellen gegen dein Profil
durch. `stellen_anzeigen(gefunden_seit=...)` begrenzt auf einen Zeitraum.

## Belegt, geschätzt, unbekannt (v1.7.140, #954)

Je Angabe einer Stelle hält PBP fest, ob sie belegt, geschätzt oder
unbekannt ist, mit Methode und Zeitpunkt. Ein geschätzter Wert wirkt so
nicht wie ein belegter.

## Eine Karte, eine Aussage (v1.7.134, G62)

Jede Stellenkarte sagt oben **eine** Sache: wie gut die Stelle fachlich
passt. Liegt eine gelesene Bewertung vor (Bewerten mit Claude), steht
die Bewertung da — „Empfohlen“, „Bedingt“, „Nicht empfohlen“, mit „⚠ überholt“,
wenn sich Profil oder Anzeige seither geändert haben; ein Klick zeigt die
Begründung. Sonst steht der fachliche Daumen aus deinem eigenen Bestand da.

Darunter steht **ein Grund** in Klartext, falls es einen gibt — etwa
„Ohne Beschreibung — noch nicht bewertet“, „Keiner deiner Pflichtbegriffe
kommt vor“ oder „Nicht angegeben: Entfernung, Gehalt“. Daneben der
Rahmen-Daumen (Ort, Gehalt, Arbeitsmodell). Entfernung, Arbeitsort,
Anstellungsform, Umfang und Befristung stehen als eine Textzeile unter
Firma und Ort — Angaben der Anzeige, keine Bewertung.

Kennung und Quelle stehen nicht mehr als Abzeichen auf der Karte, sondern
im Menü **„Für Claude kopieren“** (Symbol rechts oben): Kennung kopieren
oder Kennung mit Titel und Quelle — damit zeigst du Claude genau diese
Stelle.

### Punkte ansehen oder mit Claude bewerten (v1.7.140, #1113)

Zwei Knöpfe, ein Klick je Weg. Bis v1.7.139 lagen beide hinter „Genauer
prüfen“, und das Menü wurde von der nächsten Karte verdeckt.

| Knopf | Was passiert |
|---|---|
| **Punkte ansehen** | PBP rechnet die Punkte hier auf dem Rechner nach und zeigt, woher sie kommen („Woher die Punkte kommen“). |
| **Bewerten mit Claude** (bzw. **Neu bewerten mit Claude**) | Legt den Prompt für Claude bereit: Anzeige und Profil lesen, Bewertung an der Stelle speichern. |

Der Detail-Dialog der Stelle trägt dieselben zwei Knöpfe, der Dialog
„Woher die Punkte kommen“ den Claude-Weg in der Fußzeile. Das Menü „Für
Claude kopieren“ schließt per Klick daneben oder Escape.

### Suche und „Filter (n)“

Die Filterleiste zeigt nur noch die Suche, **„Filter (n)“** und die
Sortierung. n ist die Zahl der Filter, die gerade wirken. Beim Öffnen ist es nur
einer: „Beworbene ausblenden“ (eine Stelle mit laufender Bewerbung ist
keine offene Stelle). Rahmen- und Schwellenfilter sind seit v1.7.150 beim
Öffnen aus. Welche Filter wirken, steht in einem Satz neben den Ansichten;
ein Klick auf „Filter (n)“ klappt alle Einstellungen auf. Deine Auswahl
bleibt nach dem Neuladen erhalten (Suchtext und Ansicht nicht). Die
Seitengröße ist weg: die Liste lädt beim Scrollen nach.

Ein Wort je Sache: was ein Filter verbirgt, ist **ausgeblendet**; was du
mit „Passt nicht“ weggelegt hast, ist **aussortiert** (Ansicht
„Aussortiert“).

## Ein Status je Seite (v1.7.133, G63)

Oben auf dem Tab steht **ein** Status. Bis v1.7.132 standen darueber
zusaetzlich die Kopfleiste „Die Jobsuche ist noch nicht startbereit“ und
darunter „Auf Kurs — die Stellenliste ist arbeitsfaehig“ zugleich; die
Kopfleiste steht jetzt nur noch auf dem Dashboard. Ohne Profil sagt der
Tab **„Zuerst dein Profil“** und fuehrt zum Einstieg; ohne Stellen sagt
er „Noch keine Stellen“ statt „Auf Kurs“.

## Die erste Trefferliste (v1.7.132, C97)

Viele Quellen liefern zuerst nur eine Kurzfassung der Anzeige; der
Volltext kommt beim Nachladen. Nach einem Suchlauf steht deshalb im
Hinweis oben, wie viele der neuen Stellen noch **ohne Volltext** sind
(„Fertig — 44 neue Stellen, 32 ohne Volltext“). Der Stellen-Tab sagt
dasselbe: „32 von 44 ohne Volltext — PBP lädt ihn nach, die Bewertung
folgt“. Bis dahin sind die Punkte dieser Stellen aus dem Titel geraten.

Ein **geschätztes Gehalt** trägt auf der Karte „(geschätzt)“. Ein grauer
Daumen sagt, **warum** er ungeprüft ist, z. B. „Rahmen passt nicht
(ungeprüft: Entfernung unbekannt)“ oder „fachlich im Mittelfeld
(ungeprüft: ohne Anzeigentext)“.

Die Zahl auf der Karte heißt **Punkte** — siehe [Scoring](Scoring).

## Verwaltungsnummer

Jede Stelle hat eine **kurze Verwaltungsnummer** (z.B. `S-0042`), die du
per Klick in die Zwischenablage kopieren kannst. Wenn du mit Claude ueber
eine bestimmte Stelle sprechen willst, fuege einfach die ID ein — Claude
weiss dann sofort, welche Stelle gemeint ist.

## Split-View: Festanstellung / Freelance

Die Stellenliste ist in zwei Bereiche unterteilt:

- **Festanstellung** — Klassische Stellenangebote mit Arbeitsvertrag
- **Freelance** — Projektbasierte Auftraege und Freelance-Mandate

Beide Bereiche sind getrennt sortier- und filterbar.

## Bewertung und dein Urteil

PBP trennt zwei Dinge, die im Alltag leicht verschwimmen:

- **Bewertung** ist, was Claude über eine Stelle sagt: „Empfohlen“, „Bedingt“, „Nicht empfohlen“ oder „Nicht beurteilbar“, mit Begründung. Sie entsteht erst, wenn Anzeige und Profil gelesen wurden, und sie ist eine Einschätzung, keine Entscheidung.
- **Dein Urteil** ist die Entscheidung, die es nur einmal gibt: ob du dich bewirbst oder nicht. Darauf warten die Stellen auf dem Dashboard („N neue Stellen warten auf dein Urteil“).

Die Punkte (nächster Abschnitt) sind weder das eine noch das andere: Sie zeigen nur, wie gut eine Anzeige deine Suchbegriffe trifft.

## Punkte (Fachwert und Rahmen)

Was bedeutet die Zahl an jeder Stelle? Das sind ihre Punkte. Die Punkte zeigen, wie gut eine Anzeige deine Suchbegriffe trifft (Pflicht- und Wunschbegriffe, abzüglich Ausschlussbegriffe). Mehr ist besser. Sie sind keine Bewertung darüber, ob du passt — dein Lebenslauf geht nicht ein, und Ort, Gehalt und Arbeitsmodell stehen getrennt daneben. Es gibt keine Prozentangabe und keine feste Skala; wo ein Höchstwert erreichbar ist, steht er dabei. Ob eine Stelle zu dir passt, entsteht erst, wenn Anzeige und Profil gelesen und verglichen sind (die **Fit-Analyse**, siehe [Scoring](Scoring)).

**Der Gesamtscore ist KEIN Prozentwert** (korrigiert in v1.7.49,
#999). Er ist eine Punktsumme, und ihre Obergrenze folgt aus deinen
eigenen Suchkriterien — vor allem aus der Laenge der MUSS-Liste. Zwei
Menschen mit unterschiedlich langen Listen bekommen fuer gleich gut
passende Stellen ganz verschiedene Zahlen.

**Seit v1.7.117 (#1052) heisst die Zahl Fachwert** — sie misst die
Anzeige, nicht die Rahmenbedingungen. Entfernung, Remote-Anteil und
Gehalt stehen als eigener **Rahmenwert** daneben und werden nirgends
dazugerechnet. Auf der Karte stehen deshalb **zwei Daumen**: einer
fuers Fachliche, einer fuer den Rahmen, jeder mit einer Richtung und
einer Farbe (grau = die Angaben dahinter sind nicht belegt). Die ganze
Mechanik steht auf der Seite [Scoring](Scoring).

**Ein Fachwert hat eine Nachkommastelle** (v1.7.95, #1035) — und seit
v1.7.117 **keine Untergrenze 0** mehr: wer viele MINUS-Begriffe pflegt,
sieht negative Werte, und eine Stelle bei -8 soll nicht aussehen wie
eine bei 0. Ein **von Hand gesetzter** Wert hat keine Aufteilung; das
steht in der Scoring-Vorschau dabei. Bis v1.7.94 schnitt die
Neuberechnung die Nachkommastelle ab (aus 18,7 wurde 18) — wer seine
Scores damals neu berechnet hat, bekommt die Zehntel mit
`scores_neu_berechnen()` zurueck.

Die Fit-Analyse nennt deshalb **beides**: den erreichten Fachwert und
den mit deinen Kriterien fachlich erreichbaren Hoechstwert. Ein
Prozentwert wird daraus **nicht** gebildet (zurueckgezogen am
16.09.2026): es gibt weder Ober- noch Untergrenze. Die Einordnung in
*Empfohlen / Bedingt / Nicht empfohlen* kommt seit v1.7.61 ohnehin
nicht mehr aus der Zahl, sondern aus einer gelesenen Detailanalyse —
steht dort *Nicht beurteilbar*, hat niemand die Anzeige gegen dein
Profil gelesen.

**Der Filter "Rahmen passt nicht ausblenden"** steht in der Filterzeile.
Er blendet nur Stellen aus, deren Rahmenbedingungen BELEGT nicht passen —
zu weit entfernt, unter dem Gehaltsminimum, unerwuenschte Vertragsform.
Ungeprueftes bleibt stehen. Er nennt die Zahl der ausgeblendeten Stellen
und ist mit einem Klick an oder aus. **Seit v1.7.150 ist er beim Öffnen aus**
(vorher an; #1274) — wer ihn will, schaltet ihn ein, und die Einstellung
bleibt erhalten.

## Entfernung und Remote einstellen (v1.7.48, #1000)

**Entfernung** ist in PBP ein **Preis, kein Ausschluss**: eine weit
entfernte Stelle rutscht in der Liste nach unten, statt zu verschwinden.
So bleibt eine fachlich perfekte Stelle sichtbar, auch wenn sie 200 km
weg ist — die Entscheidung triffst du.

Gesetzt wird sie dauerhaft in den Suchkriterien, mit **einer Zahl**:

> *"Setz meine maximale Entfernung auf 30 Kilometer."*

Wer unterschiedliche Werte je Stellenart braucht (Festanstellung nah,
Freelance weit, weil ohnehin remote), sagt das — dann gilt die
genauere Angabe.

### Barrieren: wenn Kilometer nicht gleich Kilometer sind (v1.7.52, #965)

Wohnst du an einem Fluss ohne dichte Querungen, hinter einem
Gebirgskamm, auf einer Insel oder nahe einer Grenze, dann sind zwei
Stellen mit derselben Kilometerzahl **nicht gleich weit**. Eine Stelle
in 92 km jenseits der Barriere ist im Alltag unzuverlaessiger
erreichbar als eine in 92 km diesseits — und zwar nicht um einen
festen Aufschlag, sondern mit einer Streuung, die den Arbeitsweg
unplanbar macht.

Sag Claude einfach, was dich das kostet:

> *"Alles suedlich der Elbe kostet mich 60 Kilometer extra."*

PBP rechnet fuer Ziele in dieser Richtung dann mit dem Aufschlag. Du
kannst mehrere Barrieren festlegen; liegt ein Ziel suedwestlich,
greifen die Regeln fuer Sueden und Westen zusammen.

**Der Aufschlag veraendert die angezeigte Entfernung nicht.** Er wirkt
nur darauf, wie teuer diese Kilometer in der Bewertung sind. In der
Scoring-Vorschau steht die Regel als eigene Zeile — du siehst die
Annahme, statt sie zu erraten.

### Fahrstrecke und Fahrzeit statt Luftlinie (v1.7.94, #950)

Ohne weitere Einrichtung rechnet PBP mit der **Luftlinie** und sagt das
auch: *"271,5 km Luftlinie (~380 km Fahrstrecke, geschaetzt)"*. Die
Schaetzung ist eine Faustregel — je nach Streckenfuehrung liegt der
wirkliche Weg deutlich darueber.

Genauer geht es mit einem **kostenlosen Schluessel von
OpenRouteService**. Dann steht an jeder Stelle die echte Route:

> *"390 km Fahrstrecke, 3 Std 55 Min (271,5 km Luftlinie)"*

Und nicht nur in der Anzeige: **Score, Scoring-Regler, Fit-Analyse und
Auto-Aussortierung rechnen dann mit der Fahrstrecke.** Die Luftlinie
bleibt daneben gespeichert.

**Einrichten:**

1. Registrieren auf [openrouteservice.org](https://openrouteservice.org/dev/#/signup)
   und dort einen Schluessel ("Token") erzeugen.
2. Im Dashboard unter [Einstellungen → Quellen](Tab-Einstellungen)
   bei **Fahrstrecke und Fahrzeit** einfuegen und "Speichern & testen"
   klicken. PBP speichert ihn nur, wenn die Probeanfrage gelingt, und
   zeigt ihn danach nie wieder an.
3. Neue Stellen bekommen die Fahrstrecke beim naechsten Suchlauf. Fuer
   vorhandene sag Claude: *"Zieh die Fahrstrecken fuer meine Stellen
   nach"* (`fahrstrecken_verwalten`), danach *"Berechne die Scores
   neu"*.

**Was an den Dienst geht:** nur Koordinaten — dein Wohnort und die Orte
der Stellen. Keine Namen, keine Firmen, keine Anzeigentexte.

**Kontingent:** Routen werden je Ortspaar zwischengespeichert, die
meisten Suchlaeufe brauchen deshalb keine einzige Anfrage. Ein
Tageszaehler hoert vor dem Freikontingent auf; was an dem Tag nicht
mehr passt, behaelt die Luftlinie und kommt beim naechsten Lauf dran.

**Remote** ist kein eigener Schalter. "Remote" gehoert als Eintrag in
die **Regionen**-Liste, und wie stark es zaehlt, steht in der
Gewichtung. Einen harten "nur Remote"-Filter gibt es bewusst nicht:
sehr viele Anzeigen sagen zum Arbeitsmodell gar nichts, und ein solcher
Filter wuerde vor allem **Unbekanntes** wegwerfen statt Unpassendes.

> **Bis v1.7.47** nahm die Jobsuche zusaetzlich einen Entfernungswert
> und einen "nur Remote"-Schalter entgegen — **und las beides nie.**
> Beide sind entfallen. Falls in deinen Kriterien noch ein
> Entfernungswert steht, gegen den nicht gerechnet wird, sagt PBP das
> jetzt beim Anzeigen der Suchkriterien.

## Was die Liste verbirgt, sagt sie (v1.7.62, #1008)

Bis v1.7.61 konnte die Stellenliste weniger Eintraege zeigen als der
Sidebar-Zaehler nannte, ohne dass ein Grund dastand. Ein Nutzer sah
**8 im Zaehler und eine in der Liste**, lud mehrfach neu und hielt die
Anwendung fuer defekt. Sie war es nicht — sie hat gefiltert.

Zwei Dinge sind daraus geworden:

* **Ueber der Liste steht, wie viele Eintraege verborgen sind**, welche
  Filter das bewirken und wie viele Stellen jeder allein verbirgt
  („Punkte ab 15 (2) · beworbene ausgeblendet (1)“) und ein Knopf
  **„Filter zurücksetzen"** daneben (seit v1.7.150, #1274).
* **Die Kennzahl-Karte benennt, was sie zeigt.** Steht dort die Zahl der
  angezeigten Stellen, heisst die Ueberschrift „Angezeigte Stellen" —
  nicht mehr „Aktive Stellen".

> **Zwei Schwellen, die oft verwechselt werden.**
> `min_score_schwelle` wirkt **waehrend der Suche**: ab welchem Score
> eine gefundene Stelle ueberhaupt gespeichert wird
> (`suchkriterien_setzen`). Der **Anzeige**-Filter heisst
> `schwellenwert/auto_ignore` und blendet gespeicherte Stellen in der
> Liste aus (`scoring_konfigurieren('setzen', 'schwellenwert',
> 'auto_ignore', N)`, 0 = aus). Bis v1.7.61 speiste versehentlich die
> erste den Anzeige-Filter — deshalb verschwanden Stellen, ohne dass
> jemand einen Filter gesetzt hatte.

Dasselbe gilt jetzt fuer `stellen_anzeigen`: liegen alle aktiven Stellen
unter der Anzeige-Schwelle, meldet das Werkzeug das samt Zahl — statt
"Keine Stellen gefunden. Starte eine Jobsuche", was die falsche Ursache
und den falschen naechsten Schritt nannte.

## Alle offenen Stellen sehen (v1.7.150, #1274)

Am 02.10.2026 zeigte der Tab zwei von vier aktiven Stellen, obwohl kein
Filter eingeschaltet war. Die beiden fehlenden hatten einen **negativen
Punktestand** (ein Abzug für Entfernung oder Gehalt, keine Bewertung über die
Passung), und eine eingebaute Untergrenze „Punkte ≥ 0“ verbarg sie, ohne
dass es jemand sagte. Dazu kamen: das Feld „Punkte ≥“ nahm keine negativen
Werte an, der Streifen nannte den wirksamen Filter nicht, „Filter
zurücksetzen“ schaltete Filter ein statt aus, der Filterzustand ging beim
Neuladen verloren, und Stellen mit Bewerbung zählten im Tab als aktiv.

Seit v1.7.150 gilt:

- **„Filter zurücksetzen“ zeigt alle offenen Stellen** — unabhängig von
  Punkten, Rahmen, Schwelle, Gehalt, Entfernung, Remote und Quelle.
  Ausgenommen sind nur Aussortierte (eigener Tab) und Stellen mit laufender
  Bewerbung. Beim Öffnen der Seite gilt derselbe Zustand.
- **Das Feld „Punkte ≥“** nimmt jede Zahl an, auch 0 und negative Werte.
  Leer heißt: keine Untergrenze.
- **Der Streifen nennt jeden wirksamen Filter mit der Zahl der Stellen, die
  er allein verbirgt.** Stellen, die mehrere Filter zugleich verbergen,
  stehen bei keinem einzelnen; der Streifen nennt sie als „durch mehrere
  Filter zugleich“, damit die Rechnung aufgeht.
- **Menü, Tab „Aktive (n)“ und die Zahl neben der Liste** zählen offene
  Stellen, also Stellen ohne laufende Bewerbung.
- **Deine Filter bleiben erhalten**, auch nach dem Neuladen und nach einem
  Neustart. Der Suchtext und die Ansicht (aktiv/aussortiert) werden nicht
  gemerkt, sonst würde ein vergessener Suchtext die Liste beim nächsten
  Öffnen unbemerkt verkürzen.
- **Die Top-Stellen auf dem Dashboard** behalten Rahmen- und Schwellenfilter;
  sie sind eine Auswahl der besten Treffer und nicht die Stellenliste.

### Eine Voreinstellung für das Öffnen (ab 1.8.0, #1274 Punkt 5)

Wer immer mit denselben Filtern beginnen will (zum Beispiel „Beworbene ausblenden“ an,
alles andere aus), stellt sie ein und klickt im Filterfeld auf **Als Voreinstellung
speichern**. Die Filter und die Sortierung, die jetzt gelten, merkt PBP auf dem Server
(je Profil, in jedem Browser).

- Die Voreinstellung gilt bei **jedem Öffnen von PBP** (Neuladen, Neustart) — nicht beim
  Wechsel zwischen den Seiten: wer innerhalb einer Sitzung einen Filter ändert und
  zurückkommt, findet seinen Zustand vor.
- **Ohne Voreinstellung** gilt wie bisher der zuletzt eingestellte Zustand.
- **„Filter zurücksetzen“ bleibt, was es war:** es zeigt alle offenen Stellen und ändert
  die Voreinstellung nicht. Der Knopf **Zur Voreinstellung** daneben führt zurück.
- **Voreinstellung aufheben** löscht sie; danach gilt beim Öffnen wieder der gemerkte
  Zustand.
- Der Suchtext und die Ansicht (aktiv/aussortiert) gehören nie zur Voreinstellung.

### Orte mit Zusatz („Hamburg (hybrid), remote möglich“)

Dieser Ort landete beim Kartendienst bei Mainz (410 statt 20 Kilometer) und
zog die beste Stelle des Tages mit dem Entfernungsabzug unter null.
Seit v1.7.150 wird der **Ortsname vor der Abfrage herausgelöst**; ein Text
ohne Ort („Remote möglich“, „Homeoffice möglich“, „Deutschland“) wird nie
gefragt — die Entfernung bleibt dann unbekannt statt erfunden. Bereits
gespeicherte Entfernungen mit solchem Zusatz rechnet PBP **nach jeder Suche**
neu (höchstens 40 Orte je Lauf; von Hand gesetzte Entfernungen bleiben;
eine Fahrstrecke zum falschen Ort wird verworfen; danach werden die Punkte
neu gerechnet). Findet der Kartendienst den Ort nicht oder ist er nicht
erreichbar, bleibt die gespeicherte Zahl stehen.

Ab 1.8.2 versteht PBP auch Angaben wie „Hamburg u.a.“, „Deutschland (remote)“ oder mehrere Orte nacheinander. Bei mehreren Orten zählt der nächste, und in der Liste steht dieselbe Zahl wie in der Bewertung. Ein Land allein ist keine Adresse, die Entfernung bleibt dann unbekannt. Liefert der Kartendienst einen Ort weit außerhalb von Deutschland, Österreich und der Schweiz, obwohl ein deutscher Ortsname gemeint ist, gilt die Entfernung ebenfalls als unbekannt statt als riesige Zahl.

## Filter und Sortierung gelten für den ganzen Bestand (v1.7.93, #1030, #1032)

Die Liste lädt ihre Stellen seitenweise (20, 50, 100 oder alle). Bis
v1.7.92 wirkten Filter und Sortierung nur auf die **geladenen** Stellen:
wer 1.174 aktive Stellen hatte und den Umfang „Vollzeit" wählte, sah eine
leere Liste — die 59 passenden Stellen standen erst ab Platz 24.

Seit v1.7.93 gilt:

- **Jeder Filter und jede Sortierung wirkt auf alle Stellen der Ansicht**,
  in „Aktive" wie in „Aussortiert". Die Seiten blättern im gefilterten
  und sortierten Ergebnis.
- **Die Zahl neben dem Suchfeld** nennt „Treffer / Stellen in der
  Ansicht" — über den ganzen Bestand, nicht über die geladene Seite.
- **Die Auswahllisten** (Quelle, Remote, Anstellungsform, Umfang) bieten
  alle Werte an, die in der Ansicht vorkommen.
- **„Nur mit Gehalt"** zeigt nur Stellen mit einer Gehaltsangabe aus der
  Anzeige. Geschätzte Gehälter zählen nicht mit.
- **Der Hinweis „Die Filterkombination ist strenger als nötig"** erscheint
  nur, wenn im ganzen Bestand nichts passt.
- **Die Liste lädt beim Scrollen von selbst nach.** Der Knopf „Mehr laden"
  bleibt, etwa für die Bedienung mit der Tastatur.

### Nach dem Datum sortieren

Die Sortierung bietet **„Neueste zuerst"** und **„Älteste zuerst"**.
Maßgeblich ist, wann PBP die Stelle **zum ersten Mal gefunden** hat —
nicht das Veröffentlichungsdatum. Das liefert nur die Bundesagentur, und
eine Mischung aus beidem würde eine heute gefundene Stelle hinter eine
von gestern stellen, nur weil die andere Quelle kein
Veröffentlichungsdatum kennt. Stellen ohne Datum stehen in beiden
Richtungen hinten.

Auf der Stellenkarte und im Detail-Dialog steht das Datum dabei:

```
Gefunden: 08.09.2026, 15:29 · Veröffentlicht: 01.09.2026
```

Ohne Veröffentlichungsdatum entfällt der zweite Teil — es gibt kein
Ersatzdatum.

### Die Rangfolge bleibt

Innerhalb jeder Sortierung gilt weiter, in dieser Reihenfolge:

1. angepinnte Stellen zuerst
2. Stellen mit Pflichttreffer vor Stellen ohne (#968)
3. Stellen mit Anzeigentext vor Stellen ohne, je nach Einstellung
   „Umgang mit Unbekanntem" (#989)
4. das gewählte Kriterium

### Aussortiert: zuletzt aussortiert zuerst

Wechselst du zu „Aussortiert", stellt sich die Sortierung auf **„Zuletzt
aussortiert"**. Bis v1.7.92 war das Protokoll zwar danach vorsortiert,
wurde anschließend aber noch einmal nach dem Score sortiert — die
Reihenfolge hielt nur bei gleichem Score.

## Aussortier-Protokoll (v1.7.64, #1010)

Der Reiter **„Aussortiert"** ist der Rueckholweg fuer einen
Verklicker. Zurueckholen ging schon immer; was fehlte, war das
**Wiederfinden**:

* **Zeitfenster** — heute, 7 Tage, 30 Tage, alle. Ueber 2.000 Eintraege
  ohne Einstieg sind ein Archiv.
* **Herkunft je Zeile** — *von mir* oder *Automatik*. Eine eigene Entscheidung
  sieht man anders an als eine der Automatik.
* **Zeitpunkt der Aussortierung**, und danach wird sortiert. Vorher lief
  die Sortierung ueber `updated_at` — die Spalte fasst jede
  Score-Neuberechnung an, und nach einem Suchlauf stand die eben
  weggeklickte Stelle nicht mehr oben.
* **„Rueckgaengig" im Toast**, solange er steht.

Ueber MCP: `aussortier_protokoll(zeitfenster, limit, herkunft)`.
Zurueckgeholt wird mit `stelle_reaktivieren(job_hash)`.

> **Aussortierungen von vor v1.7.64 tragen weder Zeitpunkt noch
> Herkunft.** Sie erscheinen nur unter „alle" und sagen dort, warum sie
> sich nicht einordnen lassen. `updated_at` als Zeitpunkt einzusetzen
> waere eine erfundene Angabe, und ohne Beleg heisst die Herkunft
> „unbekannt" — nicht „warst du".

## Handlung direkt in der Fit-Analyse (v1.7.64, #1009)

Der Fit-Dialog endete mit den Risiken und der Claude-Analyse, ohne
Handlungsmoeglichkeit — wer die Analyse gelesen hatte, musste den Dialog
schliessen und die Karte wiederfinden. Am Fuss stehen jetzt **„Passt
nicht"** (mit Grund-Auswahl), **„Bewerbung erfassen"** und
**„Anpinnen"**. Es sind dieselben Aktionen wie auf der Karte, nicht
nachgebaute.

## Sperren gehoert zum Aussortieren (v1.7.115, #1050)

„Zur Blacklist" steht nicht mehr auf der Stellenkarte. Eine Firma landet
fast immer **aus** einem „Passt nicht" heraus auf der Blacklist — und eine
Sperre betrifft die ganze Firma, stand aber gleichrangig neben dem
Aussortieren einer einzelnen Stelle.

Im Dialog *„Stelle aussortieren"* steht deshalb **„Firma zusätzlich
sperren"**. Der Klick oeffnet den Blacklist-Dialog; die gewaehlten
Ablehnungsgruende stehen dort als Vorschlag im Feld **„Begründung"** — ein
Eintrag ohne Begruendung laesst sich spaeter nicht mehr pruefen.
Gespeichert wird erst mit **„Blockieren"**, und erst dann wird die Stelle
auch mit den gewaehlten Gruenden aussortiert. Abbrechen aendert nichts.

Im Dialog *„Stellendetails"* bleibt der Blacklist-Knopf: dort steht kein
Aussortieren daneben.

## Der Mindest-Score-Regler kennt deinen Bestand (v1.7.74, #892)

Der Regler liess sich frueher nur bis **20** setzen. Gemessen am
echten Bestand liegt der hoechste Score bei **110** — er erreichte
also nicht einmal das oberste Zehntel und war praktisch wirkungslos.

Jetzt kommen Spanne, Mittelmarkierung und die drei Farbbereiche aus
der tatsaechlichen Verteilung:

| Farbe | Bereich | Bedeutung |
|---|---|---|
| gruen | bis zum Median | Hier geht nichts Relevantes verloren |
| gelb | Median bis oberstes Zehntel | Einzelne Stellen fallen weg, die nach dem Nachladen der Beschreibung hoeher laegen |
| rot | darueber | Hier werden systematisch gute Stellen aussortiert |

Unter dem Regler steht in Klartext, was die Einstellung bewirkt —
etwa *„Bei 35 bleiben 95 von 2.491 Stellen sichtbar."*

**Bei weniger als 20 Stellen** faellt der Regler auf den festen Bereich
0 bis 20 zurueck und sagt warum. Eine aus vier Werten errechnete
Empfehlung waere Scheingenauigkeit.

### Warum der Erst-Score gebraucht wird

Die Schwelle filtert beim **Speichern**, nicht in der Liste. Die Zahl,
gegen die sie wirkt, ist also der Score bei der Anlage — und viele
Scores wachsen erst, wenn die Beschreibung nachgeladen wird. Ein
belegter Fall: eine Stelle ging 0 -> 72 -> 75. Bei Schwelle 70 waere
sie im Zustand 0 unsichtbar gewesen und haette die Detailanalyse nie
erreicht.

`jobs.initial_score` haelt diesen Wert seit v1.7.74 fest. Fuer Stellen
aus der Zeit davor steht der aktuelle Wert drin, **gekennzeichnet als
rekonstruiert** — die Empfehlung sagt dazu, worauf sie beruht.

Ausserhalb der Oberflaeche: `score_verteilung_anzeigen()`.

## Minimum und Nennwert sind zwei verschiedene Zahlen (v1.7.73, #931)

Unter jedem Minimum-Satz steht jetzt ein zweites Feld: der **Nennwert**
fuers Gespraech.

| Feld | Zweck | wirkt im Scoring? |
|---|---|---|
| Min. Gehalt / Tagessatz / Stundensatz | Filterschwelle — ab hier ist eine Stelle interessant | **ja** |
| Wunsch-Gehalt / -Tagessatz / -Stundensatz | Was du sagst, wenn nach der Vorstellung gefragt wird | **nein** |

**Warum zwei Felder noetig sind:** in ein Feld gezwungen widersprechen
sich die beiden Zwecke. Traegst du das Minimum ein, hast du den Nennwert
nirgends stehen und bildest ihn im Gespraech neu — und von der genannten
Zahl wird nach unten verhandelt, nie nach oben. Traegst du den
Wunschwert ein, filtert die Suche zu scharf und wirft brauchbare Stellen
weg.

Der Nennwert ist eine **Vorbelegung, keine Festlegung**: beim Erfassen
einer Bewerbung schlaegt PBP den passenden vor (Jahresgehalt bei
Festanstellung, Tagessatz bei Freelance, Stundensatz bei Teilzeit und
Werkstudent) — und schreibt ihn NICHT ins Feld. Was du tatsaechlich
nennst, entscheidest du je Stelle.

Liegt der Nennwert unter deinem Minimum, sagt PBP das. Kein Block — es
kann Absicht sein, ist aber fast immer ein Vertipper.

## Gehalt aus der Anzeige

Nennt eine Anzeige ein Gehalt, liest PBP es aus dem Text und speichert es
als **belegt**. Belegte Gehaelter zaehlen im Score; geschaetzte nicht
(#1017).

**Was erkannt wird** — nur mit Waehrung oder Gehaltswort am Betrag, sonst
ist eine Zahl fast immer etwas anderes (Arbeitszeit, Telefonnummer):

| Schreibweise in der Anzeige | Ergebnis |
|---|---|
| „60.000 - 80.000 EUR brutto" | 60.000 bis 80.000 im Jahr |
| „Gehalt: 45.000 € bis 55.000 €" | 45.000 bis 55.000 im Jahr |
| „zwischen 45.000 und 55.000 EUR brutto" | 45.000 bis 55.000 im Jahr |
| „Monatsgehalt: 3.000 € bis 3.500 €" | 36.000 bis 42.000 im Jahr (mal zwoelf) |
| „Stundensatz 60 EUR/h" | 60 pro Stunde |

Eine **genannte Spanne** wird nie durch eine gerechnete ersetzt. Nur ein
einzelner Betrag bekommt eine Spanne von plus 10 Prozent.

**Ein Jahresbetrag ist nie ein Monatsgehalt** (v1.7.91, #1029). Steht
eine Jahresangabe am Betrag („Jahresgehalt", „im Jahr", „jaehrlich",
„p. a."), wird er nicht mal zwoelf gerechnet. Nennt die Anzeige den
Jahresbetrag ausdruecklich, gilt eine Untergrenze von 6.000 statt 20.000
— Teilzeit-Jahresgehaelter liegen oft darunter. Vorher wurde aus
„Jahresgehalt: 14.000 bis 15.600 EUR im Jahr" ein Gehalt von 168.000.

### Bestand nachziehen

Nach einem Update mit verbesserter Erkennung:

```
gehaelter_neu_auswerten()                # Vorschau: was sich aendern wuerde
gehaelter_neu_auswerten(dry_run=False)   # anwenden
```

Die Vorschau zeigt je Stelle eine eigene Kennung, damit du die Werte gegen
die Anzeige halten kannst, bevor etwas gespeichert wird.

### Ein falsches Gehalt korrigieren

Liest PBP ein Gehalt falsch, korrigierst du es von Hand mit
`gehalt_setzen` (v1.7.82, #1026). Ein von Hand gesetzter Wert bleibt bei
jedem weiteren Suchlauf und bei `gehaelter_neu_auswerten` stehen.

---

## Eine Stelle, mehrere Fundstellen (v1.7.72, #951)

Dieselbe Anzeige laeuft oft ueber mehrere Portale. Bisher entstand
dabei jedes Mal ein neuer Eintrag — im guenstigen Fall automatisch als
`duplikat` aussortiert, sonst als vermeintlicher Neufund, den man von
Hand wegklickte.

Jetzt haengt der wiederholte Fund am **Original**. Die Stellenkarte
sagt dann *"Auf 3 Portalen ausgeschrieben"* und nennt sie.

### Woran PBP dieselbe Stelle erkennt

Zwei Stufen, und der Unterschied ist wichtig:

| Stufe | Merkmal | Was passiert |
|---|---|---|
| **sicher** | identische Anzeigen-URL (ohne Tracking-Parameter) ODER gleiche Firma und gleicher Titel nach Normalisierung | Fundstelle wird am Original vermerkt |
| **Verdacht** | gleiche Firma, aehnlicher Titel | wird nur **markiert**, nichts wird zusammengefuehrt |

Die Titel-Normalisierung faengt die Varianten ab, die in der Praxis
vorkommen: `(m/w/d)`, `(all genders)`, `(gn)`, `Sr.` gegen `Senior`,
`und` gegen `and`, Gedankenstrich gegen Bindestrich.

**Warum der Verdacht nichts zusammenfuehrt:** zwei getrennte Eintraege
sind aergerlich, eine faelschlich verschmolzene Stelle ist schlimmer —
dabei verschwindet Information. Fuer den bestaetigten Fall gibt es
`stelle_mergen`.

### Kein Score-Bonus

Ein Mehrfachfund erhoeht den Score **nicht**. Eine breit gestreute
Stelle ist oft eine schwer besetzbare, nicht eine bessere: Streuung ist
nicht Passung. Die Zahl ist ein Hinweis, keine Bewertung.

### Altbestand ansehen

`stellen_dubletten_pruefen()` gruppiert den vorhandenen Bestand
nachtraeglich und **schreibt nichts**. Am echten Bestand gemessen:
89 Gruppen, 117 Zweitfunde, davon 32 Gruppen ueber mehrere Portale
hinweg.

## Pruefstand: was ist schon angesehen? (v1.7.71, #948)

Jede Stelle steht in genau einem von drei Zustaenden. Das Abzeichen an
der Karte sagt welchem — und ein Klick darauf fuehrt direkt zum
Ergebnis, ohne Umweg ueber die Detailansicht.

| Zustand | Was es heisst | Abzeichen |
|---|---|---|
| **Ungeprueft** | Noch nie vertieft angesehen | keins |
| **Angesehen** | Die Fit-Analyse lief, aber niemand hat eine Bewertung hinterlegt | „Angesehen" |
| **Beurteilt** | Eine gelesene Bewertung haengt an der Stelle | „Empfohlen" / „Bedingt" / „Nicht empfohlen" |

**„Angesehen" ist bewusst nicht „beurteilt".** Dass ein Werkzeug
gelaufen ist, sagt nichts darueber, ob jemand das Ergebnis gelesen und
entschieden hat. Beides gleich zu zaehlen waere dieselbe Verwechslung,
die #989 abgeschafft hat.

### „⚠ ueberholt" — der eigentlich wertvolle Zustand

Steht neben dem Abzeichen ein `⚠ überholt`, hat sich seit der Pruefung
ihre Grundlage geaendert. Der Tooltip nennt den Grund, zum Beispiel
*„Anzeigentext hat sich seither geändert"*.

Geprueft werden seit v1.7.112 **die drei Eingaben einer Pruefung**:

| Grundlage | Wann gilt sie als geaendert |
|---|---|
| **Profil** | Kompetenzen oder Stationen kamen dazu, oder das Profil wurde bearbeitet. Der Fingerabdruck ist bewusst grob — ein Hinweis, der bei jeder Kleinigkeit anschlaegt, wird ignoriert. |
| **Anzeigentext** | Der Text hat sich inhaltlich geaendert, etwa weil die volle Anzeige nachgeladen wurde. Reine Formatierung zaehlt nicht, ein weggebrochener Text ebenfalls nicht — die Bewertung hat gelesen, was damals dastand. |
| **Suchkriterien** | Suchbegriffe oder Rahmen wurden geaendert. Nicht mitgezaehlt werden Werte, die PBP selbst anreichert (etwa die Titel beworbener Stellen), und die Nennwerte fuers Gespraech. |

**Der Score gehoert nicht dazu.** Bis v1.7.111 wurde am Score geprueft —
und dabei der gespeicherte Wert ohne Scoring-Regler mit dem Wert der
Liste verglichen, in dem die Regler schon stecken. Bei jeder Stelle, an
der ein Regler greift, war eine Bewertung damit im Moment seiner Entstehung
„ueberholt" (#1051). Der Score ist nur ein Anhaltspunkt, und eine
Detailanalyse liest ihn nicht.

Bewertungen von vor v1.7.112 kennen nur ihren Profil-Stand und werden nur
daran gemessen.

### Filter „Pruefstand"

Ein Auswahlfeld mit vier Werten: *alle*, *nur ungeprüfte*, *nur
angesehene ohne Bewertung*, *nur beurteilte*. Vorgabe ist **alle** — ein
Filter, den niemand gesetzt hat, war der ganze Befund von #1008.

*Nur ungeprüfte* ist der Wert fuers Sichten: da weitermachen, wo man
aufgehoert hat. Bis v1.7.70 gab es nur die Gegenrichtung.

Ueber MCP: `stellen_anzeigen(nur_beurteilt=True)`. Wie jeder Filter, der
etwas unterdrueckt, nennt er die Zahl der ausgeblendeten Stellen und den
Weg zurueck.

### Der Einstieg zur vertieften Analyse

Seit v1.7.115 (#1050) steht **„Detailbewertung" direkt auf jeder
Stellenkarte**, zwischen „Fit-Analyse" und „Bewerbung erfassen". Liegt
schon ein Befund vor, heisst der Knopf **„Neu bewerten"** und nennt ihn
im Tooltip.

Im Fit-Dialog sitzt derselbe Einstieg in der **Fusszeile** („Detailbewertung
durch Claude anfordern"). Damit ist er ohne Scrollen da, bleibt beim
Scrollen stehen und verdeckt nichts. Vorher stand er am Ende eines langen
Dialogs — man musste an Score, Faktoren, Treffern, Risiken und Recherche
vorbeiscrollen, um den teuersten Schritt zu finden.

Beide Knoepfe kopieren **denselben Prompt**: Titel, Firma und Kennung der
Stelle, und die ausdrueckliche Anweisung, die Bewertung mit
`stelle_analyse_speichern` abzulegen. Bis v1.7.114 verlangte der Prompt im
Fit-Dialog das Speichern nicht — die Bewertung blieb dann im Chat, und die
Stelle stand weiter als *nicht beurteilt* in der Liste.

## Anstellungsform und Umfang (v1.7.84, #1023)

Eine Stelle hat **zwei** Merkmale, nicht eines. Die Anstellungsform sagt,
was fuer ein Vertrag es ist; der Umfang sagt, wie viel gearbeitet wird.
„Festanstellung in Teilzeit" ist der Normalfall — bis v1.7.83 gab es
dafuer nur ein Feld, der Adapter musste sich entscheiden, waehlte die
Vertragsart, und der Umfang fiel weg. Von 103 aktiven Stellen mit
„Teilzeit" im Titel waren **102 als `festanstellung` gespeichert und 0
als `teilzeit`**.

### Anstellungsform

`festanstellung` · `zeitarbeit` · `freelance` · `praktikum` ·
`werkstudent` · `ausbildung`

Das ist die Liste, die in den Suchkriterien unter `stellentypen` waehlbar
ist — und die **einzige** der beiden Dimensionen, die ueber aktiv oder
ausgeblendet entscheidet. Wer eine Form nicht gewaehlt hat, bekommt
passende Stellen unter *Aussortiert* mit dem Grund
`unpassendes_arbeitsmodell`.

`ausbildung` und `zeitarbeit` sind neu. `ausbildung` kam ueber die
Pflichtbegriffe herein und hatte keinen Weg hinaus — kein Stellentyp,
kein Kennzeichen, kein Regler. `zeitarbeit` wurde aus Stichwoertern im
Text **geraten**, obwohl die Bundesagentur-API mit
`istArbeitnehmerUeberlassung` ausdruecklich sagt, dass es eine ist.

### Umfang

`vollzeit` · `teilzeit` · `beides` · `unbekannt`

**„Vollzeit / Teilzeit" ist `beides`**, nicht eines von beiden. Das ist
keine Mehrdeutigkeit, sondern eine Zusage der Anzeige — ein Etikett mit
zwei Werten macht daraus eine Falschangabe, egal welches es waehlt. Im
Filter zaehlt `beides` deshalb fuer beide Richtungen: wer Teilzeit sucht,
sieht eine Anzeige, die auch Teilzeit anbietet.

Seit **v1.7.91** (#1031) gilt das auch mit einem Bindewort dazwischen:
„in Voll- oder Teilzeit", „Voll- und Teilzeit", „Voll- bzw. Teilzeit"
und „full- or part-time" sind `beides`. Vorher galten solche Stellen als
reine Teilzeitstellen und fielen aus dem Filter „Vollzeit" heraus.

> **Der Umfang sortiert nichts aus — mit Absicht.**
> Er steht bei 993 von 1.110 Stellen gar nicht da, ist oft verhandelbar,
> und ein Ausschluss darauf traefe vor allem die Stellen, bei denen die
> Angabe nur **fehlt**. Das ist dieselbe Linie wie bei Remote (#989) und
> bei der Entfernung (#910/#988): eine fehlende Information ist keine
> negative. Der Umfang ist ein Kennzeichen und ein Filter der Ansicht,
> kein Kriterium der Suche.

### Woher die Erkennung kommt

Nach Rangfolge:

1. **Strukturiertes Feld der Quelle.** jobspy liefert `job_type` (daraus
   kommen jetzt *beide* Dimensionen), die Bundesagentur-Detail-API
   `arbeitszeitVollzeit`, `arbeitszeitTeilzeit*`,
   `istArbeitnehmerUeberlassung` und `befristung`. Keines dieser Felder
   wurde vorher gelesen.
2. **Titel.** Starkes Signal: „Ausbildung zum…", „in Teilzeit",
   „(m/w/d) Vollzeit/Teilzeit".
3. **Beschreibung.** Nur eine Markierung. Sie aendert die Form **nie**
   und ergibt beim Umfang hoechstens `beides` — „Erfahrung durch
   Praktikum wuenschenswert" ist eine Anforderung, keine
   Praktikumsstelle.

### Befristet

Ein Kennzeichen am Vertrag, **keine** Anstellungsform und deshalb keine
Auswahloption. Es steht als Abzeichen an der Karte, damit man es sieht,
ohne die Anzeige zu oeffnen.

### Auf der Karte und in den Filtern

Beide Merkmale stehen als Abzeichen an der Stelle, und es gibt je einen
Filter, kombinierbar. `unbekannt` bekommt bewusst **kein** Abzeichen —
es stuende an fast jeder Stelle und waere damit Rauschen.

### Altbestand nachziehen

`stellen_merkmale_nachziehen()` traegt beide Merkmale an bestehenden
Stellen nach. **Vorschau ist die Vorgabe**; erst
`dry_run=False` schreibt. Der Lauf entscheidet dabei **nichts** ueber
aktiv oder ausgeblendet — er schafft nur die Grundlage, auf die die
eigene Auswahl danach angewandt werden kann.

Ein **erneuter Lauf korrigiert** auch Stellen, die schon einmal falsch
gespeichert wurden (v1.7.91, #1031). Bietet der Titel ausdruecklich
beides an, gewinnt `beides` gegen einen einzelnen gespeicherten Wert —
vorher las der Lauf seinen eigenen frueheren Wert als Angabe der Quelle
und bestaetigte ihn nur.

## Ein Filter ohne Treffer ist kein leerer Bestand (v1.7.147, #1146)

Bis v1.7.146 antwortete `stellen_anzeigen(quelle="StepStone")` bei einem
Bestand ohne diese Quelle mit „Keine Stellen gefunden. Starte eine
Jobsuche“ – der falsche nächste Schritt, denn es gibt Stellen, nur keine
für diesen Filter. Jetzt sagt PBP: „Keine Stelle für diesen Filter (…) –
ohne Filter gibt es N aktive Stellen“ und nennt die Quellen, die im Bestand
vorkommen. Gibt es wirklich keine Stelle, bleibt der Hinweis auf die
Jobsuche.

## Große Bestände bleiben schnell (v1.7.147, #1143)

Mit 1.200 Stellen und 100 Bewerbungen dauerte die Stellenliste (in Claude
und im Tab) fünf Sekunden und mehr, weil der Beworben-Bonus für jede Stelle
alle Bewerbungen samt Verlauf neu las. Jetzt wird die Menge der beworbenen
Stellen einmal gebildet: gemessen 0,3 Sekunden. Der Tab zählt die
Aussortierten, statt sie samt Anzeigentext zu laden, und der Takt des
Dashboards fragt den Zeitstempel der Stellen über einen Index. Lange
Arbeit (Modell-Download, Ortssuche, Ordner-Import, Nachladen von
Beschreibungen) läuft im Hintergrund-Thread und hält das Dashboard nicht
mehr an. Offen: der Modell-Download hat noch keine Fortschrittsanzeige
(#1154).

Mit vielen **aussortierten** Stellen wurde die Liste trotzdem mit jedem
Aussortieren etwas langsamer (2.000 Aussortierte zu je 8 KB Text: 2,9 statt
0,3 Sekunden). Die Ursache war nicht das Lesen der Anzeigentexte, wie
zuerst vermutet, sondern die Wiedergänger-Prüfung: sie normalisierte für
jede Stelle der Liste die Firma jeder aussortierten Stelle neu (2,4
Millionen Aufrufe). Seit v1.7.149 merkt sich jede Zeile ihre normalisierte
Firma, ein Index nach Firma ersetzt den Durchlauf, und die Aussortierten
werden ohne die langen Texte gelesen: gemessen 0,35 Sekunden, das Ergebnis
ist dasselbe.

## Filter „Nur ohne Beschreibung" + Refetch (v1.7.0-beta.44)

Wenn der Score unzuverlaessig ist weil eine Beschreibung fehlt oder zu
kurz ist, zeigt PBP das mit einem **Amber-Badge** „Score unsicher".
Der Filter **„Nur ohne Beschreibung"** zeigt diese Treffer isoliert.

Im Detail-Dialog gibt es drei Wege die Beschreibung nachzuladen:

1. **„Beschreibung jetzt nachladen"** — Backend macht eine HTTP-GET
   auf die Stellen-URL und parsed die Beschreibung raus
2. **Im Browser oeffnen + manuell kopieren** — Fallback wenn die Quelle
   eine Login-Wall hat
3. **Claude bitten** — `stellenbeschreibung_nachladen` als MCP-Tool

Im Hintergrund laeuft ausserdem ein **Auto-Engine-Step**, der bis zu 8
Stellen pro Lauf nachzieht (mit Backoff bei 3 Fehlversuchen pro URL).
Siehe [#622](https://github.com/MadGapun/PBP/issues/622).

### Der Mengenweg: `beschreibungen_nachladen_bestand` (v1.7.87, #1016)

Fuer einen ganzen Bestand ist der Einzelweg zu klein — 370 Stellen
waeren 370 Aufrufe. Dafuer gibt es:

```
beschreibungen_nachladen_bestand(umfang="fehlend",
                                 nur_zaehlen=True,
                                 max_stellen=25)
```

**`umfang` kennt drei Werte:**

| Wert | Was gemeint ist |
|---|---|
| `fehlend` (Vorgabe) | Die Stelle hat gar keinen brauchbaren Text (unter 50 Zeichen). Haeufigster Fall. |
| `gekappt` | Der Altbestand aus #952: exakt 2.000 Zeichen, bis v1.7.22 vom Adapter abgeschnitten. |
| `beide` | Beides in einem Lauf. |

Bis v1.7.86 gab es **nur** den zweiten Fall, und zwar als einzige
Auswahlregel. Eine Stelle ganz ohne Text hat `len 0` und fiel damit
durch das Raster — das Werkzeug meldete „nichts zu tun" fuer genau
den Bestand, wegen dem man es aufruft.

**Die Vorschau ist die Vorgabe.** `nur_zaehlen=True` meldet nur, wie
viele betroffen sind, und nennt beide Kategorien getrennt. Findet der
gewaehlte Umfang nichts, sagt die Antwort, was der **andere** faende —
eine Entwarnung, die nur fuer einen Teil gilt, muss sagen fuer
welchen.

**Der Lauf nennt vier Befunde** (aus #1014), nicht nur eine Zahl:

| Befund | Bedeutung | Folge |
|---|---|---|
| `gelesen` | Text da. | wird gespeichert |
| `weg` | 404/410 — die Anzeige existiert nicht mehr. | Stelle wird **aussortiert** (`veraltet_url`) |
| `geblockt` | 401/403/429 — Zugriff verweigert. | Stelle **bleibt stehen** |
| `lebt_unlesbar` | HTTP 200, aber kein Text. | Stelle bleibt stehen |

Der Unterschied zwischen `weg` und `geblockt` ist der Kern: eine
entfernte Anzeige beim naechsten Lauf erneut zu versuchen kostet einen
HTTP-Aufruf und aendert nichts. Ein 403 dagegen sagt etwas ueber
**diesen Moment**, nicht ueber die Anzeige — daraus eine Aussortierung
abzuleiten waere geraten.

`max_stellen` bleibt die Bremse: jede Stelle ist ein HTTP-Aufruf.

> **Nach einem Lauf `scores_neu_berechnen()`** — der Anforderungsteil
> steht meist am Ende der Anzeige und war bisher nicht Teil des
> Scores.

### Ueber Claude

> *„Wie viele Stellen haben gar keine Beschreibung?"*
> *„Lad die fehlenden Beschreibungen nach, hoechstens 30"*


## URL-Pflege bei Stellen mit fehlender oder veralteter URL (beta.71+, #645)

Manchmal speichert ein Scraper nur eine **Such-URL** statt einer
Detail-URL — erkennbar am ⚠️ **`is_search_url=1`-Flag** im Detail-Dialog
oder am `url_warnung`-Hinweis in `stellen_anzeigen`. Die Stelle ist
trotzdem nutzbar, aber `stellenbeschreibung_nachladen` kann mit so
einer URL nichts anfangen.

### Was Claude fuer dich macht

**URL nachpflegen:**

> *„Diese Stelle hat nur eine Such-URL. Such mir die Detail-URL und
>    pflege sie nach."*

Claude:
1. Sucht via WebSearch nach Firma + Titel
2. Setzt die gefundene URL mit `stelle_bearbeiten('<hash>', url='https://...')`
3. Triggert `stellenbeschreibung_nachladen` damit der Score neu
   berechnet wird

**Veraltete URLs aussortieren:**

> *„Pruefe alle aktiven Stellen-URLs und sortier die toten aus."*

Claude:
1. Geht durch alle 24 aktiven Stellen
2. HEAD-/GET-Check pro URL (inkl. Workday-API-Cross-Check fuer SPA-Sites)
3. Bei 404 / „Stelle vergeben"-Marker / Workday-API-404 → automatische
   Aussortierung als `dismiss_reason='veraltet_url'`

Mehr Details: [Stellen-Qualitaet](Stellen-Qualitaet).

### Bestand auf einen Schlag heilen (v1.7.9, #763)

Der Fix von damals wirkte nur auf **neue** Suchlaeufe — alte Stellen blieben
falsch markiert. Seit v1.7.9 gibt es dafuer ein eigenes Tool:

> *„Heile die URLs im Bestand."*

Claude ruft `stellen_urls_heilen()` — erst als **Vorschau**. Das Tool

- setzt `is_search_url` neu, in **beiden** Richtungen: eine nachtraeglich
  eingetragene echte Anzeigen-URL wird wieder freigegeben, sonst bliebe das
  Nachladen der Beschreibung dauerhaft blockiert
- traegt bei komplett leerer URL eine gezielte Such-URL nach und markiert sie
  ehrlich als Suchseite
- meldet Stellen, deren Quelle kein Such-Muster hat, als `nicht_heilbar` —
  statt sie still leer zu lassen

Passt die Vorschau, sagst du „anwenden" und Claude ruft es mit
`dry_run=False`. Ein zweiter Lauf findet nichts mehr.

**Was das Tool NICHT kann:** die echte Detail-URL zurueckholen. Die Portal-IDs
wurden beim Speichern nie mitgeschrieben — sie sind nicht rekonstruierbar. Was
bleibt, ist eine gute Trefferliste plus der ehrliche Hinweis darauf.

## Jede Stelle braucht einen Anker (v1.7.9, #766)

Eine Stelle ohne Weg zur Original-Ausschreibung ist wertlos: du kannst dich
nicht bewerben, den Text nicht nachladen und der Score bleibt unbelastbar.
Deshalb prueft PBP auf **drei Anker** — mindestens einer muss da sein:

| Anker | Woher |
|---|---|
| **Detail-URL** | Der Idealfall: direkter Link auf die Anzeige |
| **Dokument** | Die Anzeige als PDF, Screenshot oder Recruiter-Mail an der Bewerbung |
| **Ansprechpartner** | Name, E-Mail oder Telefon — bei Vermittlern mit unbekanntem Endkunden oft das Einzige, was es gibt |

Zwei Dinge zaehlen bewusst **nicht** als Anker:

- eine **Such-URL** — die fuehrt auf eine Trefferliste, nicht auf die Anzeige
- eine **lange Beschreibung**, die in Wahrheit eine Zusammenfassung ist. Genau
  das ist die Falle: eine Notiz liest sich wie eine Anzeige, aber Anschreiben
  und Lebenslauf wuerden dann gegen die Zusammenfassung optimiert statt gegen
  die echten Anforderungen.

### Was Claude fuer dich macht

Legt Claude eine Stelle ohne Anker an, kommt eine Warnung zurueck — die Stelle
wird trotzdem angelegt (deine Eingaben gehen nie verloren), aber der Zustand
wird benannt. In `stellen_anzeigen` sind solche Stellen markiert.

**Recruiter-Kontakt gleich mitgeben:**

> *„Leg die Stelle an — Ansprechpartner ist Frau Muster, m.muster@example.com."*

Claude ruft `stelle_manuell_anlegen(..., kontakt_name=..., kontakt_email=...)`.
Der Kontakt wird angelegt, mit der Stelle verknuepft und zaehlt als Anker.

**Ankerlose Stellen finden:**

> *„Welche Stellen kann ich gar nicht verfolgen?"*

`stellen_anzeigen()` weist sie mit `ohne_anker` aus und nennt die Gesamtzahl.

## Pin / Unpin

Besonders interessante Stellen kannst du **pinnen**. Gepinnte Stellen
erscheinen oben in der Liste und werden im Dashboard hervorgehoben.

## Quellen-Badges

Jede Stelle zeigt ein Badge mit der Herkunftsquelle (LinkedIn, StepStone,
Indeed, Manuell, Bundesagentur, ...). Volle Liste der 34 Quellen:
siehe [Jobportale](Jobportale).

## Fit-Analyse

Detaillierte Aufschluesselung pro Stelle: warum welcher Score, welche
Skills passen / fehlen, was du tun koenntest. Erreichbar als Button im
Detail-Dialog oder per Claude: *„Mach Fit-Analyse fuer S-0042"*.

## Bewerbungs-Wizard

Direkt aus der Stellenansicht startbar. Fuehrt durch:
1. Anschreiben generieren (Claude oder lokale AI)
2. Dokumente zuordnen (CV, Anschreiben, Zeugnisse)
3. Bewerbung anlegen + Status auf `beworben`

## Adaptive Hints (#594)

Pro Stellen-Liste lernt das System aus deinem Verhalten. Wenn du
auffaellig oft `falsches_fachgebiet` als Aussortier-Grund nutzt,
schlaegt Elwosa irgendwann **`stellen_auto_aussortieren mit Profil-Match`**
vor. Pattern-Analyse laeuft asynchron in der Auto-Engine.

## Duplikat-Erkennung (verfeinert #670, beta.87)

Beim Import prueft PBP ob eine aehnliche Stelle schon existiert.
Hauptsignal ist die **Titel-Aehnlichkeit**:

- Schwelle **0.5** bei gleicher/fehlender URL — fasst Reposts derselben
  Quelle zusammen.
- Schwelle **0.85** bei abweichender URL — zwei Portale duerfen dieselbe
  Stelle getrennt fuehren, solange die Titel nicht fast identisch sind.
- Das **Domain-Keyword** (z.B. „PLM") ist nur noch ein **Bonus**, kein
  alleiniger Ausloeser mehr — frueher wurden dadurch zu viele
  unterschiedliche Stellen faelschlich als Duplikat markiert.
- Zeitnaehe wirkt nur als Tiebreaker, nie allein.

Duplikate werden als `is_active=0` mit Verweis auf den Original-Hash
markiert, manuell mergebar mit `stelle_mergen`. Mit `force=true` beim
manuellen Anlegen umgehst du die Pruefung bewusst.

## Wiedergaenger-Erkenner (#671, beta.86)

Manche Stellen tauchen Wochen spaeter als „neu" wieder auf, obwohl du
sie schon mal abgelehnt hast — gleicher Arbeitgeber, leicht anderer
Titel. Der **Wiedergaenger-Erkenner** findet das **KI-frei** (reiner
DB-Abgleich, kein Ollama noetig):

- **Ebene 0 (deterministisch):** gleiche Firma (nach Normalisierung,
  „Konsumgueter Nord GmbH" = „konsumgueter nord") **und** Ueberschneidung der
  Titel-Domain-Tokens mit einer schon aussortierten Stelle.
- **Ebene 2 (Kontext):** `fit_analyse` weist auf einen Wiedergaenger
  hin, damit du nicht zweimal Arbeit reinsteckst.

Tool: `stelle_wiedergaenger_pruefen(job_hash, firma, titel,
schwellwert=2, auto_aussortieren=False)`. Mit `auto_aussortieren=True`
wird ein klarer Wiedergaenger gleich wieder aussortiert. (Ebene 1 mit
Ollama-Bewertung ist bewusst noch nicht aktiv — siehe Master-Plan.)

Ab 1.8.4 trägt eine so aussortierte Stelle den fachlichen Grund der früheren Stellen (etwa „Falsches Fachgebiet“) und die Notiz
„Wiedergänger-Prüfung“. Bis 1.8.3 stand dort „Sonstiges“; solche Stellen bekommen ihren Grund beim ersten Start von 1.8.4 zurück.

### Was als Beleg zählt (v1.7.159, #1234)

Aus Aussortierungen folgert PBP nur, was eine **Entscheidung über die Passung** ist. `bewerbung_erstellt` (du hast dich beworben), `bereits_beworben`, `duplikat` und `veraltet_url` zählen **nie** als Beleg - weder für den Wiedergänger-Erkenner noch für die Firmen-Historie noch für die Automatik. Vorher machten zwei Fassungen derselben früheren Bewerbung eine gelesene, empfohlene Stelle zu NICHT_EMPFOHLEN.

- **Ein k.o. entsteht nur aus einem fachlichen Grund** (falsches Fachgebiet, zu junior, zu senior, kein Hochschulabschluss, unpassendes Arbeitsmodell) und mindestens zwei Belegen - in der Stellenliste wie in der Analyse (dieselbe Funktion). Jedes andere Muster steht als Hinweis `wiedergaenger_hinweis` an der Stelle, nicht als Beleg.
- **Eine gelesene Bewertung bleibt neben dem k.o. sichtbar** (`empfehlung.gelesene_analyse`). Das k.o. schlägt es weiterhin.
- **„Head“, „Chief“, „Director“** sind Ebenen wie „Leiter“, kein Fachgebiet: zwei Head-of-Stellen derselben Firma sind keine Wiedergänger.
- Eine von der Automatik aussortierte Stelle mit dem Grund `auto:bewerbung_erstellt:wiedergaenger` steht im Aussortier-Protokoll und kommt mit `stelle_reaktivieren` zurück.

### Was nicht als Fachgebiet und nicht als Firma zählt (v1.7.92, #1028)

Die Automatik vergleicht Stellentitel über ihre **fachlichen Wörter**.
Wörter, die nichts über das Fach sagen, zählen dabei nicht:

- Präpositionen und Artikel: „für", „als", „zum", „zur", „den", „dem",
  „auf", „oder", „nach", „über" …
- reine Zahlen, etwa ein Datum wie „zum 01.10." („S4HANA" mit einer
  Ziffer im Wort bleibt ein Fachwort)
- Umfang und Einstieg: „Vollzeit", „Teilzeit", „Quereinsteiger"
- Rollenformen, auch geschlechtsneutral: „Sachbearbeitung",
  „Mitarbeitende", „Assistenz"

Bis v1.7.91 stand „für" nur in der Umschrift „fuer" in der Liste, echte
Titel tragen aber „für". So wurde „Sachbearbeitung für die Buchhaltung"
als Wiedergänger von „Elektroniker für Betriebstechnik" aussortiert —
gemeinsam war nur die Präposition.

**Firmen-Platzhalter sind keine Firma.** Fehlt der Firmenname, setzen
manche Quellen „Nicht angegeben" oder „Unbekannt" ein. Das behandelt
PBP jetzt wie einen fehlenden Namen. Vorher galten alle Stellen ohne
Firmenangabe quer über alle Quellen als **ein** Arbeitgeber — mit zwei
Folgen: sie wurden als „dieselbe Firma" aussortiert, oder sie wurden
beim Suchlauf gar nicht erst gespeichert. Auch `issue_text_pruefen`
meldet solche Platzhalter nicht mehr als Firmennamen.

**Bestand korrigieren:** `automatik_uebertragungen_pruefen()` zeigt
betroffene Stellen mit ihrem Befund — `nur_fuellwoerter`,
`firmen_platzhalter` oder `grund_nicht_uebertragbar` (#1020). Mit
`dry_run=False` holt der Lauf sie zurück. Zeigt die Notiz vier
gemeinsame Wörter, bleibt die Stelle aussortiert: dahinter kann ein
fünftes, echtes Fachwort gestanden haben.

> Stellen, die beim Suchlauf still verworfen wurden, hinterlassen keine
> Spur und lassen sich nicht zurückholen. Sie kommen beim nächsten
> Suchlauf wieder, sofern die Anzeige noch online ist.

### „Zu weit entfernt" gilt nur für denselben Ort (v1.7.99, #1036)

„Zu weit entfernt" ist eine Eigenschaft des **Ortes** einer Anzeige,
nicht der Firma und nicht des Titels. Bis v1.7.98 übertrug die Automatik
die Aussortierung trotzdem über Firma und Titelwörter: wurde die Stelle einer
Filialkette an entfernten Standorten aussortiert, verschwand dieselbe
Stelle auch am nahen Standort — beim Suchlauf sogar ohne jede Spur.

Jetzt gilt eine reine Entfernungs-Aussortierung nicht für eine Anzeige an einem
**anderen, bekannten** Ort. Verglichen wird über denselben Normalisierer
wie beim Geocoding, „Karlsruhe (Hybrid)" und „Karlsruhe" sind also
derselbe Ort.

- **Fehlt eine Ortsangabe**, bleibt es beim bisherigen Verhalten. Ein
  fehlender Ort ist nicht „anderswo" — dieselbe Regel wie bei einer
  fehlenden Entfernung (#1020).
- **Fachliche Gründe** („falsches Fachgebiet" und Co.) wandern weiter
  ortsunabhängig: sie sagen etwas über die Art der Stelle.
- Entfernungs-Aussortierungen anderer Orte zählen auch nicht mit, wenn die
  Automatik den häufigsten Grund bestimmt. Sonst könnten sie ein echte
  fachliche Aussortierung verdrängen.

## Stelle reaktivieren (#664, beta.82)

Versehentlich aussortiert? `stelle_reaktivieren('<hash>', grund='...')`
holt die Stelle zurueck (`is_active=1`) und protokolliert den Grund —
sauberer als ein roher DB-Eingriff (der die Lifecycle-Logik umgehen
wuerde).

> *„Ich hab S-0042 zu schnell aussortiert, hol sie zurueck."*

## Bewerten lassen, ohne das Fenster zu schließen (v1.8, #1171)

Du liest eine Stelle und lässt Claude sie bewerten („Bewerten“ legt die Anweisung für Claude in die Zwischenablage). Speichert Claude seine Bewertung,
erscheint es nach ein bis drei Sekunden **im offenen Fenster**: der Knopf wechselt zu „Neu bewerten“. Du musst das Fenster weder schließen noch neu
öffnen, die Leseposition bleibt, nichts flackert. Der nächste Schritt liegt im selben Fenster: **Bewerbung anlegen**; nach „Bewerbung speichern“
öffnet sich die neue Bewerbung gleich, mit den Knöpfen für Lebenslauf und Anschreiben.

Der Link aus dem Chat (`#stellen/<Kennung>`) öffnet die Stelle selbst, nicht nur die Liste.

## Mit Claude

> *„Welcher Score hat Stelle S-0042?"*
> *„Aktuelle Stellen mit Score > 70"*
> *„Nimm S-0042 in den Workshop"*
> *„stellenbeschreibung_nachladen fuer S-0042"*
> *„Ist S-0042 ein Wiedergaenger von etwas, das ich schon abgelehnt hab?"*
> *„Reaktiviere S-0042, ich war zu voreilig."*


## Bewerbung erfassen (v1.7.32, #981)

Der Knopf an der Stellenkarte legt eine Bewerbung an und fragt dabei
genau eine Sache: **wo stehst du?**

- **Ich will mich bewerben** (Vorgabe) — die Bewerbung steht auf
  „In Vorbereitung". Direkt danach bietet PBP an, die Anleitung fuer
  Lebenslauf und Anschreiben zu kopieren; Stelle, Firma und Bewerbung
  kommen darin schon vor, du musst sie Claude nicht noch einmal nennen.
- **Ich habe mich bereits beworben** — dann wird nach dem Datum gefragt.
  Erst ab hier entsteht eine automatische Nachfass-Erinnerung; bei
  „In Vorbereitung" waere sie zu frueh.

Bis v1.7.31 stand hier stattdessen eine Status-Auswahl mit dem Wert
**„Entwurf"**. Den kennt PBP nicht: die so angelegte Bewerbung tauchte
weder in der Statusverteilung noch in der Status-Journey auf und liess
sich ueber `bewerbung_status_aendern` nicht bewegen. Sie sah nicht
kaputt aus — sie war nur nirgends dabei.

**Falls du den Dialog schon benutzt hast:** `pbp_diagnose` listet
Bewerbungen mit unbekanntem Status auf, samt Firma und Stelle.
Automatisch korrigieren kann PBP sie nicht — welcher Status gemeint
war, weisst nur du.

## Ein Grund, eine Schreibweise (v1.7.77, #663)

Ablehnungsgruende koennen im Bestand ueber die Schreibweise gespalten
sein — und dann ist die Statistik es auch. Gemessen:

| Gruppe | Grund-Eintraege | in den Stellen gespeichert |
|---|---|---|
| Branche | `Falsche Branche` (50), `falsche_branche` (1) | `falsche branche` (49), `falsche_branche` (1) |
| System | `Falsches System` (50), `falsches_system` (5) | `falsches system` (50), `falsches_system` (5) |

**Label und gespeicherter Wert sind zwei verschiedene Zeichenketten.**
In den Stellen steht `falsches system` mit Leerzeichen — also weder wie
das eine noch wie das andere Label. Deshalb reicht
`ablehnungsgrund_umbenennen` hier nicht: es vergleicht gegen das alte
Label und liesse die fuenfzig Zeilen mit Leerzeichen stehen.

`ablehnungsgruende_vereinheitlichen()` gruppiert ueber einen
normalisierten Schluessel (Kleinschreibung; Leerzeichen, Unterstrich
und Bindestrich gelten gleich) und schreibt **beide Orte** um.

### Welche Schreibweise gewinnt

1. Die **Whitelist-Form**, wenn die Gruppe eine enthaelt. Jede andere
   Schreibweise wird von `stelle_bewerten` still auf `sonstiges`
   normalisiert und verfaelscht Statistik und Lerneffekt.
2. Sonst die **haeufigste** unter den gespeicherten Werten.

Die Wahl steht in der Vorschau, bevor etwas passiert, und laesst sich je
Gruppe ueberschreiben (`ziele={"falschessystem": "falsches_system"}`).

### Was NICHT zusammengefasst wird

* **Verschiedene Sachverhalte.** `falsches_fachgebiet` und
  `falsches_system` bleiben getrennt. Gruppiert wird ausschliesslich,
  was nach der Normalisierung identisch ist — Aehnlichkeit entscheidet
  nichts.
* **Tippfehler.** `Dublikat` gegen `duplikat` ist ein vertauschter
  Buchstabe, keine Schreibweise. Dafuer ist
  `ablehnungsgrund_umbenennen` da, wo ein Mensch das Ziel nennt.
* **Grossschreibung im Label.** Dass ein Grund `Veraltet` heisst und als
  `veraltet` gespeichert wird, ist die normale Ablage. Waere das ein
  Fall, wuerde der Lauf saemtliche Label kleinschreiben — also die
  Anzeige umbauen statt Daten aufraeumen.

## Die Detailanalyse liest die ganze Anzeige (v1.7.122, #1064)

`fit_analyse` ist seit v1.7.61 die Grundlage fuer eine gespeicherte
Bewertung an einer Stelle. Bis v1.7.121 lieferte sie den Anzeigentext nur
bis Zeichen 2.000 — mitten im Wort abgeschnitten, und in derselben
Antwort stand „Beschreibung vollstaendig".

Das ist teuer, weil Stellenanzeigen fast immer gleich aufgebaut sind:
Unternehmensvorstellung, Aufgaben, **Anforderungen**, Benefits. Der
Anforderungsteil steht hinten. Gemessen ueber den eigenen Bestand
beginnt er bei **29,5 %** der langen Anzeigen erst hinter der alten
Grenze. Die Bewertung entstand also oft ueber die Aufgaben statt ueber die
Anforderungen.

Seit v1.7.122:

* Der Text geht vollstaendig hinaus.
* Die Antwort sagt immer, wie lang er insgesamt ist und wie viel davon
  geliefert wurde (`beschreibung_ausgabe`).
* Passt ein Text wirklich nicht in eine Antwort — etwa eine Seite, die
  ihr komplettes Menue mitliefert —, steht das da, samt dem Weg zum Rest.
  Eine stille Kuerzung gibt es nicht mehr.

`beschreibung_unvollstaendig` meint weiterhin etwas anderes: dass schon
der GESPEICHERTE Text unvollstaendig ist, weil die Quelle ihn gekappt
hat. Zwei Fragen, zwei Felder.

## Eine Stelle, auf die du dich schon beworben hast (v1.7.122, #1065)

Legst du eine Stelle von Hand an, auf die du dich bereits beworben hast
und abgelehnt wurdest, bekommst du jetzt einen Hinweis: Bewerbungs-ID,
Status und Datum. **Die Stelle wird trotzdem angelegt** — eine
Neuausschreibung nach einer Absage kann eine zweite Chance sein, mit
neuen Ansprechpartnern oder geaenderten Anforderungen.

Eine ANDERE Stelle bei derselben Firma bleibt wie bisher ohne Hinweis.

## „Schon beworben?“ — der Hinweis an der Stelle (v1.7.143, #1126, #1117)

Bei jeder neuen Stelle fragst du dich zuerst: *Habe ich mich da schon
beworben?* PBP beantwortet das jetzt **direkt an der Stelle** — in der
Liste und im Detail, ohne dass du Claude fragen musst. Bis v1.7.142 kam
dieser Hinweis nur in der Antwort von Claude an; wer PBP nur im Dashboard
nutzte, sah ihn nie.

**Was du siehst:** ein Streifen unter den Abzeichen der Karte, mit dem
nächsten Schritt daneben: **Zur Bewerbung** öffnet sie.

| Streifen | Bedeutung | Was du tun solltest |
|---|---|---|
| **Schon beworben am 07.09.2026 — die Bewerbung läuft noch** (gelb) | Dieselbe Anzeige: die Adresse (URL) stimmt mit einer Bewerbung überein. | Nicht noch einmal bewerben. Bei der laufenden Bewerbung nachfassen. |
| **Schon beworben? Bewerbung vom 07.09.2026 — läuft noch** (gelb) | Firma und Titel passen zu einer laufenden Bewerbung, die Adresse ist eine andere — oft eine Kopie der Anzeige auf einem anderen Portal. | Kurz vergleichen. Ist es dieselbe Stelle: nicht noch einmal bewerben. |
| **Schon beworben am 12.05.2026 — Abgelehnt** (grau) | Auf diese Anzeige gab es eine Bewerbung, sie ist abgeschlossen. Im Detail steht der dokumentierte Absagegrund, wenn es einen gibt. | Eine Neuausschreibung kann eine zweite Chance sein — aber nur, wenn sich seit dem Grund etwas geändert hat. |
| **Schon beworben? Läuft über &lt;Vermittler&gt;** (gelb) | Eine laufende Bewerbung über einen Vermittler nennt diese Firma als Endkunden — oder, wenn sie nur in den Notizen vorkommt, steht dabei „ob es der Endkunde ist, bleibt offen“. | Prüfen, ob es dieselbe Stelle ist — sonst bewirbst du dich am Vermittler vorbei ein zweites Mal beim selben Arbeitgeber. |

**Woran PBP das erkennt:** zuerst an der Anzeigen-Adresse — gleiche Adresse
heißt dieselbe Anzeige, auch wenn Titel und Firmenschreibweise abweichen.
Dann an Firma und Titel; dabei stören Rechtsform, Landesgesellschaft und
Akzente im Firmennamen nicht („Société Beispiel“ und „Societe Beispiel
Deutschland GmbH“ sind dieselbe Firma). Eine Suchergebnisseite gilt nie
als Beleg, weil dort viele verschiedene Stellen dieselbe Adresse haben.
Beim Vermittler zählt das Feld **Endkunde** der Bewerbung — trage ihn dort
ein, wenn du dich über einen Vermittler beworben hast. Steht dort eine
Firma, gilt nur sie (seit v1.7.158, #1198): eine andere Firma im Notiztext
löst keine Warnung mehr aus. Ohne Eintrag sucht PBP in Firmenangabe und
Notizen und nennt einen Treffer dort eine Vermutung. Trägst du den
Endkunden nach, folgt die Warnung sofort.

**Was PBP nicht tut:** Es ändert nichts. Die Stelle bleibt in der Liste,
nichts wird aussortiert; der Hinweis ist eine Auskunft, keine Entscheidung.
Auch der Suchlauf sortiert eine Stelle, die einer früheren Bewerbung
entspricht, nicht automatisch aus — sie wird gezeigt und markiert.

**Von Hand angelegte Stellen:** Legst du eine Stelle an, deren Adresse zu
einer abgelehnten Bewerbung gehört, bekommst du denselben Hinweis samt
Bewerbungs-ID, Datum und Absagegrund. Bis v1.7.142 kam er nur bei ähnlichem
Titel und ähnlicher Firma — eine zeichengleiche Adresse blieb ohne Hinweis
(#1117).
