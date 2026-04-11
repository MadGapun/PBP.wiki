# Einstellungen

![Einstellungen](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/08_einstellungen.png)

Der Einstellungen-Tab enthaelt 6 Unterbereiche fuer Konfiguration, Datenschutz und Systemverwaltung.

---

## 1. Quellen

Verwaltung der aktiven **Jobportale**, die fuer den Stellen-Import zur Verfuegung stehen. Jede Quelle zeigt ein **Speed-Badge** an, das die typische Geschwindigkeit der Stellenverarbeitung signalisiert — so weisst du, welche Portale schnell importiert werden und welche laenger brauchen.

---

## 2. System

Das **Health-Dashboard** zeigt den aktuellen Systemzustand:

- Versionsinformationen (PBP-Version, Build-Nummer)
- Systemstatus und Verfuegbarkeit der Komponenten
- Speicherverbrauch und Datenbankgroesse

---

## 3. Datenschutz

![Datenschutz](https://raw.githubusercontent.com/MadGapun/PBP/main/docs/screenshots/08b_datenschutz.png)

Der Datenschutz-Bereich bietet volle Transparenz ueber den Umgang mit deinen Daten:

- **Datenfluss-Uebersicht** — Visualisierung, welche Daten wohin fliessen (lokale Verarbeitung vs. API-Aufrufe)
- **Speicherorte** — Auflistung aller Orte, an denen deine Daten gespeichert werden (lokale SQLite-Datenbank, Dateisystem etc.)

PBP speichert alle Daten lokal auf deinem Rechner. Du behaltst die volle Kontrolle.

---

## 4. Export & Backup

Umfassende Export- und Sicherungsfunktionen:

- **ZIP-Export** — Alle Daten (Bewerbungen, Dokumente, Profil, Einstellungen) als ZIP-Archiv herunterladen
- **SQLite-Backup** — Direkte Sicherung der Datenbank-Datei
- **Profil JSON-Export** — Dein Profil als JSON-Datei exportieren — ideal fuer Backups oder den Transfer auf einen anderen Rechner
- **Profil JSON-Import** — Ein zuvor exportiertes Profil wieder einlesen

---

## 5. Logs

Einsicht in die **Runtime-Logs** der Anwendung. Hilfreich fuer die Fehlersuche und um nachzuvollziehen, was im Hintergrund passiert.

---

## 6. Gefahrenzone

Unwiderrufliche Aktionen — daher bewusst abgetrennt und mit Bestaetigungsdialogen geschuetzt:

- **Factory Reset** — Setzt PBP auf den Ausgangszustand zurueck. Alle Daten werden geloescht.
- **Profil loeschen** — Loescht das aktive Profil unwiderruflich.
- **DSGVO-Loeschung** — Vollstaendige Loeschung aller personenbezogenen Daten gemaess DSGVO (Art. 17, Recht auf Loeschung). Entfernt alle Daten restlos und unwiderruflich.
