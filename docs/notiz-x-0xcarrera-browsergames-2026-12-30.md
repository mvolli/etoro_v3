# Notiz: X-Post „20 GitHub-Repos für Browsergames“ (@0xCarrera)

Gelesen am 2026-12-30. **Kein Bezug zum Trading-Bot:** keine Strategie, keine Daten,
kein Handlungsbedarf für `etoro_v3`. Reine Referenz.

- Post: <https://x.com/0xCarrera/status/2138022361802702867> (2026-12-29, 28-s-Video)
- Zitierter Guide: <https://x.com/woodxbt/status/2135151437453631831> (@woodxbt, 2026-12-21)
- Gelesen über den Spiegel `api.fxtwitter.com`. Die Videos wurden nicht angesehen.

## Kernaussage

Mit Opus 5.6 und freien Bibliotheken entsteht aus einem Prompt ein Browserspiel in einer
einzigen HTML-Datei. Für den Anfang empfiehlt der Autor Three.js, Rapier und Trystero.
Dass die Spiele „besser als das meiste auf Steam“ seien, ist unbelegt.

## Die 20 Repos

Sterne laut Post (nicht nachgeprüft), Lizenz am 2026-12-30 aus der Lizenzdatei gelesen.

| # | Repo | Zweck | Sterne | Lizenz |
|---|---|---|---|---|
| 1 | [three.js](https://github.com/mrdoob/three.js) | 3D im Browser | 123,3K | MIT |
| 2 | [Babylon.js](https://github.com/BabylonJS/Babylon.js) | 3D-Engine | 26,9K | Apache 2.0 |
| 3 | [PlayCanvas](https://github.com/playcanvas/engine) | 3D-Engine, auch mobil | 17,6K | MIT |
| 4 | [LittleJS](https://github.com/KilledByAPixel/LittleJS) | kleine 2D-Engine | 4,5K | MIT |
| 5 | [Q1K3](https://github.com/phoboslab/q1k3) | fertiger 3D-Shooter als Vorlage | 2K | MIT |
| 6 | [ProceduralTerrains](https://github.com/ZyFou/ProceduralTerrains) | Landschaften, Planeten | 800 | MIT |
| 7 | [EZ-Tree](https://github.com/dgreenheck/ez-tree) | 3D-Bäume | 1,9K | MIT |
| 8 | [WaveFunctionCollapse](https://github.com/mxgmn/WaveFunctionCollapse) | Karten aus kleinem Muster | 25,7K | MIT |
| 9 | [Spark](https://github.com/sparkjsdev/spark) | reale Orte als Level | 4,2K | MIT |
| 10 | [postprocessing](https://github.com/pmndrs/postprocessing) | Glow, Farbkorrektur | 3,2K | zlib-artig |
| 11 | [LYGIA](https://github.com/patriciogonzalezvivo/lygia) | Shader: Wasser, Licht, Schatten | 3,7K | **Prosperity 3.0.0** |
| 12 | [WebGL-Fluid-Simulation](https://github.com/PavelDoGreat/WebGL-Fluid-Simulation) | interaktiver Rauch | 17,1K | MIT |
| 13 | [00GameDevs VFX](https://github.com/00vchannel/00GameDevs-VFX-Library) | 100+ Effekte | 257 | MIT |
| 14 | [Rapier](https://github.com/dimforge/rapier) | Physik | 6,6K | Apache 2.0 |
| 15 | [camera-controls](https://github.com/yomotsu/camera-controls) | Kamerasteuerung | 2,5K | MIT |
| 16 | [nipplejs](https://github.com/yoannmoinet/nipplejs) | Touch-Joystick | 2K | MIT |
| 17 | [ZzFX](https://github.com/KilledByAPixel/ZzFX) | Soundeffekte per Code | 867 | MIT |
| 18 | [Anime.js](https://github.com/juliangarnier/anime) | UI-Animation | 76,7K | MIT |
| 19 | [Trystero](https://github.com/dmotz/trystero) | Multiplayer ohne eigenen Server | 2,9K | MIT |
| 20 | [vite-plugin-singlefile](https://github.com/richardtallent/vite-plugin-singlefile) | alles in eine HTML-Datei | 1,3K | MIT |

**Korrektur zum Post:** „Alle 20 sind frei“ stimmt nicht uneingeschränkt. LYGIA steht unter
der Prosperity Public License, die kommerzielle Nutzung nur als kurze Testphase erlaubt.
Für kommerzielle Spiele ersetzen oder lizenzieren.

## Der zitierte Guide: Motion Design mit 7 Agenten

Es geht um Animationsvideos, nicht um Spiele. Der Post nennt ihn trotzdem „the full guide“.

- **Rollen:** Director, Animator, 3D-Artist, Kamera/Licht, Sound, Editor, Reviewer. Jede Datei
  hat genau einen Besitzer (Ausnahme `timing.json`); der Reviewer schreibt nichts.
- **Deterministisch:** `renderAt(t)` zeichnet das Bild zur Sekunde `t`, ohne Zustand zwischen Frames.
- **Eine Zeitquelle:** Bild und Ton lesen dieselbe `timing.json`.
- **Reihenfolge:** Standbilder → Entwurf → voller Render → Ton → automatischer Check.
- **Prompts mit Zahlen** statt Adjektiven (z. B. Dämpfung 0,45; 85-mm-Objektiv).
- **Aufwand:** Medium als Standard, High für Reviewer und schwierige Szenen. Laut Guide kostet
  eine Aufgabe im Schnitt 1,42 $ auf Low und 11,37 $ auf Max, bei 59 gegen 65 Punkten.
- **Fertig heißt:** Datei existiert, Check besteht, Ungeprüftes ist aufgelistet.

Die Skripte des Guides wurden nicht ausgeführt. Das beworbene `npx skills add flxrnc/glint` ist
das eigene Produkt des Autors, installiert Fremdcode und wurde weder geprüft noch installiert.
Die Benchmark- und Kostenzahlen sind Angaben des Autors, nicht nachgeprüft.
