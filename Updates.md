# Updates — PBP aktuell halten

Ab **Version 1.8.0** kann PBP sich selbst aktualisieren. Das ist eine Möglichkeit, kein Zwang: **Ohne deine Wahl installiert PBP nichts.**
Es sagt Bescheid, wenn es eine neue Version gibt, und du entscheidest, wie viel PBP dir abnimmt.

Gesteuert wird alles unter **Einstellungen › Erweitert › Updates** (#1093). Die Hinweise erscheinen oben im Dashboard und führen mit
„Update-Optionen“ direkt dorthin.

> **Einmalig von Hand:** Die allererste Version mit dieser Funktion ist 1.8.0. Wer von einer älteren Version kommt, installiert 1.8.0 noch
> wie gewohnt (ZIP laden, `INSTALLIEREN.bat`, siehe [Installation](Installation)). Ab dann kann PBP den Rest selbst.
> Das automatische Aktualisieren gibt es zurzeit **nur unter Windows**; unter macOS und Linux bleibt es beim Hinweis und der Anleitung.

## Die vier Stufen

| Stufe | Was passiert |
|---|---|
| **Nur Hinweis** (Vorgabe) | PBP sagt Bescheid, wenn es eine neue Version gibt. Du installierst sie selbst. |
| **Mit einem Klick** | Der Hinweis in PBP startet das Update mit einem Klick. Du musst nichts herunterladen. |
| **Automatisch, mit Meldung** | PBP lädt und installiert selbst, sobald nichts anderes läuft, und sagt danach Bescheid. |
| **Automatisch, still** | Wie zuvor, aber ohne Meldung. Die Version steht im Verlauf und in der Seitenleiste. |

Beim ersten Update fragt PBP einmal nach („Soll PBP Updates künftig selbst installieren?“): *Ja, automatisch*, *Mit einem Klick*, *Nein, ich
mache es selbst* oder *Später*. **Später** heißt: PBP fragt erst beim **nächsten** Update wieder, nicht jeden Tag.

PBP springt immer **direkt auf die neueste Version**; Zwischenstände werden nicht einzeln installiert.

## Vorabversionen (Betas)

Eine **Vorabversion** (zum Beispiel `1.8.0-rc.3`) ist zum Ausprobieren gedacht und kann noch Fehler haben.

- **Auf einer stabilen Installation** installiert PBP **nie** eine Vorabversion von selbst, in keiner Stufe, auch nicht mit „Mit einem Klick“.
- **Auf einer Vorab-Installation** gibt es den Schalter **„Vorabversionen automatisch“** (*Einstellungen › Erweitert › Updates*, **Vorgabe aus**, #1199).
  Eingeschaltet holt die Automatik die jeweils **nächste Vorabversion derselben Linie** (rc.3 → rc.4), mit denselben Prüfungen wie bei jedem Update:
  Prüfsumme, Signatur, Selbsttest; umgeschaltet wird erst danach, die bisherige Version bleibt zum Zurückschalten liegen. Einen Linienwechsel
  (1.8 → 1.9) gibt es nie von selbst, und eine stabile Installation wird nie auf eine Vorabversion gezogen. Im Chat:
  `update_einstellungen_setzen(vorab=1)` — setze es erst, nachdem du es gesagt hast. **Das Umschalten fragt die Quelle gleich neu** (#1226):
  nach dem Einschalten steht die Antwort da, ohne dass du „Jetzt prüfen“ klicken musst; nach dem Ausschalten verschwindet „Jetzt installieren“ für eine Vorabversion.

Wer eine Vorabversion nutzt und eine neuere erscheint, sieht das an drei Stellen (#1179, #1221):

- **Seitenleiste:** „Neue Vorabversion verfügbar: v…“. Ein Klick führt zu Einstellungen › Erweitert › Updates; wo das Auto-Update nicht eingerichtet ist (macOS, Linux), öffnet er die Veröffentlichung auf GitHub.
- **Einstellungen › Updates:** statt „Aktuell“ steht „Neue Vorabversion: v…“, darunter eine Karte mit dem Grund (ohne Schalter: „PBP installiert eine Vorabversion nur, wenn du es einschaltest“;
  mit Schalter und anderer Linie: „PBP wechselt die Versionslinie nie von selbst“; mit Schalter, aber ohne eine Prüfung, die ihn kennt:
  „steht erst nach der nächsten Prüfung fest — klicke auf „Jetzt prüfen““), drei Schritten und den Knöpfen **ZIP herunterladen** und **Veröffentlichung ansehen**.
- **Dashboard:** derselbe Hinweis oben, wenn nichts Dringenderes ansteht.

So kommst du von Hand an sie: ZIP herunterladen und entpacken, im Ordner `INSTALLIEREN.bat` doppelklicken (einfach drüberinstallieren, deine Daten bleiben erhalten, vorher
legt der Installer eine Sicherung an), danach PBP und Claude Desktop neu starten. „Jetzt prüfen“ fragt beide Auskünfte neu. Wartet die neue Vorabversion nach einer
Installation von Hand nur noch auf den Neustart, steht dort „Neustart nötig“ und nicht „Neue Version“. Ist die lokale KI aktiv, nennt auch [Elwosa](Elwosa) eine neue
Version, einmal je Version und mit einem Link zu den Veröffentlichungsnotizen.

## Was bei einem Update geschieht

1. PBP lädt das Update-Paket von der offiziellen Veröffentlichungsseite auf GitHub. **Die Adresse ist fest im Programm eingebaut**; eine andere
   Quelle nimmt PBP nicht an. Es kommen nur **stabile** Versionen der eigenen Linie in Frage; eine Vorabversion nur auf einer Vorab-Installation mit dem Schalter „Vorabversionen automatisch“.
2. Das Paket wird geprüft: Die **Prüfsumme** (SHA-256) muss stimmen, und die **Signatur** muss stimmen: jedes Update ist vom Entwickler
   mit einem geheimen Schlüssel unterschrieben (Ed25519), und PBP kennt zwei fest eingebaute öffentliche Schlüssel dazu (Haupt- und Notfallschlüssel).
   Passt eines von beidem nicht, wird nichts installiert.
3. Entpackt wird in einen **Arbeitsordner neben der laufenden Version**. Die laufende Version wird nicht angefasst.
4. Die neue Version macht dort einen **Selbsttest**. Erst wenn er besteht, kommt sie nach `versions\<Nummer>` im Programmordner, und PBP
   schaltet um (ein einziger kleiner Schritt am Schluss).
5. Die neue Version gilt **nach dem nächsten Neustart**. So geht er (die Updates-Seite zeigt dieselben drei Schritte):
   1. Schließe das schwarze Fenster „PBP Bewerbungs-Portal“, falls es offen ist. Das ist das Dashboard.
   2. Beende Claude Desktop ganz: Rechtsklick auf das Claude-Symbol unten rechts in der Taskleiste › *Beenden*. Das Fenster zu schließen reicht nicht.
   3. Starte Claude Desktop und danach „PBP Bewerbungs-Portal“ vom Desktop neu.

   Bis dahin läuft alles wie bisher; die Seitenleiste sagt „Neustart nötig für vY“, und auf der Updates-Seite steht „Ab dem nächsten Neustart: vY“
   (ohne „Aktuell“ daneben, denn es steht ja noch etwas aus).

Die Automatik startet **nie neben anderer Arbeit** (zum Beispiel einer laufenden Jobsuche). Deine Daten bleiben, wo sie sind; vor einem Schema-Upgrade
legt PBP wie immer eine Sicherung an.

## Wenn etwas schiefgeht

- **Die neue Version startet nicht:** PBP schaltet **von selbst auf die vorige zurück** und sagt es („Version X ließ sich nicht starten – PBP
  läuft wieder mit Version Y“). Das kann am Update liegen oder an etwas auf deinem Rechner (zum Beispiel einer gesperrten Datenbank). PBP versucht dieselbe Version nicht von selbst
  noch einmal; unter *Einstellungen › Updates* steht **Erneut versuchen** bereit, nach einer Rückfrage.
- **PBP lief plötzlich auf einer älteren Version, obwohl du nichts getan hast:** Bis 1.8.0 konnte ein altes, hängendes PBP den Anschluss
  8200 festhalten; zwei Starts daran zählte PBP als Fehlstart und schaltete zurück. Ab 1.8.1 passiert das nicht mehr. Die gewünschte Version wählst du
  unter *Frühere Versionen* mit **Beim nächsten Start nutzen** oder installierst sie wie unten von Hand.
- **Das Update bricht ab:** Die bisherige Version läuft unverändert weiter. Der Hinweis bietet „Erneut versuchen“ und die Anleitung für die
  Installation von Hand.
- **„Die neue Version hat ihren Funktionstest nicht bestanden“:** Bevor PBP umschaltet, startet es die neue Version einmal zur Probe. Kommt
  diese Probe nicht rechtzeitig zurück, installiert PBP nichts, deine bisherige Version läuft weiter, und dieselbe Version wird nicht noch
  einmal von selbst versucht. **Weg:** die Version von Hand installieren. Auf der Update-Seite „Veröffentlichung ansehen“, dort das ZIP
  laden, entpacken und `INSTALLIEREN.bat` doppelklicken (einfach drüberinstallieren, deine Daten bleiben erhalten, vorher entsteht ein
  Backup). Danach PBP und Claude Desktop einmal komplett beenden und neu starten. Seit 1.8.1 beendet sich die Probe von selbst, und die
  Meldung nennt diesen Weg; scheitert sie trotzdem, schreibt PBP ins Protokoll, was die Probe bis dahin ausgab.
- **Ein Knopf der Update-Seite wird abgelehnt:** Der Hinweis nennt den Grund im Wortlaut, etwa „Ein Update läuft gerade.“ oder warum eine
  Vorabversion nicht installiert wird (#1243; bis rc.4 stand dort nur „HTTP 400“).
- **Du willst zurück:** Unter *Frühere Versionen* steht, welche Versionen noch da sind. Der Knopf **Beim nächsten Start nutzen** wählt eine davon; PBP bleibt dann
  bewusst dort und installiert nicht von selbst wieder die neuere. Der Knopf bietet jede installierte Fassung an, auch eine **neuere** als die vorgemerkte
  (wer zurückgegangen ist und doch wieder nach vorn will): im Verlauf steht dann „Umgeschaltet“ statt „Zurückgeschaltet“, die Rückfrage sagt die Richtung
  (#1229), und die gewählte Fassung gilt nicht mehr als zurückgenommen.
- **Windows „Apps & Features“:** den Eintrag legt der Installer an; nach einem Auto-Update gleicht PBP ihn **beim Start** mit der laufenden Fassung ab (#1228), damit
  dort nicht dauerhaft die Fassung der Erstinstallation steht. Es wird nur ein vorhandener Eintrag geändert und nur die Anzeige der Fassung.
- **Die Datenbank ist neuer als das Programm** (nach einem Zurückschalten): Das ältere Programm **schreibt dann nichts mehr** und sagt es
  deutlich, statt Daten zu beschädigen.

## Einstellungen im Einzelnen

- **Frühere Versionen behalten:** 1 bis 10, Vorgabe **3**. Sie liegen im Programmordner (nicht bei deinen Daten) und kosten Platz; das
  Aufräumen steht unter [Speicher & Downloads](Speicher-und-Downloads).
- **Nach einer Installation von Hand:** Wer das ZIP lädt und `INSTALLIEREN.bat` startet, hinterlässt das ZIP und den entpackten Ordner. Der
  Installer kann beides am Ende löschen: *Fragen* (Vorgabe), *Immer löschen*, *Nie löschen*.
- **Verlauf:** Jede Installation mit Version, Ergebnis und Prüfsumme.

## Mit Claude

Claude kennt vier Werkzeuge dazu: `update_status` (Stand und Hinweis), `update_einstellungen_setzen` (Stufe, Anzahl früherer Versionen),
`update_jetzt_installieren` und `update_zurueckschalten`. `update_jetzt_installieren` **fragt erst nach** und installiert nur mit deiner Bestätigung
(`bestaetigt=True`); dasselbe gilt für `update_einstellungen_setzen`, wenn eine der automatischen Stufen gewählt wird. `update_zurueckschalten` stellt
nur um, was noch auf der Platte liegt, und **fragt ebenfalls nach**: ohne deine Bestätigung (`bestaetigt=True`) ändert es nichts.
Ist eine Version schon einmal nicht gestartet, nennt `update_jetzt_installieren` den Grund und versucht sie erst nach deinem Ja erneut.

## Für Entwickler

Aufbau, Startbaustein und Rückfall, Sicherheitsprüfungen und die Gegenprobe (Mutationstest) stehen in [Architektur](Architektur#auto-update-v180)
und im Abschnitt „Auto-Update“ der `CLAUDE.md`. Das Update-Archiv baut `scripts/build_update_archive.py` beim Release; es hängt als
`pbp-update-X.Y.Z.zip` samt `SHA256SUMS` und `SHA256SUMS.sig` an der Veröffentlichung. Signiert wird dabei automatisch mit
dem Schlüssel des Release-Rechners (`scripts/update_schluessel.py`); das Release-Tor prüft vorher, dass er da ist, passt und gesichert ist.
Anwender brauchen keinen Schlüssel. Fehlen die Dateien, meldet PBP „Das automatische Update dafür ist noch nicht bereit. Du kannst sie von Hand installieren.“ — kein Schaden,
nur kein Auto-Update.
