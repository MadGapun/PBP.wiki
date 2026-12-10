# Scoring — wie die Punktzahl entsteht

Jede gefundene Stelle bekommt eine Zahl. Sie sortiert die Liste, sonst
nichts: **der Score ist eine Einschaetzung der Passung, keine
Entscheidung.** Die trifft weiterhin ein Mensch.

Diese Seite erklaert, woraus die Zahl besteht — damit nachvollziehbar
ist, warum eine Stelle oben steht und eine andere nicht.

## Punkte: ein Wert, ein Name, eine Bedeutung

**Was die Punkte bedeuten** — derselbe Satz steht in jeder Antwort von
Claude, im Fit-Dialog und im Profil-Tab:

> Die Punkte zeigen, wie gut eine Anzeige deine Suchbegriffe trifft
> (Pflicht- und Wunschbegriffe, abzüglich Ausschlussbegriffe). Mehr ist
> besser. Sie sind keine Bewertung darüber, ob du passt — dein Lebenslauf
> geht nicht ein, und Ort, Gehalt und Arbeitsmodell stehen getrennt
> daneben. Es gibt keine Prozentangabe und keine feste Skala; wo ein
> Höchstwert erreichbar ist, steht er dabei.

**Welche Zahl wo steht.** Bis v1.7.131 trug dieselbe Stelle je nach Ort
eine andere Zahl: die Karte „Fachwert“ (samt Entfernungs-, Remote- und
Gehaltsreglern), die Timeline den gespeicherten Wert ohne Regler, der
Fit-Dialog einen frisch gerechneten „Gesamtscore“ mit Faktoren, die sich
nicht zu ihm addierten. Seit v1.7.132 zeigen **Stellenkarte,
Dashboard, Fit-Dialog, Bewerbungs-Timeline und `stellen_anzeigen`**
dieselben Punkte:

| Geht ein | Geht nicht ein |
|---|---|
| Pflicht-, Wunsch- und Ausschlussbegriffe | Entfernung, Remote-Anteil, Gehalt, Vertragsform (→ Rahmen-Daumen) |
| deine Regler für Begriffe (z. B. `keyword/...`, „Beworben-Bonus“) | deine Regler für Ort, Remote und Gehalt (→ nur die Reihenfolge) |

Der Fit-Dialog listet unter „Woraus sich die Punkte ergeben“ nur die
Faktoren, die sich genau zur Zahl addieren; Ort, Gehalt und
Arbeitsmodell stehen darunter getrennt. Weicht der gespeicherte Stand
ab (der Anzeigentext oder deine Suchbegriffe haben sich seit der letzten
Bewertung geändert), sagt der Dialog das und nennt beide Zahlen.

Mit einer Bewerbung greift der Regler „Beworben-Bonus“ — die Punkte
einer Stelle können deshalb nach dem Anlegen einer Bewerbung steigen.

## Zwei Zahlen, zwei Fragen

Seit v1.7.117 gibt es **keine** Gesamtzahl mehr. Was frueher "Score"
hiess, war die Summe aus zwei verschiedenen Fragen:

| | Frage | Woraus |
|---|---|---|
| **Fachwert** | Passt die Anzeige zu dem, was du suchst? | MUSS-, PLUS- und MINUS-Begriffe |
| **Rahmenwert** | Passen die Umstaende zu deinem Leben? | Entfernung, Gehalt, Vertragsform |

`score` ist ab jetzt der **Fachwert**. Der Rahmenwert steht daneben und
wird **nirgends** dazugerechnet — weder in der Anzeige noch in der
Datenbank.

**Warum.** Eine Stelle, die fachlich perfekt passt und 400 km entfernt
liegt, landete in der alten Summe bei 0 — und war dort von einer
fachfremden Anzeige nicht mehr zu unterscheiden. Zwei Gruende, eine
Zahl, und die Zahl verschweigt beide.

Der Fachwert wird deshalb auch **nicht mehr bei 0 gekappt**. Wer viele
MINUS-Begriffe pflegt, sieht negative Werte; das ist eine Aussage und
keine Fehlfunktion.

### Die beiden Daumen

An jeder Stelle stehen zwei Daumen — auf der Karte, im Detail-Dialog und
in der Liste im Chat. Jeder traegt **zwei** Angaben:

* **Richtung** (hoch / mittel / runter) — was die Daten sagen.
* **Farbe** (farbig / grau) — wie gut sie belegt sind.

Ein **grauer Daumen nach unten** heisst also: *sieht schlecht aus, aber
ungeprueft.* Das ist etwas anderes als "passt nicht", und deshalb sind es
zwei Kanaele und nicht einer.

**Der Fachdaumen misst an deinem eigenen Bestand.** Die Schwellen kommen
aus der Verteilung der Stellen, auf die du dich tatsaechlich beworben
hast:

* unter dem unteren Viertel mal 0,8 → **runter**
* ab dem oberen Viertel → **hoch**
* dazwischen → **mittel**

Unter zwanzig bewertbaren Bewerbungen bleibt er **grau** — mit weniger
traegt die Verteilung keine Schwelle, und eine Ersatzschwelle waere
geraten.

