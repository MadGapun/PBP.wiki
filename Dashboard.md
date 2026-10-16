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

## Fragen zur Bedienung: Hilfe & Support › Frag mich (ab 1.8.0, #1233)

Der Knopf mit dem Fragezeichen neben dem Profilwechsler öffnet **Hilfe & Support**. Der Reiter **Frag mich** nimmt eine Frage in deinen Worten („Wo stelle ich ein, dass sich PBP selbst aktualisiert?“, „Wie hole ich einen früheren Stand meiner Daten zurück?“) und zeigt Karten mit Titel, Kurztext und Quelle. Solange noch nichts gefragt wurde, stehen vier Beispielfragen zum Anklicken da. Zu einer Karte gibt es bis zu drei Wege weiter:

| Weg | Wohin |
|---|---|
| **Öffnen: Einstellungen › Updates** | springt in die Seite oder den Reiter, in dem du es einstellst |
| **Mehr im Wiki** | die Wiki-Seite zum Abschnitt (öffnet im Browser) |
| **Prompt zum Kopieren** | der fertige Satz für Claude, wenn es zur Sache einen Prompt im Katalog gibt |

- **Die Antwort kommt aus Texten, nicht aus einem Sprachmodell.** Die Suche läuft in der eingebauten Hilfe, den häufigen Fragen, ausgewählten Wiki-Seiten und dem Prompt-Katalog (die Wissensbasis `content/hilfe_wissen.json` wird beim Release gebaut). Sprünge gehen nur auf bekannte Seiten und Reiter, Links nur ins Wiki des Projekts, Prompts nur aus dem Katalog. Die Suche läuft auf deinem Rechner. **Deine Frage wird nicht gespeichert** — nicht in der Datenbank, nicht im Protokoll, nicht im Browser.
- **Sie sagt, wenn sie nichts findet.** Passt nichts, steht dort „Dazu steht nichts in der Hilfe“, bei einer Frage ohne Bezug zu PBP „Dazu kann ich nur zur Bedienung von PBP etwas sagen“. Beides mit einem fertigen Satz für Claude zum Kopieren. Den Satz gibt es auch unter einer sicher wirkenden Antwort („Passt das nicht?“). Fragen zum **Inhalt** deiner Bewerbungen (Anschreiben, Stellenwahl, Gehalt) gehören zu Claude, nicht in die Hilfe.
- **Nachfragen** („und wo finde ich das?“) erben das Thema der vorigen Frage.
- **Die Trefferquote ist begrenzt.** Gemessen an 125 Fragen in Alltagssprache steht der richtige Abschnitt bei Fragen, mit denen die Suche eingestellt wurde, in 95 bis 98 Prozent der Fälle unter den ersten drei Karten, bei 42 neu geschriebenen Fragen in 76 Prozent. Weicht dein Wort stark von dem der Hilfe ab („Word-Datei“ statt „DOCX“, „Zahl“ statt „Punkte“), hilft eine zweite Formulierung oder der Satz für Claude. Die Karte nennt immer ihre Quelle, damit du sehen kannst, woher sie kommt.
- **Unter dem Elwosa-Strom:** Läuft die lokale KI, steht dieselbe Eingabe auch in der Seitenleiste (kompakt: erst der beste Treffer, die weiteren auf Klick). Das ist kein Gespräch mit Elwosa ([Elwosa](Elwosa)).
- **Kurzantwort der lokalen KI (Beta, standardmäßig aus):** Unter Einstellungen › Lokale KI lässt sich einschalten, dass die lokale KI über den Karten eine kurze Antwort formuliert ([Tab-Einstellungen](Tab-Einstellungen), [Lokale-KI](Lokale-KI)).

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
