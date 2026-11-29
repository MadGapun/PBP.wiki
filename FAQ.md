# FAQ und Troubleshooting

**Im Dashboard** (Fragezeichen oben rechts, seit v1.7.136, G68) steht für
jeden Bereich eine eigene Hilfe mit den passenden Prompts. Der Reiter
**Melden** bietet zwei Wege: ein GitHub-Issue oder, ohne Konto, eine Mail
an PBP-Service@Elwosa.de. Den Text schreibt Claude mit dem Prompt
„Problem melden“ — erst mit einem Lösungsversuch, dann ohne Namen und
Kontaktdaten.

---

## Haeufige Fragen

### Linux/macOS: Mein Profil ist weg, PBP meldet „ein zweiter PBP-Bestand“ (behoben in 1.8.14)

Bis 1.8.13 hat `Dashboard starten.command` unter Linux und macOS einen eigenen Datenordner angelegt:
`~/BewerbungsAssistent/data` statt `~/.bewerbungs-assistent`. Bei einem Start von Hand im Terminal war es
`~/.bewerbungs_assistent`. Ab 1.8.14 nehmen alle Startwege `~/.bewerbungs-assistent`. Liegt noch ein zweiter Bestand
in einem der alten Ordner, nennt PBP ihn beim Start, lässt ihn aber unverändert.

So holst du Einträge von dort zurück:

1. PBP und Claude Desktop ganz beenden.
2. Den Ordner `~/.bewerbungs-assistent` einmal komplett kopieren, als Sicherung.
3. **Stehen deine Daten nur im zweiten Bestand** (der Hauptordner ist leer oder veraltet): Kopiere aus dem
   zweiten Ordner die Datei `pbp.db` und den Ordner `dokumente` nach `~/.bewerbungs-assistent` und ersetze die
   vorhandenen. Danach PBP neu starten.
4. **Stehen in beiden Ordnern Einträge:** Zusammenführen kann PBP die beiden Datenbanken nicht. Behalte den
   Hauptordner und sieh dir den zweiten Bestand im Terminal an (im PBP-Ordner):
   `BA_DATA_DIR=~/BewerbungsAssistent/data .venv/bin/python start_dashboard.py`.
   Trage fehlende Bewerbungen danach im normalen Start nach.
5. Wenn alles übernommen ist, kannst du den zweiten Ordner löschen. Dann verschwindet auch der Hinweis.

### Beim Start von PBP blitzen schwarze Fenster auf (behoben in 1.8.3)

Das waren Hilfsprogramme der lokalen KI (Ollama), die PBP beim Start mitstartet: die Erkennung der Grafikkarte und das Laden eines Modells.
Jedes öffnete kurz ein eigenes Konsolenfenster. Ab 1.8.3 laufen sie unsichtbar. Das eine Fenster des Dashboards selbst bleibt, solange das
Dashboard läuft.

### Eine Stelle hat Punkte für einen Pflichtbegriff, der so gar nicht in der Anzeige steht (behoben in 1.8.3)

Ein Pflichtbegriff aus mehreren Wörtern („Data Office“) zählte, wenn die Wörter nur einzeln irgendwo in der Anzeige standen. Ab 1.8.3 zählt er
nur als zusammenhängende Phrase; gebeugte und gegenderte Formen zählen mit („Projektleiterin“ für „Projektleiter“). Sag Claude nach dem Update
einmal „Berechne die Punkte neu“, damit die Liste den neuen Stand zeigt.

### Bei einer Stelle fehlt die Entfernung, obwohl ein Ort dasteht (v1.7.159, #1235)

Den Ort gibt es in Deutschland mehrfach („Rosengarten“, „Neustadt“), und PBP rät nicht, welcher gemeint ist. Früher nahm PBP den ersten Treffer des Kartendienstes - eine Stelle in Baden-Württemberg konnte so mit 24 statt 500 km als „nah“ in der Liste stehen. Jetzt steht die Entfernung auf „unbekannt“, und die Herkunft der Zahl nennt die möglichen Orte. So kommst du zu einer Zahl: Steht in der Anzeige eine PLZ oder ein Bundesland hinter dem Ort, nimmt PBP sie beim nächsten Nachladen von selbst. Sonst trage die PLZ im Ort der Stelle ein („74538 Rosengarten“) oder setze die Entfernung von Hand. Gilt das für deinen Wohnort, steht es in der Karte „Standort“ mit den möglichen Orten: ergänze dort die PLZ.

### Eine empfohlene Stelle stand plötzlich ganz unten oder fehlte bei „nur empfohlen“ (behoben in v1.7.159, #1234)

PBP hatte Stellen, die aus der Liste gegangen waren, weil du dich beworben hattest (oder weil es sie doppelt gab), als „schon aussortiert“ gezählt. Zwei davon machten eine neue Stelle derselben Firma zum Wiedergänger mit k.o. Das zählt jetzt nicht mehr: nur eine Entscheidung über die Passung ist ein Beleg. Hat die Automatik in den letzten Wochen eine Stelle mit dem Grund `auto:bewerbung_erstellt:wiedergaenger` aussortiert, findest du sie im Aussortier-Protokoll; „Stelle zurückholen“ (`stelle_reaktivieren`) bringt sie zurück.

### Die Seitenleiste zeigt „PBP antwortet nicht“ (v1.7.148, #1144)

Die Seite bekommt keine Antwort mehr von PBP. Meist wurde das PBP-Fenster
geschlossen, oder der Rechner war im Ruhezustand. Starte PBP neu
(Verknüpfung „PBP Bewerbungs-Portal“ auf dem Desktop). Hilft das nicht:
Claude Desktop vollständig beenden (auch unten rechts in der Taskleiste) und
neu starten. Sobald PBP wieder antwortet, nimmt die Seitenleiste die Meldung
selbst zurück und lädt die Seite nach; ein einzelner Aussetzer reicht
nicht, erst der zweite Fehlschlag in Folge schaltet die Anzeige um. Bis
v1.7.147 blieb dort „Claude Desktop: verbunden“ grün stehen, obwohl nichts
mehr lief. Die Zeile zur lokalen KI sagt in dieser Zeit „Stand unbekannt“.

### Die Jobsuche meldet „kein Netz“ (v1.7.148, #1141)

PBP prüft vor jeder Suche, ob eine Verbindung ins Internet besteht (mehrere
Server werden gefragt, jede Antwort zählt). Ohne Verbindung startet die
Suche nicht, und PBP ändert nichts an deinen Quellen. Die Automatik versucht
es beim nächsten Takt wieder. Bis v1.7.147 meldete jede Quelle ohne Netz
„ok, null Treffer“, und nach fünf solchen Läufen waren alle Quellen
pausiert — ein kurzer WLAN-Ausfall kostete die Quellenauswahl. Einstellungen,
die du vorher getroffen hast, bleiben unverändert. Details:
[Jobportale](Jobportale).

### Die Marktanalyse nennt nur wenige Gehälter (v1.7.148, #1147)

`gehalt_marktanalyse` und die Firmenrecherche zählen nur Gehälter, die in
der Anzeige standen. Steht dort nichts, trägt der Suchlauf eine feste
Standardspanne ein (50.000 bis 70.000 € im Jahr, 700 bis 1.100 € am Tag);
die ist geschätzt, kein Beleg, und zählt nicht mehr mit. Die Antwort nennt,
wie viele Schätzwerte ausgelassen wurden, und sagt bei weniger als drei
belegten Angaben „keine Marktzahl“. Für eine Gehaltsverhandlung sind zwei
belegte Angaben tatsächlich zu wenig — Claude sollte das dann so sagen.

