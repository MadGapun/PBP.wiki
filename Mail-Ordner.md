# Mail-Ordner — Jobmails sicher in PBP bringen

Viele Stellen erreichen dich nicht über die Suche, sondern per **Mail**: der StepStone-Jobagent, die Job-Benachrichtigungen von LinkedIn und XING,
Empfehlungen von JobLeads, Alerts der Arbeitsagentur. PBP kann solche Mails verarbeiten (Stellen erkennen, Bewerbungen zuordnen, Termine
übernehmen). Dieses Kapitel erklärt, **wie du das einrichtest, ohne dass PBP mehr von deiner Post sieht, als du willst** (#1275, ab 1.8.0).

> **Kurz:** Lege einen eigenen Ordner nur für Jobmails an, lass dein Mail-Programm sie dorthin sortieren, und gib **nur diesen Ordner** in PBP frei.
> Ohne deine Freigabe liest PBP nie einen Ordner.

## Zwei Wege, getrennt schaltbar

| Weg | Was passiert | Vorgabe |
|---|---|---|
| **Von Hand schicken** („Push“) | Du schickst eine Mail bewusst an PBP — mit dem Thunderbird-Add-on per Rechtsklick *An PBP senden*, oder indem du die Mail in den [Watch-Folder](Plugins) ziehst. | Immer möglich, braucht keinen Schalter |
| **Ordner-Scan** | Ein gekoppeltes Mail-Add-on liest die freigegebenen Ordner von sich aus. | **Aus** |

Wer nur von Hand schicken will, schaltet den Ordner-Scan nie ein.

## Warum der Ordner-Scan standardmäßig aus ist

Ein Mail-Ordner ist der weitreichendste Datenzugriff, den PBP je hätte: Dort liegt private Korrespondenz, und PBP speichert, was es liest — eine KI
kann es danach lesen. Deshalb gilt:

1. **Aus, bis du einschaltest.** Kein Update schaltet es ein, und PBP schaltet es nie von selbst ein („wir haben gemerkt, dass du Thunderbird nutzt“
   gibt es nicht).
2. **Eine harte Liste.** Gelesen werden nur Ordner, die du ausdrücklich freigibst. **Genau diese**: kein Platzhalter, keine Vererbung auf
   Unterordner (die brauchen eine eigene Freigabe). **Leere Liste = nichts wird gelesen**, auch bei eingeschaltetem Scan.
3. **Der Posteingang als Ganzes** geht nur nach einer deutlichen Warnung — dort liegt alles, nicht nur Stellenangebote.
4. **PBP öffnet nie ein Postfach.** Es gibt kein IMAP und kein POP in PBP; es nimmt nur entgegen, was ein gekoppeltes Add-on schickt. Meldet das Add-on eine Mail als Ordner-Scan, prüft PBP vorher gegen deine
   Liste, und alles, was dort nicht steht, wird abgewiesen, **bevor irgendetwas gespeichert wird**. Mails, die du selbst markierst und schickst
   (Push), brauchen keine Freigabe. Auch ein „Thread“ (Vorgänger einer Mail) kommt
   nur herein, wenn sein Ordner freigegeben ist.
5. **Im Zweifel gilt „weniger“.** Lässt sich eine Einstellung nicht eindeutig lesen (zum Beispiel aus einer anderen Version), gilt der Scan als aus und
   die Liste als leer — und PBP sagt es. Ein in einer Beta eingeschalteter Scan gilt in einer stabilen Version erst nach erneuter Bestätigung.

## In PBP einrichten

**Einstellungen › Erweitert › Quellen im Detail › Mail-Ordner (Add-on)**

1. **Einschalten:** PBP erklärt in wenigen Sätzen, was das bedeutet, und fragt nach. Erst dein Ja schaltet ein.
2. **Ordner freigeben:** Mail-Programm wählen (*Thunderbird*, *Outlook* oder *Anderes Mail-Programm*), den **Ordnernamen** eintragen (so, wie er im
   Mail-Programm heißt), bei mehreren Konten das Konto dazu. Mit *Freigeben* kommt er auf die Liste.
3. **Kontrollieren:** Die Liste zeigt je Ordner **wann zuletzt gelesen wurde, wie viele Mails verarbeitet wurden und wie viele Stellen daraus
   entstanden sind**. Jede Freigabe lässt sich mit *Zurücknehmen* und einer Bestätigung zurücknehmen — die Änderung gilt sofort.
4. **Ausschalten:** *Ausschalten* stoppt jeden weiteren Zugriff **sofort**. Bereits importierte Mails und Stellen bleiben, wo sie sind (löschen
   kannst du sie wie immer unter Dokumente und Stellen). *Alles zurücksetzen* schaltet aus und leert die Liste.

## Einen eigenen Ordner für Jobmails einrichten

Damit die Freigabe etwas Sinnvolles enthält, sortierst du deine Jobmails zuerst in einen eigenen Ordner. Das erledigt ein **Filter** (in Outlook:
eine *Regel*) im Mail-Programm — einmal einrichten, dann läuft es von selbst.

> Die Menüs ändern sich zwischen Programmversionen. Heißt ein Punkt bei dir anders, hilft die Suche im Hilfemenü des Mail-Programms nach
> „Filter“ (Thunderbird) bzw. „Regel“ (Outlook).

### Thunderbird

1. **Ordner anlegen:** Rechtsklick auf dein Konto in der linken Leiste › *Neuer Ordner …* › Name zum Beispiel `Jobmails` › *Ordner erstellen*.
2. **Filter anlegen:** Menü ☰ › *Extras* › *Nachrichtenfilter …* (oder Alt-Taste, dann *Extras*) › *Neu …*.
3. **Name:** `Jobmails nach PBP-Ordner`.
4. **Bedingung:** *Absender* › *enthält* › zum Beispiel `stepstone.de`. Mit dem Plus-Zeichen weitere Zeilen für die anderen Absender
   anfügen und oben *Beliebige der folgenden Bedingungen* wählen.
5. **Aktion:** *Nachricht verschieben nach* › dein Ordner `Jobmails`.
6. *OK*. Mit **Filter jetzt ausführen** sortierst du die schon vorhandenen Mails ein.

### Outlook (klassisch)

1. **Ordner anlegen:** Rechtsklick auf dein Postfach › *Neuer Ordner …* › `Jobmails`.
2. **Regel anlegen:** *Start* › *Regeln* › *Regeln und Benachrichtigungen verwalten …* › *Neue Regel …*.
3. *Nachrichten von einer Person oder Verteilerliste in einen Ordner verschieben* › *Weiter*.
4. Den Absender-Link anklicken und die Adresse oder Domain eintragen (`stepstone.de`), dann den Ordner-Link anklicken und `Jobmails` wählen.
5. *Fertig stellen*. Mit *Regel jetzt auf Nachrichten im aktuellen Ordner anwenden* sortierst du Vorhandenes ein.

### Outlook (neu) und Outlook im Web

1. **Ordner anlegen:** Rechtsklick auf *Ordner* › *Neuen Ordner erstellen* › `Jobmails`.
2. **Regel anlegen:** Zahnrad ⚙ *Einstellungen* › *E-Mail* › *Regeln* › *Neue Regel hinzufügen*.
3. **Bedingung:** *Absender* (oder *Von*) › enthält › `stepstone.de`. Weitere Bedingungen mit *Bedingung hinzufügen*.
4. **Aktion:** *In Ordner verschieben* › `Jobmails`. Speichern.

### Absender als Startpunkt zum Abschreiben

| Quelle | Absender enthält |
|---|---|
| StepStone | `stepstone.de`, `stepstone.com` |
| LinkedIn (Job-Alerts) | `linkedin.com` |
| XING (Job-Alerts) | `xing.com` |
| JobLeads | `jobleads.de`, `jobleads.com` |
| freelance.de | `freelance.de` |
| Indeed | `indeed.com`, `indeed.de` |
| Arbeitsagentur | `arbeitsagentur.de` |

### Was **nicht** in den Ordner gehört

- **Persönliche Post** — auch nicht „nur kurz zum Testen“.
- **Antworten von Firmen auf deine Bewerbungen.** Sie gehören nicht in den Alert-Ordner, sondern kommen mit *An PBP senden* oder über den
  Watch-Folder gezielt zur richtigen [Bewerbung](Tab-Bewerbungen).
- **Alles von LinkedIn und XING, was kein Job-Alert ist** (Einladungen, Nachrichten). Beide Absender verschicken auch das; nimm in der Bedingung
  zusätzlich ein Wort aus dem Betreff (`Job` oder `Stellen`), wenn dein Programm mehrere Bedingungen verknüpfen kann.

### Ergebnis kontrollieren

1. Im Mail-Programm: Liegen im Ordner nur Jobmails? Stichprobe von fünf Mails genügt.
2. In PBP: unter *Mail-Ordner (Add-on)* stehen pro freigegebenem Ordner die Zahlen der letzten Lesung.
3. Unter **Stellen** erscheinen neue Treffer mit der Quelle `newsletter:<Name>`. Die Mail enthält meist keine Beschreibung; PBP lädt sie später
   von der Anzeige nach, soweit das möglich ist.

## Wer liest den Ordner heute?

- **Von Hand schicken** funktioniert sofort: [Thunderbird-Add-on](https://github.com/MadGapun/PBP/tree/main/plugins/thunderbird-pbp)
  („An PBP senden“, auch für ganze Threads) und der [Watch-Folder](https://github.com/MadGapun/PBP/tree/main/plugins/watch-folder).
- Die **Zugangsschicht** für den Ordner-Scan steht (Schalter, Liste, Prüfung im Mail-Eingang `POST /api/v1/ingest/email`, Auskunft
  `GET /api/v1/ingest/mail-policy`). Ein Add-on, das freigegebene Ordner von sich aus liest, hält sich an diese Regeln — das Outlook-Add-In (#480)
  bekommt sie fertig mit. Siehe auch [Plugins](Plugins).

## Mit Claude

`mail_quelle_anzeigen` zeigt den Zustand und die Liste; `mail_quelle_einstellen` schaltet ein oder aus und verwaltet die Freigaben. **Einschalten
und den Posteingang freigeben verlangen eine ausdrückliche Bestätigung** — Claude fragt dich vorher.