**Der Rahmendaumen ist regelbasiert.** Er zeigt nach unten, sobald ein
Ausschlusskriterium verletzt ist (zu weit weg, unter dem Minimum,
unerwuenschte Vertragsform), auf mittel zwischen Minimum und Wunsch, und
nach oben, wenn alles im Wunschbereich liegt. Fehlt eine Angabe oder ist
sie geschaetzt, wird er grau.

> **Was das in der Praxis heisst:** in einem gewachsenen Bestand ist der
> Rahmendaumen zunaechst meistens grau — Entfernungen sind nicht
> geocodet, Gehaelter nur geschaetzt. Er wird genau in dem Mass
> aussagekraeftiger, in dem diese Angaben belegt sind.

### Der Filter "Rahmen passt nicht ausblenden"

Im Stellen-Tab, **Vorgabe eingeschaltet**. Er blendet nur aus, was
**belegt** nicht passt; ungeprueft bleibt sichtbar. Er nennt die Zahl der
ausgeblendeten Stellen und ist mit einem Klick aus.

Der Rahmen ist damit ein **Indikator und ein Filter in deiner Hand** —
kein Tor, das still aussortiert. Nichts wird automatisch weggeklickt,
nichts ans Listenende sortiert.

### Das fachlich Erreichbare

Im Detail-Dialog steht, wie viele Punkte deine Kriterien ueberhaupt
hergeben. Bewusst als **Zahl, nicht als Prozentwert**: es gibt weder
eine Ober- noch eine Untergrenze, und je nach gepflegten MINUS-Begriffen
kann die beste Stelle im Minus liegen.

### Deine alte Schwelle meint jetzt etwas anderes

Eine Score-Schwelle, die vor v1.7.117 gesetzt wurde, galt fuer die
Summe. Sie filtert jetzt gegen den Fachwert allein, also schaerfer —
ohne dass jemand sie angefasst hat. PBP sagt das im Stellen-Tab und in
`scoring_konfigurieren('anzeigen')`, und `kalibrierung_backtest()`
schlaegt einen neuen Wert vor: aus deiner eigenen Bewerbungshistorie,
nicht aus einer Umrechnungsformel. Sobald du die Schwelle setzt — oder
sie bewusst laesst — schweigt der Hinweis.

### Die Schwelle vergleicht den Fachwert

Die Listen-Schwelle blendet nur aus, was **fachlich** darunter liegt.
Entfernung, Remote-Anteil und Gehalt verbergen keine Stelle — sie stehen
im Rahmendaumen und wirken auf die Reihenfolge. Die Schwelle kommt aus
der gewaehlten Stufe (sonst aus der Zahl), gilt im Stellen-Tab ebenso
wie ueber Claude, und ein Wert unter 0 bleibt unter 0. Im Stellen-Tab
schaltet "Unter Schwelle ausblenden" sie mit einem Klick ab; ueber
Claude liefert `stellen_anzeigen(ohne_schwelle=True)` alle Stellen.

**Mehrere Standorte.** Nennt eine Anzeige "Standorte: ... oder <Ort im
Umkreis>" (auch Einsatzort, Arbeitsort, Dienstort, Niederlassung,
"hybrid von"), rechnet PBP mit dem naechstgelegenen und nennt ihn.
Koordinaten kommen aus Orten, die PBP im Bestand schon kennt — ein
unbekannter Ort zaehlt nicht, weil ein Score nie an einer Netzabfrage
haengen darf.

## Eine Anforderung zaehlt einmal

Der Fachscore ist eine Summe ueber getroffene MUSS-Begriffe — und in
einer gepflegten Liste sind regelmaessig mehrere Eintraege
**Schreibweisen desselben Sachverhalts**. Gemessen: drei Schreibweisen
ergaben *21,0 statt 7,0* Punkte. Faktor 3 fuer eine blosse
Umformulierung, und das verschiebt die Sortierung.

PBP fasst solche Begriffe deshalb zu **einer Anforderung** zusammen.
Zusammengefasst wird nur, was sich belegen laesst:

1. ein Begriff steckt im anderen (`PLM` in `PLM-System`),
2. Abkuerzung und Ausschreibung (`PLM` ↔ *Product Lifecycle Management*),
3. PBPs eigene Synonym-Karte (`PLM` → `Teamcenter`, `Windchill`, …) —
   der Matcher zaehlt eine PLM-Anzeige ohnehin als Teamcenter-Treffer.

Zwei Begriffe, die dasselbe MEINEN, aber in keiner dieser Beziehungen
stehen, werden **nicht** zusammengefasst. Eine Aehnlichkeitsrechnung
waere geraten, und ein falsch zusammengefasster Begriff kostet Punkte,
die du gemeint hast.

> **Fuer die SUCHE zaehlen weiterhin alle Begriffe einzeln** — jede
> Schreibweise ist ein eigener Portal-Suchbegriff. Zusammengefasst wird
> nur beim BEWERTEN.

