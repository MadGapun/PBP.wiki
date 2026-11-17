# Lokale KI & KI-Steuerung

PBP arbeitet mit **zwei** AI-Schichten: einer **lokalen** AI (Ollama
auf deinem Rechner, kostenlos) und **Claude Desktop** (Anthropic-API,
Token-basiert). Diese Seite erklaert wie sie zusammenspielen und wie
du steuerst, was wo passiert.

## Was PBP lernt, nachlesbar (v1.7.140, #792, #1107)

Unter **Einstellungen › Lokale KI** zeigt PBP, aus welchen Quellen es
lernt (mit ausdrücklichem „nein“ für das, was nicht einfließt), ein
Protokoll je Lernlauf (mit Grund, wenn nichts gelernt wurde) und einen
Export der Lerndaten als ZIP. „Lernen aus“ hält jetzt jeder Lauf ein,
und ein Lauf startet nicht doppelt.

Über Claude: `lernprotokoll_anzeigen`, `lerndaten_exportieren`.

## Die zwei Schichten

### Lokale AI (Ollama)

- **Wo:** deinem eigenen Rechner, keine Cloud
- **Wofuer:** Routine-Klassifikation, Skills extrahieren, schnelle
  Vorsortierung
- **Kostenlos** und **offline-faehig**
- **Modell:** waehlbar (kleinere = schneller, groessere = praeziser)
- **Persoenlichkeit:** Elwosa — britisch ironische Sidebar-Begleitung
  (siehe [Elwosa](Elwosa))

### Claude Desktop

- **Wo:** Anthropic-API ueber Claude Desktop
- **Wofuer:** komplexe Aufgaben — Anschreiben generieren, Interview-
  Coaching, Profil-Ersterfassung, Stellen-Analyse
- **Token-Verbrauch** — schnell teurer bei Bulk-Operationen
- **Granular abschaltbar** (siehe unten)

## Granulare KI-Steuerung (#425, seit beta.56)

Settings → Lokale KI → Sektion **„KI-Unterstuetzung (Claude)"**:

### Master-Schalter

Wenn aus, blockt PBP **alle** Claude-getriebenen Operationen mit einem
freundlichen Hinweis. Manuelle Tools (Profil pflegen, Bewerbungen
tracken, Standard-CV exportieren) und der Dashboard-Button „Jetzt
suchen" bleiben **immer** nutzbar — auch bei Master=False. Damit
wird PBP nie ganz nutzlos.

### Sieben Feature-Toggles

| Toggle | Was es kontrolliert |
|---|---|
| **Jobsuche via Claude** | `jobsuche_starten` ueber Claude. Dashboard-Button bleibt unabhaengig. |
| **Dokumentenanalyse** | Profil aus Lebenslauf-Uploads extrahieren |
| **Stellenanalyse / Fit-Bewertung** | `fit_analyse`, `skill_gap_analyse`, Score-Refinement |
| **Bewerbungs-Erstellung** | Angepasster CV, Fachprofil, Anschreiben generieren |
| **Coaching** | Interview-Sim, Gehaltsverhandlung, Ablehnungs-Analyse |
| **Profil-Ersterfassung** | Gefuehrtes Interview |
| **KI-Hinweise** | Dashboard-Recommendations die auf Claude verweisen |

Default: **alles aktiv**.

### MCP-Tools fuer Claude

Du kannst Toggles auch im Chat schalten:

> „Schalte Coaching ab."
> „Was ist gerade an KI aktiv?"
> „Master-Switch aus."

Tools: `ki_features_lesen`, `ki_features_setzen`.

> „Wie gut ist die lokale KI?“ — dafür gibt es `ki_lernstand` (nur lesend).

## Lokale-AI-Section in den Settings

Direkt darunter folgt die klassische Verwaltung der lokalen AI:

- **Modell-Auswahl** mit Pull-Buttons fuer empfohlene Modelle (seit v1.7.150 mit
  Fortschrittsbalken: Prozent und ein Satz, was gerade passiert; kein Abbruch
  mehr nach zehn Minuten)
- **Health-Check** — Modell installiert? Ollama erreichbar?
- **Aktiviert / Pausiert / Off** als drei Zustaende
- **Routing-Tabelle** pro LLM-Task einstellbar (lokal / Claude /
  manuell)
