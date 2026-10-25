# Installation

PBP läuft auf **Windows**, **macOS** und **Linux**. Unter Windows ist es am einfachsten: herunterladen, entpacken, einen Doppelklick – fertig. Du brauchst kein Vorwissen.

**Das brauchst du vorher:** [Claude Desktop](https://claude.ai/download) (die kostenlose Fassung reicht zum Ausprobieren). PBP selbst läuft auch ohne Claude, nur der Chat mit Claude fehlt dann (Ersterfassung, Anschreiben, Analysen).

- [Windows](#windows)
- [macOS](#macos)
- [Linux](#linux)
- [Nach der Installation: die ersten Minuten](#nach-der-installation-die-ersten-minuten)
- [Wenn etwas nicht klappt](#wenn-etwas-nicht-klappt)
- [Wo liegen meine Daten?](#wo-liegen-meine-daten)
- [PBP wieder entfernen](#pbp-wieder-entfernen)

---

## Windows

**Voraussetzungen:** Windows 10 oder 11 (64-Bit), Internetverbindung, Claude Desktop.

1. **Lade die [neueste Version](https://github.com/MadGapun/PBP/releases/latest) herunter** – die ZIP-Datei unter „Source code (zip)“.
2. **Entpacke das ZIP vollständig** in einen Ordner deiner Wahl, zum Beispiel `C:\PBP` (Rechtsklick › *Alle extrahieren*).
3. **Doppelklick auf `INSTALLIEREN.bat`.** Den Rest erledigt der Installer, das dauert etwa 3 bis 5 Minuten.

Der Installer lädt Python und alle Pakete herunter, trägt PBP in Claude Desktop ein, legt auf dem Desktop die Verknüpfung **„PBP Bewerbungs-Portal“** an und startet am Ende das Dashboard. Du musst nichts selbst einrichten. Vor einem Update legt er außerdem eine Sicherung deiner Daten an.

**Zwei Dinge, die Windows dabei fragen kann:**

- **„Der Herausgeber konnte nicht verifiziert werden“:** Das ist bei Dateien aus dem Internet normal; PBP hat kein bezahltes Zertifikat. Klicke **„Ausführen“**. Der Quelltext liegt offen auf [GitHub](https://github.com/MadGapun/PBP).
- **„Der Computer wurde durch Windows geschützt“:** Klicke **„Weitere Informationen“** und dann **„Trotzdem ausführen“**.

**Gut zu wissen:**

- Das ZIP muss **ganz entpackt** sein. Die Datei nicht direkt aus dem ZIP heraus starten.
- Der Ordnername darf **kein Ausrufezeichen** enthalten. Der Installer sagt es gleich am Anfang, wenn es doch so ist: verschiebe den Ordner dann zum Beispiel nach `C:\PBP`. Leerzeichen, Klammern (so nennt der Browser eine zweite Kopie: `PBP-1.8.0 (1)`) und Apostrophe sind kein Problem.
- Läuft Claude Desktop gerade, wenn du PBP über die Verknüpfung startest, fragt PBP, ob Claude neu gestartet werden soll (damit es PBP als Werkzeug lädt). **Die Vorgabe ist „Nein“.** Die Frage sagt dir, was beim Beenden verloren ginge (ein noch nicht abgeschickter Text, eine laufende Antwort). Antworte mit Enter oder tippe `j`.

**Ohne Claude Desktop:** Findet der Installer Claude nicht, öffnet er die Download-Seite und sucht danach noch einmal. Bleibt es dabei, endet die Installation **gelb** statt grün – PBP läuft trotzdem, das Dashboard im Browser (`http://localhost:8200`) geht immer.

---

## macOS

**Voraussetzungen:** macOS 12 oder neuer, [Claude Desktop für Mac](https://claude.ai/download) und **Python 3.11 oder neuer** (einmalig, siehe Schritt 1).

1. **Python installieren**, falls noch nicht vorhanden: am einfachsten der [Installer von python.org](https://www.python.org/downloads/) (Doppelklick) oder `brew install python@3.12`. Ob schon eins da ist, zeigt der Befehl `python3 --version` im Terminal.
2. **ZIP herunterladen** von der [Release-Seite](https://github.com/MadGapun/PBP/releases/latest) („Source code (zip)“) und **entpacken** (Doppelklick).
3. **Doppelklick auf `INSTALLIEREN.command`.** Warnt macOS („kann nicht geöffnet werden“): Rechtsklick auf die Datei › *Öffnen* › noch einmal *Öffnen*.

Das Dashboard startest du später mit einem Doppelklick auf **`Dashboard starten.command`**.

**Aktualisierst du eine ältere Fassung,** beendet der Installer ein noch laufendes altes Dashboard selbst. Zeigt der Browser danach trotzdem noch die alte Fassung, sagt der Installer, was zu tun ist: Claude Desktop komplett beenden und neu starten.

Meldet der Installer, es gebe kein Python 3.11, obwohl du eins installiert hast: sag uns bitte Bescheid (siehe [FAQ](FAQ)).

---

## Linux

**Voraussetzungen:** Python 3.11 oder neuer, git. Claude Desktop gibt es für Linux nicht offiziell; als Ersatz funktioniert Claude Code (CLI). Der Installer erkennt das und zeigt einen Hinweis.

Im Terminal:

```bash
git clone https://github.com/MadGapun/PBP.git
cd PBP
git checkout $(git tag --sort=-v:refname | grep -v -- '-' | head -1)
bash installer/install.sh
```

Die dritte Zeile wählt die neueste stabile Fassung. Ohne sie bekämst du die Vorabversion (Beta) von `main`.

Dashboard später starten:

```bash
.venv/bin/python start_dashboard.py
```

---

## Nach der Installation: die ersten Minuten

Der Installer endet mit einer Ampel:

- **Grün:** alles ist eingerichtet, das Dashboard läuft.
- **Gelb:** PBP läuft, ein Schritt fehlt noch. Der Installer nennt ihn (zum Beispiel: Claude Desktop installieren).
- **Rot:** Abbruch mit einer Meldung, was fehlt (zum Beispiel: ZIP nicht entpackt, kein Internet).

Dann:

1. **Claude Desktop komplett beenden und neu starten**, damit es PBP findet. Unter Windows: Rechtsklick auf das Claude-Symbol unten rechts in der Taskleiste › *Beenden*; unter macOS: Menüleiste › Claude › Beenden.
2. Im Dashboard oben links nachsehen: Steht dort grün **„Claude Desktop: verbunden“**, ist alles bereit.
3. In Claude eingeben: **„Starte die Ersterfassung“**. Claude führt dich in 10 bis 15 Minuten durch ein Gespräch und legt dein Profil an. Oder lade deinen Lebenslauf als PDF oder DOCX im Dashboard hoch – PBP liest ihn und fragt nur nach, was fehlt.

Wie es weitergeht (Suchbegriffe, erste Suche, erste Bewerbung), steht in [Erste Schritte](Erste-Schritte). Das Dashboard erreichst du jederzeit unter [http://localhost:8200](http://localhost:8200) oder über die Desktop-Verknüpfung.

**Aktualisieren:** Die neue Version laden, entpacken und `INSTALLIEREN.bat` (bzw. `.command`) noch einmal starten. Deine Daten bleiben erhalten. PBP kann sich auf Wunsch auch selbst aktualisieren – siehe [Updates](Updates).

---

## Wenn etwas nicht klappt

**Claude zeigt PBP nicht.** Claude Desktop komplett beenden (nicht nur das Fenster schließen) und neu starten. Hilft das nicht, den Installer noch einmal ausführen und Claude danach wieder komplett neu starten. Das gilt auch für Claude aus dem Microsoft Store: der Installer findet beide Fassungen und prüft nach dem Eintragen, dass der Eintrag wirklich in der Datei steht, bevor er „fertig“ meldet.

**Der Installer meldet „Port belegt“.** Dann hält ein anderes Programm (kein PBP) den Port 8200. Beende dieses Programm oder starte den Rechner neu und öffne PBP als Erstes. Welches Programm es ist, zeigt im Windows-Terminal `netstat -ano | findstr :8200`.

**Das Dashboard öffnet sich nicht (Windows).** Beantworte die Frage im Startfenster (Claude neu starten? Enter = Nein); das Fenster liegt manchmal hinter anderen. Dann startet das Dashboard.

**Weiter nicht gelöst?** Schau in die [FAQ](FAQ) – dort steht auch, wie du einen Fehler meldest, mit und ohne GitHub-Konto.

---

## Wo liegen meine Daten?

PBP speichert alles **lokal auf deinem Rechner** in einer einzigen Datei (`pbp.db`). Es gibt kein PBP-Konto und keinen PBP-Server. **Was du mit Claude bearbeitest, geht an Anthropic**, und einige Funktionen fragen das Internet (Jobportale, Kartendienst, Update-Prüfung bei GitHub). Einzelne Claude-Bereiche sperrst du unter *Einstellungen › Claude (Cloud)*; die Übersicht steht unter *Einstellungen › Datenschutz*.

| System | Ort deiner Daten |
|--------|-----------------|
| Windows | `%LOCALAPPDATA%\BewerbungsAssistent\data` |
| macOS und Linux | `~/.bewerbungs-assistent` |

Darin liegen die Datenbank `pbp.db`, hochgeladene Dokumente (`dokumente`), erzeugte Lebensläufe und Anschreiben (`export`), Sicherungen (`backups`) und Protokolle (`logs`). Wie viel Platz was braucht und was du aufräumen kannst, zeigt [Speicher & Downloads](Speicher-und-Downloads).

**Die Daten an einen anderen Ort legen (für Fortgeschrittene):** Das geht, etwa auf eine andere Festplatte. Beende PBP und Claude, kopiere den Datenordner an den neuen Ort und trage ihn in der Claude-Einstellungsdatei (*Einstellungen › Entwickler › Konfiguration bearbeiten*) beim Eintrag `bewerbungs-assistent` unter `env` ein: `"BA_DATA_DIR": "D:\\MeineBewerbungen"`. Beim Aktualisieren bleibt dieser Eintrag erhalten. Danach Claude komplett neu starten.

---

## PBP wieder entfernen

**Windows:** Doppelklick auf `DEINSTALLIEREN.bat` im PBP-Ordner (oder in PBP: *Einstellungen › Gefahrenzone › PBP komplett deinstallieren*). Der Deinstaller fragt vor jedem Schritt, und **deine Bewerbungsdaten bleiben standardmäßig erhalten**. Willst du sie löschen, musst du es ausdrücklich bestätigen; vorher kann er eine Sicherung auf den Desktop legen. Zum Schluss fragt er, ob er auch den Browser für Quellen und den Zwischenspeicher von pip entfernen soll – im Zweifel **behalten** (Vorgabe), andere Programme nutzen sie vielleicht.

**macOS und Linux:** Doppelklick auf `DEINSTALLIEREN.command` (oder im Terminal `bash installer/deinstallieren.sh`). Auch hier fragt der Deinstaller vor jedem Schritt; der PBP-Ordner selbst bleibt liegen, den löschst du von Hand.

Danach Claude Desktop einmal komplett neu starten. Falls der Deinstaller nicht funktioniert: den Eintrag `bewerbungs-assistent` aus der Claude-Einstellungsdatei streichen (in Claude: *Einstellungen › Entwickler › Konfiguration bearbeiten*), den Datenordner und den PBP-Ordner löschen.