`suchkriterien_anzeigen()` zeigt, welche deiner Begriffe als eine
Anforderung zaehlen; `fit_analyse` weist es je Stelle aus.

Seit v1.7.116 gilt dasselbe fuer **PLUS und MINUS**.
„Zeitarbeit" und „Zeitarbeit Vermittlung" in einer Anzeige sind ein
Abzug, nicht zwei. Nach denselben drei Regeln, nicht nach Aehnlichkeit.

**Begriffe aus mehreren Wörtern** zählen nur, wenn sie zusammenhängend in
der Anzeige stehen. „Stakeholder Management“ trifft „Stakeholder-Management“,
„Stakeholdermanagement“ und gebeugte Formen, aber nicht eine Anzeige, in der
„Stakeholder“ und „Management“ weit auseinander stehen. **Ausschlussbegriffe**
treffen auch gebeugt: „Schichtdienst“ erkennt „Bereitschaft zu Schichtdiensten“. Nach einem
Update, das diese Regeln ändert, rechnet PBP deine Stellen einmal von selbst neu.

> **Deine Speicher-Schwelle gilt auf einer verschobenen Skala.**
> `min_score_schwelle` ist eine absolute Zahl — der Score faellt seit
> dieser Aenderung fuer dieselbe Anzeige niedriger aus, die Schwelle
> filtert also schaerfer, ohne dass du sie angefasst hast. PBP weist
> darauf hin.

## Zwei Deckel

Der Fachscore ist die Basis. Was dazukommt oder abgeht, ist relativ zu
ihm begrenzt:

| Deckel | Vorgabe | Bedeutet |
|---|---|---|
| **Rahmen** | 0,5 | PLUS-Begriffe zaehlen hoechstens bis zur Haelfte der MUSS-Punkte |
| **MINUS** | 0,5 | MINUS-Begriffe nehmen hoechstens die Haelfte der MUSS-Punkte |

> **Seit v1.7.117** wirkt der Deckel **Rahmen** auf die
> PLUS-Begriffe *innerhalb des Fachwerts*. Remote-Anteil, Naehe und
> Gehalt sind in den Rahmenwert gewandert und werden gar nicht mehr
> gedeckelt — sie gehen in die Zahl ja nicht mehr ein. Der Schluessel
> heisst weiter `rahmen_deckel_faktor`, damit gesetzte Werte weiter
> gelten; `scoring_konfigurieren('anzeigen')` sagt, was er heute tut.

Bis v1.7.115 war nur der Rahmen gedeckelt. Das wirkte umgekehrt als
gedacht: je schwaecher der Fachtreffer, desto kleiner der positive
Deckel — die Abzuege blieben voll stehen. Eine Stelle mit fuenf
Pflicht- und fuenfzehn PLUS-Treffern landete bei 0, unter einer mit einem
einzigen Pflichttreffer. MINUS bleibt eine Abwertung, kein
Ausschluss — dafuer gibt es die Ausschluss-Begriffe.

**Entfernungs-Abzuege sind noch nicht gedeckelt.** Sie verlassen die Zahl
mit dem Rahmen-Tor aus #1052. Vorher zu deckeln hiesse, eine Stelle in
400 km mit der Haelfte ihres Fachwerts nach oben zu holen.

Einstellen:

```
suchkriterien_bearbeiten(kategorie='scoring', aktion='deckel',
                         werte=['minus'], gewicht=0.5)
```

`werte=['rahmen']` fuer die positive Seite. 0 schaltet eine Seite ab,
ein hoher Wert hebt die Grenze auf. `scoring_konfigurieren('anzeigen')`
nennt beide unter `deckel_erklaert`.

## Gewicht einer ganzen Kategorie

Wie stark ein Pflicht-, Wunsch- oder Ausschlussbegriff zählt, stellst du
für die ganze Kategorie ein. Im Dashboard: **Profil › Suchbegriffe**,
aufklappen **„Feinabstimmung: wie stark einzelne Faktoren zählen“**
(Regler von 0 bis 10). Mit Claude geht das seit 1.8.2,
zum Beispiel:

```
suchkriterien_bearbeiten(kategorie='scoring', aktion='gewichten',
                         werte=['plus'], gewicht=3)
```

Möglich sind `muss`, `plus`, `minus`, `remote`, `naehe`, `fern_malus`
und `gehalt`. Ein solches Gewicht gilt auch für Begriffe, die du später
hinzufügst. Ein Gewicht für einen einzelnen Begriff geht ihm vor. Die
Antwort nennt solche Begriffe.

**Achtung bei PLUS:** Wunschbegriffe stoßen schnell an den Deckel
**Rahmen** (siehe oben). Soll PLUS stärker sortieren, hebe auch den
Deckel an. Danach `kalibrierung_backtest()` ansehen und
`scores_neu_berechnen()` laufen lassen.

## Zwei Ebenen

| Ebene | Was sie macht | Wo du sie einstellst |
|---|---|---|
| **Grundwert** | Keyword-Treffer: MUSS, PLUS, MINUS, Ausschluss, dazu Naehe, Remote und Gehalt | [Suchkriterien](Suchkriterien) |
| **Regler** | Zu-/Abschlaege je Stellenart, Remote-Anteil, Entfernungsstufe, Gehaltsabweichung | `scoring_konfigurieren` |

