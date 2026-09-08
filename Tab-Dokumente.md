# Dokumente

![Dokumente](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/05_dokumente.png?v=174)

Verwaltung aller bewerbungsrelevanten Dokumente. Mit lokaler AI laeuft
viel Arbeit von alleine.

## Welche Formate gelesen werden (v1.7.35, #833)

PBP liest den Text aus:

| Format | Was ankommt |
|---|---|
| PDF | Textebene; gescannte Seiten brauchen OCR (v1.8) |
| DOCX | Absaetze, **Tabellen**, Kopf-/Fusszeilen und Textfelder (v1.7.47) |
| PPTX / ODP | Folien in ihrer Reihenfolge, Sprechernotizen markiert |
| XLSX / XLSM / ODS | Zellinhalte je Blatt |
| ODT | Absaetze |
| EML / MSG | Kopf, Text und Anhangsnamen |
| TXT, MD, CSV, JSON, XML, RTF | wie sie sind |

Bis v1.7.34 kannte der Importer nur PDF, DOCX, Mail und Klartext.
Alles andere fiel still durch: leerer Text, Status `ok`. Ein Dokument,
das nichts liefert, war damit von einem Dokument, das nichts enthaelt,
nicht zu unterscheiden.

Jetzt sagt PBP, was los ist:

* **`.ppt` und `.xls`** (die alten Binaerformate) bekommen eine
  ehrliche Absage mit dem Hinweis, im Office-Programm einmal als
  `.pptx`/`.xlsx` zu speichern.
* **Eine Praesentation ohne Textrahmen** — alles als Bild gesetzt —
  sagt genau das, statt als leer zu gelten.

### Word im Tabellenlayout (v1.7.47, #998)

Bis v1.7.46 las PBP aus einer `.docx` nur die Absätze im Hauptteil.
Damit fehlte alles, was in einer **Tabelle** stand — und
zweispaltiges Tabellenlayout (Zeitraum links, Tätigkeit rechts) ist
bei Lebenslauf-Vorlagen die Regel, nicht die Ausnahme. Ein gemeldeter
Lebenslauf kam mit **26 Zeichen** an.

Jetzt kommen Tabellenzellen, Kopf- und Fußzeilen (dort stehen oft die
Kontaktdaten) und Textfelder mit, in der Reihenfolge des Dokuments.
Verbundene Zellen zählen einmal.

**Wenn ein Dokument schon länger im Bestand liegt**, hat es noch den
Text von damals. Sag Claude einfach: *"Zieh den Text meiner Dokumente
nach."* PBP zeigt zuerst, was sich ändern würde, und schreibt nur dort,
wo dabei **mehr** herauskommt — von Hand nachgetragener Text bleibt
unberührt. Das gilt auch für Präsentationen und Tabellen, die vor
v1.7.35 hochgeladen wurden.

## E-Mails

Seit v1.7.35 stehen die eingegangenen E-Mails hier statt auf dem
Dashboard: Liste, Detailansicht und der Upload einzelner Mails. Sie
sind zum Nachschlagen und Zuordnen da, und das ist Dokumentenarbeit.
Wer sie doch auf dem Dashboard haben will, kann den Bereich dort
wieder einschalten — siehe [Dashboard](Tab-Dashboard).

## Auto-Klassifikation (lokale AI, v1.7.0-beta.25)

Wenn die lokale AI laeuft, erkennt PBP beim Upload automatisch:

