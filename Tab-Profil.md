# Profil

![Profil](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/02_profil.png?v=181)

Dein Profil ist das Herzstuck von PBP. Alle Scoring-Berechnungen,
Fit-Analysen und Empfehlungen basieren auf den Daten, die du hier
hinterlegst. Je vollstaendiger dein Profil, desto besser kann Claude
dich unterstuetzen.

## Suche & Bewertung (v1.7.136, G69)

Suchbegriffe, Gehalt, Stellenart, Schwellen und die Blacklist stehen
seit v1.7.136 nicht mehr im Profil, sondern im eigenen Bereich **Suche &
Bewertung** (Seitenleiste, direkt unter Profil; Adresse `#suche`). Das
Profil beschreibt dich, die Suche beschreibt, was du suchst.

- **Suchbegriffe**: MUSS, PLUS, MINUS, AUSSCHLUSS und Regionen.
- **Gehalt und Stellenart**: Mindestwerte (zählen als Preis), Nennwerte
  fürs Gespräch, Stellenarten und Entfernung je Stellenart.
- **Schwellen**: die Stufen beim Speichern und in der Liste.
- **Feinabstimmung**: die Regler für die Gewichte — eingeklappt, weil
  man sie zum Anfangen nicht braucht.
- **Blacklist**: Firmen, Begriffe und Orte, die nie erscheinen sollen.

Gespeichert wird wie bisher beim Ändern; die gespeicherten Werte sind
dieselben.

## Stammdaten

- Name, Adresse, Kontakt
- Geburtsdatum (optional, fuer DSGVO-konformen CV-Export)
- Foto (optional, mehrere Varianten moeglich)

## Berufserfahrung und Ausbildung aendern (v1.7.40, #994)

Nach dem Lebenslauf-Import stehen die Positionen da — aber selten
vollstaendig. Ein CV nennt Aufgaben, Erfolge und eingesetzte Technologien
fast nie so ausfuehrlich, wie das Scoring sie braucht. Genau dafuer ist
der Weg ueber Claude gedacht:

1. **`positionen_anzeigen()`** — zeigt Berufserfahrung und Ausbildung im
   Volltext, jeweils mit ihrer Kennung, und benennt die leeren Felder.
2. **Darueber sprechen** — Claude fragt nach dem, was fehlt.
3. **`profil_bearbeiten(bereich='position', aktion='aendern',
   element_id=..., daten={...})`** — schreibt es zurueck. Fuer die
   Ausbildung dasselbe mit `bereich='ausbildung'`.

Die Kennungen stehen auch in `profil_zusammenfassung` in eckigen Klammern
vor jedem Eintrag.

> **Warum das ein eigener Punkt ist:** bis v1.7.39 gab es das
> Schreib-Werkzeug bereits, aber keinen Weg an die Kennung — Claude
> meldete deshalb, das Bearbeiten stehe nicht zur Verfuegung. Gemeldet
> von einem Anwender als #994.

### Was passiert, wenn die Kennung nicht stimmt (v1.7.46, #997)

Bis v1.7.45 meldete `profil_bearbeiten` in diesem Fall trotzdem
**"aktualisiert"** — samt Liste der angeblich geaenderten Felder. Wer
sich vertippt hatte oder eine Kennung aus einem alten Gespraech
wiederverwendete, bekam eine Bestaetigung fuer eine Aenderung, die es
nicht gab.

Seit v1.7.46 antwortet PBP ehrlich, und zwar unterschieden nach Ursache:

| Antwort | Was los ist |
|---|---|
| `aktualisiert` / `geloescht` | Es wurde wirklich geschrieben. |
| `nicht_gefunden` | Diese Kennung gibt es im Bereich nicht — die Antwort nennt gleich das Werkzeug, das die richtigen Kennungen liefert. |
| `nichts_geaendert` | Die Kennung stimmt, aber es war kein aenderbares Feld dabei — `moegliche_felder` zeigt, was geht. |

