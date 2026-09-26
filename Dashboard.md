# PBP — Persönliches Bewerbungs-Portal

PBP ist dein KI-gestütztes Bewerbungs-Portal. Die Anwendung laeuft lokal auf deinem Rechner — alle Daten bleiben bei dir. Claude unterstuetzt dich proaktiv durch den gesamten Bewerbungsprozess: von der Stellensuche ueber die Bewerbung bis zum Vertragsangebot.

---

## Ein Wort je Sache (v1.7.134, G66)

PBP benutzt für jede Sache ein Wort — im Dashboard, in den Hinweisen und
im Prompt-Katalog:

| Wort | Nicht mehr |
|---|---|
| **Stelle** | Job, Treffer, Eintrag |
| **Nachfassen / Nachfassung** | Follow-up, Nachfass, Nachfassaktion |
| **Aussortieren** (Knopf „Passt nicht“) | Verwerfen, Ignorieren |
| **Aufgabe** | Todo |
| **Dokumente** (Menü) | Docs |
| **PBP** — Persönliches Bewerbungs-Portal | Bewerbungs-Assistent, -Begleiter, -Pilot |
| **Fachvorgesetzte/r**, **Gesprächspartner/in**, **Personalabteilung** | Hiring Manager, Interviewer, HR |

Sichtbare Texte stehen mit echten Umlauten. Eine Prüfung in der CI
(`scripts/ui_texte_pruefen.py`) meldet Umschriften (ae/oe/ue) und die
Wörter aus der rechten Spalte. Gespeicherte Werte (etwa die Kontaktrolle
`hiring_manager`) bleiben, geändert hat sich nur die Beschriftung.

Seit v1.7.138 gilt das auch für Texte, die vom Server kommen: Tagesimpuls,
Elwosa, Hinweise, Quellenbeschreibungen, Faktoren im Fit-Dialog und Meldungen.
Die Prüfung liest diese Dateien mit. Suchmuster, mit denen PBP Mails und
Anzeigen liest, kennen weiter beide Schreibweisen.

## Globale Sidebar

Die Sidebar ist auf allen Tabs sichtbar und bietet:

- **Navigation** zu allen 9 Tabs
- **Multi-Profil-Wechsler** — Zwischen verschiedenen Profilen umschalten (z.B. Festanstellung vs. Freelance)
- **Schnellaktionen** — Direktzugriff auf haeufige Funktionen

---

## Jobsuche-Hinweis in der Navigation

Während eine Jobsuche läuft, zeigt die Navigation links den Fortschritt. Ist der Lauf vorbei, bleibt ein Hinweis stehen, bis du zu den Stellen wechselst. Seit **v1.7.91** (#1033) sagt er, was wirklich passiert ist — vorher stand dort nach jedem Lauf „Fertig — 0 neue Stellen", auch nach über hundert Funden.

| Lage | Hinweis |
|---|---|
| Stellen gefunden | „Fertig — 105 neue Stellen" |
| nichts gefunden | „Fertig — keine neuen Stellen" |
| Lauf abgebrochen | „Jobsuche fehlgeschlagen" |
| keine Suchbegriffe gesetzt | „Jobsuche nicht gestartet" |

Fährst du mit der Maus darüber, steht im Tooltip, wie viele der neuen Stellen in der Liste gelandet sind und wie viele PBP beim Speichern gleich ausgeblendet hat (Duplikate, Wiedergänger), dazu die Bilanz der Quellen.

Läuft eine einzelne Quelle in den Timeout, färbt sich der Hinweis **nicht** als Warnung: laufen 14 von 15 Quellen durch, ist der Lauf gelungen.

---

## Multi-Profil

Du kannst mehrere Profile anlegen und jederzeit wechseln. Jedes Profil hat eigene Skills, Praeferenzen und Jobtitel. Scoring, Fit-Analysen und Empfehlungen beziehen sich immer auf das aktuell aktive Profil. So kannst du verschiedene Karrierewege parallel verfolgen, ohne Daten zu vermischen.

---

## Bedienung mit Tastatur und Screenreader

Auswahlfelder (z.B. „Welches Profil?" in der Gefahrenzone oder die Filter im Stellen-Tab) sind keine nativen Browser-Auswahllisten, sondern Knoepfe mit einem aufklappenden Panel. Seit **v1.7.89** (#1027) nennt ein Screenreader bei jedem dieser Felder **die Frage und den gewaehlten Wert** — also „Welches Profil? Alle Profile" — und sagt dazu, ob die Auswahl gerade offen ist. Vorher wurde nur die Feldbeschriftung angesagt, der aktuell gewaehlte Wert blieb unhoerbar.

Symbolknoepfe ohne Text (z.B. Einklappen und Erklaerung auf den Dashboard-Karten, #1013) tragen eine Beschriftung fuer Screenreader.

---

## Die 9 Tabs

| Tab | Beschreibung |
|-----|-------------|
| [Dashboard](Tab-Dashboard) | Uebersicht, Termine, Follow-ups, Guidance |
| [Profil](Tab-Profil) | Berufserfahrung, Skills, Ausbildung |
| [Stellen](Tab-Stellen) | Scoring, Filter, Fit-Analyse |
| [Bewerbungen](Tab-Bewerbungen) | Pipeline, Dossier, E-Mails, Termine |
| [Kontakte](Tab-Kontakte) | Recruiter, Hiring Manager, farbige Kategorien |
| [Dokumente](Tab-Dokumente) | Upload, Verknuepfung, Analyse |
| [Kalender](Tab-Kalender) | Grid, CRUD, Kategorien, .ics-Export |
| [Statistiken](Tab-Statistiken) | 5 Charts, flexible Zeitraeume |
| [Einstellungen](Tab-Einstellungen) | Quellen, Export, Datenschutz |
