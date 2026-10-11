# Speicher & Downloads — wohin PBP schreibt und lädt

PBP legt Dateien an mehreren Orten ab: deine Daten, das Programm samt früherer Versionen, Zusatzprogramme, Browser für die Jobsuche, die lokale KI.
Unter **Einstellungen › Erweitert › Speicher & Downloads** (#1131, ab 1.8.0) siehst du alle diese Orte auf einen Blick: **wo** sie liegen, **wie viel**
dort belegt ist, **wer** sie angelegt hat und **was** darin steckt. Von dort aus räumst du auf — Schritt für Schritt und nie ohne dein Ja.

## Die Orte

| Ort | Wem er gehört | Was dort liegt |
|---|---|---|
| **Deine Daten** | PBP | Datenbank, Sicherungen, Protokolle, erzeugte Dateien (Export) |
| **Das Programm** | PBP | die laufende Version, frühere Versionen und der Arbeitsordner der Updates |
| **Zusatzprogramme von PBP** | Von PBP eingerichtet | zum Beispiel Tesseract für die Texterkennung |
| **Browser für die Jobsuche** | Ein anderes Programm (Playwright) | ein Chromium, den PBP für manche Quellen braucht |
| **Lokale KI (Ollama)** | Ein anderes Programm (Ollama) | die heruntergeladenen Modelle |
| **Installationsdateien im Downloads-Ordner** | Du | PBP-ZIP-Dateien, die du für eine Installation geladen hast |
| **Deine eigenen Ordner** | du | der Ordner, in den PBP deine Lebensläufe, Anschreiben und Berichte legt, und der mit deinen Vorlagen — **hier änderst du sie** |

Zu jedem Ort gehört **Ordner öffnen** (öffnet ihn im Datei-Explorer) und, bei den größeren, eine Liste der Einzelheiten.
**„oder mehr“** hinter einer Größe heißt: Die Messung wurde nach einer Zeitgrenze abgebrochen (sehr große Ordner); die Zahl ist eine Untergrenze.

## Den Ordner für deine Lebensläufe und Anschreiben ändern

Die meisten Orte stehen durch die Installation fest — sie werden nur gezeigt. **Eine Ausnahme ist die Karte „Deine eigenen Ordner“** (#1173):
Sie steht immer da und trägt zwei Eingabefelder.

- **Ausgabe-Ordner** — hierhin legt PBP erzeugte Lebensläufe, Anschreiben, Fachprofile, Berichte und Profil-Sicherungen. Trag den **vollständigen
  Pfad** ein (zum Beispiel `D:\Bewerbungen`) und wähle **Speichern**. Ohne eigenen Ordner steht auf der Karte, wohin die Dateien gerade gehen
  (in den Datenordner von PBP).
- **Vorlagen-Ordner** — liegt dort eine `lebenslauf.docx`, `anschreiben.docx` oder `fachprofil.docx`, baut PBP das Dokument auf dieser Grundlage
  (Näheres unter [Einstellungen](Tab-Einstellungen)).
- **Zurück zum Datenordner:** Feld leeren und **Speichern**.

PBP **prüft den Pfad, bevor es ihn speichert**: Einen Ordner, den es nicht gibt, legt PBP bewusst nicht selbst an (ein Tippfehler würde sonst
als neuer Ordner enden, und deine Dateien lägen ab dann dort). Der Grund steht direkt unter dem Feld. Nach dem Speichern misst die Seite neu:
Pfad, Größe und **Ordner öffnen** erscheinen auf der Karte. Ist der Ordner einmal nicht erreichbar (externe Platte), schreibt PBP in den
Datenordner und **sagt das** auf der Karte; die Einstellung bleibt bestehen.

Die beiden Felder gibt es weiterhin auch unter **Einstellungen › Ordner** — es ist dieselbe Einstellung. Was in deinen Ordnern liegt, **löscht
PBP nie**.

## Was PBP aufräumen darf — und was nicht

Aufgeräumt wird nur, was **PBP selbst angelegt hat** und was sich ersetzen lässt — dazu, einzeln von dir ausgewählt, die PBP-Installationspakete in deinem Downloads-Ordner:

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

Aufgeräumt wird **nie, solange PBP arbeitet** (laufende Jobsuche, Sicherung, Update, Installation einer Komponente, automatisches Lernen oder ein laufendes Claude-Werkzeug): Der Knopf wartet, und
die Seite sagt, worauf.

## Mit Claude

`speicher_anzeigen` zeigt dieselbe Übersicht wie die Seite; `speicher_bereinigen(aktion, auswahl, bestaetigung)` räumt in denselben zwei Schritten auf:
ohne `bestaetigung=True` kommt nur die Vorschau. Claude fragt dich, bevor es bestätigt.

## Hintergrund

Vorher gab es keine Stelle, die alle Orte kannte. Das Programm vermehrt sich mit jedem Update um eine Version (Ordner `versions`), Sicherungen
wachsen mit den Dokumenten, und ein heruntergeladenes ZIP bleibt im Downloads-Ordner liegen. Diese Seite macht sichtbar, wohin der Platz geht —
und räumt auf, ohne dir etwas zu nehmen, das du noch brauchst.
