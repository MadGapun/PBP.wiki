# Profil aus Dokumenten aufbauen

PBP kann dein Profil **automatisch** aus hochgeladenen Lebenslaeufen,
Zeugnissen und Anschreiben fuellen — du musst nichts manuell tippen.
Diese Seite beschreibt den End-to-End-Workflow.

## Was wird extrahiert?

Aus deinen Dokumenten zieht die KI:

- **Berufserfahrung** — Firmen, Positionen, Zeitraeume, Beschreibungen
- **Ausbildung** — Schul- und Hochschul-Stationen mit Daten
- **Skills** mit Zeitraeumen (siehe [Tab-Profil](Tab-Profil) → „Skills
  mit Zeitraeumen")
- **Projekte** — Referenzprojekte mit Skills-Zuordnung
- **Stammdaten** — Name, Adresse, Geburtsdatum (DSGVO-relevante Felder
  werden als „erkannt, nicht uebernommen" markiert; du entscheidest)

Nichts wird **automatisch gespeichert**. Claude fragt dich vor jedem
Eintrag um Bestaetigung — du kannst feinjustieren, kombinieren oder
ablehnen.

## Workflow (drei Schritte)

### 1. Dokumente hochladen

Drag-and-Drop ins [Tab-Dokumente](Tab-Dokumente). Erlaubt sind PDF,
DOCX, TXT, MD und gaengige Bild-Formate (OCR-Verarbeitung). Auch
.eml und .msg fuer Mails.

PBP klassifiziert beim Upload den Dokumenttyp automatisch (CV /
Anschreiben / Zeugnis / Zertifikat / Sonstiges) — wenn die lokale AI
laeuft, sonst wird das beim ersten Analyse-Lauf nachgeholt.

### 2. Analyse-Banner klicken

Im Tab Dokumente erscheint oben ein violetter Banner „X Dokumente
koennen analysiert werden". Klick auf **Analyse-Prompt kopieren** legt
einen passenden Prompt in die Zwischenablage.

### 3. In Claude Desktop einfuegen

Wechsle zu Claude Desktop und fuege den Prompt mit `Strg+V` (`Cmd+V`
auf Mac) ein. Claude liest die Dokumente, schlaegt Profil-Eintraege
vor und fragt dich vor jedem Eintrag um Bestaetigung.

## MCP-Tools im Hintergrund

Wenn du den Workflow umgehen willst und Claude direkt anleiten willst:

- `dokumente_zur_analyse()` — Liste aller noch nicht analysierten Docs
- `dokument_profil_extrahieren(document_id)` — eine Datei lesen
- `dokumente_batch_analysieren()` — alle in einem Rutsch
- `extraktion_starten`, `extraktion_anwenden` — Multi-Pass-Workflow
  fuer komplexere Dokumente

## Tipps

- **CV-Varianten:** lade ruhig mehrere CV-Versionen hoch (lang/kurz,
  mit/ohne Foto, Branche A/B). Skill-Auswertung dedupliziert auf
  Profil-Ebene.
- **Zeugnisse:** Arbeitszeugnisse liefern oft praezise Stations-
  Beschreibungen, die im CV verkuerzt sind. Analyse extrahiert beides.
- **Anschreiben aus alten Bewerbungen:** dienen als Stil-Referenz, das
  „Stilarchiv" lernt deinen Schreibton (Workflow `bewerbung_stil_tracken`).
- **Wenn Daten widerspruechlich sind** (z.B. zwei CVs mit unterschiedlichen
  Daten fuer die selbe Station): Claude legt beide vor und laesst dich
  entscheiden.

Verwandte Themen:

- [Tab-Dokumente](Tab-Dokumente) — Dokument-Verwaltung
- [Tab-Profil](Tab-Profil) — wo die extrahierten Daten landen
- [Lokale-KI](Lokale-KI) — Pre-Klassifikation beim Upload
- [Workflows](Workflows) — gefuehrte Profil-Erweiterung
