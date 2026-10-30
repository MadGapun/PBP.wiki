# Firmen — alles zu einer Firma an einem Ort

![Firmen-Ansicht](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/04d_firmen.png?v=181)

Eine Firma kommt in PBP an vielen Stellen vor: als Ziel einer Bewerbung, als **Vermittler** oder als **Endkunde hinter einem Vermittler**, als früherer
Arbeitgeber in deinem Lebenslauf, als Kunde eines Projekts, bei den Kontakten, in Anfragen und Korrespondenz, auf der Blacklist — und in Stellen,
die du aussortiert hast. Bis 1.7 stand dort überall nur ein **Text**, und derselbe Name wurde fast nie gleich geschrieben („Alt AG“, „Neu GmbH“,
„Neu“). Wer nach einer Firma fragte, fand nur einen Teil.

Ab **1.8.0** (#1080) gibt es unter **Kontakte › Firmen** die Ansicht zu einer Firma: **alles, was PBP zu ihr weiß, als eine Zeitleiste** — und einen
**Firmen-Eintrag**, der dir und PBP sagt, welche Schreibweisen dieselbe Firma sind.

## Die Ansicht

Öffnen kannst du eine Firma aus der Liste, über die Suche (Name eintippen, *Enter*) — **auch ohne Firmen-Eintrag** — und mit einem **Klick auf den
Firmennamen**: in der Stellenansicht, auf der Bewerbungskarte (auch bei Vermittler und Endkunde), in der Timeline und im Kontakt. Claude nennt den
Link ebenfalls: `firma_kontext` liefert einen `dashboard_link`.

Im festen Kopf von PBP — auch beim Scrollen der Historie — steht die **Weg-Leiste**: links „‹ Zurück zu Firmen“ (oder dorthin, woher du kamst, etwa zur
Stelle), in der Mitte **Bewerbungen, Stellen, Kontakte und Dokumente** dieser Firma mit Zahl; ein Klick öffnet das Objekt, bei mehreren zeigt die Leiste eine
Auswahl. Die Firma hat keinen „nächsten Schritt“: ihre Pflege steht im Kopf der Ansicht. → [Wege durch PBP](Wege-durch-PBP)

Oben steht, was die Firma ist (Name, Schreibweisen, Mutter- und Tochterfirmen, Branche, Standorte, Notizen) und eine Zeile mit den Zahlen
(„2 Bewerbungen · 1 Stelle · 1 Kontakt · 1 Dokument …“). Darunter:

- **Bitte zuerst lesen:** Warnungen. Läuft bei dieser Firma schon eine Bewerbung über einen **Vermittler**, wäre eine direkte Bewerbung oder ein zweiter
  Vermittler eine **Doppelvorstellung** — PBP sagt es, bevor du etwas tust. Dasselbe gilt für laufende Bewerbungen bei Mutter- oder Tochterfirma.
- **Historie:** die Zeitleiste, das Neueste zuerst, mit Filter nach Art. Jeder Eintrag nennt seine **Rolle** und führt mit einem Klick dorthin, wo er
  steht (Bewerbung öffnen, Stelle öffnen, Kontakt öffnen, im Profil ansehen …).

| Art | Was dazugehört |
|---|---|
| Bewerbungen | als Ziel, als **Vermittler** und als **Endkunde** — samt Status und Zahl der Termine |
| Stellen | aktive Stellen (mit Hinweis „Schon beworben?“, wenn es einen Repost gibt) |
| Kontakte | Personen dieser Firma — **aktuell und früher**, mit Rolle und Zeitraum |
| Stationen im Lebenslauf | früherer oder aktueller Arbeitgeber, Projektkunde (vertrauliche Projekte bleiben anonym) |
| Dokumente | Anfragen, Korrespondenz, Absagen, Einladungen — **auch Dokumente an einer Bewerbung, in der die Firma vorkommt**, selbst wenn sie den Namen nicht nennt (zum Beispiel die Absage des Endkunden an die Bewerbung beim Vermittler) |
| Recherchen | Notizen zur Firma und zu ihren Bewerbungen |
| Blacklist | Eintrag mit Grund |
| Erwähnungen in Notizen | Bewerbungen, in deren Notizen die Firma genannt wird, ohne dass sie dort als Firma eingetragen ist |

**Aussortierte Stellen** stehen unten mit Zahl und Gründen. Der Grund gilt **je Stelle, nicht für die Firma**: Dieselbe Firma schreibt passende und
unpassende Rollen aus. Er bleibt an der Stelle (Regel aus #889).

## Der Firmen-Eintrag

Ein Eintrag fasst zusammen, was **du bestätigt** hast:

- **Name** und **Schreibweisen**: andere Schreibweise, **früherer Name**, **Kurzform**, **Geschäftsbereich**. Jeder Name gehört genau einer Firma; sagt
  eine Schreibweise schon einer anderen Firma, sagt PBP es und ändert nichts. Gehören zwei Einträge zusammen, **führst du sie zusammen**.
- **Mutterfirma** (optional). Konzern und Tochter werden **zusammen gefunden, aber nie als dieselbe Firma behandelt**: Eine Bewerbung bei der Tochter
  erscheint beim Konzern mit dem Vermerk „Tochterfirma“ und einer Warnung, nicht als „dieselbe Firma“. Kreise (A ist Mutter von B ist Mutter von A) gehen nicht.
- Branche, Standorte, Notizen.

**Bewerbungen, Stellen, Kontakte und Lebenslauf behalten ihren Firmennamen als Text.** Der Eintrag ändert keinen davon; er wird erst beim **Lesen**
aufgelöst. Löschst du ihn, ist alles wie vorher.

### PBP rät nicht

- Passt ein Name zu **mehreren** Firmen („Muster“ bei „Muster Energie“ und „Muster Medizin“), nennt PBP die Namen und fragt nach.
- **Vorschläge:** PBP erkennt im Bestand Namen, die vermutlich dieselbe Firma sind (gleicher Name mit anderer Rechtsform, Umlaut oder Bindestrich; ein
  kürzerer Name, der in genau einem längeren steckt). Du siehst die Liste, wählst aus — **erst nach einer zweiten Rückfrage wird angelegt.** Frühere
  Namen und Geschäftsbereiche kann PBP nicht erkennen; die trägst du selbst ein.

### Bearbeiten

*Bearbeiten* öffnet die Pflege: Stammdaten, Schreibweisen hinzufügen und entfernen, Mutterfirma setzen oder lösen, **Kontakte zuordnen**,
**zusammenführen**, **löschen** (nach Rückfrage). Lesen bleibt der Normalfall; geändert wird erst, wenn du auf *Bearbeiten* klickst.

## Kontakte: mehrere Firmen, mit Zeitraum

Dieselbe Person kann bei mehreren Firmen gewesen sein. Unter *Bearbeiten › Kontakt dieser Firma zuordnen* gibst du Rolle und Zeitraum an
(`2021`, `2021-03` oder `03.2021`; mit einem Wert im Feld **Bis** gilt der Kontakt dort als „früher“). Der Kontakt zeigt seine Firmen im Dialog; die Firma zeigt ihre
Kontakte in der Historie. Der Text „Firma“ am Kontakt bleibt unverändert. Ohne Zuordnung findet PBP einen Kontakt weiter über diesen Text.

## Doppelte und Reposts

Die Erkennung, ob eine Stelle schon bekannt ist oder eine frühere Bewerbung wiederholt, kennt die Einträge: Aus „Alt AG“ und „Neu GmbH“ wird dieselbe
Firma, aus einer Kurzform im Endkunden-Feld wird eine Bewerbung über einen Vermittler bei genau dieser Firma. Das wirkt bei der Stellen-Anlage von Hand,
beim Import, beim Aussortieren, im Plugin-Eingang, bei den Hinweisen an den Stellen und in der Automatik. Zwei Regeln begrenzen es:

- Die Einträge **fügen Treffer hinzu und nehmen nie einen weg**. Eine übersehene Doppelung ist teurer als ein Hinweis zu viel.
- Beim **Import** wird ein Fund allein über die Einträge nur **markiert** („Mögliches Duplikat … nicht zusammengeführt“), nie verschmolzen oder
  ausgeblendet. Wo PBP warnt (Wiederholung einer früheren Bewerbung, Anlage von Hand), nennt der Text den Grund: „Laut deinen Firmen-Einträgen
  sind „A“ und „B“ dieselbe Firma.“

## Mit Claude

| Werkzeug | Was es tut |
|---|---|
| `firma_kontext(firmenname)` | der ganze Stand zu einer Firma in einem Aufruf (**Pflicht, bevor Claude etwas über eine Firma sagt**, #753) — jetzt mit Schreibweisen, Mutter- und Tochterfirma und dem Link ins Dashboard |
| `firmen_stamm_anzeigen(firma)` | alle Firmen im Eintrag, oder eine mit Schreibweisen, Kontakten und Tochterfirmen |
| `firmen_vorschlaege_anzeigen` | die Vorschläge der Bestandsprüfung — ändert nichts |
| `firmen_stamm_bearbeiten(aktion, …)` | anlegen, Vorschläge anwenden, Schreibweisen, Umbenennen, Mutterfirma, Felder, Zusammenführen, Löschen, **Kontakt zuordnen / ändern / entfernen**. Vorschläge anwenden, Zusammenführen und Löschen zeigen **ohne `bestaetigung=True` nur die Vorschau.** |
| `kontakt_verknuepfen(kontakt_id, 'firma', ziel_id, rolle, von, bis)` | ordnet einen Kontakt einer Firma zu (Kennung `fi_…` oder Name) |
| `kontakt_anzeigen`, `bewerbung_details`, `fit_analyse` | nennen unter `firma_oeffnen` den Aufruf zur Firma |
| `firmen_bestand_pruefen` | wo Schreibweisen im Bestand auseinanderlaufen — nur lesend |

Alles, was du im Dashboard klickst, kann Claude ebenso, und umgekehrt: Beide Wege nutzen dieselben Dienste.

## Datenmodell (für Entwickler)

Drei **additive** Tabellen, ohne Schemaversion-Sprung (`CREATE TABLE IF NOT EXISTS`), je Profil getrennt, im Löschbereich *Bewerbungen*:

| Tabelle | Inhalt |
|---|---|
| `companies` | `id` (`fi_…`), `profile_id`, `name`, `name_form`, `parent_id`, `branche`, `standorte`, `notizen` |
| `company_aliases` | `company_id`, `alias`, `alias_form`, `art` (`schreibweise`, `frueherer_name`, `kurzform`, `bereich`) |
| `company_contacts` | `company_id`, `contact_id`, `rolle`, `von`, `bis`, `aktuell`, `notizen` (Kennung `cc_…`) |

Die Auflösung `Name → Firma` passiert beim Lesen (`services/firmen_stamm.py`): zuerst genau (Name oder Schreibweise), dann als Wortfolge — und nur, wenn
es **genau eine** Firma ist. Für die Duplikat-Erkennung baut `firmen_kanon(db)` einmal je Lauf eine Nachschlagetabelle (`FirmenKanon`). Die Ansicht
liest über dieselbe Funktion wie das Werkzeug (`firma_kontext_daten`), damit Dashboard und Chat nie Verschiedenes sagen. Rückweg: Eintrag löschen
(die Texte in Bewerbungen, Stellen und Kontakten waren nie verändert).

Die Gegenprobe (`scripts/mutationstest_auto_update.py --katalog firmen`, 86 Eingriffe) zeigt, dass die Tests jede dieser Regeln wirklich prüfen.
