<a id="softguard"></a>

# LautFunk SoftGuard v1.1

[Alle Plugins](../README.md) · [Installation](installation-jsfx.md)

## Sanfte Pegelbegrenzung und automatische Sprecheranpassung

**LautFunk SoftGuard** ist ein JSFX-Plugin für REAPER, das Sprachaufnahmen gleichmäßiger und kontrollierbarer machen soll, ohne jede Lautstärkeschwankung hart abzuschneiden.

Im Mittelpunkt stehen zwei Aufgaben:

- **Sprecherbearbeitung:** Einzelne Stimmen werden vorsichtig im Pegel angepasst und gegen außergewöhnlich hohe Sample-Peaks abgesichert.
- **Master-/Bus-Bearbeitung:** Ein gemeinsam gemischtes Signal wird sanft begrenzt. Die endgültigen Veröffentlichungsziele für die Gesamtlautheit und True Peaks werden anschließend im REAPER-Render eingestellt.

Anders als ein kreativer Verzerrer soll SoftGuard möglichst wenig Eigenklang hinzufügen. Die natürliche Betonung und die Dynamik einer Stimme sollen weitgehend erhalten bleiben. Wie transparent die Bearbeitung tatsächlich klingt, hängt vom Eingangssignal und den gewählten Einstellungen ab.

**Version 1.1** besitzt eine vollständig eigene dunkle Benutzeroberfläche. Die grauen REAPER-Standardregler bleiben ausgeblendet; sämtliche 13 Plugin-Parameter sind über die eigene Oberfläche bedienbar und stehen REAPER weiterhin für Presets und Automation zur Verfügung.

<a id="softguard-prinzip"></a>

## Funktionsprinzip: Soft Knee statt harter Pegelkante

Bei einem Hard-Clipper würden Signalanteile oberhalb eines Grenzwerts abgeschnitten. SoftGuard arbeitet stattdessen mit einer **gleitend zunehmenden Pegelreduzierung**.

Die Begrenzung setzt schon **unterhalb des eingestellten Ceilings** ein: Wie früh und wie sanft die Reduzierung ansteigt, bestimmt der Parameter **Soft Knee**.

Wichtige technische Bausteine:

- **Soft Knee:** Übergang von kaum wahrnehmbarer zu stärkerer Begrenzung über einen einstellbaren Pegelbereich von 0 bis 18 dB.
- **Lookahead:** Ein kurzer Audiopuffer lässt den Limiter anstehende Pegelspitzen berücksichtigen. Einstellbar sind 2 bis 20 ms.
- **Stereo-Linking:** Linker und rechter Kanal erhalten die gleiche Limiter-Gain-Reduktion, sodass das Stereobild nicht durch unterschiedliche Limiter-Regelung verschoben werden soll.
- **Release:** Nach einer Pegelspitze wird die Reduktion geglättet zurückgenommen. Der Regler reicht von 40 bis 500 ms.
- **Sample-Peak-Schutz:** Eine zusätzliche Ausgangsbegrenzung hält den Sample-Peak-Pegel innerhalb des gewählten Ceilings. Bei sehr extremen Eingangssignalen kann dieser Sicherheitsmechanismus dennoch abrupter eingreifen als die eigentliche Soft-Knee-Kennlinie.

Der Auto-Leveler ist von dieser Spitzenbegrenzung getrennt. Er reagiert deutlich langsamer als der Limiter und soll Unterschiede in der durchschnittlichen Sprachlautheit ausgleichen, nicht einzelne Silben wegdrücken.

<a id="softguard-modi"></a>

## Sprecher- und Master-Modus

Oben in der Oberfläche gibt es zwei Schaltflächen:

### SPRECHER / EINZELSPUR

Dieser Modus ist für eine einzelne Sprachspur vorgesehen, beispielsweise eine getrennte Mikrofonaufnahme in einer Podcastproduktion.

**Werkseinstellungen:**

| Einstellung | Wert | Zweck |
| --- | --- | --- |
| Aktivsprache-Ziel | ca. **−18 LUFS** | Näherungsweises Ziel während aktiver Sprache |
| Sample Peak Ceiling | **−12 dBFS** | Begrenzung außergewöhnlicher Spitzen |
| Auto-Leveler | **An** | Langsamer Ausgleich der Sprachlautheit |
| Maximale Leveler-Anpassung | **±9 dB** | Verhindert zu starke automatische Verstärkung oder Absenkung |
| Aktivitätsschwelle | ca. **−38 LUFS** | Verhindert, dass der Leveler in Sprechpausen gezielt Hintergrundgeräusche hochzieht |

Das Ziel von −18 LUFS ist **kein garantierter Integrated-LUFS-Wert** für die komplette Spur. Es ist ein Regelziel auf Basis einer geglätteten, K-gewichteten Lautheitsschätzung. Eine Stimme kann je nach Sprechweise, Pausen, Dynamik und Aufnahmepegel davon abweichen.

### MASTER / BUS

Dieser Modus ist für einen Sprachbus oder die fertige Sprechersumme vorgesehen.

**Werkseinstellungen:**