- **Elwosa-Konfiguration** (Frequenz-Slider, Tonfall, Trigger-Klassen)
- **„Ollama starten"-Button** (seit beta.60 / #637) — erscheint wenn
  Ollama gerade nicht erreichbar ist (z.B. nach Taskmanager-Stop oder
  Reboot). Klick spawnt `ollama serve` als losgeloesten Subprocess
  und pollt 30s ob es greift. Bei nicht installiertem Ollama-Binary
  kommt eine klare Fehlermeldung mit Download-Link.

## Welches Modell? Der Katalog hat einen Stand (seit v1.7.97 / #785)

PBP empfiehlt drei Groessen. Bis v1.7.96 stand dort unveraendert die
Auswahl von Ende 2024; jetzt die aktuelle Generation — nachgemessen am
13.09.2026 auf ollama.com:

| Klasse | Modell | Download | Arbeitsspeicher |
|---|---|---|---|
| Klein | `qwen3:4b` | 2,5 GB | 8 GB |
| **Standard (empfohlen)** | `qwen3:8b` | 5,2 GB | 16 GB |
| Gross | `qwen3:14b` | 9,3 GB | 32 GB, besser mit GPU |

Die Liste traegt ihren **Stand** (in den Einstellungen zu sehen). Vor
jedem Release prueft PBP, ob er aelter als sechs Monate ist — sonst
waere dieselbe Liste in einem Jahr wieder veraltet.

**Du hast schon ein aelteres Modell?** Dann steht im Lokale-KI-Tab ein
Hinweis wie *"qwen2.5:7b hat einen Nachfolger: qwen3:8b"* mit einem
Knopf zum Laden. PBP laedt nichts von selbst und stellt nichts um — das
bisherige Modell laeuft weiter, bis du wechselst.

**Denkmodus:** Die Qwen3-Modelle schreiben in der Vorgabe erst ihre
Ueberlegungen und dann die Antwort. PBP schaltet das ab und entfernt
einen trotzdem gelieferten Denkblock, bevor es die Antwort auswertet.

## Ollama bleibt warm — Cold-Start vermeiden (seit beta.62 / #638)

Ollama entlaedt das Modell standardmaessig nach 5 Min Inaktivitaet aus
dem RAM. Der erste Aufruf danach kostet 50-60s (Cold-Load) — was bei
Bulk-Tools wie `stellen_auto_aussortieren` in MCP-Timeouts geht.

PBP wirkt dem mit drei Layern entgegen:

1. **`keep_alive=60m`** in jedem `/api/generate`-Call → Modell bleibt
   60 Min im RAM nach jedem Aufruf
2. **Background-Warmup-Loop** im MCP-Server-Prozess: alle 4 Min ein
   Dummy-Ping mit `num_predict=1`, damit das Modell quasi nie kalt
   wird. Greift nur wenn `user_state=active`.
3. **Pre-Warmup vor Bulk-Operationen** wie `stellen_auto_aussortieren`
   — falls das Modell wider Erwarten kalt ist, zahlt der User die
   50-60s **einmal hier** statt MCP-Timeout zu riskieren.

Manuell triggerbar via `POST /api/llm/warmup` oder im Dashboard ueber
den "Status neu pruefen"-Workflow.

## Kontextfenster — nichts wird still abgeschnitten (seit v1.7.90 / #787)

Das **Kontextfenster** (`num_ctx`, in Tokens) bestimmt, wie viel Text Ollama auf einmal sieht. Bis v1.7.89 setzte PBP keinen Wert — Ollama nahm dann sein eigenes, kleines Vorgabefenster und **schnitt längere Prompts still ab**. Das Modell bewertete einen Torso, und die Antwort sah aus wie jede andere.

Seitdem gilt:

- **Vorgabe 8.192 Tokens.** Gemessen passt der größte Prompt, den PBP an die lokale KI schickt (rund 5.000 Zeichen), samt Antwort sicher hinein.
- **Ein fester Wert pro Profil**, kein mitwachsender: ändert sich das Fenster, lädt Ollama das Modell neu — genau der Kaltstart, den der Warmup vermeiden soll. Warmup und echter Aufruf schicken deshalb denselben Wert.
- **Passt ein Prompt nicht, sagt PBP das.** Ein sicher zu langer Prompt wird gar nicht erst abgeschickt; meldet Ollama nach dem Aufruf einen vollen Kontext, wird die Antwort verworfen. Die Aufgabe geht dann an Claude, und der Grund steht dabei. Elwosa meldet den Grund als Fehler.

