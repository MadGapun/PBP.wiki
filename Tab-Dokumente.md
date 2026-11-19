# Dokumente

![Dokumente](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/05_dokumente.png?v=181)

Verwaltung aller bewerbungsrelevanten Dokumente. Mit lokaler AI laeuft
viel Arbeit von alleine.

## Dateien gehören genau einem Eintrag (v1.7.140, #1099, #1101)

- PBP löscht nur Dateien in seinem Datenordner, auf die kein anderer
  Eintrag zeigt. Dein Original außerhalb von PBP oder die Datei eines
  anderen Dokuments bleibt liegen, und PBP nennt den Grund.
- Exportnamen sind dateisicher (Sonderzeichen im Firmennamen brechen
  nichts mehr), und ein zweiter Export überschreibt den ersten nicht.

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

**Eine Mail öffnen** (seit v1.7.131, G57): Klick auf die Mail zeigt
Absender, Empfänger, Datum, Inhalt, erkannten Status und Anhänge. Von
dort aus kannst du

- im Mail-Programm **antworten**,
- die Mail einer **Bewerbung zuordnen** (Auswahl aller Bewerbungen),
- eine **Bewerbung aus dieser Mail anlegen**, wenn noch keine passt.

**Was PBP aus einer Mail macht:** Ein Termin aus einer Einladung bleibt erhalten, auch wenn du die Mail erst später einer Bewerbung zuordnest. Stehen Stellentitel und Firma im Betreff, schlägt PBP die passende Bewerbung vor; passen mehrere, stehen sie mit „Passt“ oben in der Auswahl, PBP wählt nie selbst. Beim Hochladen nennt die Meldung, was erkannt wurde (Termin, Absage, Interview). Der Status ändert sich erst, wenn du auf „übernehmen“ klickst. Ist der Inhalt unklar, bekommt die Mail den Typ „Sonstiges“ statt eines geratenen.

Bis v1.7.130 stürzte dieser Bereich beim Öffnen einer Mail ab
(„buildReplyMailto is not defined“) — Zuordnen war damit nur über Claude
möglich.

**Sprung zur Bewerbung:** Der Link unter einem verknüpften Dokument
öffnet direkt die Timeline dieser Bewerbung.

## Auto-Klassifikation (lokale AI, v1.7.0-beta.25)

Wenn die lokale AI laeuft, erkennt PBP beim Upload automatisch:

- **Dokumenttyp** — CV, Anschreiben, Zeugnis, Zertifikat, Sonstiges (falsch erkannt? siehe „Typ ändern“ unten)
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

### Termin-Angaben kommen aus dem Nachrichtentext (v1.7.86, #1019)

Fuer eine Interview-Einladung schlaegt der Plan `termin_anlegen` vor
und liefert dazu `moegliches_datum`, `moegliche_uhrzeit` und
`platform`. Bis v1.7.85 kam die **Uhrzeit aus dem Mail-Kopf**: aus
`Datum: 2026-09-10T14:43:25` wurde `43:25`.

Am Bestand nachgemessen betraf das **drei von drei** Einladungen, und
keiner der drei Werte war ueberhaupt eine gueltige Tageszeit. Die
richtige Uhrzeit stand jedes Mal im Text.

> **Ein Gespraechstermin mit falscher Uhrzeit ist teurer als ein
> fehlender**, weil ihn niemand nachprueft.

Zwei Regeln gelten jetzt, und beide werden gebraucht:

1. **Gelesen wird nur der eigene Fliesstext.** Der Kopfblock
   (Betreff, Von, An, Datum, Gesendet …) und zitierte Vorgaengermails
   fallen weg. Das Zitat schneidet dieselbe Funktion ab wie bei den
   Phantom-Terminen aus #922 — es ist dieselbe Wurzel.
2. **Die Uhrzeit wird geprueft**: Stunde 0-23, Minute 0-59. Was daran
   scheitert, wird **verworfen und nicht korrigiert** — bei `43:25`
   weiss niemand, was gemeint war.

Die zweite Regel allein genuegt nicht: aus einem Kopf mit
`…T09:15:30` liest dieselbe Mechanik `09:15`, und das ist eine
einwandfreie Tageszeit — nur eben der Sendezeitpunkt. Ohne die erste
Regel waere der Fehler still.

**Steht ein Datum, aber keine gueltige Uhrzeit**, bleibt das Feld leer
und der Plan sagt es — je Dokument und als Zahl je Gruppe:

```
naechster_aufruf_hinweis: "... **1 davon ohne Uhrzeit im Text** —
  dort `uhrzeit` selbst setzen, sonst entsteht ein Termin ohne
  Zeitangabe."
```

Eine Luecke gehoert benannt, nicht gefuellt.

Die Uhrzeit kommt ausserdem als `HH:MM` heraus statt als rohe
Fundstelle — sie wandert als Argument in `termin_anlegen`, und am
Bestand gemessen trug sie einmal einen Zeilenumbruch und zweimal ein
angehaengtes „Uhr".