| Einstellung | Wert | Zweck |
| --- | --- | --- |
| Master Sample Peak Ceiling | **−1 dBFS** | Echtzeit-Sample-Peak-Begrenzung |
| Master Auto-Leveler | **Aus** | Vermeidet eine zusätzliche laufende Lautheitskorrektur als Standard |
| Optionales Live-Lautheitsziel | ca. **−14 LUFS** | Nur relevant, wenn der Master-Leveler ausdrücklich eingeschaltet wird |

**Wichtig:** Die Master-Anzeige des Plugins ist **keine normgerechte Messung von Integrated LUFS**. Auch das Limiter-Ceiling von −1 dBFS ist **kein True-Peak-Limit**. Für das eigentliche Podcast-Mastering wird daher die REAPER-Renderfunktion eingesetzt.

Das separate Render-Skript unterstützt als Startwerte:

- **−14 LUFS-I** für die integrierte Lautheit der vollständigen Datei.
- **−1 dBTP** als True-Peak-Obergrenze. Dieser Wert bietet für anschließende MP3- und AAC-Kodierung mehr Reserve als −0,1 dBTP.

Wer −0,1 dBTP verwenden möchte, kann den Zielwert im Render-Skript entsprechend ändern. Nach der Kodierung sollten die tatsächlichen Peaks überprüft werden.

<a id="softguard-bedienung"></a>

## Bedienelemente und Anzeigen

SoftGuard v1.1 verwendet ein dunkelblaues, skalierbares Interface mit türkisfarbenen Anzeigen. Es orientiert sich an der Gestaltung anderer LautFunk-Audioeffekte.

Die grauen Standardregler von REAPER sind ausgeblendet. Sämtliche Einstellungen können **direkt in der Plugin-Oberfläche** mit der Maus verändert werden: Regler anklicken und ziehen oder das Mausrad für einzelne Schritte verwenden.

| Bedienelement | Funktion |
| --- | --- |
| Sprecher / Einzelspur | Aktiviert das Sprachspur-Profil |
| Master / Bus | Aktiviert die Bearbeitung für Summen- oder Masterspuren |
| Aktivsprache-Ziel | Näherungsweises Lautheitsziel des Sprecher-Levelers |
| Live-Lautheitsziel | Näherungsweises Ziel des optionalen Master-Levelers |
| Voice Ceiling | Sample-Peak-Obergrenze für Einzelsprecher |
| Master Ceiling | Sample-Peak-Obergrenze für Master/Bus |
| Soft Knee | Breite des weichen Übergangs unterhalb des Ceilings |
| Lookahead | Vorausschauzeit der Limiter-Verarbeitung; erzeugt eine entsprechende Verzögerung |
| Limiter Release | Geschwindigkeit, mit der die Pegelreduzierung nachlässt |
| Maximale Anpassung | Zulässiger Verstärkungs-/Absenkungsbereich des Auto-Levelers |
| Aktivitäts-Schwelle | Mindestlautheit, ab der sich der Auto-Leveler neu orientiert; kein Noise Gate |
| Auto-Leveler | Aktiviert/deaktiviert den langsamen Sprecher-Pegelabgleich |
| Master Leveler | Optionaler, standardmäßig deaktivierter Live-Pegelabgleich im Master-Modus |
| Bypass | Umgeht die Klangbearbeitung, behält aber den Latenzausgleich bei |

### Live-Anzeigen

Die Oberfläche zeigt zusätzlich:

- **Kurzzeit-Pegel:** geglättete, K-gewichtete Lautheitsschätzung (keine LUFS-I-Messung).
- **Leveler-Gain:** aktuelle Verstärkung oder Absenkung durch den Auto-Leveler in dB.
- **Limiter-Reduktion:** aktuelle Gain-Reduktion in dB.
- **Ausgangs-Sample-Peak:** momentaner Sample-Peak-Pegel in dBFS.
- **Aktuelles Ceiling:** wirksame Sample-Peak-Obergrenze des gewählten Modus.

Die **13 REAPER-Parameter** bleiben trotz ausgeblendeter Standardregler speicherbar und automatisierbar. Änderungen im eigenen Interface werden an die Parametersteuerung von REAPER weitergegeben.

<a id="softguard-workflow"></a>

## Empfohlener Podcast-Workflow

Ein sinnvolles Projekt mit zwei getrennt aufgenommenen Sprecherstimmen lässt sich so aufbauen:

1. **Mikrofonspur A:** SoftGuard im Modus **Sprecher / Einzelspur** verwenden. Mit −18 LUFS als Näherungsziel aktiver Sprache und −12 dBFS als Sample-Peak-Ceiling beginnen.
2. **Mikrofonspur B:** Eine zweite Instanz mit denselben Ausgangswerten einsetzen. Unterschiedliche Mikrofonpegel, Sprechweisen und Abstände können bei Bedarf individuell korrigiert werden.
3. **Sprachbus:** Beide Spuren zusammenführen. Die Summe zweier Signale kann höhere Spitzen erzeugen als die Einzelspuren; deshalb die Bus- und Masterpegel kontrollieren.
4. **Master:** SoftGuard im Modus **Master / Bus** verwenden. Den zusätzlichen Master-Leveler zunächst ausgeschaltet lassen, damit die Stimme nicht mehrfach automatisch nachgeregelt wird.
5. **Rendern:** Die fertige Folge über REAPER auf **−14 LUFS-I** normalisieren und mit **−1 dBTP** als True-Peak-Grenze ausgeben. Das beiliegende Lua-Skript vereinfacht das Setzen dieser Renderziele.
6. **Kontrolle:** Den Export auf Lautheit, True Peaks und hörbare Nebenwirkungen wie Pumpen, überbetonte Atmer oder verzerrte Konsonanten prüfen. Bei MP3/AAC möglichst auch die kodierte Datei überprüfen.

Die Werte sind **empfohlene Startpunkte** und keine Pflichtwerte für jede Aufnahme. Insbesondere bei stark wechselnden Sprechabständen oder ausgeprägter Dynamik kann eine ergänzende manuelle Lautstärkeautomation sinnvoller sein, als den Auto-Leveler aggressiver einzustellen.

<a id="softguard-installation"></a>

## Installation und optionales Render-Skript

Im SoftGuard-v1.1-Paket befinden sich:

```
Effects/
└── LautFunk/
    └── LautFunk_SoftGuard.jsfx
Scripts/
└── LautFunk_Render_Ziele.lua
README_DE.txt
```

### JSFX installieren

1. In REAPER **Options → Show REAPER resource path in explorer/finder** öffnen.
2. `LautFunk_SoftGuard.jsfx` nach `Effects/LautFunk/` kopieren.
3. Falls eine ältere SoftGuard-Version vorhanden ist, ihre Datei vorher sichern und ersetzen.
4. REAPER neu starten oder den Effekt neu laden. Im FX-Browser nach **LautFunk SoftGuard** suchen.
5. Über die beiden Schaltflächen oben zwischen **Sprecher** und **Master** wechseln.

### Lua-Skript für den Export

Das optionale Skript `LautFunk_Render_Ziele.lua` wird über die **Aktionsliste** von REAPER geladen (Actions → Show action list → ReaScript laden).

Beim Start fragt es nach zwei Zielwerten:

- **Integrated LUFS**, voreingestellt auf `-14`
- **True Peak dBTP**, voreingestellt auf `-1.0`

Das Skript setzt diese Normalisierungs- und Brickwall-True-Peak-Ziele in den Render-Einstellungen des aktuellen Projekts. **Es startet keinen Render**, ändert nicht das Ausgabeformat und bearbeitet die Quellspuren nicht. Die Werte im Renderdialog vor dem Export kontrollieren.

Das JSFX-Plugin funktioniert ohne das Lua-Skript. Für die endgültige LUFS-I-/True-Peak-Begrenzung müssen dann die entsprechenden REAPER-Renderoptionen von Hand eingestellt werden.

<a id="softguard-grenzen"></a>

## Messung, Latenz und technische Grenzen

- Die Lautheitsschätzung im Plugin orientiert sich an einer **K-gewichteten Messung** und an zeitlich geglätteter Energie. Sie ersetzt **keine vollständige, normgerechte LUFS-I-Analyse** mit der dazugehörigen Programmauswertung und Gating-Logik.
- Das Plugin begrenzt **Sample Peaks**, nicht direkt **True Peaks** zwischen den Samples. Der spätere True-Peak-Schutz im Renderdialog ist deshalb kein optionaler Ersatz für einen Test, sondern Bestandteil des empfohlenen Mastering-Ablaufs.
- **Lookahead erzeugt Latenz.** Bei den Werkseinstellungen beträgt die gemeldete DSP-Verzögerung ungefähr 6 ms; hinzu kommen die üblichen Puffer- und Hardwarelatenzen. REAPER kann diese Plugin-Verzögerung bei der Wiedergabe ausgleichen.
- Der Auto-Leveler arbeitet absichtlich langsam. Er soll nicht jeden Lautstärkeunterschied innerhalb einer Silbe korrigieren; der Limiter kümmert sich um die Spitzen.
- Das **Aktivitäts-Gate** steuert nur die automatische Lautheitsanpassung; es schaltet das Audiosignal nicht stumm und ist keine Rauschunterdrückung.
- Ein zu hoher Gain-Bereich kann Hintergrundgeräusche und Atmer mit anheben. Wer ein möglichst natürliches Ergebnis möchte, sollte mit moderaten Einstellungen beginnen.
- Der Bypass gibt das zeitlich angepasste Originalsignal aus, damit beim Umschalten der zeitliche Versatz erhalten bleibt.

SoftGuard v1.1 wurde für REAPER als JSFX erstellt. Die aktuelle Version wurde vom Nutzer in REAPER ausprobiert und als funktionierend zurückgemeldet. Damit ist allerdings noch **keine messtechnische Zertifizierung** der LUFS- oder True-Peak-Eigenschaften verbunden.

Technische Referenzen: [REAPER JSFX](https://www.reaper.fm/sdk/js/js.php), [REAPER Render](https://www.reaper.fm/).
