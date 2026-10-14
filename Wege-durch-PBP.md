# Wege durch PBP — vom einen zum nächsten Schritt in einem Klick

Ab **1.8.0** (#1171) gilt in PBP eine Regel: **Von jeder Ansicht ist der nächste sinnvolle Schritt einen Klick entfernt — und du musst nie nach unten
scrollen, um ihn zu erreichen.** Dieselben Wege liegen überall am selben Ort und tragen dieselben Wörter.

## Die Weg-Leiste

Wenn du eine **Stelle**, eine **Bewerbung** (die Timeline), eine **Person** oder eine **Firma** öffnest, steht oben unter dem Titel eine Leiste. Sie
bleibt beim Scrollen stehen:

```
‹ Zurück zu Bewerbungen   |   Stelle · Firma · Kontakte 2 · Dokumente · Termine   |   ▸ Gespräch vorbereiten ▾
```

| Wo | Was | Wozu |
|---|---|---|
| **links** | der Rückweg | dorthin zurück, **woher du kamst** („Zurück zu Bewerbung: …“); sonst zur Liste |
| **Mitte** | die anderen Ansichten desselben Falls | nur, was es gibt, mit Zahl. Ein Klick öffnet es; bei **mehreren** (zwei Personen) zeigt die Leiste eine kurze Auswahl |
| **rechts** | der nächste Schritt | der wahrscheinlichste Schritt zum jetzigen Stand — und dahinter (▾) die anderen Wege |

Die Wörter sind überall gleich: **Zur Stelle**, **Zur Bewerbung**, **Zur Firma**, **Zum Kontakt**.

### Der nächste Schritt hängt vom Stand ab

Schritte mit dem Zeichen **mit Claude** legen einen vorbereiteten Auftrag in die Zwischenablage — du fügst ihn in Claude Desktop ein; PBP ändert
nichts, ohne dich zu fragen.

| Ansicht und Stand | nächster Schritt |
|---|---|
| Stelle, noch nicht beurteilt | **Stelle bewerten** (mit Claude); dahinter: Bewerbung anlegen, Anzeige öffnen |
| Stelle, beurteilt, ohne Bewerbung | **Bewerbung anlegen** |
| Stelle mit Bewerbung | **Zur Bewerbung** |
| Bewerbung in Vorbereitung | **Lebenslauf**, dann **Anschreiben** (mit Claude), zuletzt **Als beworben eintragen** |
| Bewerbung beworben, Eingangsbestätigung, Gespräch abgeschlossen | **Nachfassen** (mit Claude) |
| Bewerbung im Gespräch (Interview, Zweitgespräch) | **Gespräch vorbereiten** (mit Claude) |
| Bewerbung mit Angebot | **Angebot prüfen** (mit Claude) |
| Bewerbung abgelehnt | **Aus der Absage lernen** (mit Claude) |
| Bewerbung zu Ende (angenommen, zurückgezogen, abgelaufen, Arbeitgeber ausgefallen) | *keiner* — PBP erfindet keinen Schritt |
| Person mit laufender Bewerbung | **Nachfassen bei \<Name\>** (mit Claude) |
| Firma | *keiner* — dort steht die Historie; **Bearbeiten** und **Als Firma anlegen** stehen im Kopf der Ansicht |

## Der Rückweg und die Zurück-Taste

- Wer aus der Bewerbung zur Stelle springt, sieht dort **„‹ Zurück zu Bewerbung: …“** und landet mit einem Klick wieder in der Timeline. Dasselbe
  gilt für Person, Firma und Stelle in jeder Richtung.
- Die **Zurück-Taste der Maus** (oder **Alt + ←**) schließt den **obersten Dialog**, statt die Seite zu verlassen. Liegen zwei Dialoge übereinander,
  schließt sie nur den oberen. **Escape** und das Kreuz tun dasselbe; hast du in dem Dialog etwas eingegeben, fragt PBP vorher
  („Deine Eingaben sind noch nicht gespeichert. Verwerfen?“): *Weiter bearbeiten* behält Dialog und Eingabe, *Verwerfen* schließt (#1210).
- **Escape in der Leiste:** ist ein Menü der Leiste offen („Kontakte“, „Weitere Wege“), schließt Escape zuerst nur das Menü (#1213).
- **Springst du aus einem Dialog auf eine andere Seite**, bleibt im Verlauf kein toter Schritt zurück: die Zurück-Taste tut danach jedes Mal etwas Sichtbares (#1215).
- **Der Pfad oben** (zum Beispiel „/Einstellungen/Updates“) bleibt stehen, wenn du die aktuelle Seite in der Seitenleiste noch einmal anklickst (#1214).
- Gemerkt wird **die Ansicht, aus der du kamst** — nicht die ganze Folge davor.

## Listen zuerst

Die Listen **Stellen** und **Bewerbungen** beginnen mit **einer Zeile**: die Zahlen in einem Satz („8 aktive Stellen · Ø 14 Punkte“), der eine Hinweis mit
seinem Knopf und — bei den Stellen — der Suchstand („Aktualisiert heute“). Ein Klick auf die Zeile klappt die **Kennzahlen und die Erklärung** auf; PBP merkt sich,
wie du es zuletzt gelassen hast (je Liste, auf diesem Rechner). Darunter folgt der Filter, dann die erste Stelle mit allen Knöpfen —
**auf einem Laptop mit 1366 × 768 Pixeln ebenso wie auf einem 1920 × 1080-Bildschirm** ohne Scrollen.

Steht auf der Bewerbungen-Seite etwas **Offenes** (Termine, fällige Nachfassungen), steht die Karte „Offene Aktionen“ vor der Liste — sie ist die
Arbeit des Tages.

## Neben Claude Desktop: schmale Fenster

Unter **900 Pixeln** Breite ist die Seitenleiste von selbst eingeklappt (60 Pixel; beim Daraufzeigen schwebt sie auf), damit der Inhalt Platz hat. Deine
Wahl wird **je Fensterbreite** gemerkt: im breiten Fenster einklappen verkleinert das schmale nicht.

## Und von außen?

- **Suche** (oben im Dashboard): ein Klick auf einen Treffer öffnet das **Objekt** selbst (Bewerbung, Stelle, Dokument, E-Mail, Termin).
- **Links aus Claude** (`#stellen/<Kennung>`, `#bewerbungen/<Kennung>`) öffnen die Stelle bzw. die Timeline — auch, wenn die Stelle nicht auf der ersten
  Seite der Liste steht.
- **Dashboard › Offen**: eine Nachfassung öffnet **ihre Bewerbung**, nicht nur die Aufgabenliste.

## Was ausdrücklich noch nicht so ist

- Die Person öffnet sich weiter im **Bearbeiten-Fenster** (mit der Leiste und den Verknüpfungen oben), nicht in einer eigenen Lese-Ansicht.
- Die Ansicht heißt weiter **Timeline**; nur die Wörter der Leiste sind vereinheitlicht.

Die vollständige Tabelle aller Wege mit den Tests dahinter steht im Repository unter `docs/internal/wegetabelle-1171.md`.
