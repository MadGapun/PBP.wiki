# Speicher & Downloads — wohin PBP schreibt und lädt

PBP legt Dateien an mehreren Orten ab: deine Daten, das Programm samt früherer Versionen, Zusatzprogramme, Browser für die Jobsuche, die lokale KI.
Unter **Einstellungen › Erweitert › Speicher & Downloads** (#1131, ab 1.8.0) siehst du alle diese Orte auf einen Blick: **wo** sie liegen, **wie viel**
dort belegt ist, **wer** sie angelegt hat und **was** darin steckt. Von dort aus räumst du auf — Schritt für Schritt und nie ohne dein Ja.

## Die Orte

| Ort | Wem er gehört | Was dort liegt |
|---|---|---|
| **Deine Daten** | PBP | Datenbank, Sicherungen, Protokolle, erzeugte Dateien (Export) |
| **Das Programm** | PBP | die laufende Version, frühere Versionen und der Arbeitsordner der Updates |
| **Zusatzprogramme von PBP** | Komponenten | zum Beispiel Tesseract für die Texterkennung |
| **Browser für die Jobsuche** | *fremd* (Playwright) | ein Chromium, den PBP für manche Quellen braucht |
| **Lokale KI (Ollama)** | *fremd* (Ollama) | die heruntergeladenen Modelle |
| **Installationsdateien im Downloads-Ordner** | du | PBP-ZIP-Dateien, die du für eine Installation geladen hast |
| **Deine eigenen Ordner** | du | Ablage- und Vorlagenordner, die du in den Einstellungen gewählt hast |

Zu jedem Ort gehört **Ordner öffnen** (öffnet ihn im Datei-Explorer) und, bei den größeren, eine Liste der Einzelheiten.
**„oder mehr“** hinter einer Größe heißt: Die Messung wurde nach einer Zeitgrenze abgebrochen (sehr große Ordner); die Zahl ist eine Untergrenze.

## Was PBP aufräumen darf — und was nicht

Aufgeräumt wird nur, was **PBP selbst angelegt hat** und was sich ersetzen lässt:

| Aktion | Was weggeht | Was bleibt |
|---|---|---|
| **Alte Sicherungen löschen** | die Sicherungen, die du auswählst | die neueste Sicherung immer |
| **Alte Protokolle löschen** | Protokolle früherer Starts | das aktuelle |
| **Erzeugte Dateien löschen** | Lebensläufe, Anschreiben und Berichte im Export-Ordner (lassen sich neu erzeugen) | alles andere |
| **Frühere Versionen von PBP löschen** | Versionen über die eingestellte Anzahl hinaus ([Updates](Updates)) | die laufende Version immer |
| **Reste von Updates löschen** | heruntergeladene Update-Dateien, angefangene Installationen | die installierten Versionen |
| **Liegengebliebene Installationsdateien löschen** | Setup-Dateien und angefangene Downloads von Zusatzprogrammen | fertig installierte Komponenten |
| **Installationspakete löschen** | PBP-ZIP-Dateien in deinem Downloads-Ordner — du wählst, welche | alles, was kein PBP-Paket ist |

**Was anderen Programmen gehört** (Browser der Jobsuche, KI-Modelle), **zeigt PBP nur und erklärt es — löschen bietet es nie an.** Dasselbe gilt für
deine eigenen Ordner.

## So läuft das Aufräumen: zwei Schritte

1. **Vorschau oder Auswahl:** Du siehst genau, was weggehen würde, mit Namen und Größe, und bei Sicherungen und Installationspaketen wählst du selbst
   aus. Noch ist nichts gelöscht.
2. **Bestätigen:** Erst dein ausdrückliches Ja löscht. Danach steht da, was entfernt wurde und wie viel Platz frei ist.

Gelöscht wird **nur innerhalb des jeweiligen Ordners**: Verweise und Verknüpfungen werden nicht verfolgt, und ein Name aus der Anfrage kann nie zu
einem Pfad außerhalb führen. Eine **Datei, die ein anderes Programm festhält**, bleibt stehen und wird gemeldet.

Aufgeräumt wird **nie, solange PBP arbeitet** (laufende Jobsuche, Import, Sicherung, Update, Installation einer Komponente): Der Knopf wartet, und
die Seite sagt, worauf.

## Mit Claude

`speicher_anzeigen` zeigt dieselbe Übersicht wie die Seite; `speicher_bereinigen(aktion, auswahl, bestaetigung)` räumt in denselben zwei Schritten auf:
ohne `bestaetigung=True` kommt nur die Vorschau. Claude fragt dich, bevor es bestätigt.

## Hintergrund

Vorher gab es keine Stelle, die alle Orte kannte. Das Programm vermehrt sich mit jedem Update um eine Version (Ordner `versions`), Sicherungen
wachsen mit den Dokumenten, und ein heruntergeladenes ZIP bleibt im Downloads-Ordner liegen. Diese Seite macht sichtbar, wohin der Platz geht —
und räumt auf, ohne dir etwas zu nehmen, das du noch brauchst.