### Claude antwortet „bereits vorhanden“ (v1.7.148, #1148)

Das ist gewollt: Eine Position, Ausbildung, ein Projekt, eine offene
Aufgabe, ein Kontakt, ein Skill oder eine Zahlung mit denselben Angaben
wird nicht noch einmal angelegt — sonst stünde nach jeder Wiederholung eines
Aufrufs alles doppelt im Profil. Die Antwort nennt die vorhandene Kennung und
den Weg zum Ändern. Ist es eine andere Sache (anderer Titel, andere Firma,
anderes Datum, bei Kontakten eine andere Firma oder E-Mail), legt PBP an.

### Die Jobsuche steht dauerhaft auf „läuft (100 %)“ (v1.7.141)

Auf v1.7.141 aktualisieren und eine neue Suche starten — der alte Lauf gilt
dann als abgebrochen. Details: [Jobportale](Jobportale).

### Wie hole ich einen früheren Stand zurück? (v1.7.140)

Einstellungen › Datenschutz › Daten & Sicherung: Sicherung wählen,
„Diesen Stand wiederherstellen“, bestätigen. Dann PBP **und** Claude
Desktop ganz beenden und neu starten — der Stand wird beim Start
eingespielt. Details: [Tab-Einstellungen](Tab-Einstellungen).

### Die Fahrzeit ist viel zu kurz oder fehlt (v1.7.140)

Die echte Fahrstrecke gilt nur mit dem Haken „Echte Fahrstrecke und
Fahrzeit verwenden (nur Auto)“ und einem Routing-Schlüssel, und nur fürs
Auto. Ohne Haken zeigt PBP die Luftlinie. Siehe
[Tab-Stellen](Tab-Stellen).

### Stellen ohne Anzeigentext (v1.7.140)

PBP lädt fehlende Anzeigentexte nach der Suche im Hintergrund nach
(höchstens 60 je Lauf). Bis dahin beurteilt die lokale KI solche Stellen
nicht.

### Brauche ich ueberhaupt eine KI?

**Nein!** PBP ist ein eigenstaendiges Verwaltungstool, das auch komplett ohne KI funktioniert. Ohne Claude kannst du:

- Bewerbungen verwalten (erstellen, Status tracken, Timeline fuehren)
- Dokumente organisieren (hochladen, verknuepfen, durchsuchen)
- Termine planen (Kalender mit Kategorien, .ics-Export)
- E-Mails importieren (automatische Zuordnung, Status-Erkennung)
- Statistiken auswerten (Charts, Conversion-Rates, Trends)
- Follow-ups tracken (Erinnerungen, Fristen)
- Stellenangebote durchsuchen (35 Jobportale konfiguriert, ~6 liefern aktuell zuverlaessig, defekte sind sichtbar markiert — Details: [Jobportale](Jobportale); Scoring, Filter)

Claude ist ein **optionaler Sparringspartner**. Er kann dir Feedback zu deinem Lebenslauf geben, Anschreiben formulieren, Interviews simulieren oder Fit-Analysen erstellen. Aber die Kernfunktionen — alles was im Dashboard passiert — laufen komplett ohne KI.

Wenn du die KI-Unterstuetzung nutzen moechtest, brauchst du dafuer nicht mal PBP: Claude Desktop funktioniert auch alleine. Aber mit PBP bekommt Claude Zugriff auf dein Profil, deine Bewerbungen und deine Stellenangebote — und kann dir dadurch viel gezielter helfen. Zum Beispiel: PBP generiert dir aus einer Stellenanzeige einen fertigen Analyse-Prompt, der dein Profil mit der Stelle abgleicht und dir eine Einschaetzung gibt, wie gut du passt.

---

### Was kostet PBP?

