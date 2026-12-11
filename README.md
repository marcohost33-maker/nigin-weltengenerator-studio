<h1 align="center">NIGIN · Weltengenerator</h1>

<p align="center"><b><a href="https://marcohost33-maker.github.io/nigin-weltengenerator-studio/NIGIN_Weltengenerator_v0_6_3_Offline.html">▶ Im Browser spielen</a></b> &nbsp;·&nbsp; <b><a href="https://github.com/marcohost33-maker/nigin-weltengenerator-studio/releases/download/v0.6.3/NIGIN_Weltengenerator_v0_6_3_Offline.html">⬇ HTML herunterladen</a></b> &nbsp;·&nbsp; Version 0.6.3 · Vorschau</p>
<p align="center"><sub>Eine Datei · läuft offline · ohne Konto · die Welt sendet keine Daten</sub></p>

<p align="center"><img src="docs/screenshot.png" width="720" alt="Bildschirmfoto aus dem Weltengenerator: eine bewaldete Hügellandschaft, durch die ein blauer Fluss fliesst, am Ufer drei kleine Häuser. Links die Werkzeuge für Parameterpunkte (Höhe, Fluss, Wald, Siedlung, Wind) und die Parameterkarte, rechts der Inspektor mit Weltstatus und Messwerten, oben die Welten Aare, Wald, Tal und die Ansichten Punkte, Landschaft, Baukasten."></p>

