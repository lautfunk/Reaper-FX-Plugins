<a id="voice-transformer"></a>

# LautFunk Voice Transformer v1.0

[Alle Plugins](../README.md) · [Installation](installation-jsfx.md)

Stimmveränderer für REAPER mit acht Profilen, automatischer Einmessung und getrennten Reglern für Tonhöhe, Formanten und Stimmcharakter. Stand: 1. Oktober 2026.

<a id="vt-neu"></a>

## Neu in 1.0

**Korrigierte Phasenfortführung:** In v0.2 verwendete jede FFT-Frequenzzelle einen eigenen Phasenakkumulator. Wenn eine Spektralspitze beim Sprechen in eine benachbarte Zelle wanderte, konnte sie eine unpassende Phasenhistorie übernehmen. v1.0 speichert nach jeder Phasenbindung den zusammenhängenden Zustand aller Analysezellen. Bewegte Spektralspitzen übernehmen dadurch die bereits gebundene Phase ihrer Umgebung.

Der Fehler ließ sich mit einem gleich lauten, gleitenden Sinuston reproduzieren. Bei −5 Halbtönen sank der Variationskoeffizient der Ausgangshüllkurve im festgelegten Testabschnitt von etwa **0,213 auf 0,058**, also von 21,3 % auf 5,8 %. Das misst eine konkrete unerwünschte Pegelschwankung. Es bedeutet weder „73 % weniger Artefakte“ allgemein noch eine nachgewiesene Verbesserung jeder Stimme. Die vollständigen Werte und Testbedingungen stehen im Prüfbericht.

**Alter Mann:** Die gestalterischen Grundwerte bleiben bei 140 Hz und Resonanzfaktor 0,91. Die Korrektur der Verarbeitung soll die bereits gelungene Klangrichtung sauberer wiedergeben.

**Alte Frau:** Der Tonhöhenbezug beträgt jetzt 160 statt 180 Hz, der Resonanzfaktor 0,95 statt 1,01. Bei Sarahs gemessenen 185 Hz / Mittel sind das ungefähr **−2,5 Halbtöne Pitch und −0,9 Halbtöne Formanten**, statt bisher −0,5 / +0,2. Dazu kommen stärker ausgeprägte, aber regelbare Änderungen an Körper, Mitten und Luftigkeit. Das sind künstlerische Profilwerte, keine medizinisch bestimmten Altersgrenzen.

**Kontinuierliche Altersfärbung:** Atemtextur und kleine Amplitudenänderungen werden nun fortlaufend und geglättet im Audiosignal erzeugt. Die frühere zufällige Rauschphase pro FFT-Fenster entfällt. Atemtextur folgt dem Pegel des verzögerten Effektsignals und verstummt bei Stille. Stimmzittern und zusätzliche Sättigung bleiben standardmäßig ausgeschaltet.

Die Einmessung, die hohe Konsonantenbearbeitung und die vier Qualitätsstufen aus v0.2 bleiben enthalten. Unterhalb von 1,8 kHz gibt es weiterhin keinen vom Stimmhaftigkeitsdetektor gesteuerten Rückfall zum Originalsignal. Der Artikulationsregler kann oberhalb davon eingefärbte Anteile der Eingangsreibegeräusche beimischen.

<a id="vt-erster-test"></a>

## Installation und erster Test

1. In REAPER **Options → Show REAPER resource path in explorer/finder** öffnen.
2. `LautFunk_Voice_Transformer_v1.0.jsfx` in `Effects/LautFunk/` ablegen. Den Unterordner bei Bedarf anlegen. Auf die Endung `.jsfx` achten.
3. FX-Liste aktualisieren oder REAPER neu starten. Die bisherige Instanz deaktivieren und **LautFunk Voice Transformer v1.0** als neue Instanz laden. Zwei aktive Instanzen hintereinander würden den Effekt doppelt anwenden. Bestehende Projekte wechseln durch den neuen Dateinamen nicht automatisch auf v1.0.
4. Passenden Mikrofoneingang und im Plugin **Links**, **Rechts** oder **L + R** wählen. Monitoring beziehungsweise die Wiedergabe einer Aufnahme starten.
5. Zunächst **Studio** verwenden. Unter **Einmessen: Ausgangslage** auf **Automatisch** stellen, dann oben **Einmessen** anklicken und normal sprechen.
6. Gewünschtes Zielprofil wählen. Für den ersten Vergleich: **Verwandlung 100 %, Effektanteil 100 %, Alterscharakter 65 %, Rauheit 0 %, Stimmzittern 0 %**, Feinwerte 0. Der Schalter oben muss **Effekt an** anzeigen.