- **Dokumenttyp** — CV, Anschreiben, Zeugnis, Zertifikat, Sonstiges
- **Verknuepfung** — falls erkennbar zu welcher Bewerbung das Dokument gehoert
- **Skills** — extrahiert aus CV-Inhalt, vorgeschlagen fuer Profil-Update
- **Stationen** — Berufserfahrung mit Datum-Range fuers Profil
- **Eckdaten** — Name, Geburtsdatum, Adresse (DSGVO-relevante Felder
  werden als „erkannt, nicht uebernommen" markiert — du entscheidest)

## CV-Varianten

PBP pflegt mehrere CV-Varianten parallel:

- Lang / kurz
- Mit Foto / ohne Foto
- DOCX / PDF
- Branchen-spezifisch wenn du das so anlegst

`lebenslauf_angepasst_exportieren` erzeugt eine fuer eine konkrete
Bewerbung optimierte Version (Skills-Reihenfolge, Schwerpunkte).

## Profil aus CV extrahieren

Per `dokument_profil_extrahieren` analysiert die lokale AI ein CV und
schlaegt Profil-Felder vor. Du gehst die Vorschlaege dann durch und
uebernimmst was passt — keine automatische Speicherung.

## Dokument-Lifecycle: aktiv / archiviert / veraltet (#657/#658, beta.79/80)

Jedes Dokument hat einen **Lebenszyklus** — unabhaengig vom
Extraktions-Status (klassifiziert / unverarbeitet):

| Lifecycle | Bedeutung |
|---|---|
| **aktiv** | Standard. Wird in allen Listen angezeigt. |
| **archiviert** | Erledigte Korrespondenz, manuell oder per Routing weggeraeumt. Bleibt erhalten, taucht aber nicht mehr in den Default-Listen auf. |
| **veraltet** | Automatisch gesetzt, wenn die zugehoerige Bewerbung geschlossen wird (z.B. ein firmen-spezifisches Anschreiben nach Absage). |

So muellt erledigte Post die Dokumentenliste nicht mehr zu, ohne dass
etwas geloescht wird. Die Read-Tools (`dokumente_zur_analyse`,
`dokumente_batch_analysieren`, ...) filtern per Default auf
`lifecycle='aktiv'`.

**Steuern kannst du das so:**
- `dokument_archivieren(<id>)` / `dokument_reaktivieren(<id>)` — einzeln
- `dokumente_bulk_archivieren(...)` — viele auf einmal
- Beim Schliessen einer Bewerbung veralten verknuepfte Anschreiben
  automatisch (Auto-Veralten-Hook in `bewerbung_status_aendern`).

> Wichtig: Lifecycle aendert **nur DB-Flags**, nie die physische Datei.
> Archivieren oder Veralten loescht nichts auf der Festplatte.

## Dokument-Routing-Plan (#643, beta.80)

Statt jedes Dokument einzeln durchzugehen, schlaegt
`dokumente_routing_plan_erstellen` pro Dokument die sinnvollste **eine**
Aktion vor:

- **Profil** — CV/Zeugnis → Profil-Erweiterung
- **Verknuepfen** — firmen-spezifischer Anhang → an die Bewerbung
- **Termin** — Interview-Bestaetigung → Kalender-Eintrag
- **Archivieren** — reine Benachrichtigung (Eingangsbestaetigung,
  Newsletter) → direkt ins Archiv

`dokument_aktion_ausfuehren(<id>, aktion)` fuehrt eine Empfehlung aus;
`dokumente_korrespondenz_abschliessen` raeumt reine
Benachrichtigungs-Mails gesammelt weg. Eine Rauschen-Heuristik
(`is_pure_notification`) erkennt Mails ohne Handlungsbedarf.

## Bulk-Operationen

- **`dokumente_batch_analysieren`** — alle Docs in einem Rutsch
- **`dokumente_bulk_markieren`** — Status setzen (z.B. „verschickt")
- **`dokumente_bulk_archivieren`** — viele Docs ins Archiv (#657)
- **`dokumente_zur_analyse`** — Liste aller noch unklassifizierten

## Verarbeitungs-Banner (seit beta.58 / #634)

Im Documents-Tab erscheint ein violetter Banner *„X Dokumente koennen
verarbeitet werden"* wenn unverarbeitete Dokumente vorliegen. Button
**„Dokumente verarbeiten"** kopiert den Sammel-Prompt
`/dokumente_verarbeiten` in die Zwischenablage. In Claude einfuegen →
Claude klassifiziert jedes Dokument in eine der vier Kategorien:

- **Profil-relevant** (CV/Zeugnis/Zertifikat) → Profil-Erweiterung
- **Mail-Korrespondenz** (Absage/Einladung/Angebot) → Bewerbungs-
  Status-Update + Snapshot anhaengen
- **Bewerbungs-Anhang** (firmen-spezifischer CV/Anschreiben) →
  `dokument_verknuepfen` + `cv_path`/`cover_letter_path` setzen
- **Termin-Bestaetigung** → `meeting_hinzufuegen` + ggf. Status-Hebung

Mehrfach-Klassifikation ist erlaubt — eine Interview-Einladung ist
typisch Mail + Termin gleichzeitig.

Seit beta.101 (#686) prueft der Analyse-Plan
(`analyse_plan_erstellen`) zusaetzlich, ob ein Dokument zu einer
bestehenden Bewerbung gehoert — der Firmenname wird auch im
Dokument-INHALT gesucht, nicht nur im Dateinamen — und liefert
`bewerbungs_zuordnungen` mit. So entstehen aus alter Korrespondenz
keine doppelten Bewerbungen.

Wer nur Profil-Daten extrahieren will: `/profil_erweiterung` ist der
schmale Pfad. Mehr unter [Profil aus Dokumenten](Profil-aus-Dokumenten).

### Doppel-Upload-Schutz (Bug-Fix beta.57 / #628)

Drop-and-Drop ist jetzt deduplikations-sicher: Window-Level- und
Page-Drop-Handler stolpern nicht mehr uebereinander, ein Drop fuehrt
genau zu einem Upload (egal ob Drop auf Dashboard, Documents- oder
Profile-Page).

## Verknuepfungen

Dokumente koennen zu **Bewerbungen** ODER **Profilen** verknuepft sein.
Ein generisches CV haengt am Profil, ein angepasstes Anschreiben an einer
Bewerbung. Die UI zeigt das in beiden Richtungen.

## Mit Claude

> *„Welche CVs habe ich?"*
> *„Lebenslauf an Bewerbung A-0042 anpassen"*
> *„Skills aus CV-Hauptversion extrahieren"*
> *„Erstell mir einen Routing-Plan fuer die unverarbeiteten Dokumente"*
> *„Archiviere die erledigten Eingangsbestaetigungen"*