Einstellen über Claude:

```
ollama_kontext()                              → aktueller Wert
ollama_kontext(aktion="setzen", wert=16384)   → größeres Fenster
ollama_kontext(aktion="zuruecksetzen")        → zurück auf 8.192
```

Erlaubt sind ganze Zahlen von 2.048 bis 131.072; ein ungültiger Wert wird abgewiesen, nicht still korrigiert.

**Speicherbedarf:** Ein größeres Fenster braucht mehr Arbeitsspeicher (KV-Cache). Ollama halbiert ihn mit zwei Umgebungsvariablen, die du vor dem Start von Ollama setzt:

```
OLLAMA_KV_CACHE_TYPE=q8_0
OLLAMA_FLASH_ATTENTION=1
```

Damit sind 16.384 Tokens auch auf Grafikkarten mit 8 GB realistisch.

---

## Ollama als Hintergrund-KI (seit beta.63 / #638 Stufe 1+3)

PBP nutzt Ollama nicht nur als Tool wenn du es ansprichst — es laeuft
**automatisch** mit:

> **Periodisches Lernen:** Pattern-Analyse und Doku-Lernen laufen seit
> beta.94 (#677) ueber den Automatik-Scheduler — Intervall einstellbar
> unter [Tab-Einstellungen](Tab-Einstellungen).
>
> **Zeitkontext:** Seit beta.96 bekommt jeder lokale LLM-Aufruf das
> aktuelle Datum mitgeliefert — Zeitangaben wie „seit 2019" werden
> korrekt gegen das echte Jahr gerechnet (#679-Folge).

### Transparenz: Was wurde aussortiert, was wurde gelernt (beta.104, #689 Teil 1)

In **Einstellungen → Lokale KI** gibt es zwei aufklappbare Bereiche:

- **„Was wurde aussortiert?"** — listet jede Auto-Aussortierung mit Titel,
  Firma und der KI-Begruendung. Pro Stelle ein **Zurueckholen**-Button;
  jede Korrektur fliesst als Few-Shot-Beispiel ins Lernen zurueck.
- **„Lernprotokoll"** — zeigt dauerhaft, was die lokale KI aus deinem
  Verhalten gelernt hat (`learning_insights`). Loeschen einzelner
  Erkenntnisse + Komplett-Reset folgen (#689 Teil 2).

Endpoint fuer eigene Auswertungen: `GET /api/local-ai/auto-dismissed`.

### Auto-Aussortierung nach jeder Jobsuche

Nach jeder erfolgreich abgeschlossenen Jobsuche bewertet Ollama die
neu gefundenen Stellen automatisch und sortiert die offensichtlich
unpassenden aus. Bedingungen:

- Ollama erreichbar + `user_state=active`
- Setting `auto_dismiss_after_search=true` (Default ON)
- Max 30 Stellen pro Auto-Run (Schutz vor langen RAM-Blocks)

**Was du merkst:** "Jobsuche druecken → 30 Stellen rein → 10 davon
sind nach 2 Min schon weg, mit Begruendung."

Auto-Aussortierungen sind in der DB mit Praefix `auto:` getaggt — so
unterscheidbar von manuellen Entscheidungen.

### Die lokale KI lernt aus deinen Entscheidungen und denen von Claude

Dafür musst du nichts einstellen. Sobald die lokale KI eingeschaltet ist, lernt sie von selbst; mit dem KI-Schalter (siehe unten) hört es auf.

**Was PBP sich je Stelle merkt:** wer entschieden hat (du, Claude, die lokale KI oder eine Regel), ob Claude die Anzeige gelesen hat und was die lokale KI zu dieser Stelle gesagt hat. Das gilt auch für Stellen, die schon vor dem Update da waren: PBP leitet es beim ersten Start aus den vorhandenen Angaben ab. Was sich nicht sicher ableiten lässt, steht als „unbekannt“ da und wird nicht geraten.

**Beispiele nach Ähnlichkeit:** Bevor die KI eine Stelle bewertet, zeigt PBP ihr bis zu acht Stellen, die dieser am ähnlichsten sind und über die du oder Claude entschieden habt: ein Teil „passt“, ein Teil „passt nicht“, jeweils mit den wichtigsten Anforderungen, deinem Grund und, wenn Claude gelesen hat, seiner Begründung. Entscheidungen der Automatik sind nie Beispiele; die KI soll nicht von sich selbst lernen. Hat die KI früher bei einer ähnlichen Stelle danebengelegen, steht dieses Beispiel zuerst.

**Wenn du ihr widersprichst:** Holst du eine automatisch aussortierte Stelle zurück oder bewertet Claude nach dem Lesen anders, merkt sich PBP das als Gegenbeispiel. Das ist die ganze Bedienung: eine Stelle zurückholen genügt.

**„KI lernt nach“:** Wenn gerade nichts anderes läuft, lässt PBP die KI Stellen bewerten, über die du oder Claude längst entschieden habt, ohne ihr die Entscheidung zu verraten. Stimmt das Ergebnis nicht, wird die Stelle ein Gegenbeispiel. Das geschieht in kleinen Portionen im Hintergrund und bremst den Start nicht. Ist die KI aus, passiert nichts davon, und es gibt keine Wartezeit.

**Wie gut ist die KI?** Unter Einstellungen › Lokale KI steht die Karte „Wie gut bewertet die lokale KI?“: wie viele Stellen sie beurteilt hat, wie oft sie mit deiner Entscheidung übereinstimmte, wo sie danebenlag. Eine Quote nennt PBP erst ab fünf Vergleichen. Claude kann dieselbe Auskunft geben („Wie gut ist die lokale KI?“).

### Abschalten

- Setting `auto_dismiss_after_search` auf `false` setzen, **oder**
- KI-Master-Switch ausstellen (siehe oben), **oder**
- `user_state` auf `paused`/`off`

## Die Hilfe kann eine Kurzantwort formulieren (Beta, ab 1.8.0, #1233)

Die interaktive Hilfe (Hilfe & Support › Frag mich, [Dashboard](Dashboard)) sucht in Hilfe, häufigen Fragen, Wiki und Prompt-Katalog und zeigt Karten mit Quelle; dafür braucht sie **keine** KI. Läuft die lokale KI, steht die Eingabe auch unter dem Elwosa-Strom ([Elwosa](Elwosa)), und ein Schalter unter Einstellungen › Lokale KI lässt die KI über den Karten eine **kurze Antwort** formulieren ([Tab-Einstellungen](Tab-Einstellungen)).

Die KI ist dabei nur Umformulierer: sie sieht die besten drei Abschnitte und die Frage, darf nichts hinzufügen und muss eine Quelle nennen. Nennt sie keine, erfindet sie eine Adresse, einen Befehl oder einen Menüpfad, oder ist der Treffer unsicher, erscheint keine Kurzantwort, und die Karten stehen allein da. **Aus** ist die Vorgabe. Frage und Text verlassen den Rechner nicht, nichts wird gespeichert. Ein Versuch, der KI die Zuordnung der Frage zu überlassen, traf auf neue Fragen schlechter als die Suche allein und ist nicht eingebaut.

## Wann nutzt PBP welche Schicht?

Vereinfacht:

| Aufgabe | Default |
|---|---|
| Klassifikation Dokumenttyp | Lokal |
| Skills extrahieren | Lokal |
| Mail klassifizieren | Lokal |
| User-Patterns analysieren | Lokal (privacy-first) |
| Anschreiben generieren | Claude |
| Fit-Analyse | gemischt (lokal als Vorfilter, Claude fuer Detail) |
| Interview-Sim | Claude |
| Profil-Ersterfassung | Claude |
| Fragen zur Bedienung: Kurzantwort über den Karten der Hilfe (Beta, standardmäßig aus) | Lokal |

Die Routing-Table in Settings macht das pro Task einstellbar.

## Privacy

- Lokal heisst **lokal**. Keine Telemetrie, keine Cloud, keine
  Aussen-Verbindung.
- Claude-Aufrufe gehen ueber Claude Desktop nach Anthropic — siehe
  Anthropic-Privacy-Policy.
- Aktivitaets-Tracking (`activity-tracking.js`) bleibt lokal in der
  SQLite-DB. Opt-in fuer Telemetrie-Sharing wochenweise (siehe
  [Lern-System](Lern-System)).

Verwandte Themen:

- [Elwosa](Elwosa) — die lokale AI mit Persoenlichkeit
- [Lern-System](Lern-System) — was lokal gesammelt wird
- [Tab-Einstellungen](Tab-Einstellungen) — alle Settings im Ueberblick
