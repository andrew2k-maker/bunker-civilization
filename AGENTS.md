# Arbeitsregeln für KIs an Bunker Civilization

- Das ganze Spiel ist `index.html` (eine Datei, Canvas 2D, Deutsch, Handy zuerst).
- Vor jeder Änderung aktuellen Stand von `main` ziehen/prüfen – andere KIs committen auch.
- Nur betroffene Stellen per Suche (`grep`) ansehen und gezielt patchen. Niemals die komplette HTML-Datei in den Kontext laden oder komplett zurückschreiben.
- Aussehen, Bewohner, Dialoge und Spielablauf nicht ungefragt umbauen. Änderungen minimal-invasiv einbauen.
- Nach Änderung lokal testen (JS-Syntax + Spiellogik), dann committen und pushen.
- Keine Kosten, keine externen Dienste, keine urheberrechtlich geschützten Grafiken/Namen kopieren.

## Bekannte Schwachstellen (aus Muses Analyse, 2026-12-28)

1. Nur 3 Raumtypen (Eingang, Schlafplatz, Farm), kein Strom/Aufzug/Moral/Forschung, Bevölkerung fest bei 4 (Anzeige /12 ist nur Dekoration), kein Spielstand in localStorage.
2. Alles hängt am fest verdrahteten Feld (14,1); Reihe 1 ist bis auf dieses Feld gesperrt.
3. Wegfindung ist brüchig: Bewohner befreien sich nach 12 s per Timeout, Rückkehr geht immer zur Hütte, autonome Aufgaben können Spieleraufträge verdrängen.
4. Bäume und Felsen sind unerschöpflich; Wasser (+3 pro Gang, Graben kostet 1) ist zu leicht.
5. UI ist überladen: Kopfzeile + Ressourcen-Pille + Mission + Dock + Benachrichtigungen, jedes Objekt beschriftet.
6. Kein Pinch-Zoom auf dem Handy (nur Menü/Mausrad/Tastatur); Bau-Vorschau ist mauszentriert.

## Stärken, die erhalten bleiben müssen

- Feld-für-Feld-Graben mit Erzadern und Grabe-Ertrag
- Benannte Bewohner mit Aufgaben, Wegfindung und Sprechblasen
- Oberwelt als Sammel-Ort mit Tag/Nacht und Wetter
