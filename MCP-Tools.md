# MCP-Tools — Die 284 Werkzeuge von PBP (Stand 1.8.4, verifiziert via `test_mcp_registry.py`; die 1.7-Linie hat 257)

## Neu in v1.8.0

| Werkzeug | Wofür |
|---|---|
| `update_status` | Welche Version läuft, ob es eine neuere gibt, die gewählte Stufe (#1093) |
| `update_einstellungen_setzen` | Stufe (aus, Hinweis, automatisch mit/ohne Meldung) und Zahl der behaltenen früheren Versionen |
| `update_jetzt_installieren(version, bestaetigt)` | installiert die neue Version — **fragt vorher nach** (ohne `bestaetigt=True` nur die Vorschau) |
| `update_zurueckschalten(version, bestaetigt)` | schaltet auf eine noch vorhandene frühere Version zurück — **fragt vorher nach** (ohne `bestaetigt=True` ändert sich nichts) |
| `speicher_anzeigen` | wohin PBP schreibt und lädt, wie viel dort liegt (#1131) |
| `speicher_bereinigen(aktion, auswahl, bestaetigung)` | räumt in zwei Schritten auf: erst Vorschau, dann mit Bestätigung |
| `mail_quelle_anzeigen` | Zustand des Ordner-Scans und die Liste der freigegebenen Ordner (#1275) |
| `mail_quelle_einstellen(aktion, …)` | ein-/ausschalten, Ordner freigeben oder zurücknehmen — Einschalten und Posteingang nur mit Bestätigung |
| `firmen_stamm_anzeigen(firma)` | Firmen-Einträge: Schreibweisen, Mutter- und Tochterfirmen, Kontakte (#1080) |
| `firmen_vorschlaege_anzeigen` | welche Namen im Bestand vermutlich dieselbe Firma sind — ändert nichts |
| `firmen_stamm_bearbeiten(aktion, …)` | anlegen, Schreibweisen, Mutterfirma, zusammenführen, löschen, **Kontakt zuordnen** — Vorschläge anwenden, Zusammenführen und Löschen nur mit `bestaetigung=True` |
| `browser_treffer_uebernehmen(quelle, treffer, dry_run, …)` | die Ernte einer Browser-Quelle in einem Zug nach PBP — Vorschau ist die Vorgabe, der Lauf wird verbucht (#1187) |
| `stellen_hinweise_verwalten(aktion, …)` | Hinweise aus Google-Benachrichtigungen: Treffer, die noch keine Stelle sind — ansehen, Original suchen, verwerfen (#1184) |

Erweitert wurden `firma_kontext` (liest über die Firmen-Einträge, nennt `dashboard_link`), `kontakt_verknuepfen(ziel_typ='firma', …, von, bis)`,
`kontakt_anzeigen`, `bewerbung_details` und `fit_analyse` (je ein `firma_oeffnen`). Siehe [Updates](Updates), [Speicher & Downloads](Speicher-und-Downloads),
[Mail-Ordner](Mail-Ordner), [Firmen](Firmen) und [Jobportale](Jobportale) (Browser-Quellen, Google Jobs).

## Geändert in v1.8.0 (#1148)

- **Entfallen:** `stelle_bewerten` (jetzt `stelle_einordnen`), `stelle_analyse_speichern` (jetzt `stelle_urteil_speichern`) und `jobtitel_vorschlagen`
  (jetzt `jobtitel_speichern`). Die Parameter sind dieselben.
- **Zwei Schreibweisen nimmt jedes Werkzeug an:** `firma`/`company`, `titel`/`title`, `dokument_id`/`document_id`, `job_hash`/`stellen_hash` und
  `bewerbung_id`/`application_id`. Ein Name, den das Werkzeug nicht kennt, wird in den bekannten derselben Gruppe übersetzt.
- **Die Zahlen stimmen:** `python scripts/werkzeug_inventar.py` zählt zur Laufzeit; die Liste unten (Abschnitt „Weitere Werkzeuge“) wird aus dem Programm
  erzeugt und nennt jedes Werkzeug, das sonst auf dieser Seite nicht steht.

## Neu in v1.7.140

- `sicherung_anlegen`, `sicherungen_anzeigen` — Datensicherung (#1098)
- `lernprotokoll_anzeigen`, `lerndaten_exportieren` — was PBP lernt (#792)
- `dokument_dateien_uebersicht` — lesender Bericht über Dokument-Dateien,
  Expertenmodus (#1099)
- Prompt `stellen_abgleich` und `stellen_anzeigen(gefunden_seit=...)` (#1112)
- `fahrstrecken_verwalten` schaltet die echte Fahrstrecke ein und aus (#1037)
- `jobtitel_verwalten` und `bewerbung_event_datum_setzen` zeigen ihre IDs
  und melden „nicht gefunden“ statt Erfolg

## Was ist MCP?

Das **Model Context Protocol (MCP)** ist ein offener Standard, der es
KI-Assistenten wie Claude ermoeglicht, auf lokale Werkzeuge und
Datenquellen zuzugreifen. PBP nutzt MCP um Claude Desktop mit **284
Werkzeugen** auszustatten — von der Profilverwaltung ueber
die Jobsuche bis hin zum Bewerbungs-Tracking.

Ergaenzt um **26 Prompts** (vorgefertigte Workflow-Starter wie
`ersterfassung_starten`, `kennlerngespraech_abschliessen`).

<!-- grundlast:start (aus dem Programm erzeugt, nicht von Hand aendern: scripts/werkzeug_inventar.py --wiki-ergaenzen) -->

## Wie viel PBP bei jeder Nachricht an Claude schickt (Grundlast)

Bei jeder Nachricht geht die Liste der sichtbaren Werkzeuge mit: Name, Beschreibung und die Felder, die ein Werkzeug erwartet. Das passiert, bevor du etwas gefragt hast, und kostet bei jeder Nachricht dasselbe. Gemessen wird in Zeichen, so wie die Liste an das Programm geht. Ob ein Programm die Liste vollständig mitschickt oder Werkzeuge erst bei Bedarf nachlädt, hängt vom Programm ab.

| Zustand | Werkzeuge | Zeichen |
|---|---:|---:|
| Normalbetrieb | 261 | 242.519 |
| Expertenmodus | 284 | 264.315 |

Davon im Normalbetrieb: Beschreibungen 80.977, Eingabefelder 113.638 (darin Feldtexte 47.395), Antwortformate 11.745, Kennzeichen 3.120, Rest (Namen, Rahmen) 33.039. Grob geschätzt sind das 60.629 bis 80.839 Tokens; die genaue Zahl hängt vom KI-Anbieter ab.

<!-- grundlast:ende -->

## Tool-Module

PBP teilt seine Tools in 16 Domain-Module auf (Stand 1.8.2):

| Modul | Tools | Schwerpunkt |
|---|---|---|
| **bewerbungen** | 40 | Lifecycle, Status, Notizen, Nachfass, TODOs, Firmen-Kontext |
| **analyse** | 44 | Fit, Keyword, Gehalt, Stilarchiv, Patterns, Diagnose, Telemetrie |
| **jobs** | 50 | Stellen-Verwaltung, Scoring, Refetch, Reaktivieren, Wiedergaenger, Bestands-Heilung |
| **dokumente** | 31 | Upload, Auto-Klassifikation, Lifecycle, Routing, OCR, Newsletter-Ingest |
| **komponenten** | 4 | Erweiterungen: Komponenten-Status/Install (Zustimmungs-Pflicht)/Pfad + gekoppelte Plugins |
| **profil** | 30 | Profil-Verwaltung, Skills mit Zeitraeumen, Cluster, Projekt-Volltext, Umlaut-Reparatur |
| **kontakte** | 21 | Recruiter, Hiring Manager, Kategorien |
| **suche** | 20 | Suchprofile, Suchkriterien (inkl. Minus-Keywords), Ablehnungsgruende, Blacklist, eigene Filter und Regeln |
| **export_tools** | 10 | PDF/DOCX/ZIP/Bericht-Export, ics-Kalender |
| **elwosa** | 8 | Live-Statusanzeige der lokalen AI |
| **tasks** | 8 | TODOs pro Bewerbung |
| **workflows** | 4 | Workflow-Starter und Erfassung |
| **update** | 4 | Auto-Update: Stand, Stufe, jetzt installieren, zurückschalten |
| **speicher** | 2 | Speicher & Downloads: anzeigen und in zwei Schritten bereinigen |
| **mail_quelle** | 2 | Ordner-Scan für Mails: Zustand und Einstellungen |
| **firmen_stamm** | 3 | Firmen-Einträge: anzeigen, Vorschläge, bearbeiten |

> Summe: **284** Werkzeuge in 16 Modulen (zur Laufzeit gezählt, `python scripts/werkzeug_inventar.py`; verifiziert via
> `test_mcp_registry.py`; auf der 1.7-Linie 257). Die drei alten Namen `stelle_bewerten`, `stelle_analyse_speichern` und
> `jobtitel_vorschlagen` sind seit 1.8.0 entfallen (#1148). Die Diagnose-/System-Tools (`pbp_capabilities`,
> `pbp_diagnose`, `pbp_mcp_diagnose`, `pbp_grenze_melden`) sind im
> `analyse`-Modul mitgezaehlt.

### Bestands-Heilung (v1.7.9 / v1.8.0-beta.8)

Zwei idempotente Reparatur-Tools. Beide laufen per Default als **Vorschau**
(`dry_run=True`) — erst ansehen, dann mit `dry_run=False` anwenden.

| Tool | Was es tut |
|---|---|
| `stellen_urls_heilen(dry_run, nur_aktive)` | Setzt `is_search_url` anhand der tatsaechlichen URL neu — in **beiden** Richtungen, also auch zurueck auf „Detail", wenn eine echte Anzeigen-URL nachgetragen wurde (sonst bleibt `stellenbeschreibung_nachladen` dauerhaft blockiert). Bei leerer URL wird eine gezielte Such-URL nachgetragen und ehrlich als solche markiert. Quellen ohne Such-Muster kommen als `nicht_heilbar` zurueck. **Grenze:** echte Detail-URLs lassen sich nicht rekonstruieren — die Portal-IDs wurden nie gespeichert (#763) |
| `bewerbungs_stellen_abgleichen(dry_run)` | Bringt `applications.job_hash` und die `application_jobs`-Verknuepfungstabelle wieder zusammen: fehlende Verknuepfung, leerer `job_hash`, Divergenz nach dem Umhaengen, nicht normalisierte Primaer-Markierung und verwaiste Zeilen (#764) |

### Stabilisierungswelle v1.7.10 / beta.9 (#774, #778-#784)

| Tool | Was es tut |
|---|---|
| `kalibrierung_backtest(modus)` | Suchkriterien gegen die eigene Historie testen — reine Schattenrechnung, persistiert nie. Schwellen-Vorschlag = niedrigster Bewerbungs-Score × 0,8; `modus='beide'` vergleicht klassisches Scoring mit dem IDF-Opt-in (#778) |
| `suchperformance_auswerten()` | Bewerbungsquote je Quelle statt Trefferzahl — welche Quelle fuehrt wirklich zu Bewerbungen (#783) |
| `kontakt_historie(suchbegriff)` | „Hier ist Frau …" → alle Vorgaenge zu einer Person, auch aus den Freitextfeldern des Altbestands (#780) |
| `vermittler_historie(firma)` | Aggregation je Vermittler: Anfragen, Ausgaenge, Endkunden, Ansprechpartner, Zeitraum (#780) |
| `erkenntnisse_ableiten(dry_run)` | Regelbasierte Erkenntnis-Kandidaten mit Evidenz + Konfidenz; nichts wird ohne Bestaetigung wirksam (#784) |
| `erkenntnisse_anzeigen(filter)` / `erkenntnis_bestaetigen(id, ja)` | Kuratierung; Widersprochenes wird nie erneut vorgeschlagen (#784) |
| `elwosa_fragen(frage)` | Frage an die lokale KI mit PBP-Kontext — Antwort ist eine Position, kein Fakt; Ausfall wird ehrlich gemeldet (#774) |
| `elwosa_prompt_kopieren(zweck)` | Zeigt den vollen Elwosa-Prompt ohne Ausfuehrung — Debugging/Prompt-Entwicklung (#774) |

## Tools nach Funktion (Auswahl der wichtigsten)

### Profil

- `profil_status`, `profil_zusammenfassung`, `profil_bearbeiten`
  - `profil_zusammenfassung` nennt je Skill den **Stand von heute** (#1190): `level_aktuell`, `level_spitze`, `ruht`, `seit`, `bis`, `zuletzt_genutzt`. Ist ein Skill beendet und kein heutiges Niveau eingetragen, ist `level_aktuell` leer — dann nachfragen, nicht die Spitze nehmen. Das frühere Feld `level` (die Spitze) entfällt.
- `positionen_anzeigen(nur_id='')` (v1.7.40, #994) — Berufserfahrung und
  Ausbildung im VOLLTEXT, jeweils mit ihrer `element_id`. Das ist der Weg
  zum Aendern: ohne die ID laesst sich `profil_bearbeiten` nicht aufrufen,
  und kein anderes Lesewerkzeug gab sie heraus. Benennt ausserdem die
  leeren Felder je Position — nach einem Lebenslauf-Import fehlen
  Aufgaben, Erfolge und Technologien fast immer
- `projekte_anzeigen` (v1.7.3, #741) — alle Projekte mit UNGEKUERZTEN
  STAR-Feldern (Volltext) + Projekt-IDs; die Basis fuer konkrete
  Anschreiben/Lebenslaeufe (profil_zusammenfassung kuerzt bewusst)
- `profile_auflisten`, `profil_wechseln`, `neues_profil_erstellen`
- `skill_hinzufuegen`, `skill_zeitraum_hinzufuegen`, `skill_zeitraeume_anzeigen`
- `skills_bereinigen` (beta.96) — Dubletten und Fragmente im
  Skill-Bestand aufraeumen
- `profil_umlaute_reparieren` (v1.7.5, #742) — ASCII-Umschreibungen
  (Mehrjaehrige, fuer, Oekosystem) kuratiert durch echte Umlaute ersetzen;
  Dry-Run-Default mit Diff-Vorschau, Backup vor dem Schreiben
- `position_hinzufuegen`, `ausbildung_hinzufuegen`, `projekt_hinzufuegen`
- `profil_exportieren`, `profil_importieren`
- `profil_report_exportieren`

### Stellen

- `stellen_anzeigen`, `stelle_bearbeiten`, `stelle_manuell_anlegen`
  - **1.9.0-beta.3:** `stelle_manuell_anlegen(dokument_id=...)` legt die Stelle aus einer abgelegten Anzeige an, auf demselben
    Weg wie das Dashboard: die Anzeige hängt danach an der Stelle. `fit_analyse` liefert `profil_abgleich` (Begriffe der Anzeige,
    die im ganzen Profil belegt oder nicht gefunden sind); `keyword_vorschlaege` und die Profilseite rechnen die Vorschläge aus
    dem Stellenbestand in einer Funktion.
  - **1.8.3:** `stelle_bearbeiten(notiz='...')` hängt eine Notiz an die Stelle (Herkunft „Claude“, zählt nie in die Punkte);
    `stelle_bearbeiten(notiz_aus_beschreibung=True)` verschiebt einen Notizteil hinter „---“ aus der Beschreibung — nur auf Bitte des Menschen, je Stelle.
    `fit_analyse` liefert die Notizen im Feld `notizen`. Die Anstellungsform kommt in `stellen_anzeigen` mit Farbe und Namen.
  - **1.8.2:** `stelle_bearbeiten(anstellungsart=, umfang=, remote=)` korrigiert Anstellungsform, Umfang und Remote; eine solche
    Handkorrektur überschreibt kein Suchlauf. `stellen_anzeigen(sprache=[...], ansicht='Name')` filtert nach der Sprache der
    Anzeige (`de`, `en`, `gemischt`, `andere`, `unbekannt`) und nach einer gespeicherten Ansicht.
  - **beta.71 (#645):** `stelle_bearbeiten` akzeptiert jetzt `url=...` —
    setzt `is_search_url` automatisch via `is_search_result_url()`.
  - **v1.7.126 (#1077):** `stelle_bearbeiten(entfernung_km=...)` setzt die
    Entfernung von Hand (auch 0 = am Wohnort), `entfernung_zuruecksetzen`
    gibt sie frei. Ein Handwert ueberlebt den naechsten Suchlauf.
  - **v1.7.126 (#1076):** `stelle_manuell_anlegen` meldet einen
    moeglichen Repost unter neuem Titel (`repost_verdacht`) und eine
    laufende Vermittler-Bewerbung beim selben Endkunden
    (`vermittler_bewerbung`). Beides blockt nicht.
  - **v1.7.143 (#1126, #1117):** die Antwort auf „schon beworben?“ kommt
    aus EINER Funktion (`services/bewerbungs_hinweis.py`) und steht in
    `stellen_anzeigen`, `fit_analyse`, `firma_kontext` und im Dashboard
    (`GET /api/jobs`, `GET /api/jobs/{hash}`) unter denselben Feldern:
    `repost_warnung` (ein Satz) und `repost_details` (`art` =
    `wiederholung` oder `vermittler`, `laeuft`, `sicher`, `kurz`,
    `bewerbung_id`, `bewerbung_id_voll`, `beworben_am`, `status`,
    `match_grund`, bei abgeschlossenen ggf. `ablehnungsgrund`).
    `laeuft: true` heißt: die Bewerbung ist noch offen — der Satz lautet
    dann „nicht noch einmal bewerben“ statt einer Frage nach dem
    Absagegrund. `stelle_manuell_anlegen` übergibt jetzt die URL: eine
    zeichengleiche Adresse zu einer abgelehnten Bewerbung meldet
    `wiedergaenger_bewerbung` (`match_grund: url_match`).
- `stellen_entfernen_nach_quelle` — **v1.7.126 (#1075):** Stellen einer
  abgewaehlten Quelle endgueltig loeschen, Vorschau als Vorgabe.
- `stelle_bewerten` (Score), `stellen_bulk_bewerten`
  - **1.8.2:** dieselbe Filterprüfung wie gespeicherte Ansichten und Regeln; neu `beschreibung_enthaelt` und `sprache`.
- `stellen_filter_verwalten` (`aktion`, `name`, `art`, …) — **1.8.2:** eigene Filter als **Ansicht** (nur filtern) oder **Regel** (neue
  Treffer nach jeder Suche und Browser-Übernahme aussortieren, Grund aus der Liste). Aktionen `anzeigen`, `anlegen`, `testen`,
  `anwenden` (Bestand, erst Vorschau, dann `dry_run=False`), `aktivieren`, `deaktivieren`, `loeschen`. Zurückgeholte Stellen,
  gelesene Bewertungen und Bewerbungen bleiben stehen. Siehe [Stellen](Tab-Stellen).
  - **beta.74 (#646):** `stellen_bulk_bewerten` hat ein 90s-Wall-Clock-
    Budget mit `status='timeout'` statt stillem Haengen.
- `stellen_auto_aussortieren` (Profil-Match)
  - **beta.74 (#646):** Hard-Cap auf 10 Stellen/Lauf (war 50),
    Zeit-Budget mit `status='teilweise'` und Teil-Ergebnis. Idempotent
    fortsetzbar — einfach erneut aufrufen.
  - **Budget:** 50s Default, bis 90s via `max_dauer_sek` (seit
    beta.101/#691; davor 180s).
- `stellenbeschreibung_nachladen` (#622, v1.7.0-beta.44)
  - **beta.71 (#645):** Sauberer Fehler-Pfad wenn URL fehlt oder
    Such-URL ist — verweist auf `stelle_bearbeiten(..., url=...)`.
  - Laedt seit beta.101 bis 20000 Zeichen (#690).
- `ats_firmen_verwalten(aktion, firmen, dry_run, max_firmen)` (#811, v1.7.96)
  - Welche Firmen Personio und Greenhouse abfragen. `status` zeigt die
    eigenen gueltigen Firmen je System neben der Beispielliste,
    `ermitteln` prueft Bewerbungen, Kontakte und Stellen (Vorschau ist
    die Vorgabe), `hinzufuegen` nimmt Wunscharbeitgeber per Name oder
    Karriere-URL auf, `entfernen` loescht einen Slug.
- `fahrstrecken_verwalten(aktion, dry_run, max_stellen)` (#950, v1.7.94)
  - `aktion="status"`: ob ein Routing-Schluessel eingerichtet ist,
    Tageskontingent, wie viele Stellen schon eine Fahrstrecke tragen.
  - `aktion="nachziehen"`: Fahrstrecke und Fahrzeit fuer vorhandene
    Stellen (fehlende Koordinaten werden vorher aufgeloest). Vorschau ist
    die Vorgabe; danach `scores_neu_berechnen()`.
  - **Nimmt keinen Schluessel entgegen** — der wird im Dashboard
    eingetragen, damit er nicht im Gespraechsverlauf steht. Siehe
    [Tab-Stellen](Tab-Stellen).
- `stellen_merkmale_nachziehen(dry_run, max_stellen)` (#1023, v1.7.84)
  - Traegt **Anstellungsform und Umfang** an bestehenden Stellen nach.
    Vorschau ist die Vorgabe; erst `dry_run=False` schreibt.
  - Entscheidet **nichts** ueber aktiv oder ausgeblendet — er schafft
    nur die Grundlage, auf die die eigene Auswahl danach wirkt.
- `stelle_vergleichen`, `stelle_mergen`, `aehnliche_stellen_finden`
  - **v1.7.126 (#1077):** `stelle_mergen` respektiert `'master'` auch bei
    leerem Feld; Entfernung und Koordinaten folgen dem Ort; alle Bezuege
    (Verknuepfungen, Fundstellen, Kontakt-Verweise) wandern mit. Die
    Vorschau nennt, was ohne Rueckfrage uebernommen wird.
- `fit_analyse`, `scoring_konfigurieren`, `scores_neu_berechnen`
- `jobsuche_starten`, `jobsuche_status`, `jobsuche_workflow_starten`
- **`stelle_reaktivieren(<hash>, grund)` (#664, beta.82)** — holt eine
  versehentlich aussortierte Stelle zurueck (`is_active=1`) und
  protokolliert den Grund.
- **`stelle_wiedergaenger_pruefen(job_hash, firma, titel, ...)` (#671,
  beta.86)** — KI-freier DB-Abgleich: ist die „neue" Stelle ein Repost
  einer schon abgelehnten (gleiche Firma + Titel-Ueberschneidung)?
  Liefert Treffer + optionales `auto_aussortieren`. Der Befund fliesst
  auch als Kontext in `fit_analyse`.

### Bewerbungen

- `bewerbung_erstellen`, `bewerbung_bearbeiten`, `bewerbung_loeschen`
- `bewerbung_status_aendern`, `bewerbung_notiz`
- `bewerbungen_anzeigen`, `bewerbung_details`
- `bewerbung_stelle_verknuepfen` / `entknuepfen`
- `bewerbung_zu_anfrage_konvertieren` (Recruiter-Inbound)
- `bewerbungsbericht_exportieren` (PDF/XLSX)
- `nachfass_planen`, `nachfass_anzeigen`
  - **beta.83 (#665):** `nachfass_planen` macht jetzt einen
    Dubletten-Check — kein zweiter Termin fuer dieselbe Bewerbung am
    selben Tag.
- `follow_up_erledigen`, `follow_up_verschieben`, `follow_up_hinfaellig`
- `kennlerngespraech_abschliessen`, `recruiter_anfrage_ablehnen`

### TODOs / Tasks pro Bewerbung (#666, beta.85/90)

Freie Aufgaben mit optionaler Faelligkeit, direkt an einer Bewerbung —
abgegrenzt von den terminierten Nachfass-Aktionen (`follow_ups`).

- `todo_anlegen(bewerbung_id, titel, ...)` — neue Aufgabe
- `todos_anzeigen(bewerbung_id?, status?)` — Liste, optional gefiltert
- `todo_erledigen(task_id, notiz?)` — auf `erledigt` setzen
- `todo_reaktivieren(task_id)` — zurueck auf `offen`

REST-Pendant: `GET/POST /api/applications/{id}/tasks`,
`POST /api/tasks/{id}/complete|reopen`, `DELETE /api/tasks/{id}`.

### Dokumente

- `dokumente_zur_analyse`, `dokumente_batch_analysieren`
- `dokument_profil_extrahieren` (lokale AI extrahiert Skills/Stationen)
- `dokument_verknuepfen`, `dokument_entverknuepfen`, `dokument_loeschen`
- `dokumente_bulk_markieren`, `dokument_status_setzen`
- `bewerbungs_dokumente_erkennen`
- `lebenslauf_exportieren`, `lebenslauf_angepasst_exportieren`
- `anschreiben_exportieren`
- **Lifecycle (#657/#658, beta.79/80):** `dokument_archivieren`,
  `dokument_reaktivieren`, `dokumente_bulk_archivieren` — verschieben ein
  Dokument zwischen `aktiv` / `archiviert` / `veraltet`. Read-Tools
  filtern per Default auf `aktiv`.
- **Routing (#643, beta.80):** `dokumente_routing_plan_erstellen`
  schlaegt pro Dokument die richtige Aktion vor (Profil / Verknuepfen /
  Termin / Archivieren); `dokument_aktion_ausfuehren` fuehrt eine davon
  aus; `dokumente_korrespondenz_abschliessen` archiviert reine
  Benachrichtigungs-Mails gesammelt.

### Kontakte (#607)

- `kontakt_anlegen`, `kontakt_bearbeiten`, `kontakt_loeschen`
- `kontakte_auflisten`, `kontakt_anzeigen`
  - **1.8.2:** `kontakte_auflisten(nur_platzhalter=True)` zeigt Kontakte ohne echten Namen (z. B. `---` aus einem Import).
- `kontakt_verknuepfen`, `kontakt_entknuepfen`, `kontakte_zu_bewerbung`
  - Kennungen mit Vorsilbe (`APP-…`, `JOB-…`, `SKL-…`, `DOC-…`, `APT-…`, `EML-…` und die
    übrigen) nimmt seit v1.7.150 **jedes** Werkzeug an (#1148 Punkt 9); eine
    Kennung der falschen Art wird mit einer deutschen Meldung abgewiesen;
  - `kontakt_verknuepfen` akzeptiert das CON-Praefix bei Kontakt-IDs;
    Ziel `meeting` funktioniert (beta.101, #684/#685).
- `kontakt_kategorie_anlegen` / `bearbeiten` / `loeschen` / `auflisten`
- `kontakte_aus_bestand_importieren`

### Suche & Profile

- `suchkriterien_setzen`, `suchkriterien_anzeigen`, `suchkriterien_bearbeiten`
  - **beta.84 (#667):** vierte Keyword-Kategorie `keywords_minus` —
    weiche Abwertung (Score-Malus) statt hartem Ausschluss. Plus +
    Pflicht + Ausschluss (hart) + **Minus (weich)**. Siehe
    [Suchkriterien](Suchkriterien).
- `suchprofil_aktualisieren`, `suchprofil_lesen`, `suchprofile_auflisten`
- **Standardgründe (v1.7.142, #1115):** Es gibt fünfzehn, darunter
  `falsches_system` (Fachgebiet stimmt, Plattform nicht) und
  `falsche_branche` (Rolle stimmt, Branche nicht). Die Liste steht im
  Code an EINER Stelle; die Beschreibung von `stelle_einordnen` und die
  Schreibweisen-Prüfung folgen ihr. Bis v1.7.141 kannte Claude die
  letzten zwei nicht und konnte sie nicht wählen. Ein eigener Grund, der
  nur anders geschrieben ist (`falsches system`), wird beim Start in den
  Standardgrund **zusammengeführt** — Stellen und Zähler wandern mit.
  `ablehnungsgruende_vereinheitlichen` ist ein Wartungswerkzeug und nur
  im Expertenmodus sichtbar.
- `ablehnungsgruende_anzeigen`, `ablehnungsgrund_anlegen`,
  `ablehnungsgrund_umbenennen`, `ablehnungsgrund_aktivieren_setzen`
  (Editor, #663) — plus `ablehnungsgrund_loeschen` mit
  Pflicht-Neuzuordnung (beta.92)
  - **1.8.3 (#1297):** `ablehnungsgrund_aktivieren_setzen` und `ablehnungsgrund_loeschen` gelten auch für Standardgründe (Löschen heißt
    dort Abschalten; `sonstiges` bleibt immer an). `stelle_einordnen` und `stellen_bulk_bewerten` lehnen einen unbekannten oder
    abgeschalteten Grund ab und nennen die eingeschalteten; es wird kein Grund mehr still angelegt oder zu `sonstiges` umgedeutet.
  - **1.8.4 (#1323):** `ablehnungsgruende_wiederherstellen` holt alle Standardgründe zurück: fehlende
    werden angelegt, abgeschaltete eingeschaltet. Ohne `bestaetigung` nur die Vorschau; eigene Gründe bleiben unverändert, und ein
    Grund, der schon in anderer Schreibweise da ist, wird nicht doppelt angelegt. Derselbe Weg steht im Dashboard als Knopf.
- `linkedin_lauf_plan()` / `linkedin_treffer_uebernehmen(...)` (v1.7.42, #919)
  — LinkedIn ueber die Voyager-API im eingeloggten Chrome: Plan mit
  Suchbegriffen und Browser-Skripten, dann die Ernte nach PBP. Ohne
  Volltext keine Anlage; der Lauf weist seinen Trichter aus
- `browser_treffer_uebernehmen(quelle, treffer, dry_run=True, rohtreffer,
  volltexte_gelesen, login_fehlt)` (1.8, #1187) — die Ernte jeder
  Browser-Quelle in einem Zug: StepStone, XING, Indeed, Google Jobs, Heise,
  eigene Quellen. Derselbe Anlageweg wie `stelle_manuell_anlegen`; die
  Vorschau ist die Vorgabe und schreibt nichts; eine Karte ohne Volltext
  wird trotzdem angelegt; eine Bewertung nur mit gelesenem Volltext;
  `aussortieren_grund` sortiert nach dem Lesen aus (Herkunft „von
  Claude“, zurückholbar). Der Lauf steht in der Langzeit-Auswertung, auch
  ohne Anlage
- `blacklist_anwenden`, `blacklist_verwalten`
- `blacklist_wirkung(limit=30, nur_auffaellige=False)` (v1.7.41, #992)
  — was der Filter tatsaechlich wegwirft: protokollierte Blockaden
  mit Titel und Ausloeser, dazu je Eintrag Alter, Gattungsurteil und
  Kollisionen mit den eigenen MUSS-Begriffen. Eine Blacklist, deren
  Wirkung man nicht sieht, kann man nicht ueberpruefen
- `keyword_vorschlaege`, `jobtitel_verwalten`, `jobtitel_vorschlagen`
- `linkedin_browser_search`, `google_jobs_url`

### Analyse & Recherche

- `fit_analyse`, `skill_gap_analyse`, `lebenslauf_bewerten`
- `analyse_plan_erstellen`, `antwort_formulieren`
  - Seit beta.101 (#686) liefert `analyse_plan_erstellen`
    `bewerbungs_zuordnungen` — Vorschlaege, welches Dokument zu welcher
    bestehenden Bewerbung gehoert (Dublettenschutz).
- `firmen_recherche`, `recherche_speichern`
- `branchen_trends`, `gehalt_extrahieren`, `gehalt_marktanalyse`
- **Ein-Schritt-Persistenz (beta.98/#674):** `firmen_recherche`,
  `branchen_trends` und `skill_gap_analyse` nehmen optional eine
  `bewerbung_id` und persistieren das Ergebnis direkt in
  `research_notes` — kein separater Speicher-Aufruf noetig.
- `stilarchiv_speichern`, `stilarchiv_kontext`, `stilarchiv_outcome_setzen`
- `stil_auswertung`, `bewerbung_stil_tracken`

### Auto-Engine & Diagnose

- `pbp_capabilities`, `pbp_diagnose`, `pbp_grenze_melden`
- `scraper_diagnose`
- `extraktion_starten`, `extraktion_anwenden`,
  `extraktion_ergebnis_speichern`, `extraktions_verlauf`
- `erfassung_fortschritt_lesen`, `erfassung_fortschritt_speichern`
- `ersterfassung_starten`

### Mails

- `emails_anzeigen`, `email_verknuepfen`, `email_loeschen`

### Termine & Aufwand

- `meetings_anzeigen`, `meeting_hinzufuegen`, `meeting_bearbeiten`,
  `meeting_loeschen`
- `meeting_aufwand_setzen`, `aufwand_uebersicht`
- `termin_dubletten_bereinigen` — doppelte Termine derselben Bewerbung
  im selben Zeitfenster finden und zusammenfuehren (seit v1.7.11;
  seit v1.7.17 bleiben dabei abweichende Titel als "Alternative
  Bezeichnung" in den Notizen erhalten)
- `phantom_termine_bereinigen` — Termine, die aus zitierten
  Mail-Zeitstempeln entstanden sind (Titel = Mail-Betreff, kein Link,
  keine Notizen). Meldet Gruppen mit Begruendung; geloescht wird nur
  auf ausdrueckliche Anweisung (seit v1.7.18)
- `kosten_erfassen`, `kosten_anzeigen`, `kosten_loeschen`

### Statistik & Vorschau

- `statistiken_abrufen`
- `scoring_vorschau`

### Elwosa (lokale AI Persoenlichkeit)

- `elwosa_lesen` — letzte Nachrichten lesen
- `elwosa_schreiben` — eine Linie posten (Tonfall-validiert)
- `elwosa_pause` — fuer X Minuten ruhig stellen
- `elwosa_tonfall` — Tonfall-Modus aendern
- `elwosa_linie_vorschlagen` — neue Linie zum Pool vorschlagen
- `elwosa_status` — Stimmung + Trigger-State

Mehr Details: [Elwosa](Elwosa).

### Workflow-Starter

- `workflow_starten` — generischer Start mit Workflow-ID
- `ablehnungs_muster` — Aussortier-Muster anwenden

### KI-Steuerung (seit beta.56 / #425)

- `ki_features_lesen` — aktueller Stand aller 8 KI-Feature-Toggles
  (Master + 7 Sub-Toggles)
- `ki_features_setzen(master=..., jobsuche=..., ...)` — partielles
  Update einzelner oder mehrerer Toggles

Beispiel: *„Schalt Coaching ab"* -> `ki_features_setzen(coaching=False)`.
Mehr unter [Lokale KI & KI-Steuerung](Lokale-KI).

- `ablage_ordner(art="", pfad="")` (seit v1.7.59, #973) — wohin PBP
  erzeugte Dokumente legt (`art="ausgabe"`) und woher es das Layout
  nimmt (`art="vorlagen"`). Ohne Argumente zeigt es beide Ordner und
  was daraus folgt; `pfad="-"` setzt zurueck. Ein Pfad, den es nicht
  gibt, wird **abgewiesen und nicht gespeichert** — PBP legt den
  Ordner auch nicht selbst an, damit ein Tippfehler nicht still zum
  neuen Ablageort wird. Details: [Tab-Einstellungen](Tab-Einstellungen).

- `ollama_autostart(aktion="anzeigen"|"an"|"aus")` (seit v1.7.58, #1001) —
  soll Ollama beim Start von PBP mit hochfahren? **Vorgabe AUS.** Die
  Antwort nennt nicht nur den gespeicherten Wert, sondern die WIRKUNG:
  steht die lokale KI auf `off` oder `paused`, greift der Autostart nicht,
  und genau das sagt das Werkzeug — eine Einstellung, die stillschweigend
  nichts tut, waere schlimmer als gar keine. PBP installiert Ollama nicht.
- `ollama_beenden(aktion, wert, bestaetigt)` (seit v1.7.130, #1086) —
  `anzeigen`, `jetzt` (nur mit `bestaetigt=True`), `beim_pbp_ende` mit
  `wert` = `aus` / `gestartet` / `immer` (`immer` nur mit Bestaetigung),
  `verknuepfung` legt "Ollama beenden" auf den Desktop.

- `ollama_kontext(aktion="anzeigen"|"setzen"|"zuruecksetzen", wert)` (seit
  v1.7.90, #787) — das **Kontextfenster** der lokalen KI in Tokens,
  Vorgabe 8.192, erlaubt 2.048 bis 131.072. Ohne festen Wert schnitt
  Ollama laengere Prompts still ab. Passt ein Prompt nicht, schickt PBP
  ihn nicht ab bzw. verwirft die Antwort und nennt den Grund. Ein
  ungueltiger Wert wird abgewiesen; die Antwort nennt, wie ein groesseres
  Fenster weniger Speicher braucht. Details: [Lokale-KI](Lokale-KI).

### Diagnose & Telemetrie (seit beta.60 / #636)

- `pbp_diagnose` — Gesundheitscheck Profil/Suchkriterien/Stellen
- `pbp_mcp_diagnose(limit, nur_langsame, threshold_sec)` — letzte
  MCP-Tool-Calls + Dauer + Status + PID. Hilft bei Timeout-/Hang-
  Diagnose: wenn ein Tool in Claude Desktop in einen Timeout laeuft,
  hier nachsehen ob der Server den Call ueberhaupt empfangen hat und
  wie lange er gebraucht hat. Slow-Calls (>= 5s) werden zusaetzlich
  als WARNING ins Server-Log geschrieben.
- `pbp_grenze_melden` — Edge-Case-Reporter wenn Claude ein nicht-
  existierendes Tool braucht
- `telemetrie_status` / `telemetrie_setzen` (beta.93) — Telemetrie-
  Opt-in lesen und schalten, direkt aus dem Chat

### Automatik im Hintergrund (beta.94)

- `automatik_status` — zeigt den Stand des Automatik-Schedulers
  (welche Hintergrund-Jobs laufen, mit welchem Intervall)
- `automatik_setzen` — Automatik-Einstellungen aendern

Konfigurierbar auch im Dashboard unter [Tab-Einstellungen](Tab-Einstellungen).

### Bewerbungs-Datums-Editing (seit beta.60 / #631)

- `bewerbung_event_datum_setzen(event_id, neues_datum, bewerbung_id)`
  — Korrigiert das Datum eines Status-Wechsel-Events nachtraeglich
  (z.B. „abgelehnt am 15.04." statt „abgelehnt am heute"). Akzeptiert
  YYYY-MM-DD, DD.MM.YYYY und ISO-Timestamps.

### Doku-Verarbeitung (seit beta.58 / #634)

Neuer Sammel-Prompt **`/dokumente_verarbeiten`** der klassifiziert
und routet:
- A) Profil-relevant (CV/Zeugnis) -> Profil-Erweiterung
- B) Mail-Korrespondenz (Absage/Einladung) -> Status-Update +
  Verknuepfung
- C) Bewerbungs-Anhang (firmen-spezifisches Anschreiben) -> verknuepfen
- D) Termin-Bestaetigung -> Termin anlegen

`/profil_erweiterung` bleibt fuer reine Profil-Power-User. Mehr unter
[Profil aus Dokumenten](Profil-aus-Dokumenten).

## Ablehnungs-Muster und Bulk-Ops (#514 Anti-DB-Bypass)

Claude darf NICHT direkt in die SQLite schreiben. Alle Mutationen
laufen ueber MCP-Tools, damit Lifecycle (Audit, dismiss_counts,
Lerneffekt, Statistik) konsistent durchlaeuft.

`pbp_capabilities` und `pbp_grenze_melden` decken Edge-Cases ab —
wenn Claude eine Operation ausfuehren will fuer die es kein Tool gibt,
meldet es das ueber `pbp_grenze_melden` zurueck und wir ergaenzen das
Tool. Seit v1.7.131 (H26) werden Titel und Text dabei **vor** dem Bau
des GitHub-Links durch denselben Anonymisierer geschickt wie
`issue_text_pruefen(anonymisieren=True)`; die Antwort nennt unter
`anonymisiert`, was ersetzt wurde, und unter `zur_entscheidung`, was
ein Mensch ansehen sollte.

## Loeschen in zwei Schritten (v1.7.131, H27)

Alles Destruktive folgt einem Muster: **ohne Bestaetigung kommt eine
Vorschau mit Zahlen, erst der zweite Aufruf wirkt.** Die Einordnung
steht an einer Stelle (`services/werkzeug_schutz.py`):

| Klasse | Bedeutung | Beispiele |
|---|---|---|
| zweistufig | Vorschau als Vorgabe; `bestaetigung=True` (bei aelteren Werkzeugen `dry_run=False` bzw. `anwenden=True`) wirkt | `profil_loeschen`, `bewerbung_loeschen`, `interview_reflexion_loeschen`, `ablehnungsgrund_loeschen`, `stellen_bulk_bewerten`, `daten_bereiche_leeren` |
| klein, sofort | ein einzelnes kleines Objekt | `kosten_loeschen`, `kontakt_entknuepfen`, `stelle_analyse_loeschen` |
| umkehrbar | aendert einen Zustand, der sich zurueckholen laesst | `stelle_bewerten`, `stellen_auto_aussortieren`, `todo_hinfaellig`, `dokument_archivieren` |

`profil_loeschen` fragte bis v1.7.130 nur beim **einzigen** Profil nach;
ein Zweitprofil wurde sofort geloescht. Jetzt zeigt es fuer jedes
Profil zuerst Zeilen je Bereich und Dateien.

Dazu tragen die Werkzeuge die MCP-Kennzeichen `readOnlyHint` (nur
lesend, z. B. alle `..._anzeigen`) und `destructiveHint` (loescht).
Ein Test haelt jedes Werkzeug, dessen Name nach Loeschen oder
Massenaenderung klingt, gegen die drei Listen.

**Seit v1.7.147 (#1145) entscheidet nicht mehr der Name, sondern der
Quelltext.** Drei Werkzeuge löschten, obwohl ihr Name es nicht sagte
(`bewerbung_zu_anfrage_konvertieren`, `profil_bearbeiten`,
`scoring_konfigurieren('reset')`), und standen deshalb in keiner Liste.
Jetzt liest ein zweiter Test den Quelltext aller Werkzeuge: Jedes, das
`db.delete_*`, `remove_*`, `clear_*`, `reset_*` oder ein rohes
`DELETE FROM` aufruft, braucht einen Eintrag in einer der drei Listen. Bei
Werkzeugen mit mehreren Aktionen (`profil_bearbeiten`,
`scoring_konfigurieren`) gilt die Vorschau nur für die löschenden
Aktionen. `jobtitel_verwalten` hat die Vorgabe `anzeigen` (vorher
`loeschen`).

## Werkzeugkatalog und Expertenmodus (v1.7.135, H21)

Jedes Werkzeug trägt genau einen Tag:

| Tag | Bedeutung | sichtbar |
|---|---|---|
| alltag | Stellen, Bewerbungen, Profil, Dokumente, Termine | immer |
| einstellung | Suchkriterien, Schwellen, Quellen, Schalter | immer |
| wartung | einmalige Reparaturen und Nachziehläufe (z. B. `stellen_urls_heilen`, `skills_bereinigen`) | nur im Expertenmodus |
| entwickler | Diagnose von PBP selbst (`pbp_mcp_diagnose`, `extraktions_verlauf`) | nur im Expertenmodus |

Den **Expertenmodus** schaltest du unter Einstellungen › System oder
mit `expertenmodus_setzen(an=True)` ein; Vorgabe ist aus.
`pbp_capabilities(kategorie='wartung')` nennt die ausgeblendeten
Werkzeuge. Eine Antwort, die auf ein ausgeblendetes Werkzeug verweist,
sagt dazu, dass es den Expertenmodus braucht.

Die Beschreibung, die Claude beim Auswählen liest, hat höchstens 600
Zeichen und nennt Zweck und Einsatz — ohne Issue-Nummern und
Versionsgeschichte. Die Parameter sind im Eingabeschema erklärt.

## Echte Umlaute für Claude (v1.7.139, H33)

Werkzeugbeschreibungen, Antworten, Prompts und die Anleitung, die PBP Claude
beim Start mitgibt, stehen mit echten Umlauten. In Umschrift bleiben die
Werte, die Claude zurückschickt: Werkzeug- und Parameternamen, Statuswerte
(`zurueckgezogen`, `zweitgespraech`), Aktionen (`loeschen`, `hinzufuegen`),
Gehaltsarten (`jaehrlich`) und alles in Anführungszeichen. Die Prüfung in der
CI (`scripts/ui_texte_pruefen.py`) rechnet diese Werte aus dem Code und meldet
jede andere Umschrift.

## Neue Namen (v1.7.135, H29)

| alter Name | neuer Name | warum |
|---|---|---|
| `stelle_bewerten` | `stelle_einordnen` | es sortiert aus oder behält, es bewertet nicht |
| `stelle_analyse_speichern` | `stelle_urteil_speichern` | es speichert eine gelesene Bewertung |
| `jobtitel_vorschlagen` | `jobtitel_speichern` | es speichert Titel |

Die alten Namen leiten einen Release lang weiter. Außerdem:
`bewerbung_bearbeiten(notes=...)` hängt eine Notiz an (ersetzen nur mit
`notizen_ersetzen=True`), und `neues_profil_erstellen` legt ein zweites
Profil erst nach `bestaetigung=True` an.

`bewerbung_bearbeiten(bewerbung_id, ablehnungsgrund=...)` trägt ab 1.8.0 den Absagegrund einer **schon abgelehnten** Bewerbung nach
(#1200 A3) — dieses Feld liest „Aus Absagen lernen“; an einer offenen Bewerbung weist das Werkzeug den Grund ab und nennt
`bewerbung_status_aendern`.

## Links ins Dashboard (v1.7.135, H31)

`stellen_anzeigen`, `bewerbungen_anzeigen`, `bewerbung_details`,
`firma_kontext` und `aufgaben_uebersicht` tragen ein Feld
`dashboard_link`, etwa `http://localhost:8200/#bewerbungen/<id>`. Der
Link öffnet im Dashboard direkt die Timeline der Bewerbung bzw. springt
zur Stelle; der Port folgt `BA_DASHBOARD_PORT`.

## Keine Sackgassen (v1.7.135, H32)

`jobsuche_status()` ohne Kennung zeigt die laufende oder letzte Suche.
`profil_status()` nennt `naechster_schritt` aus derselben Lage wie das
Dashboard (Profil, Suchbegriffe, Jobbörsen, Suche, Stellen,
Nachfassungen). Ohne Profil antwortet jedes Werkzeug gleich und führt zur
Ersterfassung.

## KI-Sperre (v1.7.135, H25)

Die Schalter unter Einstellungen › Claude (Cloud) sperren Bereiche, in
denen Inhalte an Claude gehen. Welches Werkzeug zu welchem Bereich
gehört, steht an einer Stelle; ein gesperrtes Werkzeug antwortet mit
`ki_blockiert`, nennt den Schalter und, wo es eine gibt, eine
Alternative ohne KI. Die Sperre gilt auch für `extraktion_starten` und
für Abläufe über `workflow_starten`.

## Wiederholung legt nichts doppelt an (v1.7.148, #1148)

`position_hinzufuegen`, `ausbildung_hinzufuegen`, `projekt_hinzufuegen`,
`skill_hinzufuegen`, `todo_anlegen`, `kontakt_anlegen`, `kosten_erfassen` und
die Sammelform von `profil_bearbeiten` (`hinzufuegen_bulk`) antworten
`status: bereits_vorhanden` mit der vorhandenen Kennung, wenn es dieselbe
Sache schon gibt:

| Werkzeug | gleich ist … |
|---|---|
| Position | Firma, Titel und Beginn (Monat) |
| Ausbildung | Einrichtung, Abschluss, Fachrichtung (und Beginnjahr, wenn beide eines nennen) |
| Projekt | der Name in derselben Position |
| Skill | der Name (Groß-/Kleinschreibung egal); bleibt unverändert, die Antwort nennt die vorhandenen Werte |
| Aufgabe | Titel, Bewerbung und Fälligkeit — nur eine noch offene |
| Kontakt | Name, und E-Mail oder Firma stimmen überein (oder fehlen auf beiden Seiten) |
| Kosten | alle Angaben, innerhalb von zehn Minuten (eine Wiederholung); eine erfundene Bewerbungs-ID wird abgewiesen |

Die Skill-IDs stehen jetzt in `profil_zusammenfassung` (in eckigen Klammern
und als Liste `skills_liste`), damit `profil_bearbeiten(bereich='skill', …)`
aufrufbar ist. `kontakt_loeschen` und `meeting_loeschen` zeigen ohne
Bestätigung, WEN beziehungsweise WELCHEN Termin es trifft und was daran
hängt. `gehalt_marktanalyse` und `firmen_recherche` zählen nur belegte
Gehälter. `suchprofil_lesen` legt nichts an. `stellen_anzeigen` korrigiert
Seitenwerte unter 1 und sagt es (`eingabe_korrigiert`).

Nach einer Zeitüberschreitung (60 Sekunden) antwortet PBP mit einer
deutschen Fehlermeldung statt mit „Output validation error“; derselbe
Aufruf wird nicht noch einmal gestartet, solange die erste Rechnung läuft.

## Nur Abgeschlossenes ist nicht „nichts“ (v1.7.131, D49)

`bewerbungen_anzeigen()` blendet Absagen, Rueckzuege und abgelaufene
Bewerbungen aus. Stehen nur solche im Bestand, lautet die Antwort
„Keine laufenden Bewerbungen — N abgeschlossene“ mit dem Weg
`bewerbungen_anzeigen(archiv=True)` und einem naechsten Schritt
(Absagen auswerten, neue Stellen) — nicht mehr „Noch keine Bewerbungen
erfasst“.

## Mit Claude

> *„Welche Tools hast du?"*
> *„pbp_capabilities"*
> *„Verwende stelle_einordnen fuer S-0042"*

## Neu in v1.7.7

- `firma_kontext(firmenname)` (#753) — dokumentierter Stand zu einer
  Firma in einem Call: Bewerbungen (Status, Datum, Termine), aktive
  Stellen, Aussortierungen mit Gruenden. Pflicht-Lookup bevor ein
  Firmen-Status behauptet wird — Gruende gelten je Stelle (#757).
  **Seit v1.7.130 (#1080)** findet es die Firma in jeder Rolle —
  Vermittler, Endkunde hinter einem Vermittler, frueherer/aktueller
  Arbeitgeber, Projektkunde, Kontakt, Anfrage, Korrespondenz, Recherche,
  Blacklist — jeweils als Verweis (`bereich`, `oeffnen`) statt Volltext,
  und warnt zuerst vor einer Doppelvorstellung.
- `firmen_bestand_pruefen()` (#1080, v1.7.130) — nur lesend: Firmennamen
  in mehreren Schreibweisen und Vermittler-Bewerbungen, deren Endkunde
  nur in den Notizen steht.
- `dokument_text_setzen(dokument_id, text, quelle)` (#750) —
  OCR-/Extraktions-Text mit Provenienz-Pflicht nachtragen, ohne
  Direkt-SQL (Anti-DB-Bypass #514).
- `dokument_lesen(dokument_id, ab_zeichen=0)` (#1083, v1.7.127) — Text
  eines Dokuments seitenweise lesen (8.000 Zeichen je Seite, die Antwort
  nennt `weiter_ab_zeichen`), z.B. eine verknuepfte Absagemail.
  `bewerbung_details` zeigt bei Absagen und Recruiter-Mails den
  Textanfang; die Repost-Warnung zitiert den dokumentierten Grund.
- `stellen_anzeigen(ohne_schwelle=True)` (#1082, v1.7.127) — alle
  aktiven Stellen, die unter der Score-Schwelle mit `unter_schwelle`.

## Neu in v1.8.0-beta.0

- `komponenten_status()` (#751) — alle optionalen Komponenten + Zustand
  (installiert von PBP / extern gefunden / nicht installiert), Ollama
  wird mit-angezeigt.
- `komponente_installieren(name, bestaetigt=False)` (#751) — ohne
  `bestaetigt` kommt NUR das Angebot (Groesse, Quelle, Lizenz); Install
  erst nach ausdruecklicher User-Zustimmung, laeuft im Hintergrund.
- `komponente_pfad_setzen(name, pfad)` (#751) — extern installierte
  Programme registrieren (Offline-Weg).
- `dokument_ocr_ausfuehren(dokument_id, max_seiten=15)` (#750 E19) —
  OCR fuer bereits hochgeladene Scan-PDFs, speichert mit
  Provenienz-Header.

## Neu in v1.8.0-beta.2

- `quelle_handoff(quelle, keyword, ort)` / `quellen_langzeit_auswertung(tage)`
  (#735 B25, beta.5) — Browser-Recherche fuer blockierte Quellen +
  Zeitachsen-Auswertung der Lauf-Historie.
- `custom_quelle_hinzufuegen/anzeigen/loeschen` (#627 B16, beta.5) —
  eigene Karriereseiten als Handoff-Quellen mit Health-Ping.
- `newsletter_quelle_markieren(dokument_id)` / `newsletter_verarbeiten(dokument_id)`
  (#525 J5, beta.4) — Job-Newsletter als Quelle lernen bzw. Stellen
  daraus in den Pool uebernehmen (KI-frei, Ollama nur Fallback).
- `termine_ics_exportieren()` (#481 J4.1, beta.3) — alle geplanten
  Termine als RFC-5545-feste .ics-Datei in den Export-Ordner.
- `plugins_anzeigen()` (#504 J1) — gekoppelte Plugins mit Capabilities
  und letztem Ingest; Kopplung/Widerruf bewusst nur in der UI
  (Einstellungen → Erweiterungen). Details: [Plugins](Plugins).


### `schnellzugriff_setzen` (v1.7.33, #979)

Welche Prompt-Karten auf dem Dashboard unter „Mit Claude" stehen.

```
schnellzugriff_setzen()                             # Katalog + aktuelle Auswahl anzeigen
schnellzugriff_setzen(prompts='faq,willkommen')     # Auswahl setzen
schnellzugriff_setzen(prompts='standard')           # Voreinstellung wiederherstellen
```

Ohne Argument liefert das Tool den ganzen Katalog mit Kennung, Titel,
Kategorie und einem Haken, was gerade angezeigt wird — damit die
Auswahl nicht geraten werden muss.

Kennungen, die es im Katalog nicht gibt, werden **gemeldet** und nicht
uebernommen. Eine erfundene Kennung waere sonst eine Karte, die auf dem
Dashboard einfach fehlt, ohne dass irgendwo steht warum.

Eine leere Auswahl faellt auf die Voreinstellung zurueck — ein leerer
Schnellzugriff waere eine Sackgasse.

Die Auswahl liegt in `profile_settings` und ueberlebt Neustart und
Update. Dasselbe laesst sich im Dashboard ueber „Auswaehlen" erledigen;
beide Wege schreiben denselben Schluessel.

## Saetze aus dem Dashboard (v1.7.121, #1062)

Die Hinweise im Dashboard enden mit einem Satz, den du Claude sagen kannst,
etwa **"PBP: Suchbegriffe mit meinem Profil abgleichen"**. Jeder Satz
beginnt mit "PBP:" und nennt das Werkzeug beim Namen — damit trifft Claude
es auch in einer neuen Sitzung, in der der Hinweis nicht zu sehen ist.
`pbp_capabilities()` liefert die vollstaendige Liste unter
`dashboard_saetze` (Satz, Werkzeug, Hinweis).

## Weitere Werkzeuge (Nachtrag Stand v1.7.147)

Diese Werkzeuge standen auf dieser Seite noch nicht. Sie gehören zum Alltag
oder erklären, was PBP tut; die Reparatur- und Entwicklerwerkzeuge bleiben im
Expertenmodus.

### Bewerbungen, Aufgaben und Nachfassen

- `bewerbung_stellen_anzeigen` — alle Stellen, die mit einer Bewerbung
  verknüpft sind; `bewerbung_stelle_entknuepfen` löst eine Verknüpfung (beide
  Seiten bleiben).
- `position_aus_bewerbung_uebernehmen` — macht aus einer angenommenen
  Bewerbung eine neue Station im Profil (Titel und Firma, Startdatum
  wählbar).
- `dokumente_ohne_bewerbung` — Dokumente, die vermutlich zu einer Bewerbung
  gehören, aber an keiner hängen (Mail-Thread, Firmenname im Dateinamen,
  Dokumenttyp); verknüpft wird erst nach deiner Bestätigung.
- `follow_up_bearbeiten` — ändert den Text einer Nachfassung (an wen, worauf
  bezogen, über welchen Kanal).
- `todo_bearbeiten` — ändert nur die übergebenen Felder einer Aufgabe;
  `todo_details` zeigt die Aufgabe samt Bewerbung, Terminen, Kontakten und
  Dokumenten in einem Aufruf.

### Interview-Reflexion

- `interview_reflexion_speichern` — legt statt Freitext einen strukturierten
  Fragebogen ab (was lief gut, was schlecht, was war überraschend, Gefühl,
  nächste Schritte); alle Felder sind optional.
- `interview_reflexion_lesen` (alle Reflexionen einer Bewerbung, neueste
  zuerst), `interview_reflexionen_anzeigen` (die letzten, für die nächste
  Vorbereitung) und `interview_lehren_auswerten` (Querauswertung über alle
  Reflexionen).

### Stellen, Punkte und Quellen

- `aussortier_protokoll` — was wurde wann und von wem aussortiert.
- `gehalt_setzen` — setzt oder löscht die Gehaltsangabe einer Stelle von
  Hand (die Automatik liest denselben Text sonst beim nächsten Mal wieder
  gleich).
- `muss_tor_setzen` — ohne Pflichttreffer verwerfen oder weit unten zeigen
  (siehe [Scoring](Scoring)); `umgang_mit_unbekannt_setzen` — wie PBP mit
  ungeprüften Angaben umgeht.
- `schwelle_stufe_setzen` — die Score-Schwelle als benannte Stufe;
  `score_verteilung_anzeigen` zeigt, wie die Punkte im Bestand verteilt sind.
- `quellen_health_check` — prüft pro Quelle mit einer Minimalanfrage, ob die
  Schnittstelle erreichbar ist.

### Profil

- `profil_einordnung` — wie PBP dein Profil einordnet (Feld, Niveau, Form);
  daraus folgt, welche Quellen empfohlen werden.
- `profil_suchbegriffe_abgleichen` — gleicht die Suchbegriffe gegen das
  Profil ab; `profil_notizen_aufraeumen` verschiebt Profilnotizen mit
  Bewerbungsbezug an die Bewerbung.
- `fachprofil_exportieren` — Fachprofil mit den Projekten als eigener
  Abschnitt, nach Stellen-Relevanz sortiert (anders als der Lebenslauf mit
  Projekten unter den Stationen).
- `skill_zeitraum_loeschen` — löscht einen einzelnen Zeitraum einer
  Kompetenz.

### Kontakte und Referenzen

- `kontakt_kategorien_auflisten`, `kontakt_kategorie_bearbeiten`,
  `kontakt_kategorie_loeschen` — die Kategorien samt Farben (nur unbenutzte
  lassen sich löschen).
- `kontakte_aus_bewerbungen_extrahieren` — holt Kontakte aus Verlaufsnotizen
  und verknüpften Dokumenten, nicht nur aus den Stammdaten der Bewerbungen.
- `referenz_markieren`, `referenz_bearbeiten`, `referenz_entfernen`,
  `referenzen_anzeigen` und `referenzliste_exportieren` (DOCX oder PDF).

### Dokumente

- `dokument_typen_anzeigen` — alle bekannten Dokumenttypen mit dem
  Vorschlag, was damit zu tun ist.
- `dokument_typ_setzen` — stellt den Typ **eines** Dokuments von Hand um
  (#1162); nur die Einordnung wechselt, die Verknüpfung bleibt.
- `dokument_regeln_pruefen` — prüft ein erzeugtes Dokument gegen die
  Versandregeln.

### Hinweise und Diagnose

- `onboarding_hints_anzeigen` und `onboarding_hint_dismiss` — die Hinweise
  für noch ungenutzte Funktionen und das dauerhafte Wegklicken.
- `diagnose_befund_abweisen` — weist einen Vollständigkeits-Befund
  dauerhaft ab, damit er nicht mehr wiederkehrt.
- `daten_bereiche_anzeigen` — zeigt, was in welchem Datenbereich steht,
  ohne etwas zu ändern (die Vorschau vor dem Leeren eines Bereichs).

<!-- inventar:start (aus dem Programm erzeugt, nicht von Hand aendern: scripts/werkzeug_inventar.py --wiki-ergaenzen) -->

## Weitere Werkzeuge (Inventar, aus dem Programm erzeugt)

Das Programm hat zur Laufzeit **284** Werkzeuge in 16 Modulen. Hier stehen die, die oben nicht einzeln erklaert sind, mit dem ersten Satz ihrer Beschreibung.

### analyse (10)

| Werkzeug | Wofuer |
|---|---|
| `erkenntnis_bestaetigen` | Kuratiert eine Erkenntnis: bestaetigen oder widersprechen. |
| `erkenntnisse_ableiten` | Leitet Erkenntnisse aus dem eigenen Bewerbungsverhalten ab. |
| `erkenntnisse_anzeigen` | Zeigt die abgeleiteten Erkenntnisse mit Evidenz und Status. |
| `expertenmodus_setzen` | Blendet Wartungs- und Entwicklerwerkzeuge ein oder aus. |
| `issue_text_pruefen` | PFLICHT vor jedem GitHub-Text: prüft gegen den eigenen Bestand. |
| `ki_features_setzen` | Aktualisiert KI-Feature-Toggles. |
| `ki_lernstand` | Zeigt, wie oft die lokale KI mit ihrer Bewertung richtig lag (Quote, Verlauf, häufigste Fehler, größte Abweichungen). |
| `ollama_autostart` | Soll Ollama automatisch mit PBP starten? |
| `ollama_beenden` | Ollama beenden — jetzt, beim Beenden von PBP oder per Desktop-Link. |
| `ollama_kontext` | Wie gross ist das Kontextfenster der lokalen KI? |

### bewerbungen (4)

| Werkzeug | Wofuer |
|---|---|
| `bewerbung_notiz_drift` | Wo laufen Notizfeld und Timeline auseinander? |
| `bewerbung_notizen_zusammenfuehren` | Führt abweichende Notiz-Fassungen zusammen. |
| `firmen_bestand_pruefen` | Wo Firmennamen im Bestand auseinanderlaufen — nur lesend. |
| `recherche_notizen_zusammenfuehren` | Bringt den Altbestand der Firmen-Recherche an einen Ort. |

### dokumente (7)

| Werkzeug | Wofuer |
|---|---|
| `dokument_lesen` | Liest den Text eines Dokuments — z.B. |
| `dokument_ocr_ausfuehren` | Führt OCR für ein gescanntes PDF aus. |
| `dokument_text_setzen` | Setzt den extrahierten Text eines Dokuments nachträglich. |
| `dokument_typen_nachziehen` | Klassifiziert Dokumente mit Altlast-Typ neu. |
| `dokumente_text_nachziehen` | Liest gespeicherte Dokumente erneut aus — nach einem besseren Leser. |
| `newsletter_quelle_markieren` | Markiert eine Mail EINMAL als Job-Newsletter-Quelle. |
| `newsletter_verarbeiten` | Extrahiert Stellen aus einer Newsletter-Mail in den Pool. |

### elwosa (2)

| Werkzeug | Wofuer |
|---|---|
| `elwosa_fragen` | Stellt der lokalen Elwosa-KI eine Frage — Claude ist der Vermittler. |
| `elwosa_prompt_kopieren` | Zeigt den vollständigen Prompt, den Elwosa bekäme — OHNE ihn auszuführen. |

### export_tools (2)

| Werkzeug | Wofuer |
|---|---|
| `ablage_ordner` | Wohin PBP schreibt und woher es die Vorlage nimmt. |
| `termine_ics_exportieren` | Exportiert alle geplanten Bewerbungstermine als .ics-Kalenderdatei. |

### firmen_stamm (2)

| Werkzeug | Wofuer |
|---|---|
| `firmen_stamm_anzeigen` | Zeigt den Firmen-Stammsatz: Schreibweisen, Mutterfirma, Tochterfirmen. |
| `firmen_stamm_bearbeiten` | Legt Firmen an und pflegt Schreibweisen, Mutterfirma, Notizen und Kontakte. |

### jobs (23)

| Werkzeug | Wofuer |
|---|---|
| `ats_firmen_verwalten` | Welche Firmen fragen Personio und Greenhouse ab? |
| `automatik_uebertragungen_pruefen` | Findet Stellen, die über ein FREMDES Titel-Muster aussortiert wurden. |
| `beschreibungen_nachladen_bestand` | Lädt fehlende oder abgeschnittene Anzeigentexte nach. |
| `bewerbungs_stellen_abgleichen` | Gleicht `applications.job_hash` und `application_jobs` ab. |
| `browser_treffer_uebernehmen` | Übernimmt die Ernte eines Browserlaufs (StepStone, XING, Indeed, Google Jobs, Heise, eigene Quellen) in einem Zug nach PBP, mit denselben Prüfungen… |
| `custom_quelle_hinzufuegen` | Eigene Karriereseiten-URL als Handoff-Quelle anlegen. |
| `custom_quelle_loeschen` | Entfernt eine Custom-Quelle. |
| `custom_quellen_anzeigen` | Zeigt eigene Karriereseiten-Quellen inkl. |
| `gehaelter_neu_auswerten` | Wertet gespeicherte Gehälter mit der heutigen Erkennung neu aus. |
| `kalibrierung_backtest` | Backtest der Suchkriterien gegen die eigene Bewerbungshistorie. |
| `linkedin_lauf_plan` | Der erprobte LinkedIn-Weg als ausführbarer Plan. |
| `linkedin_treffer_uebernehmen` | Übernimmt die geernteten LinkedIn-Stellen nach PBP. |
| `quelle_handoff` | Browser-Handoff für blockierte/SPA-tote Quellen. |
| `quellen_aus_urls_korrigieren` | Korrigiert source='manuell' anhand der job-URL. |
| `quellen_langzeit_auswertung` | Langzeit-Auswertung der Job-Quellen. |
| `stelle_reaktivieren` | Reaktiviert eine zuvor aussortierte Stelle. |
| `stelle_wiedergaenger_pruefen` | Prüft ob eine Stelle ein "Wiedergaenger" ist. |
| `stellen_dubletten_pruefen` | Findet Stellen, die mehrfach im Bestand liegen. |
| `stellen_hinweise_verwalten` | Hinweise aus Google-Benachrichtigungen: Treffer, die noch KEINE Stelle sind. |
| `stellen_merkmale_nachziehen` | Trägt Anstellungsform und Umfang im Altbestand nach. |
| `stellen_qualitaet_pruefen` | Prüft URL-Health + Beschreibungs-Vollständigkeit aktiver Stellen. |
| `suchperformance_auswerten` | Welche Quelle führt tatsächlich zu Bewerbungen? |
| `verwaiste_stellenrefs_bereinigen` | Findet/bereinigt verwaiste job_hash-Refs in Bewerbungen. |

### komponenten (4)

| Werkzeug | Wofuer |
|---|---|
| `komponente_installieren` | Installiert eine optionale Komponente — NUR mit User-Zustimmung. |
| `komponente_pfad_setzen` | Registriert eine extern installierte Komponente per Pfad. |
| `komponenten_status` | Zeigt alle optionalen Komponenten und ihren Zustand. |
| `plugins_anzeigen` | Zeigt gekoppelte Plugins und die Ingest-API v1. |

### kontakte (2)

| Werkzeug | Wofuer |
|---|---|
| `kontakt_historie` | Historie zu einer Person: wer hat schon mal angefragt, wie lief es? |
| `vermittler_historie` | Aggregierte Historie eines Vermittlers/Personaldienstleisters. |

### mail_quelle (1)

| Werkzeug | Wofuer |
|---|---|
| `mail_quelle_einstellen` | Schaltet den Ordner-Scan ein oder aus und verwaltet die Liste der freigegebenen Mail-Ordner. |

### profil (2)

| Werkzeug | Wofuer |
|---|---|
| `positionen_anzeigen` | Berufserfahrung und Ausbildung im VOLLTEXT — mit ihren IDs. |
| `profil_erstellen` | Legt das Profil an oder ergänzt es (Name, Kontakt, Kurzprofil, Praeferenzen). |

### speicher (1)

| Werkzeug | Wofuer |
|---|---|
| `speicher_bereinigen` | Bereinigt einen Ort aus `speicher_anzeigen` in zwei Schritten: erst Vorschau, dann Bestätigung. |

### suche (1)

| Werkzeug | Wofuer |
|---|---|
| `blacklist_wirkung` | Was wirft deine Blacklist gerade weg — und ist das noch richtig? |

### tasks (3)

| Werkzeug | Wofuer |
|---|---|
| `todo_erledigen` | Markiert einen Todo als erledigt. |
| `todo_reaktivieren` | Setzt einen erledigten/hinfälligen Todo wieder auf offen. |
| `todos_anzeigen` | Listet Todos. |

### update (2)

| Werkzeug | Wofuer |
|---|---|
| `update_jetzt_installieren` | Installiert die neue Version von PBP jetzt. |
| `update_zurueckschalten` | Lässt PBP beim nächsten Start auf eine andere, noch installierte Version laufen. |

<!-- inventar:ende -->
