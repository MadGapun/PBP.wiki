# Stellen

![Stellen](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/03_stellen.png)

Der Stellen-Tab ist deine zentrale Uebersicht fuer alle gesammelten
Stellenangebote — importiert, bewertet und organisiert.

## Verwaltungsnummer

Jede Stelle hat eine **kurze Verwaltungsnummer** (z.B. `S-0042`), die du
per Klick in die Zwischenablage kopieren kannst. Wenn du mit Claude ueber
eine bestimmte Stelle sprechen willst, fuege einfach die ID ein — Claude
weiss dann sofort, welche Stelle gemeint ist.

## Split-View: Festanstellung / Freelance

Die Stellenliste ist in zwei Bereiche unterteilt:

- **Festanstellung** — Klassische Stellenangebote mit Arbeitsvertrag
- **Freelance** — Projektbasierte Auftraege und Freelance-Mandate

Beide Bereiche sind getrennt sortier- und filterbar.

## Scoring (6 Kriterien)

Jede Stelle erhaelt einen **Fit-Score** basierend auf 6 Kriterien:

| Kriterium | Was wird geprueft |
|-----------|-------------------|
| **Skills** | Uebereinstimmung deiner Skills mit den Anforderungen |
| **Erfahrung** | Passende Berufserfahrung und Senioriaet |
| **Branche** | Branchenerfahrung und -praeferenz |
| **Standort** | Arbeitsort vs. deine Standortpraeferenz |
| **Gehalt** | Gehaltsrange vs. dein Gehaltswunsch |
| **Arbeitsmodell** | Remote/Hybrid/Vor-Ort vs. deine Praeferenz |

Der Gesamtscore wird als Prozentwert angezeigt.

## Filter „Nur ohne Beschreibung" + Refetch (v1.7.0-beta.44)

Wenn der Score unzuverlaessig ist weil eine Beschreibung fehlt oder zu
kurz ist, zeigt PBP das mit einem **Amber-Badge** „Score unsicher".
Der Filter **„Nur ohne Beschreibung"** zeigt diese Treffer isoliert.

Im Detail-Dialog gibt es drei Wege die Beschreibung nachzuladen:

1. **„Beschreibung jetzt nachladen"** — Backend macht eine HTTP-GET
   auf die Stellen-URL und parsed die Beschreibung raus
2. **Im Browser oeffnen + manuell kopieren** — Fallback wenn die Quelle
   eine Login-Wall hat
3. **Claude bitten** — `stellenbeschreibung_nachladen` als MCP-Tool

Im Hintergrund laeuft ausserdem ein **Auto-Engine-Step**, der bis zu 8
Stellen pro Lauf nachzieht (mit Backoff bei 3 Fehlversuchen pro URL).
Siehe [#622](https://github.com/MadGapun/PBP/issues/622).

## URL-Pflege bei Stellen mit fehlender oder veralteter URL (beta.71+, #645)

Manchmal speichert ein Scraper nur eine **Such-URL** statt einer
Detail-URL — erkennbar am ⚠️ **`is_search_url=1`-Flag** im Detail-Dialog
oder am `url_warnung`-Hinweis in `stellen_anzeigen`. Die Stelle ist
trotzdem nutzbar, aber `stellenbeschreibung_nachladen` kann mit so
einer URL nichts anfangen.

### Was Claude fuer dich macht

**URL nachpflegen:**

> *„Diese Stelle hat nur eine Such-URL. Such mir die Detail-URL und
>    pflege sie nach."*

Claude:
1. Sucht via WebSearch nach Firma + Titel
2. Setzt die gefundene URL mit `stelle_bearbeiten('<hash>', url='https://...')`
3. Triggert `stellenbeschreibung_nachladen` damit der Score neu
   berechnet wird

**Veraltete URLs aussortieren:**

> *„Pruefe alle aktiven Stellen-URLs und sortier die toten aus."*

Claude:
1. Geht durch alle 24 aktiven Stellen
2. HEAD-/GET-Check pro URL (inkl. Workday-API-Cross-Check fuer SPA-Sites)
3. Bei 404 / „Stelle vergeben"-Marker / Workday-API-404 → automatische
   Aussortierung als `dismiss_reason='veraltet_url'`

Mehr Details: [Stellen-Qualitaet](Stellen-Qualitaet).

## Pin / Unpin

Besonders interessante Stellen kannst du **pinnen**. Gepinnte Stellen
erscheinen oben in der Liste und werden im Dashboard hervorgehoben.

## Quellen-Badges

Jede Stelle zeigt ein Badge mit der Herkunftsquelle (LinkedIn, StepStone,
Indeed, Manuell, Bundesagentur, ...). Volle Liste der 34 Quellen:
siehe [Jobportale](Jobportale).

## Fit-Analyse

Detaillierte Aufschluesselung pro Stelle: warum welcher Score, welche
Skills passen / fehlen, was du tun koenntest. Erreichbar als Button im
Detail-Dialog oder per Claude: *„Mach Fit-Analyse fuer S-0042"*.

## Bewerbungs-Wizard

Direkt aus der Stellenansicht startbar. Fuehrt durch:
1. Anschreiben generieren (Claude oder lokale AI)
2. Dokumente zuordnen (CV, Anschreiben, Zeugnisse)
3. Bewerbung anlegen + Status auf `beworben`

## Adaptive Hints (#594)

Pro Stellen-Liste lernt das System aus deinem Verhalten. Wenn du
auffaellig oft `falsches_fachgebiet` als Aussortier-Grund nutzt,
schlaegt Elwosa irgendwann **`stellen_auto_aussortieren mit Profil-Match`**
vor. Pattern-Analyse laeuft asynchron in der Auto-Engine.

## Duplikat-Erkennung

Beim Import prueft PBP ob eine aehnliche Stelle (Hash-basiert + Title/Company)
schon existiert. Duplikate werden automatisch ausgegraut, manuell mergebar
mit `stelle_mergen`.

## Mit Claude

> *„Welcher Score hat Stelle S-0042?"*
> *„Aktuelle Stellen mit Score > 70"*
> *„Nimm S-0042 in den Workshop"*
> *„stellenbeschreibung_nachladen fuer S-0042"*