Sind **beide** falsch, nennt PBP zuerst die Kennung: den Feldnamen zu
korrigieren wuerde beim naechsten Versuch wieder ins Leere schreiben.

Deutsche Feldnamen funktionieren jetzt auch bei **Kompetenzen**
(`niveau`, `kategorie`, `berufsjahre`) — fuer Berufserfahrung,
Ausbildung und Projekte war das schon seit v1.7.40 so.

## Skills mit Zeitraeumen (Schema v28+)

Skills sind nicht nur Stichworte sondern haben **Zeitraeume**:

- **Start-Jahr** und **End-Jahr** (offen falls aktuell)
- **Aktuelles Level** (1-5 Punkte, visualisiert als Dots)
- **Auto-aktualisiert** wenn die lokale AI Skills aus neuen CV-Versionen
  liest

Das macht Auto-Aussortieren und Score-Berechnung treffsicherer:
„Java seit 2018" ist viel staerker als nur „Java".

Tools: `skill_hinzufuegen`, `skill_zeitraum_hinzufuegen`,
`skill_zeitraeume_anzeigen`.

## Skills bereinigen (beta.96, #681)

Aeltere Skill-Extraktionen liessen gelegentlich Satzfragmente als
„Skills" durch (z.B. „in Systemen wie Creo", „SAP oder vergleichbar)").
`skills_bereinigen(anwenden=False)` zeigt eine Vorschau dieser
Junk-Skills, `anwenden=True` entfernt sie. Skill-Loeschen meldet
seitdem ehrlich `nicht_gefunden`, wenn die ID nicht existiert.

## Profile-Cluster (#590)

PBP klassifiziert dein Profil heuristisch in einen von 9 Clustern:

| Cluster | Beispiel-Profile |
|---|---|
| `student` | Im Studium oder kurz nach Bachelor |
| `service` | Kassiererin, Pflegekraft, Gastro, Hotel |
| `trade` | Handwerk, Elektrik, Schreinerei, KFZ |
| `tech_junior` | < 5 Jahre Tech-Erfahrung |
| `tech_senior` | Senior Engineer, Tech Lead, Architect |
| `engineering_senior` | PLM, CAD, Maschinenbau, Konstruktion |
| `freelance` | Selbststaendig, Tagessatz-basiert |
| `executive` | Geschaeftsfuehrung, C-Level, Vorstand |
| `mixed` | Profil-Konfidenz < 50%, vielfaeltig |

