# Scoring — wie die Punktzahl entsteht

Jede gefundene Stelle bekommt eine Zahl. Sie sortiert die Liste, sonst
nichts: **der Score ist eine Einschaetzung der Passung, keine
Entscheidung.** Die trifft weiterhin ein Mensch.

Diese Seite erklaert, woraus die Zahl besteht — damit nachvollziehbar
ist, warum eine Stelle oben steht und eine andere nicht.

## Eine Anforderung zaehlt einmal (v1.7.66, #1012)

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

> **Deine Speicher-Schwelle gilt auf einer verschobenen Skala.**
> `min_score_schwelle` ist eine absolute Zahl — der Score faellt seit
> dieser Aenderung fuer dieselbe Anzeige niedriger aus, die Schwelle
> filtert also schaerfer, ohne dass du sie angefasst hast. PBP weist
> darauf hin.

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

Zwei Ausnahmen halten das Tor davon ab, zu viel abzuschneiden:

* Steht ein Teilwort eines MUSS-Begriffs im **Titel** und fehlt die
  Beschreibung, gibt es einen Mindestwert von 1 statt 0 — die Stelle
  bleibt sichtbar, damit der Text nachgeladen werden kann.
* **Alternativbezeichnungen** zaehlen mit (siehe unten).

## Alternativbezeichnungen — und ihre Grenze (v1.7.28, korrigiert v1.7.36)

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

## Entfernung ist ein Preis, kein Ausschluss (v1.7.36)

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

## Was PBP weiss — und was es nur annimmt (v1.7.39)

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
Firma mehrfach aus demselben Grund aussortiert wurde. Urteile, die an
einer Anzeige von unter 50 Zeichen getroffen wurden, zaehlen dabei jetzt
**gar nicht** mehr — vorher zaehlten sie halb.

Der Grund ist ein Kreis, der sich sonst schliesst: Stellen ohne Text
werden aussortiert, und diese Aussortierungen begruenden spaeter neue.
Ein Urteil ueber das Fachgebiet, das an 23 Zeichen getroffen wurde, ist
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

**Regler, die nichts tun, werden benannt.** Bis v1.7.35 nahm das
Werkzeug jeden Schluessel an — so entstand ein zweiter
"Schwellenwert"-Regler, den niemand liest. Er sah aus wie eine
Einstellung und war keine. Unbekannte Regler werden jetzt abgewiesen,
und bestehende Zeilen ohne Wirkung stehen in der Anzeige mit
Begruendung.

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