Die einzelne JSFX-Datei ist vollständig. Zusätzliche Modelle, DLLs oder eine Internetverbindung sind nicht nötig. Die verarbeitete Stimme liegt mono auf beiden Ausgangskanälen.

<a id="vt-einmessung"></a>

## Einmessung

Die Einmessung sammelt stimmhafte Abschnitte mit ausreichender Erkennungssicherheit und bestimmt deren Median. Sie endet frühestens nach 3 Sekunden verarbeiteter Audiozeit, sobald mindestens 2 Sekunden gültiges Material vorliegen. Nach 8 Sekunden wird mit mindestens 1 Sekunde gültigem Material ausgewertet; andernfalls erscheint „Zu wenig Sprache“ und die bisherigen Werte bleiben erhalten. Ein zweiter Klick auf den Messknopf bricht ab.

Bei geöffneter Oberfläche beendet eine zusätzliche Zeitüberwachung eine stockende Messung nach ungefähr 10 Sekunden mit „Kein Audio / Timeout“. Wenn sowohl Audioverarbeitung als auch Oberfläche nicht laufen, kann kein Timer ausgeführt werden; beim Wiederöffnen wird der Zustand überprüft.

| Gemessene Stimmbasis | Automatischer Resonanz-Startwert |
| --- | --- |
| Unter 155 Hz | Tief |
| 155 bis unter 220 Hz | Mittel |
| Ab 220 Hz | Hoch |

Diese Zuordnung ist eine klangliche Ausgangshilfe. Sie erkennt weder Alter noch Geschlecht und misst nicht die anatomische Größe des Vokaltrakts. Wenn „Hoch“ besser klingt, darf diese Einstellung unabhängig vom Messwert gewählt werden.

Ein Klick auf Tief/Mittel/Hoch schaltet auf **Manuell** um und erhält die gemessene Stimmbasis. Auch während einer Messung wird eine manuelle Auswahl respektiert. Für eine neue automatische Zuordnung wieder auf **Automatisch** schalten und einmessen. Die akzeptierte Stimmbasis liegt zwischen 70 und 350 Hz; Flüstern, Knarren, Musik oder starke Nebengeräusche können die Messung erschweren. Studio ist der vorgesehene Ausgangspunkt für die Einmessung.

<a id="vt-profile"></a>

## Profile und Klangregler

| Profil | Tonhöhenbezug | Gestalterische Richtung |
| --- | --- | --- |
| Neutral | Eigene Stimmbasis | Keine profilbedingte Pitch-/Formantverschiebung |
| Frau | 205 Hz | Hellerer erwachsener Stimmcharakter |
| Mann | 135 Hz | Tieferer erwachsener Stimmcharakter |
| Junge | 270 Hz | Kindlicher Klangentwurf A |
| Mädchen | 295 Hz | Kindlicher Klangentwurf B |
| Jugendlich | 230 Hz | Leichter, jüngerer Stimmcharakter |
| Alter Mann | 140 Hz | Tieferer Alterscharakter |
| Alte Frau | 160 Hz | Alterscharakter mit abgesenkter Tonhöhe und Resonanz |

Der natürliche Tonhöhenverlauf wird proportional verschoben, nicht auf eine feste Note gezogen. Die Profilnamen beschreiben Klangentwürfe. Sprechweise und Artikulation bleiben von der sprechenden Person geprägt; ein bestimmtes Alter oder eine neue Sprecheridentität wird nicht garantiert.

| Regler | Funktion |
| --- | --- |
| Verwandlung | Stärke der Pitch-/Formantverschiebung und der zusätzlichen Charakterregler |
| Tonhöhe fein | Zusätzliche Tonhöhenkorrektur relativ zum Profil |
| Formanten fein | Resonanzfarbe unabhängig von der Tonhöhe: links größer/dunkler, rechts kleiner/heller |
| Effektanteil | Mischung mit dem zeitlich angepassten Eingang; für Rollenstimmen mit 100 % beginnen |
| Alterscharakter | Nur für beide Altersprofile: Klangfarbe, etwas Luftigkeit und kleine kontinuierliche Amplitudenänderungen. Standard 65 %. |
| Rauheit / Sättigung | Optionale milde Sättigung für alle Profile. Standard 0 %. |
| Stimmzittern | Optionales unregelmäßiges Vibrato für alle Profile. Standard 0 %. |
| Artikulation | Hohe Reibegeräusche mit angepasster Zielklangfarbe teilweise erhalten. Standard 65 %. |
| Luftigkeit | Zusätzliches gefiltertes Atemrauschen; die Altersfärbung wird separat durch Alterscharakter gesteuert |
| Helligkeit / Körper | Breite Klangkorrektur der Höhen beziehungsweise tiefen Frequenzen |
| Glättung | Übergangszeit bei Änderungen der Klangparameter; keine Rauschunterdrückung |
| Stimmbasis | Gemessene oder manuell eingestellte mittlere Grundfrequenz |
| Eingang / Ausgang | Pegel vor der Analyse beziehungsweise nach der Effektmischung |

