# Statistiken

![Statistiken](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/07_statistiken.png?v=181)

Visualisiert deinen Bewerbungsprozess mit interaktiven Charts und
liefert den vollstaendigen **Bewerbungsbericht** als PDF/XLSX.

## Trends und Bericht

- **Branchen-Trends** zählen Anzeigen (nicht Vorkommen) mit Wortgrenzen;
  Aufwand und Termin-Export gelten je Profil.
- **Bewerbungsbericht:** Dashboard und Claude nutzen einen Weg — mit
  Tätigkeitsbericht-Modus und Beginn der PBP-Nutzung auf beiden.

## Diagramme lesen

- **Jedes Diagramm sagt, worauf es sich bezieht:** etwa „deine Bewerbungen
  im gewählten Zeitraum“ oder „alle gefundenen Stellen“. So widersprechen
  sich Zahlen auf derselben Seite nicht mehr.
- **Ranglisten statt Kreise:** Verteilungen stehen als sortierte Balken,
  das Größte oben. Jede Bedeutung hat immer dieselbe Farbe.
- **Als Tabelle anzeigen:** Unter jedem Diagramm lässt sich dieselbe
  Auswertung als Tabelle aufklappen, zum Nachlesen oder Abschreiben.
- **Der Zeitverlauf folgt deinem Zeitraum:** Wählst du oben einen Zeitraum,
  zeigen auch die Verläufe genau diese Monate. Die Zeitachse hat keine
  Lücken: ein Monat ohne Einträge steht mit 0 da.
- **Bewerbungen, Gespräche und neue Stellen:** Die neuen Stellen haben ihre
  eigene Achse rechts, Bewerbungen und Gespräche stehen links. So ist der
  Verlauf deiner Bewerbungen auch neben mehreren hundert Stellen im Monat
  zu sehen. Als Gespräch zählt ein Termin an einer Bewerbung, der
  stattgefunden hat (vorbei, nicht abgesagt oder verschoben), im Monat des
  Termins.
- **Grau = vor dem PBP-Start:** Was vor deinem PBP-Start liegt
  (Einstellungen › Bewerbungsbericht, „PBP-Nutzung gestartet am“), ist
  nachträglich erfasst und oft unvollständig. Der Bereich ist grau
  hinterlegt, am Start steht eine Linie. Gespräche zählt PBP erst ab dem
  Start; davor steht ein Strich statt einer 0.

Fährst du mit der Maus über einen Balken, siehst du die genaue Zahl.

## Bewerbungsbericht-Export

Vollstaendiger PDF- oder XLSX-Bericht mit:

1. Profil-Snapshot
2. Pipeline-Stand (offen / abgeschlossen)
3. Bewerbungs-Liste mit Status
4. Kontakte und Recruiter
5. Termine und Follow-ups
6. Aufwand pro Bewerbung (geplant + tatsaechlich)
7. Quellen-Aktivitaet (welche Quelle hat wie viele Treffer / Bewerbungen geliefert)
8. Wochen-Aufstellung
9. Statistik-Charts als Bilder
10. Optional: Anhaenge pro Bewerbung
11. Notizen und Lerneffekte
12. Quellen-Aktivitaet detailliert (Volumen, Konversion)

Tool: `bewerbungsbericht_exportieren`.

> **Bericht-Designprinzip:** Kennzahlen, deren Datenbasis nicht
> zuverlaessig ist, kommen nicht in den Bericht. Lieber eine Sektion
> weglassen als eine irrefuehrende Zahl drucken.

**Bericht für einen Zeitraum:** Wählst du einen Zeitraum, gelten alle
Zahlen im Bericht nur für die Bewerbungen dieses Zeitraums:
Zusammenfassung, Kennzahlen, Dauer, Wege, Absagen und Kosten. Was an
Anzeigen statt an Bewerbungen hängt (Punkte-Verteilung, aussortierte
und offene Anzeigen, Quellen-Volumen), steht dort als Hinweis „nur
im Bericht für den gesamten Verlauf“ und nicht als Zahl. Fehlt die
Grundlage für eine Zahl, steht „noch keine Angabe“ statt 0.

