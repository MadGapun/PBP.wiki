# Profil

![Profil](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/02_profil.png)

Dein Profil ist das Herzstuck von PBP. Alle Scoring-Berechnungen, Fit-Analysen und Empfehlungen basieren auf den Daten, die du hier hinterlegst. Je vollstaendiger dein Profil, desto besser kann Claude dich unterstuetzen.

---

## Profilbereiche

### Persoenliche Daten

Name, Kontaktdaten, Standort und Verfuegbarkeit. Diese Informationen fliessen in Anschreiben und Bewerbungsunterlagen ein.

### Berufserfahrung (Positionen)

Alle bisherigen Stationen deiner Karriere — mit Zeitraum, Firma, Rolle und Beschreibung. Die Positionen werden fuer das Scoring und die Fit-Analyse herangezogen.

### STAR-Projekte

Besondere Projekte und Erfolge im STAR-Format (Situation, Task, Action, Result). Diese Projekte helfen Claude, konkrete Beispiele fuer Anschreiben und Interview-Vorbereitung zu generieren.

### Skills (mit Datumsbereich und aktuellem Level, ab v1.6.0)

Deine Faehigkeiten mit:

- `level` (1-5) - historisches Hoechstniveau ("in meiner besten Zeit war ich...")
- `level_current` (1-5) - aktuelles Niveau ("heute, ohne Auffrischung, bin ich...")
- `start_year` / `end_year` - wann hast du diesen Skill erworben/zuletzt eingesetzt

Die Skill-Karte zeigt einen echten Datumsbereich (z.B. "2018-2024") statt einem zurueckgerechneten Jahr. Der Skill-Editor visualisiert beide Levels mit 5 Punkten - gefuellt = level, halb-transparent = Differenz zum heutigen level_current.

| Level | Bedeutung |
|-------|-----------|
| 1 | Grundkenntnisse |
| 2 | Fortgeschrittene Grundkenntnisse |
| 3 | Solide Praxiserfahrung |
| 4 | Expertenwissen |
| 5 | Spezialist / Fuehrungsniveau |

Beim Stellen-Scoring werden beide Werte verglichen - wenn level_current deutlich unter dem Anforderungslevel liegt, kommt das in der Fit-Analyse als "Auffrischung empfehlenswert" heraus.

### Ausbildung

Studium, Ausbildungen, Zertifikate und Weiterbildungen — jeweils mit Zeitraum und Institution.

### Jobtitel-Vorschlaege

Basierend auf deinem Profil schlaegt Claude passende Jobtitel vor, nach denen du suchen koenntest. Du kannst Vorschlaege annehmen, anpassen oder eigene hinzufuegen.

### Praeferenzen

Gehaltswunsch, bevorzugte Arbeitsmodelle (Remote/Hybrid/Vor-Ort), Branchenpraeferenzen und weitere Filterkriterien fuer die Stellensuche.

---

## Dokument-Upload fuer automatische Profilbefuellung

Du kannst einen bestehenden Lebenslauf oder andere Bewerbungsdokumente hochladen. Claude extrahiert automatisch die relevanten Informationen und befuellt die Profilfelder. So sparst du dir die manuelle Eingabe und hast innerhalb von Sekunden ein vollstaendiges Profil.

---

## Multi-Profil-Wechsler

In der Sidebar findest du den **Multi-Profil-Wechsler**. Du kannst mehrere Profile anlegen — z.B. eines fuer Festanstellungen und eines fuer Freelance-Projekte — und jederzeit zwischen ihnen wechseln. Jedes Profil hat eigene Skills, Praeferenzen und Jobtitel. Das Scoring und alle Analysen beziehen sich immer auf das aktuell aktive Profil.
