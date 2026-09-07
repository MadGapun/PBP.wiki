# Scoring — wie die Punktzahl entsteht

Jede gefundene Stelle bekommt eine Zahl. Sie sortiert die Liste, sonst
nichts: **der Score ist eine Einschaetzung der Passung, keine
Entscheidung.** Die trifft weiterhin ein Mensch.

Diese Seite erklaert, woraus die Zahl besteht — damit nachvollziehbar
ist, warum eine Stelle oben steht und eine andere nicht.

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
