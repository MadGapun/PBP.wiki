# Installation

PBP laesst sich auf **Windows**, **macOS** und **Linux** installieren. Auf Windows geht es am einfachsten — ein Doppelklick auf `INSTALLIEREN.bat` reicht.

---

## Python 3.11 auf macOS und Linux (v1.7.140)

Bis v1.7.139 startete das Dashboard unter Python 3.11 nicht, obwohl
3.11 als Mindestversion gilt. Ab v1.7.140 läuft es; die CI prüft das mit
echtem Python 3.11.

**Python wird erkannt (v1.7.149).** Bis v1.7.148 konnte der Installer unter macOS ein vorhandenes Python übersehen:
der Doppelklick-Installer (`INSTALLIEREN.command`) hielt jede Fassung 3.13.x für zu alt und meldete „Python 3.11 oder
neuer wird benötigt“, und der Installer für das Terminal (`installer/install.sh`) scheiterte mit dem `grep` von macOS an
jeder Fassung. Beides ist behoben. Getestet wurde mit Attrappen, nicht auf einem echten Mac. Meldet der Installer trotz
installiertem Python 3.11 oder neuer, es sei keins da, sag es bitte; der Befehl `python3 --version` im Terminal zeigt,
was installiert ist.

## Inhaltsverzeichnis

