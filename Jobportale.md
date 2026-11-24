# Jobportale

PBP hat **35 Jobportale konfiguriert**. Du brauchst fuer die meisten
keinen Account — Quellen sind oeffentlich zugaenglich. Ausnahmen sind
LinkedIn und XING (Cookie-basiert) sowie einige Workday-Tenants
(Direkt-URL).

> **Wichtig:** Tote oder schweigsame Quellen werden NICHT heimlich
> entfernt. Sie bleiben ausgegraut sichtbar mit Auto-Reactivate-Backoff
> (24h/48h/72h/168h). So weisst du wo der Chrome-Extension-Workaround
> noch gebraucht wird.

## Wenn eine Quelle nur noch Fehlerseiten bekommt (ab v1.8.12)

Manche Jobportale ändern ihre Adressen oder sperren automatische Abrufe.
Früher sah PBP davon nichts: Die Quelle lieferte einfach keine Treffer und
wurde nach fünf solchen Läufen still abgeschaltet. Jetzt gilt:

- **Fehlerseiten sind Fehler.** Bekommt eine Quelle bei jedem Abruf nur eine
  Fehlerseite (etwa „Seite nicht gefunden“ oder „Zugriff verweigert“), steht
  das in der Quellen-Diagnose, mit der Art des Fehlers. Eine einzige
  brauchbare Antwort genügt, damit nichts als Fehler zählt.
- **Abgeschaltete Quellen bekommen eine neue Chance.** Hat PBP eine Quelle
  wegen einer Fehlerserie abgeschaltet, versucht es sie einmal je Woche
  erneut. Liefert sie wieder, ist sie zurück. Quellen, die **du** abgeschaltet
  hast, bleiben aus.
- **Quellen nur für den Browser laufen nicht automatisch.** SOLCOM sperrt
  automatische Abrufe, Kimeta verbietet sie. Beide nutzt du im Browser
  (Claude öffnet dir die Suche dort); die Suche zählt sie nicht als still.
- **Adzuna braucht einen Zugangsschlüssel.** Ohne Schlüssel steht dort
  „nicht eingerichtet“ statt „keine Treffer“.

Was du tun kannst: Auf der Karte jeder Quelle zeigt ein Etikett den
Zustand, etwa „Fehler“ oder „Geblockt“; fährst du mit der Maus darüber,
siehst du den Grund. Steht dort längere Zeit ein Fehler, sag Claude
„Prüf meine Jobquellen“.

## Wenn die Suche auf „läuft“ stehen bleibt (v1.7.141, #1118)

Ein Suchlauf, der länger als sein Zeitlimit keine Rückmeldung gibt und
nicht mehr arbeitet, gilt als abgebrochen: beim Start der nächsten Suche,
in der Laufanzeige des Dashboards, beim Neustart und bei
`jobsuche_status`. Er wird mit Grund abgeschlossen und blockiert keinen
neuen Start. Ein langer LinkedIn-Lauf meldet sich bis zu 20 Minuten nicht
und gilt so lange nicht als tot.

Bis v1.7.141 konnte ein toter Lauf jede weitere Suche verhindern. Beim
ersten Start nach dem Update auf v1.7.140 hielt die Entfernungs-Nachrechnung
die Datenbank lange gesperrt. Sie fragt jetzt erst alle Orte ab, speichert
danach kurz und wartet, bis eine laufende Suche fertig ist.

## Ohne Netz startet keine Suche (v1.7.148, #1141)

Vor dem Start fragt PBP mehrere Server an. Antwortet keiner, endet der Start
mit „kein Netz“: bei Claude (`jobsuche_starten` → Status `kein_netz`), im
Dashboard (Statuscode 503 mit der Meldung) und in der Automatik (Eintrag im
Protokoll, nächster Versuch beim nächsten Takt). Fällt das Netz während eines
Laufs aus und kommt nichts zurück, endet der Lauf als Fehler „kein Netz“, und
keine Quelle wird als gescheitert gebucht. Eine pausierte Quelle bekommt bei
einem Lauf keinen Fehler mehr gebucht; ihre Statuszeile sagt „pausiert (wird
später erneut geprüft)“.

Bis v1.7.147 lieferten die Quellen ohne Netz „ok, null Treffer“; nach fünf
solchen Läufen waren sie pausiert. Wer das erlebt hat, findet seine Quellen
unter *Einstellungen › Quellen* wieder und kann sie dort mit einem Klick
aktivieren.

Gefragt werden vier Ziele: `api.github.com`, `www.arbeitsagentur.de`,
`www.google.com` und `www.cloudflare.com`; jede HTTP-Antwort, gleich mit
welchem Status, zählt als „Netz da“. Sperrt eine Firewall alle vier, lässt
sich die Prüfung mit der Umgebungsvariablen `PBP_NETZ_PRUEFUNG=0`
abschalten; die Suche verhält sich dann wie bis v1.7.147.

## Ein Startweg für die Jobsuche (v1.7.140, #1096, #1085)

- Claude (`jobsuche_starten`), der Knopf im Dashboard und die Automatik
  starten die Suche über denselben Weg: gleiche Quellen, Browser-Quellen,
  Warnung bei Stellentypen ohne Quelle und derselbe Nachlauf.
- Lange LinkedIn-Läufe werden nicht mehr nach 10 Minuten als Fehler
  markiert; die Frist richtet sich nach den Quellen des Laufs.
- Der LinkedIn-Anzeigentext kommt ohne Gehaltskasten und ohne
  Ansprechperson.

## Eine Quelle abwaehlen — und ihre Stellen entfernen (v1.7.126, #1075)

Wer eine Quelle abwaehlt, bekommt im Dashboard die Frage **"Auch
entfernen?"**, sobald die Quelle Stellen im Bestand hat. Ueber Claude:
`stellen_entfernen_nach_quelle(quelle='hays')` zeigt erst die Vorschau,
mit `dry_run=False` wird geloescht.

Entfernen ist nicht Aussortieren: eine aussortierte Stelle zaehlt weiter
in Statistik, Ablehnungsmustern und den Schwellen-Stufen. **Es bleiben**
Stellen mit Bewerbung und Stellen, die eine **gewaehlte** Quelle ebenfalls
gefunden hat. Fundstellen, Verknuepfungen und Kontakt-Verweise gehen mit,
die Kontakte selbst bleiben.

## Remote bei JobSpy-Treffern (v1.7.126, #1072)

JobSpy meldet `is_remote`, sobald "remote" irgendwo im Text steht — auch
bei "bis zu 50 % remote". PBP entscheidet jetzt selbst auf dem ganzen
Anzeigentext: Anteile unter 100 % und Homeoffice als Angebot sind
**hybrid**, und die Entfernung zaehlt. "Bundesweit" ist kein
Remote-Signal. Ohne Textbeleg wird ein JobSpy-Hinweis ebenfalls `hybrid`.

## Wenn eine Quelle nichts liefert (v1.7.51, #995)

PBP unterscheidet jetzt zwei Faelle, die vorher gleich aussahen:

| In der Diagnose | Was los ist |
|---|---|
| **liefert nichts** | Die Boerse antwortet nicht, blockt oder ist leer. Nach fuenf solchen Laeufen schaltet PBP sie ab. |
| **liefert, aber nichts Passendes** | Die Boerse arbeitet einwandfrei — sie hat nur nichts, was zu deinen Suchbegriffen passt. **Kein Defekt, keine Abschaltung.** |

Der zweite Fall trifft vor allem Boersen mit globalem Zuschnitt: sie
liefern hunderte Stellen, aber keine im deutschsprachigen Raum und keine
in deinem Fachgebiet. Ob eine solche Quelle eingeschaltet bleibt,
entscheidest du — vorher wurde sie dir stillschweigend abgeschaltet.

> Bis v1.7.50 stand in der Diagnose bei zwoelf Quellen eine Zahl, die
> bereits durch deren eigenen Stichwort-Filter gelaufen war. Deshalb
> sahen beide Faelle wie **0 Treffer** aus. Die Zahlen fuellen sich beim
> naechsten Suchlauf; bis dahin steht dort nichts — und das heisst
> "noch nicht gemeldet", nicht "null".


## Wenn eine Quelle plötzlich nichts mehr liefert (Stand v1.7.11)

Der häufigste Grund ist kein Bot-Block, sondern eine **abgeschaltete
API-Version**. Im August 2026 traf das die Bundesagentur für Arbeit: Die
Suche lief auf `pc/v4/jobs`, dieser Endpunkt antwortet seither mit
HTTP 404. Da ausgerechnet diese Quelle die meisten Treffer liefert, fiel
der größte Teil der automatischen Suche wochenlang aus.

Seit v1.7.11 läuft die Suche auf **v6**. Die Detail-Abfrage (der
Volltext einer Anzeige) bleibt bewusst auf **v4** — v5 und v6 antworten
dort mit 403.

