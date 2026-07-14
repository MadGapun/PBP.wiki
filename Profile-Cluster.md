# Profile-Cluster

PBP klassifiziert dein Profil heuristisch in einen von **9 Clustern**
([#590](https://github.com/MadGapun/PBP/issues/590)). Das bestimmt
welche Quellen primaer empfohlen werden, welche Elwosa-Linien
kontextuell passen und welche Such-Profile vorgeschlagen werden.

Eingefuehrt in v1.7.0-beta.35.

## Die 9 Cluster

| Cluster | Profil-Beispiele |
|---|---|
| **`student`** | Im Studium oder kurz nach Bachelor, Werkstudent-Suche, Praktika |
| **`service`** | Kassiererin, Verkauf, Pflege, Gastro, Hotel, Reinigung |
| **`trade`** | Handwerk, Elektrik, Schreinerei, KFZ, Bau, Maler |
| **`tech_junior`** | < 5 Jahre Tech-Erfahrung, Junior Engineer, Junior Data |
| **`tech_senior`** | Senior Engineer, Tech Lead, Architect, > 5 Jahre Erfahrung |
| **`engineering_senior`** | PLM, CAD, Maschinenbau, Konstruktion, Antriebsstrang |
| **`freelance`** | Selbststaendig, Tagessatz-basiert, Mid-Cap-Beratung |
| **`executive`** | Geschaeftsfuehrung, C-Level, Vorstand, Aufsichtsrat |
| **`mixed`** | Profil-Konfidenz < 50%, vielfaeltig, Quereinsteiger |

## Heuristik — wie der Cluster bestimmt wird

`services/profile_classifier.py` schaut auf Profil-Felder:

- **Beruf / aktuelle Position** — Title-Pattern-Matching
- **Skills** — Cluster-typische Skills (z.B. CAD/Catia → engineering_senior)
- **Zeitraeume** — Berufsjahre als Cluster-Hinweis
- **Ausbildung** — Studium → tech/engineering, Lehre → service/trade
- **Job-Title-Filter** in den Suchkriterien — was suchst du selbst aus

Die Heuristik gibt einen **Konfidenz-Wert** (0-100%) aus. Bei < 50%
ist der Cluster `mixed` — kein eindeutiges Profil.

## Wozu die Cluster?

### 1. Quellen-Empfehlung

Pro Cluster gibt es eine empfohlene Quellen-Auswahl:

| Cluster | Primaer-Quellen |
|---|---|
| `student` | Bundesagentur, StudentJob, Praktikum.de, Berufsstart |
| `service` | Bundesagentur, meinestadt.de, regionale |
| `trade` | Bundesagentur, meinestadt.de, ingenieur.de (CAD) |
| `tech_junior` | Greenhouse, RemoteOK, StepStone, Berufsstart, JobSpy |
| `tech_senior` | Greenhouse, Workday-DAX, RemoteOK, JobSpy_*, Hays |
| `engineering_senior` | VDI/ingenieur.de, Workday-DAX, FERCHAU, Hays |
| `freelance` | freelance.de, freelancermap, GULP, SOLCOM |
| `executive` | Hays, Personio, LinkedIn, XING |

In Settings → Quellen sind die empfohlenen Quellen pro Cluster
hervorgehoben.

### 2. Such-Profile

Pro Cluster gibt es vorbereitete **portal-spezifische Such-Profile**
(#564). Z.B. fuer LinkedIn unterschiedliche Filter-Sets je nach
Cluster — Senior schaut nach Architect-Roles, Junior nach Trainee.

### 3. Elwosa-Linien-Pool

Jeder Cluster hat seinen eigenen Linien-Pool fuer Elwosa-Kommentare.
Ein Student bekommt:
> *„Praktikum, unbezahlt, drei Monate. Du bist im sechsten Semester. Vom Tisch."*

Ein Tech-Senior bekommt:
> *„'Lead Engineer mit Hands-on-Mentalitaet.' Sie meinen 'Senior bezahlt aber Junior arbeitet'."*

## Cluster wechseln / neu berechnen

Per Tool:
- `profil_zusammenfassung` zeigt den aktuellen Cluster + Konfidenz
- Bei Profil-Update wird der Cluster neu berechnet
- Du kannst manuell ueberstimmen (z.B. wenn die Heuristik dich falsch
  einsortiert)

## Im Code

```python
from bewerbungs_assistent.services.profile_classifier import classify_profile
result = classify_profile(profile_dict)
# result = {"cluster": "tech_senior", "confidence": 87, "reasons": [...]}
```

## Mit Claude

> *„Welcher Cluster bin ich?"*
> *„Profile-Cluster neu berechnen"*
> *„Welche Quellen sind fuer mein Cluster empfohlen?"*
> *„Wie ist die Confidence?"*