Was die Liste zeigt, ist die Summe aus beiden. Die Aufschluesselung
liefert `scoring_vorschau` fuer eine einzelne Stelle, die inhaltliche
Einordnung `fit_analyse`.

## Das MUSS-Tor

MUSS-Begriffe sind kein Bonus, sondern eine Bedingung: **trifft keiner,
ist der Score 0.** Damit fallen fachfremde Stellen aus der Liste, statt
sie mit vielen kleinen PLUS-Treffern zu fuellen.

**Ab 1.8.3 zählt ein Pflichtbegriff aus mehreren Wörtern nur als ganze Phrase** — „Data Office“ trifft nicht, wenn „Data“ und „Office“ nur
getrennt in der Anzeige stehen. Gebeugte und gegenderte Formen zählen mit („Projektleiterin“, „Ingenieure“ für „Projektleiter“,
„Ingenieur“). Die Liste der Pflichttreffer in der Fit-Analyse, die Punkte und das Tor zählen dieselben Treffer.


Zwei Ausnahmen halten das Tor davon ab, zu viel abzuschneiden:

* Steht ein Teilwort eines MUSS-Begriffs im **Titel** und fehlt die
  Beschreibung, gibt es einen Mindestwert von 1 statt 0 — die Stelle
  bleibt sichtbar, damit der Text nachgeladen werden kann.
* **Alternativbezeichnungen** zaehlen mit (siehe unten).

### Verwerfen oder weit unten zeigen?

Das Tor entscheidet nicht nur ueber den Score, sondern ueber die
Existenz: eine Stelle mit Score 0 faellt unter die Speicher-Schwelle
und wird gar nicht erst abgelegt. Im dokumentierten Lauf aus #813
starben so **312 von 389 Rohtreffern**, bevor ein Mensch sie gesehen
hat.

Ob das richtig ist, haengt daran, **was deine Pflichtbegriffe nennen**:

* **Techniken** ("PLM", "SAP", "Python") — ihr Fehlen ist ein echter
  Beleg. Kommt der Begriff in der Anzeige nicht vor, gehoert sie in
  ein anderes Fachgebiet. Dafuer ist `hart` richtig.
* **einen Beruf** ("Pflegefachkraft", "Erzieherin") — ihr Fehlen sagt
  wenig, weil derselbe Beruf in vielen Anzeigen anders heisst. Dafuer
  ist `gewichtet` richtig.

**Du musst das nicht einstellen — PBP entscheidet es selbst
.** Beim Suchlauf wird zu jedem Pflichtbegriff einmal gefragt,
ob er einen Beruf oder eine Technik nennt; die Antwort wird abgelegt
und ab da gelesen (ein Score darf nicht am Netz haengen). Entschieden
wird an derselben gemessenen Schwelle, die seit v1.7.28 die
Alternativbezeichnungen absichert: ein Beruf zieht die Berufs-Facette
an sich (18-39 %), eine Technik streut ueber viele Berufe (10-13 %).

| Deine Pflichtbegriffe | Betriebsart |
|---|---|
| Pflegefachkraft, Erzieherin, Elektroniker, Finanzbuchhalter | `gewichtet` |
| PLM, PDM, Python, Kubernetes | `hart` |
| gemischt, mindestens ein Beruf dabei | `gewichtet` |
| noch nicht bestimmt (z. B. erster Start ohne Netz) | `hart` |

**Ein einziger Berufsbegriff genuegt fuer `gewichtet`.** Das Tor
oeffnet, sobald irgendein Pflichtbegriff trifft — gefaehrdet ist also
der Begriff, der anders heissen kann.

**Nachgemessen, nicht behauptet.** Die Trennung ist an echten
Registerdaten belegt und liegt als Aufzeichnung im Repo
(`tests/fixtures/berufe_facetten.json`, erneuerbar mit
`scripts/berufe_facetten_aufzeichnen.py`):

| | Spitzenanteil in der Berufs-Facette |
|---|---|
| Berufe (Elektroniker … Physiotherapeut) | 18,5 % – 68,7 % |
| Techniken (Materialstammdaten … Kubernetes) | 9,6 % – 14,1 % |

Dazwischen liegt eine Luecke von rund vier Prozentpunkten, und die
Schwelle liegt darin. Ein Test prueft genau das — **waeren die Gruppen
ueberlappend, waere die Ableitung nicht haltbar**, und die Vorgabe
muesste zurueck zu einer Nutzerentscheidung. Am oberen Ende der
Techniken ist die Reserve duenn; auch das haelt ein Test fest, statt
eine komfortable Trennung zu behaupten.

Ob die Umstellung den eigenen Bestand veraendert, rechnet
`scripts/muss_tor_nulleffekt_pruefen.py` an einer KOPIE der eigenen
Datenbank nach — die Zahlen unten stammen aus genau diesem Lauf.

