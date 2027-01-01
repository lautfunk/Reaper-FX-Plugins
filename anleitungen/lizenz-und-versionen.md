# Lizenz, Herkunft und Versionen

[Alle Plugins](../README.md)

<a id="quellcode-und-lizenz"></a>

## Quellcode und Lizenz

**Alle eigenen Quelldateien stehen im Repository**, damit andere den Code prüfen, verbessern und weiterentwickeln können: die fünf [JSFX-Skripte](../README.md#enthaltene-plugins), das [Lua-ReaScript](../LautFunk_Render_Ziele.lua) und das [C++-/JUCE-Projekt](../LautFunk_Playlist_Player) mit [Source-Verzeichnis](../LautFunk_Playlist_Player/Source) sowie CMake- und Buildskripten.

- **LautFunk-eigener Code:** [MIT-Lizenz](../LICENSE), mit SPDX-Hinweisen in den JSFX- und Lua-Dateien. Lizenztext und Urheberrechtsvermerk müssen bei Kopien oder wesentlichen Teilen erhalten bleiben.
- **JUCE 9.0.4:** Eigenständige Bedingungen von [JUCE](https://juce.com/legal/juce-9-licence/). Für die VST3-Entwicklung wird nach Auskunft des Projekts die kostenlose **JUCE-Starter-Lizenz** genutzt. Die MIT-Lizenz des LautFunk-Codes überträgt **keine** JUCE-Lizenz an Dritte.
- **Ultraschall Soundboard:** Die Soundbank-/Pad-Idee orientiert sich auch am [Ultraschall-Soundboard](https://github.com/Ultraschall/ultraschall-soundboard), das unter MIT (Copyright © 2014–2021 Daniel Lindenfelser) steht. Wir erhalten den [Original-Lizenztext und die Herkunftshinweise](../LautFunk_Playlist_Player/THIRD_PARTY_NOTICES.md) vorsorglich auch bei unklarem Grad möglicher Übernahmen.
- **Weitere Rechte:** Marken, Logos, Audiosamples, fremde Codebibliotheken und sonstige Drittinhalte sind nur erfasst, soweit die jeweiligen Rechte dies erlauben. Siehe [Lizenz- und Drittanbieterhinweise](../LautFunk_Playlist_Player/DOKUMENTATION/RECHT_LIZENZEN_DE.md).
- **Beiträge:** Pull Requests und nachvollziehbare GitHub-Issues sind willkommen. Bei fremden Codebeiträgen müssen die Beitragenden berechtigt sein, sie unter MIT bereitzustellen.

**MIT erlaubt ausdrücklich auch kommerzielle Weiterverwendung durch andere**; dass LautFunk seine Plugins kostenlos bereitstellt, schränkt diese Rechte nicht ein.

<a id="releases-und-versionen"></a>

## Releases und Versionen

Öffentliche, dauerhaft verfügbare Downloads stehen unter **[GitHub Releases](https://github.com/lautfunk/Reaper-FX-Plugins/releases)**. Entwicklungsstände unter **[GitHub Actions](https://github.com/lautfunk/Reaper-FX-Plugins/actions)** sind zeitlich begrenzte Test-Artefakte und sollten nicht als stabile Veröffentlichung bezeichnet werden.

| Version | Status | Hinweis |
| --- | --- | --- |
| Playlist Player **v1.0.0** | Veröffentlicht | Windows x64 und macOS Universal als VST3 |
| Playlist Player & Soundboard **v2.0–v2.2 DEV** | Entwicklungsfassungen | Soundbänke, Ducking, MIDI und OSC schrittweise ergänzt |
| Playlist Player & Soundboard **v2.3.0** | Vorherige stabile Version | Playlist, Soundboard, getrennte Ausgänge, MIDI und OSC |
| Playlist Player & Soundboard **v2.3.1** | Vorheriges Wartungsrelease | Original-Ultraschall-MIT-Lizenz in beiden Downloadpaketen |
| Playlist Player & Soundboard **v2.3.2** | **Aktuelles Wartungsrelease** | Umlaute und Unicode-Symbole korrekt; Audiofunktionen und Plugin-ID unverändert |

**macOS-Hinweis:** Die macOS-Version ist nur ad-hoc signiert und **nicht Apple-notarisiert**. Je nach Systemeinstellungen kann macOS das Laden blockieren oder zusätzliche Freigaben verlangen.

---

<a id="playlist-soundboard-versionen"></a>

## Versionen des Playlist Player & Soundboard

**Versionen:** Die ursprüngliche Playlist-v1.0 ist über [GitHub Releases](https://github.com/lautfunk/Reaper-FX-Plugins/releases/tag/playlist-v1.0.0) verfügbar. Die v2.3 mit Soundboard und separaten Ausgängen wurde in REAPER als Routing-Testfassung erprobt. Die **v2.3.0** wurde in REAPER getestet und veröffentlicht. Die **v2.3.1** aktualisierte die Lizenz-/Herkunftsdokumentation in den Downloads; **v2.3.2** behebt fehlerhaft dargestellte Umlaute und andere Unicode-Zeichen in der GUI. Beide Wartungsversionen behalten die stabile Plugin-ID `LfS3` und die Audiofunktionen unverändert. Die zwischenzeitlichen Entwicklungsfassungen behalten ihre abweichenden Plugin-IDs und sind **keine automatischen Upgrades** älterer REAPER-Projekte.

### Herkunft und Open-Source-Lizenz

Das Soundboard-Bedienkonzept mit **Soundbänken und Sample-Pads** orientiert sich unter anderem am [Ultraschall Soundboard](https://github.com/Ultraschall/ultraschall-soundboard) des Ultraschall-Projekts. Das Original ist unter der **MIT-Lizenz** veröffentlicht; der ursprüngliche Copyright-Vermerk lautet **Copyright © 2014–2021 Daniel Lindenfelser**. Wir bedanken uns bei den ursprünglichen Entwicklern für ihre Open-Source-Arbeit.

Der **LautFunk Playlist Player & Soundboard** wird als eigenständiges Projekt veröffentlicht und ist **kein offizieller Fork** oder eine Version des Ultraschall-Projekts. Ein Vergleich zentraler C++-Dateien fand keine längeren wörtlich identischen Abschnitte; dies schließt die Übernahme oder Ableitung kleinerer Codebestandteile nicht sicher aus. Deshalb bewahren wir den ursprünglichen Copyright- und Lizenztext vorsorglich auf: [Herkunft und vollständige MIT-Lizenz des Ultraschall Soundboards](../LautFunk_Playlist_Player/THIRD_PARTY_NOTICES.md).

Unser selbst entwickelter Quellcode ist ebenfalls [MIT-lizenziert](../LICENSE); für **JUCE 9** gelten gesonderte Lizenzbedingungen.

Dokumente: [Benutzerhandbuch](../LautFunk_Playlist_Player/README_DE.md) · [Installation für Windows/macOS](../LautFunk_Playlist_Player/DOKUMENTATION/INSTALLATION_DE.md) · [Routing in REAPER](../LautFunk_Playlist_Player/DOKUMENTATION/REAPER_ROUTING_DE.md) · [MIDI/OSC-Befehle](../LautFunk_Playlist_Player/README_DE.md#lokale-osc-stream-deck-steuerung) · [Changelog](../LautFunk_Playlist_Player/CHANGELOG.md) · [Testplan](../LautFunk_Playlist_Player/DOKUMENTATION/TESTPLAN_DE.md) · [Release-Checkliste](../LautFunk_Playlist_Player/DOKUMENTATION/RELEASE_CHECKLIST_DE.md).
