# LautFunk – Audio-Plugins für REAPER und VST3-Hosts

Kostenlose Audiowerkzeuge für Podcasts, Livestreams, Hörspiele und Musik. Damit kannst du Stimmen verfremden, Pegel angleichen, Musik einspielen oder ungewöhnliche Klänge erzeugen.

[Plugin aussuchen](#enthaltene-plugins) · [Downloads](https://github.com/lautfunk/Reaper-FX-Plugins/releases) · [Installation](#installation) · [Problem melden](https://github.com/lautfunk/Reaper-FX-Plugins/issues)

<a id="inhaltsverzeichnis"></a>
<a id="enthaltene-plugins"></a>

## Welches Plugin brauche ich?

| Ich möchte … | Plugin | Art |
| --- | --- | --- |
| <a id="playlist-soundboard-vst3"></a>Musik und Einspieler im Podcast oder Stream abspielen | **Playlist Player & Soundboard v2.3.2** · [Anleitung](LautFunk_Playlist_Player/README_DE.md) | VST3 |
| <a id="softguard"></a>Sprecher gleichmäßig laut machen und Spitzen abfangen | **SoftGuard v1.1** · [Anleitung](anleitungen/softguard.md) · [Datei](LautFunk_SoftGuard.jsfx) | JSFX |
| <a id="voice-transformer"></a>Tonhöhe und Charakter einer Stimme ändern | **Voice Transformer v1.0** · [Anleitung](anleitungen/voice-transformer.md) · [Datei](LautFunk_Voice_Transformer_v1.0.jsfx) | JSFX |
| <a id="voice-scrambler"></a>eine Stimme wie verschlüsselten Funk klingen lassen | **Voice Scrambler v2.2** · [Anleitung](anleitungen/voice-scrambler.md) · [Datei](LautFunk_Voice_Scrambler_v2.2.jsfx) | JSFX |
| <a id="digital-glitch"></a>digitale Aussetzer und Störungen erzeugen | **Digital Glitch v1.2** · [Anleitung](anleitungen/digital-glitch.md) · [Datei](LautFunk_Digital_Glitch.jsfx) | JSFX |
| automatisch wechselnde MIDI-Muster erzeugen | **MIDI Chaos Engine 61 v1.4.1 (Beta)** · [Anleitung](LautFunk_MIDI_Chaos_Engine/README.md) · [Datei](LautFunk_MIDI_Chaos_Engine/Effects/LautFunk/LautFunk_MIDI_Chaos_Engine_v1.jsfx) | JSFX |
| <a id="fartsynth"></a>Furzgeräusche auf 61 Tasten spielen | **FartSynth 61 v1.0** · [Anleitung](anleitungen/fartsynth.md) · [Datei](LautFunk_FartSynth_61_v1.0.jsfx) | JSFX |

Zu SoftGuard gibt es ein [Zusatzskript für den Export](LautFunk_Render_Ziele.lua).

Die MIDI Chaos Engine erzeugt selbst keinen Ton. Du brauchst dahinter ein Instrument, zum Beispiel den FartSynth. Sie ist noch eine Beta: Ein allgemeiner Praxistest in REAPER war erfolgreich, ausführliche Tests einzelner Funktionen fehlen.

<a id="installation"></a>

## Installation

Es gibt zwei Arten von Plugins. Sie werden unterschiedlich installiert.

**JSFX** laufen nur in REAPER, unter Windows, macOS und Linux:

1. Datei aus der Tabelle herunterladen.
2. In REAPER **Options → Show REAPER resource path in explorer/finder** öffnen.
3. Datei dort in den Ordner `Effects` kopieren, am besten in einen Unterordner `LautFunk`.
4. In REAPER auf einer Spur **FX** öffnen und nach `LautFunk` suchen.

Mehr Hilfe steht in der [ausführlichen JSFX-Anleitung](anleitungen/installation-jsfx.md).

**VST3** betrifft nur den Playlist Player & Soundboard, für Windows x64 und macOS. Lade das Paket bei den [Releases](https://github.com/lautfunk/Reaper-FX-Plugins/releases/tag/playlist-soundboard-v2.3.2) herunter und folge der [VST3-Anleitung](LautFunk_Playlist_Player/DOKUMENTATION/INSTALLATION_DE.md).

**Hinweis für macOS:** Das Plugin ist nicht von Apple beglaubigt („notarisiert“). macOS kann das Laden deshalb blockieren oder nach einer zusätzlichen Freigabe fragen.

## Playlist Player & Soundboard

- Playlist für WAV- und MP3-Dateien
- Soundboard mit 24 Pads pro Bank und beliebig vielen Bänken
- Musik wird auf Wunsch automatisch leiser, wenn ein Einspieler läuft
- Steuerung über MIDI oder lokales OSC, mit Bitfocus Companion auch per Stream Deck

Normalerweise kommen Musik und Einspieler gemeinsam aus einem Stereo-Ausgang. Wer sie getrennt mischen möchte, findet den Weg unter [Routing in REAPER](LautFunk_Playlist_Player/DOKUMENTATION/REAPER_ROUTING_DE.md).

[Benutzerhandbuch](LautFunk_Playlist_Player/README_DE.md) · [Änderungen](LautFunk_Playlist_Player/CHANGELOG.md) · [Anleitung für die alte Version 1.0](anleitungen/playlist-player-v1.md)

<a id="quellcode-und-lizenz"></a>

## Lizenz

Unser eigener Code steht unter der [MIT-Lizenz](LICENSE). Du darfst ihn nutzen, verändern und weitergeben, auch kommerziell. Der Lizenz- und Urheberhinweis muss dabei erhalten bleiben.

Für das verwendete Framework JUCE gelten eigene Bedingungen. Die Idee der Soundbänke orientiert sich auch am [Ultraschall Soundboard](https://github.com/Ultraschall/ultraschall-soundboard) von Daniel Lindenfelser. Danke dafür! Der Playlist Player ist ein eigenständiges Projekt und keine offizielle Version davon.

[Lizenz, Herkunft und Versionen im Einzelnen](anleitungen/lizenz-und-versionen.md) · [Hinweise zu fremdem Code](LautFunk_Playlist_Player/THIRD_PARTY_NOTICES.md)

## Mitmachen

Fehlerberichte, Ideen und Verbesserungen sind willkommen. Wie das geht, steht unter [Mitmachen](CONTRIBUTING.md).

<a id="ueber-lautfunk"></a>

## Über LautFunk

Die Plugins sind für unsere eigenen Podcasts und Klangexperimente entstanden. Wir stellen sie kostenlos bereit und verdienen damit kein Geld.

Mal kontrolliert. Mal experimentell. Und manchmal vollkommen absurd.

**Audio muss nicht immer sauber sein, um interessant zu klingen.**

[LautFunk-Blog und Podcasts](https://lautfunk.uber.space/)
