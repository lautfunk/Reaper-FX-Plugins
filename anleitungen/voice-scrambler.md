<a id="voice-scrambler"></a>

# LautFunk Voice Scrambler

[Alle Plugins](../README.md) · [Installation](installation-jsfx.md)

## Stimmen zwischen Geheimfunk und Science-Fiction

Der **LautFunk Voice Scrambler** ist ein kreativer Spracheffekt für REAPER.

Er verwandelt Stimmen in metallische, ungewöhnliche und teilweise schwer verständliche Funksignale.

Entwickelt wurde er insbesondere für:

- Podcasts
- Hörspiele
- elektronische Musik
- Sounddesign
- experimentelle Sprachbearbeitung

Klanglich kann der Effekt unter anderem an:

- abgefangene Funkübertragungen
- alte Feldfunkgeräte
- Geheimfunk
- analoge Sprachverschleierung
- Science-Fiction-Kommunikation

erinnern.

---

<a id="scrambler-frequenzinversion"></a>

## Frequenzinversion

Das Herzstück des Voice Scramblers ist die **Frequenzinversion**.

Dabei werden Frequenzanteile des Eingangssignals relativ zu einer eingestellten Trägerfrequenz gespiegelt.

Vereinfacht gesagt werden tiefer liegende Frequenzanteile nach oben und höher liegende Anteile nach unten verschoben.

Bei einer Trägerfrequenz von beispielsweise:

**3.300 Hz**

wird ein Frequenzanteil bei:

**1.000 Hz**

ungefähr auf:

**2.300 Hz**

abgebildet.

Dadurch verändert sich die gesamte spektrale Struktur einer Stimme.

Sprache klingt anschließend fremdartig, metallisch und je nach Einstellung deutlich schwerer verständlich.

---

<a id="scrambler-verfahren"></a>

## Zwei Scrambler-Verfahren

### Standard Inversion

Bei der klassischen Frequenzinversion wird das Sprachsignal als zusammenhängender Frequenzbereich bearbeitet.

Das erzeugt den typischen Klang analoger Sprachverschleierung.

### Split-Band Scrambling

Das Eingangssignal wird in mehrere Frequenzbereiche aufgeteilt.

Diese Bänder können getrennt bearbeitet werden, wodurch komplexere und deutlich stärker verfremdete Sprachstrukturen entstehen.

---

<a id="scrambler-old-radio"></a>

## Old Radio

Der integrierte **Old-Radio-Modus** ergänzt die Frequenzinversion um typische Eigenschaften älterer Funkgeräte.

Dazu gehören beispielsweise:

- eingeschränkter Frequenzbereich
- Filterung
- Sättigung
- Rauschen
- schwankende Trägerfrequenzen
- Funkartefakte

Damit lässt sich aus einer einfachen Frequenzinversion eine wesentlich komplexere Funkübertragung gestalten.

---

<a id="scrambler-squelch"></a>

## Automatische Rauschsperre

Eine integrierte **Squelch-Funktion** arbeitet ähnlich wie die Rauschsperre eines Funkgerätes.

Während Sprechpausen kann das Signal automatisch geschlossen werden.

Einstellbar sind unter anderem:

- Schwellwert
- Haltezeit
- Öffnungsverhalten
- Schließverhalten

Zusätzlich können beim Öffnen und Schließen kurze Rauschimpulse erzeugt werden.

Dadurch entsteht ein deutlich lebendigerer Funkgerätecharakter.

---

<a id="scrambler-hold-to-talk"></a>

## Hold to Talk

Mit **Hold to Talk** lässt sich die Audioübertragung ähnlich wie bei einer Sprechtaste eines Funkgerätes aktivieren.

Die Funktion eignet sich besonders für:

- Hörspiele
- Funkdialoge
- Podcasts
- automatisierte Effekte
- Sounddesign

Der Parameter kann innerhalb von REAPER automatisiert werden.

---

## Klangsteuerung

Der Voice Scrambler bietet zahlreiche Einstellmöglichkeiten.

Dazu gehören unter anderem:

- Trägerfrequenz
- Feinabstimmung
- Filter
- Effektanteil
- Ausgangspegel
- Rauschanteil
- Funkcharakter
- Pegelanpassung

Die Trägerfrequenz kann bis in den Bereich von:

**0,1 Hz**

fein eingestellt werden.

Parameteränderungen werden geglättet, damit bei Automation möglichst wenige unerwünschte Sprünge oder Klicks entstehen.

---

## Pegel und Analyse

Zur Unterstützung beim Einstellen besitzt der Voice Scrambler verschiedene Analysefunktionen.

Dazu gehören unter anderem:

- Eingangspegel
- Ausgangspegel
- Übersteuerungsanzeige
- Spektrumanzeige
- Frequenzzuordnung
- Testton
- optionaler Pegelabgleich

Der Pegelabgleich versucht Lautstärkeunterschiede zwischen Original- und Effektsignal näherungsweise auszugleichen.

---

<a id="scrambler-presets"></a>

## Presets

### KGB Cold War

Dunkle, klassische Geheimfunk-Atmosphäre.

### Field Radio 1970

Anmutung eines älteren Feldfunkgerätes mit eingeschränktem Frequenzbereich und Funkartefakten.

### NSA Numbers

Experimenteller Numbers-Station- und Geheimdienst-Sound.

### Deep Scramble

Stärkere und komplexere Sprachverfremdung.

Die Namen der Presets beschreiben ausschließlich kreative Klangwelten.

Sie stellen **keine originalgetreuen Simulationen realer Geräte, Organisationen oder historischer Übertragungssysteme** dar.

---

<a id="scrambler-clean-decode"></a>

## Clean Decode

Eine ausschließlich frequenzinvertierte Stimme kann unter bestimmten Bedingungen durch eine erneute Frequenzinversion näherungsweise wieder verständlicher gemacht werden.

Dafür besitzt das Plugin den Modus:

**Clean Decode**

Dabei werden zusätzliche Funk- und Störeffekte deaktiviert, während Trägerfrequenz und Feinabstimmung erhalten bleiben.

Eine verlustfreie Wiederherstellung des ursprünglichen Signals ist jedoch nicht garantiert.

Insbesondere folgende Bearbeitungen können eine Rekonstruktion erschweren oder vollständig verhindern:

- Filter
- Verzerrung
- Rauschen
- Split-Band-Verarbeitung
- zusätzliche Effekte
- verlustbehaftete Audiokompression

Der LautFunk Voice Scrambler ist deshalb **kein Verschlüsselungssystem und bietet keine sichere Kommunikation**.

Er wurde ausschließlich als kreativer Audioeffekt entwickelt.
