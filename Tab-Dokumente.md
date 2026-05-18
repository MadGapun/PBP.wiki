# Dokumente

![Dokumente](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/05_dokumente.png)

Verwaltung aller bewerbungsrelevanten Dokumente. Mit lokaler AI laeuft
viel Arbeit von alleine.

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

## Bulk-Operationen

- **`dokumente_batch_analysieren`** — alle Docs in einem Rutsch
- **`dokumente_bulk_markieren`** — als „verschickt" / „archiviert" markieren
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