**Kosten** erscheinen als Einzelposten mit Datum, Art, Beschreibung und
Betrag samt Summe. Trägst du Kosten bei einer Bewerbung ein, gibt es ein
Datum dafür (Vorgabe: heute); ohne Datum lassen sich Kosten keinem
Zeitraum zuordnen. Die Reisekosten zu Terminen stehen dabei.

**Punkte:** Der Bericht nennt die Zahl „Punkte“ und sagt dazu, was sie
bedeutet: wie gut eine Anzeige deine Suchbegriffe trifft, keine Bewertung
darüber, ob du passt.

**Kosten prüfen:** Unter dem Zeitraum-Feld gibt es den Block „Kosten für den
Bericht“. Dort stehen alle Kostenposten mit Datum, Art, Beschreibung und
Betrag samt Summe; du legst neue an (auch ohne Bewerbung, etwa ein Abo oder
eine Prüfungsgebühr) und löschst falsche nach einer Rückfrage. Ein Posten
ohne Datum ist markiert, weil er in keinem Zeitraum zählt. Der Knopf „Kosten
prüfen“ neben den Berichts-Knöpfen springt dorthin.

**Drei Dokumente auf der Statistik-Seite:** Oben wählst du einen Zeitraum. Er
gilt für die Übersicht und für alle drei Knöpfe.

- **Nachweis** ist für Agentur oder Jobcenter: was du getan hast, Tag für Tag,
  mit Platz für die Unterschrift. Punkte, Bewertungen und Gründe einer Absage
  stehen nicht darin. Kosten erscheinen nur, wenn du unter Einstellungen den
  Haken „Kosten im Nachweis zeigen“ setzt.
- **Auswertung** ist für dich: wie weit deine Bewerbungen kamen, welcher Weg zu
  Gesprächen führt, wie lange es dauert und was jetzt ansteht.
- **Rohdaten** ist eine Tabelle mit Bewerbungen, Ereignissen, Terminen, Kosten
  und Kennzahlen zum Weiterrechnen.

Bei wenigen Fällen stehen Anzahlen („3 von 4“) statt Prozent, eine mittlere
Dauer erst ab drei Fällen.


## Outcome-Quoten

Eine eigene Kachel zeigt fuenf Quoten — **Abgelaufen, Abgelehnt,
Zurueckgezogen, Interview erreicht, Angebot** — jeweils mit absoluter
Anzahl und Basis (abgeschickte Bewerbungen). Ein Umschalter wechselt
zwischen **Seit PBP** (Default), **Vor PBP** und **Gesamt**;
segmentiert wird am PBP-Startdatum (Settings/System) nach dem
Bewerbungsdatum. So wird sichtbar, ob seit der systematischen
PBP-Nutzung anteilig weniger Bewerbungen versanden.

Ein Schnitt **aktiv beworben vs. Inbound-Anfrage** fehlt bewusst:
dafuer gibt es kein zuverlaessiges Unterscheidungs-Merkmal in den
Daten — gemaess Bericht-Designprinzip bleibt so eine Kennzahl weg,
statt eine irrefuehrende zu drucken.

## Was PBP gelernt hat

Die Karte mit den abgeleiteten Erkenntnissen gehoert zu den Zahlen, also hierher.

Nichts davon wirkt ungefragt: eine Erkenntnis aendert erst dann etwas,
wenn du sie bestaetigst. Widersprochene Erkenntnisse kommen nicht
wieder ([Lern-System](Lern-System)).

## Branchen-Trends

Pro Branche siehst du wie viele Bewerbungen + Antworten du dort hast.
Hilft beim Erkennen wo der Markt schwach reagiert.

## Mit Claude

> *„Wochenrueckblick"*
> *„Bewerbungsbericht als PDF exportieren"*
> *„Welche Quelle bringt am meisten Antworten?"*
