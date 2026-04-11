# Kalender

![Kalender](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/06_kalender.png)

Der Kalender-Tab gibt dir eine visuelle Uebersicht ueber alle Termine rund um deine Bewerbungen — und auch darueber hinaus.

---

## 4 Ansichten

| Ansicht | Beschreibung |
|---------|-------------|
| **Monat** | 7-Spalten-Grid (Mo–So) mit Tagesfeldern, klassische Monatsansicht |
| **Woche** | Detaillierte Wochenansicht mit Zeitachse |
| **Quartal** | 3-Monats-Ueberblick fuer mittelfristige Planung |
| **Halbjahr** | 6-Monats-Ueberblick fuer langfristige Perspektive |

---

## Kalender-Sidebar

Die Sidebar bietet Steuerungselemente fuer:

- **Ansicht** — Umschalten zwischen den 4 Ansichten
- **Zeitraum** — Navigation (vor/zurueck, heute)
- **Filter** — Kategorien ein-/ausblenden, um bestimmte Terminarten gezielt zu sehen oder auszublenden

---

## CRUD: Termine erstellen, bearbeiten, loeschen

Du kannst Termine vollstaendig verwalten:

- **Erstellen** — Neuer Termin mit Datum, Uhrzeit, Dauer, Kategorie und optionaler Bewerbungs-Verknuepfung
- **Bearbeiten** — Alle Felder nachtraeglich aenderbar
- **Loeschen** — Mit Bestaetigungsdialog, um versehentliches Loeschen zu verhindern

Jeder Termin kann mit einer Bewerbung verknuepft werden — so erscheint er auch in der Dossier-Timeline der jeweiligen Bewerbung.

---

## Kategorien

### System-Kategorien

PBP bringt drei Standard-Kategorien mit:

- **Bewerbung** — Fristen, Deadlines, Einreichungstermine
- **Interview** — Vorstellungsgespraeche, Assessment-Center
- **Privat** — Persoenliche Termine, Blocker

### Eigene Kategorien

Du kannst beliebige eigene Kategorien erstellen — jeweils mit:

- **Farbe** — Individuelle Farbcodierung im Kalender
- **Statistik-Sichtbarkeit** — Steuert, ob Termine dieser Kategorie in den Statistiken erscheinen

---

## Navigation

- **Klick auf ein Meeting** (Bewerbungs-verknuepft) → Oeffnet das **Dossier** der zugehoerigen Bewerbung
- **Klick auf einen privaten Termin** → Oeffnet den **Bearbeitungsdialog**

---

## Kollisionserkennung

Beim Erstellen oder Bearbeiten eines Termins prueft PBP automatisch, ob sich der Termin mit einem bestehenden ueberschneidet. Bei Kollisionen wirst du gewarnt, bevor der Termin gespeichert wird.

---

## .ics-Export (RFC 5545)

Einzelne Termine oder der gesamte Kalender koennen als **.ics-Datei** exportiert werden — konform mit dem RFC-5545-Standard. So lassen sich Termine in Outlook, Google Calendar, Apple Kalender und andere Anwendungen importieren.

---

## Private Eintraege

Termine, die als **privat** markiert sind, erscheinen im Kalender als **"Geblockt"** — ohne Details. Sie werden ausserdem **nicht in den Statistiken** beruecksichtigt. So bleiben persoenliche Termine geschuetzt, waehrend sie dennoch als Blocker im Kalender sichtbar sind.