| Datei | Inhalt | Spielen | Download |
|---|---|---|---|
| **Weltengenerator** | Start in der Landschaftsansicht | [▶ spielen](https://marcohost33-maker.github.io/nigin-weltengenerator-studio/NIGIN_Weltengenerator_v0_6_3_Offline.html) | [⬇ HTML](https://github.com/marcohost33-maker/nigin-weltengenerator-studio/releases/download/v0.6.3/NIGIN_Weltengenerator_v0_6_3_Offline.html) |
| **Baukasten** | dasselbe Weltstudio, Start direkt im Hex-Baukasten | [▶ spielen](https://marcohost33-maker.github.io/nigin-weltengenerator-studio/NIGIN_Baukasten_v0_6_3_Offline.html) | [⬇ HTML](https://github.com/marcohost33-maker/nigin-weltengenerator-studio/releases/download/v0.6.3/NIGIN_Baukasten_v0_6_3_Offline.html) |

Das **Weltstudio** erzeugt eine 300 × 300 m grosse Landschaft (Aare, Wald, Tal) aus Parametern und einem Seed. Im **Landschaftssimulator** malst du Bodenarten, Pflanzen und Wasserquellen und lässt die Welt Schritt für Schritt weiterrechnen. Im **Baukasten** baust du von Hand: Jedes Sechseck hat eine Mitte und sechs Randsegmente. Welten lassen sich als JSON speichern und wieder laden, Ansichten als PNG exportieren.

*English summary:* The World Studio generates a 300 × 300 m landscape (river, forest, valley) from parameters and a seed; in the landscape simulator you paint soils, plants and water sources and let the world compute step by step, and in the hex construction kit you build by hand. A single HTML file that runs offline, needs no account and sends no data; the texts are in German.

## So startest du

1. **Direkt im Browser:** oben auf *Im Browser spielen* klicken. Fertig.
2. **Offline:** *HTML herunterladen*, dann die Datei mit Chrome, Edge, Firefox oder Safari öffnen. Es ist keine Installation nötig, nur JavaScript muss aktiv sein.
   - Auf iPhone und iPad zeigt die Vorschau der Dateien-App kein JavaScript. Die Datei dort über *Teilen* in einem Browser öffnen.

## Bedienung

Werkzeug wählen und auf die Karte tippen. Das **Datei**-Menü speichert und lädt die Welt als JSON und exportiert die Ansicht als PNG.

| Aktion | Tastatur | Maus / Touch |
|---|---|---|
| 3D-Ansicht drehen und neigen | Pfeiltasten (3D-Ansicht mit **Tab** fokussiert) | ziehen |
| 3D-Ansicht zoomen | **+ / −** | Mausrad; zwei Finger |
| Kamera zentrieren | **Pos1** | Knopf *Kamera zentrieren* |
| Punkt auf der Karte setzen | Karte fokussieren, Pfeiltasten (mit **Shift** feiner), **Enter** setzt, **Leertaste** wählt einen vorhandenen | tippen; Punkte ziehen |
| Baukasten: Teil drehen · entfernen | **R** · **Entf** | Knöpfe im Baukasten |
| Landschaftssimulator: malen | Pfeiltasten wählen die Kachel, **Enter** oder **Leertaste** malt, **Esc** legt das Werkzeug ab | tippen bzw. ziehen |
| Rückgängig · Wiederholen | **Strg+Z** · **Strg+Y** (oder **Strg+Shift+Z**) | **↶ / ↷** |
| Datei-Menü schliessen | **Esc** | ausserhalb tippen |

Ein Gamepad und ein Vollbild-Knopf sind in dieser Fassung noch nicht vorhanden.

## Barrierefreiheit

- **Reduzierte Bewegung:** Meldet das System „Bewegung reduzieren“, schaltet die Oberfläche Übergänge ab und die Welt startet ohne eigene Bewegung.
- **Sichtbarer Fokus:** Knöpfe, Eingabefelder, Karte und 3D-Ansicht zeigen einen deutlichen Fokusrahmen.
- **Ohne Maus:** Parameterkarte, Baukasten und Landschaftssimulator lassen sich mit den Pfeiltasten und **Enter** bedienen; Karte und 3D-Ansicht nennen ihre Tasten für Bildschirmleser.
- **Pause bei Tab-Wechsel:** Die Simulationsuhr des Landschaftssimulators hält an, solange der Tab verborgen ist, und läuft danach weiter.
- **Noch nicht:** Tasten umbelegen, Textgrösse einstellen, Gamepad, Vollbild. Zielgrössen der Knöpfe sind auf echten Geräten noch nicht nachgemessen.

## Was es ist und was (noch) nicht

- Stilisiert und frei erfunden, keine Geodaten und keine Hydrauliksimulation.
- Entwicklungsansicht (0.x): Prüf- und Diagnosefunktionen (Kurzkontrolle, Tiefenprüfung, Benchmark) stehen im Datei-Menü.
- Die Handy-Bedienung ist im Browser-Emulator geprüft, auf echten Geräten noch nicht systematisch.

## Datenschutz

- Die Welt läuft vollständig lokal; die Datei lädt nichts nach und baut von sich aus keine Netzwerkverbindungen auf.
- Beim Spielen über *Im Browser spielen* liefert GitHub Pages die Datei aus und verarbeitet dabei, wie jeder Webserver, Zugriffsdaten (etwa die IP-Adresse). Mit der heruntergeladenen Datei entfällt auch das.
- Speichern erfolgt über Dateien, die du selbst herunterlädst. Es gibt keinen Browserspeicher.
- Keine Konten, keine Cookies, keine Analyse oder Werbung.

## Prüfsumme

Die Dateien in diesem Repository und im Release sind byte-gleich. SHA-256 (auch in `SHA256SUMS.txt`):

```
d1279fdd27ac843380e5589264162464ac7a2edaa6f7b455000d10371999f285  NIGIN_Weltengenerator_v0_6_3_Offline.html
1b1bc9c576ebd67225d6f5641b8bafac91c204830b0df98ceabae0d33a67f850  NIGIN_Baukasten_v0_6_3_Offline.html
```

Was sich je Version geändert hat, steht in [CHANGELOG.md](CHANGELOG.md).

## Lizenz

Kostenlos spielen und unverändert nicht-kommerziell weitergeben ist erlaubt, mit Herkunftsangabe. Alles Weitere regelt die [NIGIN Spielnutzungs-Lizenz](LICENSE.md).

## Die NIGIN-Welten

Nigin ist ein Füchslein, das mit Tierwesen durch verschiedene Welten zieht. Jede Welt ist eine eigene, offline spielbare Datei:

- [Drei Wesen](https://github.com/marcohost33-maker/nigin-drei-wesen), Fuchs, Rabe und Geist in einer kleinen 3D-Welt · [▶ spielen](https://marcohost33-maker.github.io/nigin-drei-wesen/)
- [Hauswelt](https://github.com/marcohost33-maker/nigin-hauswelt), Atelierhaus und Aarewelt zum Erkunden in 3D · [▶ spielen](https://marcohost33-maker.github.io/nigin-hauswelt/)
- [Wasserwelt](https://github.com/marcohost33-maker/nigin-wasserwelt), interaktive 3D-Wasserwelt mit Wetter und Unterwasser · [▶ spielen](https://marcohost33-maker.github.io/nigin-wasserwelt/)
- **Weltengenerator**, Landschaften aus Parametern und Hex-Baukasten *(du bist hier)*
- [Städtegenerator](https://github.com/marcohost33-maker/nigin-staedtegenerator), Stadtgenerator mit Comic-Studio und Missionen · [▶ spielen](https://marcohost33-maker.github.io/nigin-staedtegenerator/)
- [Vegetation Lab](https://github.com/marcohost33-maker/nigin-vegetation-lab), Wiese und Kornfeld auf Hexfeldern, mit Wind · [▶ spielen](https://marcohost33-maker.github.io/nigin-vegetation-lab/)

<sub>Coworker Research / Coworkerz · gebaut als Mensch-plus-KI-Zusammenarbeit</sub>
