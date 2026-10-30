# Erste Schritte

Du hast PBP installiert und Claude Desktop ist bereit? Dann kann es losgehen. Diese Seite fuehrt dich durch die ersten fuenf Schritte — von der Profilerstellung bis zur fertigen Bewerbung.

> Keine Sorge, du musst nichts vorbereiten. PBP fuehrt dich durch alles. Und wenn du irgendwo nicht weiterweisst, frag einfach Claude — genau dafuer ist er da.

> Unsicher, was du tippen sollst? Sag Claude einfach **"Starte die Ersterfassung"** — oder **"Willkommen"** fuer einen Ueberblick.

---

## Ersterfassung ohne Berufserfahrung (v1.7.140, #1108)

Die Ersterfassung endet auch ohne Berufserfahrung oder Ausbildung, etwa
beim Berufseinstieg. Der gespeicherte Fortschritt zählt mit.

## Voraussetzungen

Bevor du loslegst, stelle sicher:

- **Claude Desktop** ist installiert und laeuft ([Download](https://claude.ai/download)) — Free reicht zum Ausprobieren, [Pro empfohlen](https://github.com/MadGapun/PBP#voraussetzungen) fuer taegliche Nutzung
- **PBP** ist installiert und eingerichtet — siehe [Installation](Installation)

Wenn beides steht, oeffne das Dashboard (Desktop-Verknuepfung „PBP Bewerbungs-Portal“). **Oben links steht gruen „Claude Desktop: verbunden“**, sobald Claude PBP gefunden hat — das ist der Nachweis, dass alles bereit ist. Steht dort „nicht verbunden“: Claude Desktop komplett beenden (Rechtsklick auf das Symbol in der Taskleiste → Beenden) und neu starten.

### So arbeiten Dashboard und Claude zusammen (seit v1.7.133)

| | Wofuer |
|---|---|
| **Dashboard** | Uebersicht und Verwaltung: Stellen, Bewerbungen, Termine, Dokumente |
| **Claude Desktop** | Gespraech und Texte: Profil erfassen, Anschreiben, Vorbereitung |
| **Die Verbindung** | Knoepfe mit „… mit Claude“ legen einen Text in die Zwischenablage. In Claude mit Strg+V einfuegen und abschicken — auf den genauen Wortlaut kommt es nicht an. |

Der Einstieg auf dem Dashboard hat **einen** Weg: 1. Lebenslauf hochladen, 2. „Gespraech mit Claude starten“ — Claude ergaenzt, was im Lebenslauf fehlt. Wer keinen Lebenslauf hat, faengt mit Schritt 2 an. In Claude kannst du auch einfach tippen: **„Starte die Ersterfassung“**.

**Ohne Profil** zeigen „Stellen“, „Bewerbungen“ und „Suche & Bewertung“ (ab 1.8.0) dieselbe Karte mit demselben Knopf, **„Lebenslauf hochladen“**; alles andere ist ohne Profil noch leer und bleibt ausgeblendet. Der Knopf öffnet den Dialog „Dein Profil anlegen“. Er fragt nach deinem Namen (die E-Mail-Adresse ist freiwillig); danach folgt der Willkommens-Assistent mit dem Upload. Derselbe Knopf steht auf dem Dashboard — es gibt einen Weg, nicht vier.

---

## Schritt 1: Profil erstellen

![So sieht PBP aus, wenn du noch kein Profil hast](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/00_willkommen.png?v=181)

> **✍️ Wichtigster Tipp gleich vorab:** Wenn du bereits einen
> Lebenslauf, Anschreiben oder Zeugnisse hast — lade sie zuerst hoch.
> Du sparst dir damit 80% der Ersterfassung. Erst danach das Interview
> starten, um die Luecken zu fuellen. Sonst tippst du dich 15 Minuten
> durch ein Gespraech und merkst am Ende: „Ah — ich haette ja
> auch meinen alten CV nehmen koennen.“

### Variante A: Bestehende Dokumente hochladen (empfohlen)

Du hast einen alten Lebenslauf, Anschreiben oder Arbeitszeugnisse?
**Damit anfangen.** Im Dashboard auf der Startseite oder unter
*Dokumente* per Drag & Drop einfach reinziehen, oder in Claude Desktop
hochladen und sagen:

> **"Lade meinen Lebenslauf"**

PBP extrahiert die harten Fakten automatisch — Positionen,
Zeitraeume, Skills, Ausbildung. Alte Formatierungen und schiefe
Formulierungen werden **nicht** uebernommen, nur die Substanz.
Anschliessend zeigt das Dashboard, was noch fehlt, und du kannst
gezielt die Luecken fuellen (siehe Variante B).

Funktioniert mit: PDF, DOCX, sogar Bildern (OCR), und mit mehreren
Dokumenten gleichzeitig — PBP fuehrt zusammen.

### Variante B: Gefuehrtes Gespraech (wenn nichts vorliegt)

Wenn du keinen aktuellen Lebenslauf zur Hand hast oder neu anfangen
willst, oeffne Claude Desktop und sag:

> **"Starte die Ersterfassung"**

Claude fuehrt dich durch ein lockeres Gespraech (ca. 10–15 Minuten).
Keine Formulare, keine Pflichtfelder — einfach reden. Gefragt
wird:

1. **Persoenliche Daten** — Name, Kontakt, Standort
2. **Berufserfahrung** — Positionen und Projekte (Claude nutzt die STAR-Methode, damit deine Erfahrung spaeter auf dem CV richtig rueberkommt)
3. **Ausbildung & Skills** — mit Levels und Aktualitaet
4. **Praeferenzen** — Gehalt, Remote, Teilzeit, Reisebereitschaft

### Nach Variante A oder B: Dashboard zeigt offene Punkte

![Dashboard zeigt, welche Profil-Bereiche noch unvollstaendig sind](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/00b_profil_unvollstaendig.png?v=181)

---

## Schritt 2: Suchkriterien festlegen

Jetzt sag Claude, was du suchst:

> **"Starte den Jobsuche-Workflow"**

Claude hilft dir, dein Suchprofil zu definieren:

| Kriterium | Beispiel | Wozu |
|-----------|---------|------|
| **MUSS-Keywords** | "Python", "Projektmanager" | Stellen *muessen* diese Begriffe enthalten |
| **PLUS-Keywords** | "Remote", "Teamleitung" | Stellen mit diesen Begriffen werden hoeher bewertet |
| **AUSSCHLUSS-Keywords** | "Praktikum", "Zeitarbeit" | Stellen mit diesen Begriffen werden ausgefiltert |
| **Standort & Radius** | "Hamburg, 50 km" | Wo du arbeiten moechtest |
| **Gehalt** | "55.000 - 70.000 EUR" | Deine Gehaltsvorstellung |
| **Quellen** | die Empfehlung für dein Profil | Welche Jobbörsen durchsucht werden |

> Tipp: Übernimm die Empfehlung unter **Einstellungen › Quellen** — PBP wählt sie nach deinem Berufsfeld aus und lässt Quellen weg, die gerade nicht liefern. Weitere Börsen kannst du jederzeit unter **Erweitert › Quellen im Detail** dazunehmen (siehe [Jobportale](Jobportale)).

---

## Schritt 3: Stellen finden

Jetzt wird es spannend:

> **"Suche nach Stellen"**

PBP durchsucht alle aktiven Portale gleichzeitig, erkennt Duplikate automatisch und bewertet jede Stelle danach, wie gut die Anzeige deine Suchbegriffe trifft. Im Dashboard (`localhost:8200`) siehst du die Ergebnisse sofort — sortiert nach Punkten, Entfernung oder Gehalt.

Fuer jede Stelle kannst du dir eine **Fit-Analyse** erstellen lassen:

> **"Mach eine Fit-Analyse für die Stelle JOB-3f9a1c2e"**

Die Kennung steht auf jeder Stellenkarte; du kannst auch Titel und Firma nennen.

Claude vergleicht dein Profil Punkt fuer Punkt mit der Stellenbeschreibung — ehrlich, nicht schoengerechnet.

---

## Schritt 4: Bewerben

Du hast eine passende Stelle gefunden? Dann sag einfach:

> **"Schreibe eine Bewerbung fuer die Stelle bei [Firma]"**

PBP erstellt:

1. Einen **angepassten Lebenslauf** — Skills und Erfahrung nach Relevanz fuer genau diese Stelle sortiert
2. Ein **personalisiertes Anschreiben** — basierend auf deinem Profil und der konkreten Stellenbeschreibung

Beide Dokumente bekommst du als DOCX, damit du den Feinschliff selbst machen kannst. PBP bewirbt sich nie automatisch fuer dich — du behaltst immer die Kontrolle.

> Noch schneller geht es mit: **"Starte eine gefuehrte Bewerbung"** — Claude fuehrt dich dann von der Fit-Analyse ueber den CV bis zum Anschreiben in einem Durchlauf.

---

## Schritt 5: Nachverfolgen

![So sieht dein Dashboard aus wenn alles laeuft — Bewerbungen, Termine, Follow-ups](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/00c_dashboard_vollstaendig.png?v=181)

Bewerbung abgeschickt? Damit sie nicht in Vergessenheit geraet:

> **"Zeige meine Bewerbungen"**

Im Dashboard und ueber Claude behaltst du den Ueberblick:

- **Status aktualisieren** — von "offen" ueber "Interview" bis "Angebot"
- **Follow-ups planen** — Erinnerungen, damit du rechtzeitig nachhakst
- **E-Mails importieren** — Zieh Antwort-Mails per Drag & Drop ins Dashboard, PBP erkennt automatisch ob es eine Eingangsbestaetigung, Einladung oder Absage ist
- **Statistiken auswerten** — Conversion-Rates, Timeline, Quellenanalyse

> **"Plane einen Follow-up fuer die Bewerbung bei Firma XY"**

---

## Wie spreche ich mit PBP?

Du musst keine Befehle kennen. Keine spezielle Syntax. Rede mit Claude wie mit einem Menschen — auch mit Tippfehlern, halben Saetzen oder wenn du nicht genau weisst, wie man es "richtig" fragt.

Hier ein paar Beispiele:

| Was du sagen kannst | Was PBP tut |
|---------------------|-------------|
| "Starte die Ersterfassung" | Profilerstellung im Gespraech |
| "Lade meinen Lebenslauf" | Dokument-Upload und automatische Extraktion |
| "Suche nach Python-Entwickler-Stellen in Hamburg" | Multi-Portal-Jobsuche |
| "Zeige mir die besten Stellen" | Stellen nach Punkten sortiert |
| "Mach eine Fit-Analyse für die Stelle JOB-3f9a1c2e" | Detaillierter Vergleich Profil vs. Stelle |
| "Schreibe ein Anschreiben für die Stelle bei Musterbetrieb" | Personalisiertes Anschreiben |
| "Erstelle einen angepassten Lebenslauf fuer Firma XY" | Stellenspezifischer CV |
| "Exportiere meinen Lebenslauf als DOCX" | Standard-CV-Export |
| "Bereite mich auf das Interview bei Firma XY vor" | Interview-Simulation mit Feedback |
| "Wie sollte ich beim Gehalt verhandeln?" | Gehaltsverhandlungs-Coaching |
| "Bewerte meinen Lebenslauf fuer die Stelle bei Firma XY" | 3-Perspektiven-Analyse (Personalberater, ATS, Recruiter) |
| "Welche Skills fehlen mir fuer die Stelle?" | Skill-Gap-Analyse |
| "Zeige meine Bewerbungsstatistiken" | Conversion-Rates und Uebersicht |
| "Plane einen Follow-up fuer die Bewerbung bei Firma XY" | Erinnerung in X Tagen |
| "Ich hab ne Absage bekommen, was mach ich falsch?" | Ablehnungs-Coaching mit konkreten Verbesserungen |

> Du kannst auch einfach aufs Mikrofon in Claude Desktop druecken und **sprechen**. Besonders beim Interview-Training macht das einen riesigen Unterschied — du uebst, frei zu antworten, statt Texte zu tippen.

---

## Tipps fuer den Einstieg

- **Etwas klemmt oder dir fehlt was?** Sag es einfach Claude — er versucht
  zuerst eine Sofortloesung und formuliert dir sonst den fertigen,
  anonymisierten Fehler-/Wunsch-Report zum Einfuegen auf GitHub
  (Prompt `problem_melden`, siehe [FAQ](FAQ)). Ohne GitHub-Konto: Mail an **PBP-Service@Elwosa.de**.


- **Lade deinen bestehenden Lebenslauf hoch** — Das spart dir 80% der Ersterfassung. PBP extrahiert alles Relevante und fragt nur nach, was fehlt.

- **Fang mit der Quellen-Empfehlung an** — sie passt zu deinem Berufsfeld und enthält keine Quelle, die gerade nicht liefert. Du kannst später jederzeit mehr aktivieren.

- **Nutze das Dashboard parallel zu Claude Desktop** — Claude ist dein Gespraechspartner, das Dashboard (`localhost:8200`) deine Uebersicht. Beides zusammen ergibt das volle Bild.

- **Erzaehl auch von Hobbys und Ehrenamt** — Versteckte Skills stecken ueberall. Vereinsarbeit zeigt Organisationstalent, Ehrenamt zeigt Verantwortung, ein technisches Hobby zeigt Leidenschaft. Claude erkennt das und baut es ein.

- **Keine Angst vor "falschen" Eingaben** — Es gibt keine. Claude versteht dich auch mit halben Saetzen, Tippfehlern oder wenn du nicht genau weisst, was du willst. Einfach losreden.

- **Frag nach Feedback** — Sag zum Beispiel *"Schau mal ueber meinen Lebenslauf"* oder *"Was koennte ich besser machen?"*. PBP gibt dir ehrliche Rueckmeldung — kein Schoenreden.

- **🆔 Mit Claude ueber konkrete Eintraege reden — IDs nutzen.** Jede
  Stelle, Bewerbung und jedes Dokument hat eine eindeutige ID. Im
  Dashboard siehst du sie an der Karte (kleine Schrift, oft mit
  Hash-Symbol). **Klick darauf kopiert die ID in die Zwischenablage**
  — du kriegst eine kurze "ID kopiert"-Bestaetigung. Diese ID
  kannst du dann in Claude reinpasten: *"Schau dir Bewerbung 8f3a2b1c
  an"* oder *"Welcher Score hat Stelle abc12345?"*. Claude erkennt
  die ID und weiss exakt welches Objekt du meinst, ohne Verwechslungen
  mit Stellen aehnlicher Firmen oder Titel.

---

> Bereit? Hast du einen alten Lebenslauf? Dann **lade ihn hoch** —
> das ist der schnellste Start (siehe Schritt 1, Variante A). Wenn
> nicht: Claude Desktop oeffnen, **"Starte die Ersterfassung"**
> tippen, und in 15 Minuten hast du dein Profil. Alles andere kommt
> Schritt fuer Schritt.
