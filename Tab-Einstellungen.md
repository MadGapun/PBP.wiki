# Einstellungen

![Einstellungen](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/08_einstellungen.png?v=181)

Zentrale Konfiguration, seit v1.7.136 in zwei Gruppen (#1087 G70):

| Gruppe | Reiter |
|---|---|
| **Grundlagen** — reicht für den Anfang | Quellen, Erscheinungsbild, Datenschutz, Ordner, Claude (Cloud) |
| **Erweitert** — eingeklappt, klappt auf, wenn ein Link dorthin führt | **Updates** und **Speicher & Downloads** (ab 1.8.0), Quellen im Detail (mit dem **Mail-Ordner**), Lokale KI, Automatik, Ablehnungsgründe, Bewerbungsbericht, Erweiterungen, System, Logs, Gefahrenzone |

**Eine Navigation (ab 1.8.0, #1170 U17).** Die Reiter der Seite sind der Weg durch die Einstellungen (Grundlagen vorn, Erweitert dahinter, der gewählte
markiert); der Pfad oben nennt den Reiter. Die Seitenleiste führt nur „Einstellungen“ — dieselben Namen standen vorher zweimal da und schoben den
Elwosa-Chat aus dem Bild.

**Erklärtexte (ab 1.8.0, #1170 U11).** Lange Erklärabsätze (die Willkommenskarte, der Sicherheitsabsatz bei den Updates, die Fahrstrecke, die Einleitung
von Speicher & Downloads) tragen eine Überschrift als Schalter; die Wahl wird je Text gemerkt. Unter **Erscheinungsbild › „Erklärtexte aufgeklappt
zeigen“** klappst du alle ein oder aus (Vorgabe: an, wie bisher); das setzt die Einzelwahlen zurück.

Der Reiter **Quellen** zeigt die Empfehlung für dein Profil mit einem
Haken je Quelle und einem Satz, was man dort findet. Die ganze Liste mit
Zustand, Zugangsschlüsseln und Fahrstrecke steht unter **Quellen im
Detail**. Die Nachfass-Frist nach einer Bewerbung steht nur noch unter
**Automatik**, daneben die Frist nach einem Interview. Die Angaben für
den Bewerbungsbericht (Arbeitsamt-Block, Tätigkeitsbericht) haben den
Reiter **Bewerbungsbericht**. Die Suchbegriffe, Regler und Schwellen
stehen nicht hier, sondern unter [Suche & Bewertung](Tab-Profil#suche--bewertung-v17136-g69).

## Updates, Speicher & Mail-Ordner (ab 1.8.0)

- **Updates** (Erweitert › Updates, #1093): PBP kann sich selbst aktualisieren — in vier Stufen von „Nur Hinweis“ (Vorgabe) bis „Automatisch, still“,
  mit Rückfall auf die vorige Version, wenn eine neue nicht startet. Ohne deine Wahl installiert PBP nichts. → [Updates](Updates)
- **Speicher & Downloads** (Erweitert › Speicher & Downloads, #1131): wohin PBP schreibt und lädt, wie viel dort liegt, und Aufräumen in zwei
  Schritten, nie ohne dein Ja. → [Speicher & Downloads](Speicher-und-Downloads)
- **Suchbegriffe je Quelle** (Erweitert › Quellen im Detail, ab 1.8.13): für jede Quelle, die eigene Begriffe nutzt, „Zuerst suchen“,
  „Danach suchen“ und „Nicht verwenden“. Speichern gilt ab dem nächsten Suchlauf; dabei steht, welcher Suchweg die Begriffe nutzt. Ohne Claude.
- **Mail-Ordner (Add-on)** (Erweitert › Quellen im Detail, #1275): ein Ordner-Scan für Jobmails, **standardmäßig aus**, nur freigegebene Ordner. →
  [Mail-Ordner](Mail-Ordner)

## Datensicherung und ein früherer Stand (v1.7.140, #1098)

Unter **Einstellungen › Datenschutz › Daten & Sicherung** stehen alle
Sicherungen mit Datum, Anlass und dem Vermerk, ob die Dokumente dabei
sind.

- **Wann gesichert wird:** täglich, vor dem Leeren eines Bereichs, vor
  dem Zusammenführen zweier Stellen, vor einem Schema-Upgrade und auf
  Knopfdruck („Jetzt sichern“). Jede Sicherung enthält die Datenbank und
  die Dokumente (als ZIP). **Die tägliche Sicherung läuft seit v1.7.146
  auch dann, wenn du PBP über Claude Desktop nutzt** (vorher nur im
  eigenständigen Dashboard, #1138).
- **Platz sparen:** Bei vielen großen Dokumenten wachsen die Sicherungen
  mit. Der Schalter **„Dokumente in die tägliche Sicherung aufnehmen“**
  (die Karte nennt die Größe deines Dokumentenordners) nimmt die ZIP-Datei
  aus der täglichen Sicherung heraus; die Datenbank bleibt immer drin.
  Sicherungen, die du selbst anlegst, enthalten die Dokumente immer.
- **Wenn eine Sicherung nicht klappt:** Die Karte zeigt den Ausgang des
  letzten Versuchs (Rot: fehlgeschlagen, Gelb: gesichert, aber nicht
  vollständig). Eine Datei, die ein anderes Programm gerade festhält
  (Virenscanner, Office), wird übersprungen und genannt; die Datenbank wird
  trotzdem gesichert (#1142). Nach einem Fehlschlag wartet die Automatik 15
  Minuten, dann länger (bis 8 Stunden), statt es alle 5 Minuten zu
  versuchen.
- **Wie lange sie bleiben:** alles aus den letzten 7 Tagen, dazu die
  neueste Sicherung jeder der 4 Wochen davor. Reicht der Platz nicht,
  sagt PBP das, statt die Platte zu füllen.
- **Einen früheren Stand zurückholen:** Sicherung wählen, „Diesen Stand
  wiederherstellen“, bestätigen. PBP sichert vorher den aktuellen Stand.
  Dann **PBP und Claude Desktop ganz beenden** und neu starten; der Stand
  wird beim Start eingespielt, bevor die Datenbank geöffnet wird. Läuft
  Claude Desktop noch, wartet die Vormerkung bis zum nächsten Start.
  Läufe, die beim Entstehen der Sicherung gerade liefen, gelten danach als abgeschlossen. Ab 1.8.13 steht deshalb keine falsche
  Meldung „Die letzte Sicherung ist fehlgeschlagen“ mehr in der Karte.

Über Claude: `sicherungen_anzeigen`, `sicherung_anlegen`.

### DSGVO-Löschung: alles, was PBP angelegt hat (v1.7.140, #1097)

„Alle Daten löschen (DSGVO)“ entfernt jetzt alles, was PBP im Datenordner
anlegt — auch Sicherungen, Mails, Logs, WAL-Dateien und
Browser-Sitzungen. Was PBP nicht angelegt hat, bleibt liegen und wird in
der Rückmeldung genannt, ebenso Programmteile, wenn PBP selbst im
Datenordner installiert ist. Was sich im Moment des Löschens nicht
entfernen lässt, holt PBP beim nächsten Start nach.

### Eine 0 bleibt 0 (v1.7.140, #1091)

Eine eingetragene 0 wird nicht mehr still zu einem anderen Wert, etwa
bei der Aufnahmeschwelle oder beim Nachfassen nach einem Interview
(0 = aus).

### Aussortieren nach der Suche nur mit Schalter (v1.7.140, #1092)

Unter **Automatik** steht „Nach jeder Suche mit der lokalen KI
aussortieren“, Vorgabe **aus**. Ist er an, beurteilt die KI nur Stellen
mit Anzeigentext und setzt keinen festen Score; der Lauf-Hinweis nennt,
wie viele aussortiert wurden, und den Weg zurück.

## 1. Quellen

**Die erste Auswahl** (seit v1.7.133, B69): beim ersten Oeffnen waehlt
PBP die Jobboersen, die zu deinem Profil passen (ohne verwertbare
Empfehlung: Bundesagentur, Arbeitnow und Indeed), und sagt das oben in
einem Kasten — „Passt so“ oder selbst auswaehlen. Bis v1.7.132 wurden
alle Quellen ohne Anmeldung still aktiviert (im Test 29 von 34).

Verwaltung der **35 Jobportale** (siehe [Jobportale](Jobportale)).
Pro Quelle:

- **Aktiv / Inaktiv** Toggle — das erste Etikett folgt immer dem Haken
  (seit v1.7.105, #1039). "Wartet auf dich" (Quelle laeuft ueber die
  Chrome-Extension) und "Manuell" (veraltete Quelle) stehen als eigene
  Hinweise daneben.
- **Filter "Alle · Aktiv · Inaktiv"** mit Anzahl je Eintrag, dazu der Knopf
  **"Defekte Quellen (N)"**. Die Standardansicht zeigt nur nutzbare Quellen;
  pausierte, automatisch abgeschaltete und veraltete zaehlen dazu. Sortiert
  nach Namen.
- **Speed-Badge** — typische Geschwindigkeit der Stellenverarbeitung
- **Health-Status** — Auto-Reactivate-Backoff (24h/48h/72h/168h) nach
  silent failures (#590)
- **Empfehlung pro Cluster** — passende Quellen fuer dein
  [Profile-Cluster](Profile-Cluster) sind hervorgehoben. Eine defekte
  Quelle wird nicht empfohlen, sondern unter der Empfehlung benannt, und
  der Aktivieren-Knopf aktiviert alle fehlenden in einem Schritt (v1.7.105).

Tote Scraper werden NICHT heimlich entfernt sondern ausgegraut mit
klarer Erklaerung warum sie nicht laufen. **Eine als defekt markierte
Quelle ist nie ausgewaehlt** — auch nicht in der gespeicherten Auswahl.
War sie angehakt, bevor sie als defekt markiert wurde, nimmt PBP sie beim
naechsten Oeffnen der Liste oder beim naechsten Suchlauf heraus (v1.7.105,
#1039; vorher blieb sie gespeichert, ihr Haken erschien leer und gesperrt,
und jeder Suchlauf uebersprang sie erneut).

### Fahrstrecke und Fahrzeit (v1.7.94, #950)

Die Karte nimmt einen kostenlosen Schluessel von OpenRouteService
entgegen. Damit rechnet PBP echte Fahrstrecken und Fahrzeiten statt der
Luftlinie — Details unter [Stellen → Entfernung](Tab-Stellen).

- **Speichern & testen** — der Schluessel wird nur gespeichert, wenn eine
  Probeanfrage gelingt. Ein abgelehnter Schluessel, ein erschoepftes
  Kontingent und ein nicht erreichbarer Dienst werden unterschieden.
- **Anzeige** — ob ein Schluessel eingerichtet ist, wie viele Anfragen
  heute verbraucht sind und wie viele Routen zwischengespeichert sind.
  Den Schluessel selbst zeigt PBP nie wieder an.
- **Entfernen** — PBP rechnet danach wieder mit der Luftlinie, und zwar
  auch fuer Stellen, an denen schon eine Fahrstrecke steht: Score,
  Scoring-Regler und Auto-Aussortierung nehmen sie ohne Schluessel nicht
  mehr (seit v1.7.100, #1037 — vorher rechneten sie still weiter mit
  ihr). Angezeigt bleibt die gespeicherte Fahrstrecke. Die schon
  gespeicherten Scores zieht `scores_neu_berechnen()` nach.

## 1a. Ordner fuer Dokumente und Vorlagen (Reiter Ordner)

Seit v1.7.59 ([#973](https://github.com/MadGapun/PBP/issues/973)) legst du
selbst fest, **wohin** PBP schreibt und **woher** es dein Layout nimmt.
Beide Felder stehen im Reiter **Ordner** (bis v1.7.135 unter System), beide sind optional.
Ab 1.8.0 stehen dieselben Felder auch unter **Erweitert › Speicher & Downloads** in der Karte „Deine eigenen Ordner“
([#1173](https://github.com/MadGapun/PBP/issues/1173)) — dort siehst du daneben, wie viel im Ordner liegt, und kannst ihn öffnen
(siehe [Speicher & Downloads](Speicher-und-Downloads)). Es ist dieselbe Einstellung.

### Ausgabe-Ordner

Leer bedeutet: alles wie bisher, PBP schreibt in seinen eigenen
Datenordner. Ist ein Ordner gesetzt, landen **Lebenslauf, Anschreiben,
Fachprofil, Bewerbungsbericht, Profil-Report und Profil-Sicherung**
direkt dort — kein Umkopieren mehr, und die Antwort nennt immer den
tatsaechlichen Pfad.

Drei Dinge, die PBP dabei bewusst **nicht** tut:

* **Den Ordner anlegen.** Ein Pfad, den es nicht gibt, wird abgewiesen
  und nicht gespeichert. Sonst wuerde ein Tippfehler still zu einem
  neuen Ordner, und deine Unterlagen laegen ab dann dort.
* **Stillschweigend umleiten.** Ist dein Ordner gerade weg (externe
  Platte, Netzlaufwerk), schreibt PBP in den Datenordner und **sagt
  das**. Die Einstellung bleibt bestehen.
* **Ihn beim Datenumzug mitnehmen.** Der eigene Ordner und das
  PBP-Datenverzeichnis ([#791](https://github.com/MadGapun/PBP/issues/791))
  sind zwei verschiedene Orte und werden getrennt gefuehrt.

### Vorlagen-Ordner

Legst du dort eine dieser Dateien ab, baut PBP das jeweilige Dokument
**auf ihrer Grundlage**:

| Datei | gilt fuer |
|---|---|
| `lebenslauf.docx` | Lebenslauf und angepasster Lebenslauf |
| `anschreiben.docx` | Anschreiben |
| `fachprofil.docx` | Fachprofil & Referenzprojekte |

Uebernommen werden **Schriften, Formatvorlagen, Seitenraender sowie Kopf-
und Fusszeilen**. Der *Text* der Vorlage kommt nicht mit — sonst begaenne
dein Lebenslauf mit fremden Saetzen. Auch die Namen `vorlage_lebenslauf.docx`
und `lebenslauf_vorlage.docx` werden erkannt; Gross- und Kleinschreibung
ist egal.

Fehlt eine Datei, gilt fuer dieses Dokument das eingebaute Layout — du
kannst also mit einer Vorlage anfangen. Eine Datei, die `.docx` heisst
und keine ist, kostet die Vorlage und **nicht** den Export: PBP baut das
Dokument mit dem eingebauten Layout und schreibt in die Antwort, warum.

Der Download-Knopf im Dashboard nimmt dieselbe Vorlage wie der Weg ueber
Claude — dasselbe Dokument sieht nicht verschieden aus, je nachdem wo du
geklickt hast.

Ueber Claude: `ablage_ordner` (ohne Argument anzeigen, sonst `"ausgabe"`
oder `"vorlagen"` plus Pfad; `-` setzt zurueck).

## 2. Lokale KI

Verwaltung der lokalen AI (Ollama).

- **Modell-Auswahl** mit Pull-Buttons fuer empfohlene Modelle (seit v1.7.150 mit
  Fortschrittsbalken: Prozent und ein Satz, was gerade passiert; kein Abbruch
  mehr nach zehn Minuten)
  (kleinere = schneller, groessere = praeziser)
- **Health-Check** — Modell installiert? Ollama erreichbar?
- **Aktiviert / Pausiert / Off** als drei klare Zustaende
- **Routing-Tabelle** — pro LLM-Task einstellbar (lokal / Claude / manuell)
  — siehe [#425](https://github.com/MadGapun/PBP/issues/425) fuer Details
- **Ollama mit PBP starten** ([#1001](https://github.com/MadGapun/PBP/issues/1001),
  seit v1.7.58) — **Vorgabe AUS.** Ist der Schalter an, faehrt PBP beim
  eigenen Start auch Ollama hoch; die lokale KI steht damit nach einem
  Neustart des Rechners bereit, ohne dass jemand das Dashboard oeffnen und
  "Ollama starten" druecken muss. Drei Dinge dazu:

  * Die Einstellung liegt am **Profil**, nicht im Browser — sie gilt auch,
    wenn PBP ueber Claude Desktop startet und niemand das Dashboard sieht.
  * Der Autostart greift nur, wenn die lokale KI auf **aktiv** steht. Bei
    "aus" oder "pausiert" startet PBP nichts und sagt das auch — ein Dienst,
    den du gerade abbestellt hast, soll keinen Arbeitsspeicher belegen.
  * Ob Ollama mit PBP endet, stellst du darunter ein (siehe naechster Punkt).

  Ueber Claude: `ollama_autostart` (ohne Argument anzeigen, sonst `"an"` /
  `"aus"`). PBP **installiert** Ollama nicht — dafuer gibt es weiterhin
  ollama.com/download.
- **Ollama beenden** ([#1086](https://github.com/MadGapun/PBP/issues/1086),
  seit v1.7.130) — Ollama haelt das Modell im Arbeitsspeicher, auch wenn
  du PBP stundenlang nicht benutzt. Drei Wege:

  * **Ollama jetzt beenden** — Knopf mit Rueckfrage.
  * **Desktop-Verknuepfung anlegen** — legt "Ollama beenden" auf den
    Desktop; ein Doppelklick fragt noch einmal (J/N) und beendet dann.
  * **Beim Beenden von PBP:** weiterlaufen lassen (Vorgabe) / beenden,
    wenn PBP es gestartet hat / immer beenden. "Immer" fragt beim
    Einschalten nach — PBP endet meist mit Claude Desktop, und dann kann
    niemand mehr antworten. "Wenn PBP es gestartet hat" laesst ein
    Ollama stehen, das schon vorher lief.

  Unter Windows wird auch die Ollama-Tray-App beendet, sonst startet sie
  den Dienst gleich wieder. Laeuft Ollama unter Linux als Systemdienst,
  sagt PBP das und nennt den Befehl. Ueber Claude:
  `ollama_beenden(aktion="anzeigen"|"jetzt"|"beim_pbp_ende"|"verknuepfung")`.

### Elwosa-Section (#599)

Hier konfigurierst du die Live-Statusanzeige der lokalen AI in der
linken Sidebar:

- **Aktiv / Aus** Toggle
- **Frequenz-Slider** — ruhig / standard / aktiv / unbegrenzt
- **Tonfall-Modus** — standard / sachlich / humorvoll / minimal / aus
- **Trigger-Klassen** — Idle, Welt-Bezug, Tipps, Easter Eggs einzeln
  abschaltbar
- **Power-User-Optionen** (collapsed) — Cooldown-Sekunden,
  Comment User Actions
- **Pending Lines** — von Claude vorgeschlagene neue Linien
  (akzeptieren / verwerfen)

Mehr Details: [Elwosa](Elwosa).

### Fragen zur Bedienung: Kurzantwort (Beta, ab 1.8.0, #1233)

Die Hilfe ([Dashboard](Dashboard), Hilfe & Support › Frag mich) zeigt zu jeder Frage Karten mit Quelle. Wenn du magst, formuliert die lokale KI darüber eine **kurze Antwort**. Der Schalter **„Kurzantwort von der lokalen KI formulieren lassen“** steht unter Einstellungen › Lokale KI, trägt das Kennzeichen *Beta* und ist **aus**, solange du ihn nicht einschaltest. Darunter steht ein Satz zum Zustand der lokalen KI („Die lokale KI ist bereit.“, „Die lokale KI ist pausiert.“).

- Die KI darf nur umformulieren, was in den drei besten Abschnitten steht. Die Antwort muss eine der Quellen nennen und darf keine Adresse, keinen Befehl und keinen Menüpfad erfinden, sonst bleibt es bei den Karten.
- Zu einem unsicheren Treffer wird nie formuliert.
- Frage und Text bleiben auf deinem Rechner, und nichts wird gespeichert.
- Aus ist die Vorgabe, weil die Suche auf neue Fragen in Alltagssprache den richtigen Abschnitt nur in rund drei von vier Fällen unter die ersten drei bringt: ein Modell, das aus einem falschen Abschnitt eine glatte Antwort baut, wäre schlimmer als eine Karte, die ihre Quelle nennt.

## 2a. Claude (Cloud) (v1.7.135, H25)

Gespeichert wird lokal auf deinem Rechner; was du mit Claude bearbeitest,
geht an Anthropic — dein Profil samt Adresse und Geburtsdatum, der Text
deiner Dokumente, Anzeigentexte und Notizen. In diesem Reiter legst du
fest, welche Bereiche Claude bearbeiten darf (Jobsuche,
Dokumentenanalyse, Stellenanalyse, Bewerbungserstellung, Coaching,
Ersterfassung, Hinweise). Ist ein Schalter aus, gibt PBP für diesen
Bereich nichts an Claude weiter; das Werkzeug sagt das und nennt, wo es
geht, einen Weg ohne KI. Bis v1.7.134 standen die Schalter unter
„Lokale KI“, und die Dokumentenauswertung lief an ihnen vorbei.

**Was ein Schalter sperrt (ab v1.8.0, #1147):** die Funktionen, mit denen Claude etwas auslöst (Jobsuche starten, Dokumente analysieren, Stelle bewerten, Anschreiben erzeugen …) —
und bei „Dokumentenanalyse“ auch die Werkzeuge, die Dokument- und Mailtexte liefern: `dokument_lesen`, `emails_anzeigen`, `dokumente_zur_analyse`. Sie sagen das und nennen den Weg.
**Bewusst frei** bleiben Profil, Bewerbungen und Stellen (`profil_zusammenfassung`, `bewerbung_details`, `interview_reflexion_lesen`): ohne sie arbeitet fast nichts mehr. Wer gar nichts
weitergeben will, trennt PBP in Claude Desktop.

## 3. Automatik

Konfiguration der **Auto-Engine**:

- `expire_default_days` — wann Bewerbungen auf `abgelaufen` gehen
- `expire_eingangsbestaetigung_days` — kuerzere Frist fuer Inbox
- `followup_default_days` — Tage bis automatischer Nachfass-Plan

### Die Aufräum-Runde läuft einmal am Tag von selbst (v1.8.0, #1139)

Bis v1.7.157 lief die Runde nur auf Knopfdruck, obwohl die Oberfläche anderes versprach. Ab 1.8.0 stößt der Planer sie einmal am Tag an (90 Sekunden nach dem Start fällig,
solange Claude Desktop oder das Dashboard läuft). Die erste Erinnerung zu einer Bewerbung entsteht weiter schon beim Absenden.

| Schritt | Von selbst? |
|---|---|
| Nachfass-Erinnerungen nachlegen, überholte schließen | ja |
| Fehlende Anzeigentexte nachladen (bis 16 je Lauf, feste Reihenfolge) | ja |
| Prüfen, ob Anzeigen noch bestehen (bis 25 je Lauf) | ja |
| Mails und Dokumente einordnen, Muster lernen | ja, mit den Schranken der lokalen KI und des Lernens |
| **Bewerbungen ohne Antwort auf „abgelaufen“ setzen** | **nur mit dem Schalter** „Beim täglichen Lauf von selbst abschließen“ (Vorgabe **aus**) |

- **Intervall:** Täglich (Vorgabe), alle 3 Tage, wöchentlich, alle 2 Wochen, monatlich oder Aus.
- **„Jetzt prüfen“** läuft sofort und schließt immer ab. „Letzter Lauf“ nennt, ob er von selbst oder per Knopf kam.
- **Eine Runde zur Zeit:** Knopf und Planer teilen eine Sperre; läuft schon eine, sagt der Knopf das.
- **Spur:** jeder automatische Lauf steht als Hintergrundlauf „aufraeumen“ mit Ergebnis (oder Fehlertext) in der Datenbank.
- **In Claude:** `automatik_status` zeigt Intervall, letzten und nächsten Lauf und den Schalter; `automatik_setzen(aufraeumen_intervall_tage=…, bewerbungen_abschliessen=…)` stellt sie.

**Nachladen und Prüfen in fester Reihenfolge:** nie versuchte Stellen zuerst, dann die am längsten wartende; der Fehlzähler (drei Fehlversuche = Pause) verfällt nach 14 Tagen. Ein
Netzfehler zählt nicht gegen die Stelle; drei in Folge beenden den Lauf. Bis v1.7.157 nahm das Nachladen die ersten 24 Stellen nach Zeilennummer: standen die im Backoff, kamen die
übrigen nie dran.

Dazu: Status-Anzeige aller 9 Auto-Engine-Steps (Expire, Followup,
Mail-Klassifikation, Doku-Klassifikation, Pattern-Analyse,
Scraper-Probe, Contact-Extract, Refetch-Beschreibungen, Elwosa).

### Automatik im Hintergrund — Scheduler (#677/#678, beta.94)

Eigene Karte „Automatik im Hintergrund" mit zwei Tasks, deren Intervall du
frei waehlst (Aus / Taeglich / Alle 3 Tage / Woechentlich / Alle 2 Wochen /
Monatlich). Je Task: Anzeige „letzter / naechster Lauf" + ein **Jetzt-Button**.

- **Interne Jobsuche** (#678) — startet die Suche nach Zeitplan, aber **nur
  auf den internen Scraper-Quellen**. Login-/Browser-Quellen (LinkedIn,
  StepStone, XING, Indeed, ...) bleiben aussen vor und werden weiter manuell
  ueber die Chrome-Extension angesteuert.
- **Ollama lernt** (#677) — stoesst die Pattern-/Doku-Analyse periodisch an
  (der bisher nur manuelle „Sofort-Lauf"). Greift nur, wenn der Lern-Modus
  (Datenschutz-Tab) an ist und eine lokale AI laeuft.

> **Wichtig:** Der Scheduler laeuft im MCP-Server — also **nur, solange
> Claude Desktop offen ist** (kein Windows-Dienst rund um die Uhr). Ist
> Claude Desktop aus, ruht die Automatik und holt faellige Laeufe beim
> naechsten Start nach.

Ueber Claude steuerbar: `automatik_status`, `automatik_setzen(jobsuche_
intervall_tage=..., lernen_intervall_tage=..., aufraeumen_intervall_tage=...,
bewerbungen_abschliessen=...)`.

### Zwei PBP-Fenster teilen sich das Dashboard nicht (v1.7.148, #1155)

Das Dashboard und mit ihm die Automatik (tägliche Sicherung, geplante
Suche, Lernen) gehören dem Prozess, der Port 8200 zuerst bekommt. Hast du
das eigenständige Dashboard über die Desktop-Verknüpfung geöffnet, während
Claude Desktop startete, läuft beides dort; der Claude-Prozess startet es
nicht doppelt. Bis v1.7.147 blieb er danach für immer ohne — schloss man das
andere Fenster, gab es bis zum Neustart von Claude Desktop weder Dashboard
noch Sicherung. Jetzt sieht er alle fünf Minuten nach und übernimmt beides,
sobald der Port frei ist. `pbp_diagnose` nennt, wer das Dashboard hält.

## 4. Ablehnungsgründe (#663, beta.85/90; bis v1.7.135 „Bewertung“)

**Ab 1.8.3: auch Standardgründe lassen sich abschalten.** Neben jedem Grund steht **„Abschalten“**. Ein abgeschalteter Grund steht in keiner
Auswahl mehr: nicht beim Aussortieren, nicht für Claude, nicht für die Automatik und nicht für eigene Regeln. Stellen, die schon so aussortiert
sind, bleiben, wie sie sind; PBP sagt dir beim Abschalten, wie viele es sind. **„Wieder einschalten“** holt den Grund zurück. Nur
**„Sonstiges“** bleibt immer an — für alles, was in keinen anderen Grund passt. Nennt Claude einen Grund, der abgeschaltet ist oder nicht in
der Liste steht, wird nichts aussortiert, und Claude bekommt die gültige Liste. Hattest du früher einen Standardgrund gelöscht und sind noch
Stellen damit aussortiert, steht er nach dem Update abgeschaltet da. Ein Standardgrund, den du nie hattest, steht eingeschaltet da: schalte
ihn ab, wenn er für dich nie ein Grund ist.

**Ab 1.8.4: alle Standardgründe auf einmal zurückholen.** Unter der Liste steht **„Standardgründe wiederherstellen“**. Der Knopf zeigt
zuerst, was zurückkommt und was wieder eingeschaltet wird; geändert wird erst, wenn du **„Wiederherstellen“** klickst. Deine eigenen
Gründe bleiben, wie sie sind, und ein Grund, den du schon in anderer Schreibweise hast, kommt nicht doppelt. Du kannst auch Claude
bitten: *„Hol die Standard-Ablehnungsgründe zurück.“*


Hier verwaltest du, mit welchen Gruenden Stellen als „passt nicht"
aussortiert werden. Standardmaessig gibt es eine feste Whitelist
(`zu_weit_entfernt`, `gehalt_zu_niedrig`, `falsches_fachgebiet`, ...) —
dieser Tab macht sie **editierbar**:

- **Liste aller Gruende** — sortiert nach Haeufigkeit, mit Nutzungs-Zaehler
  (`12x`) und Badge **eigen** fuer selbst angelegte.
- **Umbenennen** (Stift, beta.92) — z.B. um einen Tippfehler zu
  korrigieren. Die bereits so aussortierten Stellen werden **mitgezogen**
  (der falsche Wert verschwindet aus den Daten). Triffst du dabei den
  Namen eines schon vorhandenen Grunds, werden beide zusammengefuehrt.
- **Deaktivieren / Aktivieren** — ein Klick. Deaktivierte Gruende
  bleiben in der **Statistik erhalten**, werden Claude aber nicht mehr
  vorgeschlagen (`is_active=0`). Du bekommst jetzt ein Toast-Feedback.
- **Loeschen** (Papierkorb, beta.92) — entfernt den Grund ganz. Sind ihm
  schon Stellen zugeordnet, fragt ein Dialog, welchem **anderen** Grund
  diese Stellen kuenftig zugeordnet werden (Default `sonstiges`) — so
  bleibt keine Stelle ohne gueltigen Grund.
- **Neuer Grund** — Eingabefeld (snake_case empfohlen, z.B.
  `kein_homeoffice`) + „Hinzufuegen".

**Warum das wichtig ist:** Claude darf sich **keine** eigenen
Ablehnungsgruende ausdenken (das verfaelscht Statistik und Lerneffekt).
Es nutzt ausschliesslich die aktive Whitelist. Mit diesem Editor
erweiterst **du** die Whitelist kontrolliert — Claude uebernimmt deine
aktiven Gruende automatisch aus der `verfuegbare_gruende`-Antwort von
`stelle_bewerten`.

REST/MCP: `GET/POST /api/dismiss-reasons`, `PATCH /api/dismiss-reasons/{id}`
(umbenennen mit Cascade / `is_active`), `DELETE /api/dismiss-reasons/{id}`
(Body `reassign_to`). MCP: `ablehnungsgrund_anlegen`, `_umbenennen`,
`_aktivieren_setzen`, `_loeschen` (beta.92), `ablehnungsgruende_anzeigen`.

## 4a. Erweiterungen: optionale Zusatzprogramme (ab 1.8.0, #751, #1130, #1152)

Unter *Einstellungen › Erweitert › Erweiterungen* steht der Abschnitt **Optionale Komponenten**. Das sind Zusatzprogramme, die PBP-Funktionen
freischalten, zum Beispiel die **Texterkennung (Tesseract)** für gescannte PDFs und der **Browser (Playwright/Chromium)** für Quellen, die ohne
echten Browser nicht lesbar sind. Darunter stehen die **gekoppelten Plugins** (siehe [Plugins](Plugins)).

- **Nichts wird ohne deine Zustimmung heruntergeladen.** Größe und Lizenz stehen bei jedem Eintrag; geladen wird erst, wenn du auf *Herunterladen &
  installieren* klickst.
- **Jeder Installer wird gegen eine Prüfsumme geprüft** (SHA-256). Ist für ihn keine hinterlegt, **lädt PBP gar nicht erst** und sagt es. Dasselbe
  gilt für die Sprachdaten der Texterkennung (`deu`, `eng`, `osd`): sie kommen aus einer festen Fassung (einem Commit, nicht aus einem wandernden Zweig),
  jede Datei wird vor dem Ablegen geprüft, und eine Datei, deren Summe nicht stimmt, wird verworfen und nicht benutzt (#1165). Der Browser kommt über den
  eigenen Installer von Playwright.
- **Kein Administrator nötig.** PBP startet das Setup der Texterkennung ohne Abfrage; es installiert dann „nur für dich“ nach
  `%LOCALAPPDATA%\Programs\Tesseract-OCR` (nicht nach `Program Files`). PBP merkt sich den Ort; die Größe steht unter
  [Speicher & Downloads](Speicher-und-Downloads). Das deutsche Sprachpaket (rund 2 MB) kommt dabei mit. Der Browser kommt über den eigenen
  Installer von Playwright.
- **Schon installiert?** PBP erkennt Programme im Suchpfad und in den üblichen Ordnern selbst (Anzeige *Extern gefunden*) und fasst sie nie an. Liegt
  das Programm woanders, trägst du den Pfad unter *Pfad übernehmen* ein.
- **Entfernen** löscht nur, was PBP selbst installiert hat: die Texterkennung mit dem eigenen Deinstallationsprogramm ihres Setups — im Dashboard
  über *Entfernen* und im Deinstaller von PBP (er nennt sie in der Liste am Anfang). Eine Tesseract-Installation, die du selbst angelegt hast,
  bleibt unangetastet. Wo die Dateien liegen und wie viel Platz sie belegen, zeigt [Speicher & Downloads](Speicher-und-Downloads).

### Wenn eine Installation nicht klappt

PBP räumt dann selbst auf: die heruntergeladene Installationsdatei (bei Tesseract rund 55 MB) wird in jedem Fall wieder gelöscht, auch nach einem
Abbruch. Unter *Letzter Versuch fehlgeschlagen* steht der Grund:

| Meldung | Bedeutung | Was du tun kannst |
|---|---|---|
| *Für diese Komponente ist keine Prüfsumme hinterlegt …* | PBP lädt nichts, dessen Echtheit es nicht prüfen kann. | Melde es (Hilfe › Melden); bis dahin das Programm von Hand installieren und den Pfad eintragen. |
| *Das Setup wollte Administratorrechte, und die gibt es hier nicht …* | Selten: eine Richtlinie deines Rechners lässt das Setup auch ohne Abfrage nicht zu. | Tesseract selbst installieren (oder von der Administratorin einrichten lassen) und den Pfad zur `tesseract.exe` unter *Pfad übernehmen* eintragen. |
| *Checksum-Prüfung fehlgeschlagen — Download verworfen.* | Die Datei ist beschädigt oder verändert angekommen. PBP hat sie gelöscht und nicht benutzt. | Noch einmal versuchen. |
| *Checksum-Prüfung fehlgeschlagen — der Download wird nicht verwendet. Die Datei ließ sich gerade nicht löschen …* | Wie oben, aber etwas hält die Datei fest (oft ein Virenscanner). | Nichts: PBP entfernt sie beim nächsten Versuch oder Start. |
| *Download unvollständig (… von … Bytes)* | Die Verbindung ist mittendrin abgerissen. | Noch einmal versuchen. |
| *Installer-Exit-Code …* | Der Installer selbst ist gescheitert. | Das Programm von Hand installieren und den Pfad eintragen. |

Bricht PBP mitten in einer Installation ab (Absturz, Rechner aus), bleiben Reste höchstens bis zum nächsten Start liegen. Dann räumt PBP sie weg,
**nie** während eine Installation läuft.

## 5. System

**Health-Dashboard**:

- Versionsinformationen (PBP, Schema, Build)
- Systemstatus, MCP-Heartbeat
- Speicherverbrauch und Datenbankgroesse

**Expertenmodus** (v1.7.135, H21) — Vorgabe aus. Eingeschaltet sieht
Claude zusätzlich rund zwanzig Werkzeuge für Reparaturen, Nachziehläufe
und die Diagnose von PBP selbst. Im Bewerbungsalltag brauchst du sie
nicht; siehe [MCP-Tools](MCP-Tools).

## 6. Erscheinungsbild

Theme- und Farb-Anpassung:

- **Modus** — `System` / `Hell` / `Dunkel`
- **Farb-Schema** (seit v1.7.0-beta.57 / [#626](https://github.com/MadGapun/PBP/issues/626)) —
  vier vorbelegte Presets als Quick-Apply-Buttons:
  - **PBP Standard** — Original-Schema mit teal/amber/coral/sky
  - **Modern Blau** — kuehler Blauton, ruhiger fuer lange Sessions
  - **Warm Sand** — warme Erdtoene, weicher Kontrast
  - **High Contrast** — maximaler Kontrast, fuer Sehschwache

  Seit v1.7.137 (G71) erreicht jede Voreinstellung in beiden Modi fuer
  Lesetext mindestens 4,5:1 — ein Test prueft das bei jedem Release. Eigene
  Farben im Editor bleiben, wie du sie gesetzt hast.
- **Custom Theme Editor** — jeder der 10 Color-Tokens
  (shell/panel/ink/muted/line/teal/amber/coral/sky/...) ist einzeln
  per Color-Picker einstellbar fuer Hell- und Dunkel-Modus getrennt.
  Persistenz im `localStorage` (kein Server-Roundtrip).
- **Zuruecksetzen** — fuer einzelne Modi oder komplett

Custom-Overrides ueberschreiben Preset-Werte pro Token (Mischbetrieb
erlaubt — du kannst z.B. "Modern Blau" waehlen und dann nur den
`teal`-Akzent eigen einstellen).

## 7. Datenschutz

![Datenschutz](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/08b_datenschutz.png?v=181)

Volle Transparenz ueber den Umgang mit deinen Daten:

- **Datenfluss-Uebersicht** — was lokal, was via API, was extern
- **Speicherorte** — alle Pfade + Groessen
- **Telemetrie-Sharing** (opt-in, wochenweise) — anonymisierte Pattern
  zur Verbesserung der Lern-Algorithmen ([#594](https://github.com/MadGapun/PBP/issues/594) Stufe 5)

Gespeichert wird lokal auf deinem Rechner; was du mit Claude bearbeitest,
geht an Anthropic. Die Übersicht nennt dazu die übrigen Dienste:
Jobbörsen (bei einer Suche), JobSpy, OpenStreetMap Nominatim (Orte für
die Entfernung), OpenRouteService (Fahrstrecken, nur mit eigenem
Schlüssel) und die anonyme Update-Prüfung bei GitHub und elwosa.de.
Telemetrie gibt es nur mit ausdrücklicher Zustimmung.

> **Telemetrie ueber Claude steuerbar (beta.93):** Stand abfragen mit
> `telemetrie_status`, an/aus mit `telemetrie_setzen(aktiv=False)`. Das ist
> auch der Recovery-Pfad, falls der Datenschutz-Tab mal nicht erreichbar
> ist. Seit beta.93 faengt ausserdem eine App-weite Fehlergrenze einen
> einzelnen Tab-Absturz ab — die Sidebar bleibt immer bedienbar (#676).

## 8. Logs

Einsicht in die Runtime-Logs. Hilfreich zur Fehlersuche.

## 9. Gefahrenzone

Seit **v1.7.85** zwei Karten statt vier: **Daten loeschen** und
**PBP komplett deinstallieren**.

### Daten loeschen (v1.7.85, #1025/#1024)

**Zahlen (ab 1.8.0, #1170 U9):** Die Vorschau zählt nur, was du angelegt oder verstellt hast. Was PBP selbst mitbringt (Kontaktkategorien, Ablehnungsgründe, Regler, Vermerke des Programms), steht als „ohne N mitgelieferte Vorgaben“ daneben und geht beim Leeren mit. Vorher zeigte eine frische Installation „Bewerbungen: 7 Datensätze“.

Vorher standen hier drei Karten, von denen zwei sich fast gleich
beschrieben und sehr Verschiedenes taten: „Alle Daten loeschen (DSGVO)"
loescht die **Datei**, der Factory Reset loescht **Zeilen**. Als Nutzer
war das aus den Beschreibungen nicht abzuleiten.

Jetzt steht die Frage vorn, die man sich tatsaechlich stellt: **was
soll weg?**

**Erstens der Modus** — zwei Faelle, die einander ausschliessen:

| Modus | Was passiert |
|---|---|
| **Ausgewaehlte Bereiche leeren** | Entfernt Zeilen. Die Datenbankdatei bleibt bestehen. |
| **Alles unwiderruflich loeschen (DSGVO)** | Loescht die Datenbankdatei und die Ordner `dokumente` und `export` — auch verwaiste Dateien, die in keiner Tabelle stehen. |

Es ist bewusst ein **Umschalter und keine Checkbox**. Eine
DSGVO-Checkbox, die beim Anhaken alle anderen zwangsweise mitsetzt,
ueberschriebe die Auswahl — und die vollen Haekchen behaupteten dann
etwas Falsches, denn geloescht werden in dem Fall nicht die Bereiche,
sondern die Datei. Im DSGVO-Modus ist die Bereichsliste deshalb
**gesperrte Anzeige der Folge**, keine Auswahl.

**Zweitens das Profil.** Alle vorhandenen Profile stehen zur Auswahl,
nicht nur das aktive — oder „Alle Profile".

**Drittens die Bereiche.** Sechs Stueck, einzeln waehlbar und in einem
Vorgang kombinierbar:

| Bereich | Was drinsteht |
|---|---|
| **Profil** | Lebenslauf: Stationen, Projekte, Ausbildung, Kompetenzen |
| **Bewerbungen** | Bewerbungen samt Verlauf, Terminen, Aufgaben und Kontakten — enthaelt Namen und Mailadressen Dritter |
| **Stellen** | Der Stellen-Bestand samt Fundstellen |
| **Dokumente** | Hochgeladene Dokumente samt Versionen und Extraktionsverlauf, inklusive der Dateien auf der Platte |
| **Einstellungen** | Suchkriterien, Scoring-Regler, Blacklist, eigene Ablehnungsgruende, Quellen |
| **Gelerntes und Protokolle** | Aktivitaetsprotokoll, abgeleitete Erkenntnisse, Quellen-Gesundheit, Elwosa-Verlauf |

Welche Tabelle in welchen Bereich gehoert, ist nicht aufgezaehlt,
sondern aus dem Schema **abgeleitet** (seit v1.7.81, #1025 Stufe 1).
Ein Guard haelt jede Tabelle der Datenbank dagegen — eine neue Tabelle
kann also nicht mehr still liegen bleiben.

**Jeder Bereich nennt seine Zahl, bevor etwas passiert**, dazu die
Dateien auf der Platte und die Verweise, die dabei hängend werden.

> **Geteilte Bereiche sind gekennzeichnet.** Dreizehn Tabellen gelten
> fuer **alle** Profile (Quellen, Einstellungen, Protokolle). Beim
> Leeren eines EINZELNEN Profils bleiben sie unangetastet, und die
> Karte sagt, welche das sind.

**Bestaetigungswort: `LOESCHEN`** — in beiden Modi. Es wird am Server
geprueft, nicht nur am Knopf.

### Nur den Stellen-Bestand leeren (#1024)

Das ist jetzt der Bereich **Stellen**, allein angehakt. Profil,
Positionen, Kompetenzen, Ausbildung, Dokumente, Bewerbungen, Kontakte,
Suchkriterien und Scoring-Regler bleiben unveraendert.

Die Vorschau trennt dabei **aktiv** und **aussortiert**, und das hat
einen Grund: mit den aussortierten Stellen verschwinden auch die
**Lernsignale** — Ablehnungsgruende, Wiedergaenger-Muster,
Kalibrierung. Einer Gesamtzahl sieht man das nicht an.

Bewerbungen, die auf eine entfernte Stelle verweisen, bleiben nutzbar;
der Verweis wird haengend und laesst sich mit
`verwaiste_stellenrefs_bereinigen` aufraeumen.

### Ueber Claude

> *„Was wuerde passieren, wenn ich meine Stellen loesche?"*
> *„Leere den Stellen-Bestand von Profil X"*

`daten_bereiche_anzeigen` liefert dieselbe Vorschau, und
`daten_bereiche_leeren` braucht dasselbe Bestaetigungswort.

### PBP komplett deinstallieren (v1.7.0-beta.43)

Tippe `DEINSTALLIEREN`. Startet den Deinstaller als eigenen Prozess in
einem eigenen Konsolen-Fenster — der kann den Dashboard-Python gleich
gefahrlos beenden und alles aufraeumen (Programmdateien,
Registry-Eintrag, Desktop-Verknuepfung, MCP-Eintrag in Claude).

**NICHT mit-deinstalliert** — sichtbarer Hinweis in der Card:
- **Claude Desktop** (eigenstaendige App)
- **Ollama** (eigenstaendige App)
- **System-Python** (eigene Installation neben PBP)


## Mit Claude

> *„Welche Quellen sind aktiv?"*
> *„Lokale AI Status"*
> *„Elwosa Frequenz auf ruhig setzen"*
> *„Welche Auto-Engine-Steps sind heute gelaufen?"*
> *„Leg einen Ablehnungsgrund 'kein_homeoffice' an"*
> *„Welche Ablehnungsgruende habe ich aktiv?"*


## Gefahrenzone: Deinstallation (v1.7.35, #975)

Der Abschnitt *PBP komplett deinstallieren* nennt seit v1.7.35, was auf
**deinem** System passiert — vorher versprach er auf jeder Plattform
Registry-Eintrag und Desktop-Verknuepfung, die es nur unter Windows
gibt, und ausserhalb von Windows endete der Knopf in einer
Fehlermeldung mit einem Repo-Pfad.

- **Windows:** Programmdateien, Registry-Eintrag, Desktop-Verknuepfung,
  MCP-Eintrag, nachinstallierte Komponenten.
- **macOS/Linux:** MCP-Eintrag, Datenverzeichnis (auf Nachfrage),
  Chromium-Cache (auf Nachfrage).

Findet PBP kein Terminal zum Oeffnen, zeigt es den fertigen Befehl zum
Kopieren statt einer Absage. Alternativ liegt im PBP-Ordner
`DEINSTALLIEREN.bat` bzw. `DEINSTALLIEREN.command` zum Doppelklicken.

Siehe [Installation](Installation#pbp-wieder-entfernen).

## Woher PBP von neuen Versionen erfaehrt (v1.7.122, #1069)

> **Ab 1.8.0** kann PBP die neue Version auch selbst installieren: [Updates](Updates). Was hier steht (die Prüfung auf GitHub), bleibt die Grundlage.

Die Update-Pruefung fragte bis v1.7.121 ausschliesslich GitHub. Faellt
diese Quelle weg — Umzug der Entwicklung, geaendertem Pfad —, blieb die
Anzeige stumm: dauerhaft „aktuell", ohne dass jemand merkt, dass gar
nicht mehr nachgesehen wird.

Seit v1.7.122 fragt PBP mehrere Quellen nacheinander und sagt, was dabei
herauskam:

* Welche Quellen gefragt werden, steht in der Einstellung
  `update_quellen` — nicht mehr fest im Programm.
* Antwortet eine Quelle mit einer eigenen Wartezeit, gilt sie statt der
  festen Stunde.
* Deine **Linie** zaehlt: wer auf 1.7 sitzt, bekommt keine 1.8-Beta als
  Update angeboten.
* **Antwortet keine Quelle, sagt PBP „Stand unbekannt"** samt Zeitpunkt
  — statt stillschweigend zu behaupten, alles sei aktuell.

### Nach einem Netzfehler fragt PBP bald noch einmal (v1.7.144, #1134)

Bis v1.7.143 merkte sich PBP auch ein gescheitertes Nachsehen eine ganze
Stunde lang, und die Seite fragte nur einmal beim Laden. Ein einziger
Netzfehler beim Start — das Netz war noch nicht bereit — ließ „Update-Stand
unbekannt“ deshalb stundenlang stehen, obwohl die neue Version längst auf
GitHub lag.

Seit v1.7.144:

* **Ein Fehlschlag gilt nur kurz:** zwei Minuten, bei Wiederholung länger
  (höchstens 15 Minuten). Ein Erfolg bleibt eine Stunde gemerkt.
* **Die Seite fragt von selbst wieder,** solange das Dashboard offen ist:
  bald nach einem Fehlschlag, sonst stündlich. Eine Version, die erst später
  erscheint, siehst du auch ohne Neuladen.
* **Jetzt prüfen:** Steht in der Seitenleiste „Update-Stand unbekannt“,
  gibt es daneben den Knopf **Jetzt prüfen**. Er fragt sofort (nicht öfter
  als alle 15 Sekunden). Hältst du die Maus über den Hinweis, steht dort der
  Grund („github: keine Verbindung“) und wann PBP wieder fragt.
* Ist die Prüfung wieder gelungen und es gibt nichts Neues, verschwindet
  „unbekannt“ von selbst.

### Wenn eine neuere Linie erscheint (v1.7.151, #1144)

Sobald Version 1.8.0 als neueste stabile Version auf GitHub steht, würde eine
1.7-Installation sie verwerfen (PBP wechselt nie von selbst auf eine andere
Linie) — und früher dauerhaft „Update-Stand unbekannt“ zeigen, mit dem falschen
Grund „Keine Update-Quelle hat geantwortet“. Seit v1.7.151:

* PBP fragt zusätzlich die **Liste der Veröffentlichungen** und nimmt daraus die
  neueste Version der **eigenen Linie**: Ist sie neuer als deine, bietet PBP sie an;
  sonst steht „aktuell“.
* Antwortet GitHub, nennt aber keine Version deiner Linie, sagt die Anzeige das
  ehrlich („… nennt aber keine veröffentlichte Version der Linie 1.7“).
* **Auf 1.8 wechselst du selbst:** ZIP der neuen Version laden und `INSTALLIEREN.bat`
  starten, wie bei jedem Update. Deine Daten bleiben.

### PBP sagt Bescheid, wenn eine neue Linie erscheint (v1.7.152, #1168)

Bis v1.7.151 hätte eine 1.7-Installation nach dem Erscheinen von 1.8 nur „aktuell“
gezeigt — sie schaut nach Versionen der eigenen Linie, und von 1.8 hätte in PBP
niemand erfahren. Seit v1.7.152:

* Unter der Versionsnummer in der Seitenleiste steht **„Version 1.8 ist erschienen“**.
  Der Link führt zur Veröffentlichung mit der Installationsanleitung; der Tooltip sagt,
  wie der Wechsel geht.
* Auf dem Dashboard erscheint ein ruhiger Hinweis mit **„So wechselst du“** (nach einem
  Update deiner eigenen Linie, falls es eines gibt).
* **Nichts wird automatisch installiert.** Der Wechsel geht einmal von Hand; ab 1.8 kann
  PBP Updates dann auf Wunsch selbst installieren.
* Eine Vorabversion (Beta) einer neuen Linie löst den Hinweis nie aus.