- [Windows (Empfohlen)](#windows-empfohlen)
- [macOS](#macos)
- [Linux / Manuell](#linux--manuell)
- [Claude Desktop aus dem Microsoft Store](#claude-desktop-aus-dem-microsoft-store-v1737)
- [Claude Desktop konfigurieren](#claude-desktop-konfigurieren)
- [Datenverzeichnis](#datenverzeichnis)
- [Nach der Installation](#nach-der-installation)
- [Deinstallation](#deinstallation)

---

## Windows (Empfohlen)

### Voraussetzungen

- Windows 10 oder 11 (64-Bit)
- Internetverbindung
- [Claude Desktop](https://claude.ai/download) (Free reicht zum Ausprobieren, Pro empfohlen fuer taegliche Nutzung)

### Schritt fuer Schritt

1. **Lade die [neueste Version](https://github.com/MadGapun/PBP/releases/latest) herunter** (ZIP-Datei unter "Source code (zip)")
2. **Entpacke** das ZIP in einen Ordner deiner Wahl, z.B. `C:\PBP`
3. **Doppelklicke `INSTALLIEREN.bat`** — der Rest passiert automatisch

> **Wichtig:** Das ZIP muss vollstaendig entpackt werden. Die BAT-Datei darf **nicht** direkt aus dem ZIP heraus gestartet werden.

> **Windows fragt beim ersten Start nach:** Beim Doppelklick auf `INSTALLIEREN.bat` kann ein Fenster **„Der Herausgeber konnte nicht
> verifiziert werden“** erscheinen. Das ist normal für Dateien aus dem Internet — PBP wird nicht mit einem bezahlten Zertifikat signiert.
> Klicke **„Ausführen“**. Der Quelltext liegt offen auf [GitHub](https://github.com/MadGapun/PBP).
> Meldet Windows stattdessen **„Der Computer wurde durch Windows geschützt“**, klicke **„Weitere Informationen“** und dann **„Trotzdem ausführen“**.

> **Der Ordner darf kein Ausrufezeichen im Namen tragen (ab v1.8.0, #1149).** Unter Windows verschwindet das Zeichen aus jedem Pfad, den der Installer
> bildet; er sagt das jetzt gleich am Anfang und nennt den Weg (den entpackten Ordner z. B. nach `C:\PBP` verschieben). Ein Apostroph, Klammern
> (`PBP-1.8.0 (1)` — so legt der Browser eine zweite Kopie an) und Leerzeichen sind kein Problem.

### Was der Installer macht

Der Installer fuehrt folgende Schritte automatisch durch:

1. **Python herunterladen** — Embedded Python 3.12 wird heruntergeladen und eingerichtet (nur wenn noch nicht vorhanden)
2. **Pakete installieren** — Alle Abhaengigkeiten werden installiert (inkl. setuptools, wheel)
3. **Claude Desktop konfigurieren** — Der MCP-Server-Eintrag `bewerbungs-assistent` wird in die Claude-Konfiguration geschrieben
4. **Desktop-Verknuepfung erstellen** — "PBP Bewerbungs-Portal" erscheint auf dem Desktop
5. **Sicherung deiner Datenbank** — vor jedem Update schreibt der Installer eine Sicherung nach `data\backups\` (Name mit Datum und Uhrzeit, Endung `-vor_update.db`; die letzten fünf bleiben liegen). Seit v1.7.149 ist das eine echte SQLite-Sicherung, die auch bei laufendem Claude oder PBP einen vollständigen Stand enthält, und der Installer liest sie zur Probe. Gelingt sie nicht, steht eine Warnung im Fenster — kopiere dann die Datei `pbp.db` bitte von Hand, bevor du PBP das nächste Mal startest.
6. **Automatischer Start** — am Ende werden Claude Desktop und das Dashboard automatisch gestartet

Du musst **nichts** selber installieren oder konfigurieren.

### Nach Abschluss

- Claude Desktop **beenden** und **neu starten**
- In Claude eingeben: *"Starte die Ersterfassung"*

### Ohne Claude Desktop (v1.7.149)

PBP läuft auch ohne Claude Desktop: das Dashboard im Browser (`http://localhost:8200`) geht immer.
Fehlt Claude Desktop, sagt der Installer das, öffnet die Download-Seite und sucht danach noch einmal.
Findet er Claude auch dann nicht, geht es weiter, und der Abschluss ist **gelb** statt grün, mit dem Satz,
dass PBP trotzdem läuft. Was dann fehlt, ist der Chat mit Claude (Ersterfassung, Anschreiben, Analysen).
Bis v1.7.148 stand an dieser Stelle „Claude Desktop gefunden“ und der Abschluss war grün, auch wenn Claude fehlte.

### Beim Start über die Desktop-Verknüpfung: Claude neu starten? (v1.7.150)

Läuft Claude Desktop, wenn du PBP über die Verknüpfung startest, fragt PBP,
ob Claude neu gestartet werden soll (damit es PBP als Werkzeug lädt). **Die
Vorgabe ist „Nein“**, und die Frage sagt, was beim Beenden verloren geht
(noch nicht abgeschickter Text, eine laufende Antwort). Bis v1.7.149 war die
Vorgabe „Ja“: ein bloßes Enter beendete Claude gewaltsam. Gelingt der Neustart
nicht, steht es im Fenster, mit dem Hinweis, Claude selbst zu öffnen.

**Seit v1.7.153 kommt die Frage erst, nachdem das Dashboard läuft** (im Hintergrund, Vorgabe weiter „Nein“). Bis v1.7.152 stand sie VOR dem
Start: solange niemand antwortete (das Fenster liegt oft hinter anderen), lief kein Dashboard, und der Installer öffnete nach einer Minute
„Verbindung verweigert“. Wer das erlebt hat: das Fenster mit der Frage mit Enter beantworten, dann startet das Dashboard.
Wer Claude lieber selbst beendet, tut das wie im Dashboard beschrieben (Rechtsklick auf das Claude-Symbol in der Taskleiste › Beenden).

### Wenn der Installer „Port belegt“ meldet (v1.7.149)

Hält ein **anderes Programm** (kein PBP) den Port 8200, sagt PBP das jetzt so, statt „läuft bereits“ zu behaupten.
Das Startfenster nennt den nächsten Schritt: das Programm beenden, das den Port belegt, oder den Rechner neu starten
und PBP zuerst öffnen. Welches Programm es ist, zeigt `netstat -ano | findstr :8200`. PBP erkennt sein eigenes Dashboard
an der Antwort auf `/api/health`; der Gesundheitstest am Ende der Installation prüft dasselbe (und fragt `127.0.0.1`
statt `localhost`, weil das Dashboard nur auf IPv4 lauscht).

---

## macOS

### Voraussetzungen

- macOS 12 oder neuer
- Python 3.11+ (Installation siehe unten)
- [Claude Desktop fuer Mac](https://claude.ai/download)

### Schritt fuer Schritt

1. **Claude Desktop installieren** von [claude.ai/download](https://claude.ai/download)

2. **Python 3.11+ installieren** (falls nicht vorhanden) — entweder mit dem [Installer von python.org](https://www.python.org/downloads/) oder per Homebrew:
   ```bash
   brew install python@3.12
   ```

3. **PBP installieren** — eine der beiden folgenden Varianten.

#### Variante A — ZIP + Doppelklick (empfohlen)

1. **ZIP herunterladen** von der [Release-Seite](https://github.com/MadGapun/PBP/releases/latest) (unter *Assets* → „Source code (zip)")
2. **Entpacken** (Doppelklick reicht)
3. **Doppelklick auf `INSTALLIEREN.command`** — falls macOS warnt: Rechtsklick auf die Datei → *„Oeffnen"*

#### Variante B — fuer Entwickler (Terminal)

**Repository klonen und Installer starten:**
   ```bash
   git clone --branch v1.7.148 --depth 1 https://github.com/MadGapun/PBP.git
   cd PBP
   bash installer/install.sh
   ```

   `v1.7.148` ist die aktuelle stabile Version; die neueste Nummer steht auf der Seite der
   [Veröffentlichungen](https://github.com/MadGapun/PBP/releases/latest). Ohne `--branch` bekäme
   man die Vorabversion (Beta) von `main`.

### Was der Installer macht

Der Installer (`install.sh` v2.0) fuehrt 7 Schritte durch:

| Schritt | Beschreibung |
|---------|-------------|
| 1/7 | Python-Version pruefen (mind. 3.11) |
| 2/7 | Virtuelle Umgebung (`.venv`) erstellen |
| 3/7 | Core- und optionale Pakete installieren |
| 4/7 | React-Frontend bauen (falls Node.js/pnpm vorhanden) |
| 5/7 | Automatischer Funktionstest |
| 6/7 | Datenverzeichnis anlegen |
| 7/7 | Claude Desktop konfigurieren |

### Nach Abschluss

- Claude Desktop **beenden** (Menueleiste > Claude > Beenden) und **neu starten**
- In Claude eingeben: *"Starte die Ersterfassung"*

### Update: das alte Dashboard (v1.8.0, #1149)

Beim Drüberinstallieren läuft oft noch das Dashboard der alten Fassung und hält den Port 8200. Bis v1.7.157 sagte der Installer dann „Dashboard läuft“, und der
Browser zeigte weiter die alte Fassung. Jetzt beendet der Installer vor dem Start ein laufendes `start_dashboard.py` (erst höflich, nach fünf Sekunden hart; nie den
Prozess, den Claude Desktop gestartet hat, und nie ein fremdes Programm), fragt danach `/api/health` und vergleicht die Fassung. Antwortet noch eine andere, steht das da:
„Auf dem Port läuft noch PBP x.y.z — installiert wurde …“, mit dem Weg (Claude Desktop komplett beenden und neu starten). Ein fremdes Programm, das nur HTTP 200
liefert, gilt nicht mehr als „läuft“. Gilt für `INSTALLIEREN.command` und `installer/install.sh`.

### Dashboard starten

Doppelklick auf `Dashboard starten.command` oder:
```bash
.venv/bin/python start_dashboard.py
```

---

## Linux / Manuell

### Voraussetzungen

- Python 3.11+
- git
- Optional: Node.js + pnpm (fuer das React-Frontend)

### Mit Installer (empfohlen)

```bash
# Repository klonen
git clone --branch v1.7.148 --depth 1 https://github.com/MadGapun/PBP.git
cd PBP

# Installer starten (inkl. Claude Desktop Config)
bash installer/install.sh
```

Der Installer funktioniert identisch wie auf macOS (siehe [oben](#was-der-installer-macht-1)).

> **Hinweis:** Claude Desktop ist fuer Linux nicht offiziell verfuegbar. Als Alternative funktioniert Claude Code (CLI) mit MCP-Support. Der Installer erkennt das automatisch und zeigt einen Hinweis.

### Manuelle Installation

```bash
# Repository klonen
git clone https://github.com/MadGapun/PBP.git
cd PBP

# Virtuelle Umgebung erstellen
python3 -m venv .venv
source .venv/bin/activate

# Core installieren
pip install -e ".[docs]"

# Optional: Browser-Komponente (Playwright) fuer Quellen, die nur im Browser liefern
pip install -e ".[all]"
playwright install chromium
```

### MCP Server starten

```bash
.venv/bin/python -m bewerbungs_assistent
```

### Dashboard starten

```bash
.venv/bin/python start_dashboard.py
```

---

## Claude Desktop aus dem Microsoft Store (v1.7.37)

Claude Desktop laesst sich auf zwei Wegen installieren: als direkter
Download von claude.ai oder als **Store-App (MSIX)**. Beide funktionieren
mit PBP — bis v1.7.36 fand der Installer die Store-Variante allerdings
nicht.

Der Grund ist kein Fehler von Claude: Store-Apps liegen unter
`C:\Program Files\WindowsApps\<Paketname>`, einem Verzeichnis mit
eigenen Zugriffsrechten. Ein normales "gibt es diese Datei?" scheitert
dort auch dann, wenn die Datei da ist. Im Suchpfad stehen sie ebenfalls
nicht, weil Windows sie ueber einen Alias startet.

Seit v1.7.37 fragt der Installer stattdessen das Paketsystem selbst und
startet Claude ueber den App-Ordner. Erkannt wird das im
Installations-Log an der Zeile:

```
[INFO] Claude als Store-/MSIX-Paket erkannt: Claude_<Kennung>
```

Wer pruefen will, wie Claude bei ihm installiert ist:

```powershell
Get-AppxPackage -Name "*Claude*" | Select-Object Name, PackageFamilyName, InstallLocation
```

Kommt dort nichts zurueck, ist es die Direktdownload-Variante — auch gut.

**Ab 1.7.153:** Der Installer startet die Store-Fassung auch am Ende (vorher stand dort „Claude Desktop nicht gefunden“, obwohl es installiert war),
und der Deinstaller entfernt den PBP-Eintrag aus **beiden** Konfigurationsdateien: der im Ordner `%APPDATA%\Claude` und der im Paketordner der
Store-App (`%LOCALAPPDATA%\Packages\Claude_…\LocalCache\Roaming\Claude`). Bis 1.7.152 blieb der Eintrag dort stehen, und Claude meldete danach bei
jedem Start einen Server, dessen Programm es nicht mehr gab; er lässt sich von Hand aus der Datei streichen.

**Seit 1.7.159 (#1245):** Die aktuelle Store-Fassung von Claude (ab Version 2.4) liest ihre Konfiguration an einem **dritten** Ort:
`%LOCALAPPDATA%\Claude-Data\claude_<Kennung>\claude_desktop_config.json`. Ältere Installer schrieben PBP nur in die beiden anderen Dateien
und meldeten „fertig“, obwohl Claude PBP danach nicht zeigte. Jetzt findet der Installer auch diesen Ort, trägt PBP dort ein, liest jede
geschriebene Datei zurück und meldet erst danach „geschrieben und geprüft“; der Deinstaller räumt dort ebenfalls auf. Zeigt Claude PBP bisher
nicht: den Installer (ab 1.7.159) einmal ausführen und Claude danach **komplett beenden** (Rechtsklick auf das Symbol in der Taskleiste › Beenden)
und neu starten.

## Claude Desktop konfigurieren

Die Installer (`INSTALLIEREN.bat` bzw. `install.sh`) konfigurieren Claude Desktop **automatisch**. Dieser Abschnitt ist nur fuer manuelle Konfiguration relevant.

### Config-Pfade

| Plattform | Config-Datei |
|-----------|-------------|
| Windows | `%APPDATA%\Claude\claude_desktop_config.json` |
| Windows, Claude aus dem Microsoft Store (ab Version 2.4) | `%LOCALAPPDATA%\Claude-Data\claude_<Kennung>\claude_desktop_config.json` |
| macOS | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Linux | `~/.config/Claude/claude_desktop_config.json` |

Den Ordner `Claude-Data` kennt der Installer seit v1.7.159 (#1245, siehe oben). Claude öffnet die Datei selbst: Einstellungen › Entwickler › „Konfiguration bearbeiten“.

### JSON-Konfiguration

Fuege folgenden Eintrag in die Datei ein (oder ergaenze den bestehenden `mcpServers`-Block):

```json
{
  "mcpServers": {
    "bewerbungs-assistent": {
      "command": "python",
      "args": ["-m", "bewerbungs_assistent"],
      "env": {
        "BA_DATA_DIR": "/pfad/zu/deinen/daten"
      }
    }
  }
}
```

**Wichtig:**
- `command` muss auf das Python in deiner virtuellen Umgebung zeigen (z.B. `.venv/bin/python` oder der volle Pfad)
- `BA_DATA_DIR` ist optional — ohne diesen Eintrag wird der Standardpfad verwendet (siehe [Datenverzeichnis](#datenverzeichnis))
- Nach Aenderungen Claude Desktop **komplett beenden** und **neu starten**

---

## Datenverzeichnis

PBP speichert alle deine Daten **lokal** auf deinem Rechner, in einer einzigen Datenbankdatei. Es gibt kein PBP-Konto und keinen PBP-Server. **Was du mit Claude bearbeitest, geht an Anthropic**, und einige Funktionen fragen das Internet (Jobportale, Kartendienst, Update-Pruefung bei GitHub). Einzelne Claude-Bereiche sperrst du unter *Einstellungen › Claude (Cloud)*; die Uebersicht steht unter *Einstellungen › Datenschutz*.

### Standard-Pfade

| Plattform | Datenverzeichnis |
|-----------|-----------------|
| Windows | `%LOCALAPPDATA%\BewerbungsAssistent\data` |
| macOS | `~/.bewerbungs-assistent` |
| Linux | `~/.bewerbungs-assistent` |

### Verzeichnisstruktur

**Windows:**
```
%LOCALAPPDATA%\BewerbungsAssistent\
├── app\             ← PBP Runtime (Python + Source Code)
├── data\
│   ├── pbp.db       ← Deine Datenbank (Profil, Jobs, Bewerbungen)
│   ├── dokumente\   ← Hochgeladene Dokumente
│   ├── export\      ← Generierte Lebenslaeufe und Anschreiben
│   └── logs\        ← Protokolle
```

**macOS / Linux:**
```
~/.bewerbungs-assistent/
├── pbp.db           ← Deine Datenbank
├── dokumente\       ← Hochgeladene Dokumente
├── export\          ← Generierte Lebenslaeufe und Anschreiben
└── logs\            ← Protokolle
```

### Eigenes Datenverzeichnis

Du kannst das Datenverzeichnis ueber die Umgebungsvariable `BA_DATA_DIR` aendern:

```json
{
  "mcpServers": {
    "bewerbungs-assistent": {
      "env": {
        "BA_DATA_DIR": "D:\\MeineBewerbungen"
      }
    }
  }
}
```

Seit v1.7.145 (#1136) bleibt dieser Eintrag beim Update erhalten: Der
Installer aktualisiert nur den Programmpfad (`PYTHONPATH`) und lässt deinen
Datenordner, einen eigenen Port und alle anderen Einstellungen des Eintrags
stehen. Bis v1.7.144 baute er den Eintrag bei jedem Lauf neu, und wer seine
Daten verlegt hatte, startete danach mit leerem Profil. Seit v1.7.159 (#1238) gilt das für alle Installer, auch für das Setup mit Fenster: was du unter `env` des Eintrags selbst ergänzt hast (ein Port, ein Schlüssel), bleibt beim Überinstallieren stehen.

### Das Dashboard unter einem anderen Namen erreichen (v1.7.145, #1135)

Das Dashboard nimmt Änderungen nur noch von seiner eigenen Oberfläche an
und antwortet nur unter `localhost`, `127.0.0.1` und `[::1]`. Das schützt
davor, dass eine fremde Webseite, die im selben Browser offen ist, PBP
Anfragen schickt und Daten ändert. Wer PBP trotzdem unter einem anderen
Namen öffnet (zum Beispiel über einen Tunnel), trägt den Namen in die
Umgebungsvariable `BA_ERLAUBTE_HOSTS` ein (mehrere durch Komma getrennt);
weitere Herkünfte schreibender Aufrufe, zum Beispiel einen
Entwicklungsserver, in `BA_ERLAUBTE_HERKUENFTE`. Im Alltag brauchst du
beides nicht. Eine abgewiesene Anfrage antwortet mit 403 und einem Satz, was
zu tun ist.

---

## Nach der Installation

### Pruefen ob alles funktioniert

Der Installer endet mit einer **Ampel** (seit v1.7.133):

- **[GRUEN] Installation erfolgreich** — Claude Desktop ist eingerichtet und das Dashboard laeuft.
- **[GELB] Installiert — ein Schritt fehlt noch** — mit dem konkreten naechsten Schritt: Claude Desktop installieren bzw. einmal starten und beenden und den Installer erneut ausfuehren, oder das Dashboard ueber die Desktop-Verknuepfung starten.
- Rot sind die Abbrueche mit Fehlermeldung (z. B. ZIP nicht entpackt, kein Internet).

Danach:

1. **Claude Desktop komplett beenden und neu starten**, damit es PBP findet
2. Im Dashboard oben links nachsehen: steht dort gruen **„Claude Desktop: verbunden“**, ist alles bereit
3. Lebenslauf im Dashboard hochladen, dann in Claude eingeben: **"Starte die Ersterfassung"**

### Updates (ab 1.8.0)

Ab Version 1.8.0 kann PBP sich selbst aktualisieren — wenn du es einschaltest (**Einstellungen › Erweitert › Updates**). Bis dahin gilt
weiter: neue Version laden, entpacken, `INSTALLIEREN.bat` erneut starten; deine Daten bleiben. Einzelheiten: [Updates](Updates).

### Erste Schritte

| Schritt | Was du sagst | Was passiert |
|---------|-------------|-------------|
| 1 | *"Starte die Ersterfassung"* | Claude fuehrt dich durch ein Gespraech (ca. 10-15 Min.) und erstellt dein Profil |
| 2 | *"Starte den Jobsuche-Workflow"* | Du legst Suchkriterien fest (Keywords, Standort, Gehalt) |
| 3 | *"Suche nach Stellen"* | PBP durchsucht alle aktiven Portale |
| 4 | *"Schreibe eine Bewerbung fuer [Firma]"* | PBP erstellt CV + Anschreiben |

> **Tipp:** Du kannst auch deinen Lebenslauf als PDF oder DOCX hochladen — PBP extrahiert die Daten automatisch und fragt nur noch nach, was fehlt.

### Dashboard

Das Web-Dashboard startet automatisch auf [http://localhost:8200](http://localhost:8200) und bietet eine grafische Oberflaeche fuer Profil, Stellen, Bewerbungen, Statistiken und Einstellungen.

---

## Deinstallation

### Windows

1. **Doppelklicke `DEINSTALLIEREN.bat`** im PBP-Ordner

Der Deinstaller fuehrt 7 Schritte durch:

| Schritt | Beschreibung |
|---------|-------------|
| 1/7 | Laufende PBP-Prozesse beenden |
| 2/7 | MCP-Eintrag aus Claude Desktop entfernen |
| 3/7 | Desktop-Verknuepfung entfernen |
| 4/7 | Windows Apps & Features Eintrag (Registry) entfernen |
| 5/7 | Runtime-Dateien (Python, Source) entfernen |
| 6/7 | **Optional:** Backup der Bewerbungsdaten auf dem Desktop erstellen |
| 7/7 | **Optional:** Alle Bewerbungsdaten loeschen (muss mit "LOESCHEN" bestaetigt werden) |
| Zum Schluss (ab 1.8.0) | **Optional:** Browser-Dateien (Playwright) und pip-Zwischenspeicher entfernen — Vorgabe ist **behalten** |

> **Standardmaessig bleiben deine Bewerbungsdaten erhalten.** Du wirst explizit gefragt, ob du sie loeschen moechtest. Ein Desktop-Backup kann vorher erstellt werden.

> **Ab 1.8.0 fragt der Deinstaller zum Schluss nach den Dateien, die der Installer außerhalb des PBP-Ordners geladen hat:** dem Browser für Quellen, die nur im Browser liefern
> (Playwright, `%LOCALAPPDATA%\ms-playwright`, rund 700 MB), und dem Zwischenspeicher von pip (`%LOCALAPPDATA%\pip\Cache`, rund 125 MB). Die Frage nennt Ort und Größe;
> die Vorgabe ist **behalten**, nur ein einzelnes `j` löscht. Andere Programme können dieselben Ordner nutzen (sie laden die Dateien bei Bedarf neu), darum im Zweifel behalten.
> Liegen im pip-Ordner fremde Dateien (etwa eine `pip.ini`), geht nur `Cache`. Bis einschließlich 1.7.153 fragte der Deinstaller nicht danach: die beiden Ordner dann von Hand löschen.

Seit v1.7.145 (#1136) meldet der Deinstaller „Backup erstellt“ nur noch, wenn
die Datei wirklich da ist. Gelingt das Backup nicht (zum Beispiel weil die
Datenbank noch gesperrt ist), steht vor der Frage nach dem endgültigen
Löschen eine Warnung. Die Claude-Einstellungen schreibt er ohne das
unsichtbare Zeichen am Dateianfang, das den nächsten Installerlauf bis
v1.7.144 die Datei für „defekt“ halten ließ.

**Ab v1.8.0 (#1149):** Das Desktop-Backup klappt auch bei einem Apostroph im Benutzernamen (vorher: Syntaxfehler, der als „kein Datenordner“ galt — kein
Backup, keine Warnung). Und ruft man den Deinstaller über *Apps & Features* auf, räumt er nur noch den PBP-Ordner auf, in dem er liegt: er kopiert sich
dabei nach `%TEMP%`, und vorher löschte er dort `python\`, `install_log.txt` und `python-*-embed-amd64.zip`.

Nach der Deinstallation: Claude Desktop einmal komplett neu starten.

### macOS / Linux

**Doppelklicke `DEINSTALLIEREN.command`** im PBP-Ordner — genau wie
`INSTALLIEREN.command`. (Bis v1.7.34 gab es das nicht; Deinstallieren
war ein Terminalbefehl mit Unterordner-Pfad, waehrend Windows einen
Doppelklick hatte.)

Wer lieber tippt:

```bash
cd PBP
bash installer/deinstallieren.sh
```

Der Deinstaller fragt vor **jedem** Schritt:

| Schritt | Beschreibung |
|---------|-------------|
| 1/3 | MCP-Eintrag `bewerbungs-assistent` aus der Claude-Desktop-Config entfernen |
| 2/3 | **Optional:** Datenverzeichnis `~/.bewerbungs-assistent` loeschen |
| 3/3 | **Optional:** Chromium fuer Browser-Quellen (`~/Library/Caches/ms-playwright` bzw. `~/.cache/ms-playwright`) — Vorgabe ist **behalten**, weil andere Programme ihn nutzen koennen |

> **Ist die Claude-Konfiguration kein gültiges JSON (ab v1.8.0, #1149),** sagt der Deinstaller das und rührt die Datei nicht an („nicht lesbar“ statt „war nicht
> vorhanden“, wie es bis v1.7.157 hieß, während der Eintrag stehen blieb). Vor dem Schreiben legt er eine Kopie `claude_desktop_config.json.pbp-backup` an.

> **Was bleibt:** der PBP-Ordner samt Quellcode und `.venv`. Den
> loeschst du selbst, wenn du ihn nicht mehr brauchst — der Deinstaller
> sagt am Ende, wo er liegt. Claude Desktop und Ollama bleiben
> ebenfalls installiert.

Nach der Deinstallation: Claude Desktop einmal komplett neu starten.

### Aus PBP heraus

**Einstellungen → Gefahrenzone → PBP komplett deinstallieren.**
`DEINSTALLIEREN` eintippen, Knopf druecken — es oeffnet sich ein
Konsolen- bzw. Terminalfenster mit den Fragen von oben.

Die Karte nennt dabei, was auf **deinem** System entfernt wird: unter
Windows Programmdateien, Registry-Eintrag und Desktop-Verknuepfung
(ab 1.8.0 auch nachinstallierte Komponenten und, nur auf Nachfrage, Browser-Dateien und
pip-Zwischenspeicher), unter macOS und Linux MCP-Eintrag, Datenverzeichnis und Chromium-Cache.
Findet PBP kein Terminal, erscheint der fertige Befehl zum Kopieren.

> **Hinweis (Windows, bis einschließlich 1.7.152):** Der Knopf öffnete unter Windows kein Fenster, sondern zeigte „Kein Terminal gefunden“ und
> den Pfad zum Deinstaller. Dann genügt es, `DEINSTALLIEREN.bat` zu **doppelklicken** (sie liegt im Ordner
> `%LOCALAPPDATA%\BewerbungsAssistent\app`, bei einem entpackten ZIP auch im PBP-Ordner) oder den angezeigten Befehl in ein Terminal zu kopieren.
> Die Fragen sind dieselben.
>
> Ebenfalls bis einschließlich 1.7.152: Der Deinstaller räumte die Konfiguration von **Claude aus dem Microsoft Store** nicht auf
> (`%LOCALAPPDATA%\Packages\Claude_…\LocalCache\Roaming\Claude\claude_desktop_config.json`); den Eintrag `bewerbungs-assistent` dort bitte von Hand
> streichen, sonst meldet Claude bei jedem Start einen Server ohne Programm. Und wer ihn per Doppelklick im App-Ordner startete, behielt einen
> leeren Ordner `%LOCALAPPDATA%\BewerbungsAssistent\app` (löschen genügt). Beides ist seit v1.7.153 behoben.

### Manuelle Deinstallation

Falls die Deinstaller nicht funktionieren:

1. **MCP-Eintrag entfernen:** Oeffne die [Claude Desktop Config](#config-pfade) und loesche den `bewerbungs-assistent`-Eintrag aus `mcpServers`
2. **Datenverzeichnis loeschen:** Siehe [Standard-Pfade](#standard-pfade) oben
3. **PBP-Ordner loeschen:** Den entpackten/geklonten Ordner entfernen
4. **Claude Desktop neu starten**
