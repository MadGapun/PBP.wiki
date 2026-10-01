# Suchkriterien & Gewichtungen

Die Suchkriterien-Section in [Tab-Profil](Tab-Profil) bestimmt, **welche
Stellen** PBP fuer dich findet und **wie sie gerankt** werden. Jede
Stelle bekommt Punkte, die zeigen, wie gut die Anzeige deine
Suchbegriffe trifft (keine Prozentzahl, siehe [Scoring](Scoring)). Diese
Seite erklaert die Faktoren, die in die Punkte einfliessen.

## Suchkriterien und Suchbegriffe je Jobbörse (v1.7.134, B70)

Zwei Dinge, zwei Namen:

- **Suchkriterien** (MUSS, PLUS, MINUS, Ort, Gehalt) gelten für alle
  Quellen — diese Seite.
- **Suchbegriffe je Jobbörse** sind Begriffe, die auf einer bestimmten
  Browser-Jobbörse (etwa LinkedIn) Treffer bringen — oft ein Titel statt
  einer Abkürzung. Claude pflegt sie beim Suchen im Browser.

Der Tipp „Suchbegriffe je Jobbörse“ erscheint nur, wenn eine **gewählte**
Browser-Jobbörse keinen eigenen Eintrag hat, und nennt sie. Gepflegte
Suchkriterien lösen ihn nicht mehr aus.

## Keyword-Listen

Vier Listen unterhalb der Slider:

- **Keywords** — generische Suchbegriffe (z.B. „PLM", „Software
  Architect", „SAP MM")
- **Muss-Keywords** — Stellen ohne mindestens eines dieser Keywords
  bekommen einen deutlichen Score-Abzug
- **Ausschluss-Keywords** — Stellen mit diesen Begriffen werden
  komplett aussortiert (harte Blacklist-Wirkung)
