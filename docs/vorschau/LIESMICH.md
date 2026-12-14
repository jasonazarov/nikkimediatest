# Vorschauen, die noch nicht freigegeben sind

Jede Datei `<name>.patch` hier ist eine fertige Änderung, die der Auftraggeber erst lokal
ansehen will, bevor sie übernommen wird. Sie ist NICHT im Code eingespielt.

Ansehen auf dem eigenen Rechner:

    cd ~/nikki-demo && git pull && bash scripts/demo-lokal.sh <name>

Das Skript spielt die Vorschau nur in eine eigene Kopie unter `~/.nikki-vorschau/<name>` ein
und startet dort die Demo (http://localhost:8080, Ein-Klick-Login unter /__vorschau).
Der Ordner `~/nikki-demo` bleibt unverändert, `live-bringen.sh` überträgt nur den Code aus Git:
eine Vorschau kann also nicht aus Versehen live gehen.

Nach der Freigabe wird die Änderung richtig eingespielt und die Datei hier gelöscht.

| Vorschau | Inhalt |
|---|---|
| `agentur-kampagnen` | Agentur-Übersicht: Der Kasten oben zeigt statt des ersten Briefings die bis zu 3 neuesten EIGENEN Kampagnen (neueste zuerst, Status, Views, Ziel, Budget, Anlagedatum, ganz klickbar). Gelöschte Kampagnen verschwinden damit. In der Demo hat die Agentur dafür drei zusätzliche Testkampagnen. |
| `farbe-royal` | Wie `blau-ombrie` (Navy, Royal Blau #2563eb, Inter + DM Sans), dazu weiße Akzente: Haupt-Knöpfe weiß mit dunkler Schrift, weiße Hervorhebung in der Überschrift, weiße Schildchen, weiße Auswahl und Fortschrittsleiste im Formular, weiße Markierung im Dashboard-Menü. |
| `farbe-indigo` | Indigo (#2f25eb, Glanz #443bf6) auf Indigo-Navy, weiße Akzente, Schrift Plus Jakarta Sans. |
| `farbe-cyan` | Electric Cyan (#14b3d6, Glanz #12cbf4) auf Navy, weiße Akzente, Überschriften Space Grotesk, Text Inter. |
| `farbe-mono` | Midnight monochrom: fast schwarzes Navy, gedämpftes Blaugrau als Zweitfarbe, Weiß als Hauptakzent, Schrift Manrope. |
| `blau-ombrie` | Test-Design in Navy und Blau, angelehnt an den Dark Mode von ombrie.de: Hintergrund #0a0f1e, Marke #2563eb, Glanz #3b82f6, Text #eef2fb; Überschriften Inter (sehr fett, eng gesetzt), Fließtext DM Sans. Gilt für alle Landingpages, Fachartikel und alle Dashboards (Kunde, Agentur, Creator, Clipper, Admin). Erzeugt mit `python3 tools/farbe_blau.py` (färbt jedes Markengrün um, WhatsApp-Grün bleibt), danach `npm run css`. Favicon und Vorschaubild für geteilte Links bleiben in dieser Vorschau noch grün. |
| (erledigt) | `usecases` wurde am 09.11.2026 freigegeben und ist eingespielt. |
| (erledigt) | `dashboards` wurde am 07.11.2026 freigegeben und ist eingespielt. |
