# Workflows

## Was sind Workflows?

Workflows sind gefuehrte Ablaeufe, die dich Schritt fuer Schritt durch
eine bestimmte Aufgabe begleiten. Anstatt selbst ueberlegen zu muessen
welche Tools in welcher Reihenfolge aufzurufen sind, uebernimmt ein
Workflow die Steuerung: er stellt die richtigen Fragen, ruft die
passenden Tools auf und liefert am Ende ein konkretes Ergebnis.

Workflows existieren als **MCP-Prompts** (24 Stueck) — Claude Desktop
laedt sie als vorgefertigte Konversations-Starter. Du wahelst sie aus
dem Slash-Menu in Claude Desktop oder rufst sie ueber den
`workflow_starten`-Tool auf.

## Verfuegbare Workflows

### Onboarding

- **`ersterfassung_starten`** — strukturierte Erstaufnahme deines
  Profils. Fragt nach Name, Beruf, Skills, Erfahrung, Zielen — legt
  Profil + Suchkriterien an
- **`kennlerngespraech_abschliessen`** — schliesst die Ersterfassung
  nach dem Review ab; die Antwort fuehrt zu Suchbegriffen und der ersten
  Suche
- **`tipps_und_tricks`** — Bedien-Tipps fuer die AI-gestuetzte
  Jobsuche (seit beta.101 wieder ladbar, #692)
- **`profil_sync`** — Profil-Abgleich mit LinkedIn/XING/Freelance.de
  (seit beta.101 wieder ladbar, #692)

### Bewerbungs-Lifecycle

- **`jobsuche_workflow_starten`** — gefuehrte Suche mit Quellen-Auswahl,
  Cluster-Empfehlung, Live-Status
- **`bewerbung_erstellen`** — vom „interessante Stelle" zum „beworben":
  Stelle bewerten, Anschreiben generieren, Dokumente zuordnen,
  Bewerbung anlegen
- **`recruiter_anfrage_ablehnen`** — strukturierte Absage an
  Recruiter-Anfragen die nicht passen
- **`bewerbung_zu_anfrage_konvertieren`** — Recruiter-Anfrage in
  echte Bewerbung umwandeln wenn man doch antritt

### Analyse

- **`fit_analyse`** — Stelle gegen Profil: Skills, Erfahrung, Standort,
  Gehalt — mit Empfehlungen was du tun koenntest
- **`skill_gap_analyse`** — wo fehlt dir Erfahrung verglichen mit
  Stellenanzeigen, was solltest du nachholen
- **`analyse_plan_erstellen`** — strukturierter Lern-/Bewerbungs-Plan
  basierend auf Skill-Gap
- **`stelle_vergleichen`** — zwei Stellen direkt gegenueberstellen
- **`scoring_vorschau`** — wie wuerde sich der Score aendern wenn du
  X anpasst

### Reflexion & Berichte

- **`bewerbungsbericht_exportieren`** — vollstaendiger PDF/XLSX-Bericht
- **`profil_report_exportieren`** — Profil-Snapshot als PDF
- **`stil_auswertung`** — Was funktioniert in deinen Anschreiben,
  was nicht (basiert auf Stilarchiv)
- **`branchen_trends`** — wie reagiert welche Branche auf deine
  Bewerbungen

### Empfehlungen

- **`antwort_formulieren`** — Antwort auf eine eingehende Mail
  vorbereiten (Eingang, Absage, Interview-Einladung)
- **`firmen_recherche`** — Hintergrund zu einer Firma vor dem
  Bewerben
- **`gehalt_marktanalyse`** — was zahlt der Markt fuer dein Profil
  in der Region
- **`keyword_vorschlaege`** — welche Keywords solltest du in dein
  Profil aufnehmen damit Stellen besser matchen

### Auto-Engine

- **`stellen_auto_aussortieren`** — Bulk-Aussortieren mit Profil-Match,
  spart sehr viel manuelle Klick-Arbeit
- **`stellen_bulk_bewerten`** — Bulk-Bewerten mit Filter
- **`scores_neu_berechnen`** — alle Scores neu durchlaufen wenn sich
  Profil oder Gewichtung geaendert hat

## Eine Quelle fuer Slash-Befehl und Dashboard (v1.7.135, H22)

Jeder Prompt hat genau einen Text. Der Slash-Befehl in Claude und die
Karte im Dashboard liefern denselben, auch mit Argumenten (Stelle,
Firma). `workflow_starten()` ohne Namen listet den ganzen Katalog, und
eine Katalog-Kennung wie `bewerbung_schreiben_lebenslauf` startet samt
ihren festen Parametern.

## Ersterfassung in Phasen (v1.7.135, H30)

Der Ersterfassungs-Prompt nennt nur Ablauf und Regeln (rund 2.700
Zeichen statt 12.700). Die Anleitung der jeweils naechsten Phase kommt
mit der Werkzeugantwort im Feld `anleitung`:

| Werkzeug | liefert |
|---|---|
| `erfassung_fortschritt_lesen()` | die Anleitung fuer den naechsten offenen Bereich |
| `erfassung_fortschritt_speichern(bereich=...)` | nach jedem Bereich die naechste Phase (Erfassung, Review) |
| `kennlerngespraech_abschliessen()` | Suchbegriffe und erste Suche |

Wer vor dem Profil schon einen Lebenslauf hochgeladen hat: 
`profil_erstellen` meldet die uebernommenen Dokumente, und der naechste
Schritt ist `extraktion_starten()`.

## Workflow vs. Tool

- **Tool** = einzelne Aktion (z.B. `bewerbung_status_aendern`)
- **Workflow** = ganzer Prozess mit Schritten + Fragen + mehreren
  Tool-Aufrufen

Workflows sind dafuer da, dass User die nicht alle 257 Tools im Kopf
haben trotzdem produktiv sein koennen. Wenn du einen Workflow startest,
erklaert Claude was als naechstes passiert.

## Mit Claude

In Claude Desktop:
- Slash-Menu oeffnen → Liste der verfuegbaren Workflows
- Oder einfach den Namen sagen: *„Starte Ersterfassung"*

> *„Mach eine Fit-Analyse fuer S-0042"*
> *„Hilf mir bei der Bewerbung fuer Stelle XY"*
> *„Bewerbungsbericht exportieren als PDF"*


## Aufrufe in Prompts sind geprueft (v1.7.131, H23)

Prompts sagen Claude, welches Werkzeug es mit welchen Parametern
aufrufen soll. Stimmt ein Parametername nicht, scheitert der Schritt
— in `dokumente_verarbeiten` betraf das ausgerechnet Absage und
Termin (`rejection_reason` statt `ablehnungsgrund`,
`meeting_hinzufuegen(application_id, modus, beschreibung)` statt
`(bewerbung_id, datum, typ, platform, ort, titel)`).

Seit v1.7.131 prueft ein Test **jeden** gerenderten Prompt, jeden
Dashboard-Text und jede Zeichenkette der Werkzeugmodule: jedes
`werkzeug(parameter=...)` muss zur echten Signatur passen, und kein
Werkzeugname darf einen Umlaut tragen. Beim ersten Lauf fand er sechs
weitere falsche Aufrufe in Werkzeugantworten.

### Erweitert: alle Quellen, unbekannte Werkzeuge, Pflichtangaben (ab 1.8.0, #1200 A12)

Der Wächter las bis 1.8.0 nur `tools/*.py` und `prompts.py` und übersprang Namen, die es nicht gibt. Jetzt liest er **jede Stelle, an der ein
Auftrag für Claude entsteht** — auch `dashboard.py`, die Dokument-Vorlagen, `services/*` und die Texte im Frontend — und meldet drei Fehler:
einen Parameter, den es nicht gibt; ein **Werkzeug, das es nicht gibt**; eine **fehlende Pflichtangabe** (`stilarchiv_speichern(kind="cv")`
ohne Text lief bei jedem Lebenslauf ins Leere). Eine Kurzform, die nur das zu ändernde Feld nennt (`bewerbung_bearbeiten(applied_at=...)`),
bleibt erlaubt: die Bewerbung ergibt sich aus dem Gespräch. Beim ersten Lauf fand er sechs Aufrufe, die so nicht funktionierten.

## Eine Fassung für „Bewerbung erstellen“ (ab 1.8.0, #1200 A2)

„Bewerbung vorbereiten“, „Schnell bewerben“ und Schritt 5 der Jobsuche hatten je eigene Anweisungen für Lebenslauf und Anschreiben — mit PDF
statt Word-Datei, Export vor der Bewertung oder einer neuen Bewerbung ohne Prüfung. Jetzt verweisen alle drei auf den Ablauf
`bewerbung_schreiben`: erst prüfen, dann als DOCX exportieren, keine zweite Bewerbung anlegen. Was die drei zusätzlich tun (Fit-Analyse,
Lücken, Status), steht weiter in ihnen.

## Bewerbungsunterlagen (v1.7.32, #981)

Der Workflow `bewerbung_schreiben` erstellt **Lebenslauf und/oder
Anschreiben** zu einer konkreten Stelle. Bis v1.7.31 hiess der Eintrag
„Bewerbung schreiben / Anschreiben erstellen lassen", obwohl er beides
macht — der neue Name ist **Bewerbungsunterlagen**.

Er nimmt jetzt Parameter, damit ihn ein Knopf vorbefuellen kann:

| Parameter | Wirkung |
|---|---|
| `stelle`, `firma` | Kontext, keine Rueckfrage mehr danach |
| `job_hash` | die Anzeige wird aus dem Bestand im Volltext gelesen |
| `bewerbung_id` | die **bestehende** Bewerbung wird ergaenzt, keine zweite angelegt |
| `nur` | `lebenslauf`, `anschreiben` oder leer (dann wird gefragt) |

**Ablauf.** Zuerst klaert der Workflow, um welche Stelle es geht und
welchen Umfang du brauchst — und zwar nur, wenn das nicht schon
mitkommt. **Ohne konkrete Stelle entsteht nichts:** ein Lebenslauf ohne
Ziel ist kein angepasster Lebenslauf. Danach Profil und STAR-Projekte,
die Anzeige, das Stilarchiv (fruehere Fassungen als Vorgabe, damit gut
angekommene Formulierungen wiederverwendet werden), dann die Unterlagen
als DOCX, und zuletzt das Tracking.

Aufgerufen wird er ueber die Knoepfe an der Bewerbung
([Tab-Bewerbungen](Tab-Bewerbungen)), das Angebot nach dem Erfassen
einer Stelle ([Tab-Stellen](Tab-Stellen)), den Schnellzugriff auf dem
[Dashboard](Tab-Dashboard) oder direkt mit
`workflow_starten(name='bewerbung_schreiben')`.

Ebenfalls umbenannt: `auto_bewerbung` heisst jetzt **„Bewerbung aus
Anzeige"** statt „Inbound erfassen". Er baut eine Bewerbung aus einer
URL oder einem Anzeigentext — wer damit eine Recruiter-Anfrage erfassen
wollte, landete in einem anderen Anwendungsfall.