- **MINUS-Keywords (weiche Abwertung, #667, beta.84/89)** — Stellen mit
  diesen Begriffen werden **nicht** aussortiert, bekommen aber einen
  Score-Malus. Fuer Begriffe, die du eher meiden willst, aber nicht
  kategorisch ausschliessen moechtest (z.B. „Schichtdienst", „Vertrieb").

> **Hart vs. weich:** Ausschluss-Keywords = k.o. (Stelle verschwindet).
> MINUS-Keywords = Daempfer (Stelle rutscht runter, bleibt aber
> sichtbar). „Wo Plus ist, muss es auch Minus geben."

Tools: `suchkriterien_setzen`, `suchkriterien_anzeigen`,
`suchkriterien_bearbeiten`, `keyword_vorschlaege`. Das Feld heisst
`keywords_minus`.

## Gewichtungs-Slider (#633)

Sieben Regler, jeweils 0-10. Hoeher = wichtiger. Wert auf 0 = Faktor
wird ignoriert.

### MUSS-Kriterium (Pflicht)

Harte Anforderungen aus deinem Profil. Bei MUSS=5 bekommt eine Stelle
ohne dieses Skill einen deutlichen Score-Abzug. MUSS=0: das Kriterium
ist fuers Ranking irrelevant.

### PLUS-Punkte (Bonus)

Nice-to-have-Skills. Hoeherer Wert = mehr Score-Bonus pro Match.
Wirkt nur additiv, blockt nichts.

**PLUS-Begriffe sind Bewertungs-, keine Suchbegriffe** (seit v1.7.126,
[#1071](https://github.com/MadGapun/PBP/issues/1071)). Die automatischen
Quellen suchen mit den MUSS-Begriffen; "Senior", "Aufbau" oder
"Strategie" holten als Einzelsuche fast nur Beifang. Nur ohne MUSS-Liste
tragen PLUS-Begriffe die Suche. Gibt es ein Suchprofil fuer Indeed
(`suchprofil_aktualisieren('indeed', ...)`), sucht auch die automatische
Indeed-Suche mit dessen erprobten Titelsuchen — der Operator
`title:(PLM OR PDM)` wirkt dort.

### Remote (Modus)

Wie stark Remote-/Hybrid-Stellen aufgewertet werden. Hoch = Remote-
Stellen rutschen nach oben, auch wenn andere Kriterien schwaecher
matchen.

### Naehe (Standort)

Wie stark Stellen in Pendel-Naehe (< 50 km Luftlinie) aufgewertet
werden. Bei Vor-Ort-Praeferenz hoch setzen.

### Fern-Malus (Abzug)

Score-Abzug bei Distanz > 200 km (ohne Remote-Option). Hoch = ferne
Stellen sind quasi unsichtbar. 0 = Distanz egal.

### Gehalt (Verguetung)

Wie stark Gehaltsangaben in der Ausschreibung ins Ranking einfliessen.
Stellen ohne Gehaltsangabe werden dadurch nicht bestraft, sie bekommen
einfach keinen Bonus aus diesem Faktor.

### MINUS-Abzug (#667, beta.84/89)

Wie stark ein Treffer aus der **MINUS-Keyword**-Liste den Score
drueckt. Hoch = ein einziges Minus-Wort reicht, um eine Stelle weit
nach unten zu schieben. 0 = Minus-Keywords werden ignoriert. Anders als
der Fern-Malus haengt dieser Abzug an deinen frei gewaehlten Begriffen,
nicht an der Distanz.

> Wie aus diesen Listen eine Punktzahl wird, steht auf
> **[Scoring](Scoring)**.

## Gehalt und Saetze stehen hier — und nur hier (v1.7.118, #1055)

Mindestgehalt, Mindest-Tagessatz und Mindest-Stundensatz, die Nennwerte
fuers Gespraech (#931) und die Entfernungsgrenze gehoeren in die
Suchkriterien. Das ist die Einstellungsseite, und es ist zugleich die
Quelle, aus der das Scoring liest.

```
suchkriterien_setzen(
    min_gehalt=..., wunsch_gehalt=...,
    min_tagessatz=..., wunsch_tagessatz=...,
    min_stundensatz=..., wunsch_stundensatz=...,
    max_entfernung_km=...)
```

**Warum das ausdruecklich dasteht.** Bis v1.7.117 gab es dieselben
Angaben ein zweites Mal in den Job-Praeferenzen am Profil, angelegt
waehrend der Ersterfassung im Gespraech. Dieses zweite Feld hatte in
keiner Oberflaeche ein Eingabefeld, wurde also nie nachgezogen — und
driftete damit nicht zufaellig, sondern zwangslaeufig. In einem Bestand
gemessen: 75.000 hier gegen 80.000 dort, Tagessatz 800 gegen 900,
Ziel-Tagessatz 1.350 gegen 1.200.

Am teuersten war das in der **Fit-Analyse**: sie holte die Kriterien
korrekt und ueberschrieb das Mindestgehalt danach aus den Praeferenzen.
Dieselbe Stelle bekam in der Liste einen anderen Rahmenwert als in der
Detailansicht, und beide Zahlen hiessen "dein Minimum".

**Was PBP seit v1.7.118 tut:**

* Alle Auskuenfte zum Gehalt lesen dieselbe Stelle und sagen dazu, woher
  die Zahl kommt.
* Die Gehaltsfelder werden aus den Job-Praeferenzen entfernt. Was dort
  stand, wird aufgeschrieben und einmalig als Hinweis genannt — ein
  gesetzter Wert verschwindet nicht still.
* `profil_bearbeiten(bereich='praeferenzen', ...)` nimmt diese Felder
  nicht mehr an und nennt den richtigen Weg.
* Die Ersterfassung und der Profil-Import legen eine genannte Zahl in
  die Suchkriterien, statt sie in die Praeferenzen zu schreiben.
* Die Profil-Zusammenfassung zeigt sie unter *Gehalt und Saetze (aus den
  Suchkriterien)*.

**Was in den Job-Praeferenzen bleibt:** Stellentyp, Arbeitsmodell,
Remote-Anteil, maximale Vor-Ort-Tage, Reisebereitschaft und
Umzugsbereitschaft. Diese Angaben gibt es nur an diesem einen Ort; sie
zu entfernen waere kein Aufraeumen, sondern Datenverlust.

## Passen die Listen zu deinem Profil? (v1.7.119, #1054)

Der Fachwert misst, wie gut eine Anzeige deine Suchbegriffe trifft. Das
sagt nur dann etwas ueber dich, wenn die Listen dein Profil abbilden —
und die werden von Hand gepflegt. Von Hand gefunden in einem Bestand:
zwanzig Skills mit Level 4 oder 5 in keiner Liste (Stellen, die genau
das suchten, standen bei Fachwert 0), sechs MINUS-Begriffe auf dem
eigenen Fachgebiet, neun Rahmenbegriffe in der PLUS-Liste.

```
profil_suchbegriffe_abgleichen()
```

liefert drei getrennte Listen, und nichts davon wird ohne dich
geaendert:

* **Fehlende Skills** — im Profil, in keiner Liste. Verglichen wird
  ueber die Begriffsgruppierung aus #1012, nicht ueber Zeichenketten:
  "PLM" im Profil erkennt den MUSS-Begriff "PLM System" als vorhanden.
  Fachliches ab Level 4 wird fuer MUSS vorgeschlagen, Werkzeuge und
  Methoden fuer PLUS; Sprachen und Soft Skills sind keine Suchbegriffe.
  Unter Level 3 kommt kein Vorschlag — nach Grundkenntnissen sucht
  niemand Stellen (`mindest_level=1` zeigt alles).
* **Widersprueche** — ein MINUS-Begriff trifft einen deiner Skills,
  oder er steht im Titel bzw. in mindestens zwei Anzeigentexten von
  Stellen, auf die du dich beworben hast. Beide Seiten werden genannt;
  aufgeloest wird nichts, ein bewusster MINUS bleibt deine Entscheidung.
* **Rahmenbegriffe in den Fachlisten** — Orte, Arbeitsmodelle,
  Vertragsformen, Zusatzleistungen. Sie gehoeren in Regionen und Regler;
  in einer Fachliste verfaelschen sie den Fachwert, und Remote oder
  Zeitarbeit zaehlen dann doppelt. Was ein Ort ist, weiss PBP aus
  deinem Profil, deinen Regionen und deinem Stellenbestand — nicht aus
  einer Staedteliste.

`aktion='uebernehmen'` wendet EINEN Vorschlag an (Begriff in die Liste,
aus MINUS heraus, aus der Fachliste heraus — wohin er stattdessen
gehoert, steht in der Antwort). `aktion='verwerfen'` merkt sich die
Entscheidung, bis sich Profil oder Liste an dieser Stelle aendern.

Offene Vorschlaege stehen als Hinweis im Dashboard, gerechnet beim
Lesen — also nach jeder Aenderung an Profil oder Listen aktuell.
`suchkriterien_anzeigen()` und `skill_hinzufuegen()` nennen sie ebenfalls.

**Was der Abgleich nicht kann, mit Absicht:** "Aenderungswesen" und
"Engineering Change Management" stehen in keiner der drei belegbaren
Beziehungen (Enthaltensein, Abkuerzung, Synonym-Karte). Der Skill
erscheint dann als fehlend — ein Vorschlag, den du mit einem Klick
verwirfst. Eine Aehnlichkeitsrechnung wuerde raten, und ein falsch als
vorhanden gefuehrter Skill bliebe unsichtbar.

## Mindest-Score-Schwelle

Neben den Slidern gibt es einen separaten Regler **Mindest-Score**
(0-20). Stellen unter dieser Schwelle landen gar nicht erst in deiner
Datenbank. Default ist 1. Bei vielen unbrauchbaren Treffern (geo weit,
schwacher Fit) hoeher setzen (3-5).

## Pro Stellenart konfigurierbare Maximalentfernung

Statt einer einzigen `max_entfernung_km` fuer alle Stellen, hat PBP
getrennte Werte je Anstellungsform. Ist fuer eine Form nichts
eingetragen, gilt ihre Vorgabe:

- **Freelance** — 200 km (meist projektbasiert mit Reise)
- **Teilzeit** — 30 km
- **Festanstellung, Zeitarbeit, Ausbildung, Praktikum, Werkstudent** und
  jede andere Form — 50 km

Wirkt zusammen mit dem Fern-Malus-Slider. Wer
`suchkriterien_setzen(max_entfernung_km=30)` nutzt, bekommt die Zahl fuer
alle Formen eingetragen (#1000).

**Eine Grenze fuer alle Rechenwege (v1.7.99, #1036).** Score,
Fit-Analyse und Auto-Aussortierung fragen dieselbe Stelle
(`entfernung.grenze_km`). Vorher nahm die Auto-Aussortierung fuer eine
Form ohne eigenen Wert den **groessten** Wert im Profil — eine
Ausbildungsstelle bekam dort die 200 km von Freelance, im Score aber 50.
Ein alter `max_entfernung_km` neben den Werten je Form wird weiter nur
benannt, nicht still als Grenze gelesen.

## Blacklist — und was sie wegwirft (v1.7.41, #992)

Firmen und Begriffe auf der Blacklist verschwinden aus jedem Suchlauf,
aus der Trefferliste und beim Anlegen von Hand. Das ist die haerteste
Regel in PBP, und genau deshalb braucht sie zwei Dinge, die lange
gefehlt haben.

### Die Ausnahme: Firma sperren, Fachrolle durchlassen

Personaldienstleister und Beratungen schreiben quer durch alle
Fachgebiete aus. Ein pauschaler Block wirft dort zwangslaeufig auch die
passenden Rollen weg. Deshalb:

```
blacklist_verwalten('aendern', entry_id=42,
                    ausser_wenn_titel_enthaelt=['PLM', 'PDM'])
```

Die Firma bleibt gesperrt; Stellen, deren **Titel** einen dieser
Begriffe enthaelt, kommen trotzdem durch. Seit v1.7.41 gilt das an
**allen** Stellen — vorher kannten der Suchlauf und die Trefferliste die
Ausnahme nicht, und eine so gerettete Stelle verschwand beim naechsten
Lauf wieder.

### Die Auskunft: `blacklist_wirkung()`

Ein Filter, dessen Wirkung niemand sieht, laesst sich nicht ueberpruefen.
`blacklist_wirkung()` beantwortet drei Fragen:

| Frage | Woran man sie erkennt |
|---|---|
| Welche Stellen hat die Blacklist verworfen? | `letzte_blockaden` — Titel, Firma, Ausloeser, Datum (protokolliert seit v1.7.41) |
| Widerspricht ein Eintrag den eigenen Kriterien? | `muss_kollisionen` — der Eintrag wirft Titel weg, die deine MUSS-Begriffe enthalten |
| Ist die Begruendung noch tragfaehig? | `gattungswoerter` + `alter_tage` — „Zeitarbeit" beschreibt keine Firma, sondern eine Annahme |

`blacklist_wirkung(nur_auffaellige=True)` zeigt nur die Eintraege mit
Befund. Die Zahl der verworfenen Stellen steht ausserdem in
`pbp_diagnose`.

### Eine Begruendung, die eine Firma beschreibt

Blacklist-Gruende werden bei spaeteren Bewertungen mitgelesen. „Beratungs-
haus" oder „Zeitarbeit" faerbt dabei auf unbeteiligte Firmen derselben
Art ab; „nie Rueckmeldung auf drei Bewerbungen" nicht. PBP weist beim
Anlegen darauf hin — und nennt gleich die bekannten Stellen, die der
neue Eintrag ab jetzt still verwerfen wuerde.

## Profile-Cluster-Empfehlungen (#590)

Wenn dein Profile-Cluster (siehe [Profile-Cluster](Profile-Cluster))
typische Quellen oder Keywords nahelegt, schlaegt PBP sie als
**Empfehlung** ein. Du kannst die Vorschlaege mit einem Klick
uebernehmen oder ignorieren.

## Mit Claude

Sage z.B.:

> „Setze die Suchkriterien fuer Junior-Engineer-Stellen in Bremen
> mit Hybrid-Praeferenz."

Claude liest dein Profil, schlaegt sinnvolle Keywords vor und
konfiguriert die Slider mit Begruendung.

Verwandte Themen:

- [Tab-Profil](Tab-Profil) — wo die Slider leben
- [Tab-Stellen](Tab-Stellen) — wie der Score die Stellen-Liste sortiert
- [Workflows](Workflows) — gefuehrte Jobsuche-Session