### Warum das so lange unbemerkt blieb

Der Health-Check prüfte **denselben** toten Endpunkt wie die Suche. Er
meldete also konsistent dasselbe — nur eben beide falsch. Ein Prüfer, der
dieselbe Adresse abfragt wie das Geprüfte, kann einen Ausfall nicht
sichtbar machen; er bestätigt ihn nur. Beide zeigen jetzt auf dieselbe
Version, und ein Test hält sie zusammen.

Zusätzlich in Arbeit (#808): Der Health-Check wertet HTTP 200 pauschal
als „lebt". Das ist zu wenig — eine migrierte Seite kann mit 200 und
einer leeren HTML-Seite antworten, eine Firmen-Schnittstelle mit 200 und
null Stellen. Künftig soll er prüfen, ob **plausibel Stellen** ankommen.

### Was du selbst tun kannst

Wenn eine Quelle verdächtig still ist:

> *„Wie geht es meinen Quellen?"*

Claude ruft `quellen_health_check()` und `scraper_diagnose()`. Meldet eine
Quelle über Wochen 0 neue Treffer bei grünem Status, lohnt ein Blick in
die API-Dokumentation des Anbieters — genau dieser Fall lag hier vor.


## Defekte Quellen — Nachmessung 14.09.2026 (B53)

Sieben Quellen standen seit August als defekt. Neu gemessen ueber alle
Zugaenge (JSON-Schnittstelle, RSS, eingebettete Seitendaten, echter
Browser). Was liefert, kommt zurueck; was nicht liefert, bleibt ausgegraut
— mit Datum und Befund, damit die Frage spaeter wieder pruefbar ist.

| Quelle | Befund 14.09.2026 | Status | Weg heute |
|---|---|---|---|
| `gulp` | Die Projektsuche holt ihre Treffer ueber eine offene Such-Schnittstelle (POST `projects/search`), ohne Anmeldung. 100 Projekte bei zwei Begriffen, 97 mit Ort | ✅ seit v1.7.106 | automatisch |
| `workable` | Oeffentliche Stellensuche mit JSON-Schnittstelle, voller Anzeigentext. Die alte Firmen-Schnittstelle antwortet leer oder 404 — sie war der tote Weg. 61 Stellen bei zwei Begriffen | ✅ seit v1.7.106 | automatisch |
| `heise_jobs` | Die Suchtreffer laedt die Seite erst im Browser nach: ohne Browser eine leere Huelle, und die Datenroute antwortet mit HTTP 500. Die 60 Links, die v1.7.106 hier als Stellenkarten nannte, sind Linklisten der Startseite (berichtigt v1.7.107) | ❌ ausgegraut | Chrome-Extension (`jobs.heise.de/search?q=<Begriff>`) |
| `freelance_de` | Die Suche ist eine App-Huelle; die Stichwort-Seiten (`/<Begriff>-Projekte`) tragen 20 Projektkarten je Seite mit Firma, Ort und Datum. 120 Projekte bei zwei Begriffen in rund 20 s | ✅ seit v1.7.107 | automatisch |
| `praktikum_de` | RSS entfernt (404). Gesucht wird ueber das Formular, das Ergebnis liegt in der Sitzung. Die Boerse traegt 24 Angebote, das Stichwort filtert nur darin — also eine Suche ueber alles statt einer je Begriff (sonst HTTP 429). Firma und Datum von der Detailseite (Microdata) | ✅ seit v1.7.107 | automatisch |
| `meinestadt` | Automatische Abrufe bekommen HTTP 403; im echten Browser laedt die Suche normal | ❌ ausgegraut | Chrome-Extension |
| `workday_dax` | Die Adressen loesen wieder auf, die Schnittstelle antwortet mit 422, die Karriereseite leitet auf eine Workday-Fehlerseite | ❌ ausgegraut | Karriereseite der Firma direkt; aktuelle Adressen noetig |

> **Lehre aus B53:** Die GULP-Schnittstelle stand nicht als Zeichenkette
> im JavaScript der Seite — gefunden hat sie erst der Netzwerk-Mitschnitt
> eines echten Browsers. Und bei Workable war nicht die Quelle tot,
> sondern der Weg, den der Adapter nahm.
>
> **Nachtrag v1.7.107:** Der erste Heise-Befund war falsch. Gezaehlt
> waren Links, die wie Stellenadressen aussahen — es waren Linklisten.
> Eine Zahl passender Links ist keine Zahl von Karten; eine Karte gehoert
> geoeffnet, bevor sie gezaehlt wird.

## Health-Stand 2026-06 (aus laufendem System)

Stand der Quellen aus `scraper_diagnose`:

| Quelle | Status | Letzter Erfolg | Hinweis |
|---|---|---|---|
| `arbeitnow` | ✅ aktiv | 2026-05-30 | 100% Erfolgsrate |
| `bundesagentur` | ✅ aktiv | 2026-05-30 | 83% — gelegentlich Timeout |
| `greenhouse` | ✅ aktiv | 2026-05-30 | 89% |
| `hays` | ✅ aktiv — seit v1.7.109 mit vollstaendigem Anzeigentext (bis v1.7.108 bei 500 Zeichen gekappt, #1048) | 2026-05-30 | 100% |
| `jobspy_indeed` | ✅ aktiv | 2026-05-30 | 80% |
| `stellenanzeigen_de` | ✅ aktiv | 2026-09-13 | 25 Karten je Suchbegriff, jede mit Firma und Ort — seit v1.7.101 aus der Reihenfolge der Karte statt aus Klassennamen, und fuer JEDEN Begriff statt nur den ersten (#1040). Die Region laesst sich nicht einschraenken (gemessen); gleichnamige Anzeigen teilen sich noch eine Kennung (B50) |
| `ferchau` | ✅ aktiv | 2026-08-18 | 25 Stellen/Abruf, alle mit Detail-URL und echter Gehaltsspanne (#925) |
| `freelancermap` | ✅ aktiv | 2026-11-08 | Liest seit 1.8.3 die Ergebnisliste direkt von der Suchseite (drei Suchbegriffe in rund 4 s statt über 30, Volltextsuche); vorher brach der Lauf nach 90 s ab und verwarf alles (#1302). Fällt die Quelle aus, nennt der Health-Check den Grund, und sie steht im Auftrag für die Browser-Suche. Projekte sind immer Freelance |
| `gulp` | ✅ aktiv | 2026-09-14 | 100 Projekte bei zwei Suchbegriffen, 97 mit Ort — ueber die offene Projektsuche statt drei geratener Adressen (v1.7.106, B53) |
| `freelance_de` | ✅ aktiv | 2026-09-14 | 120 Projekte bei zwei Suchbegriffen, alle mit Firma und Datum — ueber die Stichwort-Seiten statt Kategorieseiten mit zwei Karten (v1.7.107, B53) |
| `praktikum_de` | ✅ aktiv | 2026-09-14 | Alle 24 Angebote der Boerse, die ersten zehn mit Firma und Anzeigentext — ueber das Suchformular, der RSS-Feed ist entfernt (v1.7.107, B53) |
| `heise_jobs` | ❌ defekt | 2026-04-23 | Nachgemessen 14.09.2026: Treffer nur im Browser, ohne Browser antwortet die Datenroute mit 500 — Chrome-Extension (B53; der Befund "Karten im HTML" aus v1.7.106 ist berichtigt) |
| `ingenieur_de` | ✅ aktiv | 2026-09-14 | 15 Karten je Suchbegriff, jede einmal mit Firma und Ort — seit v1.7.104 ueber den gemeinsamen Kartenleser mit Jobware (#1042); vorher stand jede Stelle 2-4-mal ohne Firma in der Liste. Pfad `/jobs` seit v1.7.19. Seit v1.7.108 ohne HTML-Kommentare in Titel, Firma und Ort; verfaelschte Stellen aus v1.7.104-107 heilt der naechste Suchlauf (#1041). Suche noch bundesweit |
| `kimeta` | ❌ defekt | 2026-04-23 | SSR-HTML nur Kategorien |
| `monster` | ❌ defekt | nie | Connect-Timeout |

> **Lehre aus #926 (18.08.2026):** Bevor ein Adapter als kaputt gilt,
> muss er mit KORREKTEN Parametern gelaufen sein. Vier Freelance-Quellen
> galten als tot — eine davon war voellig intakt und scheiterte nur an
> einer Fallback-Liste mit Slug-Fragmenten statt URLs. Der Fallback
> greift ausgerechnet bei frischen Profilen ohne Suchkriterien.
>
> **Lehre aus #925 (18.08.2026):** `ferchau` stand monatelang als defekt,
> obwohl die Seite durchgehend 25 Stellen pro Abruf auslieferte. Der
> Adapter suchte JSON-LD im DOM — dort steht nur ein
> `Organization`-Block. Die Stellendaten liegen **escaped im
> SSR-Hydration-Payload** der Seite. Moderne SPA-Karriereseiten liefern
> so aus; der Helfer `job_scraper/hydration.py` deckt das jetzt ab und
> ist auf weitere stumme Quellen anwendbar.
>
> Zweiter Stolperstein derselben Quelle: die Titel enthalten
> **Soft-Hyphens mitten im Wort** (`Syste­m­admi…`). Ohne
> Bereinigung matcht kein einziges Keyword — der Titel sieht dabei fuer
> das Auge voellig normal aus. Von 25 Stellen kamen so nur 7 durch den
> Filter.
| `solcom` | ❌ defekt | 2026-04-23 | Anti-Bot HTTP 403 |
| `stepstone` | ⚠️ Timeout | 2026-04-23 | Bot-Block, manuell via Chrome-Extension |
| `jobspy_linkedin` | ⚠️ silent | nie | 9 Fehler-Serie |
| `indeed` | ⚠️ silent | nie | Timeout |
| `freelancermap` | ⚠️ 33% | 2026-05-05 | 5 Fehler-Serie |
| `jobspy_glassdoor`, `jobspy_google` | ⛔ auto-deaktiviert | — | nach 5+ silent-Laeufen |
| `jobware` | ✅ repariert | 2026-09-14 | 20 Karten je Suchbegriff statt 1-2, Titel, Firma und Ort korrekt (v1.7.104, #1041). War nach stillen Laeufen auto-deaktiviert — die Ursache war der Adapter, nicht die Quelle. Seit v1.7.108 ohne HTML-Kommentare in Titel, Firma und Ort (v1.7.104-107 lasen sie mit, die Kennung passte danach zu keiner gespeicherten Stelle); der naechste Suchlauf heilt den Bestand (#1041). Suche noch bundesweit |
| `xing` | ⛔ deprecated | — | Bot-Block-Wall, Chrome-Extension nutzen |
| `linkedin` | 🔑 wartet auf Login | — | seit v1.7.42 wieder nutzbar — siehe unten |

### Firma, Ort und Region (v1.7.128)

- **Nachladen fuellt Firma und Ort.** Traegt eine Detailseite ein
  `JobPosting` mit Arbeitgeber und Arbeitsort (stellenanzeigen.de,
  Jobware, ingenieur.de), ergaenzt jedes Nachladen fehlende Angaben,
  berechnet die Entfernung und bewertet neu. Vorhandenes wird nie
  ueberschrieben. Fuer den Altbestand:
  `beschreibungen_nachladen_bestand(umfang='ohne_firma_ort')`.
- **Region.** Mit einer Region in den Suchkriterien fragen Jobware und
  ingenieur.de zuerst dort und danach bundesweit (gemessen 25.09.2026:
  Jobware 15 von 20 Treffern in der Region statt 2 von 20; ingenieur.de
  filtert mit Region eng, deshalb zusaetzlich statt stattdessen).
  stellenanzeigen.de wertet eine Region nicht aus (gemessen 13.09.2026).


→ **Effektiv 6 produktive Quellen** aus 35 konfigurierten. **Workaround:** Chrome-
Extension fuer LinkedIn/XING/Stepstone, manuelle `stelle_manuell_anlegen`
fuer alles andere.

> **Aktiver Probe-Check** via `quellen_health_check` deckt nur einen Teil
> der 35 Quellen ab und nutzt teilweise veraltete Endpoints (gibt z.B.
> Bundesagentur als „unreachable" obwohl der Production-Scraper laeuft).
> Verlasse dich primaer auf `scraper_diagnose` fuer den realen Stand.

## Wenn eine Quelle „nichts liefert" (v1.7.44, #813)

Bei der Quellenpflege am 08.09.2026 standen sieben Quellen automatisch
abgeschaltet, jeweils mit "5 stille Laeufe in Serie". **Eine davon
lieferte in Wahrheit 20 Stellen.**

Der Abruf klappte, das Auslesen nicht: die Quelle hatte ein Feld
umgebaut, PBP stolperte ueber den ERSTEN Datensatz und gab daraufhin
eine leere Liste zurueck — fuer alle zwanzig. Von aussen sah das aus wie
ein leerer Markt.

**Warum das so lange unentdeckt blieb:** der Fehler erzeugt Leere, die
Leere erzeugt die Abschaltung, und die Abschaltung sorgt dafuer, dass
der Fehler nie wieder auffaellt.

### Was sich geaendert hat

| Vorher | Seit v1.7.44 |
|---|---|
| Ein unlesbarer Datensatz nullte die ganze Quelle | Er kostet einen Datensatz; kippen mehr als die Haelfte, meldet PBP einen Feldumbau |
| Abgeschaltete Quellen liefen nie wieder | Zum faelligen Termin laufen sie als Probe mit (24 h, dann 48/72/168) |
| Der letzte Fehler blieb fuer immer stehen | Ein erfolgreicher Lauf loescht ihn |
| "Nicht pruefbar" zaehlte als "nicht erreichbar" | Eigene Kategorie — ueber diese Quellen sagt der Check nichts |

### Was das fuer dich heisst

Steht eine Quelle auf "abgeschaltet", ist das ab jetzt eine Aussage mit
Verfallsdatum: PBP versucht es von selbst wieder. Und wenn eine Quelle
antwortet, aber nichts Lesbares liefert, steht das im Log als das, was
es ist — ein Feldumbau an der Quelle, keine Marktlage.

**Bekannte Grenze:** bei einigen Quellen ist die als "Rohtreffer"
ausgewiesene Zahl schon nach Suchbegriffen gefiltert. Dadurch sehen
"liefert nichts" und "liefert nichts Passendes" gleich aus. Erfasst
als #995.

## Was der Suchlauf in welcher Reihenfolge tut (v1.7.118, #1057)

Die Reihenfolge ist nicht beliebig, und zwei Schritte haengen wirklich
aneinander:

1. **Doppelte zusammenlegen**, Gehalt und Anstellungsform erkennen.
2. **Altersfilter** — eine Anzeige von vor Monaten faellt hier heraus.
   Er braucht weder Score noch Entfernung.
3. **Harter k.o. markieren** — Ausschluss-Begriff (#762) oder Ort
   ausserhalb des Rechtsraums (#996). Reine Textarbeit, kein Netz.
4. **Geocoding** fuer alles, was uebrig bleibt.
5. **Score** — er liest die Entfernung, muss also nach dem Geocoding
   kommen (#1034).
6. Schwelle, Aufraeumen, Automatik.

**Warum das dasteht.** Bis v1.7.117 lief das Geocoding an Stelle 2, also
ueber die rohen Treffer: PBP fragte einen fremden Dienst nach Orten von
Stellen, die es zwei Schritte spaeter wegwirft. Gemeldet wurde es ueber
die Laufkarte, die "3540/4536 Standorte" zeigte, waehrend der ganze
Bestand des Profils 2692 Stellen umfasste — mehr Standorte in EINEM
Lauf, als es Stellen gibt.

Stellen mit hartem k.o. werden uebersprungen. Sie bleiben in der Liste
und werden im Filtertrichter weiter gezaehlt: gespart wird die
Netzabfrage, nicht die Buchfuehrung.

**Die Zahl auf der Laufkarte meint jetzt die Orte.** Gefragt wird der
Dienst je ORT, und derselbe Ort kommt vielfach vor — in einem Bestand
tragen 2458 Stellen mit Ort nur 501 verschiedene Ortsangaben, die
haeufigste 918-mal. Die Karte nennt deshalb beides: *"Geocoding: 501
verschiedene Orte aus 2458 Stellen (~9 Min)..."*. Die alte Rechnung sagte
fuer denselben Lauf 75 Minuten voraus.

## LinkedIn ueber JobSpy: langsam ist nicht ausgefallen (v1.7.120, #1038)

`jobspy_linkedin` schickt jeden Suchbegriff einzeln an LinkedIn, und JobSpy
wartet zwischen zwei Ergebnisseiten bewusst einige Sekunden. Gemessen: rund
12 Sekunden je Begriff — bei 44 Begriffen also etwa acht Minuten.

Bis v1.7.119 galt auch fuer diese Quelle das gemeinsame Zeitbudget der
schnellen Quellen (rund drei Minuten). Das Ergebnis: LinkedIn fand ueber
1.000 Stellen, PBP hatte die Quelle zu diesem Zeitpunkt laengst als
`server_weg` verbucht, **warf die Treffer weg** und pausierte sie nach fuenf
Laeufen. Die Diagnose sagte das Gegenteil dessen, was geschah.

**Seit v1.7.120:**

* Die schnellen Quellen warten nicht auf LinkedIn. Sind sie fertig, steht im
  Fortschritt, dass LinkedIn noch laeuft und wie lange es dauern kann.
* LinkedIn hat ein eigenes Budget, das mit der Zahl der Suchbegriffe waechst
  (hoechstens 20 Minuten).
* Reicht auch das nicht, steht `zu langsam` in der Diagnose. Das ist kein
  Ausfall: keine Fehlerserie, keine Pause, keine Abschaltung.

**Berichtigt mit v1.7.121 (#1061):** hier stand, spaete Treffer wuerden
gespeichert. Das stimmte nicht — reichte das Budget auch nur um Sekunden
nicht, wurde alles verworfen; in einem gemessenen Lauf lagen 39 Sekunden
nach dem Abbruch 1.075 Stellen vor. **Seit v1.7.121:**

* Ist das Budget erreicht, haelt die Suche nach dem laufenden Begriff an,
  und alles bis dahin Gefundene wird gefiltert und gespeichert.
* PBP misst, wie lange ein Begriff bei LinkedIn dauert, und plant den
  naechsten Lauf danach (nie unter 12 Sekunden je Begriff).
* Die Diagnose nennt, wie viele Begriffe geschafft wurden und wie viele
  ins Hoechstbudget passen.

**Was bleibt:** die Treffer ueber JobSpy kommen ohne Anzeigentext. Den
Volltext liefert der Weg ueber den eingeloggten Browser (`linkedin_lauf_plan`).

## JobSpy 1.2: was sich ändert (v1.7.150, #1159)

PBP verlangt jetzt `python-jobspy` ab **1.2** (erschienen am 02.10.2026).
Bestehende Installationen ziehen beim Drüberinstallieren nach. Gemessen mit
je einer kleinen echten Abfrage: dieselben Stellen in derselben Reihenfolge,
keine leeren Pflichtfelder; LinkedIn mit 25 Treffern 11,6 Sekunden (das
Zeitbudget bleibt).

- **Ein ausgefallenes Board wird als Fehler gemeldet.** JobSpy 1.2 wirft bei
  einem ausgefallenen Board keine Ausnahme mehr, sondern schreibt nur ins
  Protokoll. Bis v1.7.149 sah PBP daraus „ok, 0 Treffer“. Jetzt liest PBP die
  Fehlermeldungen der vier JobSpy-Protokolle mit; sind alle Abfragen einer
  Quelle gescheitert und kam keine Stelle, endet die Quelle mit einem Fehler
  (Gesundheitsanzeige, automatischer Rückzug).
- **Google Jobs über JobSpy liefert nichts mehr** („Google returned no job
  data“; Google braucht jetzt JavaScript; gemessen am 02. und 12.10.2026).
  Die Quelle `jobspy_google` ist deshalb als **defekt** gekennzeichnet
  (Einstellungen › Quellen › „Defekte Quellen“, mit Grund und Weg): sie fällt
  aus der gespeicherten Auswahl, wird beim Speichern abgelehnt und läuft in
  keinem Suchlauf mit. Der Weg über den Browser (die Quelle „Google Jobs (im
  Browser)“, `google_jobs_url`) bleibt (ab v1.8.0, #1159).
- **Gehälter von Indeed Deutschland** kommen jetzt an. PBP rechnet sie nach
  dem Zeitraum auf ein Jahr (stündlich ×2080, täglich ×260, wöchentlich ×52,
  monatlich ×12) und nur in Euro; ein unbekannter Zeitraum oder eine fremde
  Währung ergibt „kein Gehalt“ statt einer falschen Zahl.

## Google Jobs: was die Auswertung liefert (v1.7.122, #1067 — Issue wegen PII geloescht)

`google_jobs_url` gibt dir eine Suchadresse und ein kleines Skript, das
Claude im Browser ausfuehrt. Bis v1.7.121 suchte dieses Skript nach
Merkmalen, die Google im Mai 2026 hatte; inzwischen heissen sie anders.
Es fand zuletzt nur noch die **Suchreiter** der Seite und gab sie als
dreizehn Stellen namens „KI-Modus", „Bilder", „News" aus — ohne
Fehlermeldung.

Seit v1.7.122 liest es den sichtbaren Text. Pro Treffer kommen Titel,
Firma, Ort und das **Ursprungsportal** („ueber XING", „ueber LinkedIn"),
dazu der Link, wo er sich finden laesst. Das Portal ist nuetzlich: es
sagt dir, ob PBP die Stelle ueber die Originalquelle schon hat.

Findet das Skript nur Navigationselemente oder gar keinen Stellenblock,
**meldet es einen Fehler statt einer Liste**. Kommt so eine Meldung:
bitte als Issue melden — dann hat Google die Seite wieder umgebaut.

Google laedt ausserdem nur die ersten Karten; weitere kommen beim
Scrollen nach.

## Google Jobs: Remote und Ort gelten erst mit dem Original (#1184)

Eine Karte in Google Jobs zeigt Titel, Firma, Ort und manchmal ein Stichwort wie „Homeoffice“. Das ist eine Angabe **über** die Anzeige, nicht die Anzeige selbst — und Kopien auf anderen Seiten nennen oft einen anderen Ort oder ein anderes Arbeitsmodell. Ein Fall aus dem Alltag: Google nannte „Beliebiger Ort, Homeoffice“, die Originalanzeige einen Ort rund 570 km entfernt und nur „mobiles Arbeiten“. Als „remote“ angelegt, wäre die Stelle ohne Entfernungsabzug nach oben sortiert worden.

Übernimmt Claude einen Treffer aus Google, gelten **Remote und Ort erst, wenn das Original vorliegt**: die Detail-Adresse des Arbeitgebers und der Anzeigentext. Bis dahin

- steht das Arbeitsmodell auf **unbekannt**; sagt der Anzeigentext etwas dazu, gilt der Text;
- wird die **Entfernung nicht** aus dem Ort der Karte gerechnet (der Ort bleibt als Text stehen);
- sagt PBP, was zu tun ist: das Original beim Arbeitgeber suchen und nachtragen.

Trägst du Adresse und Text des Originals nach (in Claude: „trag das Original nach“; im Dashboard: Stelle bearbeiten), holt PBP Arbeitsmodell und Entfernung nach. Eine von dir gesetzte Entfernung bleibt.

### Ohne Original wird nichts angelegt (ab v1.8.0, #1184 a, e)

Ein Treffer aus Google, zu dem es **weder** die Detail-Adresse des Arbeitgebers **noch** einen Anzeigentext gibt, ist nur eine Karte. Vier von fünf Stellen eines Browserlaufs waren so
angelegt worden: „Volltext nicht abrufbar“, kein Anker, kein Weg zur Bewerbung. Ab 1.8.0 legt PBP so eine Stelle **nicht** an. Statt dessen bekommt Claude den Auftrag, das Original zu suchen,
und PBP bereitet die Suche vor:

- die **Karriereseite des Arbeitgebers** (Websuche mit Firma und Titel in Anführungszeichen), dazu StepStone, XING, LinkedIn und Indeed mit Titel, Firma und Ort;
- eine **Prüfliste**: Stimmen Titel und Firma (Muttermarke gegen Konzernunternehmen)? Der Ort steht im Original, nicht in der Karte; das Arbeitsmodell steht im Text;
- den **Folgeaufruf**: `stelle_manuell_anlegen` mit Detail-Adresse und ganzem Anzeigentext.

Eine Kopie auf einer Sammelseite (Learn4Good, JobTeaser und andere) ist kein Original. Hat die Karte **eine** der beiden Angaben (Adresse oder Text), wird sie wie bisher angelegt, mit dem Vorbehalt
oben. `force=True` legt auch eine nackte Karte an — dann ohne Anker und mit „Remote unbekannt“.

## Aussortiertes beim Anlegen (#1184)

Legt Claude eine Stelle an, die du schon einmal aussortiert hast, sagt PBP es dazu, mit dem Grund von damals. Gemeint sind: gleiche Firma und ähnlicher Titel, oder gleicher Titel am gleichen Ort unter anderem Firmennamen (zum Beispiel Muttermarke und Konzernunternehmen). Die Stelle wird trotzdem angelegt; du entscheidest, ob es dieselbe ist.

## jobtic: IT-Projekte für Freiberufler, mit eigenem Konto (#1189)

jobtic ist ein Marktplatz für IT-Projekte und Freelancer-Profile (jobtic GmbH). Die Quelle läuft wie XING und StepStone **nur über die Claude-Erweiterung in deinem eigenen Browser** — PBP kennt keine Zugangsdaten und ruft die Seite nie selbst ab.

**Was du brauchst**

- ein eigenes jobtic-Konto, im Browser angemeldet. Ohne Anmeldung siehst du die Projekte, aber keine Ansprechpartner — und die brauchst du zum Bewerben.
- Claude in Chrome, wie bei den anderen Browser-Quellen.

**Aktivieren:** Einstellungen › Erweitert › Quellen im Detail › jobtic. Der Dialog nennt das Konto und die Regeln der Seite; die Karte zeigt „Konto nötig“. jobtic wird dir nie von selbst empfohlen.

**Regeln der Seite (AGB § 5.2 und § 5.3)** — jobtic untersagt automatisiertes Auslesen und die Aufnahme von Kontaktdaten in fremde Datenbanken. Deshalb:

- Du startest die Quelle von Hand („Jobsuche mit Claude“). Claude liest je Suchbegriff höchstens zwei Ergebnisseiten, öffnet Detailseiten nur bei fachlichem Treffer und macht Pausen.
- PBP ruft jobtic-Seiten nie selbst ab. „Beschreibung jetzt nachladen“ geht dort deshalb nicht: öffne die Anzeige im Browser und füge den Text ein, oder lass Claude sie in deinem Browser lesen.
- Ansprechpartner werden nicht übernommen. Wenn du dich bewirbst, trägst du den Kontakt selbst ein. Auch aus dem Beschreibungstext streicht PBP Mailadressen und Rufnummern (Tagessätze, Zeiträume und Projektnummern bleiben); Namen erkennt es nicht, deshalb soll der Text ohne den Abschnitt zum Ansprechpartner übergeben werden.
- Nur auf deinen Wunsch: weder PBP noch Claude starten die Suche bei jobtic von selbst, auch nicht, wenn die Quelle aktiv ist und du „Jobsuche starten“ sagst. Das gilt auch für eine eigene Quelle (`custom_quelle_hinzufuegen`) auf einer jobtic-Adresse: sie wird nicht abgefragt und läuft mit denselben Regeln.
- Die Stelle bekommt die Stellenart „Freelance“. Ist der Auftraggeber nicht genannt, steht dort „Nicht angegeben“ (bei Vermittlern nennt die Seite sonst den Namen einer Person, nicht einer Firma). Zwei Projekte mit gleichem Titel bleiben zwei: PBP trennt sie über die Adresse, ein Platzhalter gilt nie als „dieselbe Firma“.

**Das Risiko liegt bei dir:** Die Folge eines Verstoßes gegen die Nutzungsbedingungen träfe dein jobtic-Konto und dein dortiges Profil, nicht PBP. Nutze die Quelle mit Maß.

## Dieselben Worte fuer jede Browser-Quelle (v1.7.121, #1060)

Nach v1.7.120 waren die Etiketten einheitlich, die Texte daneben nicht:
LinkedIn, XING und Google Jobs beschrieben den Weg jeweils anders, und
"Chrome" stand, wo der Browser gemeint war. Seit v1.7.121 steht der
gemeinsame Satz an einer Stelle und gilt fuer jede Quelle mit Browser-Zugang.
Auf der Karte steht nur zusaetzlich, was eine Quelle besonders macht.

**Dasselbe Portal zweimal:** Indeed und LinkedIn gibt es als
automatische Quelle (ueber JobSpy) und als Browser-Quelle. Beide Karten
sagen es jetzt. Wer beide aktiviert, fragt dasselbe Portal zweimal ab.
Google gibt es seit v1.8.0 nur noch als Browser-Quelle: die automatische
(ueber JobSpy) ist defekt und steht unter „Defekte Quellen“.

## Google-Jobs-Benachrichtigungen per Mail (#1068)

Im Stellenblock von Google gibt es einen **Folgen**-Knopf: Google
schickt dann taeglich neue Treffer zu deiner Suche per Mail. Das ist ein
nuetzlicher zweiter Kanal neben der Suche im Browser.

**Nur: die Mails gehen an die Adresse deines Google-Kontos**, und die
laesst sich bei Google nicht aendern. Ist das ein Gmail-Postfach, das du
sonst nicht benutzt, kommt PBP nicht heran — PBP ruft keine Mailbox ab.
Mails erreichen es auf drei Wegen: ueber das Thunderbird-Add-on, den
Watch-Ordner oder den Upload im Dokumente-Tab.

**Empfohlener Weg:** binde das Gmail-Postfach als zweites Konto in
Thunderbird ein (IMAP). Dann greift das vorhandene Add-on ohne weitere
Einrichtung, und der Absender bleibt unveraendert.

Eine Weiterleitung aus Gmail an deine Hauptadresse funktioniert
ebenfalls, aendert aber den Absender — und an dem erkennt der
Newsletter-Ingest die Quelle.

**Seit 1.8.0 entsteht daraus eine Liste von Hinweisen, keine Stelle (#1184 d).** Die Mail nennt nur Titel, Firma, Ort und Portal; ihre Links führen alle auf eine Google-Suche,
und derselbe Treffer kommt in mehreren Mails mit verschiedenen Orten (Mail: Hamburg, Anzeige: Köln). Eine Stelle, die allein aus so einer Mail entsteht, ist eine Behauptung ohne Beleg und
stand bisher bewertet mitten in der Liste. Jetzt erscheint der Treffer als **Hinweis**: Stellen › „Hinweise aus Google-Benachrichtigungen“ (eingeklappt, mit „Original suchen“ und
„Verwerfen“), und für Claude als `stellen_hinweise_verwalten`. Derselbe Treffer in mehreren Mails bleibt ein Hinweis, die Orte stehen nebeneinander. Legst du die Stelle später mit dem
Original an, ist der Hinweis erledigt; was schon eine Stelle ist, steht gleich als „angelegt“ da.

**Was PBP aus der Mail liest** (ab v1.8, siehe unten): Titel, Firma,
Ort, das **Ursprungsportal** ("ueber XING") und das
Veroeffentlichungsdatum. Das Datum ist wichtig — ein Alert liefert auch
Monate alte Anzeigen, die sonst taufrisch aussaehen. Eine Stellen-URL
kommt nicht mit: in der Mail zeigt jeder Link auf eine Google-Suche, die
oft nur die Trefferliste oeffnet. Diesen **Google-Link** traegt die
Stelle deshalb nur im Vermerk, mit genau diesem Hinweis.

Die Erkennung laeuft ueber Absender **und** Betreff — in der Mehrzahl
("10 neue Jobs fuer ...") wie in der Einzahl ("1 neuer Job fuer ...").
Googles Kontowarnungen und Zahlungsmails kommen von derselben Domain und
sind ausdruecklich ausgenommen — ein Muster auf `google.com` allein
wuerde sie als Stellen-Newsletter lesen.

**Nachbesserung #1120 (29.09.2026, Branch, kommt mit der naechsten
Beta):** Die erste Fassung war nach einer Beschreibung gebaut und las
aus neun echten Alert-Mails keinen einzigen Treffer — sechs wurden
wegen der Einzahl im Betreff nicht erkannt, und der echte Textteil hat
Leerzeilen, weiche Zeilenumbrueche im Titel und Symbol-Woerter vor Datum
und Vertragsart. Jetzt liest PBP zuerst den HTML-Teil der Mail (jedes
Feld steht dort getrennt, und nur dort haengt der Link an der Karte)
und faellt auf den Textteil zurueck. Gemessen an denselben neun Mails:
alle erkannt, alle 25 Treffer gelesen, HTML und Text in jedem Feld
gleich. Orte mit Postleitzahl oder Strassenadresse werden auf die Stadt
gekuerzt.

### Weiterverbreiter: Kopien statt Anzeigen (#1120)

Manche Seiten, ueber die Google einen Treffer meldet, spiegeln nur
fremde Anzeigen — ohne Auftrag des Arbeitgebers und ohne eigene
Inhalte. Ein Treffer ueber so eine Seite bekommt den Vermerk
**"Weiterverbreiter ... Original beim Arbeitgeber suchen (Firma)"**:

- Das Datum auf der Karte ist das Kopierdatum. PBP speichert es nicht
  als Veroeffentlichungsdatum; das bleibt **unbekannt**.
- Titel und Ort koennen vom Original abweichen. Im ersten gemessenen
  Fall nannte die Kopie die Nachbarstadt statt des Arbeitsorts und
  haengte "Job in <Ort> <Seite>" an den Titel (das entfernt PBP).
- Naechster Schritt: die Stelle auf der Karriereseite des Arbeitgebers
  suchen und von dort uebernehmen.

Die Liste steht an einer Stelle im Code (`services/weiterverbreiter.py`),
je Eintrag mit Beleg. Aufgenommen wird nur, was gemessen ist — ein
falscher Eintrag nimmt einer echten Anzeige ihr Datum. Derzeit:

| Seite | Beleg (29.09.2026) |
|---|---|
| **Move Collective Jobs** | britische Seite, spiegelt Anzeigen aus Grossbritannien, den USA und Deutschland ohne eigene Inhalte; Anzeigen von 2024 noch online |
| **LilyLifestyle Jobs** | nennt sich selbst Teil des JobBoard.com-Netzes und zeigt darueber fremde Stellen an |

Beide laufen auf derselben Miet-Software fuer Jobboersen (JobBoard.com)
und haengen dasselbe Anhaengsel an den Titel. **Eine Schnittstelle (API)
oder einen Feed bieten beide nicht**, nur E-Mail-Alerts — und selbst
eine API wuerde nur Kopien liefern. Als eigene PBP-Quelle kommen sie
deshalb nicht in Frage.

Noch nicht auf der Liste, weil nicht belegt: *German Careers* (gleiches
Titel-Anhaengsel, die Seite selbst ist nicht auffindbar). Die Browser-
Auswertung der Google-Seite (`google_jobs_url`) nennt dieselbe Liste.
Dass du die Liste kuenftig selbst im Dashboard pflegen kannst, ist als
#1125 geplant.

> **Nur in der 1.8-Linie.** Der Newsletter-Ingest ist ein
> 1.8-Feature; in 1.7 gibt es ihn nicht. Auf einer 1.7-Installation
> kommen Google-Alerts also noch nicht an. Siehe #1068.

## Wenn es eine Quelle nicht mehr gibt (v1.7.122, #1066)

Manche Portale verschwinden. Bis v1.7.121 kannte PBP dafuer nur die
Markierung *veraltet* — und die hat nicht gereicht: Monster stand seit
Februar 2026 so markiert und wurde trotzdem weiter angeboten, mit
Konto-Link, eigenem Zeitbudget und einem kopierbaren Prompt fuer Claude.
monster.de leitet inzwischen auf die US-Seite um; dort gibt es keine
deutschen Stellen mehr, und ein Profil dort wird US-Arbeitgebern
gezeigt.

Seit v1.7.122 gibt es dafuer einen eigenen Zustand: **entfernt**. Eine
entfernte Quelle

* steht nicht mehr in der Quellenliste und nicht im Claude-Handoff,
* faellt aus deiner gespeicherten Auswahl heraus — mit einem einmaligen
  Hinweis im Dashboard, der Grund und Ersatz nennt (still verschwinden
  waere schlimmer),
* bleibt fuer den Bestand erhalten: bereits gefundene Stellen behalten
  ihre Quelle, und Links auf das Portal werden weiter zugeordnet.

**Entfernt: Monster** (21.09.2026, urspruenglich #653). Ersatz fuer
dieses Portal ist *Indeed.de (via JobSpy)*.

## Was die Etiketten auf einer Quellen-Karte bedeuten (v1.7.120, #1059)

| Etikett | Bedeutung |
|---|---|
| **Aktiv / Inaktiv** | folgt dem Haken |
| **Im eigenen Browser** | Die Quelle laeuft nicht von selbst, sondern ueber die Claude-Erweiterung in deinem Browser — Chrome, Brave, Edge oder Vivaldi. Das kostet mehr Token als eine automatische Quelle. |
| **Wartet auf dich** | eine aktive Browser-Quelle: du startest sie ueber Claude |
| **Schnell / Langsam** | das Tempo einer AUTOMATISCHEN Quelle. Eine Browser-Quelle traegt kein Tempo — ihr Weg sagt schon alles. |
| **Konto noetig / Konto empfohlen** | ohne Konto geht es nicht — oder es geht, liefert aber weniger |
| **Beta** | Reifegrad der Anbindung |
| **Login: ...** | ein ZUSTAND (laeuft, bereit, fehlgeschlagen), keine Eigenschaft der Quelle |

Bis v1.7.119 hiess das Tempo `langsam` auf der Karte "Browser" und las sich
wie ein Wegweiser; XING trug zweimal "Manuell". **Indeed gibt es zweimal:**
"Indeed.de (via JobSpy)" laeuft automatisch und deckt denselben Bestand ab
wie die Browser-Quelle "Indeed" — wer beide aktiviert, sucht ihn ein zweites
Mal von Hand ab.

## Stellen aus dem Ausland (v1.7.45, #996)

Frage des Nutzers am 08.09.2026: *"Was habe ich mit US zu tun? Denke das
ist ein Fehler, zumal wir nur deutsche bzw. Quellen fuer den
deutschsprachigen Raum durchsuchen."*

Er hatte recht. Die Ursache war eine einzige Regel: sobald eine Stelle
als **remote** galt, war die Entfernung "ohne Belang" — also **kein
Abzug**, egal wo sie liegt. Fuer eine deutsche Remote-Stelle stimmt das,
fuer eine an die USA gebundene nicht.

> **"Remote" heisst nicht "von ueberall", sondern "ohne festen Buerositz
> INNERHALB eines Rechtsraums".** Eine US-gebundene Rolle ist von
> Hamburg aus nicht *weit weg*, sondern **nicht bewerbbar** —
> Arbeitserlaubnis, Arbeitsrecht, Kernzeit.

### Was jetzt passiert

| Ortsangabe | Bewertung |
|---|---|
| `Remote (United States)`, `Remote (Romania)` | **k.o.**, Score 0, mit Begruendung |
| `Remote (Germany)`, `Berlin, Deutschland`, `Wien` | unveraendert |
| `Europe`, `Worldwide`, `LATAM, Europe, USA, ...` | unveraendert — umfasst DACH |
| `Remote`, `Bedford`, `Nassau` | unveraendert — **kein Ausschluss auf Verdacht** |

Aussortiert wird nur, wo ein Land **ausdruecklich dasteht**. Es gibt
deutsche Orte mit fremd klingenden Namen, und eine zu Unrecht
aussortierte Stelle ist teurer als eine zu hoch bewertete.

### Der geografische Fokus steht an der Quelle

Gemessen am 08.09.2026 (alle drei Remote-Boersen live, ohne
Keyword-Filter):

| Quelle | Treffer | davon im DACH-Raum |
|---|---|---|
| eine Remote-Boerse | 20 | **0** |
| zweite | 100 | 10 |
| dritte | 17 | 14 |

`scraper_diagnose` zeigt diesen Fokus jetzt an. **Eine global
ausgerichtete Quelle ist nicht kaputt, wenn sie fuer eine DACH-Suche
nichts bringt — sie ist die falsche Quelle.** Ohne diese Angabe sah
beides gleich aus. Ob sie eingeschaltet bleibt, entscheidest du.

## LinkedIn: der Weg ueber den eingeloggten Browser (v1.7.42, #919)

LinkedIn blockt Abrufe von aussen zuverlaessig — deshalb lieferte die
Quelle von April bis September 2026 nichts. Aus dem **eingeloggten
Chrome** heraus laeuft dieselbe Abfrage durch. Der Weg wurde am
17.08.2026 einmal vollstaendig durchgespielt (22 Suchbegriffe, 511
Rohtreffer, 59 gelesene Anzeigen, 3 uebernommene Stellen) und steht
seit v1.7.42 als Werkzeug bereit.

### Ablauf

1. **`linkedin_lauf_plan()`** — liefert Suchbegriffe, Zeitfenster und
   die fertigen Browser-Skripte. Die Begriffe kommen aus dem
   LinkedIn-Suchprofil (#564); die MUSS-Liste fuellt nur auf, weil
   LinkedIn Phrasen-Suche nicht annimmt und kurze Abkuerzungen ohne
   Branchenfilter massenhaft Unbeteiligtes treffen.
2. Claude fuehrt die Skripte in EINEM Tab auf linkedin.com aus.
3. Titel sichten, Job-IDs fuer den Volltext auswaehlen.
4. **`linkedin_treffer_uebernehmen(treffer=[...])`** — schreibt die
   Ernte nach PBP, ueber denselben Weg wie `stelle_manuell_anlegen`.

### Das Suchprofil startet leer (v1.7.148, #1147)

Die Suchbegriffe je Jobbörse (`suchprofil_lesen('linkedin')`) beginnen ohne
Fachbegriffe, mit den allgemeinen Erfahrungen zu LinkedIn als Notiz: kurze
Abkürzungen treffen viel Unbeteiligtes, ein ausgeschriebener Titel schlägt
sie, ein Branchenfilter ist wichtiger als ein Phrase-Match. Bis v1.7.147
wurde das Profil beim ersten Lesen für jeden mit den Suchbegriffen des
Entwicklers angelegt (eine Pflegekraft bekam „PLM“ und den Filter
Maschinenbau). Eine Zeile, die du nie gespeichert hast und die noch der alten
Vorgabe gleicht, setzt PBP beim Start auf den neutralen Anfang; eine
gespeicherte bleibt. Ohne eigene Begriffe meldet `linkedin_lauf_plan` „keine
Suchbegriffe“ und nimmt die MUSS-Begriffe aus deinen Suchkriterien. Das Lesen
legt nichts mehr an.

### Ohne Anzeigentext keine Anlage

Von 59 Stellen, die nach dem Titel vielversprechend aussahen, blieben
nach dem Lesen der vollstaendigen Anzeige **drei** uebrig. Der nach
Titel beste Treffer des Laufs verlangte im Fliesstext ein System von der
harten Ausschlussliste. Deshalb legt PBP nichts an, was unter 500
Zeichen Anzeigentext hat — es zaehlt den Fall und nennt ihn.

### Was der Lauf ausweist

| Stufe | Bedeutung |
|---|---|
| `rohtreffer` | was die Suche insgesamt geliefert hat |
| `nach_vorfilter` | was nach der Titel-Sichtung uebrig blieb |
| `volltexte` | wie viele Anzeigen gelesen wurden |
| `angelegt` | was in PBP gelandet ist |
| `gruende` | warum der Rest uebersprungen wurde |

„0 angelegt" heisst damit nicht mehr dasselbe wie „0 gefunden".

### Nachgemessen am 07.09.2026

Der Weg wurde direkt nach der Freigabe im eingeloggten Browser
durchgespielt:

| Probe | Ergebnis |
|---|---|
| Trefferzahl API gegen Oberflaeche (ein Begriff, DE, letzte Woche) | 8 zu 8, Schnittmenge 8, keine Abweichung |
| Zwei Begriffe, eine Seite | 30 deduplizierte Treffer, alle mit Titel/Firma/Ort |
| Drei Volltexte | 4.682 / 1.461 / 4.118 Zeichen |
| Decoration-IDs vom 17.08. | weiterhin gueltig (HTTP 200) |

Dabei fiel ein Fehler auf, den kein Test gegen gespeicherte Antworten
findet: **LinkedIn entfernt eingefuegtes HTML.** Der Ausgabe-Schritt
schrieb `<main><article>` in die Seite; der Text stand danach da, aber
ohne jede Struktur — auch ohne die Trenner zwischen den Stellen. Seit
v1.7.43 schreibt PBP reinen Text mit Trennmarken, die keine Filterung
entfernen kann.

### Wenn etwas nicht geht

- **Kein Login:** Status `wartet_auf_login`. Das ist keine Aussage ueber
  den Stellenmarkt — die Quelle bleibt aktiv und wird nicht automatisch
  abgeschaltet.
- **HTTP 400/426:** LinkedIn hat die internen Versionsnummern der
  Schnittstelle hochgezogen. PBP meldet das als `decoration_veraltet`;
  die aktuellen IDs stehen im Netzwerk-Tab einer echten LinkedIn-Jobsuche
  und gehoeren dann in `job_scraper/linkedin_voyager.py`.

## Schnelle Quellen (HTTP/API, parallel, < 10s)

| Quelle | Beschreibung |
|---|---|
| `bundesagentur` | Bundesagentur fuer Arbeit (offizielle API) |
| `arbeitnow` | Arbeitnow (Remote, EU) |
| `remoteok` | RemoteOK (Remote, global) |
| `remotive` | Remotive (Remote, global) |
| `himalayas` | Himalayas (Remote, global) |
| `greenhouse` | Greenhouse Boards (Tech-Firmen) |
| `workable` | Workable Public Postings |
| `personio` | Personio (DACH-Mittelstand) |

### Welche Firmen Personio und Greenhouse abfragen (v1.7.96, #811)

Personio und Greenhouse sind **Bewerbermanagement-Systeme**, keine
Suchmaschinen. Sie liefern die Stellenliste **einer einzelnen Firma** —
PBP muss also wissen, welche Firmen es fragen soll.

Bis v1.7.95 stand dafuer eine feste Liste im Programm: Arbeitgeber ohne
Bezug zu deinem Beruf, deiner Region oder deinen Bewerbungen. Jetzt
kommen die Firmen aus **deinem Bestand**:

> *"Pruef, welche Firmen aus meinen Bewerbungen und Kontakten ueber
> Personio oder Greenhouse ausschreiben."*

Claude ruft dafuer `ats_firmen_verwalten(aktion="ermitteln")` auf —
erst als Vorschau, dann auf Wunsch wirklich. Jede Firma wird
**geprueft, bevor sie zaehlt**: ein Name, den es bei Personio nicht
gibt, leitet auf die Seite des Anbieters um und saehe sonst wie ein
Treffer aus. Gefundene Firmen fragt der naechste Suchlauf direkt ab, vor
der mitgelieferten Beispielliste.

**Wunscharbeitgeber** lassen sich gezielt aufnehmen:

> *"Nimm Musterbetrieb Nord als Wunscharbeitgeber auf."*

Mit der Adresse der Karriereseite geht es am genauesten.
`scraper_diagnose` zeigt je System, wie viele eigene Firmen abgefragt
werden — **0 eigene Firmen** heisst: dort laeuft nur die Beispielliste.

**Workable** ist davon ausgenommen: die Schnittstelle antwortet nicht
mehr, die Quelle ist als defekt markiert.

## Etablierte Portale (Scraper-basiert)

| Quelle | Schwerpunkt |
|---|---|
| `stepstone` | StepStone — DACH, breite Branchen |
| `indeed` | Indeed — Aggregator, viele Branchen |
| `xing` | XING — DACH, Tech + Mittelstand |
| `linkedin` | LinkedIn — ueber die Voyager-API im eingeloggten Chrome (v1.7.42, siehe unten) |
| `stellenanzeigen_de` | Stellenanzeigen.de — DACH-Allrounder |
| `kimeta` | Kimeta — DACH-Aggregator |
| `jobware` | Jobware — DACH |
| `meinestadt` | meinestadt.de — Regional |

## Tech & Engineering

| Quelle | Schwerpunkt |
|---|---|
| `heise_jobs` | Heise Jobs — IT, Engineering |
| `ingenieur_de` | ingenieur.de (VDI) — Maschinenbau, Engineering |
| `workday_dax` | Workday-DAX-Cluster (#590) — Konzern-Bewerbungen |
| `ferchau` | FERCHAU — Engineering Dienstleister |

## Freelance

| Quelle | Schwerpunkt |
|---|---|
| `freelance_de` | freelance.de — DACH, Tech-lastig |
| `freelancermap` | Freelancermap — DACH, Tech + Engineering |
| `gulp` | GULP — DACH, Tech + Sales |
| `solcom` | SOLCOM — DACH, Tech-Dienstleister |
| `hays` | Hays — Recruitment/Vermittlung |

## Studenten / Praktikum / Berufseinstieg

| Quelle | Schwerpunkt |
|---|---|
| `studentjob` | StudentJob.de — Werkstudent + Praktikum |
| `praktikum_de` | Praktikum.de — Praktika |
| `berufsstart` | Berufsstart.de — Trainees + Junior |

## JobSpy-Aggregator

JobSpy ist eine Python-Library die mehrere Boards parallel abfragt. PBP
nutzt sie als zusaetzlichen Kanal:

| Quelle | Schwerpunkt |
|---|---|
| `jobspy_indeed` | Indeed.de via JobSpy |
| `jobspy_linkedin` | LinkedIn via JobSpy |
| `jobspy_glassdoor` | Glassdoor via JobSpy |
| `jobspy_google` | Google Jobs via JobSpy |

## Browser-only

| Quelle | Schwerpunkt |
|---|---|
| `google_jobs` | Google Jobs (via Chrome Browser-Erweiterung) |

## Profile-Cluster-Empfehlungen (#590)

Die [Profile-Cluster](Profile-Cluster) bestimmen welche Quellen
primaer empfohlen werden:

- **student / service / trade**: Bundesagentur, meinestadt, regionale
- **tech_junior / tech_senior**: Greenhouse, RemoteOK, Workday-DAX,
  StepStone, jobspy_*
- **engineering_senior**: VDI, ingenieur.de, Workday-DAX, Hays
- **freelance**: freelance.de, freelancermap, GULP, SOLCOM
- **executive**: Hays, Personio, LinkedIn, XING

## Auto-Reactivate (#590)

Wenn ein Scraper 3-mal in Folge nichts liefert, wird er pausiert:

- Pause 1: 24h
- Pause 2: 48h
- Pause 3: 72h
- Pause 4+: 168h (1 Woche)

Bei einem erfolgreichen Lauf wird der Counter zurueckgesetzt.

## Chrome-Extension-Fallback

Fuer Quellen die durch Cookie-Walls / Bot-Detection nicht gut scrapbar
sind, gibt es eine Chrome-Browser-Erweiterung. Du oeffnest die
Stellen-Seite manuell, ein Klick zieht die Stelle in PBP.

### Browser-Quellen an Claude uebergeben (v1.7.114, #1049)

Der Knopf **„Jobsuche in PBP starten"** laeuft nur ueber die Quellen,
die PBP selbst abfragen kann. Quellen, die ein eingeloggtes Konto im
Browser brauchen (LinkedIn, XING, StepStone, Indeed, Google Jobs), ueberspringt er bewusst — sonst liefen sie in stumme Timeouts.

Stehen solche Quellen in deiner Auswahl, zeigt die **Stellen-Seite** eine
Karte *„Diese Quellen laufen nur über den Browser"* mit dem Knopf
**„Prompt für Claude kopieren"**. Der Prompt ist aus deinen Daten gebaut:

- die uebersprungenen Quellen,
- je Portal die erprobten Suchbegriffe aus dem Suchprofil
  (`suchprofil_lesen`), ohne die gesperrten — fehlt ein Suchprofil, steht
  dort ein Hinweis statt erfundener Begriffe,
- fuer LinkedIn `linkedin_lauf_plan()`, fuer StepStone und Google Jobs
  `google_jobs_url()`,
- die Pflicht, jede Anzeige im **Volltext** zu lesen, bevor Claude seine
  Bewertung schreibt,
- die Regel **„Im Zweifel eintragen“** (v1.7.157, #1187): Claude legt jede
  Stelle an, die fachlich passt, moeglich ist oder nahezu interessant sein
  koennte. Eine Stelle zu viel in PBP ist besser als eine zu wenig, und ob
  sie taugt, entscheidest du in PBP, nicht Claude im Chat. Bewertung und
  Zweifelsgrund stehen danach an der Stelle, dazu ob die Anzeige noch
  offen ist; ist eine Stelle schon aussortiert und passt fachlich, holt
  Claude sie zurueck. Aussortiert wird nur Offensichtliches, mit Grund,
- die Rueckmeldung je Quelle: Rohtreffer, in PBP angelegt, schon bekannt,
  aussortiert mit Grund. Der Bericht im Chat ersetzt die Eintraege nicht.

Als defekt gefuehrte Quellen, die im Browser liefern (Heise Jobs,
meinestadt.de, Workday-DAX-Cluster), stehen als optionale Ergaenzung
dabei. Die Lauf-Bilanz nach der internen Suche nennt die uebersprungenen
Quellen getrennt, etwa *„14 Quellen ok, 6 übersprungen, nur über den
Browser erreichbar"*.

### Was nach dem Browserlauf in PBP steht (1.8, #1187)

Vor 1.8 blieb die Ernte eines Browserlaufs oft im Chat: Claude wählte aus,
was „passt“, und meldete den Rest als Bericht — in PBP stand danach keine
Stelle, und der Lauf hinterließ nirgends eine Spur. Jetzt gilt:

- **Im Zweifel hinein.** Eine Stelle zu viel in der Liste ist besser als eine
  zu wenig; ob sie taugt, entscheidest du in PBP. Das steht in jeder
  Anleitung an Claude gleichlautend.
- **Ein Weg für alle Browser-Quellen:** Claude übergibt die Ernte mit
  `browser_treffer_uebernehmen` in einem Zug (LinkedIn hat daneben
  `linkedin_treffer_uebernehmen`). Es gelten dieselben Prüfungen wie beim
  Anlegen von Hand: Blacklist, Dubletten (auch gegen Bewerbungen und schon
  Aussortiertes), Anker, Auflagen der Quelle, Scoring. Die **Vorschau** ist
  die Vorgabe und schreibt nichts.
- **Eine Karte ohne Volltext ist trotzdem eine Stelle.** Sie wird angelegt
  und gilt als „ohne Volltext“; `stellenbeschreibung_nachladen` holt den Text
  nach. Ausnahme Google: ohne Detail-Adresse des Arbeitgebers **und** ohne
  Text wird nichts angelegt — die Antwort nennt die vorbereitete Suche nach
  dem Original (siehe oben).
- **Eine Bewertung nur nach dem Lesen.** Claude kann eine Einschätzung
  (empfohlen, bedingt, nicht empfohlen) mit Begründung an die Stelle
  schreiben — aber nur, wenn der Volltext gelesen wurde. Ohne Text bleibt
  es bei „noch nicht beurteilt“.
- **Aussortiert wird nur Offensichtliches, mit Grund und zurückholbar.**
  Was Claude nach dem Lesen aussortiert, trägt die Herkunft *„von Claude
  gelesen und aussortiert“*, steht unter Stellen › Aussortiert und lässt
  sich mit einem Klick zurückholen. Der nächste Lauf legt es nicht noch
  einmal an.
- **Der Lauf wird verbucht.** Jeder Browserlauf schreibt eine Zeile in die
  Langzeit-Auswertung der Quellen (`quellen_langzeit_auswertung`):
  Rohtreffer, angelegt, Trichter — auch wenn nichts angelegt wurde. Den
  Gesundheitszustand der Quelle ändert das nicht: „0 neu“ aus dem Browser
  schaltet keine Quelle ab, und ein fehlender Login ist ein eigener Befund.
- **Danach wartet die Ernte im Dashboard** unter *Stellen zu prüfen*
  (siehe [Tab-Dashboard](Tab-Dashboard)).
Die Vorschau der LinkedIn-Uebernahme (`linkedin_treffer_uebernehmen`, Vorgabe
`dry_run=True`) stellt dieselben Fragen wie die echte Anlage — Blacklist,
Dubletten im Bestand, laufende Bewerbungen, schon Aussortiertes — und
schreibt nichts: kein Speichern, kein Kontakt, kein Blacklist-Protokoll. Zwei
aehnliche, nicht gleiche Stellen im selben Aufruf erkennt erst der echte Lauf.

## Mit Claude

> *„Jobsuche mit Claude"* (Karte im Schnellzugriff — sucht auch in den
> Browser-Quellen)
> *„Welche Quellen sind aktiv?"*
> *„scraper_diagnose fuer linkedin"*
> *„Empfohlene Quellen fuer mein Profile-Cluster"*

## Beschreibung nachladen — was PBP dir sagt (v1.7.70, #1014)

Fehlt einer Stelle der Anzeigentext, ist ihr Score unzuverlaessig, und
PBP bietet "Beschreibung jetzt nachladen" an. Bis v1.7.69 meldete das
im Fehlerfall immer dasselbe: *"evtl. Login-Wall oder Bot-Block"* —
auch dann, wenn der Server ausdruecklich geantwortet hatte, dass es die
Anzeige nicht mehr gibt.

Jetzt unterscheidet PBP vier Faelle:

| Was der Server sagt | Was PBP meldet | Was passiert |
|---|---|---|
| Text da | geladen | wird gespeichert |
| 404 / 410 | "Die Anzeige existiert nicht mehr" | Stelle wird aussortiert |
| 401 / 403 / 429 | "Der Server verweigert den Zugriff" | im Browser oeffnen |
| 200, aber ohne Text | "lebt, gibt aber nichts her" | **hier** ist Login-Wall oder Bot-Block eine zulaessige Vermutung |

**Stellen der Bundesagentur gehen ueber deren Detail-API** statt ueber
die HTML-Seite. Den Weg gibt es seit #489 — der Nachlade-Pfad hat ihn
nur nie gerufen. An sechs echten Stellen nachgemessen liefert er in
jedem lebenden Fall mehr Text als die HTML-Seite, und er erkennt die
entfernten Anzeigen maschinenlesbar.

Damit ist der Dashboard-Hinweis "N Stellen ohne Beschreibung"
abarbeitbar: was lebt, wird geheilt; was weg ist, wird aussortiert.

## Eine defekte Quelle melden (v1.7.75, #937)

In **Einstellungen → Job-Quellen → Quellen-Health** trägt jede defekte
Quelle einen Knopf **„Quelle melden"**.

**Der Defekt allein ist meistens schon bekannt.** PBP merkt selbst, wenn
eine Quelle nichts mehr liefert. Was PBP nicht weiss: **welche der toten
Quellen du tatsaechlich brauchst.** Von 32 konfigurierten Quellen laufen
regelmaessig etwa 10; alle zu reparieren ist unrealistisch. Zu wissen,
dass drei davon nachgefragt werden, macht die Reihenfolge klar.

Deshalb ist im Formular **„Wozu brauchst du diese Quelle"** ein
Pflichtfeld.

### Was uebermittelt wird

Ausschliesslich technische Angaben ueber die Quelle: Name, Fehlerklasse,
letzte Fehlermeldung, Zaehler, Zeitpunkte — dazu die PBP-Version.
**Keine Suchbegriffe, keine Profil-, Stellen- oder Kontaktdaten.** Der
Text entsteht aus einer abschliessenden Liste erlaubter Felder, nicht
aus einem Abzug der Datenbankzeile; ein neues Feld landet also nicht von
allein in einer oeffentlichen Meldung.

Du siehst den fertigen Text **im Dialog, bevor** etwas geoeffnet wird.

### PBP schickt nichts ab

Der Knopf oeffnet das GitHub-Formular mit den Angaben. Abgeschickt wird
dort von dir. PBP braucht kein Token, keine Anmeldung — und kann
nichts versehentlich veroeffentlichen.

Gibt es zu derselben Quelle schon eine offene Meldung, zeigt der Dialog
sie an. Ein Kommentar dort hilft mehr als ein zweites Issue: er zeigt,
dass mehrere Leute die Quelle brauchen.

### Abgeschaltete Quellen bekommen keinen Knopf

Eine als `deprecated` gefuehrte Quelle ist eine **Entscheidung**, kein
Defekt (siehe #906). Eine Meldung darueber haette keinen Adressaten.