`suchkriterien_anzeigen` nennt die geltende Betriebsart samt
Begruendung. Ueberstimmen geht jederzeit:
`muss_tor_setzen('hart')` oder `('gewichtet')`, zurueck zur Ableitung
mit `('automatisch')`.

In der Betriebsart **`gewichtet`** gilt:

* Die Stelle wird gespeichert und angezeigt, aber sie **kann nie ueber
  einer Stelle mit Pflichttreffer stehen** — das steht in der
  Sortierung, nicht im Score, damit eine passende Stelle weiterhin
  abstuerzen darf, wenn ein Malus sie herunterzieht.
* Sie traegt **hoechstens die Haelfte dessen, was ein einzelner
  Pflichttreffer wert ist**. Der erste Entwurf hatte hier eine feste
  Zahl — mit nur einem MUSS-Begriff waere eine voellig fachfremde
  Anzeige damit ueber die passende gestiegen.
* In der Liste steht **"Kein Pflichttreffer"** an der Zeile. Eine
  Stelle, die ohne erkennbaren Grund unten liegt, sieht aus wie ein
  Fehler.
* Je Suchlauf werden **hoechstens 50** solcher Stellen behalten, die
  uebrigen nennt der Filtertrichter. Eine stille Flut waere schlimmer
  als eine benannte Grenze.

**Warum es keine feste Vorgabe gibt.** Die erste Fassung hatte `hart`
fest eingestellt, begruendet mit einer Messung an EINEM Bestand: dort
oeffnen 1.900 von 2.491 Anzeigen das Tor nicht, und 1.402 davon hatte
der Mensch selbst als fachfremd aussortiert. Fuer ein Technik-Profil
stimmt das — fuer eine Pflegekraft ist es falsch. **Eine Voreinstellung,
die an einem fremden Lebenslauf kalibriert wurde, ist fuer alle anderen
geraten**, deshalb leitet PBP sie seit v1.7.69 aus den eigenen
Pflichtbegriffen ab.

Wer ein Technik-Profil hat, merkt davon nichts: dort aendert sich kein
einziger Score (nachgerechnet ueber alle 2.491 Anzeigen des gemessenen
Bestands).

## Alternativbezeichnungen — und ihre Grenze

Wer "Pflegefachkraft" als MUSS-Begriff eintraegt, meint auch
"Gesundheits- und Krankenpflegerin" — die Amtsbezeichnung vor der
Pflegeberufereform. PBP fragt dafuer die Jobsuche der Bundesagentur, wie
derselbe Beruf sonst noch heisst, und laesst diese Namen das Tor
oeffnen.

**Das gilt nur fuer Berufe.** In v1.7.36 stellte sich heraus, warum das
wichtig ist: die Auskunft nennt die Berufe der *Treffer*, beantwortet
also "wer arbeitet damit" und nicht "wie heisst das noch". Fuer ein
Technologie-Kuerzel lieferte sie Ingenieur, Maschinenbau,
Elektrotechnik, Konstrukteur — und damit oeffnete jede
Ingenieursanzeige das Tor. In einem gemessenen Lauf waren **86 von 86
Stellen zu hoch bewertet**, im Maximum um 105 Punkte.

Seither muessen zwei Bedingungen erfuellt sein, bevor eine Bezeichnung
als Alternativname zaehlt:

1. **Gemeinsamer Wortstamm.** Ein anderer Name fuer dieselbe Sache
   teilt mit ihr einen Wortstamm — "Pflegefachkraft" und
   "Krankenpfleger" tun das, ein Technologie-Kuerzel und "Ingenieur"
   nicht. Abkuerzungen bekommen deshalb grundsaetzlich keine
   Alternativnamen: sie sind keine Berufsnamen.
2. **Konzentrierte Auskunft.** Ein Beruf zieht seine
   Alternativbezeichnungen an sich; eine Technologie streut ueber alle
   Berufe, die sie einsetzen. Verteilt sich die Antwort zu breit, gilt
   der Begriff nicht als Beruf.

Ausserdem wird nur noch die **Schreibweise** zerlegt, nicht die
Bezeichnung: aus "Ingenieur/in - Elektrotechnik" werden "Ingenieur" und
"Ingenieurin", aber keine "Elektrotechnik". Eine Fachrichtung ist kein
zweiter Berufsname.

**Fuer dich heisst das:** trag als MUSS-Begriff ein, wie der Beruf
heisst. Technologien und Werkzeuge gehoeren zu den PLUS-Begriffen — dort
zaehlen sie als Pluspunkt, ohne ueber die Zugehoerigkeit zu entscheiden.

## Entfernung ist ein Preis, kein Ausschluss

Die Entfernung wird nicht als Grenze behandelt, sondern als Kosten: eine
weite Stelle kann sich lohnen, wenn sonst alles passt. Deshalb wird sie
abgewertet und nicht ausgeschlossen.

Damit das funktioniert, muss der Preis mit der Entfernung **wachsen**.
Bis v1.7.35 tat er das nicht: die oberste Reglerstufe war ein Deckel,
und eine Stelle in 577 km kostete genau so viel wie eine in 87 km.
Jenseits der obersten Stufe traf sogar gar keine Stufe mehr — 1200 km
kosteten null.