Der Cluster bestimmt:
- Welche **Quellen** primaer empfohlen werden (#590)
- Welche **Elwosa-Linien** kontextuell passen
- Welche **Such-Profile** vorgeschlagen werden

Mehr Details: [Profile-Cluster](Profile-Cluster).

## Berufserfahrung & Stationen

- Pro Station: Firma, Position, Zeitraum, Branche, Beschreibung
- Die Art einer Station darfst du frei wählen: Festanstellung, Freelance, Praktikum, Werkstudent und auch Ehrenamt, Elternzeit, Pflegezeit, Weiterbildung oder Auszeit. Sie erscheinen im Dashboard und im Lebenslauf lesbar; eine Art, die PBP nicht kennt, bleibt erhalten und Claude weist darauf hin.
- Auto-uebernehmbar aus Bewerbungen (`position_aus_bewerbung_uebernehmen`)

## Ausbildung & Projekte

- Schul- und Hochschul-Ausbildung mit Daten
- Projekte mit Skills-Zuordnung — werden in CV-Varianten als
  „Referenzprojekte" gerendert

## Vollstaendigkeit

Pro Profil zeigt PBP eine **Vollstaendigkeits-Zahl** (0-100%). Felder
fuehren zur Score-Erhoehung wenn sie ausgefuellt sind. Im Dashboard
und in der Workspace-Card wirken sich Profil-Luecken auf den
„Naechster Schritt"-Vorschlag aus.

## Mehrere Profile

Du kannst mehrere Profile pflegen (z.B. „Tech-Profil" und
„Engineering-Profil") und je nach Bewerbungsphase wechseln. Tools:
`profile_auflisten`, `profil_wechseln`, `neues_profil_erstellen`.

## Profil-Report-Export

Per `profil_report_exportieren` erzeugst du eine PDF-Zusammenfassung
deines Profils — fuer Beratung, Job-Center, Mentor-Gespraeche.

## Informelle Notizen (beta.97, #680)

`profil_bearbeiten(bereich='notizen')` kann Sektionen jetzt auch
lesen, gezielt ersetzen und loeschen — vorher ging nur anhaengen.
Loeschen einer unbekannten Sektion meldet `nicht_gefunden`.

### Löschen fragt zuerst (v1.7.147, #1145)

Station, Projekt, Ausbildung, Kompetenz und ein ganzer Notiz-Abschnitt
lassen sich über Claude nur noch in zwei Schritten löschen. Der erste
Aufruf (`profil_bearbeiten(…, aktion='loeschen')`) zeigt, was alles
mitgeht – eine Station nimmt ihre Projekte mit, eine Kompetenz ihre
Zeiträume – und löscht nichts. Erst `bestaetigung=True` löscht.

Beim Ändern der Notizen (`aktion='aendern'`) wird ein fehlender oder
leerer Text abgewiesen. Bis v1.7.146 ersetzte ein falscher Schlüssel (zum
Beispiel `notizen` statt `informal_notes`) alle persönlichen Notizen durch
einen leeren Text und meldete „aktualisiert“. Leeren geht nur ausdrücklich
mit `daten={'informal_notes': '', 'leeren': True}`.

## Mit Claude

> *„Skill Python mit Zeitraum 2015-heute hinzufuegen"*
> *„Welche Profile habe ich?"*
> *„Profil-Vollstaendigkeit zeigen"*
> *„Profile-Cluster neu berechnen"*
## Notizen zu einer Bewerbung gehoeren an die Bewerbung (v1.7.119, #1056)

Die informellen Profilnotizen (`## SEKTION`-Bloecke) sollen beschreiben,
wer du bist: Arbeitsweise, Kommunikationsmuster, Coaching-Hinweise.
Jedes Anschreiben, jedes Dossier und jede Interview-Vorbereitung liest
sie mit — auch die fuer eine ANDERE Firma. Eine Nachlese zum
Erstgespraech bei Firma X hat dort nichts zu suchen, und die Details
(Namen, Aussagen des Gespraechspartners) gehoeren nicht in einen
Kontext, der an Dritte gehen kann. In einem Bestand gemessen: drei
Sektionen mit 11.700 Zeichen zu einer einzigen, laengst abgelehnten
Bewerbung.

**Die Ueberschrift entscheidet.** Nennt sie genau eine Firma, bei der
du dich beworben hast, gehoert die Sektion an diese Bewerbung. Nennt
sie zwei ("Kommunikationsstil, belegt an Gespraechen bei X und Y"),
sind die Firmen Beleg, nicht Gegenstand — die Sektion bleibt. Eine
Firma nur im Text loest nichts aus.

* **Beim Schreiben:** `profil_bearbeiten(bereich='notizen',
  aktion='anhang')` leitet eine Notiz mit eindeutigem Bezug in die
  Timeline der Bewerbung um und sagt es. Gibt es mehrere Bewerbungen bei
  der Firma, fragt PBP nach (`daten.bewerbung_id`), statt zu raten. Soll
  es doch ins Profil: `daten.ziel='profil'`.
* **Im Bestand:** `profil_notizen_aufraeumen()` nennt die Sektionen mit
  Bewerbungsbezug samt Zielbewerbung. `aktion='verschieben'` traegt eine
  Sektion in die Timeline ein und entfernt sie aus dem Profil — in einem
  Zug, und nur wenn der Eintrag gelungen ist. Nichts geschieht ohne
  deine Bestaetigung; der Profil-Tab zeigt einen Hinweis, solange etwas
  offen ist.

