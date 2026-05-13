# Lokale KI & KI-Steuerung

PBP arbeitet mit **zwei** AI-Schichten: einer **lokalen** AI (Ollama
auf deinem Rechner, kostenlos) und **Claude Desktop** (Anthropic-API,
Token-basiert). Diese Seite erklaert wie sie zusammenspielen und wie
du steuerst, was wo passiert.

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

## Lokale-AI-Section in den Settings

Direkt darunter folgt die klassische Verwaltung der lokalen AI:

- **Modell-Auswahl** mit Pull-Buttons fuer empfohlene Modelle
- **Health-Check** — Modell installiert? Ollama erreichbar?
- **Aktiviert / Pausiert / Off** als drei Zustaende
- **Routing-Tabelle** pro LLM-Task einstellbar (lokal / Claude /
  manuell)
- **Elwosa-Konfiguration** (Frequenz-Slider, Tonfall, Trigger-Klassen)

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
