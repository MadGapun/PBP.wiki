# Profile-Cluster

PBP ordnet dein Profil ein, um zu entscheiden, **welche Jobboersen es
dir empfiehlt**. Eine falsche Einordnung kostet deshalb nicht ein
Etikett, sondern die halbe Trefferliste.

Seit **v1.7.125** ([#1070](https://github.com/MadGapun/PBP/issues/1070))
besteht die Einordnung aus **drei Angaben** statt aus einem Schluessel.
Sie sind an der [Klassifikation der Berufe 2010](https://statistik.arbeitsagentur.de/DE/Navigation/Grundlagen/Klassifikationen/Klassifikation-der-Berufe/Archiv-KldB/KldB2010/KldB2010-Nav.html)
der Bundesagentur fuer Arbeit orientiert, die genau dieselbe Trennung
macht: zehn Berufsbereiche (wo jemand arbeitet) und vier
Anforderungsniveaus (wie weit jemand ist).

| Angabe | Frage | Werte |
|---|---|---|
| **Feld** | In welchem Berufsbereich arbeitest du? | 16 Felder, siehe unten |
| **Niveau** | Auf welcher Stufe? | Helfer · Fachkraft · Spezialist · Experte · unbekannt |
| **Form** | In welcher Beschaeftigungsform? | Festanstellung · freiberuflich · Studium/Werkstudent · Praktikum · unbekannt |

## Warum drei statt einer

Bis v1.7.124 beantwortete **ein** Schluessel alle drei Fragen — und die
Pruefung kehrte beim **ersten** Treffer zurueck. Wer mehrfach passte,
verlor alles ausser dem ersten Treffer. Gemessen am 21.09.2026:

| Profil | alter Schluessel | was verlorenging |
|---|---|---|
| Freiberuflicher Senior-Entwickler | `freelance` | die Tech-Quellen |
| Pflegedienstleitung, 12 Jahre | `executive` | die Gesundheits-Quellen |
| Dualer Student im Handwerk | `student` | die Handwerks-Quellen |

Dazu kamen beim Nachmessen vier Befunde, die niemand gemeldet hatte:
**`leiter` steckt als Teilstring in `Begleiter`**. Schulbegleiterin,
Alltagsbegleiterin, Integrationsbegleiter und Reisebegleiter galten ab
zehn Berufsjahren als Fuehrungskraft und bekamen Konzern-Boards
empfohlen — dieselbe Klasse wie *„ki" in „Kita"*
([#970](https://github.com/MadGapun/PBP/issues/970)). Und Sicherheit,
Recht sowie Wissenschaft hatten gar kein Feld und landeten in `mixed`.

## Die 16 Felder

| Feld | Berufsbereich (KldB 2010) |
|---|---|
| `gesundheit` · `bildung` | Gesundheit, Soziales, Lehre und Erziehung |
| `handwerk` | Bau, Architektur und Gebaeudetechnik |
| `produktion` | Rohstoffe, Produktion und Fertigung |
| `landwirtschaft` | Land- und Forstwirtschaft, Gartenbau |
| `it` · `ingenieurwesen` · `wissenschaft` | Naturwissenschaft, Geografie und Informatik |
| `logistik` · `sicherheit` | Verkehr, Logistik, Schutz und Sicherheit |
| `handel` · `gastgewerbe` · `dienstleistung` | Kaufmaennische Dienstleistungen, Handel, Vertrieb, Hotel und Tourismus |
| `verwaltung` · `recht` | Unternehmensorganisation, Buchhaltung, Recht und Verwaltung |
| `medien` | Sprach-, Geistes- und Gesellschaftswissenschaften, Medien, Kunst und Gestaltung |

Das Militaer als zehnter Berufsbereich fehlt bewusst.

## Wie die Empfehlung entsteht

Die Quellen kommen aus der **Kombination**, nicht aus einem Schluessel:

* das **Feld** bestimmt die Fach- und Regionalportale,
* die **Form** schaltet Freelance- oder Studenten-Boersen **dazu**,
* das **Niveau** ab `spezialist` die Konzern-Quellen.

Ein freiberuflicher Senior-Entwickler bekommt damit beides — die
Freelance-Boersen **und** die Tech-Quellen. In der Oberflaeche steht an
jeder empfohlenen Quelle, woher sie kommt (`Feld`, `Form`, `Stufe` oder
eine Kombination davon).

## Woher die Angaben kommen

Seit v1.7.126 ([#1074](https://github.com/MadGapun/PBP/issues/1074))
liest die Einordnung nicht nur den Lebenslauf, sondern auch, **was du
suchst**. Fuer einen Quereinsteiger ist das Feld, aus dem er heraus will,
die falsche Antwort.

* **Feld:** zaehlt aus dem **Ziel** (Kurzprofil, Jobtitel-Vorschlaege,
  MUSS-Suchbegriffe) und aus dem Lebenslauf. Das Ziel entscheidet nur,
  wenn das Feld des Lebenslaufs darin **gar nicht** vorkommt — sonst ist
  es Kontinuitaet, kein Wechsel. Ein PLM-Berater, dessen Kurzprofil
  "Data" und "Engineer" traegt, bleibt Ingenieurwesen. Die persoenlichen
  Notizen bleiben draussen: dort steht "KEIN Vertrieb" genauso wie
  "Vertrieb", und eine Verneinung erkennt eine Begriffsliste nicht.
* **Form:** zuerst die **Job-Praeferenz** (`festanstellung` oder
  `freelance`; `beides` ist die Vorgabe und keine Aussage), dann die
  **aktuellen Stationen** — laufend oder vor hoechstens zwei Jahren
  beendet — mit ihrer Anstellungsart. Eine Selbstaendigkeit, die 2018
  endete, macht niemanden 2026 zum Freiberufler.
* **Niveau:** bei einem **Quereinstieg** ist die Fuehrungsstufe des alten
  Berufs auf `fachkraft` gedeckelt. Wer als Filialleiter Sachbearbeitung
  sucht, sucht keine Bereichsleitung. Nennt das Ziel selbst eine Stufe,
  gilt sie.

`profil_einordnung()` nennt fuer jede Angabe ihre Grundlage:
`feld_grundlage` (`ziel` / `lebenslauf`), `feld_aus_lebenslauf`,
`quereinstieg`, `niveau_grundlage` (`titel` / `ziel` / `quereinstieg` /
`berufsjahre`) und `form_grundlage` (`praeferenz` /
`aktuelle_stationen` / `ausbildung`).

## Wenn etwas unbekannt ist

`unbekannt` heisst **nicht einzuordnen**, nicht *„trifft nicht zu"*.

* **Kein Feld erkannt:** PBP empfiehlt **breit** statt schmal — lieber
  eine Quelle zu viel als die falsche. Vor
  [#970](https://github.com/MadGapun/PBP/issues/970) bekam ausgerechnet
  dieser Fall die *kleinste* Liste.
* **Niveau ohne Bezeichnung im Titel:** es bleibt bei `fachkraft`, auch
  bei zwanzig Berufsjahren. Das Anforderungsniveau beschreibt die
  Komplexitaet der Taetigkeit, nicht die Dauer — und ohne diesen Deckel
  bekaeme jedes Profil ab sieben Jahren Konzern-Boards empfohlen.
* Die Angabe `niveau_grundlage` sagt, ob der Wert aus einer
  Berufsbezeichnung stammt (`titel`) oder nur aus den Berufsjahren
  (`berufsjahre`).

## Der alte Schluessel gilt weiter

Elwosa-Linien, Such-Profile und aeltere Auswertungen zeigen seit
[#590](https://github.com/MadGapun/PBP/issues/590) auf einen einzelnen
Schluessel (`tech_senior`, `health`, `freelance`, …). Er wird aus den
drei Angaben **abgeleitet** und bleibt gueltig; die Empfehlung haengt
nicht mehr an ihm. Zwei Eigenheiten sind dabei Erbe und keine
Systematik:

* `tech_junior` / `tech_senior` trennen nach **Berufsjahren** (ab 7),
  weil das Raster ausgerechnet dort feiner war.
* `engineering_senior` ist der einzige Ingenieur-Schluessel — der
  Namenszusatz *senior* sagt dort nichts aus. Das **Feld** ist das
  genauere Wort.

## Mit Claude

> *„Wie ordnet PBP mein Profil ein?"*
> *„Welche Quellen sind fuer mein Profil empfohlen?"*
> *„Warum ist freelance.de dabei?"*

Werkzeug: **`profil_einordnung()`** — liefert Feld, Berufsbereich,
Niveau samt Grundlage, Form, Berufsjahre, die weiteren getroffenen
Felder und die empfohlenen Quellen mit ihrer Herkunft.

Das Werkzeug ist neu in v1.7.125. Bis dahin war die Einordnung ueber
**gar kein** Werkzeug erreichbar — es gab sie nur im Dashboard und
intern fuer Elwosa, obwohl diese Seite einen Weg ueber Claude
versprach.

## Im Dashboard

Einstellungen → Quellen → Karte **„Empfohlene Quellen fuer dein
Profil"**. Sie nennt die Einordnung, die Begruendung, jede empfohlene
Quelle samt Herkunft und schaltet die fehlenden auf Knopfdruck frei.
Defekte Quellen werden nicht angeboten, sondern benannt
([#1039](https://github.com/MadGapun/PBP/issues/1039)).

## Im Code

```python
from bewerbungs_assistent.services import berufsfeld
ein = berufsfeld.einordnen(profil_dict)
# {"feld": "it", "niveau": "spezialist", "form": "freiberuflich",
#  "alle_felder": [...], "berufsjahre": 13, "mehrfach": False, ...}

quellen = berufsfeld.quellen_fuer(ein)
# {"quellen": [...], "aus_feld": [...], "aus_form": [...],
#  "aus_niveau": [...]}
```

Der abgeleitete Alt-Schluessel kommt aus
`services/profile_classifier.detect_profile_type()`, die fertige
Empfehlung aus `recommend_sources()`.
