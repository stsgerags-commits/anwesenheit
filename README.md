# Ausfüllhilfe Anwesenheitslisten

Erzeugt aus der eveeno-Buchungsliste eines Ausbildungstags alle **Anwesenheitslisten zu Ausbildungsveranstaltungen** des Staatlichen Studienseminars für Lehrerausbildung Thüringen als fertige, bearbeitbare PDFs – dazu eine Teilnehmerübersicht für die LAA.

**App öffnen:** https://stsgerags-commits.github.io/anwesenheit/

Die App läuft vollständig im Browser. Buchungslisten und Namen werden nur auf dem eigenen Gerät verarbeitet und nicht übertragen.

## Funktionen

- **Buchungsliste aufteilen:** je Zeitfenster und Thema ein PDF, gesammelt als ZIP mit Übersicht
- **Themen benennen:** „Thema V 1“, „Thema N 1“ … mit dem genauen Titel versehen – von Hand oder per **Kopieren und Einfügen aus der TaskCards-Pinnwand** (eine Regionalstelle oder alle)
- **Teilnehmerübersicht für LAA:** Excel, Hochformat, je Veranstaltung ein umrahmter Block (Nachname, Vorname, Lehramt, Jahrgang)
- **Doppelte Namen** werden erkannt und in PDF und Excel farbig markiert
- **Einzelne Liste ausfüllen** aus Excel, CSV oder JSON

## Installieren (optional)

Einmalig mit Internetverbindung die Adresse öffnen, dann:

| Gerät / Browser | Weg |
|---|---|
| Windows / Mac – Edge oder Chrome | Installieren-Symbol in der Adressleiste bzw. Menü → „App installieren“ |
| Mac – Safari | Ablage → „Zum Dock hinzufügen“ |
| Android – Chrome | Menü (⋮) → „App installieren“ |
| iPhone / iPad – Safari | Teilen → „Zum Home-Bildschirm“ |

Danach startet die App über das Icon und funktioniert auch ohne Internet.

## Kurz-Ablauf

1. Buchungsliste bei eveeno als Excel herunterladen und bereinigen.
2. App öffnen → Buchungsliste laden (Abschnitt 1).
3. Datum, Lehramt, Regionalstelle wählen (Abschnitt 2), Zeitfenster prüfen (Abschnitt 3).
4. TaskCards-Pinnwand öffnen → Strg+A, Strg+C → in Abschnitt 4 „Titel aus TaskCards übernehmen“ einfügen.
5. Vorschau prüfen (Abschnitt 5) → „Alle Anwesenheitslisten als ZIP erzeugen“ (Abschnitt 6).

## Dateien

| Datei | Inhalt |
|---|---|
| `index.html` | die App (enthält PDF-Vorlage, Bibliotheken und Ersatzschrift) |
| `manifest.webmanifest` | Name, Farben, Icons für die Installation |
| `sw.js` | Offline-Speicher |
| `icons/` | App-Icons |
| `LIESMICH_Bereitstellung.txt` | Bereitstellung und Installation im Detail |

## Neue Version einspielen

1. `index.html` (und ggf. weitere geänderte Dateien) hochladen und ersetzen.
2. In `sw.js` die Zeile `const VERSION = "ausfuellhilfe-…"` auf das neue Datum setzen.
3. Installierte Geräte übernehmen die neue Version beim nächsten Start mit Internet.

## Datenschutz

Keine Buchungslisten, erzeugten PDFs oder Excel-Dateien mit Namen in dieses Repository hochladen – es ist öffentlich.

## Hinweis zur Vorlage

Die App enthält das Formular „Anwesenheitsliste zu Ausbildungsveranstaltungen“ des Staatlichen Studienseminars für Lehrerausbildung Thüringen. Es steht nicht unter einer freien Lizenz.

Eingebettete Fremdkomponenten: pdf-lib (MIT), fontkit (MIT), SheetJS Community Edition (Apache 2.0), fflate (MIT), Liberation Sans (SIL Open Font License 1.1).

*Stand: 04.12.2026*