Jetzt gilt:

* Dein Wunschwert aus den [Suchkriterien](Suchkriterien) (je Stellenart)
  ist der Bezugspunkt. **Innerhalb davon kostet die Entfernung nichts.**
* Darueber kostet **jede Verdopplung einen weiteren Punkt**. Bei einem
  Wunsch von 30 km: 60 km ein Punkt, 120 km zwei, 240 km drei.
* Der Zuschlag ist gedeckelt, damit die Entfernung nicht die ganze
  Bewertung uebernimmt.
* Liegt das **echte** Gehalt ueber deinem Wunsch, sinkt der Malus
  anteilig (`entfernung_gehalt_kompensation`, Vorgabe aus). Geschaetzte
  Gehaelter zaehlen dabei nie.

Die Vorschau nennt jetzt beides — deinen Wunschwert und die getroffene
Reglerstufe.

## Was PBP weiss — und was es nur annimmt

Ein Score ist eine Rechnung, und eine Rechnung braucht Zahlen. Fehlt
eine, hat ein Punktesystem nur eine Moeglichkeit: es setzt einen
neutralen Wert ein und rechnet weiter. **Neutral heisst dabei aber nicht
"unbekannt", sondern "kostet nichts" — und was nichts kostet, steigt in
der Sortierung.**

Gemessen am 07.09.2026: eine Stelle mit vollstaendiger, fachlich
passender Beschreibung bekam 32 Punkte. Ein inhaltsleerer Titel, zu dem
PBP praktisch nichts wusste, bekam 101 und stand ganz oben.

### Drei Zustaende statt zwei

Jede Dimension traegt jetzt einen von drei Zustaenden:

| Zustand | Bedeutung |
|---|---|
| **geprueft** | Es gibt Daten, und dein Kriterium ist erfuellt |
| **verletzt** | Es gibt Daten, und dein Kriterium ist NICHT erfuellt |
| **ungeprueft** | Es gibt keine Daten |

Im Score sehen `verletzt` und `ungeprueft` gleich aus — beide bringen
keine Punkte. Sie bedeuten das Gegenteil voneinander, und genau diese
Verwechslung stand hinter dem Befund.

Geprueft werden: **Anzeigentext**, **Entfernung**, **Gehalt**,
**Remote-Anteil** und **Stellenart**. Was fehlt, steht als Marke an der
Zeile — in der Liste, nicht nur in einer Tool-Antwort.

### Der Score bleibt, die Reihenfolge aendert sich

Der Score misst, was in der Anzeige steht. Das ist eine Messung und
bleibt eine — er wird durch diese Aenderung nicht angefasst. Die
**Reihenfolge** dagegen ist eine Darstellung, und dort gehoert die
Unterscheidung hin: eine Stelle ohne Anzeigentext steht nicht mehr ueber
einer, die einen hat.

Warum nur der Anzeigentext die Gruppe entscheidet und nicht die Zahl der
ungeprueften Dimensionen: der Text traegt fast den ganzen Score, die
uebrigen sind einzelne Zu- und Abschlaege. Eine Stelle ohne bekannte
Entfernung ist ungenau bewertet; eine ohne Text ist **gar nicht**
bewertet. Wuerde jede Luecke die Gruppe entscheiden, landete fast alles
in Gruppe zwei und die Trennung sagte nichts mehr aus.

### Du entscheidest, wie streng

```
umgang_mit_unbekannt_setzen('streng')
```

| Modus | Wirkung |
|---|---|
| `nachrangig` | **Vorgabe.** Score unveraendert, aber Stellen ohne Bewertungsgrundlage stehen hinter den bewerteten |
| `mitmischen` | Wie bis v1.7.38 — alles in einer Reihenfolge |
| `streng` | Zusaetzlich zaehlt eine **unbekannte Entfernung wie eine zu grosse** |

`streng` ist fuer alle gedacht, deren Kriterium "nur remote oder im
Nahbereich" lautet: dort ist eine Stelle mit unbekanntem Ort im Zweifel
keine Nahstelle. Weil dieser Modus den Score veraendert, gehoert danach
einmal `scores_neu_berechnen()` gelaufen.

Die Vorgabe ist bewusst NICHT `streng`: unbekannt ist nicht dasselbe wie
weit weg, und ein erfundener Malus waere derselbe Fehler wie der
erfundene Bonus, nur mit anderem Vorzeichen.

### Aussortierungen aus Anzeigen-Rumpfen zaehlen nicht mehr

Der [Wiedergaenger-Befund](Stellen-Qualitaet) meldet, wenn dieselbe
Firma mehrfach aus demselben Grund aussortiert wurde. Aussortierungen, die an
einer Anzeige von unter 50 Zeichen getroffen wurden, zaehlen dabei jetzt
**gar nicht** mehr — vorher zaehlten sie halb.