Manuelle Helligkeit, Körper und Luftigkeit bleiben unabhängig von „Verwandlung“ einstellbar. Die gesamte Pitch-Verschiebung ist auf ±18, die Formantverschiebung auf ±9 Halbtöne begrenzt.

Balken ziehen, Mausrad verwenden oder den Zahlenbereich anklicken und einen Wert eingeben. Enter übernimmt, Escape verwirft. Rechtsklick setzt den Standardwert zurück. **Feinwerte Reset** stellt auch Alterscharakter, Rauheit und Stimmzittern zurück; Profil, Einmessung und Effektanteil bleiben erhalten. Die Reihenfolge der 22 speicher- und automatisierbaren Parameter ist gegenüber v0.2 unverändert.

<a id="vt-qualitaet"></a>

## Qualität und Latenz

| Qualität | 44,1 kHz | 48 kHz | 96 kHz |
| --- | --- | --- | --- |
| Live | 23,2 ms | 21,3 ms | 21,3 ms |
| Balanced | 46,4 ms | 42,7 ms | 42,7 ms |
| Studio | 92,9 ms | 85,3 ms | 85,3 ms |
| Detail | 185,8 ms | 170,7 ms | 170,7 ms |

Die Tabelle zeigt die **DSP-Verzögerung des Plugins**. Audiointerface und Hostpuffer kommen beim Live-Monitoring hinzu. Studio lässt mehr Reserve für höchstens 200 ms Gesamtlatenz. Detail kann bestimmte Klänge verbessern, aber schnelle Konsonanten stärker zeitlich verwischen. Beide Modi vergleichen. Ein Qualitätswechsel leert die Audiopuffer und kann kurz unterbrechen.

REAPER erhält die Verzögerung für den Latenzausgleich. Der Originalvergleich verwendet denselben Zeitversatz und umgeht Effektpegel und Begrenzer; Effektanteil 0 % behält dagegen die eingestellten Pegel und den Begrenzer bei. Der Begrenzer ist kein Lautheitsabgleich.

<a id="vt-pruefung"></a>

## Prüfung und Grenzen

`LautFunk_Voice_Transformer_v1.0_Pruefbericht.json` dokumentiert 32 bestandene Prüfungen aus dem nativen REAPER-7.81-Batch-Konverter unter Linux: automatische und manuelle Einmessung, wiederholte Messung, Abbruch, Zeitüberschreitung, neutrale Rekonstruktion, Sampleraten, Stille, Extremwerte, Profiltonhöhen und den Vergleich gleitender Testtöne zwischen v0.2 und v1.0.

Der Effekt bleibt eine eigenständige spektrale STFT-/Pitch-/Formant-Verarbeitung. Rubber Band R3, WORLD und neuronale Voice Conversion sind nicht eingebaut. Große Verschiebungen, raues Lachen, Flüstern oder überlagerte Stimmen bleiben anspruchsvoll. Mehr Alterscharakter ist deshalb nicht automatisch natürlicher; für den ersten Versuch bei 65 % bleiben.

<a id="vt-grundlage"></a>

## Fachliche Grundlage

Die Arbeit von [Laroche und Dolson zu spektraler Tonhöhenverschiebung](https://www.ee.columbia.edu/~dpwe/papers/LaroD99-pvoc.pdf) beschreibt die Bedeutung zusammenhängender Phasen für verschobene Spektralbereiche. v1.0 übernimmt nicht unverändert deren gesamten Algorithmus; die Korrektur betrifft die Zustandsfortführung der vorhandenen Implementierung.

[Reubold, Harrington und Kleber](https://www.phonetik.uni-muenchen.de/~jmh/papers/age.pdf) untersuchen Veränderungen von Grundfrequenz und Formanten mit dem Alter. Die Untersuchung von [Lee und Kollegen](https://karger.com/fpl/article/67/6/300/141284/Aging-Effect-on-Korean-Female-Voice-Acoustic-and) zeigt zugleich, dass ältere Stimmen nicht pauschal behauchter sind. Daraus folgt für dieses Klangdesign: Alter wird nicht allein durch zusätzliches Rauschen dargestellt. Die konkreten Profilwerte bleiben gestalterische Entscheidungen und müssen an den jeweiligen Stimmen beurteilt werden.

Technische Dokumentation: [JSFX](https://www.reaper.fm/sdk/js/js.php), [FFT und atomare Funktionen](https://www.reaper.fm/sdk/js/advfunc.php), [Latenzmeldung](https://www.reaper.fm/sdk/js/vars.php).
