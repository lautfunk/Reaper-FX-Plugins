<a id="fartsynth"></a>

# LautFunk FartSynth 61 v1.0

[Alle Plugins](../README.md) · [Installation](installation-jsfx.md)

## Parametrische Furzsynthese auf 61 MIDI-Tasten

Der **LautFunk FartSynth 61** ist kein Sampleplayer.

Die Klänge werden innerhalb der Synthese-Engine aus analytisch erzeugten Klangbausteinen und neu generierter Resttextur aufgebaut.

Die Engine erzeugt ihre Klänge vollständig innerhalb der Synthese-Engine und lädt beim Spielen keine externen Audiodateien.

Technisch handelt es sich deshalb um eine:

**referenzgebundene parametrische Resynthese**

Version 1.0 besitzt zwei unterschiedliche Spielmodi:

1. **ALLE 12**\
   Zwölf unterschiedliche Klangcharaktere werden gemeinsam über die Tastatur verteilt.
2. **EIN CHARAKTER**\
   Ein einzelner Klangcharakter erhält die vollständige Variantenbelegung über alle 61 Tasten.

Beim Laden startet Version 1.0 automatisch im Modus:

**ALLE 12**

---

<a id="fartsynth-alle-12"></a>

## Modus „ALLE 12“

MIDI **36 bis 95** wird in zwölf Gruppen aus jeweils fünf aufeinanderfolgenden Halbtönen aufgeteilt.

Dabei werden selbstverständlich auch die schwarzen Tasten verwendet.

Jede Gruppe repräsentiert einen eigenen Klangcharakter.

| **Gruppe** | **Charakter**     | **MIDI** |
| ---------- | ----------------- | -------- |
| 01         | Referenz          | 36–40    |
| 02         | Tiefer            | 41–45    |
| 03         | Wechselmuster     | 46–50    |
| 04         | Runder Plopp      | 51–55    |
| 05         | Lockeres Flattern | 56–60    |
| 06         | Feuchtes Blubbern | 61–65    |
| 07         | Arm-Raspel        | 66–70    |
| 08         | Trocken / Kurz    | 71–75    |
| 09         | Blechern          | 76–80    |
| 10         | Tiefes Poltern    | 81–85    |
| 11         | Hohes Schnarren   | 86–90    |
| 12         | Dreifach-Brrap    | 91–95    |

Die fünf Tasten jeder Gruppe besitzen dieselbe grundlegende Bedeutung:

| **Position** | **Variante** | **Wirkung**                                                        |
| ------------ | ------------ | ------------------------------------------------------------------ |
| 1            | Original     | Grundform des jeweiligen Charakters                                |
| 2            | Kurz         | Stark verkürzt und enger geformt                                   |
| 3            | Tief         | Breiter, langsamer und länger                                      |
| 4            | Schnell      | Kompakter und schneller                                            |
| 5            | Wild         | Bewegter, länger und mit stärkerem Geräusch- und Schwingungsanteil |

---

### Die 61. Taste: Zufallsmodus

**MIDI 96** besitzt im Modus „ALLE 12“ eine besondere Funktion.

Sie ist die:

**Zufallstaste**

Beim Spielen werden sämtliche **60 Charakter-/Variantenkombinationen** automatisch durchmischt.

Dabei gilt:

- jede Kombination erscheint einmal
- anschließend wird neu gemischt
- innerhalb eines Durchlaufs gibt es keine Wiederholung
- zwischen zwei Durchläufen wird dieselbe Kombination nicht unmittelbar erneut gespielt

Zusätzlich bleiben die normalen Klangvariationen und Humanize-Funktionen aktiv.

Dadurch erzeugt auch die Zufallstaste nicht bei jedem Durchlauf exakt identische Ergebnisse.

---

<a id="fartsynth-ein-charakter"></a>

## Modus „EIN CHARAKTER“

Durch Anklicken eines Charakterfeldes wird automatisch in den Modus **EIN CHARAKTER** gewechselt.

Der gewählte Charakter steht anschließend auf allen 61 Tasten zur Verfügung.

Die Tastatur verwendet dabei die bereits aus Version 0.9 bekannte Variantenstruktur.

| **MIDI** | **Familie**  | **MIDI** | **Familie**      |
| -------- | ------------ | -------- | ---------------- |
| 36–39    | Reference    | 68–70    | Loose Bass       |
| 40–42    | Loose Flap   | 71–74    | Drooping         |
| 43–46    | Dry Pop      | 75–77    | Rising           |
| 47–49    | Long Flutter | 78–81    | False Start      |
| 50–53    | Stutter      | 82–84    | Unstable         |
| 54–56    | Air Leak     | 85–88    | Double Burst     |
| 57–60    | Wet Gurgle   | 89–92    | Triple Burst     |
| 61–63    | Fast Rattle  | 93–96    | Bathroom Monster |
| 64–67    | Tight Squeak |          |                  |

