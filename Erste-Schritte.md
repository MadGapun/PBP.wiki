# Erste Schritte

Du hast PBP installiert und Claude Desktop ist bereit? Dann kann es losgehen. Diese Seite fuehrt dich durch die ersten fuenf Schritte — von der Profilerstellung bis zur fertigen Bewerbung.

> Keine Sorge, du musst nichts vorbereiten. PBP fuehrt dich durch alles. Und wenn du irgendwo nicht weiterweisst, frag einfach Claude — genau dafuer ist er da.

---

## Voraussetzungen

Bevor du loslegst, stelle sicher:

- **Claude Desktop** ist installiert und laeuft ([Download](https://claude.ai/download)) — Free reicht zum Ausprobieren, [Pro empfohlen](https://github.com/MadGapun/PBP#voraussetzungen) fuer taegliche Nutzung
- **PBP** ist installiert und eingerichtet — siehe [Installation](Installation)

Wenn beides steht, oeffne Claude Desktop. Unten im Chat siehst du das MCP-Symbol — das zeigt dir, dass PBP verbunden ist.

---

## Schritt 1: Profil erstellen

![So sieht PBP aus, wenn du noch kein Profil hast](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/00_willkommen.png)

Oeffne Claude Desktop und tippe einfach:

> **"Starte die Ersterfassung"**

Claude fuehrt dich durch ein lockeres Gespraech (ca. 10-15 Minuten). Keine Formulare, keine Pflichtfelder — einfach reden. Claude fragt dich nach:

1. **Persoenliche Daten** — Name, Kontakt, Standort
2. **Berufserfahrung** — Positionen und Projekte (Claude nutzt die STAR-Methode, damit deine Erfahrung spaeter auf dem CV richtig rueberkommt)
3. **Ausbildung & Skills** — mit Levels und Aktualitaet
4. **Praeferenzen** — Gehalt, Remote, Teilzeit, Reisebereitschaft

### Der Turbo: Dokument-Upload

Du hast schon einen Lebenslauf rumliegen? Noch besser. Lade ihn einfach als PDF oder DOCX in Claude Desktop hoch und sag:

> **"Lade meinen Lebenslauf"**

PBP extrahiert die Daten automatisch und fragt nur noch nach, was fehlt. **Das spart dir locker 80% der Ersterfassung.** Alte Formatierungen und schiefe Formulierungen werden nicht uebernommen — nur die harten Fakten: Was hast du gemacht, wo, wie lange, mit welchen Tools.

Nach der Ersterfassung zeigt dir das Dashboard, was noch fehlt:

![Dashboard zeigt, welche Profil-Bereiche noch unvollstaendig sind](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/00b_profil_unvollstaendig.png)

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
| **Quellen** | Bundesagentur, Hays, Kimeta | Welche Jobportale durchsucht werden |

> Tipp: Fang mit 2-3 schnellen Quellen an — Bundesagentur, Hays und Kimeta liefern zuverlaessig Ergebnisse. Du kannst spaeter jederzeit weitere Portale aktivieren (insgesamt 18 verfuegbar).

---

## Schritt 3: Stellen finden

Jetzt wird es spannend:

> **"Suche nach Stellen"**

PBP durchsucht alle aktiven Portale gleichzeitig, erkennt Duplikate automatisch und bewertet jede Stelle anhand deines Profils. Im Dashboard (`localhost:8200`) siehst du die Ergebnisse sofort — sortiert nach Fit-Score, Entfernung oder Gehalt.

Fuer jede Stelle kannst du dir eine **Fit-Analyse** erstellen lassen:

> **"Mach eine Fit-Analyse fuer Stelle #3"**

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

![So sieht dein Dashboard aus wenn alles laeuft — Bewerbungen, Termine, Follow-ups](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/00c_dashboard_vollstaendig.png)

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
| "Zeige mir die besten Stellen" | Stellen nach Fit-Score sortiert |
| "Mach eine Fit-Analyse fuer Stelle #3" | Detaillierter Vergleich Profil vs. Stelle |
| "Schreibe ein Anschreiben fuer die Hays-Stelle" | Personalisiertes Anschreiben |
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

- **Lade deinen bestehenden Lebenslauf hoch** — Das spart dir 80% der Ersterfassung. PBP extrahiert alles Relevante und fragt nur nach, was fehlt.

- **Fang mit 2-3 schnellen Quellen an** — Bundesagentur, Hays und Kimeta liefern zuverlaessig Ergebnisse. Du kannst spaeter jederzeit mehr aktivieren.

- **Nutze das Dashboard parallel zu Claude Desktop** — Claude ist dein Gespraechspartner, das Dashboard (`localhost:8200`) deine Uebersicht. Beides zusammen ergibt das volle Bild.

- **Erzaehl auch von Hobbys und Ehrenamt** — Versteckte Skills stecken ueberall. Vereinsarbeit zeigt Organisationstalent, Ehrenamt zeigt Verantwortung, ein technisches Hobby zeigt Leidenschaft. Claude erkennt das und baut es ein.

- **Keine Angst vor "falschen" Eingaben** — Es gibt keine. Claude versteht dich auch mit halben Saetzen, Tippfehlern oder wenn du nicht genau weisst, was du willst. Einfach losreden.

- **Frag nach Feedback** — Sag zum Beispiel *"Schau mal ueber meinen Lebenslauf"* oder *"Was koennte ich besser machen?"*. PBP gibt dir ehrliche Rueckmeldung — kein Schoenreden.

---

> Bereit? Oeffne Claude Desktop, tippe **"Starte die Ersterfassung"** und leg los. In 15 Minuten hast du dein Profil. Alles andere kommt Schritt fuer Schritt.
