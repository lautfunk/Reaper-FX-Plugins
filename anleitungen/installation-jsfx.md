<a id="installation"></a>

# JSFX-Installation in REAPER

[Alle Plugins](../README.md)

Die LautFunk-Sammlung enthält **JSFX-Plugins** und den separat installierbaren **Playlist Player als VST3-Instrument**.

**JSFX** werden in den REAPER-Ressourcenordner `Effects` kopiert. **Der Playlist Player als VST3** wird in den VST3-Ordner des Betriebssystems installiert (siehe [Playlist Player – Installation](playlist-player-v1.md#playlist-player-installation)).

Für die JSFX-Dateien genügt das Kopieren in den REAPER-Ordner:

`Effects`

Die folgenden JSFX-Installationsschritte gelten **nicht** für den Playlist Player als VST3.

## Empfohlene Methode

In REAPER:

**Options → Show REAPER resource path in explorer/finder**

beziehungsweise sinngemäß in einer deutschen Oberfläche:

**Optionen → REAPER-Ressourcenpfad im Explorer/Finder anzeigen**

REAPER öffnet anschließend den persönlichen Ressourcenordner.

Darin befindet sich:

```
Effects

```

Wir empfehlen, darin einen eigenen LautFunk-Unterordner anzulegen:

```
REAPER/
└── Effects/
    └── LautFunk/
        ├── LautFunk_Digital_Glitch
        ├── LautFunk_Voice_Scrambler
        ├── LautFunk_SoftGuard.jsfx
        └── LautFunk_FartSynth_61_v1.0.jsfx

```

Diese Struktur hält den FX-Browser übersichtlich.

---

<a id="installationspfade"></a>

## Typische JSFX-Installationspfade für JSFX

Die tatsächlichen Pfade können abhängig von Betriebssystem, REAPER-Version und einer eventuell verwendeten portablen Installation abweichen.

Der Weg über **Show REAPER resource path** ist deshalb grundsätzlich zu bevorzugen.

### Windows

Typischerweise:

```
%APPDATA%\REAPER\Effects\

```

beziehungsweise:

```
C:\Users\DEIN-BENUTZERNAME\AppData\Roaming\REAPER\Effects\

```

Zum Beispiel:

```
C:\Users\DEIN-BENUTZERNAME\AppData\Roaming\REAPER\Effects\LautFunk\

```

### macOS

Typischerweise:

```
~/Library/Application Support/REAPER/Effects/

```

### Linux

Typischerweise:

```
~/.config/REAPER/Effects/

```

Bei einer portablen REAPER-Installation befindet sich der `Effects`-Ordner innerhalb des jeweiligen portablen REAPER-Ressourcenverzeichnisses.

---

<a id="plugins-laden"></a>

## Plugins in REAPER laden

Nach dem Kopieren bzw. Installieren des jeweiligen Plugins:

1. REAPER starten beziehungsweise zu REAPER zurückkehren.
2. Eine Audio- oder MIDI-Spur auswählen.
3. Auf **FX** klicken.
4. Im FX-Browser nach `LautFunk` suchen.
5. Das gewünschte Plugin auswählen.

Zum Beispiel:

```
LautFunk Digital Glitch

```

```
LautFunk Voice Scrambler

```

oder:

```
LautFunk SoftGuard

```

oder:

```
LautFunk FartSynth 61

```

oder (nach separater VST3-Installation):

```text
LautFunk Playlist Player
```

Falls ein Plugin nicht sofort angezeigt wird, kann der FX-Browser geschlossen und erneut geöffnet werden.

Alternativ REAPER neu starten beziehungsweise die FX-Liste aktualisieren. Beim Playlist Player gegebenenfalls unter **Preferences → Plug-ins → VST** einen VST-Rescan durchführen.

Beim FartSynth muss zusätzlich:

- eine MIDI-Spur scharf geschaltet
- das Monitoring aktiviert

werden.

Auch die virtuelle Bildschirmtastatur benötigt eine laufende Audioverarbeitung.

---

<a id="anforderungen"></a>

## Anforderungen

- **REAPER** mit JSFX-Unterstützung für die JSFX-Plugins bzw. mit VST3-Unterstützung für den Playlist Player
- **JSFX-Plugins:** Windows, macOS oder Linux; keine zusätzliche VST-Installation
- **Playlist Player v1.0:** Windows x64 oder macOS (Intel/Apple Silicon); separate VST3-Installation
- **Playlist Player:** Zugriff auf lokale MP3-/WAV-Dateien und ein aktives REAPER-Audiogerät
- Für den **fertigen Playlist Player** ist keine separate JUCE-Installation nötig; für das **Kompilieren des Quellcodes** werden CMake, C++-Compiler und JUCE benötigt

Beim FartSynth können sehr dichte Klangereignisse mit vielen gleichzeitig aktiven Stimmen entsprechend mehr Rechenleistung benötigen.

Falls erforderlich:

- Stimmenanzahl reduzieren
- Audiopuffer vergrößern

Die Werkseinstellung des FartSynth verwendet acht Stimmen.