**PBP selbst ist kostenlos und Open Source.** Du brauchst allerdings [Claude Desktop](https://claude.ai/download) -- die kostenlose App von Anthropic.

| Plan | Preis | Was geht mit PBP |
|------|-------|-------------------|
| **Free** | $0 | Reinschnuppern, CV analysieren lassen, einzelne Fragen stellen (~20 Nachrichten pro Tag) |
| **Pro** (empfohlen) | $20/Monat | Alles. Taegliche Nutzung: Jobsuche, Bewerbungen, Interview-Training, Coaching (~45 Nachrichten pro 5 Stunden) |
| **Max** | $100-200/Monat | Fuer Power-User mit stundenlangen Sessions |

PBP hat keinen Vertrag, keine Kooperation und keinen Verdienst durch Anthropic. Es ist ein Herzensprojekt -- Open Source und kostenlos. Die KI dahinter (Claude) ist ein Service von Anthropic mit begrenztem Kontingent. Mit Claude Pro ($20/Monat) kannst du PBP ohne Einschraenkungen den ganzen Tag nutzen.

Zum Vergleich: Ein einziger professioneller Bewerbungscheck kostet oft 50-150 Euro. Mit PBP + Claude Pro hast du einen persoenlichen Bewerbungs-Coach fuer 20 Dollar im Monat.

**Unser Rat:** Fang kostenlos an. Installieren, Lebenslauf hochladen, analysieren lassen. Wenn du merkst, dass es dir was bringt, lohnt sich der Volltank.

---

### Wo werden meine Daten gespeichert?

**Gespeichert wird lokal auf deinem Rechner; was du mit Claude bearbeitest, geht an Anthropic.** PBP speichert alle Daten in einer einzigen SQLite-Datenbankdatei (`pbp.db`) auf deiner Festplatte.

- Kein PBP-Server, kein PBP-Konto, kein Cloud-Speicher
- Was Claude für dich bearbeitet (Profil samt Adresse und Geburtsdatum, Text deiner Dokumente, Anzeigentexte, Notizen), liest Claude und damit Anthropic. Einzelne Bereiche sperrst du unter **Einstellungen › Claude (Cloud)**.
- Weitere Anfragen ins Netz: die Jobbörsen bei einer Suche, OpenStreetMap für Entfernungen, auf Wunsch OpenRouteService für Fahrstrecken, und eine anonyme Update-Prüfung. Die vollständige Liste steht unter **Einstellungen › Datenschutz**.
- Wenn du die Datei loeschst, ist alles weg
- Wenn du sie kopierst, hast du ein komplettes Backup

**Speicherorte:**

| Plattform | Pfad |
|-----------|------|
| Windows | `%LOCALAPPDATA%\BewerbungsAssistent\data\pbp.db` |
| macOS / Linux | `~/.bewerbungs-assistent/pbp.db` |

---

### Kann ich PBP auf mehreren Geraeten nutzen?

Ja -- ueber **Export und Import** in den Einstellungen:

1. Oeffne im Dashboard den Tab **Einstellungen**
2. Unter **Export & Backup** findest du:
   - **Komplett-Export (ZIP)** -- Alle Daten als ZIP-Datei
   - **DB-Backup (SQLite)** -- Nur die Datenbank
   - **Profil-Export (JSON)** -- Dein Profil als portable JSON-Datei
3. Importiere die JSON-Datei auf dem anderen Geraet ueber **Profil-Import**

So kannst du dein Profil zwischen mehreren Rechnern mitnehmen.

---

### Kann ich PBP auf Englisch benutzen?

Nein. Das Dashboard und alle Texte von PBP gibt es nur auf Deutsch. PBP ist für die Stellensuche im deutschsprachigen Raum gebaut.

Englische **Stellenanzeigen** erkennt PBP aber: Im Stellen-Tab kannst du sie unter „Sprache“ ausblenden oder mit einer Regel aussortieren lassen, siehe [Stellen](Tab-Stellen).

---

### Brauche ich Accounts bei den Jobportalen?

**Meistens nein.** PBP durchsucht oeffentlich zugaengliche Stellenanzeigen; bei den allermeisten Portalen ist kein Account noetig, um Stellen zu finden. **Ausnahme:** LinkedIn und XING suchen nur mit deiner Anmeldung im eigenen Browser (siehe [Jobportale](Jobportale)).

Fuer die **Bewerbung selbst** kann es sein, dass einzelne Portale einen Account verlangen (z.B. freelance.de, StepStone). Das ist kein PBP-Limit, sondern eine Regel der Stellenboersen. Siehe auch die Wiki-Seite [Jobportale](Jobportale).

---

### Bewirbt sich PBP automatisch fuer mich?

**Nein.** PBP bewirbt sich nie automatisch fuer dich. PBP erstellt aus einer Stellenbeschreibung alle Unterlagen -- Fit-Analyse, angepasster Lebenslauf, personalisiertes Anschreiben -- aber **du pruefst und verschickst selbst**.

PBP gibt dir Perspektive, Struktur und ehrliches Feedback. Die Entscheidungen triffst du.

---

### Wie finde ich eine Einstellung oder eine Antwort, ohne zu suchen? (ab 1.8.0, #1233)

Frag die Hilfe. Der Knopf mit dem Fragezeichen neben dem Profilwechsler öffnet **Hilfe & Support**, und der Reiter **Frag mich** nimmt eine Frage in deinen Worten, etwa „Wo stelle ich ein, dass sich PBP selbst aktualisiert?“. PBP zeigt Karten mit Titel, Kurztext und Quelle und, wo es passt, den Sprung in die richtige Einstellung („Öffnen: Einstellungen › Updates“), die Wiki-Seite und einen Prompt zum Kopieren für Claude. Das braucht weder Claude noch die lokale KI, läuft auf deinem Rechner, und **deine Frage wird nicht gespeichert**.

Passt nichts, sagt die Hilfe das („Dazu steht nichts in der Hilfe“) und legt einen fertigen Satz für Claude bereit, den du nur einfügen musst. Fragen zum Inhalt deiner Bewerbungen gehören ohnehin zu Claude. Mehr: [Dashboard](Dashboard).

---

### Wie aktualisiere ich PBP?

**Ab 1.8.0 kann PBP das selbst** — wenn du es willst: **Einstellungen › Erweitert › Updates** (vier Stufen: nur Hinweis, mit einem Klick, automatisch mit
Meldung, automatisch still). Ohne deine Wahl installiert PBP nichts. Mehr: [Updates](Updates). Von Hand geht es weiterhin so:

1. Lade die [neueste Version](https://github.com/MadGapun/PBP/releases/latest) herunter (ZIP-Datei)
2. Entpacke das ZIP in denselben Ordner (z.B. `C:\PBP`)
3. Fuehre den Installer erneut aus (`INSTALLIEREN.bat` auf Windows, `INSTALLIEREN.command` auf macOS)

Deine Daten (Profil, Bewerbungen, Dokumente) bleiben erhalten -- sie liegen im Datenverzeichnis, nicht im Installationsordner.

**Eine neue Hauptversion** (zum Beispiel 1.8) zeigt PBP ab v1.7.152 in der Seitenleiste an („Version 1.8 ist erschienen“).
Der Wechsel geht genauso: ZIP laden, Installer starten. PBP wechselt nie von selbst.

---

### Installiert PBP von allein Updates, ohne mich zu fragen? (ab 1.8.0)

**Nein.** Ohne deine Wahl installiert PBP nichts. Die Vorgabe heißt „Nur Hinweis“: PBP sagt Bescheid, du entscheidest. Wer möchte,
stellt unter **Einstellungen › Erweitert › Updates** auf „Mit einem Klick“ oder „Automatisch“ um. Die Automatik startet nie neben
anderer Arbeit (zum Beispiel einer laufenden Jobsuche), lädt nur stabile Versionen von der festen GitHub-Adresse und prüft jede Datei.
Das automatische Aktualisieren gibt es zurzeit nur unter Windows. Mehr: [Updates](Updates).

---

### Was passiert, wenn ein Update nicht startet? (ab 1.8.0)

PBP schaltet **von selbst auf die vorige Version zurück** und sagt es dir. Deine Daten bleiben unberührt, die vorige Version liegt
unverändert daneben. Die gescheiterte Version bietet PBP nicht noch einmal von selbst an, eine neuere schon. Das kann am Update liegen oder an etwas auf deinem Rechner;
unter *Einstellungen › Updates* kannst du es mit **Erneut versuchen** noch einmal probieren. Sag danach Claude
„Problem melden“, damit das Team es erfährt. Mehr: [Updates](Updates#wenn-etwas-schiefgeht).

---

### Kann PBP mein Postfach lesen? (ab 1.8.0)

**Nein, PBP öffnet nie selbst ein Postfach.** Der Ordner-Scan ist standardmäßig **aus**. Schaltest du ihn ein, gibst du einzelne Ordner
**ausdrücklich** frei (genaue Liste, keine Platzhalter); Mails, die ein Add-on beim Durchsuchen eines Ordners schickt, nimmt PBP nur aus diesen
Ordnern an. Ein Add-on, das Ordner von sich aus durchsucht, gibt es noch nicht: das Thunderbird-Add-on schickt nur, was du selbst markierst und
sendest. Mehr: [Mail-Ordner](Mail-Ordner).

---

### Wie viel Platz belegt PBP, und was darf ich aufräumen? (ab 1.8.0)

**Einstellungen › Erweitert › Speicher & Downloads** zeigt, wohin PBP schreibt und lädt und wie viel dort liegt. Aufgeräumt wird in
**zwei Schritten**: erst die Vorschau, dann dein Ja, nie bei laufender Arbeit. Was anderen Programmen gehört (Browser der Jobsuche,
KI-Modelle), wird nur gezeigt. Mehr: [Speicher & Downloads](Speicher-und-Downloads).

---

### Mein PDF ist ein Scan: kann PBP den Text lesen? (ab 1.8.0)

Ja, mit der optionalen **Texterkennung (Tesseract)**. Sie wird nie ungefragt installiert: Unter **Einstellungen › Erweitert › Erweiterungen**
siehst du Größe (rund 55 MB) und Lizenz und klickst selbst auf *Herunterladen & installieren*; das Setup wird gegen eine Prüfsumme
geprüft. Danach liest PBP gescannte PDFs beim Hochladen selbst ein und vermerkt im Text, dass er per Texterkennung entstand. Was bei einer
Fehlermeldung hilft, steht unter [Einstellungen](Tab-Einstellungen) (Abschnitt Erweiterungen).

---

### Muss ich Firmen-Einträge anlegen? (ab 1.8.0)

Nein, die Ansicht **Kontakte › Firmen** geht auch ohne. Ein Eintrag lohnt sich, wenn eine Firma unter mehreren Namen vorkommt („Alt AG“
heißt heute „Neu GmbH“) oder zu einem Konzern gehört. PBP schlägt Einträge aus deinem Bestand vor und legt **nie ohne deine zweite
Rückfrage** etwas an. Bewerbungen, Stellen und Kontakte behalten ihren Firmennamen als Text; löschst du den Eintrag, ist alles wie
vorher. Mehr: [Firmen](Firmen).

---

### Was bedeutet „Bitte zuerst lesen“ bei einer Firma? (ab 1.8.0)

PBP warnt, bevor du etwas tust: Läuft bei dieser Firma schon eine Bewerbung über einen **Vermittler**, wäre eine direkte Bewerbung oder
ein zweiter Vermittler eine **Doppelvorstellung**. Dasselbe gilt für laufende Bewerbungen bei Mutter- oder Tochterfirma. Mehr:
[Firmen](Firmen#die-ansicht).

---

### Kann ich mehrere Profile haben?

**Ja.** PBP unterstuetzt Multi-Profil. Mehrere Benutzer auf einem PC? Kein Problem:

- *"Zeige alle Profile"* -- Profile auflisten
- *"Wechsle zu Profil XY"* -- Aktives Profil wechseln
- *"Erstelle ein neues Profil fuer Anna"* -- Neues Profil anlegen

Im Dashboard steht der Profil-Wechsler direkt in der Navigationsleiste (Sidebar). Jedes Profil hat eigene Daten, eigene Bewerbungen und eigene Dokumente.

---

### Wann muss ich das Dashboard aktualisieren? (ab beta.107, #630)

Claude schreibt Aenderungen **sofort** in die Datenbank — sie sind also direkt
gespeichert. Das **Dashboard** laedt seine Anzeige aber beim Oeffnen einer Seite
und aktualisiert sich nicht von selbst, waehrend Claude im Hintergrund arbeitet.

**Konkret:** Legt Claude im Chat eine neue Stelle oder Bewerbung an, waehrend du
das Dashboard offen hast, erscheint sie **nicht automatisch** in der Liste.

**Loesung:** Oben rechts in der Kopfzeile gibt es einen **Aktualisieren-Knopf**
(Kreis-Pfeil-Symbol). Ein Klick laedt die aktuelle Seite neu und zeigt alle
Aenderungen. Daneben steht **„Letzter Sync: HH:MM"** — so siehst du, wie aktuell
die Anzeige ist. Alternativ kannst du wie gewohnt den Browser neu laden (Strg+F5)
oder kurz den Tab wechseln.

> Hinweis: Eine automatische Live-Aktualisierung (ohne Knopfdruck) ist als
> spaetere Ausbaustufe geplant.

---

### Alles ist leer — habe ich etwas falsch gemacht? (v1.7.21, #927)

Nein. Ein frisch installiertes PBP **ist** leer: keine Stellen, keine
Bewerbungen, keine Kontakte. Es kennt dich noch nicht.

Der eine Schritt, der alles andere in Gang setzt, ist die
**Ersterfassung**. Sag Claude einfach:

> Starte die Ersterfassung

Claude fuehrt dich dann durch Profil, Lebenslauf und Suchbegriffe und
startet am Ende die erste Jobsuche. Wenn du einen Lebenslauf als PDF
hast, lade ihn vorher ins Dashboard — dann fuellt sich das Meiste von
allein.

Seit v1.7.21 sagt dir PBP bei jeder leeren Ansicht selbst, was der
naechste Schritt waere. Wenn du also irgendwo landest, wo nichts steht:
lies den Hinweis darunter, dort steht der Weg weiter.

**Der haeufigste Stolperstein** ist eine Jobsuche ohne Suchbegriffe.
Ohne sie weiss PBP nicht, wonach es suchen soll, und findet
folgerichtig nichts. Vorschlaege aus deinem Profil bekommst du mit:

> Welche Suchbegriffe schlaegst du mir vor?

### Wie sage ich Claude, welche Bewerbung/Stelle/Dokument ich meine?

Jedes Objekt in PBP — Stelle, Bewerbung, Dokument — hat eine
eindeutige ID. Im Dashboard siehst du sie an der jeweiligen Karte
(kleine Schrift, oft mit Hash-Symbol oder als Kurz-Code wie
`8f3a2b1c`).

**Klick auf die ID kopiert sie in die Zwischenablage** — du
kriegst eine kurze "ID kopiert"-Bestaetigung. Dann einfach in Claude
reinpasten:

> *"Schau dir Bewerbung 8f3a2b1c an."*
> *"Welcher Score hat Stelle abc12345?"*
> *"Analysiere Dokument f9e8d7c6."*

Claude erkennt die ID und weiss exakt welches Objekt du meinst. Das
ist besonders nuetzlich, wenn du mehrere aehnliche Bewerbungen /
Stellen / Dokumente hast (z.B. drei "Senior Python Developer"-Treffer
bei verschiedenen Firmen, oder mehrere Anschreiben-Versionen) —
die ID ist eindeutig, Titel oder Firmenname oft nicht.

### Wie aendere ich meine Berufserfahrung im Nachhinein? (v1.7.40, #994)

Sag es Claude — genau so, wie du es sagen wuerdest:

> *"Zeig mir meine Stationen."*
> *"Bei der zweiten fehlen die Aufgaben, die traege ich nach."*

Claude ruft dafuer `positionen_anzeigen()` auf. Das liefert
Berufserfahrung und Ausbildung im Volltext, jeweils mit ihrer Kennung,
und sagt dazu, bei welcher Station Felder leer sind — nach einem
Lebenslauf-Import sind Aufgaben, Erfolge und Technologien fast immer
leer, weil ein CV sie selten vollstaendig nennt. Geaendert wird dann mit
`profil_bearbeiten`.

**Wenn Claude sagt, das Bearbeiten stehe nicht zur Verfuegung:** das war
bis v1.7.39 tatsaechlich so — nicht, weil das Werkzeug fehlte, sondern
weil kein Lesewerkzeug die noetige Kennung herausgab. Ab v1.7.40 stehen
die Kennungen sowohl in `positionen_anzeigen()` als auch in eckigen
Klammern vor jedem Eintrag der Profil-Zusammenfassung. Also: aktualisieren.

### Warum prueft PBP einen Fehlerbericht auf Namen, bevor er rausgeht?

Issues, Kommentare und Release-Notizen auf GitHub sind oeffentlich. Ein Bericht, der eine Firma aus deiner Bewerbungshistorie oder den Namen einer Ansprechpartnerin nennt, veroeffentlicht Daten Dritter. Deshalb laeuft jeder ausgehende Text vorher durch `issue_text_pruefen` (Namen aus deinem Bestand) und durch den PII-Pruefer im Repository (Mailadressen, Telefonnummern, bekannte Firmen). Wird etwas gefunden, schlaegt PBP einen Platzhalter vor.

**Ein Ortsname allein gilt als unsicher (v1.7.143, #1124).** Steht im Bestand eine Stadt als „Firma“ (etwa ein oeffentlicher Arbeitgeber), meldet PBP sie zwar, aber als *unsicher*: In einem Bericht steht die Stadt fast immer als Ort („PLM <Stadt>“), nicht als Firma. Der Text gilt dann als veroeffentlichbar, und beim Anonymisieren wird die Stadt nicht ersetzt, sondern dir zur Entscheidung vorgelegt. Eine Firma mit Ort im Namen („<Stadt> Beispielwerk GmbH“) bleibt ein sicherer Fund.

Nicht gemeldet werden (#1078):

- **Quellennamen, wenn erkennbar von der Quelle die Rede ist** — in einer Aufzaehlung mit anderen Quellen ("GULP, freelance.de und ..."), nach einem Wort wie "Quelle" oder "Portal", oder als technischer Begriff ("...-Kappung", "...-Adapter"). Steht in der Naehe etwas von Bewerbung, Interview, Absage oder Recruiterin, bleibt der Name ein Fund: dann ist er Teil deiner Bewerbungshistorie. Jedes Vorkommen wird einzeln bewertet.
- **Platzhalter-Rufnummern** — die 555-Form (`040 555 0123`) und aufsteigende Ziffernfolgen (`01234-56789`). Eine Nummer mit acht aufsteigenden Ziffern in Folge ist keine echte.

## Troubleshooting

### Fehler gefunden oder eine Idee? Sag es einfach Claude (v1.7.4, #746)

Du musst kein GitHub-Profi sein, um zu helfen: Beschreibe Claude einfach im
Chat, was kaputt ist oder was dir fehlt (oder starte den Prompt
`problem_melden`). Claude geht dann so vor:

1. **Sofortloesung zuerst** — oft laesst sich das Problem direkt beheben
   (Diagnose-Tools, bekannte Workarounds aus diesem FAQ).
2. **Report formulieren** — wenn Melden sinnvoll bleibt, schreibt Claude den
   fertigen Issue-Text fuer dich: Titel, Beschreibung, Schritte zum
   Nachstellen, Version.
3. **Automatisch anonymisiert** — Namen, Firmen und Kontaktdaten werden durch
   Platzhalter ersetzt (Issues sind oeffentlich).
4. **Du fuegst nur noch ein** — zwei gleichwertige Wege:
   - GitHub: <https://github.com/MadGapun/PBP/issues/new> (kostenloses Konto noetig)
   - Ohne GitHub: denselben Text per Mail an **PBP-Service@Elwosa.de**

So geht keine Beobachtung verloren — und du bekommst haeufig sofort eine
Loesung statt auf einen Fix zu warten.


### Das Installer-Fenster schliesst sich ohne Meldung (behoben in v1.7.37)

**Symptom:** Die Installation zeigt keine Erfolgsmeldung — das Fenster
schliesst sich einfach. Das Dashboard startet, aber in Claude Desktop
fehlen die PBP-Tools. Die letzte Zeile im Installations-Log lautet
`[OK] Claude Desktop gefunden`.

**Ursache:** ein Zeichenfehler im Installer selbst. Eine Klammer in einer
Bildschirmausgabe hat den umgebenden Block vorzeitig beendet, wodurch
`cmd` das Skript mit einer Syntaxmeldung abbrach — genau vor dem Schritt,
der PBP in Claude eintraegt. Das Fenster war da schon zu, also sah man
die Meldung nie.

**Loesung:** auf **v1.7.37 oder neuer** aktualisieren und einmal
drueberinstallieren. Deine Daten bleiben erhalten.

**Wenn du nicht aktualisieren willst**, laesst sich der fehlende Schritt
von Hand nachholen — die Installation ist ansonsten vollstaendig:

```
C:\PBP\PBP-<version>\python\python.exe C:\PBP\PBP-<version>\_setup_claude.py
```

Danach Claude Desktop komplett beenden und neu starten.

### Der Installer endet gelb: „Claude Desktop wurde nicht gefunden“ (v1.7.149)

**Symptom:** Am Ende der Installation steht ein gelber Abschluss mit dem Satz, dass Claude Desktop nicht gefunden wurde
und PBP trotzdem laeuft.

**Ursache:** Claude Desktop ist nicht installiert (oder liegt an einem Ort, den der Installer nicht kennt). PBP selbst
ist fertig installiert; das Dashboard im Browser geht. Bis v1.7.148 meldete der Installer hier faelschlich
„Claude Desktop gefunden“ und endete gruen.

**Loesung:** [Claude Desktop installieren](https://claude.ai/download), einmal starten und wieder komplett beenden,
dann `INSTALLIEREN.bat` noch einmal ausfuehren (die Daten bleiben erhalten). Wer Claude gar nicht nutzen will,
kann das Dashboard direkt ueber die Desktop-Verknuepfung „PBP Bewerbungs-Portal“ oeffnen.

### macOS: „Python 3.11 oder neuer wird benötigt“, obwohl Python installiert ist (behoben in v1.7.149)

**Symptom:** Der Doppelklick-Installer (`INSTALLIEREN.command`) oder `bash installer/install.sh` meldet, Python 3.11 oder
neuer fehle, obwohl `python3 --version` zum Beispiel „Python 3.13.5“ zeigt.

**Ursache:** Der Installer las die Nebenversion falsch (aus „3.13.5“ wurde 5) oder gar nicht (das `grep` von macOS kennt
die benutzte Option nicht). Betroffen war jede Fassung 3.13.x.

**Loesung:** auf **v1.7.149 oder neuer** aktualisieren. Bis dahin hilft es, zusaetzlich Python 3.12 zu installieren
(`brew install python@3.12`); der Installer findet es dann.

### Die Seitenleiste zeigt „Update-Stand unbekannt“ (v1.7.144, v1.7.151, #1134, #1144)

**Symptom:** Unter der Version steht leise „Update-Stand unbekannt“, statt „aktuell“ oder eines Hinweises auf eine neue Version.

**Ursachen und was hilft:**

* **Das Netz war nicht bereit** (zum Beispiel direkt nach dem Hochfahren): Klick auf **Jetzt prüfen** neben dem Hinweis. Seit v1.7.144 fragt PBP
  nach einem Fehlschlag schon nach wenigen Minuten wieder.
* **Eine neuere Linie ist erschienen** (zum Beispiel 1.8.0), und deine Version kennt sie nicht: bis v1.7.150 stand dann dauerhaft „unbekannt“.
  Seit **v1.7.151** zeigt PBP „aktuell“ oder das nächste Update der eigenen Linie. Auf 1.8 wechselst du selbst: ZIP laden,
  `INSTALLIEREN.bat` starten.

Hält die Maus über dem Hinweis, steht dort der Grund und wann PBP wieder fragt.

### Der Installer meldet „ZIP nicht entpackt“ oder nennt ein Ausrufezeichen, obwohl alles entpackt ist (v1.8.0, #1149)

**Symptom:** `INSTALLIEREN.bat` meldet „ZIP wurde nicht richtig entpackt“ oder „Der Ordnername enthält ein Ausrufezeichen“, obwohl der Ordner vollständig ist;
oder der Installer bricht beim Entpacken von Python mit „als Administrator ausführen“ ab.

**Ursache:** Der Name des Ordners (oder des Benutzers) trug ein Zeichen, das Windows-Batch-Dateien bis v1.7.157 verschluckten oder falsch lasen: ein
Ausrufezeichen verschwand aus dem Pfad, ein Apostroph machte aus dem Entpack-Befehl einen Syntaxfehler, eine Klammer wie in `PBP-1.8.0 (1)` beendete einen Block.

**Lösung:** ab **v1.8.0** sind Apostroph, Klammern und Leerzeichen kein Problem; ein Ausrufezeichen lehnt der Installer sofort ab und nennt den Weg: den entpackten
Ordner an einen Ort ohne Ausrufezeichen verschieben (z. B. `C:\PBP`) und `INSTALLIEREN.bat` dort noch einmal starten.

### macOS und Linux: Nach dem Update zeigt das Dashboard noch die alte Fassung (v1.8.0, #1149)

**Symptom:** Der Installer meldete „Dashboard läuft“, aber im Browser steht noch die alte Versionsnummer.

**Ursache:** Das Dashboard der alten Fassung lief noch und hielt den Port 8200; der Health-Check fragte nur nach irgendeiner Antwort.

**Lösung:** ab **v1.8.0** beendet der Installer ein laufendes Dashboard vor dem Start und vergleicht danach die Fassung. Steht dort „Auf dem Port läuft noch PBP …“,
hält meist der Prozess, den Claude Desktop gestartet hat, den Port: Claude Desktop komplett beenden und neu starten.

### Wo liegt die Sicherung vor dem Update? (v1.7.149)

Der Installer schreibt vor jedem Ueberinstallieren eine Sicherung nach `%LOCALAPPDATA%\BewerbungsAssistent\data\backups\`
(Name `pbp-backup-<Datum>_<Uhrzeit>-vor_update.db`, die letzten fuenf bleiben). Sie enthaelt auch, was zuletzt geschrieben
wurde. Bis v1.7.148 war das eine einfache Dateikopie, die bei laufendem Programm unvollstaendig sein konnte und bei jedem Update
denselben Namen bekam. Gelingt die Sicherung nicht, warnt der Installer im Fenster.

### Der Installer meldet Fehler, und mein Windows-Benutzername hat Sonderzeichen (behoben in v1.7.150, #1163)

**Symptom:** Der Windows-Benutzername enthält einen Buchstaben, den die deutsche Zeichentabelle nicht kennt (zum Beispiel
ł, ş, ğ, ř oder griechische und kyrillische Buchstaben; Umlaute und ß sind unproblematisch). Der Installer meldet
„Claude-Konfiguration fehlgeschlagen“ oder „Sicherung NICHT gelungen“, oder die Texterkennung für gescannte PDFs findet nichts
(„cannot read input file“ oder „Error opening data file“).

**Ursache:** Der Benutzername steckt in jedem Pfad. Die Hilfsprogramme des Installers und die Texterkennung (Tesseract) lasen
Pfade in der Zeichentabelle des Rechners und scheiterten an dem einen Zeichen. Auf Rechnern mit einfachem Namen fällt das nie auf.

**Lösung:** auf **v1.7.150 oder neuer** aktualisieren und `INSTALLIEREN.bat` noch einmal ausführen (die Daten bleiben erhalten).
Die Texterkennung (ab **v1.8.0**) greift für die Sprachdaten auf den Kurznamen (8.3) des Ordners zurück; führt das Laufwerk keine
Kurznamen (selten), bleibt die Meldung bestehen. Dann bitte Claude sagen: „Problem melden“.

### Claude Desktop aus dem Microsoft Store wird nicht gefunden (behoben in v1.7.37)

**Symptom:** Im Installations-Log steht
`[INFO] Claude-Konfig vorhanden trotz fehlender exe`, und der Installer
kann Claude am Ende nicht starten.

**Ursache:** Wird Claude Desktop als Store-App installiert, liegt es
unter `C:\Program Files\WindowsApps\...` — einem geschuetzten
Verzeichnis, in das der Installer nicht hineinsehen kann. Es steht auch
nicht im Suchpfad, weil Store-Apps anders gestartet werden.

**Loesung:** ab v1.7.37 fragt der Installer das Windows-Paketsystem statt
Verzeichnisse abzusuchen und findet die Store-Version damit zuverlaessig.

### PBP seit dem 19.10.2026 neu installiert: muss ich wegen JobSpy etwas tun? (#1252)

Die Bibliothek `python-jobspy`, über die PBP einige Jobbörsen abfragt, erschien am 19.10.2026 als Fassung 1.4.0 in umgebauter Form. PBP kennt sie
noch nicht: Die Prüfungen gegen die Bibliothek schlugen mit ihr fehl, und wie sie sich in der Suche verhält, ist nicht geprüft. Bis 1.7.158 holte jede
frische Installation diese Fassung. Ab 1.7.159 bleibt PBP bei 1.2 oder 1.3, und ein Installer-Lauf setzt eine schon geholte 1.4.0 auf 1.3 zurück.

Hast du seit dem 19.10. installiert, führe den Installer (ab 1.7.159) einmal aus. Von Hand geht es auch, in der Eingabeaufforderung:
`"%LOCALAPPDATA%\BewerbungsAssistent\app\python\python.exe" -m pip install "python-jobspy<1.4"` (macOS und Linux, im PBP-Ordner: `.venv/bin/python -m pip install "python-jobspy<1.4"`).

### Claude zeigt keine PBP-Tools

**Symptom:** Claude Desktop ist geoeffnet, aber die PBP-Tools (wie `profil_status`, `stellen_suchen` etc.) erscheinen nicht.

**Loesung:**

1. **MCP-Konfiguration pruefen.** Die Konfigurationsdatei muss den `bewerbungs-assistent`-Eintrag enthalten:

   | Plattform | Config-Pfad |
   |-----------|-------------|
   | Windows | `%APPDATA%\Claude\claude_desktop_config.json` |
   | Windows, Claude aus dem Microsoft Store (ab Version 2.4) | `%LOCALAPPDATA%\Claude-Data\claude_<Kennung>\claude_desktop_config.json` |
   | macOS | `~/Library/Application Support/Claude/claude_desktop_config.json` |
   | Linux | `~/.config/Claude/claude_desktop_config.json` |

   Bei Claude aus dem Microsoft Store liest Claude die Konfiguration seit Version 2.4 aus dem Ordner `Claude-Data` (Zeile „Microsoft Store“ oben); ältere PBP-Installer trugen dort nichts ein. Führe `INSTALLIEREN.bat` (ab Version 1.7.159, #1245) noch einmal aus, beende Claude danach ganz und starte es neu.

   > **Achtung:** Vergleiche nur, ob der Eintrag `bewerbungs-assistent` existiert — die Werte NICHT von Hand aendern. Bei kaputter Config einfach `INSTALLIEREN.bat` erneut ausfuehren.

   Seit v1.7.145 geht der Installer vorsichtiger mit der Datei um: Ist sie
   wirklich unlesbar, sichert er sie zuerst als Kopie daneben
   (`claude_desktop_config.json.pbp-defekt-…`) und lässt deine anderen
   MCP-Server nicht verschwinden; einen verlegten Datenordner (`BA_DATA_DIR`)
   und einen eigenen Port behält er bei. Eine bereits beschädigte
   Konfiguration stellt er allerdings nicht wieder her — dafür ist die Kopie da.
   Seit 1.7.159 behalten **alle** Installationswege (auch das Setup mit Fenster) das, was unter `env` des Eintrags
   `bewerbungs-assistent` steht, etwa einen verlegten Datenordner, einen Port oder den Schlüssel des API-Wegs (#1238).

   Die Datei muss einen Eintrag wie diesen haben:
   ```json
   {
     "mcpServers": {
       "bewerbungs-assistent": {
         "command": "python",
         "args": ["-m", "bewerbungs_assistent"]
       }
     }
   }
   ```

2. **Claude Desktop komplett beenden und neu starten.** Fenster schliessen reicht NICHT. Windows: Rechtsklick aufs Claude-Tray-Symbol unten rechts in der Taskleiste (ggf. erst auf den Pfeil „ausgeblendete Symbole" klicken) → *Beenden*. macOS: Menueleiste → *Claude* → *Quit*. Dann neu starten.

3. **Installer erneut ausfuehren.** Der Installer konfiguriert Claude Desktop automatisch. Wenn die Config fehlt oder beschaedigt ist, loest ein erneuter Installerlauf das Problem.

---

### Dashboard startet nicht

**Symptom:** Das Dashboard auf `localhost:8200` ist nicht erreichbar.

**Loesung:**

1. **Port 8200 bereits belegt?** Ein anderer Prozess oder eine alte PBP-Instanz koennte den Port blockieren. Seit v1.7.149 unterscheidet PBP beides: haelt ein *anderes Programm* den Port, steht im Startfenster „Port 8200 wird von einem ANDEREN Programm benutzt“ mit dem naechsten Schritt, und `pbp_diagnose` in Claude nennt es (vorher hiess es „PBP laeuft bereits“). Seit 1.8.1 gilt zusaetzlich: Antwortet ein altes PBP am Port nicht mehr (es „haengt“), sagt PBP das ehrlich, nennt Kennung und Startzeit und beendet es selbst, wenn Claude Desktop es nicht gestartet hat. Laeuft es unter Claude Desktop, fragt PBP vorher nach (Vorgabe „Nein“); sonst steht der genaue Befehl in der Meldung. Fremde Programme beendet PBP nie.

   **Windows:**
   ```
   netstat -ano | findstr :8200
   taskkill /PID <PID> /F
   ```

   **macOS/Linux:**
   ```bash
   lsof -i :8200
   kill <PID>
   ```

2. **PBP neu starten.** Beende Claude Desktop und starte es neu -- das Dashboard wird automatisch mitgestartet.

3. **Dashboard manuell starten:**
   - Windows: Doppelklick auf die Desktop-Verknuepfung oder `Dashboard starten.bat`
   - macOS: Doppelklick auf `Dashboard starten.command` oder im Terminal: `.venv/bin/python start_dashboard.py`

---

### Jobsuche findet nichts

**Symptom:** Die Stellensuche liefert keine Ergebnisse.

**Loesung:**

1. **Suchkriterien pruefen.** Sind MUSS-Keywords gesetzt? Zu spezifische Keywords (z.B. *"Senior Cloud Infrastructure Architect Kubernetes"*) koennen die Suche einschraenken. Starte breiter und filtere dann.

2. **Quellen aktiviert?** Pruefe in den Einstellungen (Dashboard > Einstellungen), ob Jobportale aktiv sind. Ohne aktive Quellen kann PBP nicht suchen.

3. **Standort und Radius pruefen.** Ein zu kleiner Suchradius kann Ergebnisse filtern. Versuche einen groesseren Radius oder lasse den Standort weg.

4. **Jobsuche-Workflow nutzen.** Sage Claude: *"Starte den Jobsuche-Workflow"* -- er hilft dir Schritt fuer Schritt bei der optimalen Konfiguration.

5. **Haengt die Suche bei 0%?** Warte etwa eine Minute und lade das Dashboard neu. Haengt sie weiter, starte Claude Desktop komplett neu (Rechtsklick auf das Symbol in der Taskleiste, *Beenden*) und starte die Suche erneut. Hilft auch das nicht, melde es: sage Claude *"Problem melden"* — PBP macht daraus einen anonymisierten Bericht.

---

### .msg-Upload funktioniert nicht

**Symptom:** Outlook-.msg-Dateien koennen nicht importiert werden.

**Loesung:**

1. **extract-msg installieren.** Das Paket `extract-msg` ist noetig, um .msg-Dateien zu lesen. Es wird normalerweise vom Installer mitinstalliert. Falls es fehlt:
   ```bash
   pip install extract-msg
   ```

2. **Alternative: Als .eml speichern.** Oeffne die E-Mail in Outlook und speichere sie als .eml-Datei (Datei > Speichern unter > Dateityp: "Outlook-Nachrichtenformat - Unicode (*.eml)"). Das .eml-Format wird ohne Zusatzpakete unterstuetzt.

3. **.eml-Dateien per Drag & Drop.** Ziehe die .eml-Datei direkt ins Dashboard -- PBP erkennt sie automatisch und verarbeitet sie.

---

### Browser-Quellen Timeout

**Symptom:** StepStone, Indeed, Monster oder Freelancermap liefern einen Timeout-Fehler.

**Loesung:**

1. **Einzeln aktivieren.** Browser-Quellen brauchen mehr Ressourcen. Aktiviere sie einzeln statt alle gleichzeitig.

2. **Claude alternativ suchen lassen.** Bitte Claude, direkt auf dem Portal zu suchen:
   > *"Suche auf stepstone.de nach Python-Stellen in Hamburg"*

   Claude oeffnet die Seite, liest die Ergebnisse und uebernimmt sie mit `stelle_manuell_anlegen()`.

3. **Selbst suchen und Link teilen.** Oeffne das Portal im Browser, finde interessante Stellen und teile Claude den Link. Er liest die Stellenanzeige und legt sie fuer dich an.

4. **Schnelle Quellen bevorzugen.** Quellen, die ohne Browser auskommen, sind deutlich zuverlässiger und schneller. Welche das sind und welche gerade liefern, steht unter **Einstellungen › Erweitert › Quellen im Detail**.

### Scraper-Status verstehen (ab beta.106, #719)

Unter **Einstellungen -> Quellen** zeigt jede Job-Quelle einen Status. Seit
beta.106 wird zwischen "kurz weg" und "dauerhaft kaputt" unterschieden — eine
nur temporaer gestoerte Quelle wird nicht mehr dauerhaft abgeschaltet:

| Badge | Bedeutung | Was tun |
|---|---|---|
| **OK** | Letzter Lauf erfolgreich, Treffer geliefert | nichts |
| **Stumm / Leer** | Lief durch, aber 0 Treffer | meist normal (Suchbegriffe?) |
| **Pausiert** | Quelle war kurz weg (Timeout/5xx/Verbindung) — automatischer Probe-Run geplant, kommt von selbst zurueck | abwarten, oder "Jetzt reaktivieren" |
| **Blockiert** | Quelle hat geblockt (403/429) — pausiert, respektiert Retry-After | abwarten; bei Login-Quellen ggf. neu anmelden |
| **Tot** | Endpoint weg (404/410) — hart deaktiviert | Quelle ist umgezogen/eingestellt; manueller Weg via Chrome-Extension |
| **Kaputt** | Adapter/Parser-Fehler — hart deaktiviert | braucht einen Code-Fix (gern als Issue melden) |

Der Button **"Jetzt reaktivieren"** schaltet eine pausierte/deaktivierte Quelle
sofort wieder scharf (ohne auf den geplanten Probe-Run zu warten). Bei **Tot**
und **Kaputt** lohnt das meist nicht — die kommen nicht von selbst zurueck.

### Eine Stelle hat keine URL oder zeigt nur auf die Suchseite (#645)

**Symptom:** Bei einer Stelle steht nichts im URL-Feld, oder der Link
fuehrt auf eine generische Suchseite statt auf die konkrete Anzeige.
Im Detail-Dialog erscheint ein ⚠️ **`is_search_url`**-Hinweis.

**Hintergrund:** Manche Scraper (XING/Stepstone in Login-bedingten
Faellen, Recruiter-Mails ohne Link) liefern keine Detail-URL. Statt
das Feld leer zu lassen, faellt PBP auf die Such-URL zurueck und
markiert das transparent.

**Loesung (beta.71+):**

> *"Die Stelle JOB-3f9a1c2e hat keine richtige URL. Pflege sie nach."*

Claude sucht via WebSearch nach Firma+Titel, findet die echte URL und
setzt sie:

```
stelle_bearbeiten('<hash>', url='https://...')
```

Anschliessend:

```
stellenbeschreibung_nachladen('<hash>')
```

zieht die Beschreibung nach und der Score wird neu berechnet. Siehe
[Stellen-Qualitaet](Stellen-Qualitaet) fuer den Vollzyklus.

### Ich habe mit der Firma gesprochen — warum ist die Nachfrage weg? (v1.7.142, #1123)

**Weil sie sich erledigt hat.** Wer heute mit dem Arbeitgeber spricht und
das PBP meldet, muss morgen nicht nach dem Sachstand fragen. Als
„gemeldet“ zählt: ein neuer Status (Firma hat geantwortet, Interview,
Angebot), ein vereinbarter oder verschobener Termin, eine
Gesprächsnotiz oder eine zugeordnete E-Mail. Die Erinnerung ist dann
auf „hinfällig“ gesetzt, nicht gelöscht, und an der Bewerbung steht ein
Eintrag „Nachfrage erledigt“.

**Wenn du trotzdem nachfragen willst:** plane die Nachfrage neu
(*„Erinnere mich in zwei Wochen, bei der Firma nachzufragen“*). Was du
NACH dem Gespräch einplanst, bleibt stehen.

### Mein Termin wurde verschoben — was passiert mit der Vorbereitung? (v1.7.142, #1123)

**Sie zieht mit.** Gibt es genau eine offene Vorbereitung zu dieser
Bewerbung, rückt ihre Fälligkeit um dieselbe Zahl Tage nach hinten; sie
steht nicht mehr als „überfällig“ da. Titel und Text ändert PBP nicht
(das ist dein Text), sondern hängt „Termin verschoben von … auf …“ an
und sagt dir, wenn im Titel noch das alte Datum steht. Bei mehreren
Vorbereitungen fragt PBP nach, bei einer Absage schlägt es „hinfällig“
vor.

### Bei einer Stelle steht „Weiterverbreiter“ — was heisst das? (#1120)

**Kurz:** Die Stelle kam ueber eine Seite herein, die Anzeigen anderer
nur **kopiert**. Die Anzeige selbst gibt es meist wirklich — aber beim
Arbeitgeber, nicht auf dieser Seite.

**Was du tun solltest:** Such die Stelle auf der Karriereseite der Firma
(der Firmenname steht im Vermerk in Klammern) und bewirb dich dort. Sag
Claude einfach: *„Such mir das Original zu dieser Stelle beim
Arbeitgeber.“*

**Warum PBP das so deutlich sagt:**

- **Das Datum stimmt nicht.** Auf der Kopie steht der Tag, an dem sie
  kopiert wurde. Im ersten Fall lief die echte Anzeige schon seit Juni,
  die Kopie sah aus wie von gestern. PBP zeigt das Datum deshalb als
  *unbekannt*.
- **Ort und Titel koennen falsch sein.** Die Kopie nannte die
  Nachbarstadt statt des Arbeitsorts und formulierte den Titel um.
- **Vielleicht hast du dich schon beworben.** Genau das war im ersten
  Fall so: die Kopie kam als „neu“, die Bewerbung auf das Original lief
  schon drei Wochen. Seit v1.7.143 sagt PBP das direkt an der Stelle
  (siehe „Schon beworben?“ weiter unten).

Welche Seiten als Kopier-Seiten gelten und warum, steht auf
[Jobportale](Jobportale#weiterverbreiter-kopien-statt-anzeigen-1120).
Eine Seite kommt nur auf die Liste, wenn es dafuer einen Beleg gibt.

### An einer Stelle steht „Schon beworben?“ — was heißt das? (v1.7.143, #1126)

PBP vergleicht jede Stelle mit deinen Bewerbungen und sagt es **direkt an
der Stelle**, in der Liste und im Detail. Du musst dafür nicht Claude
fragen.

- **„Schon beworben … — die Bewerbung läuft noch“ (gelb):** Auf diese
  Anzeige oder eine Kopie davon hast du dich beworben, und die Bewerbung
  ist noch offen. Nicht noch einmal bewerben — **Zur Bewerbung** bringt
  dich dorthin, dort kannst du nachfassen.
- **Mit Fragezeichen („Schon beworben? Bewerbung vom …“):** Firma und
  Titel passen, die Adresse ist eine andere. Das ist oft dieselbe Anzeige
  auf einem anderen Portal. PBP weiß es nicht sicher — schau kurz nach.
- **„… — Abgelehnt“ (grau):** Die Bewerbung ist abgeschlossen. Eine
  Neuausschreibung kann eine zweite Chance sein, aber nur, wenn sich seit
  dem Absagegrund etwas geändert hat. Der Grund steht im Detail der
  Stelle, wenn er dokumentiert ist.
- **„Läuft über &lt;Vermittler&gt;“:** Eine laufende Bewerbung über einen
  Vermittler nennt diese Firma als Endkunden. Prüfen, ob es dieselbe
  Stelle ist. Steht die Firma nur in den Notizen der Bewerbung, sagt
  der Hinweis ausdrücklich, dass es eine Vermutung ist: „ob es der
  Endkunde ist, bleibt offen“ (seit v1.7.158, #1198).

**PBP ändert dabei nichts.** Die Stelle bleibt in der Liste, nichts wird
aussortiert.

**Es steht nichts da, obwohl ich mich beworben habe?** Dann kennt PBP die
Bewerbung nicht unter dieser Firma oder Adresse. Hast du dich über einen
Vermittler beworben, trage bei der Bewerbung das Feld **Endkunde** ein —
dann findet PBP sie. Mehr dazu unter
[Stellen](Tab-Stellen#schon-beworben--der-hinweis-an-der-stelle-v17143-1126-1117).

### #646 — `stellen_bulk_bewerten` / `stellen_auto_aussortieren` haengen 4 Minuten

**Symptom (vor beta.74):** Aufruf von `stellen_bulk_bewerten` oder
`stellen_auto_aussortieren` mit grossen Treffermengen lief reproduzierbar
in einen 4-Minuten-Timeout, auch bei Dry-Run mit nur 5 Treffern.

**Ursache:** Bei `stellen_auto_aussortieren` macht Ollama N sequentielle
Inferenz-Calls (je 5-30s lokal). 50 Stellen × 10s = 8 Min → Client-Timeout.
Bei `stellen_bulk_bewerten` SQLite-Lock-Konflikt mit dem parallelen
Auto-Engine-Step `_run_auto_refetch_descriptions`.

**Loesung in beta.74:**

- `stellen_auto_aussortieren` hat jetzt einen **Hard-Cap von 10 Stellen
  pro Lauf** (vorher 50) und ein **Wall-Clock-Budget von 180s**. Bei
  Erreichen kommt `status='teilweise'` mit Teil-Ergebnis statt stillem
  Haengen. Idempotent fortsetzbar — einfach erneut aufrufen.
- `stellen_bulk_bewerten` hat ein **90s-Budget** mit klarem
  `status='timeout'`-Return. Bei Timeout: engere Filter (`max_treffer`,
  `min_score`) oder kurz warten bis Auto-Engine-Step durch ist.

**Update:** Seit beta.101 (#691) liegt das Budget von
`stellen_auto_aussortieren` bei **50s** Default (bis 90s via
`max_dauer_sek`); bei Erreichen kommt ein sauberes Teil-Ergebnis.

**Workaround bei aelteren Versionen:** Einzelne `stelle_bewerten`-Calls
in Schleife — funktioniert, ist aber langsamer.

**Allgemeine Wurzel behoben in beta.105 (#723):** Dashboard und MCP-Server
sind zwei Prozesse, die sich dieselbe `pbp.db` teilen — SQLite erlaubt nur
einen Schreiber. Pflegtest du im Dashboard, waehrend Claude ueber den MCP
schreibt, konnte ein Write sporadisch in den 4-Minuten-Client-Timeout laufen
("MCP antwortet nicht"). Jetzt wartet ein Write bis zu 30s auf die Freigabe
des anderen (`busy_timeout`, WAL-Modus) und geht dann durch, statt zu haengen
oder sofort zu scheitern. Ein geleakter Write-Lock wird zusaetzlich am
Tool-Ende automatisch zurueckgerollt (#708). Falls doch mal etwas haengt:
Dashboard-Tab kurz schliessen oder Claude Desktop neu starten loest es.