Über **ALLE 12** kann jederzeit wieder zur Gesamtbelegung gewechselt werden.

Die Schaltfläche **EIN CHARAKTER** ruft anschließend die zuletzt gewählte Einzelauswahl wieder auf.

Das Spielen im Gesamtmodus verändert diese gespeicherte Auswahl nicht.

---

<a id="fartsynth-regler"></a>

## FartSynth-Regler

| **Regler**       | **Funktion**                                                   |
| ---------------- | -------------------------------------------------------------- |
| Pressure         | Stärke des Klangereignisses und Einfluss auf die Detailbreite  |
| Pulse Rate       | Geschwindigkeit und damit auch Tonhöhe der gesamten Klanggeste |
| Timing Variation | Zeitliche Variationen bei neuen Anschlägen                     |
| Air Supply       | Zeitliche Dehnung der Klanggeste                               |
| Air Texture      | Stärke der Resttextur; 0 deaktiviert sie                       |
| Tail Sputter     | Form und Geschwindigkeit später Klangdetails                   |
| Humanize         | Variationen von Form, Timing und Lautstärke                    |
| Closure Ring     | Pegel kurzer schwingender Klanganteile                         |
| Body / Sharpness | Veränderung der Detailbreite und Klanghärte                    |
| Alternation      | Zusätzliche paarweise Zeitverschiebung                         |
| Output dB        | Geglätteter Ausgangspegel                                      |
| Voices           | Anzahl gleichzeitig möglicher Stimmen von 1 bis 12             |
| Release ms       | Ausklang nach dem Loslassen einer Taste                        |
| Bend Depth       | Stärke des Pitchbend-Einflusses                                |

Die grauen Standardregler von JSFX bleiben in der Benutzeroberfläche ausgeblendet.

Alle **17 Parameter** des Plugins sind automatisierbar.

Die Parameternummern der bisherigen Version wurden beibehalten. **Keyboard Mode** wurde als Parameter 17 ergänzt.

---

<a id="fartsynth-midi"></a>

## MIDI-Steuerung des FartSynth

Neben den Reglern lässt sich die Engine über verschiedene MIDI-Controller beeinflussen.

- **Velocity** → Stärke
- **CC1 / Modwheel** → Zeitvariation
- **CC11 / Expression** → Detailbreite
- **Pitchbend** → Geschwindigkeit beziehungsweise Pitch-Verlauf
- **Aftertouch** → zusätzliche Stärke
- **CC64** → Sustain/Haltepedal
- **CC120 / CC123** → Stimmen stoppen

Das Haltepedal hält eine Note, bis das Pedal wieder losgelassen wird.

Die eigentliche Klanggeste bleibt trotzdem endlich und läuft nicht unbegrenzt weiter.

Zum vollständigen Abspielen eines Klanges sollte eine Taste gehalten werden, bis die Klanggeste beendet ist.

Kurzes Antippen startet entsprechend früher die Release-Phase.

Für kontrolliertere Ergebnisse können insbesondere:

- Timing Variation
- Humanize

reduziert werden.

---

## Stimmen und Moduswechsel

Modus- und Charakterwechsel gelten ausschließlich für neu angeschlagene Noten.

Bereits laufende Stimmen behalten ihre ursprüngliche Zuordnung.

Dadurch funktionieren auch:

- Note-Off
- Sustain
- Release

korrekt weiter, wenn während eines gehaltenen Tons der Modus gewechselt wird.

Modus und Charakterauswahl werden zusammen mit den Pluginparametern im REAPER-Projekt beziehungsweise Preset gespeichert.

---

<a id="fartsynth-pruefung"></a>

## Technische Prüfung

Geprüft wurden unter anderem:

- alle 61 Zuordnungen des Gesamtmodus
- alle 732 Charakter-/Tastenkombinationen des Einzelmodus
- mehrere vollständige Zufallsdurchläufe
- laufende Stimmen während Moduswechseln
- Sustain-Pedal bei Moduswechseln
- Parameterspeicherung
- GUI-Klicks
- Ereignisverarbeitung
- Audiopuffer

Alle 61 Tasten lieferten bei 48 kHz endliche Audiosignale ohne Ereignispuffer-Überlauf.

Zusätzlich wurden **28 native Audioregressionen des Einzelmodus bitgenau mit Version 0.9 verglichen**.

REAPER selbst war nicht Bestandteil dieser automatisierten Testumgebung.

Die Benutzeroberfläche wurde offscreen ausgeführt und visuell kontrolliert.

Für den normalen Einsatz ist ausschließlich die eigentliche JSFX-Datei erforderlich.

Der zusätzliche Source-Ordner enthält den reproduzierbaren Builder und die Prüfprogramme.
