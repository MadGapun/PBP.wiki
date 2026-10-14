# Kontakte

![Kontakte](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/04c_kontakte.png?v=175)

Zentrale Verwaltung aller Personen rund um deine Bewerbungen — Recruiter,
Hiring Manager, Inhouse-Empfehler, HR. Mit Rollen, farbigen Kategorien und
Verknuepfung zu Bewerbungen, Stellen und Terminen (#563, #606, #607).

## Firmen (ab 1.8.0, #1080)

Der Reiter **Firmen** zeigt zu jeder Firma **alles, was PBP weiß**, als eine Zeitleiste — Bewerbungen (auch als Vermittler und als Endkunde),
Stellen, Kontakte, früherer Arbeitgeber, Dokumente, Recherchen, Blacklist. Ein **Firmen-Eintrag** fasst Schreibweisen zusammen („Alt AG“ heißt
heute „Neu GmbH“) und kennt die Mutterfirma. Ein Kontakt kann mehreren Firmen angehören, **aktuell und früher**, mit Rolle und Zeitraum. Der
Firmenname führt in Stellen, Bewerbungen und im Kontakt-Dialog mit einem Klick dorthin. Alles Weitere: [Firmen](Firmen).

## Kategorien und Übernahme (v1.7.140, #1109, #1110)

- Eine Kategorie umbenennen behält ihren Schlüssel und damit ihre
  Kontakte.
- Die Übernahme von Kontakten aus Bewerbungen legt keine Dubletten an,
  und ein abgelehnter Vorschlag kommt nicht wieder.

## Kontakt-Card

Pro Kontakt siehst du:

- Name + Position + Firma
- Farbige **Kategorie-/Rollen-Badges** (z.B. Recruiter, Hiring Manager, HR)
- E-Mail, Telefon, LinkedIn
- Verknuepfte Bewerbungen / Stellen
- Notizen

## Kategorien (farbcodiert, #607)

Kontakte lassen sich in selbst definierte, farbige Kategorien einsortieren
(z.B. „Recruiter", „Personal", „Fachbereich"). Verwaltung ueber
**Kategorien verwalten**: anlegen, umbenennen, Farbe setzen, loeschen.

Per MCP: `kontakt_kategorie_anlegen`, `kontakt_kategorie_bearbeiten`,
`kontakt_kategorie_loeschen`, `kontakt_kategorien_auflisten`.

## Verknuepfung mit Bewerbungen

Ein Kontakt kann mit einer oder mehreren Bewerbungen verknuepft werden — so
siehst du an der Bewerbung sofort die Ansprechpartner und am Kontakt die
zugehoerigen Prozesse. Per MCP: `kontakt_verknuepfen`, `kontakt_entknuepfen`,
`kontakte_zu_bewerbung`.

**Ein Klick hin und zurück (ab 1.8, #1171):** In der Timeline einer
Bewerbung öffnet der Name unter „Beteiligte Personen“ die Karte der
Person. Dort steht oben „Verknüpft mit“ — zum Beispiel „Bewerbung: Titel
bei Firma“ —, und ein Klick führt zurück in die Timeline. Im Reiter
**Firmen** öffnen „Stelle öffnen“ und „Kontakt öffnen“ die Stelle bzw. die
Person selbst, nicht nur die Liste.

## Wann ein Kontakt entsteht (v1.7.67, #1011)

**Sobald mit einer Stelle mehr geschieht als eine Analyse, entsteht der
zugehoerige Kontakt von selbst.** Ab diesem Moment gibt es eine
Historie, und eine Historie braucht jemanden, an dem sie haengt.

Das gilt fuer die Stellen-Anlage, die Bewerbung, die Sammeluebernahme
aus einem Suchlauf und die Uebernahme aus Korrespondenz. Der
Ansprechpartner einer Bewerbung war bis dahin blosser Freitext — ein
Name, den keine Auswertung kennt und den kein Kontakt-Werkzeug findet.

**Die Abgrenzung ist die eigentliche Regel:** Sichten, analysieren,
vergleichen und aussortieren erzeugen weiterhin **nichts**. Ein
Ansprechpartner aus einer Anzeige, mit dem nie gesprochen wurde, ist
eine Karteikarte; einer, mit dem ein Austausch lief, ist eine Historie.

### Wiedererkennung

Ohne sie waere die Liste in wenigen Tagen unbrauchbar. Erkannt wird

1. ueber die **E-Mail-Adresse** — eine Adresse gehoert einem Menschen,
2. sonst ueber **Name plus Firma**.

**Nur der Name reicht bewusst nicht.** Derselbe Name bei einer anderen
Firma ist ein anderer Mensch, und zwei Historien in einer Karteikarte
waeren schlimmer als eine Dublette.

Ist nur eine Mailadresse oder eine Nummer bekannt, traegt die
Karteikarte die Firma — sie ist damit auffindbar, und der Name laesst
sich nachtragen. **Geraten wird er nicht.**

### Ohne Stellenbezug

Eine eingehende Anfrage ohne konkrete Stelle laesst sich mit
`kontakt_anlegen` erfassen, **ohne dass dafuer eine Firma oder eine
Stelle erfunden werden muss**. Ein Platzhalter mit unbekannter Firma
wuerde jede spaetere Auswertung verfaelschen.

## Referenzen (v1.7.88, #884)

Unter **Kontakte** gibt es zwei Ansichten: **Kontakte** und
**Referenzen** — oben als Umschalter und links in der Seitenleiste als
Untermenue.

### Einen Kontakt als Referenz markieren

Kontakt oeffnen, unten im Block **„Als Referenz"** drei Angaben:

| Angabe | Was hinein gehoert |
|---|---|
| **Art** | Ehemalige:r Vorgesetzte:r · Kunde / Auftraggeber · Projektpartner / Kolleg:in · Auftraggeber (Freelance) · Geschaeftspartner · Akademisch / Ausbilder:in · Sonstiges |
| **Zeitraum** | Freitext, z.B. `2020-2024` |
| **Bemerkung** | Wozu die Person Auskunft geben kann |

Dann **„Als Referenz markieren"**. Es entsteht **kein neuer Kontakt** —
die Referenz haengt am vorhandenen. Eine Person kann mehrfach Referenz
sein, etwa als Vorgesetzte in einer Station und als Kundin in einer
spaeteren.

Der Kontakt bekommt dabei das Etikett **Referenz** aus den Kategorien.
Nimmst du die Markierung wieder weg, **bleibt das Etikett stehen** — es
kann auch von Hand gesetzt worden sein, und PBP loescht keine Eingabe
still.

### Die Referenz-Ansicht

Zeigt alle markierten Kontakte mit Art, Zeitraum und Bemerkung, filterbar
nach Art. Ist eine Referenz an eine Bewerbung oder ein Projekt gebunden,
steht das darunter — noetig ist das nicht, die meisten Referenzen gelten
fuer alle Bewerbungen.

### Die Referenzliste

Zwei Knoepfe: **als DOCX** und **als PDF**. Die Liste enthaelt genau die
gerade gefilterte Auswahl.

> **Mail und Telefon stehen nur darin, wenn du es ankreuzt.** Die Liste
> geht an Dritte, und die Kontaktdaten einer Person weiterzugeben ist
> eine Entscheidung je Liste. Ohne Haken steht dort
> „Kontaktdaten auf Anfrage".

Die DOCX-Datei nimmt, wenn eingestellt, die Vorlage aus dem
Vorlagen-Ordner (siehe [Tab-Einstellungen](Tab-Einstellungen)).

### Ueber Claude

> *„Markier Erika als Referenz — ehemalige Vorgesetzte, 2020 bis 2024."*
> *„Welche Referenzen habe ich als Kunden?"*
> *„Erstell mir eine Referenzliste als DOCX, ohne Kontaktdaten."*

| Werkzeug | Zweck |
|---|---|
| `referenz_markieren(kontakt_id, art, zeitraum, bemerkung, bewerbung_id, projekt_id)` | markieren; Bezuege optional |
| `referenz_bearbeiten(referenz_id, ...)` | nicht angegebene Felder bleiben, ein leerer Text loescht eine Angabe |
| `referenz_entfernen(referenz_id)` | Markierung weg, Kontakt bleibt |
| `referenzen_anzeigen(art, bewerbung_id, projekt_id)` | Liste mit Filter |
| `referenzliste_exportieren(format, art, ..., mit_kontaktdaten)` | DOCX oder PDF in den Ausgabe-Ordner |

Eine unbekannte Art wird **abgewiesen**, nicht still als „Sonstiges"
gespeichert — die Antwort nennt die erlaubten.

## Import — du musst nicht von Hand pflegen

- **Aus Bewerbungen extrahieren** (`kontakte_aus_bewerbungen_extrahieren`) —
  zieht Ansprechpartner aus bestehenden Bewerbungen und Mails.
- **Aus Bestand importieren** (`kontakte_aus_bestand_importieren`).
- **LLM-Auto-Import (#606):** automatisch erkannte Kontakte landen als
  `is_pending` und werden erst nach deiner Bestaetigung in der UI sichtbar —
  kein ungefragtes Zumuellen der Liste. Hand-Anlage ist sofort sichtbar.

## Rollen

Rollen-Beispiele: `recruiter`, `hiring_manager`, `interviewer`, `hr`,
`kollege`, `mentor`. Sie steuern den Filter („Alle Rollen") und die Anzeige.

## LinkedIn-Daten holen (ab 1.8.0, #1200)

Steht im Kontakt-Dialog eine LinkedIn-Profiladresse (`linkedin.com/in/...`), erscheint daneben **Daten holen**. Der Knopf legt einen kurzen
Auftrag in die Zwischenablage; du fügst ihn in Claude ein. Claude öffnet das Profil in deinem Chrome-Tab, in dem du bei LinkedIn angemeldet bist
(Claude in Chrome), liest Position, Firma, Standort und die ersten Sätze des Profiltexts und **trägt sie selbst in PBP ein**:

- **Gespeicherter Kontakt:** leere Felder füllt Claude direkt; steht dort schon etwas anderes, fragt es vorher. Standort und Kurzprofil werden an
  die Notizen angehängt, nichts wird überschrieben.
- **Neuer Kontakt** (Dialog noch nicht gespeichert): Claude legt den Kontakt mit den LinkedIn-Angaben an. Schließ den Dialog danach **ohne
  Speichern**, sonst gibt es ihn zweimal. Gibt es die Person schon, ergänzt Claude den vorhandenen Kontakt.

Zum Schluss sagt Claude in einem Satz, was es geändert hat. Kann es das Profil nicht lesen (nicht angemeldet, Seite leer), ändert es nichts.
LinkedIn lässt keine Abrufe vom Server zu — deshalb der Weg über deinen eigenen Browser.

## Mit Claude

> *„Leg mir die Recruiterin von der TechStart GmbH als Kontakt an, Tel. 040-123, und verknuepf sie mit meiner Bewerbung dort."*
> *„Zeig mir alle Recruiter-Kontakte."*
> *„Extrahiere Kontakte aus meinen bestehenden Bewerbungen."*
> *„Leg eine Kategorie 'Fachbereich' in Blau an."*

Per MCP greifen hier u.a. `kontakt_anlegen`, `kontakt_verknuepfen`,
`kontakte_auflisten`, `kontakte_aus_bewerbungen_extrahieren` und die
Kategorie-Tools.
