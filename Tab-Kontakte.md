# Kontakte

![Kontakte](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/04c_kontakte.png?v=171)

Zentrale Verwaltung aller Personen rund um deine Bewerbungen — Recruiter,
Hiring Manager, Inhouse-Empfehler, HR. Mit Rollen, farbigen Kategorien und
Verknuepfung zu Bewerbungen, Stellen und Terminen (#563, #606, #607).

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

## Mit Claude

> *„Leg mir die Recruiterin von der TechStart GmbH als Kontakt an, Tel. 040-123, und verknuepf sie mit meiner Bewerbung dort."*
> *„Zeig mir alle Recruiter-Kontakte."*
> *„Extrahiere Kontakte aus meinen bestehenden Bewerbungen."*
> *„Leg eine Kategorie 'Fachbereich' in Blau an."*

Per MCP greifen hier u.a. `kontakt_anlegen`, `kontakt_verknuepfen`,
`kontakte_auflisten`, `kontakte_aus_bewerbungen_extrahieren` und die
Kategorie-Tools.
