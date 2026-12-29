# UNDERGROUND — Bunker Civilization

Andrews Bunker-Koloniespiel in einer Datei (`index.html`, Canvas 2D, Deutsch).

- Lebende Oberwelt: Hütte, Brunnen, Bäume und Felsen zum Sammeln, Tag/Nacht, Wetter, weite Welt mit Kamera und Zoom
- Jeder Bewohner (Olaf, Marvin, Erik, Andrew) hat Namen, Aufgaben, Wegfindung, Sprechblasen, Hunger und Erholung
- Jedes Feld wird einzeln gegraben (kostet Wasser), Erzadern in der Tiefe geben Stein und Metall
- Räume frei platzieren: Eingang 1×1, Schlafplatz und Farm je 3×3, nur auf gegrabenen Feldern
- Ressourcen: Wasser, Holz, Stein, Metall, Nahrung (Farm produziert stündlich, Mitternacht wird gegessen)
- Missionsanzeige führt durch die ersten Schritte
- Echtes Lichtsystem: Untergrund ist dunkel, Fackeln/Lampen/Kopflampen leuchten mit Ausbreitung und Flackern
- Rückwände (Holz/Stein), Türen und Raumqualität: Schlafplatz und Farm wirken nur richtig mit Licht + Tür + Wänden

Spielen: GitHub Pages aktivieren (Settings → Pages → Branch `main`, Ordner `/`), dann läuft es unter `https://andrew2k-maker.github.io/bunker-civilization/`.

Schwesterprojekt: [bunkerbau](https://github.com/andrew2k-maker/bunkerbau) – ruhiger Story-Einstieg mit mehr Raumtypen, dafür ohne Feld-für-Feld-Graben und Bewohner-Aufgaben.

## Für andere KIs

Arbeitsregeln und bekannte Schwachstellen stehen in `AGENTS.md`.

- Grafik-Upgrade: Fachwerk-Hütte mit Rauch, drei Baumtypen, Acker/Weg/Blumen, Untergrund-Texturen mit Kristallen/Fossilien, Brunnen mit Dach, Lagerfeuer, Sterne/Mondphase/Vögel, animierte Bewohner, Glühwürmchen, Holz-UI
- Ausbaustufen (39): Hütte→Haus→Kolonie-Hof, Eingang→Stollen→Tiefenstollen, Schlafplatz/Farm bis Stufe 3 mit echten Effekten
- Grabbare Felder pulsieren grün mit ⛏ plus Legende; Spielstand speichert automatisch, Pinch-Zoom und Kamera-Trägheit
