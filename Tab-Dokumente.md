# Dokumente

![Dokumente](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/05_dokumente.png)

Der Dokumente-Tab verwaltet alle deine Bewerbungsunterlagen — Lebenslaeufe, Anschreiben, Zeugnisse, Zertifikate und mehr.

---

## Verwaltungsnummer

Jedes Dokument erhaelt eine **kurze Verwaltungsnummer** (z.B. `D-0008`), die du per Klick kopieren kannst. In der Kommunikation mit Claude reicht die ID, um ein bestimmtes Dokument eindeutig zu referenzieren.

---

## Upload

### Drag & Drop

Dateien koennen per Drag & Drop direkt in den Dokumente-Tab gezogen werden. Unterstuetzte Formate werden automatisch erkannt und verarbeitet.

### Ordner-Import (rekursiv)

Du kannst einen ganzen Ordner importieren — PBP durchsucht ihn rekursiv und legt alle gefundenen Dokumente an. Ideal, wenn du eine bestehende Ordnerstruktur mit Bewerbungsunterlagen hast.

### OCR-Fallback

Falls ein Dokument nicht direkt als Text lesbar ist (z.B. gescannte PDFs oder Bilder), greift automatisch die **OCR-Erkennung** als Fallback, um den Inhalt dennoch zu extrahieren.

---

## Bewerbungs-Verknuepfung

Jedes Dokument kann mit einer oder mehreren Bewerbungen verknuepft werden. Die Zuordnung erfolgt ueber **durchsuchbare Dropdown-Felder** — du tippst einfach den Firmennamen oder die Stellenbezeichnung ein und waehlst die passende Bewerbung aus.

---

## Querverweis

Zu jedem Dokument werden **Firma** und **Titel** als Querverweis angezeigt. So siehst du auf einen Blick, zu welchem Kontext ein Dokument gehoert, ohne es oeffnen zu muessen.

---

## Textvorschau

Jedes Dokument bietet eine **aufklappbare Textvorschau**. Der extrahierte Text wird direkt im Tab angezeigt — praktisch, um den Inhalt schnell zu pruefen, ohne die Datei herunterladen zu muessen.

---

## Analyse-Status

PBP zeigt den Analyse-Status jedes Dokuments an — ob es bereits verarbeitet, der Text extrahiert und die Inhalte fuer Profil-Matching und Scoring verfuegbar sind.

---

## Loeschen

Dokumente koennen einzeln geloescht werden. Verknuepfungen zu Bewerbungen werden dabei automatisch aufgeloest.

---

## Pagination

Bei vielen Dokumenten sorgt die Pagination fuer eine uebersichtliche Darstellung.

---

## SHA256-Duplikaterkennung

Beim Upload wird der **SHA256-Hash** jeder Datei berechnet. Existiert bereits ein Dokument mit identischem Hash, wird ein Duplikat erkannt und der Upload verhindert. So bleiben deine Dokumente frei von Doppelungen.