Der Grund ist ein Kreis, der sich sonst schliesst: Stellen ohne Text
werden aussortiert, und diese Aussortierungen begruenden spaeter neue.
Eine Aussortierung wegen des Fachgebiets, die an 23 Zeichen getroffen wurde, ist
keine Aussage ueber die Stelle, sondern eine ueber die Datenlage. Eine
geschaetzte Gehaltszahl bleibt dagegen ein schwacher Beleg und zaehlt
weiter halb — sie zeigt immerhin in eine Richtung.

## Die zwei Schwellenwerte

Sie heissen aehnlich und meinen Verschiedenes:

| Name | Wirkt | Bedeutung |
|---|---|---|
| `min_score_schwelle` | waehrend der Suche | Ab welchem Score eine gefundene Stelle ueberhaupt gespeichert wird |
| `schwellenwert/auto_ignore` | in der Liste | Stellen unter diesem Score werden ausgeblendet. 0 = aus |

`scoring_konfigurieren('anzeigen')` zeigt beide nebeneinander.

### Benannte Stufen statt einer Zahl

Beide Schwellen waehlst du jetzt als **Stufe**. Die Zahl dahinter
rechnet PBP aus deinem eigenen Bestand und zieht sie nach, wenn sich
Gewichte oder Listen aendern — die Stufe bleibt dabei dieselbe.

| Stufe | bedeutet | abgeleitet aus |
|---|---|---|
| **Alles zeigen** (Vorgabe) | Nichts wird ausgeblendet | — |
| **Offensichtliches aus** | Klare Fehlgriffe verschwinden | Median der aussortierten Stellen |
| **Locker** | Was du ueblicherweise wegklickst, bleibt draussen | oberes Viertel der aussortierten Stellen |
| **Ausgewogen** | Etwa das Niveau deiner schwaecheren Bewerbungen | unteres Viertel deiner Bewerbungen |
| **Streng** | Etwa das Niveau deiner mittleren Bewerbungen | Median deiner Bewerbungen |
| **Nur Volltreffer** | | oberes Viertel deiner Bewerbungen |

Drei Gruende, warum die Zahl allein nicht taugte:

1. **Sie sagt nichts.** Ob 7 viel oder wenig ist, weiss nur, wer die
   Verteilung kennt. Ueber 2.780 Stellen gemessen: Median 1, p90 21,
   hoechster Wert 110 — die 7 sah nach "eher niedrig" aus und verwarf
   82 % des Bestands.
2. **Sie verschiebt sich unter dir.** Seit der Begriffsgruppierung
 faellt der Score fuer dieselbe Anzeige niedriger aus. Eine
   feste Zahl filtert danach schaerfer, ohne dass du sie angefasst hast.
3. **Direkt ueber der Vorgabe liegt eine Klippe.** Von Schwelle 1 auf 2
   fiel der sichtbare Bestand von 1.710 auf 846 Stellen. Ein Schritt von
   eins halbiert das Ergebnis.

**Warum "Alles zeigen" die Vorgabe ist.** Die Kosten sind nicht
symmetrisch: was die Speicher-Schwelle verwirft, kommt nie in den
Bestand und ist unwiederbringlich. Auf einer Bestandskopie gemessen
(57 bewertbare Bewerbungen, 2.765 Aussortierte):

| Stufe | Wert | eigene Bewerbungen, die sie verworfen haette |
|---|---|---|
| Alles zeigen | 0,0 | 0 % |
| Offensichtliches aus | 3,5 | 7 % |
| Locker | 7,0 | 12 % |
| Ausgewogen | 9,0 | 21 % |
| Streng | 17,0 | 49 % |
| Nur Volltreffer | 28,8 | 74 % |

**Schon die mildeste Stufe haette 4 von 57 Stellen verworfen, auf die
sich der Mensch tatsaechlich beworben hat.** Deshalb steht diese Zahl in
der Oberflaeche neben jeder Stufe — "wie viele bleiben sichtbar" allein
zeigt nur die eine Haelfte der Rechnung.

**Wo du das einstellst:** Profil -> Scoring, direkt unter den Reglern.
Ueber Claude: `schwelle_stufe_setzen(bereich='speichern'|'liste',
stufe='...')`, die Uebersicht liefert `score_verteilung_anzeigen`.

**Zu wenige Werte, keine Stufe.** Unter 20 bewertbaren Bewerbungen und
20 aussortierten Stellen bleiben die berechneten Stufen gesperrt und
sagen warum. Eine Stufe aus einer Handvoll Werte waere geraten.

**Deine alte Zahl ist nicht verloren.** Beim ersten Start nach dem
Update wandert ein gesetzter Wert auf die naechstliegende Stufe; ein
Hinweis im Einstellungen-Tab nennt die alte Zahl und die Stufe, auf der
sie jetzt liegt. Die Zahl selbst bleibt unter "fuer Fortgeschrittene"
erreichbar — sie wirkt, solange die Stufe auf "Alles zeigen" steht.

### Der Vorschlag aus dem Backtest