**Auch das Datum gilt.** Beim gemeldeten Dokument war es nur um ein
Zeichen richtig: hinter der `10` in `2026-09-10T14:43:25` steht ein
`T`, und daran scheitert das Datums-Muster. Mit einem Leerzeichen
statt dem `T` — die uebliche Form vieler Mailprogramme — haette
dasselbe Dokument das **Sendedatum** als Termindatum geliefert.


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

## Ein Scan ohne Text (ab 1.8.0, #1170 U12)

Ein eingescanntes PDF ist nur ein Bild: PBP kann es speichern, aber nicht lesen. Lädst du eines hoch und die Texterkennung ist nicht eingerichtet, sagt
PBP das **sofort**, mit dem Knopf **„Texterkennung einrichten“** (Einstellungen › Erweitert › Erweiterungen). Ist sie eingerichtet, liest PBP den Text
und vermerkt im Text, dass er per Texterkennung entstand; scheitert sie, steht auch das da — ehrlich statt still.

## Typ ändern (ab 1.8.0, #1162)

Der Typ eines Dokuments entscheidet, wohin PBP es einordnet und ob es in der Historie einer Firma oder bei einer Bewerbung auftaucht. Wurde er falsch
erkannt, klappst du die Karte des Dokuments auf und wählst in der Zeile **Typ** den richtigen: aus „Sonstiges“ wird zum Beispiel „Absage“. **Die
Verknüpfung mit der Bewerbung bleibt, nur die Einordnung wechselt**; Text und Analysestand bleiben ebenfalls. Danach steht das Dokument in der Historie der
Firma ([Firmen](Firmen)), wenn der neue Typ dorthin gehört (Absage, Einladung, Eingangsbestätigung, Stellenanzeige und die anderen Korrespondenz-Typen).

Im Chat: `dokument_typ_setzen(dokument_id, typ)` — derselbe Dienst; die erlaubten Typen nennt `dokument_typen_anzeigen`. Mehrere Dokumente nach Regeln
korrigiert weiter `dokument_typen_nachziehen` (Expertenmodus).

## Verknuepfungen

Dokumente koennen zu **Bewerbungen** ODER **Profilen** verknuepft sein.
Ein generisches CV haengt am Profil, ein angepasstes Anschreiben an einer
Bewerbung. Die UI zeigt das in beiden Richtungen.

## Ein Dokument mit Claude analysieren (ab 1.8.0, #1200)

Der Knopf an einem einzelnen Dokument legt einen Auftrag passend zur Art des Dokuments in die Zwischenablage. Ab 1.8.0 **trägt Claude das Ergebnis
in PBP ein**, statt es nur zu beschreiben:

| Dokument | Was Claude einträgt |
|---|---|
| Absage | Status „abgelehnt“ mit dem Grund in den Worten der Firma (nennt sie keinen, bleibt das Feld leer); ein Angebot wie Talentpool als Notiz |
| Eingangsbestätigung | Status „Eingang bestätigt“, Kennzeichen und Fristen als Notiz, die Nachfrage zum genannten Zeitpunkt |
| Einladung, Gesprächsnotiz | Termin, Status „Interview“, Zusagen und nächste Schritte als Notiz, Nachfrage zum zugesagten Datum |
| Angebot, Vertrag | Status „Angebot“ und die Eckdaten als Notiz; annehmen oder ablehnen entscheidest du |
| Stellenanzeige | Notiz an der Bewerbung oder — nach deinem Ja — eine neue Stelle |
| Lebenslauf, Zeugnis | wie bisher: die Angaben gehen ins Profil |

Gehört das Dokument noch zu keiner Bewerbung, sucht Claude sie und fragt bei mehreren Treffern nach. Am Ende setzt es das Dokument auf
„angewendet“ (oder „verworfen“, wenn es zu nichts gehört) — es taucht dann nicht mehr als offen auf. Hat PBP die Art schon erkannt (etwa
„Absage“), nimmt der Auftrag die passende Vorlage; bis 1.8.0 bekam ein solches Dokument die allgemeine.

## Mit Claude

> *„Welche CVs habe ich?"*
> *„Lebenslauf an Bewerbung A-0042 anpassen"*
> *„Skills aus CV-Hauptversion extrahieren"*
> *„Erstell mir einen Routing-Plan fuer die unverarbeiteten Dokumente"*
> *„Archiviere die erledigten Eingangsbestaetigungen"*
## Der Knopf "Dokumente verarbeiten" (v1.7.120)

Der Knopf kopiert eine fertige Anleitung in die Zwischenablage — du fuegst
sie in Claude Desktop ein, und Claude klassifiziert jedes offene Dokument
und macht das Passende: Profil-Daten aus Lebenslaeufen und Zeugnissen,
Status-Updates aus Absagen und Einladungen, Verknuepfung von Anschreiben,
Termine aus Bestaetigungen.

Bis v1.7.119 kopierte der Knopf stattdessen den Text `/dokumente_verarbeiten`,
und Claude Desktop antwortete, diesen Skill gebe es nicht. PBP kannte die
Anleitung, fand sie fuer den Knopf aber nicht — und meldete trotzdem
"Anleitung kopiert!". Seit v1.7.120 gilt: **laesst sich eine Anleitung nicht
laden, wird nichts kopiert**, und die Meldung sagt es.

