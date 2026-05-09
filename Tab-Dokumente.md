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

## Verknuepfungen

Dokumente koennen zu **Bewerbungen** ODER **Profilen** verknuepft sein.
Ein generisches CV haengt am Profil, ein angepasstes Anschreiben an einer
Bewerbung. Die UI zeigt das in beiden Richtungen.

## Mit Claude

> *„Welche CVs habe ich?"*
> *„Lebenslauf an Bewerbung A-0042 anpassen"*
> *„Skills aus CV-Hauptversion extrahieren"*