`kalibrierung_backtest()` rechnet deine Kriterien gegen die eigene
Historie: Stellen, auf die du dich beworben hast, gegen eine Stichprobe
aussortierter. Der **Schwellenvorschlag** ist seit v1.7.116 das untere
Viertel der Bewerbungs-Scores mal 0,8. Bis dahin war es der niedrigste
Bewerbungs-Score mal 0,8 — ein einziger Ausreisser mit 0 setzte den
Vorschlag auf 0. `bewerbungen_unter_vorschlag` sagt, wie viele deiner
Bewerbungen darunter laegen.

Der Backtest rechnet seit v1.7.116 mit denselben Kriterien wie die
Trefferliste. Vorher las er sie roh, und seine Zahlen passten nicht zu
den gespeicherten Scores.

**Regler, die nichts tun, werden abgewiesen.** Bis v1.7.35 nahm das
Werkzeug jeden Schluessel an — so entstand ein zweiter
"Schwellenwert"-Regler, den niemand liest. Er sah aus wie eine
Einstellung und war keine. Seit v1.7.113 prueft die Datenbank selbst,
also jeder Schreibweg, und der Eintrag ist entfernt. Bestehende Zeilen
ohne Wirkung stehen in der Anzeige mit Begruendung.

Regler auf einen **Begriff** (`keyword/<Begriff>`,
`muss_kriterium/<Begriff>`) sind gueltig und wirken im Score. Von v1.7.36
bis v1.7.112 wurden sie faelschlich abgewiesen und als "wirkt nicht"
angezeigt.

### Verlauf der Regler

Jeder Regler traegt, wann er angelegt und zuletzt geaendert wurde, den
Wert davor und optional eine Begruendung:

```
scoring_konfigurieren('setzen', 'remote', 'hybrid', 3,
                      begruendung='zwei Tage vor Ort sind machbar')
```

Jede Aenderung steht ausserdem im Verlauf, mit ihrer **Herkunft**:

| Herkunft | Bedeutung |
|---|---|
| `ich` | von Hand gesetzt, geloescht oder zurueckgesetzt |
| `automatik` | der Lerneffekt aus Ablehnungsgruenden hat einen Malus vertieft |
| `bereinigung` | PBP hat einen wirkungslosen Eintrag entfernt |

Abrufbar mit `scoring_konfigurieren('verlauf')`, fuer eine Dimension mit
`dimension=...`. Denselben Wert erneut zu setzen erzeugt keinen Eintrag
und laesst den Vorgaengerwert stehen.

## Eine Anzeige ohne Text ist unbekannt, nicht abgelehnt

Bis v1.7.146 bewertete `fit_analyse` „NICHT_EMPFOHLEN“, wenn die
Stellenbeschreibung fehlte oder nur eine Kurznotiz war (typisch nach
`stelle_manuell_anlegen`). Bei einem Kurztext stand darunter sogar
„ausdrücklich keine fachliche Absage“. Eine gute Stelle mit kurzem
Anzeigentext wurde so abgeraten und vielleicht aussortiert.

Jetzt gilt: **Was nicht gelesen werden kann, wird nicht beurteilt.**

- Fehlt die Beschreibung oder ist sie nur ein Kurztext, lautet die Bewertung
  `NICHT_BEURTEILBAR`. Der Befund trägt einen `datenlage_hinweis`: den
  Anzeigen-Volltext nachladen (`stellenbeschreibung_nachladen`), dann
  neu bewerten.
- Das k.o. „kein einziger Pflichtbegriff belegt“ gilt nur auf einer
  Anzeige, die man lesen kann. Ohne Text findet sich kein Begriff, und das
  wäre derselbe Fehler auf dem Umweg.
- Echte k.o.-Gründe bleiben: der Wiedergänger-Fall (dieselbe Firma mehrfach
  aus fachlichem Grund aussortiert) gilt auch ohne Beschreibung, dann mit
  dem Hinweis auf die Datenlage daneben.
- Ein gespeichertes, wirklich gelesene Bewertung (`stelle_analyse_speichern`)
  behält Vorrang.

## Warum der Score reproduzierbar sein muss

Bis v1.7.35 rechnete der Suchlauf mit angereicherten Kriterien, das
Nachrechnen mit den rohen. Derselben Stelle konnte damit 105 und 0
zugleich zustehen — je nachdem, wer zuletzt gerechnet hatte. Seit
v1.7.36 bauen **alle** Wege ihre Kriterien an einer Stelle, und die
Alternativbezeichnungen werden abgelegt statt bei jeder Rechnung neu aus
dem Netz geholt: sonst haenge der Score daran, ob die Verbindung gerade
steht.

Meldet `fit_analyse` trotzdem eine Abweichung, sagt der Hinweis, ob die
Stelle alt genug ist, dass die Kriterien sich geaendert haben koennen.
Wurde sie **am selben Tag** angelegt, ist die Abweichung ein Befund und
gehoert gemeldet.

## Mit Claude

```
Zeig mir die Scoring-Regler
Warum hat diese Stelle nur 12 Punkte?
Rechne die Scores neu
```

Siehe auch: [Suchkriterien](Suchkriterien) ·
[Stellen-Qualitaet](Stellen-Qualitaet) · [Tab-Stellen](Tab-Stellen)
